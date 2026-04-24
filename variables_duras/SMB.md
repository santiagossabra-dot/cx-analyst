# SMB - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el segmento

| Campo | Valor |
|:------|:------|
| **Tipo** | Segmento (no es MP_PRODUCT) |
| **Filtro de incoming** | Lógica propia — ver `cr-analysis/reference/drivers/smb.md` |
| **Sites** | MLA, MLB, MLM, MLC |

> ⚠️ SMB es un **segmento de sellers**, no un producto. Tiene driver y lógica de incoming propios. Las variables duras de este archivo aplican a análisis del segmento SMB, independientemente del producto.

### ¿De qué trata?

El segmento SMB (Small & Medium Business) corresponde a los vendedores medianos de Mercado Pago. Es el segmento de mayor importancia para la rentabilidad de la compañía. La pertenencia es dinámica: un seller puede ingresar o salir del segmento mes a mes según su transaccionalidad.

### Sub-segmentos

| Sub-segmento | Descripción |
|:-------------|:------------|
| **SMB1** | Nivel 1 de SMB |
| **SMB2** | Nivel 2 de SMB |
| **SMB3** | Nivel 3 de SMB |

Fuente: `LK_MP_SEGMENTATION_SELLERS`, campo `SUB_SEGMENTO` (valores: SMB3, SMB2, SMB1).

### Clasificación SEGMENTO_PYL

Para análisis SMB siempre filtrar por `SEGMENTO_PYL = 'SELLER'` (tipo de usuario vendedor). No usar 'INDIVIDUAL' (persona física sin actividad comercial).

### Top Off vs No Top Off

Los SMB se dividen en dos grupos:

- **Top Off**: sellers que reciben experiencia diferencial. Tienen acceso directo a CX y representantes dedicados. La cartera se define por el % de selling tools activas del seller (varía por site, se actualiza mensualmente). Solo incluye sellers con Selling Tools activas — los "transferidores puros" no entran en Top Off.
- **No Top Off**: sellers SMB que no cumplen los criterios de Top Off.

> **Distinción importante**: ser Top Off (flag en `BT_CX_SELLERS_MP_TOP_OFF`) ≠ ser atendido por la cola Top Off (QUEUE_NAME en `BT_CX_CONTACTS`). Son dimensiones independientes.

### Selling Tools

Un seller SMB puede tener múltiples selling tools activas simultáneamente. El flag `mas_flag_sell_tools = 1` indica que tiene al menos una.

| Selling Tool | Flag en LK_MP_MASTER_SELLERS | Descripción |
|:-------------|:-----------------------------|:------------|
| **Point** | `mas_flag.mas_flag_point = 1` | Maquinita de cobro presencial (Smart, Pro, Mini, etc.) |
| **QR** | `mas_flag.mas_flag_qr = 1` | Código QR que el comprador escanea para pagar |
| **Link de Pago** | `mas_flag.mas_flag_op_link = 1` | Pago remoto vía link compartido |
| **Gateway/Checkout** | `mas_flag.mas_flag_op_gtw = 1` | Integración API para e-commerce |

### Canales de contacto SMB

- Todos los sellers SMB tienen habilitado **WhatsApp Inbound** (source 2032).
- Algunos cuentan con **consultor certificado** (source 1978) que también puede generar casos.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Status Top Off | Si el seller es Top Off y si el caso fue atendido por la cola Top Off | `BT_CX_SELLERS_MP_TOP_OFF` |
| 2 | Cobertura Top Off | % de sellers SMB con Selling Tools que son Top Off, por site y período | `LK_MP_MASTER_SELLERS` + `BT_CX_SELLERS_MP_TOP_OFF` |
| 3 | Principalidad del Seller | Producto principal del seller: Online, Instore o Transferencias | `LK_MP_SEGMENTATION_SELLERS` |
| 4 | Tipo de Persona (PF/PJ) | Si el seller es Persona Física o Persona Jurídica | `LK_KYC_VAULT_USER` |
| 5 | Recambio Same Day | Si el seller tuvo un recambio de Point bajo modalidad Sameday | `BT_MP_POINT_SERVICE_ORDER` |

