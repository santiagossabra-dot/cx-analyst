# QR - Variables Duras

**Autor**: —
**Fecha**: 2026-03-30
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | QR (`MP_PRODUCT = 'QR'`) |
| **Subproducto** | QR, QR Interoperable, Seller QR |
| **Sites** | MLA, MLB, MLM |

> ⚠️ **Cambio estructural Ene 2026:** QR pasó a ser un producto separado. Antes estaba bajo `MP_PRODUCT = 'Wallet'` (subproductos QR y QR Interoperable). Desde Ene 2026 usa `MP_PRODUCT = 'QR'`. Para análisis que cruce Dic 2025 / Ene 2026, advertir que la estructura cambió.
>
> ⚠️ **Driver MLB:** `TPN_QR - TPN_PIX_COBRANCA` para evitar doble conteo con Single Player.

### ¿De qué trata?

QR es el producto de pagos mediante código QR de Mercado Pago. Agrupa tanto el lado buyer (pagos) como el lado seller (cobros). Incluye pagos en ecosistema cerrado MP (closed loop), pagos a otras billeteras (interoperable) y cobros en puntos de venta.

### Subproductos / Variantes

| Subproducto (`MP_PRODUCT_DETAIL`) | Descripción | Segmento |
|:----------------------------------|:------------|:---------|
| **QR** | Pagos/cobros QR closed loop (MP a MP) | Buyer + Seller |
| **QR Interoperable** | Pagos QR a billeteras de terceros | Buyer + Seller |
| **Seller QR** | Cobros QR desde el lado del vendedor | Solo Seller |

### Identificación por `MP_PROD_ID`

**Buyers — Pagos QR MP (closed loop):**

| Dispositivo | MP_PROD_ID |
|:------------|:-----------|
| iOS | `bh31u3v10flg01nmhg5g` |
| Android | `bh31umv10flg01nmhg60` |

**Buyers — Pagos QR Interoperable (a otra billetera):**

| Dispositivo | MP_PROD_ID / PYT_PRODUCT_ID |
|:------------|:----------------------------|
| iOS | `btvlt19o1f60or8rlsjg` |
| Android | `btvlsfpo1f60or8rlsj0` |
| — | `bm6dpf1f1u3g01h7podg` |

**Buyers — Pagos entre sites (cross-border):**

| Flujo | MP_PROD_ID / PYT_PRODUCT_ID |
|:------|:----------------------------|
| Latam → PIX (Argentina pagando en Brasil) — Botón QR | `D18QLERGQ84H86MEBE30` |
| Latam → PIX — Atajo PIX | `D2JK5517PIIS71N9TFJG` |
| QR cross-site Android | `CR30INPVFF6TF06TPM20` |
| QR cross-site iOS | `CR30IUPVFF6TF06TPM2G` |
| QR cross-site | `CR30J4HVFF6TF06TPM30` |

**Sellers — Cobros QR MP:**

| Canal | MP_PROD_ID |
|:------|:-----------|
| Android | `BDFJ2450FCR001F95290` |
| iOS | `BDFJ1HD0FCR001F9528G` |
| SmartPOS | `BDFJ2450FCR001F95290` |
| POS | `BF3L7U4EVKKG01NFMI3G` |
| TTP | `CCR00LGUL5GBFRTKJKH0` |
| TTP iOS | `CSUFV5MGN72JJB7MKLT0` |
| TEF | `d0ev87n1j8nrr2o02lt0` |

**Sellers — Propinas:**

| Dispositivo | MP_PROD_ID |
|:------------|:-----------|
| iOS | `cia970kdl4f2d9a324gg` |
| Android | `ciato7bcfokcsd20pgog` |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado del pago QR | Estado del pago vinculado al caso: aprobado, pendiente, rechazado. Aplica para QR MP (closed loop) y QR interoperable **con tarjeta de crédito**. | `BT_MP_PAY_PAYMENTS` |
| 2 | Estado del payout QR interoperable | Estado del payout para pagos QR interoperable **sin tarjeta de crédito** (account money, etc.). Incluye banco receptor y provider. | `BT_MP_PAYOUTS` |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado del pago QR

**¿Para qué sirve?**
Permite validar si el pago QR está aprobado, pendiente o rechazado, identificar el tipo de QR por `MP_PROD_ID`, confirmar fechas de aprobación y determinar el medio de pago. Aplica para QR closed loop y QR interoperable pagado con tarjeta de crédito.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID`. Requiere `casos_base` extendido con ese campo.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PAY_PAYMENT_ID` | número | ID único del pago | — |
| `MP_PROD_ID` | texto | ID del producto QR — identifica el tipo de QR y dispositivo | Ver tabla de IDs arriba |
| `PAY_STATUS_ID` | texto | Estado del pago | `approved`, `authorized`, `cancelled`, `in_mediation`, `in_process`, `pending`, `refunded`, `rejected` |
| `PAY_STATUS_DETAIL_CODE` | texto | Detalle/motivo del estado | Ver tabla en Dato 1 de Wallet |
| `PAY_PAYMENT_METHOD_TYPE_ID` | texto | Tipo de método de pago | `account_money`, `debit_card`, `credit_card`, etc. |
| `PAY_PAYMENT_METHOD_ID` | texto | Detalle del método de pago | `visa`, `amex`, `master`, etc. |
| `PAY_APPROVED_DT` | fecha | Fecha de aprobación del pago | — |
| `PAY_APPROVED_DATETIME` | datetime | Fecha y hora de aprobación | — |
| `PAY_CREATED_DT` | fecha | Fecha de creación del pago | — |
| `PAY_CREATED_DATETIME` | datetime | Fecha y hora de creación | — |

