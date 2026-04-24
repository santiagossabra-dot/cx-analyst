# Driver: Point (MAD)

- **MP_PRODUCT**: Point
- **Driver**: MAD (Monthly Active Devices)
- **Tablas**: BT_MP_PAY_MOBILE + BT_MP_PAY_PAYMENTS_POI
- **Agregación**: COUNT DISTINCT (Stock)
- **Sites**: MLA, MLB, MLM

⚠️ Base muy pesada - correr por períodos cortos (2-3 meses máx)

## Query

```sql
-- ⚠️ Base muy pesada - correr por períodos cortos (2-3 meses máx)
WITH STG_PAYMENTS AS (
    SELECT DISTINCT SAFE_CAST(PAY_PAYMENT_ID AS STRING) AS PAY_PAYMENT_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_MOBILE`
    WHERE DATE(PAY_CREATED_DT) BETWEEN '{start_date}' AND '{end_date}'
        AND SIT_SITE_ID IN ({sites})
        AND initiative_corp = 'mPos'
        AND pay_status_id = 'approved'
        AND ope_mlibre_flag = 'N'
)
SELECT
    DATE_TRUNC(CAST(pay.PAY_MOVE_DATE AS DATE), MONTH) AS period,
    pay.SITE_ID AS SIT_SITE_ID,
    COUNT(DISTINCT pay.PAY_MPOS_DEVICE_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS_POI` pay
INNER JOIN STG_PAYMENTS stg ON SAFE_CAST(pay.PAY_PAYMENT_ID AS STRING) = stg.PAY_PAYMENT_ID
WHERE DATE(pay.PAY_CREATED_DT) BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
```
