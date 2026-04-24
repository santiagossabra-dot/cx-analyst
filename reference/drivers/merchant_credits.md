# Driver: Merchant Credits

- **MP_PRODUCT**: Merchant Credits
- **Driver**: Créditos activos en cartera
- **Tablas**: DM_CRD_LOG + BT_MP_CREDITS_CREDIT_DETAIL
- **Agregación**: COUNT (Stock)
- **Sites**: Todos

⚠️ IMPORTANTE: Solo consultar a fin de mes (foto mensual)

## Query

```sql
-- ⚠️ IMPORTANTE: Solo consultar a fin de mes (foto mensual)
SELECT
    DATE_TRUNC(CAST(CLOG.TIM_DAY AS DATE), MONTH) AS period,
    TRIM(CRD.SIT_SITE_ID) AS SIT_SITE_ID,
    COUNT(DISTINCT CASE
        WHEN CRD.CRD_CREDIT_TYPE IN ('MERCHANT', 'DINERO_EXPRESS')
        THEN CRD.CRD_CREDIT_ID
    END) AS driver_value
FROM `meli-bi-data.WHOWNER.DM_CRD_LOG` CLOG
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_CREDITS_CREDIT_DETAIL` CRD
    ON CRD.CRD_CREDIT_ID = CLOG.CRD_CREDIT_ID
WHERE CLOG.CRD_STATUS_AT_PHOTO_TIME = 'CREDITED'
    AND CRD.CRD_CREDIT_STATUS_ID NOT IN ('CANCELLED', 'ANNULLED', 'DEFAULTED', 'REFINANCED')
    AND CLOG.DAYS_PAST_DUE < 180
    AND CRD.CRD_CREDIT_TYPE IN ('MERCHANT', 'DINERO_EXPRESS')
    AND CLOG.TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
    AND (CLOG.TIM_DAY = LAST_DAY(CLOG.TIM_DAY) OR CLOG.TIM_DAY = CURRENT_DATE - 1)
GROUP BY 1, 2
```

## Notas técnicas

⚠️ **Foto de fin de mes**: El driver de créditos activos solo se consulta a fin de mes. No es posible obtener valores históricos de mitad de mes.

```sql
-- Filtro obligatorio
AND (TIM_DAY = LAST_DAY(TIM_DAY) OR TIM_DAY = CURRENT_DATE - 1)
```