#### Reglas importantes

- **QR MP (closed loop)** → tabla `BT_MP_PAY_PAYMENTS`, join por `PAY_PAYMENT_ID`.
- **QR interoperable con tarjeta** → misma tabla y join.
- **QR interoperable sin tarjeta** → usar **Dato 2** (BT_MP_PAYOUTS).
- **Flujo de validación:** igual que Wallet — approved (verificar plazo), pending (plazo acreditación), rejected (motivo en `PAY_STATUS_DETAIL_CODE`).
- **Plazos estándar:** ver [OPL Anulación](https://docs.google.com/spreadsheets/d/1DzNiKnjiipOgka-NoaPEPSphVth5o_uWwOe6LBhwGBU/edit?gid=2114162327#gid=2114162327) y [OPL Acreditación](https://docs.google.com/spreadsheets/d/1gNNXHkeRL-2LX9_PWw-sIKlDrFooziOAWWN0DkDrN5U/edit?gid=0#gid=0).
- **Tasa de aprobación (agregada):** [Reporte mensual EMEX TS — Tableau](https://us-east-1.online.tableau.com/#/site/melifraudprevention/views/reporte_mensual_emex_ts/DetalleProductos?:iid=1)

#### Contrato de tabla base

La query usa `casos_base` extendido. Cruza por `PAY_PAYMENT_ID`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`. El agente debe incluir `INC.PAY_PAYMENT_ID` en la CTE.

#### Consulta SQL (principal) — Distribución de estados de pago

```sql
-- Estado del pago QR (cruzado, distribución por estado y tipo de QR)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

pagos AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        P.PAY_PAYMENT_ID,
        P.MP_PROD_ID,
        P.PAY_STATUS_ID,
        P.PAY_STATUS_DETAIL_CODE,
        P.PAY_PAYMENT_METHOD_TYPE_ID,
        P.PAY_PAYMENT_METHOD_ID,
        P.PAY_APPROVED_DT,
        P.PAY_APPROVED_DATETIME,
        P.PAY_CREATED_DT,
        P.PAY_CREATED_DATETIME
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
        ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    MP_PROD_ID,
    PAY_STATUS_ID,
    PAY_STATUS_DETAIL_CODE,
    PAY_PAYMENT_METHOD_TYPE_ID,
    PAY_PAYMENT_METHOD_ID,
    COUNT(*) AS casos,
    COUNT(DISTINCT PAY_PAYMENT_ID) AS payments
FROM pagos
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC;
```

#### Consulta SQL alternativa — Detalle por caso

**¿Cuándo se usa?** Para inspeccionar casos individuales o confirmar el tipo de QR de un pago específico.

```sql
-- Estado del pago QR (cruzado, 1 fila por caso)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ )

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    P.PAY_PAYMENT_ID,
    P.MP_PROD_ID,
    P.PAY_STATUS_ID,
    P.PAY_STATUS_DETAIL_CODE,
    P.PAY_PAYMENT_METHOD_TYPE_ID,
    P.PAY_PAYMENT_METHOD_ID,
    P.PAY_APPROVED_DT,
    P.PAY_APPROVED_DATETIME,
    P.PAY_CREATED_DT,
    P.PAY_CREATED_DATETIME
FROM casos_base cb
LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
    ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
ORDER BY cb.CAS_CASE_ID;
```

#### Ejemplo de salida (principal)

| MP_PROD_ID | PAY_STATUS_ID | PAY_STATUS_DETAIL_CODE | PAY_PAYMENT_METHOD_TYPE_ID | casos | payments |
|:-----------|:--------------|:-----------------------|:--------------------------|------:|---------:|
| bh31u3v10flg01nmhg5g | approved | accredited | account_money | 3200 | 3180 |
| btvlt19o1f60or8rlsjg | rejected | rejected_by_provider | account_money | 420 | 415 |
| bh31umv10flg01nmhg60 | pending | pending_contingency | account_money | 280 | 275 |

---

### Dato 2: Estado del payout QR interoperable

**¿Para qué sirve?**
Permite validar el estado del payout para pagos QR interoperable que no fueron realizados con tarjeta de crédito (account money, etc.). Incluye el provider intermediario y el banco receptor final.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> **Nota**: Esta query cruza por `PAY_PAYMENT_ID` de `casos_base` → `PYT_PAYOUT_ID` en `BT_MP_PAYOUTS`. El payout ID viene del campo de incoming. Solo aplica para QR interoperable sin tarjeta de crédito.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PYT_PRODUCT_ID` | texto | ID del producto QR interoperable | Ver tabla de IDs de Buyers — Interoperable |
| `PAYOUT_STATUS` | texto | Estado del payout | `approved`, `authorized`, `cancelled`, `in_process`, `refunded`, `rejected` |
| `PYT_STATUS_DETAIL` | texto | Detalle del estado del payout | Ver tabla abajo |
| `PYT_CREATED_DT` | fecha | Fecha del payout | — |
| `PYT_PROVIDER_ID` | texto | ID del provider intermediario en la operación | — |
| `PYT_PRVDR_DATA_DEST_BANK_NAME` | texto | Nombre del banco receptor final del payout | — |

#### ¿Qué significa cada valor?

**`PYT_STATUS_DETAIL`:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `approved` | Payout aprobado |
| `authorized` | Payout autorizado |
| `by_admin` | Rechazado/cancelado por administración |
| `by_bank` | Rechazado por el banco |
| `by_caps` | Rechazado por límites de capacidad |
| `by_provider` | Rechazado por el provider |
| `by_regulations` | Rechazado por regulaciones |
| `high_risk` | Rechazado por alto riesgo |
| `insufficient_funds` | Fondos insuficientes |
| `invalid_destination_account` | Cuenta destino inválida |
| `invalid_origin_account` | Cuenta origen inválida |
| `invalid_user` | Usuario inválido |
| `cancelled` | Cancelado |
| `in_process` | En proceso |
| `other_reason` | Otros motivos |
| `partially_refunded` | Reembolsado parcialmente |
| `pending_authorized` | Pendiente de autorización |
| `pending_bank` | Pendiente por el banco |
| `refunded` | Reembolsado |
| `pending_review_manual` | Pendiente de revisión manual |
| `review_manual` | En revisión manual |
| `scheduled` | Programado |

#### Contrato de tabla base

La query usa `casos_base` estándar. El join se hace a través del `PAY_PAYMENT_ID` del incoming, que para pagos interoperables mapea al `PYT_PAYOUT_ID` en BT_MP_PAYOUTS.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`.

#### Consulta SQL (principal) — Distribución de estados de payout

```sql
-- Estado del payout QR interoperable (cruzado, distribución por estado y banco)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

payouts AS (
    SELECT
        cb.CAS_CASE_ID,
        cb.CUS_CUST_ID,
        cb.fecha_caso,
        PYT.PYT_PAYOUT_ID,
        PYT.PYT_PRODUCT_ID,
        PYT.PAYOUT_STATUS,
        PYT.PYT_STATUS_DETAIL,
        PYT.PYT_CREATED_DT,
        PYT.PYT_PROVIDER_ID,
        PYT.PYT_PRVDR_DATA_DEST_BANK_NAME
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
        ON PYT.PYT_PAYOUT_ID = cb.PAY_PAYMENT_ID
    WHERE PYT.SIT_SITE_ID = '{SITE}'
        AND PYT.PYT_CREATED_DT BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
)

SELECT
    PYT_PRODUCT_ID,
    PAYOUT_STATUS,
    PYT_STATUS_DETAIL,
    PYT_PROVIDER_ID,
    PYT_PRVDR_DATA_DEST_BANK_NAME,
    COUNT(*) AS casos,
    COUNT(DISTINCT PYT_PAYOUT_ID) AS payouts
FROM payouts
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC;
```

#### Ejemplo de salida

| PYT_PRODUCT_ID | PAYOUT_STATUS | PYT_STATUS_DETAIL | PYT_PROVIDER_ID | PYT_PRVDR_DATA_DEST_BANK_NAME | casos |
|:---------------|:--------------|:-----------------|:----------------|:------------------------------|------:|
| btvlt19o1f60or8rlsjg | approved | approved | pix_provider | Banco Bradesco | 850 |
| btvlsfpo1f60or8rlsj0 | rejected | by_bank | pix_provider | Banco Itaú | 120 |

---

## 4. ¿Cómo se muestra?

> **Nota para el agente - Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
>
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```

**¿Hay columnas que NO hace falta mostrar?**
`PAY_PAYMENT_ID` y `PYT_PAYOUT_ID` en la vista distribuida. `MP_PROD_ID` y `PYT_PRODUCT_ID` son útiles para identificar el tipo de QR — mostrar junto con el estado.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Dato 1 vs Dato 2**: Ante un caso de QR interoperable, verificar primero si el pago fue con tarjeta (Dato 1) o sin tarjeta (Dato 2). La distinción está en `PAY_PAYMENT_METHOD_TYPE_ID`.
- El `MP_PROD_ID` permite identificar el tipo exacto de QR (closed loop, interoperable, cross-border, propina) y el dispositivo (iOS/Android/POS/etc.).
- Para pagos cross-border (Argentina pagando en Brasil via PIX), el payout traversa a través del sistema PIX — el banco receptor final está en `PYT_PRVDR_DATA_DEST_BANK_NAME`.
- La tasa de aprobación a nivel base se extrae desde Tableau (mismo dashboard que Wallet).

**¿Formato especial?**
Fechas en zona horaria del site. Montos en moneda local.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-30 | Creación inicial |
