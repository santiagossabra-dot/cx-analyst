# Driver: Money In

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Money In
- **Driver**: TPN fondeos (CVU, PIX, TED, etc.)
- **Tabla**: BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

⚠️ CRÍTICO: Filtros diferentes por site - usar query correspondiente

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
    AND pay.PAY_PAYMENT_METHOD_ID IN ('cvu', 'debin_transfer')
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
    AND pay.PAY_PAYMENT_METHOD_ID IN ('pix', 'Pix_am', 'ted')
    AND pay.pay_status_id NOT IN ('cancelled')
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
    AND pay.PAY_PAYMENT_METHOD_ID IN ('banamex', 'bancomer', 'clabe', 'debmaster', 'debvisa', 'oxxo', 'account_money')
    AND pay.MP_PROD_ID != 'C1QVS16U7ERUJONI99SG'
    AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2
```
