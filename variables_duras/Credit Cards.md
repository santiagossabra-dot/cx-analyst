# Credit Cards - Variables Duras

**Autor**: —
**Fecha**: 2026-03-30
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Credit Cards (`MP_PRODUCT = 'Credit Cards'`) |
| **Subproducto** | Tarjeta de Crédito |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

La Tarjeta de Crédito Mercado Pago es una línea de crédito asignada que el usuario puede usar total o parcialmente para compras presenciales u online, mediante tarjeta física innominada o tarjeta virtual con CVV (que puede ser dinámico). Los consumos se registran en un resumen mensual con fecha de cierre y vencimiento. Hay dos tipos de cuenta: **Full** (límite tradicional por scoring) y **Micro TC** (límite inicial bajo con sistema de desafíos para construir historial crediticio).

### Tipos de producto por site (`CCARD_PROD_ID`)

| Site | CCARD_PROD_ID | Nombre |
|:-----|:-------------|:-------|
| MLB | 1 | Full |
| MLB | 4 | PJ (Persona Jurídica) |
| MLB | 5 | Micro |
| MLM | 2 | Full |
| MLM | 6 | Express |
| MLM | 7 | Micro |

> ⚠️ **Overlimit** solo disponible para Full y PJ en MLB. Micro TC NO tiene overlimit.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado de cuenta y límites | Tipo de producto, estado de la cuenta, límite total/disponible/consumido, overlimit asignado y consumido | `BT_CCARD_ACCOUNT` + `BT_CCARD_MONZA_LIMITS_HISTORY` |
| 2 | Oferta de upsell activa | Si el usuario tiene una oferta de aumento de límite disponible, su estado y monto | `BT_CCARD_LIMIT_OFFER_HISTORY` |
| 3 | Elegibilidad / Killers upsell | Por qué el usuario NO es elegible para un aumento de límite (solo si está bloqueado) | `BT_CCARD_ELIGIBILITY_ENGINE` |
| 4 | Emisión automática de tarjeta | Si la tarjeta del usuario fue emitida automáticamente o no, y cuándo fue creada la cuenta | `BT_CCARD_MONZA_AUTO_ISSUANCE_MLB` |

> ⚠️ **Pendientes de documentar** (no encontrados en repo-tc):
> - Detalle de transacción por la que contacta → ver `BT_DBT_TRANSACTIONS` o `BT_MP_PAY_PAYMENTS` (TBD)
> - Deuda y factura (fecha cierre/vto, días de mora, revolving, parcelamento, débito automático)
> - Estado de tarjeta física (en preparación / en camino / entregada)
> - Método de validación (Tap4 / CVV Dinámico)

---

## 3. Detalle de cada dato

---

### Dato 1: Estado de cuenta y límites

