# Driver: Tu Dinero

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Deudas, Deudas y liberacion de dinero, Mi dinero, Tu Dinero
- **Driver**: Deudas + Liberaciones + Dinero Retenido
- **Tablas**: BT_MP_DISB_DEBT + BT_MP_RELEASE
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

Agrupación: `MP_PRODUCT_DETAIL IN ('Deudas', 'Deudas y liberacion de dinero', 'Mi dinero', 'Tu Dinero')`

## Query

```sql
WITH drivers AS (
  -- Deudas
  SELECT
    debt_site_id AS site_id,
    DATE_TRUNC(DATE(COALESCE(debt_updated_at, debt_created_at)), MONTH) AS period,
    COUNT(*) AS operaciones,
    'deudas' AS tipo_driver
  FROM `meli-bi-data.WHOWNER.BT_MP_DISB_DEBT`
  WHERE debt_site_id IN ('MLB', 'MLA', 'MLM')
    AND (DATE(debt_created_at) BETWEEN '{start_date}' AND '{end_date}'
         OR DATE(debt_updated_at) BETWEEN '{start_date}' AND '{end_date}')
  GROUP BY 1, 2

  UNION ALL

  -- Liberaciones
  SELECT
    SIT_SITE_ID AS site_id,
    DATE_TRUNC(DATE(RELEASE_DATE_CREATED), MONTH) AS period,
    COUNT(DISTINCT RELEASE_ID) AS operaciones,
    'liberaciones' AS tipo_driver
  FROM `meli-bi-data.WHOWNER.BT_MP_RELEASE`
  WHERE SIT_SITE_ID IN ('MLB', 'MLA', 'MLM')
    AND DATE(RELEASE_DATE_CREATED) BETWEEN '{start_date}' AND '{end_date}'
    AND RELEASE_REASON NOT LIKE '%refunded%'
  GROUP BY 1, 2

  UNION ALL

  -- Dinero Retenido
  SELECT
    debt_site_id AS site_id,
    DATE_TRUNC(DATE(COALESCE(debt_updated_at, debt_created_at)), MONTH) AS period,
    COUNT(DISTINCT debt_id) AS operaciones,
    'dinero_retenido' AS tipo_driver
  FROM `meli-bi-data.WHOWNER.BT_MP_DISB_DEBT`
  WHERE debt_site_id IN ('MLB', 'MLA', 'MLM')
    AND (DATE(debt_created_at) BETWEEN '{start_date}' AND '{end_date}'
         OR DATE(debt_updated_at) BETWEEN '{start_date}' AND '{end_date}')
    AND DEBT_DEBT_TYPE_ID IN (206, 270, 301, 302, 303, 304, 311, 312, 313, 314, 319, 324, 337, 341, 353, 362, 363, 366, 381, 402, 424, 442, 465, 466, 467, 468, 469, 470, 472, 473, 492)
  GROUP BY 1, 2
)

SELECT
  site_id AS SIT_SITE_ID,
  period,
  SUM(operaciones) AS driver_value
FROM drivers
GROUP BY 1, 2
```

## Notas

El driver puede desglosarse por tipo (`deudas`, `liberaciones`, `dinero_retenido`) si se requiere análisis granular.
