# Driver Mapping - Índice

**Propósito**: Encontrar el driver correcto por producto/subproducto para cálculo de Contact Rate.

**Última actualización**: Febrero 2026

**Estructura**: Este archivo es el índice. Las queries están en `cr-analysis/reference/drivers/[producto].md`.

---

## Regla de Oro

**NUNCA asumas el driver**. SIEMPRE valida con la tabla de referencia + query de prueba.

---

## ⚠️ IMPORTANTE: Columna "Agregación"

La columna **"Agregación"** indica el tipo de driver (Stock/Flow) y **SOLO aplica para análisis QvsQ (trimestrales)**:

| Tipo de análisis | Qué hacer con el driver |
|------------------|------------------------|
| **Mes vs Mes** | Usar el driver de cada mes **DIRECTAMENTE** (ejecutar la query template sin modificar) |
| **QvsQ (trimestral)** | Stock = promediar los 3 meses / Flow = sumar los 3 meses |

**Ejemplo Reservas (Stock):**
- **Nov vs Dic**: Usar driver Nov y driver Dic directamente
- **Q3 vs Q4**: (Driver Jul + Ago + Sep) / 3 vs (Driver Oct + Nov + Dic) / 3

---

## Agrupaciones de Productos

Algunos productos se analizan juntos bajo una denominación común:

| Denominación | Productos incluidos | Filtro en BT_CX_CONTACTS | Archivo |
|:-------------|:--------------------|:-------------------------|:--------|
| **Money Out** | Retiros, Money Transfer | `MP_PRODUCT_DETAIL IN ('Retiros', 'Money Transfer')` | `drivers/money_out.md` |
| **Tu Dinero** | Deudas, Deudas y liberacion de dinero, Mi dinero, Tu Dinero | `MP_PRODUCT_DETAIL IN ('Deudas', 'Deudas y liberacion de dinero', 'Mi dinero', 'Tu Dinero')` | `drivers/tu_dinero.md` |

---

## Tabla de Referencia Rápida → Archivo de Query

### Cuentas Digitales (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Cuentas Digitales (CCDD)** | TPN retiros + P2P + transfers + fondeos | SUM (Flow) | Todos | `drivers/cuentas_digitales.md` |
| **Cuenta Remunerada** | Usuarios invertidos | AVG (Stock) | Todos | `drivers/cuenta_remunerada.md` |
| **Money Out (Retiros + Money Transfer)** | TPN retiros + P2P + transfers | SUM (Flow) | Todos | `drivers/money_out.md` |
| **Cash Out** | Transacciones | SUM (Flow) | Todos | `drivers/cash_out.md` |
| **Money In** | TPN fondeos (CVU, PIX, TED, etc.) | SUM (Flow) | MLA, MLB, MLM | `drivers/money_in.md` |
| **Cash In** | TPN depósitos físicos | SUM (Flow) | MLA, MLB, MLM | `drivers/cash_in.md` |
| **Reservas** | Usuarios activos con saldo | COUNT DISTINCT ⚠️ | Todos | `drivers/reservas.md` |
| **CDB** | Inversiones activas | COUNT (Stock) | MLB | `drivers/cdb.md` |
| **FCI (Fondos)** | Fondos activos | AVG (Stock) | MLB | `drivers/fci.md` |
| **Dólar (MEP/MULC)** | TPN compra/venta + transfers | SUM (Flow) | MLA | `drivers/dolar.md` |
| **Tu Dinero** | Deudas + Liberaciones + Dinero Retenido | SUM (Flow) | MLA, MLB, MLM | `drivers/tu_dinero.md` |
| **Anses** | TPN pagos Anses | SUM (Flow) | MLA | `drivers/anses.md` |
| **Remesas** | TPN remesas internacionales | SUM (Flow) | MLM | `drivers/remesas.md` |
| **Portabilidad Salarial** | TPN portabilidad | SUM (Flow) | MLB | `drivers/portabilidad_salarial.md` |

### Cards (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Cards (Débito)** | TPN (pagos + extracciones) | SUM (Flow) | MLA, MLB, MLM, MLC | `drivers/cards_debito.md` |

### Credit Cards (MP_PRODUCT — separado de Cards)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Credit Cards** | TPN crédito | SUM (Flow) | MLA, MLB, MLM | `drivers/credit_cards.md` |

### Merchant Credits (MP_PRODUCT — separado)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Merchant Credits** | Créditos activos en cartera | COUNT (Stock) | Todos | `drivers/merchant_credits.md` |

### Consumer Credits (MP_PRODUCT — separado)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Consumer Credits** | Créditos activos en cartera | COUNT (Stock) | Todos | `drivers/consumer_credits.md` |

