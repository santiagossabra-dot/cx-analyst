# Point - Variables Duras

**Autor**: —
**Fecha**: 2026-03-30
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Point (`MP_PRODUCT = 'Point'`) |
| **Subproducto** | Point, Redelcom, Software |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

Point es el producto de cobro presencial de Mercado Pago. Los sellers adquieren dispositivos Point para cobrar con tarjeta, QR o efectivo en su negocio. El producto incluye la venta/envío de dispositivos, soporte técnico (reparaciones, recambios), upgrades de equipo y, en MLC, el servicio de boletas y facturas electrónicas.

### Subproductos / Variantes

| Subproducto (`MP_PRODUCT_DETAIL`) | Descripción |
|:----------------------------------|:------------|
| **Point** | Dispositivos de cobro presencial (Smart, Pro, Plus, Mini, etc.) |
| **Redelcom** | Dispositivos de cobro presencial (solo MLB) |
| **Software** | Soluciones de software para POS (MASP) |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Compra Point | Si el usuario compró un dispositivo Point y qué modelo/cuándo fue la última compra | `BT_MP_POINT_ORDER` |
| 2 | Oferta Upgrade | Si el usuario tiene una campaña de upgrade de dispositivo activa | `LK_MP_CIRCLE_EXECUTIONS` |
| 3 | Solicitudes | Tipo de solicitud generada (reparación, bobinas, chip, devolución), canal y motivo | `BT_MP_POINT_SERVICE_ORDER` + `LK_MP_POINT_SERVICE_ORDER_DEVICE` |
| 4 | Envíos / Logística | Estado del envío del dispositivo, lead time, SLA, cumplimiento de promesa | `SBOX_OPER_MP.TBL_LK_SDX_BASE_ORDERS` (+ `_MLB`) |
| 5 | Boletas y Facturas | Estado de la suscripción al servicio de emisión de boletas/facturas electrónicas | `BT_MP_PAY_SUBSCRIPTION` |

---

## 3. Detalle de cada dato

---

### Dato 1: Compra Point

**¿Para qué sirve?**
Permite verificar si el usuario compró un dispositivo Point, qué modelo adquirió y cuándo fue su última compra. Útil para entender el contexto del seller (equipo nuevo, modelo antiguo, etc.).

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `point_device_type` | texto | Modelo del dispositivo Point adquirido | Point Smart, Point Pro, Point Plus, Point Mini, Point Smart 2, Point Pro 2, Point Pro 3, etc. |
| `ULTIMA_COMPRA` | fecha | Fecha de la última compra de Point del usuario | — |

#### Reglas importantes

- Filtrar por `point_device_type LIKE '%Point%'` para excluir otros productos del catálogo (accesorios, etc.).
- Se toma la última compra con `MAX(ORDER_DATE)` — si el usuario compró múltiples veces, se muestra solo la más reciente.
- Ventana de búsqueda: últimos 90 días desde la fecha del análisis.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Compra Point (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.SIT_SITE_ID,
    O.point_device_type,
    MAX(O.ORDER_DATE) AS ULTIMA_COMPRA
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_POINT_ORDER` O
    ON SAFE_CAST(O.cus_cust_id_buy AS INT64) = cb.CUS_CUST_ID
    AND O.sit_site_id = cb.SIT_SITE_ID
    AND O.ORDER_DATE BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 90 DAY) AND DATE('{TO_DATE}')
    AND O.point_device_type LIKE '%Point%'
GROUP BY 1, 2, 3, 4
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | SIT_SITE_ID | point_device_type | ULTIMA_COMPRA |
|:------------|:------------|:------------|:-----------------|:-------------|
| 123456789 | 3193728119 | MLM | Point Smart | 2026-02-15 |
| 123456790 | 987654321 | MLA | Point Pro 3 | 2026-01-10 |

---

### Dato 2: Oferta Upgrade

**¿Para qué sirve?**
Permite identificar si el usuario tiene una campaña de upgrade de dispositivo activa en el período analizado. Útil para entender si el usuario podría estar contactando en el contexto de una oferta de renovación o cambio de equipo.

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
| `CAMPAIGN` | texto | Código de la campaña | `UPGRADE_DEVICE` |
| `SUB_CAMPAIGN` | texto | Código de la sub-campaña específica | Ej: `UPG_DAILY_MLB`, `RNW_202503_MLB` |
| `CREATED_DATE` | datetime | Fecha de activación de la ejecución de campaña | — |

#### Reglas importantes

- Filtrar por `UPPER(CAMPAIGN) LIKE '%UPGRADE_DEVICE%'` para traer solo campañas de upgrade de dispositivo.
- `CREATED_DATE` representa cuándo se activó la oferta para ese usuario — comparar con la fecha del contacto para saber si la oferta estaba vigente.
- Un mismo usuario puede tener múltiples registros (múltiples campañas o renovaciones de oferta).

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Oferta Upgrade Point (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    E.SIT_SITE_ID,
    E.CAMPAIGN,
    E.SUB_CAMPAIGN,
    E.CREATED_DATE
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_CIRCLE_EXECUTIONS` E
    ON E.CUS_CUST_ID = cb.CUS_CUST_ID
    AND E.SIT_SITE_ID = cb.SIT_SITE_ID
    AND UPPER(E.CAMPAIGN) LIKE '%UPGRADE_DEVICE%'
    AND DATE(E.CREATED_DATE) BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 90 DAY) AND DATE('{TO_DATE}')
