# Consumer Credits - Variables Duras

**Autor**: [Autor original]
**Fecha**: 06 Marzo 2026
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Consumer Credits (`MP_PRODUCT_DETAIL = 'Consumer Credits'`) |
| **Subproducto** | Línea de Consumo (BNPL), Dinero Extra, Préstamo Personal |
| **Sites** | MLA, MLB, MLM |

### ¿De qué trata?

Consumer Credits permite a los usuarios acceder a líneas de crédito para compras en Mercado Libre/Mercado Pago, pagos de servicios, recargas y transferencias. El usuario recibe una línea aprobada y puede tomar créditos dentro de su límite disponible.

### Subproductos / Variantes

- **Línea de Consumo (BNPL)**: Producto base. Permite compras en marketplace ML, tiendas con QR/Link, pagos de servicios, recargas de celular y transporte. `CRD_CREDIT_SUBTYPE = 'CONSUMER'`.
- **Dinero Extra**: Crédito de corto plazo (máx 28 días) como dinero en cuenta. Permite retiros a bancos, transferencias a terceros o uso libre. `CRD_CREDIT_SUBTYPE = 'DINERO_EXTRA'`.
- **Préstamo Personal**: Funcionalidad complementaria, no disponible para todos (depende de oferta por perfil). Mismo uso que Dinero Extra pero a plazos más largos. `flag_personal_loan = 1`.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado de la línea de crédito | Estado actual de la propuesta/línea: aprobada, pausada, cancelada, cerrada. Incluye motivo y flags de subproductos | `BT_MP_CREDITS_PROPOSAL_AUD` + `BT_MP_CREDITS_PROPOSAL_DETAIL` |
| 2 | Crédito activo + historial | Crédito más reciente del usuario: monto, cuotas, estado, tipo (consumo vs personal), antigüedad, Dinero Extra | `BT_MP_CREDITS_CREDIT_DETAIL` + `BT_MP_CREDITS_INSTALLMENT` |
| 3 | Tarjeta de crédito | Si el usuario tiene tarjeta de crédito en Mercado Pago | `BT_CCARD_ACCOUNT` |
| 4 | Tabla consolidada pre-computada | Todo lo anterior en una sola tabla + segmentación (NISE_TAG, FREQUENCY_STAGE). Ventana rolling ~4 meses. | `SBOX_CX_BI_ADS_CORE.TBL_CREDITS_METRICS_CONSUMER` |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado de la línea de crédito

**¿Para qué sirve?**
Permite saber si el usuario tiene una línea de crédito activa, pausada, cancelada o sin historial, y cuál fue el motivo de ese estado al momento del contacto.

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
| `CRD_PROP_AUD_STATUS_ID` | texto | Estado de la línea al día del contacto | `APPROVED`, `PAUSED`, `CANCELLED`, `CLOSED`, `EXPIRED` |
| `CRD_PROP_AUD_STATUS_DETAIL_ID` | texto | Motivo/subestado del estado | Ver tabla de valores abajo |
| `CRD_PROP_AUD_LAST_UPDATED_ID` | datetime | Fecha/hora de última actualización de la propuesta | - |
| `CRD_PROP_AUD_DATE_CREATED_ID` | datetime | Fecha/hora de creación de la propuesta | - |
| `CRD_PROP_AUD_DATE_APPROVED_ID` | datetime | Fecha de aprobación de la línea | - |
| `CRD_CREDIT_TYPE` | texto | Tipo de crédito | `CONSUMER`, `MERCHANT` |
| `CRD_CREDIT_SUBTYPE` | texto | Subtipo dentro de Consumer | `CONSUMER` (línea de consumo), `DINERO_EXTRA` |
| `CRD_PROP_TOTAL_AMOUNT` | número | Límite total de la línea de crédito | moneda local |
| `CRD_PROP_BALANCE` | número | Límite disponible de la línea | moneda local |
| `CRD_OFFER_TYPE` | texto | Tipo de oferta | `PRESCORED`, `OPEN MARKET` |
| `CRD_PROP_MODALITY_ID` | texto | Modalidad de la propuesta | `balance`, `debt_capacity` |
| `flag_personal_loan` | número | Si tiene préstamo personal disponible | `1` = sí, `0` = no |
| `QTD_SUBTYPES` | número | Cantidad de subtipos de crédito del usuario | `1` (solo línea) o `2` (línea + Dinero Extra) |
| `FLAG_DINERO_EXTRA` | número | Si tiene Dinero Extra disponible | `1` = sí, `0` = no |
| `LINEA` | texto | Estado legible de la propuesta (calculado) | `Con línea activa`, `Sin linea`, o valor crudo del status |
| `FECHA_LAST_UPDATE` | texto | Año-mes de última actualización (calculado) | formato `YYYYMM` |
| `FECHA_CREACION_LINEA` | texto | Año-mes de creación de la línea (calculado) | formato `YYYYMM` |

#### ¿Qué significa cada valor?

**`CRD_PROP_AUD_STATUS_ID`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `APPROVED` | "Línea aprobada y activa" |
| `PAUSED` | "Línea pausada (mora temprana o decisión de riesgo)" |
| `CANCELLED` | "Línea cancelada por negocio (mora o riesgo)" |
| `CLOSED` | "Línea cancelada por el usuario" |
| `EXPIRED` | "Tiene/tuvo una nueva propuesta (la anterior expiró)" |

