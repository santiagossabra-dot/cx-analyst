# Driver: Reservas

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Reservas
- **Driver**: Usuarios únicos con saldo
- **Tabla**: DM_MP_INVESTMENTS_BY_PRODUCT
- **Agregación**: COUNT DISTINCT ⚠️
- **Sites**: Todos

⚠️ USAR ESTA QUERY EXACTA - NO MODIFICAR NI AGREGAR AVG

## Query

```sql
-- Driver Reservas: usuarios únicos con saldo en el mes
-- NO hacer promedio diario - esta query ya retorna el valor correcto por mes
SELECT
    DATE_TRUNC(TIM_DAY, MONTH) AS period,
    SIT_SITE_ID,
    COUNT(DISTINCT CUS_CUST_ID) AS driver_value
FROM `meli-bi-data.WHOWNER.DM_MP_INVESTMENTS_BY_PRODUCT`
WHERE PRODUCT = 'POTS'
    AND SIT_SITE_ID IN ({sites})
    AND HOLD_AMT_LC > 0
    AND TIM_DAY BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLB | ~5-7M usuarios (Nov 2025 ~6.3M, Dic 2025 ~6.8M) |
