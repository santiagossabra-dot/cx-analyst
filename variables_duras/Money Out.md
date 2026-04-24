# Money Out - Variables Duras

**Autor**: Gian Gonzalez
**Fecha**: 02 Marzo 2026
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Money Out |
| **Subproducto** | Transferencias, Retiros, Payouts, PIX |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

Money Out agrupa las salidas de dinero del usuario: retiros a cuenta bancaria (withdrawals), transferencias P2P y a cuentas externas (payouts), y transacciones PIX. El modelo Andes BC centraliza el procesamiento; las tablas de producto permiten analizar volumen, estados y contacto (CR).

### Subproductos / Variantes

- **Retiros**: salida a cuenta bancaria propia.
- **Payouts / Money Transfer**: transferencias P2P y a terceros (SPI, SPEI, etc.).
- **PIX** (MLB): transferencias instantáneas Brasil.
- **Flujos por site**: MLA (Debin, Coelsa, etc.), MLB (SPI, Pix), MLM (SPEI, LGEC, STP), MLC (transferencias).

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Andes (modelo BC) | Histórico de procesamiento Money Out: flujos, estados, SLAs, flags de rechazo/error. | `BT_MP_ANDES_BC_MODEL_MODELING_HIST` |
| 2 | PIX | Transacciones PIX (MLB): volumen y distribución de operaciones Money Out. | `BT_MP_PIX_ALL` |
| 3 | Payouts | Transferencias enviadas (P2P, a cuentas externas): distribución por estado y tipo. | `BT_MP_PAYOUTS` |
| 4 | Withdrawals | Retiros a cuenta bancaria: distribución por estado. | `BT_MP_WITHDRAWALS` |

---

## 3. Detalle de cada dato

---

### Dato 1: Andes (modelo BC)

**¿Para qué sirve?**
Permite analizar volumen por flujo/site, rechazos, tiempos de procesamiento (TPT) y cumplimiento de SLAs para Money Out.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `pesada` (5+ min) |
| **Requiere tabla base** | `no` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `API1_SITE_ID` | texto | Site (país) de la transacción | MLA, MLB, MLM, MLC |
| `FLOW_NAME` | texto | Nombre del flujo | Ver tabla por site abajo |
| `FLOW_MACROPROCESS` | texto | Macroproceso: salida o entrada de dinero | `MO`, `MI` |
| `FLAG_REJECTED_CA` | número | Indica si la transacción fue rechazada (CA) | 0, 1 |
| `MINS_TPT` | número | Minutos Time to Process Transaction | cualquier número |
| `MINS_OUT_OF_TIME` | número | Minutos fuera de plazo (SLA breach) | >= 0 |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `FLOW_MACROPROCESS` | `MO` | "Money Out (salida de dinero)" |
| `FLOW_MACROPROCESS` | `MI` | "Money In (entrada de dinero)" |
| `FLAG_REJECTED_CA` | `1` | "Transacción rechazada" |
| `FLAG_REJECTED_CA` | `0` | "Transacción no rechazada" |

**`FLOW_NAME` por site:**

| Site | Flujos documentados |
|:-----|:-------------------|
| MLM | SPEI, LGEC, STP, Online, Batch, Domiciliacion, CBT Citi, CBT Otros, Batch Semionline |
| MLA | Debin P2P |
| MLB | Por confirmar |
| MLC | Por confirmar |

#### Reglas importantes

- Siempre filtrar por `API1_SITE_ID` y rango de fechas; la tabla es muy pesada.
- Filtrar `FLOW_MACROPROCESS = 'MO'` para análisis de Money Out.
- `FLAG_REJECTED_CA = 1` indica rechazo.
- `MINS_TPT` es la métrica clave para tiempos de procesamiento.
- `MINS_OUT_OF_TIME` indica minutos fuera de SLA; útil para análisis de cumplimiento de plazo.

#### Consulta SQL (principal)