**`CRD_PROP_AUD_STATUS_DETAIL_ID` — Cancelados:**

| Valor técnico | Motivo agrupado |
|:-------------|:----------------|
| `consumers_restriction_auto` | Cancelado por restricción en cuenta |
| `merchants_restriction_auto` | Cancelado por restricción en cuenta |
| `account_tko` | Cancelado por restricción en cuenta |
| `consumers_overdue_90d_auto` | Cancelado por atraso |
| `consumers_overdue_180d_auto` | Cancelado por atraso |
| `credits_overdue_90d_auto` | Cancelado por atraso |
| `merchants_overdue_auto` | Cancelado por atraso |
| `kyc_under_age_auto` | Cancelado por validaciones pendientes KYC |
| `kyc_not_compliance_auto` | Cancelado por validaciones pendientes KYC |
| `cancelled_by_regulations` | Cancelado por validaciones pendientes KYC |
| `auto_enrollment` | Cancelado por motivos confidenciales |
| `debt_auto` | Cancelado por motivos confidenciales |
| `otro` | Cancelado por motivos confidenciales |
| `cross_selling_tc` | Cancelado por motivos confidenciales |
| `proposal_mistake` | Cancelado por motivos confidenciales |
| `consumer_credit_card_auto` | Cancelado por motivos confidenciales |

**`CRD_PROP_AUD_STATUS_DETAIL_ID` — Pausados:**

| Valor técnico | Motivo agrupado |
|:-------------|:----------------|
| `debt_auto` | Pausada por atraso |
| `auto_enrollment` | Pausada por atraso |
| `manually_paused` | Pausada por decisión de negocio/riesgo |
| `consumer_credit_card_auto` | Pausada por TC |
| `outros` | Pausada por otros motivos |

**`CRD_OFFER_TYPE`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `PRESCORED` | "Oferta pre-aprobada por scoring interno" |
| `OPEN MARKET` | "Oferta de mar abierto" |

**`CRD_PROP_MODALITY_ID`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `balance` | "Modalidad balance (límite rotativo)" |
| `debt_capacity` | "Modalidad monto por plazo" |

#### Reglas importantes

