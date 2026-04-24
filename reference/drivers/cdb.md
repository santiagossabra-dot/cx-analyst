# Driver: CDB (Certificado de Depósito Bancário)

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: CDB
- **Driver**: Inversiones CDB activas
- **Tabla**: BT_MP_CDB_INVESTMENT
- **Agregación**: COUNT (Stock)
- **Sites**: MLB

## Query

```sql
-- Driver: Inversiones CDB activas durante el mes
-- Una inversión está activa si estuvo vigente en algún momento del período
-- Excluye inversiones canceladas

SELECT
    DATE_TRUNC('{start_date}', MONTH) AS period,
    'MLB' AS SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_CDB_INVESTMENT`
WHERE (
    -- Inversiones que empezaron antes del período y terminan después (activas todo el período)
    (CDB_INV_INVESTMENT_DATE < '{start_date}' AND CDB_INV_EXPIRATION_DATE > '{end_date}')
    -- Inversiones que empezaron durante el período
    OR (CDB_INV_INVESTMENT_DATE BETWEEN '{start_date}' AND '{end_date}')
    -- Inversiones que expiraron durante el período
    OR (CDB_INV_EXPIRATION_DATE BETWEEN '{start_date}' AND '{end_date}')
)
AND CDB_INV_STATUS != 'canceled'
```

## Notas

CDB es un producto exclusivo de Brasil (MLB).