```sql
-- Andes - Distribución por flujo y site (agregado, solo Money Out)
SELECT
    API1_SITE_ID AS site,
    FLOW_NAME,
    COUNT(*) AS cantidad,
    SUM(FLAG_REJECTED_CA) AS rechazos,
    ROUND(AVG(MINS_TPT), 2) AS avg_tpt_min,
    ROUND(AVG(CASE WHEN MINS_OUT_OF_TIME > 0 THEN MINS_OUT_OF_TIME END), 2) AS avg_mins_fuera_plazo,
    COUNTIF(MINS_OUT_OF_TIME > 0) AS qty_fuera_plazo
FROM `meli-bi-data.WHOWNER.BT_MP_ANDES_BC_MODEL_MODELING_HIST`
WHERE API1_SITE_ID = '{SITE}'
    AND FLOW_MACROPROCESS = 'MO'
    AND DATE(API1_DATE_CREATED) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
GROUP BY 1, 2
ORDER BY cantidad DESC
LIMIT 50;
```

#### Ejemplo de salida

| site | FLOW_NAME | cantidad | rechazos | avg_tpt_min | avg_mins_fuera_plazo | qty_fuera_plazo |
|:-----|:----------|--------:|---------:|------------:|--------------------:|----------------:|
| MLM | SPEI | 1500000 | 12000 | 3.45 | 28.50 | 850 |

---

### Dato 2: PIX

**¿Para qué sirve?**
Permite analizar volumen y distribución de transacciones PIX de Money Out en Brasil.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLB |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `no` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SIT_SITE_ID` | texto | Site | MLB |
| `PAY_MOVE_DATE` | fecha | Fecha de acreditación | - |
| `ORIGIN_DESTINO` | texto | Dirección del flujo de dinero | `OUT-MP`, `MP-OUT`, `MP-MP` |
| `USE_CASE` | texto | Formato PIX utilizado | `QR`, `Transfer`, etc. |
| `USE_CASE_DESC` | texto | Descripción del formato PIX | descripción textual |
| `TRANSACTION_ID` | número | ID de transacción | - |
| `TRANSACTION_STATUS` | texto | Estado | `approved`, `rejected`, `cancelled`, etc. |
| `TRANSACTION_STATUS_DETAIL` | texto | Detalle del estado | detalle específico |
| `TPV_TOTAL_LC` | número | Monto total en BRL (incluye fees) | - |
| `TPV_PURO_LC` | número | Monto sin fees en BRL | - |
| `TPV_TOTAL_USD` | número | Monto total en USD | - |
| `PAY_METHOD` | texto | Método de pago | `pix`, `account_money`, etc. |
| `CUST_ID_PAYER` | número | ID del pagador en MP | número o NULL |
| `CUST_ID_RECEIVER` | número | ID del receptor en MP (NULL si externo) | número o NULL |
| `TITULARIDAD` | texto | Si origen y destino son el mismo titular | `mismo titular`, `terceros` |
| `PRODUCT_ID` | texto | Producto | código |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `ORIGIN_DESTINO` | `MP-OUT` | "Dinero saliendo de MP a banco externo (Money Out)" |
| `ORIGIN_DESTINO` | `OUT-MP` | "Dinero entrando a MP desde banco externo (Money In)" |
| `ORIGIN_DESTINO` | `MP-MP` | "Transferencia entre cuentas MP (P2P)" |

#### Reglas importantes

- Para Money Out, filtrar por `ORIGIN_DESTINO = 'MP-OUT'` (dinero saliendo de MP).
- `PAY_MOVE_DATE` es la columna de fecha para filtros de rango. `PAY_MOVE_DTTM` (DATETIME) disponible para precisión horaria.
- Money In usa `ORIGIN_DESTINO = 'OUT-MP'` — los filtros son mutuamente excluyentes, no hay riesgo de overlap.

#### Consulta SQL (principal)

```sql
-- PIX Money Out - Distribución por caso de uso y estado (agregado, solo MLB)
SELECT
    USE_CASE,
    TRANSACTION_STATUS,
    TITULARIDAD,
    COUNT(*) AS qty_transacciones,
    ROUND(SUM(TPV_PURO_LC), 2) AS tpv_total_brl,
    ROUND(AVG(TPV_PURO_LC), 2) AS monto_promedio_brl