ORDER BY cb.CAS_CASE_ID, E.CREATED_DATE DESC;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | SIT_SITE_ID | CAMPAIGN | SUB_CAMPAIGN | CREATED_DATE |
|:------------|:------------|:------------|:---------|:-------------|:-------------|
| 123456789 | 678346150 | MLB | UPGRADE_DEVICE | UPG_DAILY_MLB | 2025-12-23 09:36:48 |
| 123456789 | 678346150 | MLB | UPGRADE_DEVICE | RNW_202503_MLB | 2025-03-11 12:47:20 |

---

### Dato 3: Solicitudes

**¿Para qué sirve?**
Permite identificar si el usuario tiene una orden de servicio generada (reparación, devolución, bobinas, chip), desde qué canal fue creada y cuál fue el motivo. Útil para entender el historial de soporte técnico del seller.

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
| `SO_SERVICE_ORDER_ID` | número | ID único de la orden de servicio | — |
| `SO_FLOW_TYPE` | texto | Tipo de solicitud generada | `REPAIR`, `PAPER_ROLL`, `SIM_CARD`, `DEVOLUTION` |
| `SO_SERVICE_TYPE` | texto | Tipo de envío para la solicitud | `CONVENTIONAL`, `REGULAR_SAMEDAY`, `IN_PERSON`, `INTELLIGENT_SAMEDAY` |
| `SO_CALL_CENTER` | texto | Canal de primer nivel desde donde se generó | `FAQ`, `MAXWELL_CHAT`, `HELP_PORTAL`, etc. |
| `SO_SOURCE_CHANNEL` | texto | Detalle del canal | — |
| `SO_REASON_NAME` | texto | Motivo principal de la solicitud | Ej: "El lector no se prende o no se carga" |
| `SO_REASON_DESCRIPTION` | texto | Descripción detallada del motivo | Texto libre |
| `CURRENT_DEVICE_NAME` | texto | Modelo del dispositivo actual del cliente | Point Smart, Point Pro 2, Point Smart 2, etc. |
| `REQUEST_DATE` | fecha | Fecha de la solicitud | — |

#### ¿Qué significa cada valor?

