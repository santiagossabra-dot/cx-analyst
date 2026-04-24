# Driver: Dólar (MEP/MULC)

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Dolar MEP
- **Driver**: TPN compra/venta + transfers
- **Tablas**: BT_MP_PAYOUTS + BT_MP_DA_MEP + BT_MP_PAY_PAYIN
- **Agregación**: SUM (Flow)
- **Sites**: MLA (exclusivo Argentina)

## Query

```sql
WITH TRANSACCIONES_DOLAR AS (
  -- TRANSFERENCIAS (Transfer OUT & P2P)
  SELECT
    PYT_CREATED_DT AS fecha_operacion,
    CAST(PAYOUT_ID AS STRING) AS transaction_id
  FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` pyt
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_DA_MEP_ACCOUNTS` acc ON pyt.CUS_CUST_ID = acc.CUS_CUST_ID
  WHERE PYT_CREATED_DT BETWEEN '{start_date}' AND '{end_date}'
    AND PAYOUT_TYPE = 'transfer'
    AND UPPER(PYT_PRODUCT_ID) IN ('CL556RHLB99DTJOAQ2AG', 'CQPS7RADQHIK8NAIP850')

  UNION ALL

  -- COMPRAS Y VENTAS (MEP & MULC)
  SELECT
    CASE
      WHEN MEP_OPERATION_TYPE = 'sell' AND MEP_OPERATION_STATUS <> 'cancelled' THEN MEP_READY_AT
      WHEN MEP_OPERATION_TYPE = 'sell' AND MEP_OPERATION_STATUS = 'cancelled' THEN MEP_CANCELLED_AT
      WHEN MEP_OPERATION_TYPE = 'buy' AND MEP_OPERATION_STATUS = 'processed' THEN MEP_PROCESSED_AT
      WHEN MEP_OPERATION_TYPE = 'buy' AND MEP_OPERATION_STATUS = 'cancelled' THEN MEP_CANCELLED_AT
      WHEN MEP_OPERATION_TYPE = 'buy' AND MEP_OPERATION_STATUS <> 'processed' THEN MEP_READY_AT
    END AS fecha_operacion,
    MEP_TRANSACTION_ID AS transaction_id
  FROM `meli-bi-data.WHOWNER.BT_MP_DA_MEP` op
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_DA_MEP_ACCOUNTS` acc ON op.CUS_CUST_ID = acc.CUS_CUST_ID
  WHERE MEP_READY_AT BETWEEN '{start_date}' AND '{end_date}'

  UNION ALL

  -- MONEY IN (dólar)
  SELECT
    PYN_CREATED_DATE AS fecha_operacion,
    CAST(PAY_PAYMENT_ID AS STRING) AS transaction_id
  FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYIN` mi
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_DA_MEP_ACCOUNTS` acc ON mi.CUS_CUST_ID_SEL = acc.CUS_CUST_ID
  WHERE SIT_SITE_ID = 'MLA'
    AND MP_PROD_ID = 'CV83D9OI2KJBVOR0G8IG'
    AND PYN_CREATED_DATE BETWEEN '{start_date}' AND '{end_date}'
)

SELECT
  DATE_TRUNC(fecha_operacion, MONTH) AS period,
  'MLA' AS SIT_SITE_ID,
  COUNT(DISTINCT transaction_id) AS driver_value
FROM TRANSACCIONES_DOLAR
WHERE fecha_operacion IS NOT NULL
GROUP BY 1, 2
```
