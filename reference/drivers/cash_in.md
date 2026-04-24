# Driver: Cash In

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Cash In
- **Driver**: TPN depósitos físicos (Rapipago, OXXO, etc.)
- **Tabla**: BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

⚠️ CRÍTICO: Filtros por MP_PROD_ID diferentes por site

## Query MLA

```sql
SELECT
    DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
    pay.SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE CAST(pay.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
    AND pay.tpv_segment_id = 'Account Fund'
    AND pay.SIT_SITE_ID = 'MLA'
    AND pay.MP_PROD_ID IN ('C1QVS16U7ERUJONI99SG', 'c3mqvfvs08dv8b9e8gq0', 'BF3L8CVP2P4001H0L230')
    AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2
```

## Query MLB

```sql
SELECT
    DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
    pay.SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE CAST(pay.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
    AND pay.tpv_segment_id = 'Account Fund'
    AND pay.SIT_SITE_ID = 'MLB'
    AND pay.MP_PROD_ID IN ('BF3L8CVP2P4001H0L230')
    AND pay.pay_status_id NOT IN ('cancelled', 'pending')
GROUP BY 1, 2
```

## Query MLM

```sql
SELECT
    DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
    pay.SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE CAST(pay.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
    AND pay.tpv_segment_id = 'Account Fund'
    AND pay.SIT_SITE_ID = 'MLM'
    AND pay.MP_PROD_ID IN ('C1QVS16U7ERUJONI99SG', 'BCDF4NKUFN0001HBA8HG')
    AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2
```
