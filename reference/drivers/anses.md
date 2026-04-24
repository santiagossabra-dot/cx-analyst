# Driver: Anses

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Anses
- **Driver**: TPN Anses
- **Tabla**: BT_MP_CASHBACK
- **Agregación**: SUM (Flow)
- **Sites**: MLA (exclusivo Argentina)

## Query

```sql
SELECT
  DATE_TRUNC(cbck_date_created, MONTH) AS period,
  'MLA' AS SIT_SITE_ID,
  COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_CASHBACK`
WHERE cbck_date_created BETWEEN '{start_date}' AND '{end_date}'
  AND CBCK_FINANCIAL_CECO = 'CECO-ANSES'
GROUP BY 1, 2
```
