# Cards - Variables Duras

**Autor**: Clara Montero / Sebastian Osorio Cantor
**Fecha**: 02 Marzo 2026
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Cards (`MP_PRODUCT = 'Cards'`) — solo tarjeta de débito |
| **Subproducto** | Todos (Híbrida Virtual, Tarjeta Híbrida, Híbrida Física, Híbrida NFC) |
| **Sites** | MLB, MLA, MLM, MLC (MLU en Q2'26) |

### ¿De qué trata?

La Tarjeta de Débito es la tarjeta de Mercado Pago, vinculada a la cuenta de Mercado Pago. Sirve para pagar en locales físicos (tarjeta física) o en tiendas online (tarjeta virtual). Según el país, puede presentarse como tarjeta "debit", "prepaga" o "débito". En Argentina, México y Chile es MasterCard. En Brasil es Visa. También contiene casos de pagos por aproximación (NFC).

### Subproductos / Variantes

- **Tarjeta Virtual**: pagos hechos en tiendas online con la tarjeta virtual.
- **Tarjeta Física**: pagos hechos en tiendas físicas con la tarjeta física.
- **NFC**: pagos hechos a través de la tecnología NFC, es decir, acercando el celular al posnet/punto de venta.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Información de la transacción | Estado y detalle de la transacción por la que contacta el usuario | `BT_DBT_TRANSACTIONS` |
| 2 | Estado del contracargo (CBK) | Estado del chargeback asociado al payment reportado | `BT_FRAUD_CBK_CASES` + `BT_FRAUD_CBK_DEBIT` |

---

## 3. Detalle de cada dato

---

### Dato 1: Información de la transacción

**¿Para qué sirve?**
Permite saber el estado actual de la transacción por la que se contacta el usuario. Ya sea un pago o una extracción.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB, MLA, MLM, MLC, MLU |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `pesada` (5+ min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID` (no por `CUS_CUST_ID`). Requiere `casos_base` extendido con ese campo.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_PAYMENT_ID` | número | ID único del pago | - |
| `DBT_CREATION_DATETIME` | datetime | Fecha y hora de creación de la transacción | - |
| `DBT_STATUS` | texto | Estado de la transacción | `approved`, `declined` |
| `DBT_STATUS_DETAIL` | texto | Sub-estado de la transacción | `invalid_amount`, `insufficient_funds`, `suspected_fraud`, etc. |
| `DBT_CARD_TYPE` | texto | Tipo de tarjeta (no diferencia NFC) | `contactless`, `virtual` |
| `DBT_CARD_PRODUCT_TYPE` | texto | Modo de pago / tipo de producto (diferencia NFC) | `prepaid`, `prepaid-black`, `debit`, `hybrid`, `debit-virtual`, `wallet-nfc`, `seller-debit-virtual`, `combo-virtual` |
| `DBT_TYPE` | texto | Tipo de transacción | `authorization`, `reversal`, `capture`, `chargeback`, `increment`, `inquiry` |
| `DBT_SUBTYPE` | texto | Subtipo: pago, extracción, etc. | `purchase`, `withdraw`, `fund`, `purchase_extracash`, `balance` |
| `DBT_INCOME_CHANNEL` | texto | Canal de la transacción | `transactional`, `notifications`, `clearing`, etc. |
| `DBT_CARD_ACCEPTOR_ENTRY_MODE` | texto | Forma en que se pasó la tarjeta | `credential_on_file`, `electronic_commerce`, `contactless`, `manual`, `chip`, `magnetic_stripe` |
| `DBT_IS_INTERNATIONAL` | boolean | Si la transacción es internacional | `true`, `false` |
| `DBT_TRANSACTION_AMOUNT` | número | Monto en moneda original | - |
| `DBT_SETTLEMENT_AMOUNT` | número | Monto en USD | - |
| `DBT_CARD_ACCEPTOR_NAME` | texto | Nombre del comercio | - |
| `DBT_CARD_ACCEPTOR_TYPE` | texto | Rubro del comercio | - |
| `DBT_PROVIDER_ACQUIRER_CODE` | texto | Código del adquirente | - |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `DBT_CARD_PRODUCT_TYPE` | `prepaid`, `prepaid-black`, `debit`, `hybrid` | "Pago de forma **física**" |
| `DBT_CARD_PRODUCT_TYPE` | `debit-virtual`, `seller-debit-virtual` | "Pago de forma **virtual**" |
| `DBT_CARD_PRODUCT_TYPE` | `combo-virtual`, `wallet-nfc` | "Pago por **NFC** (aproximación del celular)" |
| `DBT_SUBTYPE` | `purchase` | "Pago con la tarjeta" |
| `DBT_SUBTYPE` | `withdraw`, `purchase_extracash` | "Extracción de dinero en efectivo" |
| `DBT_SUBTYPE` | `fund`, `balance` | "Otros (fondeo, consulta de saldo)" |

#### Contrato de tabla base

La query usa `casos_base` extendido. Cruza por `PAY_PAYMENT_ID` (no por `CUS_CUST_ID`).

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

#### Consulta SQL (principal) — Distribución agregada

```sql
-- Información de la transacción - Cards (cruzado, agregado por status/tipo/subtipo)
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),
transacciones AS (
    SELECT
        cb.PAY_PAYMENT_ID,
        Z.DBT_STATUS,
        Z.DBT_STATUS_DETAIL,
        Z.DBT_CARD_PRODUCT_TYPE,
        Z.DBT_TYPE,
        Z.DBT_SUBTYPE,
        Z.DBT_CARD_ACCEPTOR_ENTRY_MODE,
        Z.DBT_IS_INTERNATIONAL,
        Z.DBT_TRANSACTION_AMOUNT,
        Z.DBT_SETTLEMENT_AMOUNT
    FROM `meli-bi-data.WHOWNER.BT_DBT_TRANSACTIONS` Z
    INNER JOIN casos_base cb
        ON Z.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
    WHERE Z.SIT_SITE_ID = '{SITE}'
        AND DATE(Z.DBT_CREATION_DATETIME) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
)
SELECT
    DBT_STATUS,
    DBT_STATUS_DETAIL,
    DBT_CARD_PRODUCT_TYPE,
    DBT_SUBTYPE,
    COUNT(*) AS cantidad,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments,
    ROUND(AVG(DBT_TRANSACTION_AMOUNT), 2) AS avg_monto,
    COUNTIF(DBT_IS_INTERNATIONAL) AS qty_internacional
FROM transacciones
GROUP BY 1, 2, 3, 4
ORDER BY cantidad DESC;
```

#### Consulta SQL alternativa — Detalle por transacción

**¿Cuándo se usa?** Cuando se necesita ver el detalle individual de cada transacción (1 fila por payment).

```sql
-- Información de la transacción - Cards (cruzado, 1 fila por transacción)
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),
transacciones AS (
    SELECT
        cb.PAY_PAYMENT_ID,
        Z.SIT_SITE_ID,
        Z.DBT_CREATION_DATETIME,
        Z.DBT_CARD_ACCEPTOR_NAME,
        Z.DBT_STATUS,
        Z.DBT_STATUS_DETAIL,
        Z.DBT_CARD_PRODUCT_TYPE,
        Z.DBT_TYPE,
        Z.DBT_SUBTYPE,
        Z.DBT_INCOME_CHANNEL,
        Z.DBT_CARD_ACCEPTOR_ENTRY_MODE,
        Z.DBT_IS_INTERNATIONAL,
        Z.DBT_TRANSACTION_AMOUNT,
        Z.DBT_SETTLEMENT_AMOUNT
    FROM `meli-bi-data.WHOWNER.BT_DBT_TRANSACTIONS` Z
    INNER JOIN casos_base cb
        ON Z.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
    WHERE Z.SIT_SITE_ID = '{SITE}'
        AND DATE(Z.DBT_CREATION_DATETIME) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
)
SELECT *
FROM transacciones;
```

#### Ejemplo de salida (principal)

| DBT_STATUS | DBT_STATUS_DETAIL | DBT_CARD_PRODUCT_TYPE | DBT_SUBTYPE | cantidad | payments | avg_monto | qty_internacional |
|:-----------|:------------------|:---------------------|:-----------|--------:|---------:|----------:|------------------:|
| approved | NULL | debit-virtual | purchase | 3200 | 3150 | 12500.50 | 45 |
| declined | insufficient_funds | debit | purchase | 890 | 870 | 8500.00 | 12 |
| approved | NULL | wallet-nfc | purchase | 650 | 640 | 3200.00 | 0 |

---

### Dato 2: Estado del contracargo (CBK)

**¿Para qué sirve?**
Permite saber el estado actual del contracargo en el que se encuentra el payment que reportó el usuario.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB, MLA, MLM, MLC, MLU |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `CAS_CASE_ID` ↔ `CBK_CASE_EXTERNAL_ID` (casos únicos). No necesita `casos_base` extendido. La tabla no tiene campo de site — el filtro de site se aplica vía `casos_base`.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_PAYMENT_ID` | número | ID único del pago | - |
| `CBK_CASE_EXTERNAL_ID` | número | Número del caso en CX One | - |
| `FRD_CAS_STATUS` | texto | Estado del contracargo | `SETTLED`, `REIMBURSED`, `IN_PROCESS`, `UNSUPPORTED`, `CHARGEBACK_INTENT` |
| `FRD_CAS_STATUS_DETAIL` | texto | Detalle/motivo del estado | Ver tabla de categorías abajo |
| `FRD_CAS_CLOSED_DATE` | fecha | Fecha de cierre del caso | - |

#### ¿Qué significa cada valor?

**`FRD_CAS_STATUS`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `REIMBURSED` | "Contracargo reembolsado al usuario" |
| `SETTLED` | "Contracargo conciliado (cerrado)" |
| `IN_PROCESS` | "Contracargo en proceso de resolución" |
| `UNSUPPORTED` | "Contracargo no compatible / no elegible" |
| `CHARGEBACK_INTENT` | "Intento de contracargo (aún no formalizado)" |

**`FRD_CAS_STATUS_DETAIL`** — Valores agrupados por categoría:

| Categoría | Valores | Significado general |
|:----------|:--------|:-------------------|
| Reconocido por usuario | `RECOGNIZED_BY_USER`, `recognized_by_user` | El usuario reconoció la operación |
| Factores de seguridad | `3ds_UCAF`, `CHIP_PIN`, `contactless`, `CVV_Dinamico`, `TAP4`, `CVV_TAP4` | Transacción cumple con factor de seguridad (no disputable) |
| Presencial | `Presencial`, `Presencial_sin_denuncia`, `Presencial_con_denuncia` | Operación presencial |
| No disputable | `not_disputable_by_commerce`, `presentation_out_of_time`, `not_disputed` | No elegible para disputa |
| En proceso | `waiting_response`, `disputed`, `En disputa`, `En Re-Disputa` | Operación en proceso de disputa |
| Resultado disputa | `Disputa Won`, `Disputa lost`, `Disputa Rechazada` | Resultado final de la disputa |

> Referencia completa de motivos: [Spreadsheet de motivos CBK](https://docs.google.com/spreadsheets/d/1ziB1eJrX_3AKJnaGXTA7bzi_HnCAclUGmg4659A15Js/edit?gid=1351005607#gid=1351005607)

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CAS_CASE_ID` ↔ `CBK_CASE_EXTERNAL_ID` (casos únicos).

#### Consulta SQL (principal)

```sql
-- Estado del contracargo (CBK) - Cards (cruzado con casos_base por CAS_CASE_ID)
WITH
casos_base AS ( /* generada por el agente */ ),
cbk_data AS (
    SELECT
        cb.CAS_CASE_ID,
        cbk_cases.FRD_CAS_STATUS,
        cbk_cases.FRD_CAS_STATUS_DETAIL,
        cbk_cases.FRD_CAS_CLOSED_DATE,
        cbk_cases.CBK_CASE_EXTERNAL_ID
    FROM `meli-bi-data.WHOWNER.BT_FRAUD_CBK_DEBIT` debit_cbk
    LEFT JOIN `meli-bi-data.WHOWNER.BT_FRAUD_CBK_CASES` cbk_cases
        ON cbk_cases.FRD_CAS_CASE_ID = debit_cbk.FRD_CAS_CASE_ID
    INNER JOIN casos_base cb
        ON debit_cbk.CBK_CASE_EXTERNAL_ID = cb.CAS_CASE_ID
    WHERE DATE(debit_cbk.CBK_DEB_DATE_CREATED_DATETIME) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
)
SELECT
    FRD_CAS_STATUS,
    FRD_CAS_STATUS_DETAIL,
    COUNT(*) AS cantidad,
    COUNT(DISTINCT CAS_CASE_ID) AS casos
FROM cbk_data
GROUP BY 1, 2
ORDER BY cantidad DESC;
```

#### Ejemplo de salida

| FRD_CAS_STATUS | FRD_CAS_STATUS_DETAIL | cantidad | payments |
|:---------------|:---------------------|--------:|---------:|
| SETTLED | REJECTED_BY_FLAG | 450 | 430 |
| REIMBURSED | OUT_OF_TIME | 120 | 115 |

---

## 4. ¿Cómo se muestra?

**¿Hay columnas que NO hace falta mostrar?**
Mostrar todas las columnas relevantes. Ocultar `DBT_PROVIDER_ACQUIRER_CODE` y `CBK_CASE_EXTERNAL_ID` salvo que se necesiten para un caso puntual.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- Los montos de transacciones están en moneda local (`DBT_TRANSACTION_AMOUNT`) y en USD (`DBT_SETTLEMENT_AMOUNT`).
- En Argentina, México y Chile la tarjeta es MasterCard. En Brasil es Visa.
- Los contracargos (CBK) tienen un ciclo de vida: CHARGEBACK_INTENT → IN_PROCESS → SETTLED/REIMBURSED.

**¿Formato especial?**
Fechas en zona horaria del site; montos en moneda local y USD.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-02 | Creación inicial por Clara Montero / Sebastian Osorio Cantor |
| 2026-03-04 | Migración a formato estandarizado. FRD_CAS_STATUS_DETAIL agrupado por categoría. Queries parametrizadas |
