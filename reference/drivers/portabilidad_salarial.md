# Driver: Portabilidad Salarial

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Portabilidad Salarial
- **Driver**: TPN portabilidad salarial
- **Tabla**: BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: MLB (exclusivo Brasil)

## Query

```sql
SELECT
  DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
  pay.SIT_SITE_ID,
  COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE CAST(pay.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
  AND pay.tpv_segment_id = 'Account Fund'
  AND pay.SIT_SITE_ID = 'MLB'
  AND pay.MP_PROD_ID = 'BSGE1G89QS3001K5A0F0'
  AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2
```