---

## 3. Detalle de cada dato

---

### Dato 1: Status Top Off

**¿Para qué sirve?**
Permite identificar si el seller que contactó pertenece a la cartera Top Off y si su caso fue atendido por la cola de atención Top Off.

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
| `FLAG_TOP_OFF` | texto | Si el seller pertenece a la cartera Top Off en el período del caso | `Top Off`, `No Top Off` |
| `FLAG_ATENDIDO_COLA_TOP_OFF` | texto | Si el caso fue atendido por la cola Top Off (independiente del flag del seller) | `Sí`, `No` |

#### ¿Qué significa cada valor?

| Columna | Valor | ¿Qué quiere decir? |
|:--------|:------|:--------------------|
| `FLAG_TOP_OFF` | `Top Off` | El seller está en `BT_CX_SELLERS_MP_TOP_OFF` para el mes del caso |
| `FLAG_TOP_OFF` | `No Top Off` | El seller es SMB pero no cumple criterios de cartera Top Off |
| `FLAG_ATENDIDO_COLA_TOP_OFF` | `Sí` | QUEUE_NAME del caso matchea `%Top_Off%`, `%N2%` o `%BigSellers%` |
| `FLAG_ATENDIDO_COLA_TOP_OFF` | `No` | El caso fue atendido por una cola estándar |

#### Reglas importantes

- Un seller Top Off **no siempre** es atendido por la cola Top Off, aunque sí ocurre en la mayoría de los casos.
- Un caso atendido por la cola Top Off **puede** ser de un seller que no es Top Off (ej: reasignación manual).
- La pertenencia a Top Off es **mensual** — se cruza por `PHOTO_ID` (formato YYYYMM) correspondiente al mes del caso.
- `PHOTO_ID` en `BT_CX_SELLERS_MP_TOP_OFF` = mes de la segmentación, no fecha del contacto.

#### Contrato de tabla base

La query usa `casos_base` estándar + campo adicional `QUEUE_NAME`. El agente debe incluir `INC.QUEUE_NAME` en la CTE.

> **Requiere campo adicional**: `QUEUE_NAME` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Status Top Off del Seller (cruzado, distribución por status + cola)
-- Usa casos_base generada por el agente — debe incluir QUEUE_NAME
WITH
casos_base AS ( /* generada por el agente — debe incluir QUEUE_NAME */ ),

top_off AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        CASE WHEN t.CUS_CUST_ID IS NOT NULL THEN 'Top Off' ELSE 'No Top Off' END AS FLAG_TOP_OFF,
        CASE
            WHEN cb.QUEUE_NAME LIKE '%Top_Off%'
              OR cb.QUEUE_NAME LIKE '%N2%'
              OR cb.QUEUE_NAME LIKE '%BigSellers%'
            THEN 'Sí' ELSE 'No'
        END AS FLAG_ATENDIDO_COLA_TOP_OFF
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_CX_SELLERS_MP_TOP_OFF` t
        ON t.CUS_CUST_ID = cb.CUS_CUST_ID
        AND t.SIT_SITE_ID = cb.SIT_SITE_ID
        AND t.PHOTO_ID = EXTRACT(YEAR FROM cb.fecha_caso) * 100 + EXTRACT(MONTH FROM cb.fecha_caso)
)

SELECT
    FLAG_TOP_OFF,
    FLAG_ATENDIDO_COLA_TOP_OFF,
    COUNT(*) AS casos
FROM top_off
GROUP BY 1, 2
ORDER BY casos DESC
```

#### Ejemplo de salida

| FLAG_TOP_OFF | FLAG_ATENDIDO_COLA_TOP_OFF | casos |
|:-------------|:--------------------------|------:|
| Top Off | Sí | 1250 |
| Top Off | No | 180 |
| No Top Off | No | 890 |
| No Top Off | Sí | 45 |