**¿Para qué sirve?**
Permite saber si el usuario tiene una cuenta activa, qué tipo de tarjeta tiene (Full/Micro/PJ), cuál es su límite total y disponible, si tiene overlimit asignado y si lo está usando. Es el dato base para cualquier análisis de CR de Credit Cards.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CCARD_ACCOUNT_ID` | número | ID único de la cuenta de tarjeta | — |
| `CCARD_PROD_ID` | número | ID del tipo de producto | Ver tabla de tipos de producto arriba |
| `PRODUCT_TYPE` | texto | Nombre legible del producto (calculado) | `Full`, `PJ`, `Micro`, `Express` |
| `CCARD_ACCOUNT_STATUS` | texto | Estado de la cuenta | `active`, `cancelled`, `pre_cancelled`, `pending`, `waiting_opt_in` |
| `CCARD_ACCOUNT_CREATION_DT` | datetime | Fecha de creación de la cuenta | — |
| `CCARD_LIMIT_GLOBAL_TOT_AMT_LC` | número | Límite total asignado | Moneda local |
| `CCARD_LIMIT_GLOBAL_AVAIL_AMT_LC` | número | Límite disponible (sin considerar OL) | Moneda local |
| `CCARD_LIMIT_GLOBAL_CURR_AVAIL_AMT_LC` | número | Límite disponible actual (incluyendo OL si aplica) | Moneda local |
| `CCARD_LIMIT_CONSUMPTION_AMT_LC` | número | Monto consumido del límite | Moneda local |
| `CCARD_LIMIT_OL_ASSIGNED_AMT_LC` | número | Monto de overlimit asignado | Moneda local, 0 = sin OL |
| `CCARD_LIMIT_OL_CONSUMED_AMT_LC` | número | Monto de overlimit consumido | Moneda local, 0 = no usó OL |
| `UTILIZATION_PCT` | número | % de utilización del límite (calculado) | 0–100+ |
| `FLAG_LIMITE_AGOTADO` | número | Si el límite disponible es ≤ 0 (calculado) | `1` = agotado, `0` = disponible |
| `FLAG_OL_DISPONIBLE` | número | Si tiene overlimit asignado (calculado) | `1` = sí, `0` = no |
| `FLAG_OL_CONSUMIDO` | número | Si usó overlimit (calculado) | `1` = sí, `0` = no |
| `CCARD_LIMIT_OPERATION_STATUS` | texto | Estado de la operación de límite | `approved`, etc. |

#### ¿Qué significa cada valor?

**`CCARD_ACCOUNT_STATUS`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `active` | Cuenta activa, funcionando normalmente |
| `cancelled` | Cuenta cancelada |
| `pre_cancelled` | Cuenta en proceso de cancelación |
| `pending` | Cuenta pendiente de activación |
| `waiting_opt_in` | Esperando aceptación del usuario (ej: emisión automática) |

#### Reglas importantes

- `BT_CCARD_MONZA_LIMITS_HISTORY` es una tabla particionada por `FROM_DATE` — para el estado al momento del contacto, filtrar por `FROM_DATE = fecha_caso`.
- `CCARD_LIMIT_GLOBAL_CURR_AVAIL_AMT_LC` incluye el overlimit; `CCARD_LIMIT_GLOBAL_AVAIL_AMT_LC` no lo incluye. Usar el primero para saber el disponible real actual.
- **No filtrar por `ENABLED_FLAG`** en análisis histórico — solo usar para snapshots actuales.
- **Overlimit solo aplica para Full y PJ** (MLB). Micro TC no tiene OL disponible.
- Utilización alta (>70%) es señal de usuario en riesgo de contactar por límite.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Estado de cuenta y límites - Credit Cards (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),

cuenta AS (
    SELECT
        acc.CUS_CUST_ID,
        acc.ccard_account_id AS CCARD_ACCOUNT_ID,
        acc.sit_site_id,
        acc.CCARD_PROD_ID,
        CASE
            WHEN acc.sit_site_id = 'MLB' THEN
                CASE acc.CCARD_PROD_ID
                    WHEN 1 THEN 'Full'
                    WHEN 4 THEN 'PJ'
                    WHEN 5 THEN 'Micro'
                    ELSE 'Unknown'
                END
            WHEN acc.sit_site_id = 'MLM' THEN
                CASE acc.CCARD_PROD_ID
                    WHEN 2 THEN 'Full'
                    WHEN 6 THEN 'Express'
                    WHEN 7 THEN 'Micro'
                    ELSE 'Unknown'
                END
            ELSE CAST(acc.CCARD_PROD_ID AS STRING)
        END AS PRODUCT_TYPE,
        acc.CCARD_ACCOUNT_STATUS,
        acc.CCARD_ACCOUNT_CREATION_DT
    FROM `meli-bi-data.WHOWNER.BT_CCARD_ACCOUNT` acc
    INNER JOIN casos_base cb ON acc.CUS_CUST_ID = cb.CUS_CUST_ID
    WHERE acc.sit_site_id = '{SITE}'
),

limites AS (
    SELECT
        lim.CUS_CUST_ID,
        lim.CCARD_ACCOUNT_ID,
        lim.CCARD_LIMIT_GLOBAL_TOT_AMT_LC,
        lim.CCARD_LIMIT_GLOBAL_AVAIL_AMT_LC,
        lim.CCARD_LIMIT_GLOBAL_CURR_AVAIL_AMT_LC,
        lim.CCARD_LIMIT_CONSUMPTION_AMT_LC,
        lim.CCARD_LIMIT_OL_ASSIGNED_AMT_LC,
        lim.CCARD_LIMIT_OL_CONSUMED_AMT_LC,
        lim.CCARD_LIMIT_OPERATION_STATUS,
        ROUND(
            lim.CCARD_LIMIT_CONSUMPTION_AMT_LC * 100.0 /
            NULLIF(lim.CCARD_LIMIT_GLOBAL_TOT_AMT_LC, 0), 2
        ) AS UTILIZATION_PCT,
        CASE WHEN lim.CCARD_LIMIT_GLOBAL_CURR_AVAIL_AMT_LC <= 0 THEN 1 ELSE 0 END AS FLAG_LIMITE_AGOTADO,
        CASE WHEN lim.CCARD_LIMIT_OL_ASSIGNED_AMT_LC > 0 THEN 1 ELSE 0 END AS FLAG_OL_DISPONIBLE,
        CASE WHEN lim.CCARD_LIMIT_OL_CONSUMED_AMT_LC > 0 THEN 1 ELSE 0 END AS FLAG_OL_CONSUMIDO
    FROM `meli-bi-data.WHOWNER.BT_CCARD_MONZA_LIMITS_HISTORY` lim
    INNER JOIN casos_base cb
        ON lim.CUS_CUST_ID = cb.CUS_CUST_ID
        AND lim.FROM_DATE = cb.fecha_caso
    WHERE lim.SIT_SITE_ID = '{SITE}'
)

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    c.CCARD_ACCOUNT_ID,
    c.CCARD_PROD_ID,
    c.PRODUCT_TYPE,
    c.CCARD_ACCOUNT_STATUS,
    c.CCARD_ACCOUNT_CREATION_DT,
    l.CCARD_LIMIT_GLOBAL_TOT_AMT_LC,
    l.CCARD_LIMIT_GLOBAL_AVAIL_AMT_LC,
    l.CCARD_LIMIT_GLOBAL_CURR_AVAIL_AMT_LC,
    l.CCARD_LIMIT_CONSUMPTION_AMT_LC,
    l.CCARD_LIMIT_OL_ASSIGNED_AMT_LC,
    l.CCARD_LIMIT_OL_CONSUMED_AMT_LC,
    l.UTILIZATION_PCT,
    l.FLAG_LIMITE_AGOTADO,
    l.FLAG_OL_DISPONIBLE,
    l.FLAG_OL_CONSUMIDO,
    l.CCARD_LIMIT_OPERATION_STATUS
FROM casos_base cb
LEFT JOIN cuenta c ON c.CUS_CUST_ID = cb.CUS_CUST_ID
LEFT JOIN limites l ON l.CUS_CUST_ID = cb.CUS_CUST_ID AND l.CCARD_ACCOUNT_ID = c.CCARD_ACCOUNT_ID
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | PRODUCT_TYPE | CCARD_ACCOUNT_STATUS | CCARD_LIMIT_GLOBAL_TOT_AMT_LC | UTILIZATION_PCT | FLAG_LIMITE_AGOTADO | FLAG_OL_DISPONIBLE | FLAG_OL_CONSUMIDO |
|:------------|:------------|:-------------|:---------------------|------------------------------:|----------------:|:-------------------:|:------------------:|:-----------------:|
| 123456789 | 987654321 | Full | active | 15000.00 | 82.5 | 0 | 1 | 0 |
| 123456790 | 111222333 | Micro | active | 2000.00 | 100.0 | 1 | 0 | 0 |

---

### Dato 2: Oferta de upsell activa

**¿Para qué sirve?**
Permite saber si el usuario tiene una oferta de aumento de límite disponible, en qué estado está (pendiente, aceptada, rechazada, expirada) y por cuánto monto. Útil cuando el usuario contacta consultando por su límite o por una oferta que recibió.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CCARD_LIMIT_OFFER_ID` | número | ID único de la oferta de límite | — |
| `CCARD_LIMIT_OFFER_TYPE` | texto | Tipo de oferta | `upsell`, otros |
| `CCARD_LIMIT_OFFER_STATUS` | texto | Estado de la oferta | `completed`, `rejected`, `expired`, `pending` |
| `CCARD_LIMIT_OFFER_CREDIT` | número | Monto del aumento ofrecido | Moneda local |
| `FROM_DATE` | fecha | Fecha desde la que está disponible la oferta | — |

