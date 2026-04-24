# Online Payments - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Online Payments (`MP_PRODUCT = 'Online Payments'`) |
| **Subproducto** | COW, Link de Pago, API, Wallet Connect, Suscripciones, Wallet Button, Merchant Services, API/COW |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

Online Payments es el producto de compras/ventas de productos en tiendas online. Cubre tanto el lado buyer (individuos que compran y contactan por problemas con su pago) como el lado seller (vendedores que cobran y contactan por problemas con sus cobros).

### Subproductos / Variantes

| Subproducto (`MP_PRODUCT_DETAIL`) | Descripción |
|:----------------------------------|:------------|
| **COW** (Checkout Pro) | Checkout hosteado por MP — listo para usar, el comprador paga de forma rápida y segura |
| **Link de Pago** | Enlace generado por el seller para cobrar. El comprador paga de forma remota |
| **API** | Integración API transparente — checkout dentro del sitio/app del vendedor |
| **Wallet Connect** | Billetera vinculada para recibir pagos de plataformas externas (Google Play, Rappi, Uber) |
| **Suscripciones** | Cobros recurrentes automáticos para planes o servicios por suscripción |
| **Wallet Button** | Botón de pago con billetera MP |
| **Merchant Services** | Servicios para comerciantes |
| **API/COW** | Combinación de API y COW |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado del pago OP | Estado, motivo de rechazo y método de pago vinculado al caso | `BT_MP_PAY_PAYMENTS` |
| 2 | Canal OP del pago | Tipo de pago (payed_type) y sub-canal del cobro | `LK_MP_MERCHANT_SERV_PAYMENT` |
| 3 | Reclamos PNR | Datos del proceso de reclamos PNR: cobertura, solución, tipo de cierre, TPV | `SBOX_CX_BI_ADS_CORE.DM_CX_CLAIMS_PNR` |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado del pago OP

**¿Para qué sirve?**
Permite validar si el pago está aprobado, pendiente o rechazado, identificar el motivo de rechazo en detalle y confirmar el medio de pago utilizado. Aplica tanto a contactos de compradores como de vendedores.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