### Selling Capabilities (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Selling Capabilities** | MAS (Monthly Active Sellers) | SUM (Stock) | MLA, MLB, MLM, ROLA | `drivers/selling_capabilities.md` |

### QR (MP_PRODUCT — desde Ene 2026)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **QR** | TPN QR (MLB: TPN_QR - TPN_PIX_COBRANCA) | GROUP BY ALL | Todos | `drivers/qr.md` |

### Point (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Point** | MAD (Monthly Active Devices) | COUNT DISTINCT (Stock) | MLA, MLB, MLM | `drivers/point.md` |
| **Software** | MASP (usuarios con suscripción activa) | COUNT DISTINCT (Stock) | Todos | `drivers/software.md` |

### Insurtech (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Todas las pólizas** (Roda, Garex, TP, Cards, Personal, Financial, Assistance) | Pólizas activas | SUM (Stock) | Todos | `drivers/insurtech.md` |

### User & Security (2 MP_PRODUCTs, mismo driver)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **User Accounts** | Usuarios logueados | SUM (Stock) | Todos | `drivers/user_accounts.md` |
| **Denuncias y Bloqueos** | Usuarios logueados | SUM (Stock) | Todos | `drivers/user_accounts.md` |

### Online Payments (MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **COW, Link, API, Wallet Connect, Suscripciones** | TPN pagos online | SUM (Flow) | Todos | `drivers/online_payments.md` |

### Single Player (ex-Wallet, MP_PRODUCT desde Ene 2026)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **Single Player** | TPN POSPAGO + PREPAGO + PIX COBRANCA | GROUP BY ALL | Todos | `drivers/single_player.md` |

### SMB (Segmento — no es MP_PRODUCT)

| Subproducto | Driver | Agregación | Sites | Archivo |
|:------------|:-------|:-----------|:------|:--------|
| **SMB** | TPN Sell Tools + Transferencias | SUM (Flow) | MLA, MLB, MLM | `drivers/smb.md` |

⚠️ SMB tiene lógica propia de incoming + driver. Ver archivo para query de incoming override.

---

## Exclusiones comunes

```sql
-- Excluir special collectors
AND CUS_CUST_ID NOT IN (
    SELECT COLLECTOR_ID
    FROM `meli-bi-data.WHOWNER.LK_MP_SPECIAL_COLLECTORS`
    WHERE COALESCE(INITIATIVE, 'Otro') NOT IN ('instore', 'single_player')
)

-- Excluir transacciones canceladas
AND STATUS NOT IN ('cancelled')

-- Cards: excluir deprecated
AND CARD_STATUS_INTERNAL_REASON NOT LIKE '%deprecated%'
```

---

## Heavy Drivers (Queries Pesadas)

Algunos drivers escanean tablas masivas y tardan significativamente más que el promedio (~1-3 min). Para estos drivers, aplica el protocolo de timeout de PASO 1.2.

| Producto | Archivo | Tiempo estimado | Causa |
|:---------|:--------|:----------------|:------|
| **Cuentas Digitales (CCDD)** | `drivers/cuentas_digitales.md` | 15-30+ min | 5-7 UNION ALL sobre BT_MP_PAY_PAYMENTS + BT_MP_WITHDRAWALS + BT_MP_PAYOUTS |
| **Money Out** | `drivers/money_out.md` | 10-20 min | 7 UNION ALL sobre las mismas tablas (sin fondeos) |
| **Point (MAD)** | `drivers/point.md` | 5-15 min | JOIN masivo BT_MP_PAY_MOBILE x BT_MP_PAY_PAYMENTS_POI |

> **Si aparecen nuevos drivers pesados:** Agregar a esta tabla con tiempo medido.

---

## ⚠️ Drivers Flow y Foto de Fin de Mes

Algunas tablas transaccionales (Flow) reflejan el estado **actual** de las transacciones, no el estado al cierre del mes. Esto afecta el driver cuando se consultan meses pasados:

| Tabla | Producto | Riesgo |
|:------|:---------|:-------|
| `BT_CCARD_PURCHASE` | Credit Cards | Transacciones cambian de `pending` → `processed`/`cancelled` post-cierre |

**Protocolo**: Si el driver file tiene instrucciones de foto de fin de mes → seguirlas. Si no → advertir al analista que el valor puede diferir del histórico.

→ Ver Error 20 en `cr-analysis/rules/error-protocols.md`

---

## Red Flags

| Síntoma | Causa Probable |
|:--------|:---------------|
| Driver = 0 | Tabla incorrecta o filtros muy restrictivos |
| Driver < 100K (productos masivos) | Filtro incorrecto o site mal especificado |
| Driver idéntico entre meses | Valor hardcoded o foto de fin de mes no actualizada |
| Driver varía >50% mes a mes | Agregación incorrecta (SUM vs AVG) |
| Credits sin datos históricos | Olvidó filtrar por LAST_DAY |
| Driver mes pasado difiere del histórico | Tabla transaccional sin foto de fin de mes (ver Error 20) |

