# Wallet - Variables Duras

**Autor**: —
**Fecha**: 2026-03-30
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Single Player / Wallet (`MP_PRODUCT = 'Wallet'`, excluyendo Proximity, QR y QR Interoperable) |
| **Subproducto** | Utilities, Cellphone Recharge, Tolls, Transport, MGM, Single Player |
| **Sites** | MLA, MLB, MLM |

> ⚠️ **Cambio estructural Ene 2026:** Wallet se dividió en dos productos. Desde Ene 2026:
> - **Single Player** = `MP_PRODUCT = 'Wallet'` **excluyendo** `MP_PRODUCT_DETAIL NOT IN ('Proximity', 'QR', 'QR Interoperable')`
> - **QR** = `MP_PRODUCT = 'QR'` (buyer + seller)
> - **Proximity** migró a Marketplace
>
> En BQ el campo sigue siendo `MP_PRODUCT = 'Wallet'` — el filtro de exclusión es obligatorio para aislar Single Player.
> Para análisis que cruce Dic 2025 / Ene 2026, advertir que los resultados no son directamente comparables.

### ¿De qué trata?

Single Player (ex-Wallet) es el producto de pagos digitales de Mercado Pago que agrupa servicios y recargas. Desde enero 2026 no incluye QR ni Proximity.

### Subproductos / Variantes

| Subproducto (`MP_PRODUCT_DETAIL`) | Descripción |
|:----------------------------------|:------------|
| **Utilities** | Pago de servicios (luz, gas, TV, celular, etc.) y consultas vinculadas a pagos agendados o recordatorios. |
| **Cellphone Recharge** | Recargas de paquetes a empresas de telefonía (Movistar, Personal, Tim, Telcel, Claro, etc.). |
| **Tolls** | Pago de pasadas de peaje a través de la app. |
| **Transport** | Pago de bus, tren, subte con QR dentro del transporte. Solo MLA. |
| **MGM** | Member Get Member — programa de referidos. |
| **Single Player** | Subproducto genérico / residual del producto. |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado del pago | Estado del pago vinculado al caso (aprobado, pendiente, rechazado), método de pago y fechas de creación/aprobación. Aplica a todos los subproductos. | `BT_MP_PAY_PAYMENTS` |
| 2 | Datos de recarga de celular | Proveedor, paquete y estado de la recarga. Solo para subproducto Recargas de celular. | `BT_MP_PRPAIDPROD_RECHARGE` |
| 3 | Datos de Utilities | *(pendiente — se completa desde archivo de subproducto)* | — |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado del pago

**¿Para qué sirve?**
Permite validar si el pago vinculado al caso está aprobado, pendiente o rechazado, identificar el motivo de rechazo, confirmar la fecha y hora de aprobación, y determinar el método de pago utilizado. Aplica a todos los subproductos de Wallet.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID` (no por `CUS_CUST_ID`). Requiere `casos_base` extendido con ese campo.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_PAYMENT_ID` | número | ID único del pago | — |
| `PAY_STATUS_ID` | texto | Estado del pago | Ver tabla abajo |
| `PAY_STATUS_DETAIL_CODE` | texto | Detalle/motivo del estado | Ver tabla abajo |
| `PAY_PAYMENT_METHOD_TYPE_ID` | texto | Tipo de método de pago | `account_money`, `debit_card`, `credit_card`, etc. |
| `PAY_PAYMENT_METHOD_ID` | texto | Detalle del método de pago | `visa`, `amex`, `master`, etc. |
| `PAY_APPROVED_DT` | fecha | Fecha de aprobación del pago (aprobado por MP) | — |
| `PAY_APPROVED_DATETIME` | datetime | Fecha y hora de aprobación del pago | — |
| `PAY_CREATED_DT` | fecha | Fecha de creación del pago | — |
| `PAY_CREATED_DATETIME` | datetime | Fecha y hora de creación del pago | — |

#### ¿Qué significa cada valor?

**`PAY_STATUS_ID`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `approved` | Pago aprobado |
| `authorized` | Pago autorizado (pendiente de captura) |
| `cancelled` | Pago cancelado |
| `in_mediation` | Pago en mediación/disputa |
| `in_process` | Pago en proceso |
| `pending` | Pago pendiente de acreditación |
| `refunded` | Pago reembolsado |
| `rejected` | Pago rechazado |