- El estado de la línea se obtiene al **día del contacto**: se filtra `CRD_PROP_AUD_LAST_UPDATED_ID <= fecha_caso` y se toma el registro más reciente con `ROW_NUMBER() ORDER BY CRD_PROP_AUD_LAST_UPDATED_ID DESC`.
- Filtrar siempre por `CRD_CREDIT_TYPE = 'CONSUMER'`, `CRD_CREDIT_SUBTYPE = 'CONSUMER'`, `CRD_OFFER_TYPE IN ('PRESCORED', 'OPEN MARKET')`.
- Si `CRD_PROP_AUD_STATUS_ID IS NULL` → el usuario **nunca tuvo línea**.
- `LINEA` es un campo calculado: `APPROVED` → 'Con línea activa', `NULL` → 'Sin linea', otros → valor crudo.
- Un mismo `STATUS_DETAIL_ID` puede aparecer en CANCELLED y PAUSED con significados distintos (ej: `debt_auto`, `auto_enrollment`).

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`. Requiere también `fecha_caso` para filtrar el estado al momento del contacto.

#### Consulta SQL (principal)

```sql
-- Estado de la línea de crédito - Consumer Credits (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),
subtypes AS (
    SELECT
        CUS_CUST_ID_BORROWER,
        COUNT(DISTINCT CRD_CREDIT_SUBTYPE) AS QTD_SUBTYPES,
        MAX(CASE WHEN CRD_CREDIT_SUBTYPE = 'DINERO_EXTRA' THEN 1 ELSE 0 END) AS FLAG_DINERO_EXTRA
    FROM `meli-bi-data.WHOWNER.BT_MP_CREDITS_PROPOSAL_DETAIL`
    WHERE CRD_CREDIT_TYPE = 'CONSUMER'
        AND CRD_PROP_STATUS_ID IN ('APPROVED', 'PAUSED')
        AND CUS_CUST_ID_BORROWER IN (SELECT DISTINCT CUS_CUST_ID FROM casos_base)
    GROUP BY CUS_CUST_ID_BORROWER
),
propuestas AS (
    SELECT
        PROP.CUS_CUST_ID_BORROWER,
        PROP.CRD_PROP_AUD_LAST_UPDATED_ID,
        PROP.CRD_PROP_AUD_DATE_CREATED_ID,
        PROP.CRD_PROP_AUD_STATUS_DETAIL_ID,
        P.CRD_CREDIT_TYPE,
        P.CRD_PROPOSAL_TYPE_DETAIL,
        P.flag_personal_loan,
        P.CRD_OFFER_TYPE,
        PROP.CRD_PROP_AUD_STATUS_ID,
        PROP.CRD_PROP_AUD_DATE_APPROVED_ID,
        PROP.CRD_PROP_MODALITY_ID,
        P.CRD_CREDIT_SUBTYPE,
        P.CRD_PROP_TOTAL_AMOUNT,
        P.CRD_PROP_BALANCE,
        S.QTD_SUBTYPES,
        S.FLAG_DINERO_EXTRA,
        cb.fecha_caso AS RES_END_DATE,
        cb.CAS_CASE_ID,
        ROW_NUMBER() OVER (
            PARTITION BY PROP.CUS_CUST_ID_BORROWER, cb.CAS_CASE_ID
            ORDER BY PROP.CRD_PROP_AUD_LAST_UPDATED_ID DESC
        ) AS rn
    FROM `meli-bi-data.WHOWNER.BT_MP_CREDITS_PROPOSAL_AUD` PROP
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CREDITS_PROPOSAL_DETAIL` P
        ON P.CRD_PROP_ID = PROP.CRD_PROP_ID
        AND P.CRD_CREDIT_TYPE = 'CONSUMER'
        AND P.CRD_CREDIT_SUBTYPE = 'CONSUMER'
    INNER JOIN casos_base cb
        ON cb.CUS_CUST_ID = PROP.CUS_CUST_ID_BORROWER
        AND PROP.CRD_PROP_AUD_LAST_UPDATED_ID <= cb.fecha_caso
    LEFT JOIN subtypes S
        ON S.CUS_CUST_ID_BORROWER = PROP.CUS_CUST_ID_BORROWER
    WHERE PROP.SIT_SITE_ID = '{SITE}'
        AND PROP.CRD_PROP_AUD_DATE_CREATED_ID <= DATETIME('{TO_DATE}')
        AND P.CRD_PROP_ID IS NOT NULL
)
SELECT
    CAS_CASE_ID,
    CUS_CUST_ID_BORROWER AS CUS_CUST_ID,
    CRD_PROP_AUD_STATUS_ID,
    CRD_PROP_AUD_STATUS_DETAIL_ID,
    CRD_CREDIT_TYPE,
    CRD_CREDIT_SUBTYPE,
    CRD_PROP_TOTAL_AMOUNT,
    CRD_PROP_BALANCE,
    flag_personal_loan,
    QTD_SUBTYPES,
    FLAG_DINERO_EXTRA,
    CRD_OFFER_TYPE,
    CRD_PROP_MODALITY_ID,
    CRD_PROP_AUD_DATE_APPROVED_ID,
    CASE
        WHEN CRD_PROP_AUD_STATUS_ID IS NULL THEN 'Sin linea'
        WHEN CRD_PROP_AUD_STATUS_ID = 'APPROVED' THEN 'Con línea activa'
        ELSE CRD_PROP_AUD_STATUS_ID
    END AS LINEA,
    FORMAT_TIMESTAMP('%Y%m', CRD_PROP_AUD_LAST_UPDATED_ID) AS FECHA_LAST_UPDATE,
    FORMAT_TIMESTAMP('%Y%m', CRD_PROP_AUD_DATE_CREATED_ID) AS FECHA_CREACION_LINEA
FROM propuestas
WHERE rn = 1;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | CRD_PROP_AUD_STATUS_ID | CRD_PROP_AUD_STATUS_DETAIL_ID | CRD_PROP_TOTAL_AMOUNT | CRD_PROP_BALANCE | flag_personal_loan | QTD_SUBTYPES | FLAG_DINERO_EXTRA | CRD_OFFER_TYPE | LINEA | FECHA_LAST_UPDATE |
|:------------|:------------|:----------------------|:------------------------------|:---------------------|:----------------|:------------------|:------------|:-----------------|:--------------|:------|:-----------------|
| 433849419 | 113361713 | APPROVED | auto_enrollment | 2025712 | 1037276 | 1 | 2 | 1 | PRESCORED | Con línea activa | 202601 |

---

### Dato 2: Crédito activo + historial

**¿Para qué sirve?**
Permite conocer el crédito más reciente del usuario (monto, cuotas, estado), si es Activation o Repeat, su antigüedad, cantidad total de créditos, y el detalle del último Dinero Extra tomado.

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
| `CRD_CREDIT_ID` | número | ID del crédito más reciente | - |
| `CRD_CREDIT_AMOUNT` | número | Monto del crédito tomado | moneda local |
| `CRD_INST_TOTAL_NUMBER` | número | Cantidad de cuotas del crédito | - |
| `CRD_INST_TOTAL_AMOUNT` | número | Monto total a pagar por cuota | moneda local |
| `CRD_CREDIT_STATUS_ID` | texto | Estado del crédito tomado | `FINISHED`, `ON_TIME`, `OVERDUE`, `CREDITED`, `CANCELLED`, `ANNULLED`, `DEFAULTED`, `PENDING`, `REFINANCED` |
| `CRD_PROP_TOTAL_AMOUNT_AT_CREATION` | número | Monto de la línea al momento de originar | moneda local |
| `CRD_PROP_TOTAL_AMOUNT_USD` | número | Monto de la línea en dólares | USD |
| `FIRST_INST_DUE_DATE` | fecha | Fecha de vencimiento de la primera cuota | - |
| `CRD_CREDIT_CREATION_DT_ID` | datetime | Fecha/hora de originación del crédito | - |
| `FECHA_CREACION_CREDITO` | texto | Año-mes de originación del crédito (calculado) | formato `YYYYMM` |
| `CREDIT_TYPE` | texto | Tipo de crédito legible (calculado) | `Préstamo personal`, `Préstamo de consumo`, `Sin préstamo` |
| `CREDITO_CONSUMER` | texto | Si tiene crédito consumer activo (calculado) | `Tiene CC`, `No Tiene CC` |
| `ACT_REP` | texto | Activation vs Repeat (calculado) | `Activation`, `Repeat` |
| `ANTIGUEDAD_REPEAT` | texto | Antigüedad del repeat (calculado) | `Activation`, `Repeat Nuevo < 2`, `Repeat Nuevo < 4`, `Repeat Nuevo < 12`, `Repeat Antiguo` |
| `CANTIDAD_CREDITOS` | número | Total de créditos tomados por el usuario | - |
| `FECHA_FIRST_CREDIT` | datetime | Fecha de creación del primer crédito | - |
| `FLAG_FIRST_CREDIT` | número | Si ya originó su primer crédito | `1` = sí, `0` = no |
| `CRD_CREDIT_ID_DE` | número | ID del último crédito Dinero Extra | - |
| `CRD_CREDIT_SUBTYPE_DE` | texto | Subtipo del crédito Dinero Extra | siempre `DINERO_EXTRA` |
| `CRD_CREDIT_STATUS_ID_DE` | texto | Estado del crédito Dinero Extra | mismos valores que `CRD_CREDIT_STATUS_ID` |
| `CRD_CREDIT_AMOUNT_DE` | número | Monto tomado del Dinero Extra | moneda local |
| `CRD_CREDIT_TOTAL_AMT_DE` | número | Monto total a pagar por el Dinero Extra | moneda local |
| `CRD_CREDIT_CREATION_DATE_ID_DE` | datetime | Fecha de originación del Dinero Extra | - |
| `CRD_PROP_TOTAL_AMOUNT_DE` | número | Límite disponible en Dinero Extra | moneda local |

#### ¿Qué significa cada valor?

**`CRD_CREDIT_STATUS_ID`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `ON_TIME` | "Crédito al día, pagando normalmente" |
| `OVERDUE` | "Crédito en mora (cuotas atrasadas)" |
| `FINISHED` | "Crédito finalizado (pagó todo)" |
| `CANCELLED` | "Crédito cancelado" |
| `ANNULLED` | "Crédito anulado" |
| `CREDITED` | "Crédito acreditado (dinero entregado, aún no venció primera cuota)" |
| `DEFAULTED` | "Crédito en default (impago severo)" |
| `PENDING` | "Crédito pendiente de acreditación (muy poco frecuente)" |
| `REFINANCED` | "Crédito refinanciado" |

**`ACT_REP`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `Activation` | "Tiene línea de crédito pero no originó su primer crédito" |
| `Repeat` | "Ya tomó al menos 1 crédito" |

**`ANTIGUEDAD_REPEAT`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `Activation` | "No originó crédito aún" |
| `Repeat Nuevo < 2` | "Último crédito hace menos de 2 meses" |
| `Repeat Nuevo < 4` | "Último crédito hace 3-4 meses" |
| `Repeat Nuevo < 12` | "Último crédito hace 5-12 meses" |
| `Repeat Antiguo` | "Último crédito hace más de 12 meses" |

**`CREDIT_TYPE`** (calculado desde `TPV_SEGMENT_GRP`):

| Valor | ¿Qué quiere decir? | `TPV_SEGMENT_GRP` origen |
|:------|:--------------------|:------------------------|
| `Préstamo personal` | "El crédito es un préstamo personal" | `PERSONAL LOAN` |
| `Préstamo de consumo` | "El crédito es de consumo (línea BNPL u otro tipo)" | `ON`, `SP_PRE`, `SP_POST`, `MULTIPLAYER`, `QR`, `OP`, `PIX Transfer`, `PIX Copia e Cola`, `PIX QR`, `POINT DEVICE SALE`, `DINERO_EXTRA`, `OTHERS`, `INSURTECH` |
| `Sin préstamo` | "No tiene crédito activo" | `NULL` |

#### Reglas importantes

- El crédito más reciente se obtiene con `ROW_NUMBER() ORDER BY CRD_CREDIT_CREATION_DT_ID DESC`, filtrado a `CRD_CREDIT_CREATION_DT_ID <= fecha_caso`.
- Solo créditos de los últimos 12 meses (`DATE_SUB(FROM_DATE, INTERVAL 12 MONTH)`).
- Para `CANTIDAD_CREDITOS` y `FLAG_FIRST_CREDIT` se excluyen status `CANCELLED`, `ANNULLED`, `DEFAULTED`, `REFINANCED` y refinanciamientos (`CRD_PROD_DEF_TYPE_ID NOT LIKE '%REFI%'`).
- `CREDITED` es un estado transitorio: el dinero fue acreditado pero aún no venció la primera cuota. Es el 2do más frecuente después de `FINISHED` (~15M registros). No confundir con `ON_TIME`.
- `PENDING` es muy raro (~5K registros) — crédito pendiente de acreditación.
- `CREDITO_CONSUMER` indica si tiene crédito consumer (no confundir con crédito de tarjeta).
- Dinero Extra se trae en paralelo filtrando `CRD_CREDIT_SUBTYPE = 'DINERO_EXTRA'`, también el más reciente por `ROW_NUMBER()`.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`. Requiere `fecha_caso` para filtrar créditos al momento del contacto.

#### Consulta SQL (principal)

```sql
-- Crédito activo + historial + Dinero Extra - Consumer Credits (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),
-- Crédito más reciente (Consumer, excluyendo Dinero Extra)
creditos_pre AS (
    SELECT
        CRED.CUS_CUST_ID_BORROWER,
        CRED.CRD_CREDIT_CREATION_DT_ID,
        CRED.TPV_SEGMENT_GRP,
        CRED.CRD_CREDIT_AMOUNT,
        CRED.CRD_PROP_TOTAL_AMOUNT_AT_CREATION,
        CRED.CRD_PROP_TOTAL_AMOUNT_USD,
        CRED.FIRST_INST_DUE_DATE,
        CRED.CRD_CREDIT_SUBTYPE,
        CRED.CRD_CREDIT_ID,
        CRED.CRD_CREDIT_STATUS_ID,
        cb.fecha_caso AS RES_END_DATE,
        cb.CAS_CASE_ID,
        ROW_NUMBER() OVER (
            PARTITION BY CRED.CUS_CUST_ID_BORROWER, cb.CAS_CASE_ID
            ORDER BY CRED.CRD_CREDIT_CREATION_DT_ID DESC
        ) AS rn
    FROM `meli-bi-data.WHOWNER.BT_MP_CREDITS_CREDIT_DETAIL` CRED
    INNER JOIN casos_base cb
        ON cb.CUS_CUST_ID = CRED.CUS_CUST_ID_BORROWER
        AND CRED.CRD_CREDIT_CREATION_DT_ID <= cb.fecha_caso
    WHERE CRED.CRD_CREDIT_TYPE = 'CONSUMER'
        AND CRED.SIT_SITE_ID = '{SITE}'
        AND CRED.CRD_CREDIT_CREATION_DT_ID >= DATETIME(DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH))
        AND CRED.CRD_CREDIT_CREATION_DT_ID <= DATETIME('{TO_DATE}')
),
creditos_dedup AS (
    SELECT
        D.*,
        inst.CRD_INST_TOTAL_NUMBER,
        inst.CRD_INST_TOTAL_AMOUNT
    FROM creditos_pre D
    LEFT JOIN (
        SELECT
            CRD_CREDIT_ID,
            MAX(CRD_INST_NUMBER) AS CRD_INST_TOTAL_NUMBER,
            MAX(CRD_INST_TOTAL_AMOUNT) AS CRD_INST_TOTAL_AMOUNT
        FROM `meli-bi-data.WHOWNER.BT_MP_CREDITS_INSTALLMENT`
        WHERE CRD_INST_PAYMENT_DT_ID >= DATETIME(DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH))
            OR CRD_INST_PAYMENT_DT_ID IS NULL
        GROUP BY CRD_CREDIT_ID
    ) inst ON D.CRD_CREDIT_ID = inst.CRD_CREDIT_ID
    WHERE D.rn = 1
),
-- Totales + first credit
creditos_totales AS (
    SELECT
        CRED.CUS_CUST_ID_BORROWER,
        cb.CAS_CASE_ID,
        COUNT(DISTINCT CRED.CRD_CREDIT_ID) AS CANTIDAD_CREDITOS,
        MAX(CASE WHEN CRED.FLAG_FST_CRED = 1 THEN CRED.CRD_CREDIT_CREATION_DATE_ID END) AS FECHA_FIRST_CREDIT,
        MAX(COALESCE(CRED.FLAG_FST_CRED, 0)) AS FLAG_FIRST_CREDIT
    FROM `meli-bi-data.WHOWNER.BT_MP_CREDITS_CREDIT_DETAIL` CRED
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_CREDITS_PRODUCT_DEF` DEF
        ON CRED.CRD_PROD_DEF_ID = DEF.CRD_PROD_DEF_ID
    INNER JOIN casos_base cb
        ON cb.CUS_CUST_ID = CRED.CUS_CUST_ID_BORROWER
    WHERE CRED.CRD_CREDIT_STATUS_ID NOT IN ('CANCELLED', 'ANNULLED', 'DEFAULTED', 'REFINANCED')
        AND UPPER(DEF.CRD_PROD_DEF_TYPE_ID) NOT LIKE '%REFI%'
        AND CRED.CRD_CREDIT_TYPE = 'CONSUMER'
        AND CRED.SIT_SITE_ID = '{SITE}'
        AND CRED.CRD_CREDIT_CREATION_DT_ID >= DATETIME(DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH))
    GROUP BY CRED.CUS_CUST_ID_BORROWER, cb.CAS_CASE_ID
),
-- Dinero Extra más reciente
dinero_extra AS (
    SELECT
        cb.CUS_CUST_ID,
        cb.CAS_CASE_ID,
        a.CRD_CREDIT_ID,
        a.CRD_CREDIT_SUBTYPE,
        a.CRD_CREDIT_STATUS_ID,
        a.CRD_CREDIT_AMOUNT,
        a.CRD_CREDIT_TOTAL_AMT,
        a.CRD_CREDIT_CREATION_DATE_ID,
        P.CRD_PROP_TOTAL_AMOUNT,
        ROW_NUMBER() OVER (
            PARTITION BY a.CUS_CUST_ID_BORROWER, cb.CAS_CASE_ID
            ORDER BY a.CRD_CREDIT_CREATION_DT_ID DESC
        ) AS rn
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CREDITS_CREDIT_DETAIL` a
        ON a.CUS_CUST_ID_BORROWER = cb.CUS_CUST_ID
        AND a.CRD_CREDIT_CREATION_DT_ID <= DATETIME(cb.fecha_caso)
        AND a.CRD_CREDIT_TYPE = 'CONSUMER'
        AND a.CRD_CREDIT_SUBTYPE = 'DINERO_EXTRA'
        AND a.SIT_SITE_ID = '{SITE}'
        AND a.CRD_CREDIT_CREATION_DT_ID >= DATETIME(DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH))
        AND a.CRD_CREDIT_CREATION_DT_ID <= DATETIME('{TO_DATE}')
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CREDITS_PROPOSAL_DETAIL` P
        ON P.CRD_PROP_ID = a.CRD_PROP_ID
        AND P.CRD_PROP_CREATION_DATE_ID >= DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH)
)
SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    -- Crédito activo
    CASE
        WHEN PS.TPV_SEGMENT_GRP = 'PERSONAL LOAN' THEN 'Préstamo personal'
        WHEN PS.TPV_SEGMENT_GRP IS NULL THEN 'Sin préstamo'
        ELSE 'Préstamo de consumo'
    END AS CREDIT_TYPE,
    PS.CRD_CREDIT_ID,
    PS.CRD_CREDIT_AMOUNT,
    PS.CRD_INST_TOTAL_NUMBER,
    PS.CRD_INST_TOTAL_AMOUNT,
    PS.CRD_CREDIT_STATUS_ID,
    PS.CRD_PROP_TOTAL_AMOUNT_AT_CREATION,
    PS.CRD_PROP_TOTAL_AMOUNT_USD,
    PS.FIRST_INST_DUE_DATE,
    PS.CRD_CREDIT_CREATION_DT_ID,
    FORMAT_TIMESTAMP('%Y%m', PS.CRD_CREDIT_CREATION_DT_ID) AS FECHA_CREACION_CREDITO,
    CASE
        WHEN DATE(PS.CRD_CREDIT_CREATION_DT_ID) IS NOT NULL THEN 'Tiene CC'
        ELSE 'No Tiene CC'
    END AS CREDITO_CONSUMER,
    CASE
        WHEN PS.CUS_CUST_ID_BORROWER IS NULL THEN 'Activation'
        WHEN PS.CUS_CUST_ID_BORROWER IS NOT NULL THEN 'Repeat'
        ELSE ''
    END AS ACT_REP,
    CASE
        WHEN DATE_DIFF(DATE('{TO_DATE}'), DATE(PS.CRD_CREDIT_CREATION_DT_ID), MONTH) < 0 THEN 'Repeat Nuevo < 0'
        WHEN DATE_DIFF(DATE('{TO_DATE}'), DATE(PS.CRD_CREDIT_CREATION_DT_ID), MONTH) BETWEEN 0 AND 2 THEN 'Repeat Nuevo < 2'
        WHEN DATE_DIFF(DATE('{TO_DATE}'), DATE(PS.CRD_CREDIT_CREATION_DT_ID), MONTH) BETWEEN 3 AND 4 THEN 'Repeat Nuevo < 4'
        WHEN DATE_DIFF(DATE('{TO_DATE}'), DATE(PS.CRD_CREDIT_CREATION_DT_ID), MONTH) BETWEEN 5 AND 12 THEN 'Repeat Nuevo < 12'
        WHEN DATE(PS.CRD_CREDIT_CREATION_DT_ID) IS NULL THEN 'Activation'
        ELSE 'Repeat Antiguo'
    END AS ANTIGUEDAD_REPEAT,
    -- Totales
    COMB.CANTIDAD_CREDITOS,
    COMB.FECHA_FIRST_CREDIT,
    COALESCE(COMB.FLAG_FIRST_CREDIT, 0) AS FLAG_FIRST_CREDIT,
    -- Dinero Extra
    DE.CRD_CREDIT_ID AS CRD_CREDIT_ID_DE,
    DE.CRD_CREDIT_SUBTYPE AS CRD_CREDIT_SUBTYPE_DE,
    DE.CRD_PROP_TOTAL_AMOUNT AS CRD_PROP_TOTAL_AMOUNT_DE,
    DE.CRD_CREDIT_STATUS_ID AS CRD_CREDIT_STATUS_ID_DE,
    DE.CRD_CREDIT_AMOUNT AS CRD_CREDIT_AMOUNT_DE,
    DE.CRD_CREDIT_TOTAL_AMT AS CRD_CREDIT_TOTAL_AMT_DE,
    DE.CRD_CREDIT_CREATION_DATE_ID AS CRD_CREDIT_CREATION_DATE_ID_DE
