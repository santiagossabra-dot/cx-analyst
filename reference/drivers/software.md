# Driver: Software (MASP)

- **MP_PRODUCT**: Point (subproducto Software)
- **MP_PRODUCT_DETAIL**: Software
- **Driver**: MASP (usuarios con suscripción activa)
- **Tabla**: BT_MP_PAY_SUBSCRIPTION
- **Agregación**: COUNT DISTINCT (Stock)
- **Sites**: Todos

⚠️ Software es un subproducto de Point en la taxonomía, pero tiene driver propio (MASP), distinto al de Point (MAD).

## Query

```sql
SELECT
    DATE_TRUNC(SUB_CREATED_DATE, MONTH) AS period,
    SIT_SITE_ID,
    COUNT(DISTINCT CUS_CUST_ID_BUY) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_MP_PAY_SUBSCRIPTION`
WHERE SUB_OWNER = 'sw-subscriptions'
    AND SUB_STATUS IN ('ready', 'active')
    AND SUB_CREATED_DATE BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
```
