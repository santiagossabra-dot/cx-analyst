# Driver: Selling Capabilities (MAS)

- **MP_PRODUCT**: Selling Capabilities
- **Driver**: MAS (Monthly Active Sellers)
- **Tabla**: BT_CX_DRIVERS_CR
- **Agregación**: SUM (Stock)
- **Sites**: MLA, MLB, MLM, ROLA

## Query

```sql
SELECT
    MONTH_ID AS period,
    CASE WHEN SIT_SITE_ID IN ('MLA', 'MLB', 'MLM') THEN SIT_SITE_ID ELSE 'ROLA' END AS SIT_SITE_ID,
    SUM(MAS_MP) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_CX_DRIVERS_CR`
WHERE MONTH_ID BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLB | ~2-3M sellers activos |