> Usa `TBL_OP_METRICS` (tabla sandbox, diaria, 3 días de lag). Si falla → fallback a `BT_MP_PAY_PAYMENTS` (pesada, 5-20+ min).

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_STATUS_ID` | texto | Estado del pago | `approved`, `authorized`, `cancelled`, `in_mediation`, `in_process`, `pending`, `refunded`, `rejected` |
| `PAY_STATUS_DETAIL_CODE` | texto | Motivo/detalle del estado | Ver tabla completa abajo |
| `PAY_PAYMENT_METHOD_TYPE_ID` | texto | Tipo de método de pago | `account_money`, `debit_card`, `credit_card`, etc. |
| `PAY_PAYMENT_METHOD_ID` | texto | Detalle del método de pago | `visa`, `amex`, `master`, etc. |
| `PAY_CREATED_DT` | fecha | Fecha de creación del pago | — |

#### ¿Qué significa cada valor?

**`PAY_STATUS_ID`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `approved` | Pago aprobado |
| `authorized` | Pago autorizado (pendiente de captura) |
| `cancelled` | Pago cancelado |
| `in_mediation` | Pago en mediación/disputa |
| `in_process` | Pago en procesamiento |
| `pending` | Pago pendiente |
| `refunded` | Pago devuelto |
| `rejected` | Pago rechazado |

**`PAY_STATUS_DETAIL_CODE` (valores más frecuentes):**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `accredited` | Acreditado exitosamente |
| `cc_rejected_insufficient_amount` | Rechazado por fondos insuficientes |
| `cc_rejected_high_risk` | Rechazado por alto riesgo (fraud prevention) |
| `cc_rejected_bad_filled_card_number` | Rechazado por número de tarjeta mal ingresado |
| `cc_rejected_bad_filled_security_code` | Rechazado por CVV incorrecto |
| `cc_rejected_bad_filled_date` | Rechazado por fecha de vencimiento incorrecta |
| `cc_rejected_call_for_authorize` | Rechazado — requiere llamar al banco |
| `cc_rejected_card_disabled` | Rechazado — tarjeta deshabilitada |
| `cc_rejected_blacklist` | Rechazado — tarjeta en blacklist |
| `cc_rejected_max_attempts` | Rechazado — máximo de intentos alcanzado |
| `cc_rejected_other_reason` | Rechazado por otro motivo |
| `cc_rejected_time_out` | Rechazado por timeout |
| `rejected_by_bank` | Rechazado por el banco |
| `rejected_by_provider` | Rechazado por el provider |
| `rejected_high_risk` | Rechazado por alto riesgo |
| `rejected_by_regulations` | Rechazado por regulaciones |
| `pending_contingency` | Pendiente por contingencia |
| `pending_review_manual` | Pendiente de revisión manual |
| `pending_waiting_payment` | Pendiente — esperando pago (ej: boleto/efectivo) |
| `partially_refunded` | Devuelto parcialmente |
| `refunded` | Devuelto completamente |
| `by_collector` | Cancelado por el vendedor |
| `by_payer` | Cancelado por el comprador |
| `by_admin` | Cancelado por administración |
| `expired` | Expirado |

#### Reglas importantes

- Si `PAY_STATUS_ID = 'rejected'` → el motivo específico está en `PAY_STATUS_DETAIL_CODE` (los `cc_rejected_*` son rechazos de tarjeta de crédito).
- El campo `PAY_PAYMENT_METHOD_TYPE_ID` indica el medio de pago general; `PAY_PAYMENT_METHOD_ID` indica la marca específica (Visa, Master, etc.).
- Este dato aplica igual para contactos de buyers y sellers — la diferencia es quién contacta, no los datos del pago.

#### Contrato de tabla base

La query usa `casos_base` extendido con `PAY_PAYMENT_ID`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Estado del pago OP (cruzado, distribución por estado y método de pago)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
-- Tabla optimizada: TBL_OP_METRICS (diaria, 3 días de lag)
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

pagos AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_PAYMENT_METHOD_TYPE_ID,
        P.PAY_PAYMENT_METHOD_ID,
        P.PAY_CREATED_DT
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.SBOX_CX_BI_ADS_CORE.TBL_OP_METRICS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    PAY_PAYMENT_METHOD_TYPE_ID,
    PAY_PAYMENT_METHOD_ID,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM pagos
GROUP BY 1, 2, 3, 4
ORDER BY casos DESC
```

#### Consulta SQL (alternativa — si TBL_OP_METRICS falla)

```sql
-- Fallback: usa BT_MP_PAY_PAYMENTS (WHOWNER). PESADA: 5-20+ min.
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

pagos AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_PAYMENT_METHOD_TYPE_ID,
        P.PAY_PAYMENT_METHOD_ID,
        P.PAY_CREATED_DT
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    PAY_PAYMENT_METHOD_TYPE_ID,
    PAY_PAYMENT_METHOD_ID,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM pagos
GROUP BY 1, 2, 3, 4
ORDER BY casos DESC
```

#### Ejemplo de salida

| PAY_STATUS_ID | PAY_STATUS_DETAIL_CODE | PAY_PAYMENT_METHOD_TYPE_ID | PAY_PAYMENT_METHOD_ID | casos | payments |
|:--------------|:-----------------------|:--------------------------|:---------------------|------:|---------:|
| approved | accredited | credit_card | visa | 4200 | 4150 |
| rejected | cc_rejected_insufficient_amount | credit_card | master | 890 | 870 |
| rejected | cc_rejected_high_risk | credit_card | visa | 520 | 510 |
| pending | pending_waiting_payment | ticket | bolbradesco | 310 | 305 |

---

### Dato 2: Canal OP del pago