FROM casos_base cb
LEFT JOIN creditos_dedup PS
    ON PS.CUS_CUST_ID_BORROWER = cb.CUS_CUST_ID AND PS.CAS_CASE_ID = cb.CAS_CASE_ID
LEFT JOIN creditos_totales COMB
    ON COMB.CUS_CUST_ID_BORROWER = cb.CUS_CUST_ID AND COMB.CAS_CASE_ID = cb.CAS_CASE_ID
LEFT JOIN (SELECT * FROM dinero_extra WHERE rn = 1) DE
    ON DE.CUS_CUST_ID = cb.CUS_CUST_ID AND DE.CAS_CASE_ID = cb.CAS_CASE_ID;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | CREDIT_TYPE | CRD_CREDIT_AMOUNT | CRD_INST_TOTAL_NUMBER | CRD_CREDIT_STATUS_ID | CREDITO_CONSUMER | ACT_REP | ANTIGUEDAD_REPEAT | CANTIDAD_CREDITOS | FLAG_FIRST_CREDIT | CRD_CREDIT_ID_DE | CRD_CREDIT_AMOUNT_DE | CRD_CREDIT_STATUS_ID_DE |
|:------------|:------------|:-----------|:------------------|:---------------------|:---------------------|:----------------|:--------|:-----------------|:-----------------|:-----------------|:----------------|:---------------------|:-----------------------|
| 433849419 | 113361713 | Préstamo personal | 1300000 | 12 | ON_TIME | Tiene CC | Repeat | Repeat Nuevo < 2 | 133 | 1 | 1236878622 | 100000 | FINISHED |

