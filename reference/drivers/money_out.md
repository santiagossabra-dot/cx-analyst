# Driver: Money Out (Retiros + Money Transfer)

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Retiros, Money Transfer
- **Driver**: TPN retiros + P2P + transfers
- **Tablas**: BT_MP_WITHDRAWALS + BT_MP_PAYOUTS + BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: Todos

Agrupación: `MP_PRODUCT_DETAIL IN ('Retiros', 'Money Transfer')`

⚠️ QUERY DE PRODUCCIÓN - Driver oficial para Money Out. Incluye: Withdrawals + Payouts (por site) + P2P interno + Money Transfer. Excluye: status 'cancelled', special collectors.

⚠️ CRÍTICO: El driver de Money Out tiene lógica compleja por site. NO usar filtros genéricos.

## Lógica por site

| Site | Componentes | Tabla | Providers/Filtros |
|:-----|:------------|:------|:------------------|
| **MLA** | Withdrawals | BT_MP_WITHDRAWALS | bank, bank_express (excluye cancelled) |
| | P2P interno | BT_MP_PAY_PAYMENTS | `MP_PROD_ID = 'c3mr6imf08vvhr8h5bjg'` |
| | Transfers | BT_MP_PAYOUTS | `coelsa, coelsa_pull, prisma, bind` |
| | Money Transfer | BT_MP_PAY_PAYMENTS | `Wallet + Money Transfer` (excl. P2P interno) |
| **MLB** | Withdrawals | BT_MP_WITHDRAWALS | bank, bank_express (excluye cancelled) |
| | SPI | BT_MP_PAYOUTS | `spi` + `PYT_PRDCTN_TRAN_IND = 1` + exclusiones |
| | Money Transfer | BT_MP_PAY_PAYMENTS | `Wallet + Money Transfer` |
| **MLM** | Withdrawals | BT_MP_WITHDRAWALS | bank, bank_express (excluye cancelled) |
| | Transfers | BT_MP_PAYOUTS | `citi_onl, stp, spei` |
| | Money Transfer | BT_MP_PAY_PAYMENTS | `Wallet + Money Transfer` |
| **MLC** | Withdrawals | BT_MP_WITHDRAWALS | bank, bank_express (excluye cancelled) |
| | Transfers | BT_MP_PAYOUTS | `cca` |
| | Money Transfer | BT_MP_PAY_PAYMENTS | `Wallet + Money Transfer` |

## Query