FROM `meli-bi-data.WHOWNER.BT_MP_PIX_ALL`
WHERE SIT_SITE_ID = 'MLB'
    AND ORIGIN_DESTINO = 'MP-OUT'
    AND PAY_MOVE_DATE BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
GROUP BY 1, 2, 3
ORDER BY qty_transacciones DESC;
```

#### Ejemplo de salida

| USE_CASE | TRANSACTION_STATUS | TITULARIDAD | qty_transacciones | tpv_total_brl | monto_promedio_brl |
|:---------|:------------------|:-----------|------------------:|--------------:|-----------------:|
| Transfer | approved | terceros | 52000 | 13000000.00 | 250.00 |
| Transfer | approved | mismo titular | 38000 | 6840000.00 | 180.00 |

---

### Dato 3: Payouts

**¿Para qué sirve?**
Permite analizar la distribución de transferencias enviadas (P2P, a cuentas externas) por estado y tipo para los usuarios que contactaron en el período.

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
| `PAYOUT_ID` | número | ID único del payout | - |
| `SIT_SITE_ID` | texto | Site de la operación | MLA, MLB, MLM, MLC |
| `PYT_CREATED_DT` | fecha | Fecha de creación del payout | - |
| `PAYOUT_TYPE` | texto | Tipo de payout | `transfer` (confirmado en uso; otros valores a confirmar en BQ) |
| `PYT_PROVIDER_ID` | texto | Proveedor (spi, spi_pull, spei, etc.) | Varios por site |
| `PAYOUT_STATUS` | texto | Estado del payout | `approved`, `cancelled`, `rejected`, `failed`, `error`, `pending`, `in_process` |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `PAYOUT_STATUS` | `approved` | "Transferencia aprobada y procesada" |
| `PAYOUT_STATUS` | `cancelled` | "Transferencia cancelada" |
| `PAYOUT_STATUS` | `rejected` | "Transferencia rechazada" |
| `PAYOUT_STATUS` | `failed` | "Transferencia fallida por error técnico" |
| `PAYOUT_STATUS` | `error` | "Error en el procesamiento" |
| `PAYOUT_STATUS` | `pending` | "Transferencia pendiente de procesamiento" |
| `PAYOUT_STATUS` | `in_process` | "Transferencia en proceso" |

#### Reglas importantes

- Excluir `PAYOUT_STATUS = 'cancelled'` para driver/TPN.
- Para análisis de rechazos: filtrar `PAYOUT_STATUS IN ('rejected', 'failed', 'error')`.
- Para MLB: `PYT_PROVIDER_ID IN ('spi', 'spi_pull')` para SPI; `TPV_SEGMENT_DETAIL = 'Money Transfer'` en `BT_MP_PAY_PAYMENTS` para P2P.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Payouts - Distribución por estado y tipo, cruzado con casos_base (CR)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
payouts_periodo AS (
    SELECT
        PYT.CUS_CUST_ID,
        PYT.PAYOUT_STATUS,
        PYT.PAYOUT_TYPE,
        PYT.PYT_PROVIDER_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` PYT
    INNER JOIN ids_unicos u ON PYT.CUS_CUST_ID = u.CUS_CUST_ID
    WHERE PYT.SIT_SITE_ID = '{SITE}'
        AND DATE(PYT.PYT_CREATED_DT) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
)
SELECT
    PAYOUT_STATUS,
    PAYOUT_TYPE,
    PYT_PROVIDER_ID,
    COUNT(*) AS cantidad,
    COUNT(DISTINCT CUS_CUST_ID) AS usuarios
