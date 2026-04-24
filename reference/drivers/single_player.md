# Driver: Single Player (ex-Wallet)

- **MP_PRODUCT**: Wallet (Single Player desde Ene 2026)
- **Subproductos**: Single Player, Utilities, Cellphone Recharge, Tolls, Transport
- **Driver**: TPN POSPAGO + TPN PREPAGO + TPN PIX COBRANCA
- **Tabla**: DM_CX_CR_WALLET
- **Agregación**: GROUP BY ALL (pre-agregado)
- **Sites**: Todos

> Desde Ene 2026. `MP_PRODUCT = 'Wallet'` excluyendo Proximity, QR, QR Interoperable.
> Los valores TPN vienen pre-agregados por site/mes. Usar GROUP BY ALL, NO SUM.

## Query

```sql
SELECT
    MONTH_ID AS period,
    SIT_SITE_ID,
    TPN_POSPAGO + TPN_PREPAGO + TPN_PIX_COBRANCA AS driver_value
FROM `meli-bi-data.WHOWNER.DM_CX_CR_WALLET`
WHERE MONTH_ID BETWEEN '{start_date}' AND '{end_date}'
    AND CLASSIFICATION_ID = 4
    AND PRODUCT_DETAIL = 'Single Player'
GROUP BY ALL
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLA | ~63M TPN/mes |
| MLB | ~21M TPN/mes |
| MLM | ~23M TPN/mes |
