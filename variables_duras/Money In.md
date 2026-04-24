# Money In - Variables Duras

**Autor**: Emilia Mollerach
**Fecha**: Marzo 2026
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Cuentas Digitales |
| **Subproducto** | Money In |
| **Sites** | MLA, MLB, MLM, MLC, ROLA |

### ¿De qué trata?

Money In permite a los usuarios ingresar dinero a su cuenta de Mercado Pago desde fuentes externas (bancos, billeteras, etc.) o internas (otra cuenta de MP) a través de distintos medios según el país: CVU/ALIAS y DEBIN en Argentina, PIX y TED en Brasil, y CLABE/SPEI en México, entre otros. Es el flujo de fondeo de la cuenta digital.

### Subproductos / Variantes

Los métodos de ingreso varían significativamente por site:

- **MLA (Argentina)**: Fondeos por CVU/ALIAS y DEBIN transfer.
- **MLB (Brasil)**: Fondeos por PIX, Pix_am y TED.
- **MLM (México)**: Fondeos por CLABE, SPEI (banamex, bancomer), débito (debmaster, debvisa), OXXO y account_money.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Transacciones de fondeo | Volumen y detalle de fondeos por usuario, método de pago y estado | `BT_MP_PAY_PAYMENTS` |
| 2 | Detalle de pay-ins | Detalle transaccional de ingresos: montos, estados, errores, bancos, riesgo | `BT_MP_PAY_PAYIN` |
| 3 | Detalle de transacciones PIX | Desglose de transacciones PIX: tipo, bancos, llaves, titularidad, montos (solo MLB) | `BT_MP_PIX_ALL` |
| 4 | Calidad operativa (SLAs) | Salud operativa: tiempos de procesamiento, rechazos, estancamientos, fuera de plazo | `BT_MP_ANDES_BC_MODEL_MODELING_HIST` |

---

## 3. Detalle de cada dato

---

### Dato 1: Transacciones de fondeo

**¿Para qué sirve?**
Permite saber cuántos fondeos realizó cada usuario que contactó, por qué método de pago y en qué estado quedaron. Es la variable base del driver de Money In.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_PAYMENT_ID` | número | ID único del pago | - |
| `SIT_SITE_ID` | texto | Site de la transacción | MLA, MLB, MLM |
| `CUS_CUST_ID_BUY` | número | ID del usuario que fondea su cuenta | - |
| `PAY_CREATED_DT` | fecha | Fecha de creación del pago | - |
| `PAY_APPROVED_DT` | fecha | Fecha de aprobación del pago | fecha o NULL |
| `tpv_segment_id` | texto | Segmento TPV | `Account Fund` para fondeos |
| `PAY_PAYMENT_METHOD_ID` | texto | Método de pago utilizado | Varía por site (ver tabla abajo) |
| `MP_PROD_ID` | texto | ID del producto de Mercado Pago | código alfanumérico |
| `pay_status_id` | texto | Estado del pago | `approved`, `cancelled`, `rejected`, `refunded`, `pending` |
| `PAY_TOTAL_PAID_AMOUNT` | número | Monto total pagado | > 0 |
| `PAY_CURRENCY_ID` | texto | Moneda del pago | ARS, BRL, MXN |
| `TPV_FLAG` | número | Si el pago cuenta como TPV | 1 = sí, 0 = no |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `pay_status_id` | `approved` | "Fondeo aprobado y acreditado correctamente" |
| `pay_status_id` | `cancelled` | "Fondeo cancelado (no se procesó)" |
| `pay_status_id` | `rejected` | "Fondeo rechazado por algún motivo (banco, riesgo, etc.)" |
| `pay_status_id` | `refunded` | "Fondeo devuelto al origen" |
| `pay_status_id` | `pending` | "Fondeo pendiente de acreditación" |
| `tpv_segment_id` | `Account Fund` | "Transacción de fondeo de cuenta (Money In)" |
| `PAY_PAYMENT_METHOD_ID` (MLA) | `cvu` | "Fondeo por CVU (Clave Virtual Uniforme)" |
| `PAY_PAYMENT_METHOD_ID` (MLA) | `debin_transfer` | "Fondeo por DEBIN (débito inmediato)" |
| `PAY_PAYMENT_METHOD_ID` (MLB) | `pix` | "Fondeo por PIX" |
| `PAY_PAYMENT_METHOD_ID` (MLB) | `Pix_am` | "Fondeo por PIX (account money)" |
| `PAY_PAYMENT_METHOD_ID` (MLB) | `ted` | "Fondeo por TED (transferencia bancaria)" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `clabe` | "Fondeo por CLABE interbancaria" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `banamex` | "Fondeo desde Banamex" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `bancomer` | "Fondeo desde Bancomer/BBVA" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `oxxo` | "Fondeo en efectivo vía OXXO" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `debmaster` | "Fondeo por débito Mastercard" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `debvisa` | "Fondeo por débito Visa" |
| `PAY_PAYMENT_METHOD_ID` (MLM) | `account_money` | "Fondeo con dinero en cuenta" |

#### Reglas importantes

- Filtrar siempre por `tpv_segment_id = 'Account Fund'` para obtener solo fondeos.
- Excluir `pay_status_id = 'cancelled'` para contar transacciones productivas.
- Los filtros de `PAY_PAYMENT_METHOD_ID` son diferentes por site (ver valores arriba).
- En MLM, excluir `MP_PROD_ID = 'C1QVS16U7ERUJONI99SG'` (corresponde a Cash In, no Money In).
- El campo de join con `casos_base` es `CUS_CUST_ID_SEL` (el usuario que recibe el fondeo en su cuenta MP).

#### Contrato de tabla base

La query usa `casos_base` con los campos estándar. Join principal: `casos_base.CUS_CUST_ID = pay.CUS_CUST_ID_SEL`.

#### Consulta SQL (principal)

```sql
-- Money In - Transacciones de fondeo por usuario (cruzado)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
fondeos AS (
    SELECT
        cb.CUS_CUST_ID,
        pay.PAY_PAYMENT_ID,
        pay.PAY_CREATED_DT,
        pay.PAY_PAYMENT_METHOD_ID,
        pay.pay_status_id,
        pay.PAY_TOTAL_PAID_AMOUNT,
        pay.PAY_CURRENCY_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
    INNER JOIN ids_unicos cb
        ON pay.CUS_CUST_ID_SEL = cb.CUS_CUST_ID
    WHERE pay.PAY_CREATED_DT BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND pay.tpv_segment_id = 'Account Fund'
        AND pay.SIT_SITE_ID = '{SITE}'
        AND pay.pay_status_id NOT IN ('cancelled')
)
SELECT
    PAY_PAYMENT_METHOD_ID,
    pay_status_id,
    COUNT(*) AS qty_fondeos,
    COUNT(DISTINCT CUS_CUST_ID) AS qty_usuarios,
    ROUND(AVG(PAY_TOTAL_PAID_AMOUNT), 2) AS monto_promedio
