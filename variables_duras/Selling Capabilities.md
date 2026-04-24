# Selling Capabilities - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Selling Capabilities (`MP_PRODUCT = 'Selling Capabilities'`) |
| **Subproducto** | N/A (producto cross de instore payments) |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

Selling Capabilities es un producto que concentra consultas cross de los productos de instore Payments (QR, Point, Link de pagos, etc.). Las consultas típicas se relacionan con comisiones, configuración de negocio y reportes de ventas.

### Tipos de consultas principales

| Tipo | Descripción |
|:-----|:------------|
| **Experiencia de costos** | Configuración de costos: simulador, Hub de costos, consultas informativas. Foco en equipo de producto. |
| **Negociación y Quejas de Comisiones** | Negociación por reducción de comisiones, quejas por repricing o aumentos periódicos. Gestión desde equipo de negocio. |
| **Datos de tu negocio** | Onboarding y configuración: colaboradores, medios de pago aceptados, nombre del negocio. |
| **Reportes** | Reporte de ventas: descarga, errores, dudas sobre contenido. |
| **Beneficios e Incentivos** | Beneficios para sellers como programa MGM (invita y gana). |

### Contexto clave: Comisiones y escalas

Dos eventos generan picos de contactos en Selling Capabilities:

1. **Repricing (Waves)**: Aumentos de comisiones lanzados periódicamente para nivelar rentabilidad. Se comunican a audiencias específicas y generan quejas. Las audiencias son ad-hoc por wave.
2. **Caída de escala**: Sellers en "Pricing por escalas" que no alcanzan el target de facturación (TPV) caen de escala al mes siguiente → les aumentan las comisiones → contactan quejándose.

> ⚠️ **Distinción importante**: Si un seller bajó de escala, el aumento de comisiones viene por la caída de escala, **no** por repricing. No confundir ambas causas.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Usuarios con disminución de escala | Sellers cuya escala de pricing bajó respecto al mes anterior | `LK_MP_PRODUCT_PRICING` + `LK_MP_PRODUCT_PRICING_SCALE` |
| 2 | Audiencia de Repricing | Sellers impactados por una wave de repricing específica | SBOX ad-hoc (cambia por wave) |

---

## 3. Detalle de cada dato

---

### Dato 1: Usuarios con disminución de escala

**¿Para qué sirve?**
Identifica sellers cuya escala en "Pricing por escalas" disminuyó respecto al mes anterior, lo que implica un aumento de comisiones. Permite cruzar con los contactos para validar si el aumento de quejas viene por caídas de escala.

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
| `user_id` | número | CUS_CUST_ID del seller que bajó de escala | — |
| `pricing_month` | fecha | Mes en que se calculó la baja de escala | Primer día del mes |
| `scale_level` | número | Escala actual del seller post-baja | Entero ≥ 1 |
| `SIT_SITE_ID` | texto | Site del seller | MLA, MLB, MLM, MLC |

#### ¿Qué significa cada valor?

| Columna | Contexto |
|:--------|:---------|
| `scale_level` | Nivel dentro de "Pricing por escalas". Cada escala tiene comisiones distintas. Mayor escala = menores comisiones. Si baja de escala, las comisiones aumentan. |
| `pricing_month` | Mes en que se detectó la baja. La facturación que determinó la baja corresponde al mes anterior. |

#### Reglas importantes

- La facturación para mantener la escala **no contabiliza todos los productos de todos los sellers** — existen distintas tablas que contemplan algunos productos y otros no (QR, Link de pago, Checkout, Point).
- Las escalas se actualizan **mensualmente**. Un seller debe alcanzar un target de facturación (TPV) para mantenerse o subir de escala.
- Por estacionalidad, puede haber meses donde la facturación cae naturalmente → más sellers caen de escala → más quejas al mes siguiente.
- La query compara `scale_level` actual vs `prev_level` (mes anterior). Si `scale_level < prev_level` → el seller bajó de escala.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Usuarios con disminución de escala (cruzado)
-- Usa casos_base generada por el agente
-- Identifica sellers que bajaron de escala y cruza con contactos
WITH
casos_base AS ( /* generada por el agente */ ),

