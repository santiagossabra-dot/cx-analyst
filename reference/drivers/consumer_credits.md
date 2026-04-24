# Driver: Consumer Credits

- **MP_PRODUCT**: Consumer Credits
- **Driver**: Créditos activos en cartera (Consumer)
- **Tablas**: DM_CRD_LOG + BT_MP_CREDITS_CREDIT_DETAIL + LK_MP_CREDITS_PRODUCT_DEF
- **Agregación**: COUNT (Stock)
- **Sites**: Todos

⚠️ IMPORTANTE: Solo consultar a fin de mes (foto mensual)

## Query

```sql
-- ⚠️ IMPORTANTE: Solo consultar a fin de mes (foto mensual)
SELECT
    CLOG.TIM_DAY AS period,
    TRIM(CRD.SIT_SITE_ID) AS SIT_SITE_ID,
    CASE
        WHEN UPPER(CRD.CRD_CREDIT_TYPE) = 'CONSUMER' AND UPPER(CRD.CRD_CREDIT_SUBTYPE) = 'DINERO_EXTRA' THEN 'DINERO_EXTRA'
        WHEN UPPER(CRD.CRD_CREDIT_TYPE) = 'CONSUMER' AND UPPER(CRD.TPV_SEGMENT_ID) = 'PERSONAL LOAN' THEN 'PERSONAL_LOANS'
        WHEN UPPER(CRD.CRD_CREDIT_TYPE) = 'CONSUMER' THEN 'BNPL'
        ELSE CRD.CRD_CREDIT_SUBTYPE
    END AS subproducto,
    COUNT(DISTINCT CLOG.CRD_CREDIT_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.DM_CRD_LOG` CLOG
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CREDITS_CREDIT_DETAIL` CRD
    ON CLOG.CRD_CREDIT_ID = CRD.CRD_CREDIT_ID
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_CREDITS_PRODUCT_DEF` P
    ON UPPER(CRD.CRD_PRODUCT_ID) = UPPER(P.CRD_PROD_DEF_TYPE_ID)
WHERE CLOG.TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
    AND UPPER(CLOG.CRD_STATUS_AT_PHOTO_TIME) = 'CREDITED'
    AND CLOG.DAYS_PAST_DUE <= 180
    AND CLOG.REMAINING_CAPITAL > 0
    AND CLOG.TIM_DAY = LAST_DAY(CLOG.TIM_DAY)
    AND P.CRD_PROD_DEF_PRODUCT = 'CONSUMER'
GROUP BY 1, 2, 3
```

## Notas técnicas

⚠️ **Foto de fin de mes**: Igual que Merchant Credits, solo datos a fin de mes.
