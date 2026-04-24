# Driver: Cards (Débito)

- **MP_PRODUCT**: Cards
- **Driver**: TPN (pagos + extracciones débito)
- **Tabla**: BT_DBT_TRANSACTIONS
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM, MLC

## Query

```sql
SELECT
    DATE_TRUNC(T.DBT_CREATION_DATETIME, MONTH) AS period,
    T.SIT_SITE_ID,
    COUNT(DISTINCT T.DBT_TRANSACTION_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_DBT_TRANSACTIONS` T
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CARD_ISSUER_ACCOUNTS` CIA
    ON T.DBT_CARD_ID = CIA.CARD_ISS_ACC_ID
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_CARD` C
    ON C.CARD_ID = CIA.CARD_ID
WHERE DATE(T.DBT_CREATION_DATETIME) BETWEEN '{start_date}' AND '{end_date}'
    AND T.dbt_type = 'authorization'
    AND T.DBT_SUBTYPE IN ('purchase', 'withdraw', 'purchase_extracash')
    AND T.SIT_SITE_ID IN ({sites})
    AND C.CARD_STATUS_INTERNAL_REASON NOT LIKE '%deprecated%'
    AND T.DBT_STATUS = 'approved'
GROUP BY 1, 2
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLA | ~42M TPN/mes |
| MLB | ~82M TPN/mes |
| MLM | ~35M TPN/mes |