FROM fondeos
GROUP BY 1, 2
ORDER BY qty_fondeos DESC;
```

#### Consulta SQL alternativa — Agregado

**¿Cuándo se usa?** Cuando se quiere ver el volumen total de fondeos sin cruzar con contactos específicos (visión base total).

```sql
-- Money In - Driver agregado
SELECT
    DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
    pay.SIT_SITE_ID,
    pay.PAY_PAYMENT_METHOD_ID,
    pay.pay_status_id,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE pay.PAY_CREATED_DT BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
    AND pay.tpv_segment_id = 'Account Fund'
    AND pay.SIT_SITE_ID = '{SITE}'
    AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2, 3, 4
ORDER BY 1, 5 DESC;
```

#### Ejemplo de salida (cruzado)

| PAY_PAYMENT_METHOD_ID | pay_status_id | qty_fondeos | qty_usuarios | monto_promedio |
|:---------------------|:-------------|----------:|------------:|---------------:|
| cvu | approved | 12450 | 8320 | 15230.50 |
| debin_transfer | approved | 3210 | 2100 | 42100.00 |
| cvu | rejected | 890 | 650 | 8500.00 |

---

### Dato 2: Detalle de pay-ins

**¿Para qué sirve?**
Permite ver el detalle transaccional de cada ingreso de dinero: montos, estados, errores, información de bancos, riesgo y motivos de cancelación. Es más granular que `BT_MP_PAY_PAYMENTS` y específica para el flujo de pay-in.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SIT_SITE_ID` | texto | Site | MLA, MLB, MLM |
| `PAY_PAYMENT_ID` | número | ID único del pago | - |
| `CUS_CUST_ID_SEL` | número | ID del usuario que recibe el dinero (receptor) | - |
| `CUS_CUST_ID_BUY` | número | ID del comprador/pagador | - |
| `PYN_CREATED_DATE` | datetime | Fecha de creación del pay-in | - |
| `PYN_APPROVED_DATE` | datetime | Fecha de aprobación | fecha o NULL |
| `PYN_LAST_UPDATED_DATE` | datetime | Última modificación | - |
| `PYN_TRANSACTION_AMT` | número | Monto de la transacción | > 0 |
| `PYN_REFUNDED_AMT` | número | Monto devuelto (refund) | >= 0 |
| `PYN_CURRENCY_ID` | texto | Moneda | ARS, BRL, MXN, USD |
| `PYN_STATUS` | texto | Estado de la transferencia | `approved`, `rejected`, `cancelled`, `pending` |
| `PYN_STATUS_DETAIL` | texto | Detalle del estado | detalle específico |
| `PYN_PAYMENT_METHOD_ID` | texto | Medio de pago | `cvu`, `pix`, `ted`, `clabe`, etc. |
| `PYN_FLOW_DESC` | texto | Flujo al que pertenece | flujo específico |
| `PYN_CONCEPT_DESC` | texto | Concepto del pago | concepto específico |
| `PYN_OPERATION_TYPE` | texto | Tipo de operación | tipo específico |
| `PYN_TYPE` | texto | Tipo de pago | tipo específico |
| `PYN_PYNIN_TYPE_ID` | texto | Tipo de PayIn | `bankTransfer`, etc. |
| `MP_PROD_ID` | texto | Producto MP | código alfanumérico |
| `PYN_SAME_OWNER_FLAG` | número | Si origen y destino son el mismo titular | 1 = mismo, 0 = distinto |
| `PYN_SEL_BANK_ID` | texto | Banco de destino | código del banco |
| `PYN_BUY_BANK_ID` | texto | Banco de origen | código del banco |
| `PYN_EXT_REF_ORIGIN_DESC` | texto | Origen de la transacción | `default`, `instore`, `checkout`, etc. |
| `PYN_EXT_REF_ALIAS_DESC` | texto | Alias/Clave del destino | alias tipo CVU/CLABE |
| `PYN_EXT_REF_INITIATION_MODE` | texto | Modo de iniciación del payin | modo específico |
| `PYN_TRANSMISSION_CHANNEL` | texto | Canal de transmisión | canal específico |
| `PYN_RISK_EXECUTION_STATUS` | texto | Estado de ejecución de risk | estado específico |
| `PYN_RISK_EXECUTION` | texto | Resolución de fraude (risk o fallback) | resolución específica |
| `PYN_RISK_EXECUTION_DETAIL` | texto | Detalle de risk | detalle específico |
| `PYN_ERROR_DETAIL_STEP` | texto | Paso donde ocurrió el error | paso específico o NULL |
| `PYN_ERROR_DETAIL_REASON` | texto | Razón del error | razón específica o NULL |
| `PYN_ERROR_CODE_DETAIL` | texto | Código de error | código específico o NULL |
| `PYN_ADD_INFO_CANCEL_REASON` | texto | Motivo de cancelación | motivo específico o NULL |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `PYN_STATUS` | `approved` | "Pay-in aprobado y acreditado" |
| `PYN_STATUS` | `rejected` | "Pay-in rechazado" |
| `PYN_STATUS` | `cancelled` | "Pay-in cancelado" |
| `PYN_STATUS` | `pending` | "Pay-in pendiente de procesamiento" |
| `PYN_SAME_OWNER_FLAG` | `1` | "Origen y destino son la misma persona/empresa" |
| `PYN_SAME_OWNER_FLAG` | `0` | "Origen y destino son diferentes titulares" |