#### ¿Qué significa cada valor?

**`CCARD_LIMIT_OFFER_STATUS`:**

| Valor | ¿Qué quiere decir? | Benchmark |
|:------|:--------------------|:----------|
| `completed` | Oferta aceptada por el usuario | Target: >20% |
| `rejected` | Oferta rechazada activamente | Ideal: <30% |
| `expired` | Oferta expirada sin respuesta (fricción) | Alerta: >40% |
| `pending` | Oferta disponible, usuario aún no respondió | — |

#### Reglas importantes

- Filtrar por `LOWER(CCARD_LIMIT_OFFER_TYPE) = 'upsell'` — el campo puede tener distintos casings.
- Un usuario puede tener múltiples ofertas históricas — tomar la más reciente por `FROM_DATE DESC`.
- Si `CCARD_LIMIT_OFFER_STATUS = 'expired'` con alta frecuencia → indica fricción en el flujo de aceptación.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID` → `CCARD_ACCOUNT_ID` (vía BT_CCARD_ACCOUNT).

#### Consulta SQL (principal)

```sql
-- Oferta de upsell activa - Credit Cards (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),

cuentas AS (
    SELECT CUS_CUST_ID, ccard_account_id
    FROM `meli-bi-data.WHOWNER.BT_CCARD_ACCOUNT`
    WHERE CUS_CUST_ID IN (SELECT DISTINCT CUS_CUST_ID FROM casos_base)
      AND sit_site_id = '{SITE}'
),