---

### Dato 2: Cobertura Top Off

**¿Para qué sirve?**
Muestra qué porcentaje de sellers SMB con selling tools activas pertenecen a la cartera Top Off, por site y período. Es la métrica que el equipo de Negocio monitorea para ajustar la cartera.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `no` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `sit_site_id` | texto | Site | MLA, MLB, MLM, MLC |
| `periodo` | número | Mes en formato YYYYMM | ej: 202603 |
| `mas_st_smb_total` | número | Total de sellers SMB con al menos 1 selling tool activa | > 0 |
| `mas_st_smb_topoff` | número | De los anteriores, cuántos son Top Off | ≥ 0 |
| `cob_smb_st_top_off` | número | Porcentaje de cobertura Top Off | 0-100 |

#### Reglas importantes

- Solo cuenta sellers con `mas_flag.mas_flag_sell_tools = 1` y `cust_segment_cross = 'SMB'`.
- La cobertura típica varía por site. No existe un % "correcto" universal.
- El cálculo es: `sellers SMB ST que son Top Off / total sellers SMB ST × 100`.

#### Consulta SQL (principal)

```sql
-- Cobertura Top Off sobre SMB Selling Tools (agregado)
-- No requiere tabla base — corre sobre base total de sellers
WITH mas_smb AS (
    SELECT
        p.sit_site_id,
        EXTRACT(YEAR FROM p.tim_day) * 100 + EXTRACT(MONTH FROM p.tim_day) AS periodo,
        p.cus_cust_id
    FROM `meli-bi-data.WHOWNER.LK_MP_MASTER_SELLERS` p
    WHERE p.sit_site_id = '{SITE}'
        AND p.mas_flag.mas_flag_sell_tools = 1
        AND p.cust_segment_cross = 'SMB'
        AND p.tim_day BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
),
top_off_smb AS (
    SELECT
        sit_site_id,
        photo_id,
        cus_cust_id
    FROM `meli-bi-data.WHOWNER.BT_CX_SELLERS_MP_TOP_OFF`
    WHERE sit_site_id = '{SITE}'
)
SELECT
    b.sit_site_id,
    b.periodo,
    COUNT(DISTINCT b.cus_cust_id) AS mas_st_smb_total,
    COUNT(DISTINCT IF(a.cus_cust_id IS NOT NULL, b.cus_cust_id, NULL)) AS mas_st_smb_topoff,
    ROUND(
        SAFE_DIVIDE(
            COUNT(DISTINCT IF(a.cus_cust_id IS NOT NULL, b.cus_cust_id, NULL)),
            NULLIF(COUNT(DISTINCT b.cus_cust_id), 0)
        ) * 100, 2
    ) AS cob_smb_st_top_off
FROM mas_smb b
LEFT JOIN top_off_smb a
    ON a.cus_cust_id = b.cus_cust_id
    AND a.photo_id = b.periodo
    AND a.sit_site_id = b.sit_site_id
GROUP BY 1, 2
ORDER BY 1, 2
```

#### Ejemplo de salida

| sit_site_id | periodo | mas_st_smb_total | mas_st_smb_topoff | cob_smb_st_top_off |
|:------------|--------:|-----------------:|------------------:|-------------------:|
| MLB | 202601 | 220000 | 55000 | 25.00 |
| MLB | 202602 | 222000 | 56000 | 25.23 |

---

### Dato 3: Principalidad del Seller

**¿Para qué sirve?**
Identifica cuál es el producto principal del seller (Online, Instore o Transferencias) según la clasificación de `LK_MP_SEGMENTATION_SELLERS`.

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
| `principalidad` | texto | Producto principal del seller según su transaccionalidad | `Online`, `Instore`, `Transferencias`, `NULL` |

#### ¿Qué significa cada valor?

