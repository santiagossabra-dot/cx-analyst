# Driver: Online Payments

- **MP_PRODUCT**: Online Payments
- **Subproductos**: COW, Link de pago, API, Wallet Connect, Suscripciones
- **Driver**: TPN pagos online
- **Tablas**: BT_MP_PAY_PAYMENTS + LK_MP_MERCHANT_SERV_PAYMENT
- **Agregación**: SUM (Flow)
- **Sites**: Todos

## Query

```sql
SELECT
    DATE_TRUNC(p.PAY_MOVE_DATE, MONTH) AS period,
    p.SIT_SITE_ID,
    CASE
        WHEN prod.product IN ('COW', 'COW - SUBSCRIPTION', 'COW - MARKETPLACE') THEN 'COW'
        WHEN prod.product IN ('API', 'API - SUBSCRIPTION', 'API - MARKETPLACE') THEN 'API'
        WHEN prod.product IN ('LINK', 'BUTTON') THEN 'LINK'
        WHEN prod.product IN ('WALLET BUTTON', 'WALLET CONNECT') THEN 'WALLET_CONNECT'
        WHEN prod.product IN ('SUBSCRIPTION') THEN 'SUSCRIPCIONES'
        ELSE 'OTROS'
    END AS subproducto,
    COUNT(p.PAY_PAYMENT_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` p
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_MERCHANT_SERV_PAYMENT` prod
    ON p.PAY_PAYMENT_ID = prod.PAY_PAYMENT_ID
WHERE p.TPV_FLAG = 1
    AND p.TPV_SEGMENT_ID = 'Aggregator'
    AND p.PAY_MOVE_DATE BETWEEN '{start_date}' AND '{end_date}'
    AND prod.product IN (
        'API', 'API - SUBSCRIPTION', 'API - MARKETPLACE',
        'COW', 'COW - SUBSCRIPTION', 'COW - MARKETPLACE',
        'LINK', 'BUTTON',
        'WALLET BUTTON', 'WALLET CONNECT',
        'SUBSCRIPTION',
        'TELEVENTAS', 'WHATSAPP', 'CORONA VOUCHER',
        'MONEY TRANSFER PUSH', 'OTHER', 'PAYMENT ADDITION'
    )
GROUP BY 1, 2, 3
```

---

## ⚠️ Filtro Incoming: Proceso PNR - OP (Reclamos PNR)

Para el proceso `PNR - OP` (Reclamos PNR, proceso 1113), **solo incluir casos con `FLAG_AUTO = 0`** en la tabla `BT_CX_CONTACTS`. Los casos con FLAG_AUTO = 1 son resoluciones automáticas (~5.8K/mes) que no deben contar como incoming.

Agregar este filtro adicional en la query de incoming cuando el producto es Online Payments:

```sql
AND (INC.PROCESS_NAME != 'PNR - OP' OR INC.FLAG_AUTO = 0)
```

> **Lógica**: Si el caso NO es del proceso PNR - OP → pasa sin restricción. Si es del proceso PNR - OP → solo pasa si FLAG_AUTO = 0 (excluye los automáticos).

---

## Segmentación Buyer / Seller por Proceso

Online Payments segmenta Buyers y Sellers por `PROCESS_ID` en `BT_CX_CONTACTS` (no por tabla `LK_MP_MAUS_SEGMENTATION`).

**Procesos Buyers** (9):
`715, 1113, 1397, 1398, 1399, 1424, 1433, 1972, 1973`

**Sellers:** todos los procesos que NO están en la lista de Buyers (complemento).

→ SQL y reglas completas en `cr-analysis/skills/segmentation.md` (sección "Segmentación por Producto").