**`PAY_STATUS_DETAIL_CODE` — valores más frecuentes:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `accredited` | Acreditado correctamente |
| `pending_contingency` | Pendiente por contingencia técnica |
| `pending_review_manual` | Pendiente de revisión manual |
| `pending_waiting_transfer` | Pendiente esperando transferencia |
| `insufficient_amount` | Saldo insuficiente |
| `rejected_by_bank` | Rechazado por el banco |
| `rejected_by_regulations` | Rechazado por regulaciones |
| `cc_rejected_insufficient_amount` | Tarjeta rechazada por fondos insuficientes |
| `cc_rejected_high_risk` | Tarjeta rechazada por alto riesgo |
| `by_payer` | Cancelado por el pagador |
| `refunded` | Devuelto al usuario |
| `partially_refunded` | Devuelto parcialmente |
| `expired` | Expirado |
| `provider_error` | Error del proveedor |
| `offline_process` | Procesado offline |

> Lista completa disponible en la tabla de referencia del archivo fuente.

#### Reglas importantes

- **Flujo de validación por estado:**
  - `approved`: confirmar fecha/hora de aprobación e identificar si está dentro del plazo estándar.
  - `pending`: revisar plazo de acreditación según medio de pago e identificar si está dentro del plazo estándar.
  - `rejected`: identificar motivo en `PAY_STATUS_DETAIL_CODE` y confirmar medio de pago utilizado.