| Valor | Comprende | ¿Qué quiere decir? |
|:------|:----------|:--------------------|
| `Online` | OP_LINK, OP_COW_API, OP_OTHERS | El seller vende principalmente por canales digitales (link de pago, checkout, API) |
| `Instore` | POINT, QR | El seller vende principalmente en persona (dispositivo Point o QR) |
| `Transferencias` | TRANSFERENCIAS | El seller recibe ingresos principalmente por transferencias |
| `NULL` | — | No se encontró información de principalidad para el seller en el período |

#### Reglas importantes

- La principalidad se toma de `CUST_PRODUCT_DETAIL` en `LK_MP_SEGMENTATION_SELLERS`.
- La tabla se cruza por `CUS_CUST_ID` + `TIM_MONTH` (formato YYYYMM numérico correspondiente al mes del caso).
- Un seller "de transferencias" no tiene selling tools como producto principal — esto se relaciona con la exclusión de Top Off.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Principalidad del Seller (cruzado, distribución por tipo)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

principalidad AS (
    SELECT
        cb.CAS_CASE_ID,
        CASE
            WHEN S.CUST_PRODUCT_DETAIL IN ('OP_LINK', 'OP_COW_API', 'OP_OTHERS') THEN 'Online'
            WHEN S.CUST_PRODUCT_DETAIL IN ('POINT', 'QR') THEN 'Instore'
            WHEN S.CUST_PRODUCT_DETAIL IN ('TRANSFERENCIAS') THEN 'Transferencias'
        END AS principalidad
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
        ON S.CUS_CUST_ID = cb.CUS_CUST_ID
        AND S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', cb.fecha_caso) AS NUMERIC)
)

SELECT
    principalidad,
    COUNT(*) AS casos
FROM principalidad
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| principalidad | casos |
|:--------------|------:|
| Instore | 1800 |
| Online | 650 |
| Transferencias | 320 |
| NULL | 95 |

---

### Dato 4: Tipo de Persona (PF/PJ)

**¿Para qué sirve?**
Identifica si el seller es Persona Física (PF) o Persona Jurídica (PJ) según el proceso KYC.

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
| `tipo_persona` | texto | Tipo de entidad del seller | `PF`, `PJ`, `Sin dato` |

#### ¿Qué significa cada valor?

| Valor | KYC_ENTITY_TYPE original | ¿Qué quiere decir? |
|:------|:------------------------|:--------------------|
| `PJ` | `company` | Persona Jurídica — empresa o razón social |
| `PF` | `person`, `unknown`, otros | Persona Física — individuo |
| `Sin dato` | NULL (no matcheó) | No se encontró registro KYC para el seller |

#### Reglas importantes

- La tabla `LK_KYC_VAULT_USER` **no tiene historia** — siempre refleja el estado actual del usuario, no el estado al momento del contacto.
- Si se necesita historia, usar `LK_KYC_VAULT_USER_PH` (foto diaria) — requiere permisos adicionales.
- Para análisis distributivo (% PF vs PJ) esto no es un problema relevante, ya que el tipo de persona rara vez cambia.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Tipo de Persona PF/PJ (cruzado, distribución)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

