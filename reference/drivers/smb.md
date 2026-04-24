# Driver: SMB (TPN Sell Tools + Transferencias)

- **Tipo**: Segmento (no es un MP_PRODUCT)
- **Driver**: TPN Sell Tools + TPN Transferencias
- **Tabla Driver**: LK_MP_MASTER_SELLERS + LK_MP_SEGMENTATION_SELLERS
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

⚠️ SMB tiene lógica propia de INCOMING y DRIVER. NO usar las queries estándar de incoming.

## Tablas involucradas

| Tabla | Rol |
|:------|:----|
| `LK_MP_MASTER_SELLERS` | Driver (TPN) + clasificación actividad MP/ML |
| `LK_MP_SEGMENTATION_SELLERS` | Segmentación de sellers (SMB, producto) |
| `LK_KYC_VAULT_USER` | Entity type (persona física/jurídica) |
| `BT_CX_CONTACTS_WITH_MIX` | Incoming (casos, con product mix pre-calculado) |
| `LK_CX_PROCESS_ADM` | Enriquecimiento: proceso |
| `LK_MP_CARTERA_ASESORADA_SELLERS` | Enriquecimiento: cartera asesorada |
| `LK_CX_TEAM_ADMIN` | Enriquecimiento: equipo |
| `LK_CX_PROCESS_PRODUCT_V2` | Enriquecimiento: metodología |

---

## DRIVER

**Métrica:** `SUM(TPN_SELL_TOOLS + TPN_TRS)` = TPN Total

**Filtros obligatorios:**
- `SEGMENT_PYL = 'SELLER'` (viene de `LK_MP_SEGMENTATION_SELLERS`, alias S)
- `CUST_SEGMENT_CROSS IN ('SMB')` (de `LK_MP_MASTER_SELLERS`, alias M)
- `SIT_SITE_ID IN ('MLA', 'MLB', 'MLM')`

**Particularidad:** Permite apertura por producto interno (`S.CUST_PRODUCT_DETAIL`) y entity type (`K.KYC_ENTITY_TYPE`). Para CR base, agrupar solo por mes y site.

### Query base (driver para CR)

```sql
SELECT
    DATE_TRUNC(TIM_DAY, MONTH) AS period,
    m.SIT_SITE_ID,
    SUM(TPN_SELL_TOOLS + TPN_TRS) AS driver_value
FROM `meli-bi-data.WHOWNER.LK_MP_MASTER_SELLERS` M
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
    ON S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', M.TIM_DAY) AS NUMERIC)
    AND S.CUS_CUST_ID = M.CUS_CUST_ID
WHERE m.SIT_SITE_ID IN ({sites})
    AND S.SEGMENT_PYL = 'SELLER'
    AND m.CUST_SEGMENT_CROSS IN ('SMB')
    AND TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
ORDER BY 1, 2
```

### Query completa (con apertura por producto y entity type)

```sql
SELECT
    DATE_TRUNC(TIM_DAY, MONTH) AS period,
    m.SIT_SITE_ID,
    m.CUST_SEGMENT_CROSS,
    S.CUST_PRODUCT_DETAIL,
    K.KYC_ENTITY_TYPE,
    SUM(TPN_SELL_TOOLS + TPN_TRS) AS driver_value
FROM `meli-bi-data.WHOWNER.LK_MP_MASTER_SELLERS` M
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
    ON S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', M.TIM_DAY) AS NUMERIC)
    AND S.CUS_CUST_ID = M.CUS_CUST_ID
LEFT JOIN `meli-bi-data.WHOWNER.LK_KYC_VAULT_USER` K
    ON K.CUS_CUST_ID = M.CUS_CUST_ID
WHERE m.SIT_SITE_ID IN ({sites})
    AND S.SEGMENT_PYL = 'SELLER'
    AND m.CUST_SEGMENT_CROSS IN ('SMB')
    AND TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
GROUP BY ALL
```

## Volumetrías esperadas

| Site | TPN Total/mes |
|:-----|:--------------|
| MLB | ~210-220M |
| MLA | ~145-155M |
| MLM | ~30-35M |

---

## ⚠️ INCOMING OVERRIDE (query propia - NO usar incoming estándar)

SMB tiene una query de incoming propia que **reemplaza** la query estándar de `BT_CX_CONTACTS`. La diferencia clave es la **exclusión de sellers ML-only**: sellers cuya única actividad es Mercado Libre (no Mercado Pago) se excluyen del incoming.

### Diferencias con incoming estándar

| Aspecto | Incoming estándar | Incoming SMB |
|:--------|:-----------------|:-------------|
| Segmentación | `LK_MP_MAUS_SEGMENTATION` | `LK_MP_SEGMENTATION_SELLERS` |
| Exclusión ML | No aplica | Excluye sellers con actividad solo en ML |
| Filtro automáticos | No | `FLAG_AUTO NOT IN (1)` |
| Filtro producto | — | `MP_PRODUCT_DETAIL IS NOT NULL` (solo BU MP) |
| Filtro CR | `FLAG_EXCLUDE_NUMERATOR_HR = 0` + `CAST(FLAG_AUTO AS INT64) = 0` + `MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL` | Solo `FLAG_EXCLUDE_NUMERATOR_HR = 0` + `CAST(FLAG_AUTO AS INT64) = 0` |

