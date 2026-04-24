# Driver: Remesas

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Remesas
- **Driver**: TPN remesas internacionales
- **Tabla**: BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: MLM (exclusivo México)

## Query

```sql
SELECT
  DATE_TRUNC(pay.PAY_CREATED_DT, MONTH) AS period,
  pay.SIT_SITE_ID,
  COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` pay
WHERE CAST(pay.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
  AND pay.tpv_segment_id = 'Account Fund'
  AND pay.SIT_SITE_ID = 'MLM'
  AND pay.MP_PROD_ID IN (
    'BTKAQEEHDNLM3TT37T5G0', 'BQIB61J5359001N5D940', 'CDN655AVVSU69EBH1GN0',
    'C80KJK5VR7MJABJQUUR0', 'CK4TB3HKND2VIQQ2FIUG', 'CKI42D6I86MHF6C24FHG',
    'CVSNIQUIIH6FH5RPN4T0', 'CS4JDVLG76A02BE565L0', 'CSIH7H6NDJQPNU1DEUGG',
    'D0H05GOHOB42LB37B330'
  )
  AND pay.pay_status_id NOT IN ('cancelled')
GROUP BY 1, 2
```
