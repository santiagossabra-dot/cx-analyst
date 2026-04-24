# Driver: Credit Cards

- **MP_PRODUCT**: Credit Cards
- **Driver**: TPN crédito
- **Tabla**: BT_CCARD_PURCHASE
- **Agregación**: SUM (Flow)
- **Sites**: MLA, MLB, MLM

⚠️ Credit Cards es un MP_PRODUCT separado de Cards (Débito).

⚠️ **Foto de fin de mes**: Las transacciones en `BT_CCARD_PURCHASE` cambian de estado con el tiempo (ej: `pending` → `processed` o `cancelled`). Para obtener el driver correcto de un mes pasado, se debe usar `LAST_DAY` para tomar la foto al cierre del mes. Sin esto, el driver refleja el estado ACTUAL de las transacciones, no el estado al cierre del período — lo que genera discrepancias en el CR.

## Query

```sql
SELECT
    DATE_TRUNC(TPN.CCARD_PURCH_OP_DT, MONTH) AS period,
    TPN.SIT_SITE_ID,
    COUNT(*) AS driver_value
FROM `meli-bi-data.WHOWNER.BT_CCARD_PURCHASE` TPN
WHERE TPN.CCARD_PURCH_OP_STATUS IN ('processed', 'normal', 'pending', 'partially_confirmed')
    AND DATE(TPN.CCARD_PURCH_OP_DT) BETWEEN '{start_date}' AND '{end_date}'
    AND TPN.SIT_SITE_ID IN ({sites})
    AND DATE(TPN.CCARD_PURCH_OP_DT) <= LAST_DAY(DATE(TPN.CCARD_PURCH_OP_DT), MONTH)
    AND TPN.CCARD_PURCH_LOAD_DT <= DATE_ADD(LAST_DAY(DATE(TPN.CCARD_PURCH_OP_DT), MONTH), INTERVAL 5 DAY)
GROUP BY 1, 2
```

> **Nota sobre `CCARD_PURCH_LOAD_DT`**: Este filtro limita las transacciones a aquellas cargadas dentro de los 5 días posteriores al cierre del mes de operación. Esto excluye transacciones cuyo estado se actualizó mucho después del cierre (que distorsionarían el driver histórico). Si la columna `CCARD_PURCH_LOAD_DT` no existe o el filtro genera resultados inesperados → **quitar el filtro de LOAD_DT y validar manualmente** con el equipo de datos el método correcto para obtener la foto de fin de mes.