#### Reglas importantes

- El campo de join con `casos_base` es `CUS_CUST_ID_SEL` (el usuario que recibe el dinero en su cuenta MP).
- Para Money In en pesos (excluyendo dólar), filtrar `MP_PROD_ID != 'CV83D9OI2KJBVOR0G8IG'` en MLA.
- Las columnas `PYN_ERROR_*` solo se populan cuando hubo un error; son NULL en transacciones exitosas.
- Las columnas `PYN_RISK_*` permiten entender si una transacción fue bloqueada/evaluada por el motor de riesgo.
- `PYN_REFUNDED_AMT > 0` indica que hubo una devolución total o parcial.

#### Contrato de tabla base

La query usa `casos_base` con los campos estándar. Join principal: `casos_base.CUS_CUST_ID = pyn.CUS_CUST_ID_SEL`.

#### Consulta SQL (principal)

```sql
-- Money In - Detalle de pay-ins por usuario (cruzado)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
payins AS (
    SELECT
        cb.CUS_CUST_ID,
        pyn.PAY_PAYMENT_ID,
        pyn.PYN_CREATED_DATE,
        pyn.PYN_APPROVED_DATE,
        pyn.PYN_TRANSACTION_AMT,
        pyn.PYN_REFUNDED_AMT,
        pyn.PYN_CURRENCY_ID,
        pyn.PYN_STATUS,
        pyn.PYN_STATUS_DETAIL,
        pyn.PYN_PAYMENT_METHOD_ID,
        pyn.PYN_FLOW_DESC,
        pyn.PYN_OPERATION_TYPE,
        pyn.PYN_SAME_OWNER_FLAG,
        pyn.PYN_BUY_BANK_ID,
        pyn.PYN_RISK_EXECUTION_STATUS,
        pyn.PYN_RISK_EXECUTION,
        pyn.PYN_ERROR_DETAIL_REASON,
        pyn.PYN_ERROR_CODE_DETAIL,
        pyn.PYN_ADD_INFO_CANCEL_REASON
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYIN` pyn
    INNER JOIN ids_unicos cb
        ON pyn.CUS_CUST_ID_SEL = cb.CUS_CUST_ID
    WHERE pyn.PYN_CREATED_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND pyn.SIT_SITE_ID = '{SITE}'
)
SELECT
    PYN_STATUS,
    PYN_PAYMENT_METHOD_ID,
    PYN_FLOW_DESC,
    COUNT(*) AS qty_payins,
    COUNT(DISTINCT CUS_CUST_ID) AS qty_usuarios,
    ROUND(AVG(PYN_TRANSACTION_AMT), 2) AS monto_promedio,
    COUNTIF(PYN_ERROR_DETAIL_REASON IS NOT NULL) AS qty_con_error,
    COUNTIF(PYN_REFUNDED_AMT > 0) AS qty_con_refund