ofertas AS (
    SELECT
        c.CUS_CUST_ID,
        off.CCARD_LIMIT_OFFER_ID,
        off.CCARD_ACCOUNT_ID,
        off.CCARD_LIMIT_OFFER_TYPE,
        off.CCARD_LIMIT_OFFER_STATUS,
        off.CCARD_LIMIT_OFFER_CREDIT,
        off.FROM_DATE,
        ROW_NUMBER() OVER (
            PARTITION BY c.CUS_CUST_ID
            ORDER BY off.FROM_DATE DESC
        ) AS rn
    FROM cuentas c
    JOIN `meli-bi-data.WHOWNER.BT_CCARD_LIMIT_OFFER_HISTORY` off
        ON off.CCARD_ACCOUNT_ID = c.ccard_account_id
    WHERE LOWER(off.CCARD_LIMIT_OFFER_TYPE) = 'upsell'
      AND off.FROM_DATE BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 90 DAY) AND DATE('{TO_DATE}')
)

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    o.CCARD_LIMIT_OFFER_ID,
    o.CCARD_LIMIT_OFFER_TYPE,
    o.CCARD_LIMIT_OFFER_STATUS,
    o.CCARD_LIMIT_OFFER_CREDIT,
    o.FROM_DATE AS OFFER_DATE
FROM casos_base cb
LEFT JOIN ofertas o
    ON o.CUS_CUST_ID = cb.CUS_CUST_ID AND o.rn = 1
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | CCARD_LIMIT_OFFER_STATUS | CCARD_LIMIT_OFFER_CREDIT | OFFER_DATE |
|:------------|:------------|:-------------------------|-------------------------:|:-----------|
| 123456789 | 678346150 | pending | 5000.00 | 2026-03-15 |
| 123456790 | 111222333 | expired | 3000.00 | 2026-02-01 |

---

### Dato 3: Elegibilidad / Killers upsell

**¿Para qué sirve?**
Permite identificar por qué el usuario NO es elegible para recibir un aumento de límite. Solo aplica cuando el usuario pregunta por su límite y NO tiene oferta activa. Los "killers" son los bloqueadores específicos del sistema de elegibilidad.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB (validado), MLM (pendiente de validar) |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `challenge_id` | texto | Desafío de elegibilidad evaluado | `UPSELL_1_MLB`, `UPSELL_2_MLB`, `UPSELL_3_MLB`, `UPSELL_4_MLB` |
| `fulfillment_status` | texto | Si el usuario cumple o no el desafío | `unfulfilled` (bloqueado), `fulfilled` (apto) |
| `killer` | texto | Motivo específico del bloqueo (campo REPEATED) | Ver tabla de killers abajo |