- **Plazos estándar de aprobación:** Varían por medio de pago y site. Ver:
  - [OPL Anulación de pagos](https://docs.google.com/spreadsheets/d/1DzNiKnjiipOgka-NoaPEPSphVth5o_uWwOe6LBhwGBU/edit?gid=2114162327#gid=2114162327)
  - [OPL Plazos de Acreditación 2025](https://docs.google.com/spreadsheets/d/1gNNXHkeRL-2LX9_PWw-sIKlDrFooziOAWWN0DkDrN5U/edit?gid=0#gid=0)
- **Si está fuera de plazo:** En la mayoría de los casos se consulta con FOS. Ver base de conocimiento: [Gestión Simplificada | PAYERS](https://docs.google.com/document/d/1Kcd30zdmlK5QSI-4tEnX_pAsT3Hu93XTl8pQoed_LOw/edit?pli=1&tab=t.hkt2h4qm8a1d)
- **Tasa de aprobación de pagos (agregada):** Se extrae desde Tableau: [Reporte mensual EMEX TS](https://us-east-1.online.tableau.com/#/site/melifraudprevention/views/reporte_mensual_emex_ts/DetalleProductos?:iid=1). Permite ver la tasa de aprobación por subproducto y site para argumentar aumentos de pagos rechazados.

#### Contrato de tabla base

La query usa `casos_base` extendido. Cruza por `PAY_PAYMENT_ID`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

| Campo | Tipo | Siempre disponible |
|:------|:-----|:-------------------|
| `CAS_CASE_ID` | número | Sí |
| `CUS_CUST_ID` | número | Sí |
| `SIT_SITE_ID` | texto | Sí |
| `fecha_caso` | fecha | Sí |
| `CDU` | texto | Sí |
| `SUB_CDU` | texto | Sí |
| `PAY_PAYMENT_ID` | número | Requiere extensión |

#### Consulta SQL (principal) — Distribución de estados de pago

```sql
-- Estado del pago - Wallet (cruzado, distribución por estado)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

pagos AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_PAYMENT_METHOD_TYPE_ID,
        P.PAY_PAYMENT_METHOD_ID,
        P.PAY_APPROVED_DT,
        P.PAY_APPROVED_DATETIME,
        P.PAY_CREATED_DT,
        P.PAY_CREATED_DATETIME
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    PAY_PAYMENT_METHOD_TYPE_ID,
    PAY_PAYMENT_METHOD_ID,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM pagos
GROUP BY 1, 2, 3, 4
ORDER BY casos DESC;
```

#### Consulta SQL alternativa — Detalle por caso

**¿Cuándo se usa?** Cuando se necesita ver el detalle individual de cada caso (1 fila por caso) para revisar fechas o estados específicos.

```sql
-- Estado del pago - Wallet (cruzado, 1 fila por caso)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    P.PAY_PAYMENT_ID,
    P.PAY_STATUS_ID,
    P.PAY_STATUS_DETAIL_CODE,
    P.PAY_PAYMENT_METHOD_TYPE_ID,
    P.PAY_PAYMENT_METHOD_ID,
    P.PAY_APPROVED_DT,
    P.PAY_APPROVED_DATETIME,
    P.PAY_CREATED_DT,
    P.PAY_CREATED_DATETIME
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
    ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida (principal)

| PAY_STATUS_ID | PAY_STATUS_DETAIL_CODE | PAY_PAYMENT_METHOD_TYPE_ID | PAY_PAYMENT_METHOD_ID | casos | payments |
|:--------------|:-----------------------|:--------------------------|:---------------------|------:|---------:|
| approved | accredited | account_money | account_money | 4500 | 4480 |
| pending | pending_contingency | account_money | account_money | 320 | 315 |
| rejected | cc_rejected_insufficient_amount | debit_card | master | 180 | 175 |

---

### Dato 2: Datos de recarga de celular

**¿Para qué sirve?**
Permite identificar el proveedor de telefonía, el paquete que intentó comprar el usuario y el estado de la recarga, para detectar si un aumento de contactos está concentrado en un proveedor o paquete específico. Solo aplica para el subproducto Cellphone Recharge.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID`. Requiere `casos_base` extendido con ese campo. Usa `BT_MP_PAY_PAYMENTS_ALL` (no `BT_MP_PAY_PAYMENTS`). El join a la tabla de recargas se hace por `TRANSACTION_INTENT_ID` / `MERCHANT_ORDER_ID`, no directamente por `PAY_PAYMENT_ID`.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `REC_PROV_KEY` | texto | Nombre del proveedor de telefonía | Movistar, Personal, Tim, Telcel, Claro, etc. |
| `REC_PRODUCT_KEY` | texto | Nombre del paquete que compró el usuario | Varía por proveedor |
| `REC_STATUS_DETAIL` | texto | Estado de la recarga | Varía |
| `REC_ID` | texto | ID único de la recarga | — |
| `REC_RECHARGE_DTTM` | datetime | Fecha y hora de la recarga | — |
| `PAY_STATUS_ID` | texto | Estado del pago asociado | Ver Dato 1 |
| `PAY_STATUS_DETAIL_CODE` | texto | Detalle del estado del pago | Ver Dato 1 |
| `PAY_TRANSACTION_INTENT_ID` | texto | ID de intento de transacción (clave de join con recargas) | — |

> **Referencia externa**: [Casos consultas por acreditación - Cellphone Recharge (actualización diaria)](https://docs.google.com/spreadsheets/d/1pLarN8FDtZgXvtY2cc0ds9WpRUhNeca60GFsZOJtjYI/edit?gid=1770750266#gid=1770750266)

#### Contrato de tabla base

La query usa `casos_base` extendido. Cruza por `PAY_PAYMENT_ID`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

#### Consulta SQL (principal) — Distribución por proveedor/paquete

```sql
-- Datos de recarga de celular - Wallet/Single Player (cruzado, distribución por proveedor/paquete)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

pagos AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.PAY_TRANSACTION_INTENT_ID,
        P.PAY_MERCHANT_ORDER_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_CREATED_DATETIME,
        P.PAY_APPROVED_DATETIME
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS_ALL` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
        AND P.PAY_MOVE_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND P.SIT_SITE_ID = '{SITE}'
),

recargas AS (
    SELECT
        p.CAS_CASE_ID,
        p.CUS_CUST_ID,
        p.fecha_caso,
        p.PAY_PAYMENT_ID,
        p.PAY_STATUS_ID,
        p.PAY_STATUS_DETAIL_CODE,
        PR.REC_ID,
        PR.REC_RECHARGE_DTTM,
        PR.REC_PROV_KEY,
        PR.REC_PRODUCT_KEY,
        PR.REC_STATUS_DETAIL
    FROM pagos p
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PRPAIDPROD_RECHARGE` PR
        ON COALESCE(PR.REC_TRANSACTION_INTENT_ID, CAST(PR.REC_MERCHANT_ORDER_ID AS STRING))
         = COALESCE(p.PAY_TRANSACTION_INTENT_ID, CAST(p.PAY_MERCHANT_ORDER_ID AS STRING))
)

SELECT
    REC_PROV_KEY,
    REC_PRODUCT_KEY,
    REC_STATUS_DETAIL,
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM recargas
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC;
```

#### Ejemplo de salida

| REC_PROV_KEY | REC_PRODUCT_KEY | REC_STATUS_DETAIL | PAY_STATUS_ID | casos | payments |
|:-------------|:----------------|:-----------------|:--------------|------:|---------:|
| Movistar | Paquete 30 dias 10GB | SUCCESS | approved | 280 | 275 |
| Personal | Recarga $500 | FAILED | approved | 145 | 140 |
| Claro | Plan datos 5GB | PENDING | pending | 90 | 88 |

---

### Dato 3: Datos de Utilities

**¿Para qué sirve?**
Permite identificar el proveedor y la entidad del servicio que intentó pagar el usuario, para detectar si un aumento de contactos está concentrado en un proveedor o entidad específica. Solo aplica para el subproducto Utilities.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID`. Requiere `casos_base` extendido con ese campo. Usa `BT_MP_PAY_SP_PAYMENTS` (no `BT_MP_PAY_PAYMENTS`).

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SVS_NAME` | texto | Nombre de la entidad del servicio | Ej: "Edenor", "Metrogas", "Movistar" |
| `SVS_ENTITY_ID` | texto | ID de la entidad | — |
| `SVS_PROVIDER_NM` | texto | Nombre del proveedor (puede agrupar varias entidades) | Ej: "Pagomiscuentas", "Rapipago" |
| `PAY_STATUS_ID` | texto | Estado del pago | Ver Dato 1 |
| `PAY_STATUS_DETAIL_CODE` | texto | Detalle del estado | Ver Dato 1 |
| `PAY_CREATED_DT` | fecha | Fecha de creación del pago | — |

> **Proveedor vs Entidad**: Un proveedor puede contener varias entidades. Los impactos pueden darse a nivel proveedor (todos sus servicios) o a nivel entidad específica.

#### Contrato de tabla base

La query usa `casos_base` extendido. Cruza por `PAY_PAYMENT_ID`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

#### Consulta SQL (principal) — Distribución por proveedor/entidad

```sql
-- Datos de Utilities - Wallet/Single Player (cruzado, distribución por proveedor/entidad)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

utilities AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_CREATED_DT,
        P.SVS_PROVIDER_NM,
        e.SVS_NAME,
        e.SVS_ENTITY_ID
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_SP_PAYMENTS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_SVS_ENTITY` e
        ON e.SVS_KEY = P.SVS_ENTITY_ID
)

SELECT
    SVS_PROVIDER_NM,
    SVS_NAME,
    SVS_ENTITY_ID,
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM utilities
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC;
```

#### Ejemplo de salida

| SVS_PROVIDER_NM | SVS_NAME | SVS_ENTITY_ID | PAY_STATUS_ID | PAY_STATUS_DETAIL_CODE | casos | payments |
|:----------------|:---------|:-------------|:--------------|:-----------------------|------:|---------:|
| Pagomiscuentas | Edenor | ENO | approved | accredited | 320 | 315 |
| Pagomiscuentas | Metrogas | MG | pending | pending_contingency | 180 | 177 |
| Rapipago | Movistar | MOV | rejected | provider_error | 95 | 92 |

---

## 4. ¿Cómo se muestra?

> **Nota para el agente - Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
>
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```

**¿Hay columnas que NO hace falta mostrar?**
Ocultar `PAY_PAYMENT_ID` en la vista distribuida. Mostrar todas las demás.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- Un pago `pending` no necesariamente es un error — puede estar dentro del plazo estándar de acreditación. Siempre cruzar con los OPLs de plazos.
- La tasa de aprobación a nivel base (no cruzada con casos) se extrae desde Tableau, no desde BQ.
- Para Recargas y Utilities, el estado del pago en `BT_MP_PAY_PAYMENTS` puede ser `approved` pero la operación fallar a nivel del proveedor — por eso existen los datos adicionales de Dato 2 y Dato 3.

**¿Formato especial?**
Fechas en zona horaria del site. Montos en moneda local.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-30 | Creación inicial — Dato 1, Dato 2 (Recargas) y Dato 3 (Utilities) completos |