```sql
-- ⚠️ QUERY DE PRODUCCIÓN - Driver oficial para Money Out
-- Incluye: Withdrawals + Payouts (por site) + P2P interno + Money Transfer
-- Excluye: status 'cancelled', special collectors

WITH RETIROS_TPNP2P_PREV AS (
    -- 1. WITHDRAWALS (todos los sites)
    -- Retiros a banco: bank, bank_express
    SELECT
        DATE_TRUNC(WIT.WIT_CREATED_DT, DAY) AS FECHA,
        WIT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT WIT_WITHDRAWAL_ID) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_WITHDRAWALS` WIT
    WHERE CAST(WIT.WIT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND WIT.CUS_CUST_ID NOT IN (
            SELECT COLLECTOR_ID
            FROM `meli-bi-data.WHOWNER.LK_MP_SPECIAL_COLLECTORS`
            WHERE COALESCE(INITIATIVE, 'Otro') NOT IN ('instore', 'single_player')
        )
        AND WIT.WIT_STATUS_ID NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 2. P2P INTERNO (solo MLA)
    -- Transferencias entre cuentas MP (producto específico)
    SELECT
        DATE_TRUNC(pay_created_dt, DAY) AS FECHA,
        p.sit_site_id AS SITE_ID,
        COUNT(*) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` p
    WHERE p.MP_PROD_ID = 'c3mr6imf08vvhr8h5bjg'
        AND p.sit_site_id = 'MLA'
        AND CAST(pay_created_dt AS DATE) BETWEEN '{start_date}' AND '{end_date}'
    GROUP BY 1, 2

    UNION ALL

    -- 3. SPI (solo MLB)
    -- Transferencias instantáneas Brasil
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, DAY) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLB'
        AND PYT.PYT_PROVIDER_ID = 'spi'
        AND PYT.PYT_PRDCTN_TRAN_IND = 1
        AND PAYOUT_STATUS NOT IN ('cancelled')
        AND PYT.PAYOUT_ID NOT IN (
            SELECT PAYOUT_ID
            FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS`
            WHERE CAST(PYT_CREATED_DT AS DATE) > '2021-10-01'
                AND SIT_SITE_ID = 'MLB'
                AND PYT_PROVIDER_ID = 'spi'
                AND UPPER(PYT_PRODUCT_ID) IN (
                    'BTVLSFPO1F60OR8RLSJ0', 'BTVLT19O1F60OR8RLSJG',
                    'C20LV2DKGKUA5JAMS5OG', 'CAHJL8FNCMK38E5A4S40', 'CAHJLJ3GSIO8TJ90GKL0'
                )
        )
    GROUP BY 1, 2

    UNION ALL

    -- 4. TRANSFERS MLM
    -- Transferencias México: SPEI y proveedores
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, DAY) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLM'
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('citi_onl', 'stp', 'spei')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 5. TRANSFERS MLC
    -- Transferencias Chile: CCA
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, DAY) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLC'
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('cca')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 6. TRANSFERS MLA
    -- Transferencias Argentina: COELSA, Prisma, Bind
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, DAY) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLA'
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('coelsa', 'coelsa_pull', 'prisma', 'bind')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 7. MONEY TRANSFER (todos los sites)
    -- P2P entre usuarios (excluyendo P2P interno ya contado)
    -- ⚠️ Nota: Este componente NO incluye filtro PAY_STATUS_ID NOT IN ('cancelled').
    -- Esto es intencional: TPV_FLAG = 1 ya actúa como filtro de transacciones válidas
    -- para este segmento. No agregar el filtro de cancelled sin validar primero.
    SELECT
        DATE_TRUNC(PAY.PAY_MOVE_DATE, DAY) AS FECHA,
        PAY.SIT_SITE_ID AS SITE_ID,
        SUM(CASE
            WHEN PAY.TPV_SEGMENT_ID = 'Wallet'
                AND PAY.TPV_SEGMENT_DETAIL = 'Money Transfer'
                AND PAY.MP_PROD_ID <> 'c3mr6imf08vvhr8h5bjg'
            THEN 1 ELSE NULL
        END) AS RETIROS
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` PAY
    WHERE PAY.TPV_FLAG = 1
        AND CAST(PAY.PAY_MOVE_DATE AS DATE) BETWEEN '{start_date}' AND '{end_date}'
    GROUP BY 1, 2
)
SELECT
    FECHA,
    SITE_ID,
    SUM(RETIROS) AS RETIROS_TPN_P2P
FROM RETIROS_TPNP2P_PREV
GROUP BY 1, 2
ORDER BY 1, 2
```

## Errores comunes a evitar

- ❌ Usar `PAYOUT_STATUS = 'approved'` → Usar `NOT IN ('cancelled')`
- ❌ Incluir `bind_qr`, `bind_mep`, `transfer_qr_mla` en MLA → NO están en el driver oficial
- ❌ Olvidar excluir special collectors en Withdrawals
- ❌ Olvidar el P2P interno (`MP_PROD_ID = 'c3mr6imf08vvhr8h5bjg'`) para MLA
- ❌ Status: Excluye solo `cancelled` (incluye approved, rejected, refunded, etc.)
- ❌ No confundir: bind ≠ bind_qr ≠ bind_mep (la query usa solo `bind`)

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLA | ~530-570M TPN/mes |
| MLB | ~200-250M TPN/mes |
| MLM | ~50-80M TPN/mes |
