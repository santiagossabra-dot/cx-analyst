# Driver: QR

- **MP_PRODUCT**: QR
- **Driver**: TPN QR
- **Tabla**: DM_CX_CR_WALLET
- **Agregación**: GROUP BY ALL (pre-agregado)
- **Sites**: Todos

> Desde Ene 2026: incluye buyer + seller. `MP_PRODUCT = 'QR'`.
> Los valores TPN vienen pre-agregados por site/mes. Usar GROUP BY ALL, NO SUM.
>
> ⚠️ CRÍTICO - Ajuste por site:
> - **MLA, MLM**: Driver = `TPN_QR`
> - **MLB**: Driver = `TPN_QR - TPN_PIX_COBRANCA`
>
> En MLB, `TPN_PIX_COBRANCA` está incluido dentro de `TPN_QR` en la tabla, pero pertenece al driver de Single Player.
> Se resta para evitar doble conteo (ya que Single Player usa `TPN_POSPAGO + TPN_PREPAGO + TPN_PIX_COBRANCA`).

## Query

```sql
SELECT
    MONTH_ID AS period,
    SIT_SITE_ID,
    CASE SIT_SITE_ID
        WHEN 'MLB' THEN COALESCE(TPN_QR, 0) - COALESCE(TPN_PIX_COBRANCA, 0)
        ELSE TPN_QR
    END AS driver_value
FROM `meli-bi-data.WHOWNER.DM_CX_CR_WALLET`
WHERE MONTH_ID BETWEEN '{start_date}' AND '{end_date}'
    AND CLASSIFICATION_ID = 4
    AND PRODUCT_DETAIL IN ('QR', 'Seller QR')
GROUP BY ALL
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLA | ~147M TPN/mes |
| MLB | ~309M TPN_QR bruto / ~290M neto (TPN_QR - TPN_PIX_COBRANCA) |
| MLM | 0 (sin data en DM_CX_CR_WALLET) |