#### ¿Qué significa cada valor?

**`killer` — categorías:**

| Categoría | Valores | Significado |
|:----------|:--------|:------------|
| 🔴 Riesgo crediticio | `delinquent`, `high_risk_score`, `recent_delinquency`, `overlimit_active` | Usuario moroso, score alto, mora reciente, ya usa OL |
| 🟡 Comportamiento de uso | `low_limit_utilization`, `inactive_user`, `low_transaction_count` | Poco uso del límite, sin compras recientes, pocas transacciones |
| 🟢 Perfil del usuario | `recent_activation`, `insufficient_income`, `max_limit_reached` | Cuenta muy nueva, ingresos bajos, ya en límite máximo del tier |
| 🔴 Compliance / Legal | `compliance_failure`, `blacklist`, `fraud_alert` | Falla KYC/AML, en blacklist, alerta de fraude |
| 🟡 Límites de sistema | `no_available_offer`, `campaign_limit_reached`, `cooldown_period` | Sin oferta calculada, límite de campaña, en período de enfriamiento |

#### Reglas importantes

- `challenge_killers` es un campo REPEATED — requiere `UNNEST(challenge_killers) AS killer` para expandirlo.
- Filtrar por `fulfillment_status = 'unfulfilled'` — solo usuarios bloqueados.
- La tabla tiene un snapshot por `ds_date` — usar `ds_date = fecha_caso` para el estado al momento del contacto.
- Los challenges `UPSELL_1` a `UPSELL_4` representan gamificación progresiva: el usuario avanza desafío por desafío hasta desbloquear el aumento.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID` → `ccard_account_id`.

#### Consulta SQL (principal)

```sql
-- Elegibilidad / Killers upsell - Credit Cards (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ ),

cuentas AS (
    SELECT CUS_CUST_ID, ccard_account_id
    FROM `meli-bi-data.WHOWNER.BT_CCARD_ACCOUNT`
    WHERE CUS_CUST_ID IN (SELECT DISTINCT CUS_CUST_ID FROM casos_base)
      AND sit_site_id = '{SITE}'
),

killers AS (
    SELECT
        c.CUS_CUST_ID,
        e.ccard_account_id,
        e.challenge_id,
        e.fulfillment_status,
        killer
    FROM cuentas c
    JOIN `meli-bi-data.WHOWNER.BT_CCARD_ELIGIBILITY_ENGINE` e
        ON e.ccard_account_id = c.ccard_account_id
    CROSS JOIN UNNEST(e.challenge_killers) AS killer
    WHERE e.sit_site_id = '{SITE}'
      AND e.ds_date = DATE('{TO_DATE}')
      AND e.fulfillment_status = 'unfulfilled'
)

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    k.challenge_id,
    k.fulfillment_status,
    k.killer
FROM casos_base cb
LEFT JOIN killers k ON k.CUS_CUST_ID = cb.CUS_CUST_ID
ORDER BY cb.CAS_CASE_ID, k.challenge_id;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | challenge_id | fulfillment_status | killer |
|:------------|:------------|:-------------|:------------------|:-------|
| 123456789 | 111222333 | UPSELL_1_MLB | unfulfilled | low_limit_utilization |
| 123456789 | 111222333 | UPSELL_1_MLB | unfulfilled | inactive_user |

---

### Dato 4: Emisión automática de tarjeta

