# Driver: Insurtech (Todas las pólizas)

- **MP_PRODUCT**: Insurtech
- **Subproductos**: Roda, Garex, Cards (seguros), Personal, Total Protection, Financial, Assistance
- **Driver**: Pólizas activas
- **Tabla**: BT_CX_POLIZAS_CONF_PREV
- **Agregación**: SUM (Stock)
- **Sites**: Todos

## Query

```sql
-- Retorna pólizas activas por producto/subproducto
WITH data_base AS (
    SELECT
        DATE_TRUNC(CAST(DATE_ID AS DATE), MONTH) AS period,
        SIT_SITE_ID,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_RODA), 0) AS roda,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_GAREX), 0) AS garex,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_CARDS), 0) AS cards,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_PERSONAL), 0) AS personal,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_TP_GAREX), 0) AS tp_garex,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_TP_RODA), 0) AS tp_roda,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_TP_BUNDLE), 0) AS tp_bundle,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_FINANCIAL), 0) AS financial,
        COALESCE(SUM(POLIZAS_CONFIRMADAS_ASSISTANCE), 0) AS assistance
    FROM `meli-bi-data.WHOWNER.BT_CX_POLIZAS_CONF_PREV`
    WHERE DATE_ID BETWEEN '{start_date}' AND '{end_date}'
        AND (DATE_ID = LAST_DAY(DATE_ID) OR DATE_ID = CURRENT_DATE - 1)
    GROUP BY 1, 2
)
SELECT
    period,
    SIT_SITE_ID,
    'roda' AS subproducto, roda AS driver_value FROM data_base WHERE roda > 0
UNION ALL SELECT period, SIT_SITE_ID, 'garex', garex FROM data_base WHERE garex > 0
UNION ALL SELECT period, SIT_SITE_ID, 'cards', cards FROM data_base WHERE cards > 0
UNION ALL SELECT period, SIT_SITE_ID, 'personal', personal FROM data_base WHERE personal > 0
UNION ALL SELECT period, SIT_SITE_ID, 'total_protection', tp_garex + tp_roda + tp_bundle FROM data_base WHERE tp_garex + tp_roda + tp_bundle > 0
UNION ALL SELECT period, SIT_SITE_ID, 'financial', financial FROM data_base WHERE financial > 0
UNION ALL SELECT period, SIT_SITE_ID, 'assistance', assistance FROM data_base WHERE assistance > 0
```