### Lógica de exclusión ML (crítica)

```
Para cada seller SMB con incoming:
1. Buscar su actividad en LK_MP_MASTER_SELLERS (MAS_FLAG)
2. Si MAS_FLAG_SELL_TOOLS = 0 AND MAS_FLAG_TRS = 0
   AND (MAS_FLAG_ON_OTHERS = 1 OR MAS_FLAG_ON_NEW = 1)
   → Clasificar como 'ML' (seller de Mercado Libre)
3. Resto → 'MP' (seller de Mercado Pago)
4. EXCLUIR del incoming a los sellers clasificados como 'ML'
```

Sin esta exclusión, el incoming se infla con contactos de sellers que no operan en MP.

### Query de incoming SMB (USAR ESTA, no la estándar)

```sql
WITH INCOMING_BU_MP_seg_sel AS (
    SELECT
        INC.CAS_CASE_ID,
        INC.CUS_CUST_ID,
        FIRST_OUTGOING_CASE_DATE
    FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
        ON S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', CAST(INC.FIRST_OUTGOING_CASE_DATE AS DATE)) AS NUMERIC)
        AND S.CUS_CUST_ID = INC.CUS_CUST_ID
    WHERE CAST(INC.FIRST_OUTGOING_CASE_DATE AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND S.SEGMENT_PYL = 'SELLER'
        AND S.CUST_SEGMENT_CROSS IN ('SMB')
),

ACTIVIDAD_SELLER AS (
    SELECT
        M.CUS_CUST_ID,
        CAST(FORMAT_DATE('%Y%m', CAST(M.TIM_DAY AS DATE)) AS NUMERIC) AS MES,
        CASE
            WHEN MAX(M.MAS_FLAG.MAS_FLAG_SELL_TOOLS) = 0
                AND MAX(M.MAS_FLAG.MAS_FLAG_TRS) = 0
                AND (MAX(M.MAS_FLAG.MAS_FLAG_ON_OTHERS) = 1 OR MAX(M.MAS_FLAG.MAS_FLAG_ON_NEW) = 1)
            THEN 'ML'
            ELSE 'MP'
        END AS ATIVIDADE
    FROM `meli-bi-data.WHOWNER.LK_MP_MASTER_SELLERS` M
    RIGHT JOIN INCOMING_BU_MP_seg_sel INC
        ON INC.CUS_CUST_ID = M.CUS_CUST_ID
        AND CAST(FORMAT_DATE('%Y%m', CAST(INC.FIRST_OUTGOING_CASE_DATE AS DATE)) AS NUMERIC)
            = CAST(FORMAT_DATE('%Y%m', CAST(M.TIM_DAY AS DATE)) AS NUMERIC)
    WHERE M.TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
    GROUP BY 1, 2
)

SELECT
    DATE_TRUNC(INC.FIRST_OUTGOING_CASE_DATE, MONTH) AS MES,
    INC.SIT_SITE_ID,
    INC.PROCESS_NAME,
    INC.MP_PRODUCT_WITH_MIX AS PRODUCTO,
    INC.MP_PRODUCT_DETAIL_WITH_MIX AS PRODUCTO_DETALLE,
    INC.CDU,
    INC.SUB_CDU,
    INC.SOLUTION_ID,
    INC.SOLUTION_NAME,
    INC.SOURCE_ID,
    SUM(INC.INCOMING_PRODUCT_MIX) AS incoming
FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
JOIN INCOMING_BU_MP_seg_sel MP ON MP.CAS_CASE_ID = INC.CAS_CASE_ID
LEFT JOIN ACTIVIDAD_SELLER AC
    ON AC.CUS_CUST_ID = INC.CUS_CUST_ID
    AND AC.MES = CAST(FORMAT_DATE('%Y%m', CAST(INC.FIRST_OUTGOING_CASE_DATE AS DATE)) AS NUMERIC)
WHERE AC.ATIVIDADE NOT IN ('ML')
GROUP BY ALL
```

### Notas de adaptación

- La query original incluye JOINs de enriquecimiento adicionales (`LK_CX_PROCESS_ADM`, `LK_MP_CARTERA_ASESORADA_SELLERS`, `LK_CX_TEAM_ADMIN`, `LK_CX_PROCESS_PRODUCT_V2`). Se omiten aquí por brevedad ya que no afectan el cálculo de incoming. Agregar si se necesitan esos campos.
- Para análisis por dimensión (CDU, Proceso, etc.), ajustar el GROUP BY del SELECT final.
- El `SIT_SITE_ID` filter se puede agregar en el CTE `INCOMING_BU_MP_seg_sel` si se quiere limitar por site.
- El `INCOMING_PRODUCT_MIX` ya está pre-calculado en `BT_CX_CONTACTS_WITH_MIX` — usar `SUM(INC.INCOMING_PRODUCT_MIX)` directamente.
- Para muestreo cualitativo, se debe mantener la misma lógica de exclusión ML al hacer JOIN con `BT_CX_STUDIO_SAMPLE`.
