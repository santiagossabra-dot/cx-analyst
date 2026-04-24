# Driver: Cuenta Remunerada

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Cuenta Remunerada
- **Driver**: Usuarios invertidos
- **Tabla**: LK_CX_DRIVERS_DASH_ASSETS
- **Agregación**: AVG (Stock)
- **Sites**: Todos

## Query

```sql
SELECT
    DATE_TRUNC(DATE_ID, MONTH) AS period,
    SIT_SITE_ID,
    CAST(AVG(DRIVER_ASSETS) AS INT64) AS driver_value
FROM `meli-bi-data.WHOWNER.LK_CX_DRIVERS_DASH_ASSETS`
WHERE DATE_ID BETWEEN '{start_date}' AND '{end_date}'
    AND SIT_SITE_ID IN ({sites})
    AND DRIVER_ASSETS IS NOT NULL
GROUP BY 1, 2
ORDER BY 1, 2
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLA | ~20-24M usuarios |
| MLB | ~17-19M usuarios |