**`SO_FLOW_TYPE`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `REPAIR` | Pedido de recambio o troca del device por el mismo modelo |
| `PAPER_ROLL` | Pedido de bobinas o rollos de papel |
| `SIM_CARD` | Pedido de nueva SIM Card con conexión a internet |
| `DEVOLUTION` | Pedido de devolución del dispositivo por arrepentimiento |

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID` → `SO_CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Solicitudes Point (cruzado con casos_base)
WITH
casos_base AS ( /* generada por el agente */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    B.SO_SERVICE_ORDER_ID,
    DATE(B.SO_REQUEST_DATE) AS REQUEST_DATE,
    B.SO_FLOW_TYPE,
    B.SO_SERVICE_TYPE,
    B.SO_CALL_CENTER,
    B.SO_SOURCE_CHANNEL,
    B.SO_REASON_NAME,
    B.SO_REASON_DESCRIPTION,
    A.CURRENT_DEVICE_NAME
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_POINT_SERVICE_ORDER` B
    ON B.SO_CUS_CUST_ID = cb.CUS_CUST_ID
    AND DATE(B.SO_REQUEST_DATE) BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 90 DAY) AND DATE('{TO_DATE}')
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_POINT_SERVICE_ORDER_DEVICE` A
    ON A.SERVICE_ORDER_ID = B.SO_SERVICE_ORDER_ID
ORDER BY cb.CAS_CASE_ID, B.SO_REQUEST_DATE DESC;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | SO_SERVICE_ORDER_ID | SO_FLOW_TYPE | SO_SERVICE_TYPE | SO_REASON_NAME | CURRENT_DEVICE_NAME |
|:------------|:------------|:--------------------|:-------------|:----------------|:---------------|:--------------------|
| 123456789 | 137598176 | 6806011 | REPAIR | CONVENTIONAL | El lector no se prende o no se carga | Point SMART MLA |
| 123456790 | 126079654 | 6016330 | DEVOLUTION | CONVENTIONAL | Otros Problemas | Point Smart 2 |

---

### Dato 4: Envíos / Logística

**¿Para qué sirve?**
Permite analizar el estado y métricas del envío del dispositivo Point: lead time, SLA, cumplimiento de promesa, operador logístico y detalle de entrega. Modo agregado — muestra el universo de órdenes del período, no cruza con casos individuales.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `no` |

> ⚠️ **Dos tablas separadas**: MLB usa `TBL_LK_SDX_BASE_ORDERS_MLB`; MLA/MLM/MLC usan `TBL_LK_SDX_BASE_ORDERS`. La query las une con `UNION ALL`.
> ⚠️ **Excluir tarjetas**: filtrar `PRODUCTO NOT IN ('Cartão de Crédito', 'Ultrapasse')` en MLB y `PRODUCTO NOT IN ('Tarjeta de Crédito')` en el resto — estas tablas incluyen envíos de tarjetas MP además de dispositivos Point.

#### Columnas principales

| Columna | Tipo | ¿Qué significa? |
|:--------|:-----|:-----------------|
| `ORDER_NUMBER` | número | Número de la orden de compra |
| `CUS_CUST_ID_BUY` | número | ID del cliente comprador |
| `OPERATION_TYPE` | texto | Tipo de operación: `PURCHASE ORDER`, `REVERSE ORDER`, `PAPER ROLL ORDER` |
| `POINT_DEVICE_TYPE` | texto | Tipo de dispositivo Point enviado |
| `PRODUCTO` | texto | Nombre del producto enviado |
| `CHANNEL` | texto | Canal de venta: `MGM`, `CONSULTOR CERTIFICADO`, `AUTOBUYER`, `TO`, etc. |
| `TIPO_CANAL` | texto | Clasificación: `Directo` o `Indirecto` |
| `CUST_SEGMENT_CROSS` | texto | Segmento del cliente: `LONGTAIL`, `SMB`, etc. |
| `SHP_STATUS_GROUP` | texto | Estado agrupado del envío: `DELIVERED`, `NOT_DELIVERED`, `PENDING` |
| `DETALLE_ENTREGA` | texto | Detalle de la entrega: "Entregado en 1ª visita", "Pendiente", etc. |
| `SLA` | texto | Cumplimiento del SLA final: `EARLY`, `ON TIME`, `LATE` |
| `SLA_FIRST_VISIT` | texto | Cumplimiento del SLA en primer intento |
| `LEAD_TIME_DIAS_HABILES` | número | Lead time total en días hábiles |
| `LEAD_TIME_MINS_HABILES` | número | Lead time total en minutos hábiles (para sameday) |
| `ENTREGA_SAMEDAY` | número | Si fue entrega sameday: `1` = sí, `0` = no |
| `HANDLING_TIME_DIAS_HABILES` | número | Días hábiles de preparación (creación → despacho) |
| `SHIPPING_TIME_DIAS_HABILES` | número | Días hábiles de transporte (despacho → entrega) |
| `PROMESA_COTA_INFERIOR` | fecha | Fecha mínima prometida de entrega |
| `PROMESA_COTA_SUPERIOR` | fecha | Fecha máxima prometida de entrega |
| `DATE_DELIVERED` | datetime | Fecha y hora de entrega efectiva |
| `OP_LOGISTICO` | texto | Operador logístico: `INVAS`, `Crossdock`, `Fulfillment`, `CMS`, etc. |
| `SHP_ADD_CITY_NAME` | texto | Ciudad de destino |
| `SHP_ADD_STATE_NAME` | texto | Estado/provincia de destino |

#### Reglas importantes — Lead Time

| Métrica | Composición | Unidad |
|:--------|:------------|:-------|
| **Lead Time Convencional** | `LEAD_TIME_DIAS_HABILES` donde `ENTREGA_SAMEDAY = 0` y cliente NO prioritario | días |
| **Lead Time Prioritario No Sameday** | `LEAD_TIME_DIAS_HABILES` donde `ENTREGA_SAMEDAY = 0` y cliente prioritario | días |
| **Lead Time Prioritario Sameday** | `LEAD_TIME_MINS_HABILES / 60` donde `ENTREGA_SAMEDAY = 1` y cliente prioritario | horas |
| **Lead Time Reverse Order** | Misma lógica con `OPERATION_TYPE = 'REVERSE ORDER'` | días/horas |

**SLA:**
- `SLA IN ('ON TIME', 'EARLY')` / total de entregas × 100 = % cumplimiento
- `SLA_FIRST_VISIT` usa `DATE_FIRST_VISIT` vs promesa (primer intento)

#### Consulta SQL (principal) — distribución de envíos del período

```sql
-- Envíos / Logística Point (agregado por período y site)
SELECT
    SIT_SITE_ID,
    OPERATION_TYPE,
    POINT_DEVICE_TYPE,
    CHANNEL,
    TIPO_CANAL,
    CUST_SEGMENT_CROSS,
    SHP_STATUS_GROUP,
    DETALLE_ENTREGA,
    SLA,
    SLA_FIRST_VISIT,
    OP_LOGISTICO,
    ENTREGA_SAMEDAY,
    COUNT(*) AS ordenes,
    COUNT(DISTINCT CUS_CUST_ID_BUY) AS usuarios,
    ROUND(AVG(LEAD_TIME_DIAS_HABILES), 2) AS avg_lead_time_dias,
    ROUND(AVG(HANDLING_TIME_DIAS_HABILES), 2) AS avg_handling_dias,
    ROUND(AVG(SHIPPING_TIME_DIAS_HABILES), 2) AS avg_shipping_dias
FROM (
    SELECT
        IDX_ID, ORDER_NUMBER, CUS_CUST_ID_BUY, SIT_SITE_ID, ORDER_DATE,
        OPERATION_TYPE, OP_LOGISTICO, CHANNEL, POINT_DEVICE_TYPE, PRODUCTO,
        TIPO_CANAL, CUST_SEGMENT_CROSS, SHP_STATUS_GROUP, DETALLE_ENTREGA,
        DATE_DELIVERED, HANDLING_TIME_DIAS_HABILES, SHIPPING_TIME_DIAS_HABILES,
        LEAD_TIME_DIAS_HABILES, LEAD_TIME_MINS_HABILES, ENTREGA_SAMEDAY,
        SLA_FIRST_VISIT, SLA
    FROM `meli-bi-data.SBOX_OPER_MP.TBL_LK_SDX_BASE_ORDERS_MLB`
    WHERE ORDER_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND PRODUCTO NOT IN ('Cartão de Crédito', 'Ultrapasse')

    UNION ALL

    SELECT
        IDX_ID, ORDER_NUMBER, CUS_CUST_ID_BUY, SIT_SITE_ID, ORDER_DATE,
        OPERATION_TYPE, OP_LOGISTICO, CHANNEL, POINT_DEVICE_TYPE, PRODUCTO,
        TIPO_CANAL, CUST_SEGMENT_CROSS, SHP_STATUS_GROUP, DETALLE_ENTREGA,
        DATE_DELIVERED, HANDLING_TIME_DIAS_HABILES, SHIPPING_TIME_DIAS_HABILES,
        LEAD_TIME_DIAS_HABILES, LEAD_TIME_MINS_HABILES, ENTREGA_SAMEDAY,
        SLA_FIRST_VISIT, SLA
    FROM `meli-bi-data.SBOX_OPER_MP.TBL_LK_SDX_BASE_ORDERS`
    WHERE ORDER_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND SIT_SITE_ID IN ('{SITE}')
        AND PRODUCTO NOT IN ('Tarjeta de Crédito')
)
GROUP BY 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
ORDER BY ordenes DESC;
```

#### Ejemplo de salida

| SIT_SITE_ID | OPERATION_TYPE | POINT_DEVICE_TYPE | SHP_STATUS_GROUP | SLA | ordenes | avg_lead_time_dias |
|:------------|:---------------|:-----------------|:-----------------|:----|--------:|-------------------:|
| MLB | PURCHASE ORDER | Point Smart 2 | DELIVERED | ON TIME | 4520 | 2.3 |
| MLB | REVERSE ORDER | Point Smart 2 | NOT_DELIVERED | — | 312 | — |

---

### Dato 5: Boletas y Facturas

**¿Para qué sirve?**
Permite conocer el estado de la suscripción al servicio de emisión de boletas y facturas electrónicas. Solo disponible para MLC. Útil para entender si el seller tiene el servicio activo, cancelado o con deuda.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | Solo **MLC** |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SUB_STATUS` | texto | Estado de la suscripción | `active`, `cancelled`, `paused`, `pending` |
| `SUB_CREATED_DATE` | fecha | Fecha de creación de la suscripción | — |
| `SUB_END_DATETIME` | datetime | Fecha y hora de finalización | NULL = aún activa |
| `SUB_CANCELLATION_REASON` | texto | Motivo de cancelación | `by_user`, `overdue`, etc. |
| `SUB_CANCELLATION_REASON_DETAILS` | texto | Detalle(s) del motivo seleccionado por el usuario | Array de valores, ej: `[not_need_service]`, `[high_price,dissatisfaction_with_the_service]` |

#### Reglas importantes

- Filtrar siempre por `SIT_SITE_ID = 'MLC'` y `SUB_OWNER = 'sw-subscriptions'` — esta tabla contiene suscripciones de múltiples productos.
- `SUB_END_DATETIME IS NULL` → suscripción aún activa.
- `SUB_CANCELLATION_REASON_DETAILS` es un array como string — puede contener múltiples motivos separados por coma dentro de corchetes.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID` → `CUS_CUST_ID_BUY`.

#### Consulta SQL (principal)

```sql
-- Boletas y Facturas Point (cruzado con casos_base — solo MLC)
WITH
casos_base AS ( /* generada por el agente */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    S.SUB_STATUS,
    S.SUB_CREATED_DATE,
    S.SUB_END_DATETIME,
    S.SUB_CANCELLATION_REASON,
    S.SUB_CANCELLATION_REASON_DETAILS
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_SUBSCRIPTION` S
    ON S.CUS_CUST_ID_BUY = cb.CUS_CUST_ID
    AND S.SIT_SITE_ID = 'MLC'
    AND S.SUB_OWNER = 'sw-subscriptions'
ORDER BY cb.CAS_CASE_ID, S.SUB_CREATED_DATE DESC;
```

#### Ejemplo de salida

| CAS_CASE_ID | CUS_CUST_ID | SUB_STATUS | SUB_CREATED_DATE | SUB_END_DATETIME | SUB_CANCELLATION_REASON | SUB_CANCELLATION_REASON_DETAILS |
|:------------|:------------|:-----------|:----------------|:-----------------|:------------------------|:-------------------------------|
| 123456789 | 630112417 | cancelled | 2025-04-01 | 2025-12-06 | by_user | [not_need_service] |
| 123456790 | 609097365 | active | 2025-07-08 | NULL | NULL | NULL |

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
> Los datos con modo `agregado` (Dato 4) se presentan en valores absolutos.

**¿Hay columnas que NO hace falta mostrar?**
- Dato 3: ocultar `SO_SERVICE_ORDER_ID` salvo que se necesite para un caso puntual.
- Dato 4: ocultar `IDX_ID`, `ORDER_NUMBER`, `TRACKING_NUMBER`, `ORDER_SHIPPING_NUMBER` en la vista distribuida.
- Dato 5: `SUB_OWNER` siempre es `sw-subscriptions` — no mostrar.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Dato 4 — Envíos es agregado**: no cruza con casos individuales. Muestra el universo de órdenes del período. Para vincular a un caso específico, usar `CUS_CUST_ID_BUY`.
- **Dato 4 — Excluir tarjetas**: las tablas de envíos incluyen despachos de tarjetas Mercado Pago además de dispositivos Point. Siempre aplicar el filtro de `PRODUCTO`.
- **Dato 5 — Solo MLC**: Boletas y Facturas es un servicio exclusivo de Chile. No ofrecer para otros sites.
- **Dato 2 — Upgrade activo ≠ upgrade aceptado**: que el usuario tenga la campaña no significa que haya aceptado. Informar como "oferta disponible".

**¿Formato especial?**
- Dato 4: Lead time en días hábiles (no días corridos). Sameday en horas (`LEAD_TIME_MINS_HABILES / 60`).
- Dato 5: `SUB_CANCELLATION_REASON_DETAILS` es un string con formato de array `[valor1,valor2]`.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-30 | Creación inicial — consolidación de 5 archivos fuente (Compra, Upgrade, Solicitudes, Envíos, Boletas) |