---

## Volumetrías Esperadas (referencia)

> **⚠️ Productos con volumetría "pendiente validar":**
> Para estos productos no hay baseline disponible. El agente debe:
> 1. Loguear el valor obtenido (mostrar al analista)
> 2. **No abortar** por diferencia >20% (no hay referencia para comparar)
> 3. Hacer sanity check de sentido común: ¿el valor es coherente con el volumen de incoming? ¿Es > 0? ¿No es absurdamente alto (billones) o bajo (decenas)?
> 4. Advertir: *"Sin baseline disponible para esta volumetría — validar manualmente si el valor parece razonable."*

| Producto | Site | Volumetría Típica |
|:---------|:-----|:------------------|
| Cuenta Remunerada | MLA | ~20-24M usuarios |
| Cuenta Remunerada | MLB | ~17-19M usuarios |
| Reservas | MLB | ~5-7M usuarios |
| CDB | MLB | ~X inversiones activas (pendiente validar) |
| FCI (Fondos) | MLB | ~540-590K fondos activos |
| Cards Débito | MLB | ~82M TPN/mes |
| Cards Débito | MLA | ~42M TPN/mes |
| Cards Débito | MLM | ~35M TPN/mes |
| User Accounts | MLB | ~50-60M usuarios logueados |
| Selling Capabilities (MAS) | MLB | ~2-3M sellers activos |
| **Money Out** | **MLA** | **~530-570M TPN/mes** |
| Money Out | MLB | ~200-250M TPN/mes |
| Money Out | MLM | ~50-80M TPN/mes |
| SMB | MLB | ~210-220M TPN/mes |
| SMB | MLA | ~145-155M TPN/mes |
| SMB | MLM | ~30-35M TPN/mes |
| Money In | MLA | ~pendiente validar |
| Money In | MLB | ~pendiente validar |
| Money In | MLM | ~pendiente validar |
| Cash In | MLA | ~pendiente validar |
| Cash In | MLB | ~pendiente validar |
| Cash In | MLM | ~pendiente validar |
| Dólar (MEP/MULC) | MLA | ~pendiente validar |
| Tu Dinero | MLA | ~pendiente validar |
| Tu Dinero | MLB | ~pendiente validar |
| Tu Dinero | MLM | ~pendiente validar |
| Anses | MLA | ~pendiente validar |
| Remesas | MLM | ~pendiente validar |
| Portabilidad Salarial | MLB | ~pendiente validar |
| **QR** | **MLA** | **~147M TPN/mes** |
| **QR** | **MLB** | **~309M TPN_QR bruto / ~290M neto (TPN_QR - TPN_PIX_COBRANCA)** |
| QR | MLM | 0 (sin data en DM_CX_CR_WALLET) |
| **Single Player** | **MLA** | **~63M TPN/mes** |
| **Single Player** | **MLB** | **~21M TPN/mes** |
| **Single Player** | **MLM** | **~23M TPN/mes** |

---

## Tablas Clave

| Tabla | Contenido |
|:------|:----------|
| `BT_CX_DRIVERS_CR` | Drivers consolidados (MAS, Users logueados) |
| `LK_CX_DRIVERS_DASH_ASSETS` | Driver Cuenta Remunerada |
| `DM_CX_CR_WALLET` | TPN QR y Single Player (ex-Wallet). Valores pre-agregados, usar GROUP BY ALL |
| `DM_CX_CR_DRIVERS_CASHOUT` | Driver Cash out |
| `DM_MP_INVESTMENTS_BY_PRODUCT` | Reservas (POTS) |
| `BT_MP_CDB_INVESTMENT` | Inversiones CDB (MLB) |
| `BT_DBT_TRANSACTIONS` | Transacciones débito |
| `BT_CCARD_PURCHASE` | Transacciones crédito |
| `DM_CRD_LOG` | Log de créditos (foto diaria) |
| `BT_MP_CREDITS_CREDIT_DETAIL` | Detalle de créditos |
| `BT_CX_POLIZAS_CONF_PREV` | Pólizas Insurtech |
| `BT_MP_PAY_PAYMENTS` | Pagos general |
| `BT_MP_PAY_PAYMENTS_POI` | Pagos Point |
| `BT_MP_WITHDRAWALS` | Retiros wallet |
| `BT_MP_PAYOUTS` | Payouts (SPI, transfers) |
| `BT_MP_PAY_SUBSCRIPTION` | Suscripciones Software |

---

**Si el producto no está en esta tabla**: preguntar al analista o consultar Data Analytics Team.