FROM payouts_periodo
GROUP BY 1, 2, 3
ORDER BY cantidad DESC;
```

#### Ejemplo de salida

| PAYOUT_STATUS | PAYOUT_TYPE | PYT_PROVIDER_ID | cantidad | usuarios |
|:-------------|:-----------|:---------------|--------:|---------:|
| approved | transfer | spi | 4520 | 890 |
| rejected | transfer | spei | 230 | 180 |
| failed | transfer | spi | 45 | 38 |

---

### Dato 4: Withdrawals

**¿Para qué sirve?**
Permite analizar la distribución de retiros a cuenta bancaria por estado para los usuarios que contactaron en el período.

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
| `WIT_WITHDRAWAL_ID` | número | ID único del retiro | - |
| `SIT_SITE_ID` | texto | Site de la operación | MLA, MLB, MLM, MLC |
| `WIT_CREATED_DT` | fecha | Fecha de creación del retiro | - |
| `CUS_CUST_ID` | número | ID del usuario | - |
| `WIT_STATUS_ID` | texto | Estado del retiro | `approved`, `cancelled`, `rejected`, `failed`, `error`, `pending`, `in_process` |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `WIT_STATUS_ID` | `approved` | "Retiro aprobado y procesado" |
| `WIT_STATUS_ID` | `cancelled` | "Retiro cancelado" |
| `WIT_STATUS_ID` | `rejected` | "Retiro rechazado" |
| `WIT_STATUS_ID` | `failed` | "Retiro fallido por error técnico" |
| `WIT_STATUS_ID` | `error` | "Error en el procesamiento" |
| `WIT_STATUS_ID` | `pending` | "Retiro pendiente de procesamiento" |
| `WIT_STATUS_ID` | `in_process` | "Retiro en proceso" |

#### Reglas importantes

- Excluir `WIT_STATUS_ID = 'cancelled'` para driver/TPN.
- Para análisis de rechazos: filtrar `WIT_STATUS_ID IN ('rejected', 'failed', 'error')`.
- Excluir special collectors: usuarios en `LK_MP_SPECIAL_COLLECTORS` excepto los de iniciativa `instore` o `single_player`.

#### Contrato de tabla base

La query usa `casos_base` (generada por el agente). Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Withdrawals - Distribución por estado, cruzado con casos_base (CR)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
special_collectors AS (
    SELECT COLLECTOR_ID
    FROM `meli-bi-data.WHOWNER.LK_MP_SPECIAL_COLLECTORS`
    WHERE COALESCE(INITIATIVE, 'Otro') NOT IN ('instore', 'single_player')
),
withdrawals_periodo AS (
    SELECT
        WIT.CUS_CUST_ID,
        WIT.WIT_STATUS_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_WITHDRAWALS` WIT
    INNER JOIN ids_unicos u ON WIT.CUS_CUST_ID = u.CUS_CUST_ID
    WHERE WIT.SIT_SITE_ID = '{SITE}'
        AND DATE(WIT.WIT_CREATED_DT) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND WIT.CUS_CUST_ID NOT IN (SELECT COLLECTOR_ID FROM special_collectors)
)
SELECT
    WIT_STATUS_ID,
    COUNT(*) AS cantidad,
    COUNT(DISTINCT CUS_CUST_ID) AS usuarios
FROM withdrawals_periodo
GROUP BY 1
ORDER BY cantidad DESC;
```

#### Ejemplo de salida

| WIT_STATUS_ID | cantidad | usuarios |
|:-------------|--------:|---------:|
| approved | 3200 | 780 |
| rejected | 150 | 120 |
| failed | 28 | 22 |

---

## 4. ¿Cómo se muestra?

**¿Hay columnas que NO hace falta mostrar?**
Ocultar IDs internos (`PAYOUT_ID`, `WIT_WITHDRAWAL_ID`, `API2_ID`) salvo que se necesiten para un caso puntual.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- Los montos están en moneda local por site (ARS, BRL, MXN, CLP).
- Andes es muy pesada: preferir agregaciones y filtros por site y fecha.
- Payouts y Withdrawals cruzados se presentan como distribución porcentual (modo cruzado → porcentajes, no absolutos).
- PIX filtra `ORIGIN_DESTINO = 'MP-OUT'` (Money Out). Money In usa `'OUT-MP'` — son mutuamente excluyentes.

**¿Formato especial?**
Fechas en zona horaria del site; montos en moneda local.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-02 | Creación inicial por Gian Gonzalez |
| 2026-03-04 | Migración a formato estandarizado. Queries Payouts/Withdrawals agregadas. PIX como placeholder |
| 2026-03-04 | PIX completado con schema real. Valores PAYOUT_STATUS/WIT_STATUS_ID documentados. Special collectors integrado en query Withdrawals. FLOW_NAME por site documentado. MINS_OUT_OF_TIME agregado a Andes |
