# Driver: User Accounts / Denuncias y Bloqueos

- **MP_PRODUCT**: User Accounts, Denuncias y Bloqueos
- **Driver**: Usuarios logueados
- **Tabla**: BT_CX_DRIVERS_CR
- **Agregación**: SUM (Stock)
- **Sites**: Todos

⚠️ Mismo driver para ambos productos.

User Accounts incluye: Seguridad, ATO, KYC, Data privacy, Cambio de Titularidad, Registro, MP Security, Cancel Accounts, Modificación de datos, User profile, Relaciones entre cuentas.

Denuncias y Bloqueos incluye: Fraud Prevention, Bloqueos, Chargeback.

## Query

```sql
SELECT
    MONTH_ID AS period,
    SIT_SITE_ID,
    SUM(USERS_LOGUEADOS) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_CX_DRIVERS_CR`
WHERE SIT_SITE_ID IN ({sites})
    AND MONTH_ID BETWEEN '{start_date}' AND '{end_date}'
GROUP BY 1, 2
```

## Volumetrías esperadas

| Site | Volumetría |
|------|------------|
| MLB | ~50-60M usuarios logueados |