base_pricing AS (
    SELECT
        p.CUS_CUST_ID,
        DATE_TRUNC(p.PRICING_CREATE_DT, MONTH) AS pricing_month,
        CAST(s.SCALE_LEVEL AS INT64) AS scale_level,
        p.SIT_SITE_ID
    FROM `meli-bi-data.WHOWNER.LK_MP_PRODUCT_PRICING` p
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_PRODUCT_PRICING_SCALE` s
        ON p.PRICING_DETAIL_ID = s.PRICING_DETAIL_ID
    WHERE p.SIT_SITE_ID = '{SITE}'
        AND p.PRICING_TYPE = 'SCALE'
        AND p.PRICING_CREATE_DT >= DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 2 MONTH)
        AND p.PRICING_CREATE_DT <= '{TO_DATE}'
),

bounds AS (
    SELECT
        CUS_CUST_ID,
        MIN(pricing_month) AS min_month,
        MAX(pricing_month) AS max_month
    FROM base_pricing
    GROUP BY CUS_CUST_ID
),

calendar AS (
    SELECT
        b.CUS_CUST_ID,
        d AS pricing_month
    FROM bounds b,
    UNNEST(GENERATE_DATE_ARRAY(b.min_month, b.max_month, INTERVAL 1 MONTH)) AS d
),

pricing_full AS (
    SELECT
        c.CUS_CUST_ID,
        c.pricing_month,
        bp.scale_level,
        bp.SIT_SITE_ID
    FROM calendar c
    LEFT JOIN base_pricing bp
        ON bp.CUS_CUST_ID = c.CUS_CUST_ID
        AND bp.pricing_month = c.pricing_month
),

pricing_filled AS (
    SELECT
        CUS_CUST_ID,
        pricing_month,
        SIT_SITE_ID,
        COALESCE(
            scale_level,
            LAST_VALUE(scale_level IGNORE NULLS) OVER (
                PARTITION BY CUS_CUST_ID
                ORDER BY pricing_month
                ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
            )
        ) AS scale_level
    FROM pricing_full
),

ranked AS (
    SELECT
        *,
        LAG(scale_level) OVER (
            PARTITION BY CUS_CUST_ID
            ORDER BY pricing_month
        ) AS prev_level
    FROM pricing_filled
),

bajaron_escala AS (
    SELECT DISTINCT
        CAST(CUS_CUST_ID AS INT64) AS user_id,
        pricing_month,
        SIT_SITE_ID,
        scale_level,
        prev_level
    FROM ranked
    WHERE scale_level < prev_level
)

SELECT
    CASE WHEN be.user_id IS NOT NULL THEN 'Bajó de escala' ELSE 'Sin cambio de escala' END AS flag_baja_escala,
    be.scale_level AS escala_actual,
    be.prev_level AS escala_anterior,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN bajaron_escala be
    ON be.user_id = cb.CUS_CUST_ID
    AND be.SIT_SITE_ID = '{SITE}'
    AND be.pricing_month BETWEEN DATE_TRUNC(DATE('{FROM_DATE}'), MONTH) AND DATE_TRUNC(DATE('{TO_DATE}'), MONTH)
GROUP BY 1, 2, 3
ORDER BY casos DESC
```

#### Ejemplo de salida

| flag_baja_escala | escala_actual | escala_anterior | casos |
|:-----------------|:-------------|:---------------|------:|
| Sin cambio de escala | NULL | NULL | 3200 |
| Bajó de escala | 1 | 2 | 450 |
| Bajó de escala | 2 | 3 | 180 |
| Bajó de escala | 1 | 3 | 35 |

---

### Dato 2: Audiencia de Repricing (Waves)

**¿Para qué sirve?**
Identifica sellers impactados por una wave de repricing específica. Permite cruzar la audiencia de la wave con los contactos para validar si un pico de quejas por comisiones corresponde a un repricing reciente.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Requiere input del analista**: Las audiencias de repricing se almacenan en tablas sandbox ad-hoc que cambian con cada wave. El agente **no puede** identificar la tabla automáticamente.

#### Protocolo de ejecución

1. Si se detecta un pico en contactos de "Quejas de Comisiones" o CDUs relacionados con tasas/comisiones:
   - Informar al analista: *"Se identificó un posible pico por repricing en {SITE}. ¿Hubo una wave de repricing reciente? Si es así, compartí el nombre de la tabla SBOX con la audiencia afectada."*
2. El analista proporciona el nombre de la tabla (ej: `meli-bi-data.SBOX_WHMPBR.REPRICING_SELLERS_WAVE_4`).
3. El agente ejecuta la query con esa tabla.

#### Columnas (de la tabla SBOX de audiencia)

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CUS_CUST_ID_SEL` o `user_id` | número | ID del seller impactado por la wave de repricing | — |

> ⚠️ El nombre de la columna puede variar entre waves. Verificar el schema de la tabla SBOX proporcionada.

#### Reglas importantes

- Las waves son **ad-hoc** — no hay una tabla fija ni un calendario predefinido.
- No todos los sellers del site son impactados — solo la audiencia seleccionada por Negocio.
- Si un seller bajó de escala Y fue impactado por repricing → la causa principal es la **baja de escala** (Dato 1), no el repricing.
- Las comunicaciones del repricing se envían antes del cambio efectivo → los contactos pueden empezar días antes de que se aplique.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (template)

```sql
-- Audiencia de Repricing (cruzado)
-- Usa casos_base generada por el agente
-- ⚠️ Reemplazar {SBOX_TABLE} con la tabla proporcionada por el analista
-- ⚠️ Reemplazar {USER_ID_COLUMN} con el nombre de la columna de user_id en esa tabla
WITH
casos_base AS ( /* generada por el agente */ ),

audiencia_repricing AS (
    SELECT DISTINCT {USER_ID_COLUMN} AS user_id
    FROM `{SBOX_TABLE}`
)

SELECT
    CASE WHEN ar.user_id IS NOT NULL THEN 'Impactado por repricing' ELSE 'No impactado' END AS flag_repricing,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN audiencia_repricing ar
    ON ar.user_id = cb.CUS_CUST_ID
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| flag_repricing | casos |
|:---------------|------:|
| No impactado | 2800 |
| Impactado por repricing | 950 |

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
`CAS_CASE_ID`, `CUS_CUST_ID`, `user_id` no se muestran en distribuciones.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Baja de escala vs Repricing**: Son causas distintas de quejas por comisiones. Si un seller bajó de escala, eso explica el aumento de comisiones sin necesidad de repricing. Siempre verificar Dato 1 antes de atribuir a repricing.
- **Estacionalidad**: Meses de baja facturación (ej: Ene en MLA) pueden causar más caídas de escala al mes siguiente, generando un pico en Feb.
- **Dato 2 requiere input**: El agente no puede ejecutar el Dato 2 sin que el analista proporcione la tabla SBOX. Si el analista no tiene la tabla, reportar como no disponible.

**¿Formato especial?**
Porcentajes con 1 decimal.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial — consolidado de Waves + Usuarios que caen de escala |