FROM payins
GROUP BY 1, 2, 3
ORDER BY qty_payins DESC;
```

#### Consulta SQL alternativa — Diagnóstico de errores

**¿Cuándo se usa?** Cuando se quiere entender qué errores están afectando a los usuarios que contactan (útil para CDUs como "Consultas por rechazos" o "Consultas por acreditación").

```sql
-- Money In - Diagnóstico de errores en pay-ins (cruzado)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
payins_error AS (
    SELECT
        cb.CUS_CUST_ID,
        pyn.PYN_STATUS,
        pyn.PYN_STATUS_DETAIL,
        pyn.PYN_ERROR_DETAIL_STEP,
        pyn.PYN_ERROR_DETAIL_REASON,
        pyn.PYN_ERROR_CODE_DETAIL,
        pyn.PYN_ADD_INFO_CANCEL_REASON,
        pyn.PYN_RISK_EXECUTION,
        pyn.PYN_RISK_EXECUTION_DETAIL,
        pyn.PYN_PAYMENT_METHOD_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYIN` pyn
    INNER JOIN ids_unicos cb
        ON pyn.CUS_CUST_ID_SEL = cb.CUS_CUST_ID
    WHERE pyn.PYN_CREATED_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND pyn.SIT_SITE_ID = '{SITE}'
        AND pyn.PYN_STATUS NOT IN ('approved')
)
SELECT
    PYN_STATUS,
    PYN_STATUS_DETAIL,
    PYN_ERROR_DETAIL_REASON,
    PYN_ERROR_CODE_DETAIL,
    PYN_RISK_EXECUTION,
    COUNT(*) AS qty,
    COUNT(DISTINCT CUS_CUST_ID) AS qty_usuarios
FROM payins_error
GROUP BY 1, 2, 3, 4, 5
ORDER BY qty DESC;
```

#### Ejemplo de salida (principal)

| PYN_STATUS | PYN_PAYMENT_METHOD_ID | PYN_FLOW_DESC | qty_payins | qty_usuarios | monto_promedio | qty_con_error | qty_con_refund |
|:-----------|:---------------------|:-------------|----------:|------------:|---------------:|--------------:|---------------:|
| approved | cvu | payin_cvu | 8500 | 5200 | 22450.00 | 0 | 120 |
| rejected | cvu | payin_cvu | 1200 | 890 | 15300.00 | 1200 | 0 |
| pending | debin_transfer | payin_debin | 340 | 280 | 55000.00 | 50 | 0 |

---

### Dato 3: Detalle de transacciones PIX

**¿Para qué sirve?**
Permite analizar en detalle las transacciones PIX de los usuarios que contactaron en Brasil: tipo de PIX (QR, Transfer), banco de origen/destino, tipo de llave, montos, titularidad y estado. Es la fuente más completa para entender el flujo PIX de Money In en MLB.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SIT_SITE_ID` | texto | Site | MLB |
| `ORIGIN_DESTINO` | texto | Dirección del flujo de dinero | `OUT-MP`, `MP-OUT`, `MP-MP` |
| `USE_CASE` | texto | Formato PIX utilizado | `QR`, `Transfer`, etc. |
| `USE_CASE_DESC` | texto | Descripción del formato PIX | descripción textual |
| `USE_CASE_DETAIL_1` | texto | Detalle nivel 1 del caso de uso | detalle específico |
| `USE_CASE_DETAIL_2` | texto | Detalle nivel 2 | detalle específico |
| `MONTH_ID` | número | Período YYYYMM | 202601, 202602, etc. |
| `PAY_MOVE_DATE` | fecha | Fecha de acreditación | - |
| `PAY_MOVE_DTTM` | datetime | Fecha/hora exacta de la transacción | - |
| `TRANSACTION_ID` | número | ID de transacción (no es único si hay split) | - |
| `TRANSACTION_ID_TYPE` | texto | Tipo de transacción | `payout`, `payment`, `payin` |
| `TRANSACTION_STATUS` | texto | Estado | `approved`, `rejected`, `cancelled`, etc. |
| `TRANSACTION_STATUS_DETAIL` | texto | Detalle del estado | detalle específico |
| `TPV_TOTAL_LC` | número | Monto total en BRL (incluye fees) | - |
| `TPV_PURO_LC` | número | Monto sin fees en BRL | - |
| `PROCESSING_FEES_LC` | número | Fees de procesamiento en BRL | >= 0 |
| `TPV_REFUNDED_LC` | número | Monto devuelto en BRL | >= 0 |
| `TPV_TOTAL_USD` | número | Monto total en USD | - |
| `PAY_METHOD` | texto | Método de pago | `pix`, `account_money`, etc. |
| `PAY_METHOD_DETAIL` | texto | Detalle del método | detalle específico |
| `SPLIT_METHOD_FLAG` | número | Si se pagó con combinación de métodos | 1 = sí (genera múltiples filas) |
| `CUST_ID_PAYER` | número | ID del pagador en MP (NULL si externo) | número o NULL |
| `PAYER_ENTITY_TYPE` | texto | Tipo de pagador | persona, empresa |
| `PAYER_BANK_NAME` | texto | Nombre del banco del pagador | nombre del banco |
| `PAYER_DICT_KEY_TYPE` | texto | Tipo de llave PIX del pagador | `cpf`, `cnpj`, `phone`, `email`, `random` |
| `CUST_ID_RECEIVER` | número | ID del receptor en MP (NULL si externo) | número o NULL |
| `RECEIVER_BANK_NAME` | texto | Nombre del banco del receptor | nombre del banco |
| `RECEIVER_DICT_KEY_TYPE` | texto | Tipo de llave PIX del receptor | `cpf`, `cnpj`, `phone`, `email`, `random` |
| `TITULARIDAD` | texto | Si origen y destino son el mismo titular | `mismo titular`, `terceros` |
| `PAYER_MP_ACCOUNTING` | texto | Si el pagador tiene cuenta MP | sí/no |
| `RECEIVER_MP_ACCOUNTING` | texto | Si el receptor tiene cuenta MP | sí/no |
| `TPV_SEGMENT_ID` | texto | Segmento TPV | `Account Fund`, `Wallet`, etc. |
| `TPV_FLAG` | número | Si cuenta como TPV | 1 = sí, 0 = no |
| `TRANSACTION_APP_ORIGIN` | texto | Dispositivo | Android, iOS |
| `BOTON` | texto | Sección de la APP donde se inició | sección específica |
| `METADATA_CREATION_FLOW` | texto | Ruta/path del pago en la APP | ruta específica |
| `PAY_MONEY_RELEASE_DTTM` | datetime | Fecha estimada de liberación del dinero | datetime o NULL |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `ORIGIN_DESTINO` | `OUT-MP` | "Dinero entrando a MP desde banco externo (Money In)" |
| `ORIGIN_DESTINO` | `MP-OUT` | "Dinero saliendo de MP a banco externo (Money Out)" |
| `ORIGIN_DESTINO` | `MP-MP` | "Transferencia entre cuentas MP (P2P)" |
| `TRANSACTION_ID_TYPE` | `payin` | "Transacción de ingreso de dinero" |
| `TRANSACTION_ID_TYPE` | `payment` | "Transacción de pago" |
| `TRANSACTION_ID_TYPE` | `payout` | "Transacción de retiro/envío" |
| `PAYER_DICT_KEY_TYPE` | `cpf` | "Llave PIX tipo CPF (persona física)" |
| `PAYER_DICT_KEY_TYPE` | `cnpj` | "Llave PIX tipo CNPJ (persona jurídica)" |
| `PAYER_DICT_KEY_TYPE` | `phone` | "Llave PIX tipo teléfono" |
| `PAYER_DICT_KEY_TYPE` | `email` | "Llave PIX tipo email" |
| `PAYER_DICT_KEY_TYPE` | `random` | "Llave PIX aleatoria (chave aleatória)" |
| `TITULARIDAD` | `mismo titular` | "Transferencia entre cuentas de la misma persona" |
| `TITULARIDAD` | `terceros` | "Transferencia entre personas diferentes" |

#### Reglas importantes

- Para Money In, filtrar por `ORIGIN_DESTINO = 'OUT-MP'` (dinero entrando a MP desde afuera).
- El campo de join con `casos_base` es `CUST_ID_RECEIVER` (el usuario MP que recibe el dinero).
- Si `SPLIT_METHOD_FLAG = 1`, habrá múltiples filas para la misma transacción. Cuidado de no duplicar conteos.
- `CUST_ID_PAYER` es NULL cuando el pagador no es usuario de Mercado Pago (viene de otro banco).
- `TPV_TOTAL_LC` incluye fees; para el monto neto usar `TPV_PURO_LC`.
- Solo aplica para MLB (Brasil).

#### Contrato de tabla base

La query usa `casos_base` con los campos estándar. Join principal: `casos_base.CUS_CUST_ID = pix.CUST_ID_RECEIVER`.

#### Consulta SQL (principal)

```sql
-- Money In - Detalle PIX por usuario (cruzado, solo MLB)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
pix_in AS (
    SELECT
        cb.CUS_CUST_ID,
        pix.TRANSACTION_ID,
        pix.TRANSACTION_ID_TYPE,
        pix.PAY_MOVE_DATE,
        pix.TRANSACTION_STATUS,
        pix.TRANSACTION_STATUS_DETAIL,
        pix.USE_CASE,
        pix.USE_CASE_DESC,
        pix.TPV_TOTAL_LC,
        pix.TPV_PURO_LC,
        pix.TPV_REFUNDED_LC,
        pix.PAYER_BANK_NAME,
        pix.PAYER_DICT_KEY_TYPE,
        pix.PAYER_ENTITY_TYPE,
        pix.TITULARIDAD,
        pix.PAYER_MP_ACCOUNTING,
        pix.PAY_METHOD,
        pix.BOTON,
        pix.METADATA_CREATION_FLOW
    FROM `meli-bi-data.WHOWNER.BT_MP_PIX_ALL` pix
    INNER JOIN ids_unicos cb
        ON pix.CUST_ID_RECEIVER = cb.CUS_CUST_ID
    WHERE pix.PAY_MOVE_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND pix.SIT_SITE_ID = 'MLB'
        AND pix.ORIGIN_DESTINO = 'OUT-MP'
)
SELECT
    USE_CASE,
    TRANSACTION_STATUS,
    PAYER_BANK_NAME,
    PAYER_DICT_KEY_TYPE,
    TITULARIDAD,
    PAYER_MP_ACCOUNTING,
    COUNT(*) AS qty_transacciones,
    COUNT(DISTINCT CUS_CUST_ID) AS qty_usuarios,
    ROUND(AVG(TPV_PURO_LC), 2) AS monto_promedio_brl,
    COUNTIF(TPV_REFUNDED_LC > 0) AS qty_con_refund
FROM pix_in
GROUP BY 1, 2, 3, 4, 5, 6
ORDER BY qty_transacciones DESC;
```

#### Consulta SQL alternativa — Agregado

**¿Cuándo se usa?** Como visión base total del flujo PIX Money In, sin cruzar con contactos.

```sql
-- Money In - PIX agregado (solo MLB)
SELECT
    DATE_TRUNC(PAY_MOVE_DATE, MONTH) AS period,
    USE_CASE,
    TRANSACTION_STATUS,
    COUNT(*) AS qty_transacciones,
    ROUND(SUM(TPV_PURO_LC), 2) AS tpv_total_brl,
    ROUND(AVG(TPV_PURO_LC), 2) AS monto_promedio_brl
FROM `meli-bi-data.WHOWNER.BT_MP_PIX_ALL`
WHERE PAY_MOVE_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
    AND SIT_SITE_ID = 'MLB'
    AND ORIGIN_DESTINO = 'OUT-MP'
GROUP BY 1, 2, 3
ORDER BY 1, 4 DESC;
```

#### Ejemplo de salida (cruzado)

| USE_CASE | TRANSACTION_STATUS | PAYER_BANK_NAME | PAYER_DICT_KEY_TYPE | TITULARIDAD | qty_transacciones | qty_usuarios | monto_promedio_brl |
|:---------|:------------------|:---------------|:-------------------|:-----------|------------------:|------------:|-----------------:|
| Transfer | approved | Itaú | cpf | terceros | 5200 | 3100 | 250.00 |
| Transfer | approved | Nubank | random | mismo titular | 3800 | 2400 | 180.50 |
| QR | approved | Bradesco | cpf | terceros | 1200 | 890 | 95.00 |
| Transfer | rejected | Itaú | cpf | terceros | 340 | 280 | 520.00 |

---

### Dato 4: Calidad operativa (SLAs)

**¿Para qué sirve?**
Permite entender la salud operativa de las transacciones de Money In de los usuarios que contactaron: si sus transacciones estuvieron fuera de plazo (SLA breach), cuánto tardaron en procesarse, si quedaron estancadas, rechazadas o con errores. Muy útil para diagnosticar fricciones operativas detrás de los CDUs de acreditación y rechazos.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `pesada` (5+ min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `FLOW_NAME` | texto | Nombre del flujo operativo | Filtrar por flujos de Money In |
| `FLOW_MACROPROCESS` | texto | Macroproceso al que pertenece | macroproceso específico |
| `FLOW_SIT_SITE_ID` | texto | Site del flujo | MLA, MLB, MLM |
| `API1_CUS_CUST_ID` | texto | ID del usuario (STRING — requiere CAST) | - |
| `API1_SITE_ID` | texto | Site de la transacción | MLA, MLB, MLM |
| `API1_DATE_CREATED` | datetime | Fecha de creación | - |
| `API1_TOTAL_AMOUNT` | número | Monto total en moneda local | - |
| `API1_STATUS` | texto | Estado en la API principal | estado específico |
| `API1_STATUS_DETAIL` | texto | Detalle del estado | detalle específico |
| `API1_PROVIDER` | texto | Provider/banco asociado | provider específico |
| `FLAG_EFECTIVO` | entero | Si la transacción fue efectiva | 1 = sí, 0 = no |
| `FLAG_ERROR_RATE` | entero | Si hubo error | 1 = sí, 0 = no |
| `FLAG_OUT_OF_TIME` | entero | Fuera de plazo (SLA breach) | 1 = fuera de plazo, 0 = dentro |
| `FLAG_STAGNANT_COUNT` | entero | Transacción estancada | 1 = estancada, 0 = no |
| `FLAG_SCREENING` | entero | Pasó por screening | 1 = sí, 0 = no |
| `FLAG_REJECTED` | entero | Rechazada | 1 = sí, 0 = no |
| `FLAG_CANCELLED` | entero | Cancelada | 1 = sí, 0 = no |
| `FLAG_PENDING` | entero | Pendiente | 1 = sí, 0 = no |
| `FLAG_EXPIRED` | entero | Expirada | 1 = sí, 0 = no |
| `MINS_OUT_OF_TIME` | número | Minutos fuera de plazo | >= 0 |
| `MINS_TPT` | número | Tiempo total de procesamiento (min) | >= 0 |
| `MINS_STAGNANT` | número | Minutos estancada | >= 0 |
| `ORIGIN_BANK_NAME` | texto | Banco de origen | nombre del banco |
| `DESTINATION_BANK_NAME` | texto | Banco de destino | nombre del banco |
| `USER_TYPE` | texto | Tipo de usuario para Andes | `Exclude`, `CA`, `CA Priority`, `Single Player` |
| `MAUS_SEGMENT` | texto | Segmento del usuario | segmento específico |
| `ARCHITECTURE` | texto | Arquitectura de la transacción | arquitectura específica |
| `MP_PROD_ID` | texto | Producto MP | código alfanumérico |
| `TAGS` | texto | Tags de la transacción | tags según mapeo |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `FLAG_EFECTIVO` | `1` | "Transacción completada exitosamente" |
| `FLAG_EFECTIVO` | `0` | "Transacción no completada" |
| `FLAG_OUT_OF_TIME` | `1` | "Se procesó fuera del plazo comprometido (SLA breach)" |
| `FLAG_OUT_OF_TIME` | `0` | "Se procesó dentro del plazo (SLA OK)" |
| `FLAG_STAGNANT_COUNT` | `1` | "Transacción quedó estancada sin avanzar" |
| `FLAG_REJECTED` | `1` | "Transacción rechazada" |
| `FLAG_SCREENING` | `1` | "Transacción pasó por screening/revisión adicional" |
| `USER_TYPE` | `CA` | "Usuario de Cartera Asesorada" |
| `USER_TYPE` | `CA Priority` | "Usuario de Cartera Asesorada Prioritario" |
| `USER_TYPE` | `Single Player` | "Usuario Single Player (autogestión)" |
| `USER_TYPE` | `Exclude` | "Usuario excluido del monitoreo" |

#### Reglas importantes

- El campo de join con `casos_base` es `API1_CUS_CUST_ID` (campo STRING, hacer `CAST(API1_CUS_CUST_ID AS INT64)` al cruzar con `CUS_CUST_ID` numérico).
- Filtrar por `FLOW_MACROPROCESS = 'MI'` para obtener solo flujos de Money In.
- Esta tabla es pesada. Recomendado acotar bien el rango de fechas.
- `MINS_TPT` (tiempo total de procesamiento) es la métrica clave para entender demoras.
- `FLAG_OUT_OF_TIME = 1` con `MINS_OUT_OF_TIME` alto explica por qué un usuario contacta por demora en acreditación.
- Las columnas API2 a API5 representan diferentes etapas del pipeline. Para análisis de CR, API1 suele ser suficiente.

#### Contrato de tabla base

La query usa `casos_base` con los campos estándar. Join principal: `casos_base.CUS_CUST_ID = CAST(andes.API1_CUS_CUST_ID AS INT64)`.

#### Consulta SQL (principal)

```sql
-- Money In - Calidad operativa SLAs (cruzado)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
operaciones AS (
    SELECT
        cb.CUS_CUST_ID,
        andes.FLOW_NAME,
        andes.FLOW_MACROPROCESS,
        andes.API1_DATE_CREATED,
        andes.API1_TOTAL_AMOUNT,
        andes.API1_STATUS,
        andes.API1_STATUS_DETAIL,
        andes.API1_PROVIDER,
        andes.FLAG_EFECTIVO,
        andes.FLAG_ERROR_RATE,
        andes.FLAG_OUT_OF_TIME,
        andes.FLAG_STAGNANT_COUNT,
        andes.FLAG_SCREENING,
        andes.FLAG_REJECTED,
        andes.FLAG_CANCELLED,
        andes.FLAG_PENDING,
        andes.MINS_OUT_OF_TIME,
        andes.MINS_TPT,
        andes.MINS_STAGNANT,
        andes.ORIGIN_BANK_NAME,
        andes.DESTINATION_BANK_NAME
    FROM `meli-bi-data.WHOWNER.BT_MP_ANDES_BC_MODEL_MODELING_HIST` andes
    INNER JOIN ids_unicos cb
        ON CAST(andes.API1_CUS_CUST_ID AS INT64) = cb.CUS_CUST_ID
    WHERE andes.API1_DATE_CREATED BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND andes.FLOW_SIT_SITE_ID = '{SITE}'
        AND andes.FLOW_MACROPROCESS = 'MI'
)
SELECT
    FLOW_NAME,
    API1_STATUS,
    FLAG_EFECTIVO,
    FLAG_OUT_OF_TIME,
    FLAG_REJECTED,
    FLAG_STAGNANT_COUNT,
    COUNT(*) AS qty_operaciones,
    COUNT(DISTINCT CUS_CUST_ID) AS qty_usuarios,
    ROUND(AVG(MINS_TPT), 1) AS avg_mins_procesamiento,
    ROUND(AVG(CASE WHEN FLAG_OUT_OF_TIME = 1 THEN MINS_OUT_OF_TIME END), 1) AS avg_mins_fuera_plazo,
    ROUND(AVG(CASE WHEN FLAG_STAGNANT_COUNT = 1 THEN MINS_STAGNANT END), 1) AS avg_mins_estancada
FROM operaciones
GROUP BY 1, 2, 3, 4, 5, 6
ORDER BY qty_operaciones DESC;
```

#### Consulta SQL alternativa — Agregado

**¿Cuándo se usa?** Para ver la salud operativa general de Money In sin cruzar con contactos específicos.

```sql
-- Money In - SLAs agregado
SELECT
    DATE_TRUNC(API1_DATE_CREATED, MONTH) AS period,
    FLOW_NAME,
    COUNT(*) AS total_operaciones,
    COUNTIF(FLAG_EFECTIVO = 1) AS efectivas,
    COUNTIF(FLAG_OUT_OF_TIME = 1) AS fuera_de_plazo,
    COUNTIF(FLAG_REJECTED = 1) AS rechazadas,
    COUNTIF(FLAG_STAGNANT_COUNT = 1) AS estancadas,
    COUNTIF(FLAG_SCREENING = 1) AS en_screening,
    ROUND(AVG(MINS_TPT), 1) AS avg_mins_procesamiento,
    ROUND(SAFE_DIVIDE(COUNTIF(FLAG_OUT_OF_TIME = 1), COUNT(*)) * 100, 2) AS pct_fuera_plazo,
    ROUND(SAFE_DIVIDE(COUNTIF(FLAG_REJECTED = 1), COUNT(*)) * 100, 2) AS pct_rechazadas
FROM `meli-bi-data.WHOWNER.BT_MP_ANDES_BC_MODEL_MODELING_HIST`
WHERE API1_DATE_CREATED BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
    AND FLOW_SIT_SITE_ID = '{SITE}'
    AND FLOW_MACROPROCESS = 'MI'
GROUP BY 1, 2
ORDER BY 1, 3 DESC;
```

#### Ejemplo de salida (cruzado)

| FLOW_NAME | API1_STATUS | FLAG_EFECTIVO | FLAG_OUT_OF_TIME | qty_operaciones | qty_usuarios | avg_mins_procesamiento | avg_mins_fuera_plazo |
|:----------|:-----------|:-------------|:----------------|---------------:|------------:|----------------------:|--------------------:|
| payin_cvu | approved | 1 | 0 | 6200 | 4100 | 2.3 | - |
| payin_cvu | approved | 1 | 1 | 850 | 620 | 45.7 | 38.2 |
| payin_cvu | rejected | 0 | 0 | 340 | 280 | 1.1 | - |

---

## 4. ¿Cómo se muestra?

**¿Hay columnas que NO hace falta mostrar?**
- Dato 1 (`BT_MP_PAY_PAYMENTS`): No mostrar `PAY_PAYMENT_ID`, `MP_PROD_ID`, `TPV_FLAG` (técnicos). Mostrar: método de pago, estado, cantidad, monto promedio.
- Dato 2 (`BT_MP_PAY_PAYIN`): No mostrar `PYN_APPLICATION_ID`, `PYN_APPLICATION_PREFIX`, `PYN_VERSION`, `PYN_BUILD_VERSION`, `PYN_KVS_VERSION`, `PYN_EXTERNAL_ID`, `PYN_TAGS`, columnas `AUD_*` (auditoría interna). Mostrar: estado, método de pago, montos, errores.
- Dato 3 (`BT_MP_PIX_ALL`): No mostrar `AUD_*`, `CATEGORIFY_ID`, `PRODUCT_ID`, `TRANSACTION_INTENT_ID`, `CCD_BIN_UN_ID`, `EMITENTE_TC`. Mostrar: tipo PIX, banco, llave, titularidad, montos, estado.
- Dato 4 (`BT_MP_ANDES_BC_MODEL_MODELING_HIST`): No mostrar columnas API2-API5 (demasiado granulares), `AUD_*`, `MOV_*`, `PB_BATCH_*`, `DIA_*_HABIL_*`. Mostrar: flujo, flags, tiempos de procesamiento, bancos.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- Money In tiene filtros diferentes por site. Las queries del Dato 1 deben adaptarse según el site (métodos de pago distintos para MLA, MLB, MLM).
- El Dato 3 (PIX) solo aplica para MLB. No ejecutar para otros sites.
- El Dato 4 (SLAs) requiere filtrar por `FLOW_NAME`. Sin este filtro trae todos los flujos de Andes (no solo Money In). Los nombres de flujo deben validarse en producción.
- Los montos están en moneda local de cada site (ARS para MLA, BRL para MLB, MXN para MLM) salvo donde se indique USD.
- Para Dato 2 (`BT_MP_PAY_PAYIN`): excluir `MP_PROD_ID = 'CV83D9OI2KJBVOR0G8IG'` en MLA para no mezclar con el subproducto Dólar (MEP/MULC).

**¿Formato especial?**
- Montos: en moneda local del site, sin conversión a USD salvo que se indique.
- Fechas: zona horaria UTC (BigQuery default). Para análisis con horarios locales, ajustar offset según site.
- Tiempos de procesamiento (`MINS_TPT`, `MINS_OUT_OF_TIME`): en minutos.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-01 | Creación inicial por Emilia Mollerach |
| 2026-03-04 | Migración a formato estandarizado. CTE ids_unicos agregada a queries cruzadas |