**¿Para qué sirve?**
Identifica el tipo de pago (`payed_type`) y el sub-canal del cobro para pagos Online Payments. Permite distinguir si fue un pago por Link, API, COW, Wallet Connect, etc. a nivel transaccional.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `payed_type` | texto | Tipo/canal de pago del producto OP | Valores específicos por subproducto |
| `sub_canal` | texto | Sub-canal del cobro | Detalle del canal |

#### Reglas importantes

- La tabla `LK_MP_MERCHANT_SERV_PAYMENT` se cruza por `PAY_PAYMENT_ID`.
- Esta tabla complementa el dato 1 con información del canal de cobro del seller.
- `payed_type` y `sub_canal` permiten identificar el subproducto OP a nivel transaccional (no siempre coincide con `MP_PRODUCT_DETAIL` del incoming).

#### Contrato de tabla base

La query usa `casos_base` extendido con `PAY_PAYMENT_ID`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Canal OP del pago (cruzado, distribución por tipo de pago y sub-canal)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
-- Tabla optimizada: TBL_OP_METRICS (diaria, 3 días de lag)
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

canal_op AS (
    SELECT
        cb.CAS_CASE_ID,
        P.payed_type,
        P.sub_canal
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.SBOX_CX_BI_ADS_CORE.TBL_OP_METRICS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    payed_type,
    sub_canal,
    COUNT(*) AS casos
FROM canal_op
GROUP BY 1, 2
ORDER BY casos DESC
```

#### Consulta SQL (alternativa — si TBL_OP_METRICS falla)

```sql
-- Fallback: usa LK_MP_MERCHANT_SERV_PAYMENT (WHOWNER)
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

canal_op AS (
    SELECT
        cb.CAS_CASE_ID,
        MS.payed_type,
        MS.sub_canal
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_MERCHANT_SERV_PAYMENT` MS
        ON MS.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    payed_type,
    sub_canal,
    COUNT(*) AS casos
FROM canal_op
GROUP BY 1, 2
ORDER BY casos DESC
```

#### Ejemplo de salida

| payed_type | sub_canal | casos |
|:-----------|:----------|------:|
| checkout_pro | cow_standard | 2800 |
| payment_link | link_mp | 1500 |
| api | transparent | 900 |
| wallet_connect | google_play | 320 |

---

### Dato 3: Reclamos PNR

**¿Para qué sirve?**
Provee información detallada del proceso de reclamos PNR (Post-venta No Recibido): cobertura aplicada, tipo de solución (automática vs manual), motivo del reclamo, TPV reclamado y cashout aplicado. Clave para análisis de variaciones en el proceso de claims.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Tabla sandbox**: `SBOX_CX_BI_ADS_CORE.DM_CX_CLAIMS_PNR`. Puede tener ventana de datos limitada y permisos especiales.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CDU_ESTEF` | texto | Agrupación por última solución utilizada por el representante | Valores internos |
| `SOL_NAME` | texto | Última solución utilizada por el representante | Nombre de la solución |
| `MOTIVO_CLAIM` | texto | Motivo de ingreso del reclamo | Motivos de PNR |
| `INSTANCIA` | texto | Instancia del proceso de reclamos | Etapa del proceso |
| `SEGMENTO_SELLER` | texto | Segmento del seller en el contexto del reclamo | `CA` (Cartera Asesorada), `LT` (Longtail) |
| `VERIF_STATUS_V` | texto | Estado del seller | Habilitado / Inhabilitado |
| `FLAG_BPP` | texto/número | Si se cubrió con BPP (Buyer Protection Program) | 0/1 o similar |
| `TIPO_COBERTURA` | texto | Tipo de cobertura aplicada | `Cashout`, `Dinero del vendedor`, `No se cubrió` |
| `SOL_TYPE` | texto | Si el caso se cerró automática o manualmente | `Automática`, `Manual` |
| `TPV_RECLAMADO` | número | TPV (valor) del reclamo | Moneda local |
| `CASHOUT_USD` | número | Cashout aplicado al reclamo en USD | USD |

#### Reglas importantes

- La solución "Pedimos al V que resuelva - debe adjuntar comprobante de envío o devolver el dinero (Auto)" es una **solución intermedia**, no de cierre. Indica que el caso sigue abierto esperando respuesta del seller o buyer.
- El flujo de análisis típico: evaluar claims → cases → CDU_ESTEF por site → MP_PRODUCT_DETAIL → SEGMENTO_SELLER → sellers individuales (CUS_CUST_ID).
- Si un seller baja sus claims radicalmente, verificar si fue inhabilitado o whitelisteado.
- Whitelist de sellers: sellers reconocidos a los que se evita que les hagan reclamos porque tienen postventa en su propio sitio.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CAS_CASE_ID`.

#### Consulta SQL (principal)

```sql
-- Reclamos PNR (cruzado, distribución por cobertura, solución y tipo de cierre)
-- Usa casos_base generada por el agente
-- Tabla sandbox — puede requerir permisos
WITH
casos_base AS ( /* generada por el agente */ ),

pnr AS (
    SELECT
        cb.CAS_CASE_ID,
        P.CDU_ESTEF,
        P.SOL_NAME,
        P.MOTIVO_CLAIM,
        P.INSTANCIA,
        P.SEGMENTO_SELLER,
        P.FLAG_BPP,
        P.TIPO_COBERTURA,
        P.SOL_TYPE,
        P.TPV_RECLAMADO,
        P.CASHOUT_USD
    FROM casos_base cb
    INNER JOIN `meli-bi-data.SBOX_CX_BI_ADS_CORE.DM_CX_CLAIMS_PNR` P
        ON P.CAS_CASE_ID = cb.CAS_CASE_ID
)

SELECT
    CDU_ESTEF,
    TIPO_COBERTURA,
    SOL_TYPE,
    FLAG_BPP,
    SEGMENTO_SELLER,
    COUNT(*) AS casos,
    ROUND(AVG(TPV_RECLAMADO), 2) AS avg_tpv_reclamado,
    ROUND(AVG(CASHOUT_USD), 2) AS avg_cashout_usd
FROM pnr
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC
```

#### Ejemplo de salida

| CDU_ESTEF | TIPO_COBERTURA | SOL_TYPE | FLAG_BPP | SEGMENTO_SELLER | casos | avg_tpv_reclamado | avg_cashout_usd |
|:----------|:---------------|:---------|:---------|:----------------|------:|------------------:|----------------:|
| Fallo a favor del comprador | Cashout | Automática | 1 | LT | 1200 | 15000.50 | 12.30 |
| Pedimos al V que resuelva | No se cubrió | Manual | 0 | CA | 450 | 28000.00 | 0.00 |

---

## 4. ¿Cómo se muestra?

> **Nota para el agente — Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
>
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```

**¿Hay columnas que NO hace falta mostrar?**
`CAS_CASE_ID`, `CUS_CUST_ID`, `PAY_PAYMENT_ID` no se muestran en distribuciones. Mostrar todas las demás.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Buyer vs Seller**: El Dato 1 (estado del pago) aplica igual para contactos de compradores y vendedores. La diferencia está en quién contacta, no en los datos del pago.
- **Dato 2 (Canal OP)**: `payed_type` y `sub_canal` a veces discrepan del `MP_PRODUCT_DETAIL` del incoming porque la clasificación del pago es transaccional.
- **Dato 3 (PNR)**: Solo aplica a contactos del proceso de reclamos PNR. Si el análisis no involucra claims, este dato no es relevante.
- **Performance Dato 1**: La query es pesada por el scan de `BT_MP_PAY_PAYMENTS`. Esperar 5-20+ minutos.

**¿Formato especial?**
Montos en moneda local del site (excepto CASHOUT_USD que siempre es en dólares). Porcentajes con 1 decimal.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial — consolidado de Online Payments Individuos + Sellers |
