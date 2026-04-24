# Driver: Cuentas Digitales (CCDD) - Nivel Producto

- **MP_PRODUCT**: Cuentas Digitales
- **Driver**: TPN retiros + P2P + transfers + fondeos (RETIROS_TPN_P2P + FONDEOS)
- **Tablas**: BT_MP_WITHDRAWALS + BT_MP_PAYOUTS + BT_MP_PAY_PAYMENTS
- **Agregación**: SUM (Flow)
- **Sites**: Todos

⚠️ QUERY OFICIAL - Driver a nivel producto "Cuentas Digitales"

⚠️ **QUERY PESADA — Tiempo estimado: 15-30+ minutos.** Escanea BT_MP_PAY_PAYMENTS (tabla masiva) + BT_MP_WITHDRAWALS + BT_MP_PAYOUTS con 5-7 UNION ALL branches. No hay tabla pre-agregada disponible. Ver protocolo de timeout en CLAUDE.md PASO 1.2.

**Usar cuando:** El usuario pide análisis de "Cuentas Digitales" como producto agregado (no un subproducto específico).

**Componentes:**
- **FONDEOS**: Account Fund (todos los sites)
- **RETIROS_TPN_P2P**:
  - Withdrawals (todos los sites)
  - P2P interno MLA
  - SPI (MLB)
  - Transfers MLM (citi_onl, stp, spei)
  - Transfers MLC (cca)
  - Transfers MLA (coelsa, coelsa_pull, prisma, bind)
  - Money Transfer Wallet (todos los sites)

## Query