---

### Dato 3: Tarjeta de crédito del usuario

**¿Para qué sirve?**
Permite saber si el usuario tiene tarjeta de crédito en Mercado Pago, lo cual puede influir en su experiencia con Consumer Credits (cross-selling TC, pausas por TC, etc.).

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `TC_CREACION` | fecha | Fecha de creación de la tarjeta de crédito | fecha o NULL |
| `TC` | texto | Si el usuario tiene tarjeta de crédito (calculado) | `Tiene TC`, `No Tiene TC` |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `TC` | `Tiene TC` | "El usuario tiene tarjeta de crédito en Mercado Pago" |
| `TC` | `No Tiene TC` | "El usuario no tiene tarjeta de crédito" |

#### Reglas importantes

- Si `TC_CREACION IS NULL` → el usuario no tiene tarjeta de crédito.
- Se toma la tarjeta más reciente con `ROW_NUMBER() ORDER BY CCARD_ACCOUNT_CREATION_DT DESC`, filtrada a `CCARD_ACCOUNT_CREATION_DT <= fecha_caso`.
- Solo tarjetas de los últimos 12 meses.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Tarjeta de crédito - Consumer Credits (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),
tc_data AS (
    SELECT
        C.CUS_CUST_ID,
        cb.CAS_CASE_ID,
        DATE(C.CCARD_ACCOUNT_CREATION_DT) AS TC_CREACION,
        ROW_NUMBER() OVER (
            PARTITION BY C.CUS_CUST_ID, cb.CAS_CASE_ID
            ORDER BY C.CCARD_ACCOUNT_CREATION_DT DESC
        ) AS rn
    FROM `meli-bi-data.WHOWNER.BT_CCARD_ACCOUNT` C
    INNER JOIN casos_base cb
        ON cb.CUS_CUST_ID = C.CUS_CUST_ID
        AND C.CCARD_ACCOUNT_CREATION_DT <= cb.fecha_caso
    WHERE C.CCARD_ACCOUNT_CREATION_DT >= DATETIME(DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 12 MONTH))
        AND C.CCARD_ACCOUNT_CREATION_DT <= DATETIME('{TO_DATE}')
)
SELECT
    CAS_CASE_ID,
    CUS_CUST_ID,
    TC_CREACION,
    CASE
        WHEN TC_CREACION IS NOT NULL THEN 'Tiene TC'
        ELSE 'No Tiene TC'
    END AS TC
