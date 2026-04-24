# Driver: Cash Out

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Cash Out
- **Driver**: Transacciones
- **Tabla**: DM_CX_CR_DRIVERS_CASHOUT
- **Agregación**: SUM (Flow)
- **Sites**: Todos

## Query

```sql
SELECT
    DATE_ID AS period,
    SIT_SITE_ID,
    TRANSACTION_TOTAL AS driver_value
FROM `meli-bi-data.WHOWNER.DM_CX_CR_DRIVERS_CASHOUT`
WHERE DATE(DATE_ID) BETWEEN '{start_date}' AND '{end_date}'
```