tipo_persona AS (
    SELECT
        cb.CAS_CASE_ID,
        CASE
            WHEN K.KYC_ENTITY_TYPE = 'company' THEN 'PJ'
            WHEN K.KYC_ENTITY_TYPE IS NOT NULL THEN 'PF'
            ELSE 'Sin dato'
        END AS tipo_persona
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_KYC_VAULT_USER` K
        ON K.CUS_CUST_ID = cb.CUS_CUST_ID
)

SELECT
    tipo_persona,
    COUNT(*) AS casos
FROM tipo_persona
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| tipo_persona | casos |
|:-------------|------:|
| PF | 2100 |
| PJ | 680 |
| Sin dato | 15 |

---

### Dato 5: Recambio Same Day

**¿Para qué sirve?**
Identifica si el seller que contactó tuvo un recambio de dispositivo Point bajo la modalidad Sameday (reemplazo premium el mismo día en domicilio) o bajo otra modalidad.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo MLB y MLC.** Sameday no está disponible en MLA ni MLM.
> En MLB el proveedor es UNITAC (activo) y ALYA (próximamente). En MLC el proveedor es IBM.
> Cobertura actual MLB: ~50% de SMBs (SP 29%, RJ 17%, BA 3%, SC 2%). Objetivo: 90% en Dic 2026.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `modalidad_recambio` | texto | Modalidad del recambio de Point asociado al seller | `Sameday`, `Otra modalidad`, `Sin recambio` |

#### ¿Qué significa cada valor?

| Valor | Condición | ¿Qué quiere decir? |
|:------|:----------|:--------------------|
| `Sameday` | `SO_SERVICE_TYPE = 'INTELLIGENT_SAMEDAY'` | Recambio premium: proveedor va al domicilio, pickup + delivery en 1 viaje, 1 día hábil |
| `Otra modalidad` | `SO_FLOW_TYPE = 'REPAIR'` pero otro SERVICE_TYPE | Recambio estándar (Prioritaria): seller va al correo, 2-5 días hábiles |
| `Sin recambio` | Sin match en la tabla | El seller no tuvo un recambio de Point registrado |

#### Reglas importantes

- Solo filtrar `SO_FLOW_TYPE = 'REPAIR'` — otros flow types (PAPER_ROLL, SIM_CARD, DEVOLUTION) no son recambios de dispositivo.
- Elegibilidad Sameday requiere: ser SMB + estar en región con cobertura activa.
- La query cruza por `SO_CUS_CUST_ID` — un seller puede tener múltiples órdenes de servicio.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID` → `SO_CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Recambio Same Day (cruzado, distribución por modalidad)
-- Usa casos_base generada por el agente
-- Solo MLB y MLC
WITH
casos_base AS ( /* generada por el agente */ ),

recambios AS (
    SELECT DISTINCT
        cb.CAS_CASE_ID,
        CASE
            WHEN SO.SO_SERVICE_TYPE = 'INTELLIGENT_SAMEDAY' THEN 'Sameday'
            WHEN SO.SO_SERVICE_TYPE IS NOT NULL THEN 'Otra modalidad'
            ELSE 'Sin recambio'
        END AS modalidad_recambio
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_POINT_SERVICE_ORDER` SO
        ON SO.SO_CUS_CUST_ID = cb.CUS_CUST_ID
        AND SO.SO_FLOW_TYPE = 'REPAIR'
        AND SO.SIT_SITE_ID = '{SITE}'
)

SELECT
    modalidad_recambio,
    COUNT(*) AS casos
FROM recambios
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| modalidad_recambio | casos |
|:-------------------|------:|
| Sin recambio | 1500 |
| Sameday | 320 |
| Otra modalidad | 180 |

---

## 4. ¿Cómo se muestra?

> **Nota para el agente — Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
>
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```

**¿Hay columnas que NO hace falta mostrar?**
`CAS_CASE_ID` y `CUS_CUST_ID` no se muestran en distribuciones. Mostrar todas las demás.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Top Off ≠ cola Top Off**: Un seller puede ser Top Off pero no ser atendido por la cola Top Off (y viceversa). Siempre presentar ambos flags por separado.
- **Principalidad**: Si un alto % de contactos proviene de sellers "Transferencias", esos sellers probablemente no son Top Off (transferencias puras se excluyen de la cartera).
- **PF/PJ sin historia**: La tabla KYC refleja el estado actual. Para análisis histórico sería necesario `LK_KYC_VAULT_USER_PH`.
- **Same Day solo en MLB y MLC**: No ofrecer este dato para MLA ni MLM.
- **Cobertura Sameday en expansión**: El % de recambios Sameday vs Otra modalidad depende de la cobertura geográfica, que varía mes a mes.

**¿Formato especial?**
Porcentajes con 1 decimal. Coberturas con 2 decimales (Dato 2).

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial — consolidado de Top Off, Same Day, Principalidad, PF-PJ |