FROM tc_data
WHERE rn = 1;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | TC_CREACION | TC |
|:------------|:------------|:-----------|:---|
| 433849419 | 113361713 | NULL | No Tiene TC |

---

### Dato 4: Tabla consolidada pre-computada (TBL_CREDITS_METRICS_CONSUMER)

**¿Para qué sirve?**
Alternativa optimizada a ejecutar Datos 1+2+3 por separado. Pre-une contactos + estado de línea + crédito activo + TC + Dinero Extra en una sola tabla. Incluye además variables de segmentación de usuario (loyalty, engagement) no disponibles en los otros datos.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `no` |

> ⚠️ **Cobertura temporal**: ventana rolling de ~4 meses. A la fecha de documentación cubre Dic 2025 – Mar 2026. Verificar cobertura antes de usar para períodos fuera de ese rango.
> ⚠️ **`CANT_CASES`** es tipo STRING — contiene el conteo ponderado por PRODUCT_MIX. Castear a FLOAT64 si se necesita operar numéricamente.
> ⚠️ **`METODOLOGIA`** — flag numérico con valores 1-5. Significado pendiente de confirmar con el equipo owner de la tabla.

#### Columnas adicionales (no disponibles en Datos 1-3)

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `NISE_TAG` | texto | Tier de fidelidad del usuario en MP | `BRONZE`, `SILVER`, `GOLD`, `PLATINUM`, NULL |
| `FREQUENCY_STAGE` | texto | Etapa de engagement/frecuencia de uso | `POWER USER`, `CORE`, `CASUAL`, `NEW`, `HABIT`, `LATE HABIT`, `NOT HABIT`, `NOT LATE HABIT`, `NA` |
| `DIA_CONTACTO` | texto | Día del mes del contacto (formato `DD`) | `01`–`31` |
| `METODOLOGIA` | número | Flag metodológico (significado pendiente de confirmar) | `1`, `2`, `3`, `4`, `5` |
| `CRD_PROP_BALANCE_ACTUAL` | texto | Límite disponible actual de la línea (puede diferir de `CRD_PROP_BALANCE`) | moneda local como STRING |
| `AUD_INS_DTTM` | timestamp | Fecha/hora de inserción del registro en la tabla | — |
| `AUD_UPD_DTTM` | timestamp | Fecha/hora de última actualización del registro | — |

