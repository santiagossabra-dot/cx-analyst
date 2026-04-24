# Driver: FCI (Fondos Comunes de Inversión)

- **MP_PRODUCT**: Cuentas Digitales
- **MP_PRODUCT_DETAIL**: Fondos de inversión
- **Driver**: Fondos activos
- **Tabla**: DM_MP_INVESTMENTS_BY_PRODUCT
- **Agregación**: AVG (Stock)
- **Sites**: MLB

## Query

```sql
-- Driver: Cantidad de fondos activos durante el mes
-- Un cliente con 3 fondos = 3 posiciones en el driver

WITH fundos AS (
    SELECT DISTINCT
        cus_cust_id,
        TIM_MONTH_ID,
        sub_product
    FROM `meli-bi-data.WHOWNER.DM_MP_INVESTMENTS_BY_PRODUCT`
    WHERE SIT_SITE_ID = 'MLB'
        AND PRODUCT = 'FUNDS'
        AND HOLD_AMT_LC > 0
        AND tim_day BETWEEN '{start_date}' AND '{end_date}'
),

count_fundos AS (
    SELECT
        tim_month_id,
        cus_cust_id,
        COUNT(sub_product) AS qtd_fundos
    FROM fundos
    GROUP BY 1, 2
),

count_clientes AS (
    SELECT
        tim_month_id,
        qtd_fundos,
        COUNT(DISTINCT cus_cust_id) AS contagem
    FROM count_fundos
    GROUP BY 1, 2
)

SELECT
    tim_month_id AS period,
    'MLB' AS SIT_SITE_ID,
    SUM(contagem * qtd_fundos) AS driver_value
FROM count_clientes
GROUP BY 1
ORDER BY 1
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLB | ~540-590K fondos activos |