```sql
-- Driver CCDD = RETIROS_TPN_P2P + FONDEOS
WITH FONDEOS AS (
    -- Fondeos Account Fund (Multi-site)
    SELECT
        DATE_TRUNC(PAY.PAY_CREATED_DT, MONTH) AS FECHA,
        PAY.SIT_SITE_ID AS SITE_ID,
        COUNT(PAY.PAY_PAYMENT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` PAY
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_PAY_PAYMENT_METHODS` PM
        ON PM.PAY_METHOD_OW_ID = PAY.PAY_PAYMENT_METHOD_ID
        AND TRIM(UPPER(PM.SIT_SITE_ID)) = TRIM(UPPER(PAY.SIT_SITE_ID))
    WHERE CAST(PAY.PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND TRIM(PAY.SIT_SITE_ID) IN ({sites})
        AND PAY.TPV_SEGMENT_ID = 'Account Fund'
        AND PAY.PAY_STATUS_ID NOT IN ('cancelled')
    GROUP BY 1, 2
),

RETIROS_TPN_P2P AS (
    -- 1. Withdrawals (todos los sites)
    SELECT
        DATE_TRUNC(WIT.WIT_CREATED_DT, MONTH) AS FECHA,
        WIT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT WIT_WITHDRAWAL_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_WITHDRAWALS` WIT
    WHERE CAST(WIT.WIT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND WIT.SIT_SITE_ID IN ({sites})
        AND WIT.CUS_CUST_ID NOT IN (
            SELECT COLLECTOR_ID
            FROM `meli-bi-data.WHOWNER.LK_MP_SPECIAL_COLLECTORS`
            WHERE LOWER(COALESCE(INITIATIVE, 'Otro')) NOT IN ('instore', 'single_player')
        )
        AND LOWER(WIT.WIT_STATUS_ID) NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 2. P2P interno MLA
    SELECT
        DATE_TRUNC(PAY_CREATED_DT, MONTH) AS FECHA,
        SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAY_PAYMENT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS`
    WHERE CAST(PAY_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND LOWER(MP_PROD_ID) = 'c3mr6imf08vvhr8h5bjg'
        AND SIT_SITE_ID = 'MLA'
        AND 'MLA' IN ({sites})
    GROUP BY 1, 2

    UNION ALL

    -- 3. SPI (MLB)
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, MONTH) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLB'
        AND 'MLB' IN ({sites})
        AND PYT.PYT_PROVIDER_ID = 'spi'
        AND PYT.PYT_PRDCTN_TRAN_IND = 1
        AND PYT.PAYOUT_ID NOT IN (
            SELECT PAYOUT_ID
            FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS`
            WHERE CAST(PYT_CREATED_DT AS DATE) > '2021-10-01'
                AND SIT_SITE_ID = 'MLB'
                AND PYT_PROVIDER_ID = 'spi'
                AND UPPER(PYT_PRODUCT_ID) IN (
                    'BTVLSFPO1F60OR8RLSJ0', 'BTVLT19O1F60OR8RLSJG',
                    'C20LV2DKGKUA5JAMS5OG', 'CAHJL8FNCMK38E5A4S40',
                    'CAHJLJ3GSIO8TJ90GKL0'
                )
        )
    GROUP BY 1, 2

    UNION ALL

    -- 4. Transfers MLM
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, MONTH) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLM'
        AND 'MLM' IN ({sites})
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('citi_onl', 'stp', 'spei')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 5. Transfers MLC
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, MONTH) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLC'
        AND 'MLC' IN ({sites})
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('cca')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 6. Transfers MLA
    SELECT
        DATE_TRUNC(PYT.PYT_CREATED_DT, MONTH) AS FECHA,
        PYT.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAYOUT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    WHERE CAST(PYT.PYT_CREATED_DT AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PYT.SIT_SITE_ID = 'MLA'
        AND 'MLA' IN ({sites})
        AND PYT.PAYOUT_TYPE = 'transfer'
        AND PYT.PYT_PROVIDER_ID IN ('coelsa', 'coelsa_pull', 'prisma', 'bind')
        AND PAYOUT_STATUS NOT IN ('cancelled')
    GROUP BY 1, 2

    UNION ALL

    -- 7. Money Transfer Wallet (excl P2P interno)
    SELECT
        DATE_TRUNC(PAY.PAY_MOVE_DATE, MONTH) AS FECHA,
        PAY.SIT_SITE_ID AS SITE_ID,
        COUNT(DISTINCT PAY.PAY_PAYMENT_ID) AS VALOR
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` PAY
    WHERE PAY.TPV_FLAG = 1
        AND CAST(PAY.PAY_MOVE_DATE AS DATE) BETWEEN '{start_date}' AND '{end_date}'
        AND PAY.SIT_SITE_ID IN ({sites})
        AND PAY.TPV_SEGMENT_ID = 'Wallet'
        AND PAY.TPV_SEGMENT_DETAIL = 'Money Transfer'
        AND LOWER(PAY.MP_PROD_ID) <> 'c3mr6imf08vvhr8h5bjg'
    GROUP BY 1, 2
),

DRIVER_CONSOLIDADO AS (
    SELECT FECHA, SITE_ID, VALOR FROM FONDEOS
    UNION ALL
    SELECT FECHA, SITE_ID, VALOR FROM RETIROS_TPN_P2P
)

SELECT
    FECHA AS period,
    SITE_ID AS sit_site_id,
    CAST(SUM(VALOR) AS INT64) AS driver_value
FROM DRIVER_CONSOLIDADO
GROUP BY 1, 2
ORDER BY 1, 2
```

## Incoming Override — Filtro Correcto para CCDD

⚠️ **El filtro estándar `INC.MP_PRODUCT = 'Cuentas Digitales'` es incorrecto para CCDD a nivel producto.**
Pierde los casos donde `INC.MP_PRODUCT = 'Asignar Producto por Mix'` y la tabla MIX los reclasifica a subproductos de CCDD.

**Diferencia validada MLA Feb 2026:** filtro incorrecto = 25,125 | filtro correcto = 27,526 (diff 0.15% vs dashboard 27,485).

Usar siempre este WHERE para incoming de CCDD (con `FROM BT_CX_CONTACTS_WITH_MIX INC`):

```sql
WHERE DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '{start_date}' AND '{end_date}'
    AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
    AND CAST(INC.FLAG_AUTO AS INT64) = 0
    AND INC.MP_PRODUCT_WITH_MIX = 'Cuentas Digitales'
    AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
```

`BT_CX_CONTACTS_WITH_MIX` ya incorpora el JOIN a `LK_CX_CASES_PRODUCTS_BY_MIX` internamente. El campo `INC.MP_PRODUCT_WITH_MIX` aplica la reclasificación del MIX directamente, eliminando la necesidad del filtro OR con `'Asignar Producto por Mix'`.

---

## Notas

Este es el driver oficial de CCDD (Retiros + TPN + P2P + Fondeos). Para análisis de subproductos específicos, usar los drivers individuales.