#### Consulta SQL (principal)

```sql
-- Tabla consolidada Consumer Credits (sin casos_base — autocontenida)
SELECT
    CAS_CASE_ID,
    CUS_CUST_ID,
    FIRST_OUTGOING_CASE_DATE,
    SIT_SITE_ID,
    CDU,
    SUB_CDU,
    -- Estado de línea
    CRD_PROP_AUD_STATUS_ID,
    LINEA,
    CRD_PROP_AUD_STATUS_DETAIL_ID,
    CRD_PROP_TOTAL_AMOUNT,
    CRD_PROP_BALANCE_ACTUAL,
    FLAG_PERSONAL_LOAN,
    QTD_SUBTYPES,
    FLAG_DINERO_EXTRA,
    CRD_OFFER_TYPE,
    CRD_PROP_MODALITY_ID,
    FECHA_LAST_UPDATE,
    FECHA_CREACION_LINEA,
    -- Crédito activo
    CREDIT_TYPE,
    CRD_CREDIT_STATUS_ID,
    CREDITO_CONSUMER,
    ACT_REP,
    ANTIGUEDAD_REPEAT,
    CRD_CREDIT_AMOUNT,
    CRD_INST_TOTAL_NUMBER,
    CRD_INST_TOTAL_AMOUNT,
    FECHA_CREACION_CREDITO,
    -- Historial
    CANTIDAD_CREDITOS,
    FLAG_FIRST_CREDIT,
    -- TC
    TC,
    -- Dinero Extra
    CRD_CREDIT_STATUS_ID_DE,
    CRD_CREDIT_AMOUNT_DE,
    CRD_PROP_TOTAL_AMOUNT_DE,
    -- Segmentación adicional
    NISE_TAG,
    FREQUENCY_STAGE,
    DIA_CONTACTO,
    CAST(CANT_CASES AS FLOAT64) AS CANT_CASES
FROM `meli-bi-data.SBOX_CX_BI_ADS_CORE.TBL_CREDITS_METRICS_CONSUMER`
WHERE FIRST_OUTGOING_CASE_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
    AND SIT_SITE_ID = '{SITE}';
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | LINEA | CRD_PROP_AUD_STATUS_ID | ACT_REP | ANTIGUEDAD_REPEAT | NISE_TAG | FREQUENCY_STAGE | TC |
|:------------|:------------|:------|:-----------------------|:--------|:-----------------|:---------|:----------------|:---|
| 433849419 | 113361713 | Con línea activa | APPROVED | Repeat | Repeat Nuevo < 2 | SILVER | POWER USER | No Tiene TC |

---

## 4. ¿Cómo se muestra?

> **Tabla alternativa consolidada**: Existe una tabla pre-computada en sandbox que consolida las métricas de Consumer Credits:
> ```
> meli-bi-data.SBOX_CX_BI_ADS_CORE.TBL_CREDITS_METRICS_CONSUMER
> ```
> Puede usarse como alternativa a las queries de Dato 1 y Dato 2 si el equipo confirma que está actualizada y contiene las mismas columnas. Pendiente de documentación de columnas y frecuencia de actualización.

**¿Hay columnas que NO hace falta mostrar?**
Ocultar IDs internos (`CRD_CREDIT_ID`, `CRD_CREDIT_ID_DE`, `CRD_PROP_ID`) salvo que se necesiten para un caso puntual. Ocultar `CRD_PROPOSAL_TYPE_DETAIL` (siempre NULL). Ocultar `CRD_CREDIT_SUBTYPE_DE` (siempre `DINERO_EXTRA`).

**¿Hay alguna nota o contexto importante para entender estos datos?**
- Los montos están en moneda local de cada site (ARS, BRL, MXN).
- `LINEA` y `ACT_REP` son los campos más relevantes para entender la situación del usuario: primero verificar si tiene línea activa, luego si ya tomó crédito.
- Un usuario puede tener línea activa (`APPROVED`) pero no haber tomado ningún crédito (`Activation`).
- Un mismo `STATUS_DETAIL_ID` (ej: `debt_auto`) puede significar cosas distintas según si el status es `CANCELLED` o `PAUSED`.
- `CANTIDAD_CREDITOS` excluye cancelados/anulados/defaulted/refinanciados — representa créditos "válidos".
- Dinero Extra tiene un ciclo de vida corto (máx 28 días); puede estar `FINISHED` rápidamente.

**¿Formato especial?**
Fechas en zona horaria del site. Montos en moneda local (sin conversión). `FECHA_LAST_UPDATE` y `FECHA_CREACION_LINEA` están en formato `YYYYMM`.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-06 | Creación inicial. Migración a formato estandarizado desde documento original |
| 2026-03-30 | Agregado `FECHA_CREACION_CREDITO` y `CRD_CREDIT_SUBTYPE_DE`. Dato 4: `TBL_CREDITS_METRICS_CONSUMER` documentada con discovery BQ (schema + valores de NISE_TAG, FREQUENCY_STAGE, METODOLOGIA) |