**¿Para qué sirve?**
Permite saber si la tarjeta del usuario fue emitida de forma automática (Automatic Issuing) o no, y cuándo fue creada la cuenta. Útil cuando el usuario contacta porque solicitó la tarjeta y no la recibió, o tiene dudas sobre el estado de su solicitud.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | Solo **MLB** |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo MLB**: `BT_CCARD_MONZA_AUTO_ISSUANCE_MLB` es específica de Brasil. Para otros sites no hay tabla equivalente disponible.
> ⚠️ **Lanzamiento Ago 2025**: El flujo de Automatic Issuing se lanzó el 26 de agosto de 2025. Usuarios anteriores a esa fecha no tienen registro en esta tabla.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CCARD_AI_FLAG_AUTO_ISSUED` | boolean | Si la tarjeta fue emitida automáticamente | `TRUE` = emitida automáticamente, `FALSE` = no emitida auto |
| `CCARD_ACCOUNT_CREATE_DATE` | fecha | Fecha de creación de la cuenta de tarjeta | — |
| `FLAG_AUTO_ISSUED` | texto | Versión legible del flag (calculado) | `Emitida automáticamente`, `No emitida automáticamente`, `Sin registro EA` |

#### ¿Qué significa cada valor?

| `CCARD_AI_FLAG_AUTO_ISSUED` | ¿Qué quiere decir? |
|:---------------------------|:--------------------|
| `TRUE` | La tarjeta fue emitida de forma automática. El usuario aceptó el flujo y la cuenta fue creada. |
| `FALSE` | El usuario pasó por el flujo pero la tarjeta no fue auto-emitida. La cuenta puede existir en otro estado (ver Dato 1 `CCARD_ACCOUNT_STATUS`). |
| Sin registro | El usuario no pasó por el flujo de Automatic Issuing, o su solicitud es anterior a Ago 2025. |

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Emisión automática - Credit Cards (cruzado con casos_base — solo MLB)
WITH
casos_base AS ( /* generada por el agente */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    ai.CCARD_AI_FLAG_AUTO_ISSUED,
    DATE(ai.CCARD_ACCOUNT_CREATE_DATE) AS CCARD_ACCOUNT_CREATE_DATE,
    CASE
        WHEN ai.CCARD_AI_FLAG_AUTO_ISSUED = TRUE  THEN 'Emitida automáticamente'
        WHEN ai.CCARD_AI_FLAG_AUTO_ISSUED = FALSE THEN 'No emitida automáticamente'
        ELSE 'Sin registro EA'
    END AS FLAG_AUTO_ISSUED
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_CCARD_MONZA_AUTO_ISSUANCE_MLB` ai
    ON ai.cus_cust_id = cb.CUS_CUST_ID
    AND ai.ccard_account_id IS NOT NULL
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | CCARD_AI_FLAG_AUTO_ISSUED | CCARD_ACCOUNT_CREATE_DATE | FLAG_AUTO_ISSUED |
|:------------|:------------|:------------------------:|:--------------------------|:----------------|
| 123456789 | 987654321 | TRUE | 2026-01-15 | Emitida automáticamente |
| 123456790 | 111222333 | FALSE | 2025-12-01 | No emitida automáticamente |
| 123456791 | 444555666 | NULL | NULL | Sin registro EA |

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
- Dato 1: Ocultar `CCARD_ACCOUNT_ID`, `CCARD_PROD_ID` (mostrar `PRODUCT_TYPE` legible), `CCARD_LIMIT_OPERATION_STATUS`.
- Dato 2: Ocultar `CCARD_LIMIT_OFFER_ID`, `CCARD_ACCOUNT_ID`.
- Dato 3: Ocultar `ccard_account_id`. Mostrar agrupado por `killer` con conteo.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Dato 1 — Utilización alta (>70%)**: señal de riesgo — el usuario probablemente contacta por límite insuficiente.
- **Dato 1 — FLAG_LIMITE_AGOTADO**: si está agotado y tiene OL disponible → el usuario puede estar usando el overlimit sin saberlo.
- **Dato 2 — Oferta expired con frecuencia**: indica fricción en el flow de aceptación de upsell, no necesariamente desinterés.
- **Dato 3 — Múltiples killers por usuario**: un usuario puede tener varios bloqueadores simultáneos. Mostrar todos.
- **Overlimit solo en Full/PJ (MLB)**: nunca ofrecer este dato para usuarios Micro TC.

**¿Formato especial?**
Montos en moneda local del site (ARS, BRL, MXN, CLP). Utilización en porcentaje.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-30 | Creación inicial desde repo-tc (fury_agentes-tc). Datos 1-4 documentados. Pendientes: transacción, factura/deuda, tarjeta física, validación (Tap4/CVV) |
