# Denuncias y Bloqueos - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Denuncias y Bloqueos (`MP_PRODUCT = 'Denuncias y Bloqueos'`) |
| **Subproducto** | Fraud Prevention (`MP_PRODUCT_DETAIL = 'Fraud Prevention'`), Bloqueos (`MP_PRODUCT_DETAIL = 'Bloqueos'`), Chargeback (`MP_PRODUCT_DETAIL = 'Chargeback'`) |
| **Sites** | MLA, MLB, MLM, MLC, MCO, MLU, MPE, MEC |

### ¿De qué trata?

Denuncias y Bloqueos agrupa tres sub-áreas:

1. **Fraud Prevention**: Denuncias de estafa/fraude vinculadas a productos de pago (Pix, Transfer Out, P2P, Boleto, Cripto, QR). El usuario reporta una transacción fraudulenta.
2. **Restricciones (Bloqueos)**: Suspensiones parciales o totales de cuenta por infracción de T&C o normativa. Incluye contagio transparente (restricción por cuenta vinculada) y perfiles restrictivos.
3. **Chargeback**: Contracargos iniciados por compradores o vendedores sobre pagos con tarjeta bancarizada (débito/crédito). Puede suspender la cuenta del comprador o retener dinero al vendedor.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | Aplica a (`MP_PRODUCT_DETAIL`) | ¿Qué muestra? | Tabla principal |
|:-:|:----------------|:-------------------------------|:---------------|:----------------|
| 1 | Producto de pago del caso de fraude | **Fraud Prevention** | Tipo de producto de pago vinculado al contacto: PIX Inter, Transfer Out, P2P, etc. | `BT_MP_PAY_PAYMENTS` + `BT_MP_PAYOUTS` |
| 2 | Momento y origen de la denuncia | **Fraud Prevention** | Si la denuncia fue creada antes o después del contacto CX + origen | Tablas `SBOX_PFDENUNCIAS.*` (10 tablas) |
| 3 | Estado de restricción del usuario | **Bloqueos** | Tipo de restricción, severidad, KYC, perfil restrictivo, contagio transparente | `BT_RES_RESTRICTIONS_SENTENCES` + sandbox |
| 4 | Chargebacks | **Chargeback** | Estado y detalle de contracargos: tipificación, flujo, monto, suspensión | `BT_FRAUD_CBK_CASES` |

---

## 3. Detalle de cada dato

---

### Dato 1: Producto de pago del caso de fraude

**¿Para qué sirve?**
Identifica el tipo de producto de pago vinculado a cada contacto de Fraud Prevention (PIX Inter, Transfer Out, P2P, PIX Intra, Cripto, QR, Boleto, etc.). Permite entender qué flujo de denuncia genera más volumen.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Fraud Prevention'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC, MCO, MLU, MPE, MEC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `pesada` (5+ min) |
| **Requiere tabla base** | `sí` |

> ⚠️ Query pesada: JOIN a `BT_MP_PAY_PAYMENTS` + `BT_MP_PAYOUTS`. Ambas requieren filtro de fecha para acotar el scan.
> ⚠️ **Solo ofrecer este dato si el análisis es de Fraud Prevention.** No aplica a Bloqueos ni Chargeback.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `PRODUCTO_PAGO` | texto | Tipo de producto de pago del caso | `PIX INTER`, `Transfer out`, `P2P`, `PIX INTRA`, `Cripto`, `QR Intra`, `Boleto`, `Online Payment` |
| `SUBPRODUCTO_PAGO` | texto | Detalle del subproducto | Transfer out, Instore, Utilities, etc. |
| `PAY_STATUS_ID` | texto | Estado del pago | approved, rejected, refunded, etc. |
| `TPV_DOL_AMT` | número | Valor de la transacción intra (USD) | — |
| `PAYOUT_AMT` | número | Valor de la transacción inter | — |

#### Reglas de clasificación del producto de pago

| PRODUCTO_PAGO | Condición |
|:-------------|:----------|
| PIX INTER | TPV_SEGMENT_ID es NULL + payout existe + site MLB + no es crypto |
| Cripto | TPV_SEGMENT_ID es NULL + PAYOUT_TYPE = 'crypto_transfer' + site MLB |
| Transfer out | TPV_SEGMENT_ID es NULL + payout existe + site no-MLB |
| PIX INTRA | Wallet + Money Transfer + método pix_am o pix |
| P2P | Wallet + Money Transfer + método distinto de pix |
| Online Payment | Aggregator |
| QR Inter LA | pyt_provider_id = 'transfer_qr_mla' |
| QR Inter MLB | PYT_ADD_INFO_INITIATION_MODE = dynamicQrCode o staticQrCode |

#### Contrato de tabla base

Requiere `PAY_PAYMENT_ID` y `PAYOUT_ID` en `casos_base`.

> **Requiere campos adicionales**: `PAY_PAYMENT_ID` y `PAYOUT_ID` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Producto de pago del caso de fraude (cruzado)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID y PAYOUT_ID
-- ⚠️ Filtro de fecha en PAYMENT y PAYOUT para acotar scan
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID, PAYOUT_ID */ ),

PAYMENT AS (
    SELECT
        P.PAY_PAYMENT_ID,
        P.TPV_SEGMENT_ID,
        P.TPV_SEGMENT_DETAIL,
        P.PAY_PAYMENT_METHOD_ID AS DETALLE_MEDIO_PAGO,
        P.PAY_STATUS_ID,
        P.TPV_DOL_AMT,
        P.PAY_CURRENCY_ID
    FROM `meli-bi-data.WHOWNER.BT_MP_PAY_PAYMENTS` P
    WHERE P.PAY_CREATED_DT BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 60 DAY) AND DATE_ADD(DATE('{TO_DATE}'), INTERVAL 7 DAY)
        AND P.PAY_MOVE_DATE BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 60 DAY) AND DATE_ADD(DATE('{TO_DATE}'), INTERVAL 7 DAY)
),

PAYOUT AS (
    SELECT
        pyt.PAYOUT_ID,
        pyt.PYT_PRODUCT_ID,
        pyt.PYT_PROVIDER_ID,
        pyt.PAYOUT_TYPE,
        pyt.PYT_ADD_INFO_INITIATION_MODE,
        pyt.PAYOUT_STATUS,
        pyt.PAYOUT_AMT,
        pyt.PYT_CURRNCY_CODE
    FROM `meli-bi-data.WHOWNER.BT_MP_PAYOUTS` pyt
    WHERE CAST(pyt.PYT_CREATED_DT AS DATE) BETWEEN DATE_SUB(DATE('{FROM_DATE}'), INTERVAL 60 DAY) AND DATE_ADD(DATE('{TO_DATE}'), INTERVAL 7 DAY)
)

SELECT
    CASE
        WHEN P.TPV_SEGMENT_ID IS NULL AND pyt.PAYOUT_TYPE IS NOT NULL AND cb.SIT_SITE_ID = 'MLB' AND pyt.PAYOUT_TYPE NOT IN ('crypto_transfer') THEN 'PIX INTER'
        WHEN P.TPV_SEGMENT_ID IS NULL AND pyt.PAYOUT_TYPE IN ('crypto_transfer') AND cb.SIT_SITE_ID = 'MLB' THEN 'Cripto'
        WHEN P.TPV_SEGMENT_ID IS NULL AND pyt.PAYOUT_TYPE IS NOT NULL THEN 'Transfer out'
        WHEN P.TPV_SEGMENT_ID IN ('Wallet') AND P.TPV_SEGMENT_DETAIL IN ('Money Transfer') AND P.DETALLE_MEDIO_PAGO IN ('pix_am', 'pix') THEN 'PIX INTRA'
        WHEN P.TPV_SEGMENT_ID IN ('Wallet') AND P.TPV_SEGMENT_DETAIL IN ('Money Transfer') THEN 'P2P'
        WHEN P.TPV_SEGMENT_ID IN ('Aggregator') THEN 'Online Payment'
        ELSE P.TPV_SEGMENT_ID
    END AS PRODUCTO_PAGO,
    P.PAY_STATUS_ID,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN PAYMENT P ON P.PAY_PAYMENT_ID = cb.PAY_PAYMENT_ID
LEFT JOIN PAYOUT pyt ON pyt.PAYOUT_ID = cb.PAYOUT_ID
GROUP BY 1, 2
ORDER BY casos DESC
```

---

### Dato 2: Momento y origen de la denuncia

**¿Para qué sirve?**
Determina si la denuncia de fraude fue creada antes o después del contacto CX (CX_ANTES vs CX_DEPOIS) y desde qué canal se creó (CX, hub de seguridad, Maxwell o autogestión). Permite entender si el usuario contacta para abrir la denuncia o para consultar por una ya existente.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Fraud Prevention'` |
| **Sites disponibles** | MLB (principal), otros sites parcial |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `pesada` (5+ min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo ofrecer este dato si el análisis es de Fraud Prevention.**
> ⚠️ **Query muy compleja**: 10 LEFT JOINs a tablas sandbox de denuncias (`SBOX_PFDENUNCIAS.*`). Requiere permisos a múltiples sandboxes. Si alguna tabla no es accesible, la query falla.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `TABELA_ID_ENCONTRADO` | texto | Tabla de denuncia donde se encontró el payment/payout | `denounce_fintech_transfers_banking`, `denounce_fintech_transfers_p2p`, `denounce_fintech_transfers_pix_intra`, `medpix_status_full`, etc. |
| `COMPARE_SELECTED` | texto | Si CX fue antes o después de la denuncia | `CX_ANTES` (contactó para abrir denuncia), `CX_DEPOIS` (contactó post-denuncia) |
| `DIFERENCA_MINUTOS` | número | Diferencia en minutos entre denuncia y contacto CX | Negativo = CX después de denuncia |
| `ORIGIN_*` | texto | Canal por el que se creó la denuncia | `cx_crm`, `security_problem_classifier`, `mp_assistant`, vacío (autogestión) |

#### ¿Qué significa cada origen?

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `cx_crm` | Denuncia creada por un representante durante un caso en CS |
| `security_problem_classifier` | Denuncia creada por el hub de seguridad |
| `mp_assistant` | Denuncia creada por el MCP de Maxwell |
| (vacío) | Denuncia creada por el flujo de autogestión |

#### Reglas importantes

- **Corrección de timezone**: `INCOMING_CASE_DATETIME` se ajusta +1 hora; `DATE_CREATED` de la denuncia se ajusta -3 horas.
- **10 tablas de denuncia**: Cada tipo de producto tiene su propia tabla en `SBOX_PFDENUNCIAS`. Si alguna no existe o no es accesible → error.
- **Prioridad de matching**: La query busca en orden: transfers_banking → p2p → pix_intra → medpix → bank_slip → qrcode_intra → bank_slip_inter → ted → latam_to_pix_transfer → latam_to_pix_qr.

#### Tablas de denuncia por producto

| Tabla | Producto | Join key |
|:------|:---------|:---------|
| `SBOX_PFDENUNCIAS.denounce_fintech_transfers_banking` | Transfer Out | PAYOUT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_transfers_p2p` | P2P | PAY_PAYMENT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_transfers_pix_intra` | PIX Intra | PAY_PAYMENT_ID |
| `SBOX_PF_FI.medpix_status_full` | PIX Inter | PAYOUT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_bank_slip` | Boleto Intra | PAYOUT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_transfers_qrcode_intra` | QR Intra | PAY_PAYMENT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_bank_slip_inter` | Boleto Inter | PAYOUT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_transfers_ted` | TED | PAYOUT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_latam_to_pix_transfer` | Latam→PIX Transfer | PAY_PAYMENT_ID |
| `SBOX_PFDENUNCIAS.denounce_fintech_latam_to_pix_qr` | Latam→PIX QR | PAY_PAYMENT_ID |

#### Contrato de tabla base

Requiere `PAY_PAYMENT_ID`, `PAYOUT_ID` e `INCOMING_CASE_DATETIME` en `casos_base`.

> **Requiere campos adicionales**: `PAY_PAYMENT_ID`, `PAYOUT_ID`, `INCOMING_CASE_DATETIME` en `casos_base`.
> **⚠️ Query extremadamente larga** — se recomienda copiar la query completa del archivo fuente original y adaptar el WHERE para usar casos_base. No simplificar la lógica de CASE WHEN.

#### Consulta SQL

> ⚠️ Query omitida por longitud (~400 líneas). Consultar el archivo fuente original `Denuncias y Bloqueos - Fraud Prevention.md` (sección "DETERMINAR MOMENTO Y ORIGEN DE LA DENUNCIA") para la query completa. Adaptar reemplazando el FROM `BT_CX_CONTACTS` por `casos_base`.

---

### Dato 3: Estado de restricción del usuario

**¿Para qué sirve?**
Identifica si el usuario tenía una restricción/bloqueo activo al momento de contactar CX, el tipo de restricción (resolviendo contagio transparente), severidad, estado KYC, perfil restrictivo y segmento.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Bloqueos'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo ofrecer este dato si el análisis es de Bloqueos.** No aplica a Fraud Prevention ni Chargeback.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `RESTRICTED_ON_CONTACT` | número | Si tenía restricción activa al contactar | `1` (sí), `0` (no — puede ser tercero, consulta post-levantamiento, o sin restricción) |
| `RESTRICCION_FINAL` | texto | Causa raíz real de la restricción (resuelve contagio) | AML_TRANSACCIONAL, FONDEO_FRAUDULENTO, OP_FRAUDE_VENDEDOR, ITO, etc. |
| `COLOR_DE_TARJETA` | número | Severidad | `0` (sin restricción), `1` (verde: warning), `2` (amarilla: temporal), `3` (roja: permanente) |
| `RESTRICTION_DATE` | fecha | Fecha de aplicación de la restricción | — |
| `RULE_NAMES` | texto | Regla específica que disparó la restricción | Sub-tipos dentro de cada infracción |
| `RESTRICTION_ORIGIN` | texto | Motor restrictivo | `old_world` (OW migrado), `new_world` (NW) |
| `PERFIL_RESTRICTIVO` | texto | Perfil restrictivo (si no es infracción) | Condiciones de cuenta/segmento de riesgo |
| `LAST_CHALLENGE` | texto | Último challenge KYC del usuario | proof_of_life, user_backoffice_blocker_challenge, etc. |
| `KYC_KNOWLEDGE_LEVEL` | texto | Nivel de identidad verificada | DECLARED, VALIDATED, etc. |

#### Reglas de validación (CRÍTICAS)

1. **Usar siempre `RESTRICCION_FINAL`**, nunca `RESTRICCION` crudo — DANGEROUS_CROSSING y RELATIONSHIP_CROSSING no son causa raíz, son mecanismo de contagio.
2. **`RESTRICTED_ON_CONTACT = 0` no significa "sin problema"** — puede ser tercero, restricción levantada, o restricción en otra cuenta.
3. **Una restricción por caso** (deduplicación) — la query prioriza restricted_on_contact=1, luego la más reciente.
4. **OW y NW coexisten** — no filtrar uno sin entender qué período/tipo se analiza.
5. **COALESCE(restriction, casuistry)** como campo unificado cuando hay perfil restrictivo sin infracción.
6. **Fecha de referencia**: `FIRST_OUTGOING_CASE_DATE` (no INCOMING_CASE_DATE).
7. **KYC: ventana de 3 horas** para matching de challenges (offset de timezone).
8. **COLOR_DE_TARJETA**: severidad, no resolubilidad automática.

#### Contrato de tabla base

Requiere `INCOMING_CASE_DATETIME` en `casos_base`.

> **Requiere campo adicional**: `INCOMING_CASE_DATETIME` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Estado de restricción del usuario (cruzado, distribución por tipo y severidad)
-- Usa casos_base generada por el agente — debe incluir INCOMING_CASE_DATETIME
WITH
casos_base AS ( /* generada por el agente — debe incluir INCOMING_CASE_DATETIME */ ),

RESTRICCION AS (
    SELECT
        cb.CAS_CASE_ID,
        R.INFRACTION_TYPE AS RESTRICCION,
        R.ORIGIN_SENTENCE_INFRACTION_TYPE,
        R.SENTENCE_DATE AS RESTRICTION_DATE,
        R.COLOR_DE_TARJETA,
        R.RULE_NAMES,
        R.SENTENCE_TYPE AS RESTRICTION_ORIGIN,
        CASE
            WHEN R.INFRACTION_TYPE IN ('DANGEROUS_CROSSING', 'RELATIONSHIP_CROSSING')
            THEN R.ORIGIN_SENTENCE_INFRACTION_TYPE
            ELSE R.INFRACTION_TYPE
        END AS RESTRICCION_FINAL,
        CASE WHEN R.INFRACTION_TYPE IS NOT NULL THEN 1 ELSE 0 END AS RESTRICTED_ON_CONTACT
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_RES_RESTRICTIONS_SENTENCES` R
        ON cb.CUS_CUST_ID = CAST(R.USER_ID AS NUMERIC)
        AND cb.INCOMING_CASE_DATETIME >= R.SENTENCE_DATETIME
        AND (R.SENTENCE_REHABILITATION_DATE IS NULL
             OR R.SENTENCE_REHABILITATION_DATE > cb.INCOMING_CASE_DATETIME)
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY cb.CAS_CASE_ID
        ORDER BY RESTRICTED_ON_CONTACT DESC, R.SENTENCE_DATE DESC
    ) = 1
),

PERFIL AS (
    SELECT
        cb.CAS_CASE_ID,
        PR.CASUISTRY AS PERFIL_RESTRICTIVO
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.SBOX_PF_MKT.BT_RES_RESTRICTIONS_PROFILES` PR
        ON PR.USER_ID = cb.CUS_CUST_ID
        AND cb.INCOMING_CASE_DATETIME >= CAST(PR.CREATION_DATE AS TIMESTAMP)
        AND (cb.INCOMING_CASE_DATETIME < CAST(PR.REMOVED_DATE AS TIMESTAMP)
             OR PR.REMOVED_DATE IS NULL)
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY cb.CAS_CASE_ID
        ORDER BY PR.CREATION_DATE
    ) = 1
)

SELECT
    R.RESTRICTED_ON_CONTACT,
    COALESCE(R.RESTRICCION_FINAL, P.PERFIL_RESTRICTIVO, 'Sin restricción') AS RESTRICCION_UNIFICADA,
    R.COLOR_DE_TARJETA,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN RESTRICCION R ON R.CAS_CASE_ID = cb.CAS_CASE_ID
LEFT JOIN PERFIL P ON P.CAS_CASE_ID = cb.CAS_CASE_ID
GROUP BY 1, 2, 3
ORDER BY casos DESC
```

#### Consulta SQL alternativa — Detalle completo con KYC

**¿Cuándo se usa?** Cuando se necesita el detalle de KYC y segmentación por caso (no solo distribución).

> ⚠️ Consultar la query completa del archivo fuente `Denuncias y Bloqueos - Restricciones.md` — incluye CTEs de KYC (BT_MP_KYC_USER_CHALLENGE, BT_MP_KYC_CASES, LK_HISTORY_USER_KNOWLEDGE_VAULT) y SEGMENTO (LK_MP_SEGMENTATION_SELLERS, LK_MP_MAUS_CHARACTERS).

---

### Dato 4: Chargebacks

**¿Para qué sirve?**
Muestra el estado y detalle de los contracargos (chargebacks) vinculados al caso: tipificación del comprador, flujo asignado, si la cuenta está suspendida, si hay dinero retenido al vendedor, monto en USD.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Chargeback'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo ofrecer este dato si el análisis es de Chargeback.** No aplica a Fraud Prevention ni Bloqueos.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `FRD_CAS_INSERT_DATE` | fecha | Fecha de inicio del contracargo | — (vacío = no inició CBK) |
| `FRD_CST_TYPIFICATION_PAYER` | texto | Motivo del CBK elegido por el comprador ante su banco | Desconocimiento, fraude, etc. |
| `FRD_CAS_FLOW_TYPE` | texto | Flujo interno asignado al CBK | — |
| `FRD_CST_DISABLE_BUY_MP` | número | Si la cuenta del comprador está suspendida por el CBK | `1` (suspendida), `0` (no) |
| `FRD_CST_NEGOT_STAT_SEL_ID` | texto | Estado de negociación del vendedor | En proceso, cerrado a favor, cerrado en contra, etc. |
| `FRD_CST_NEGOT_STAT_BUY_ID` | texto | Estado de negociación del comprador | Ídem |
| `FRD_CST_FREEZE_SEL_MONEY` | número | Si el CBK retiene dinero al seller | `1` (retiene), `0` (no) |
| `FRD_CAS_TARGET_AMOUNT_USD` | número | Monto del CBK en dólares | — |
| `CBK_CASE_AMOUNT_RECOVERED` | número | Monto recuperado por deuda del CBK | — |
| `MP_PROD_BU_SUB_UNIT` | texto | Producto OP del pago contracargado | LINK, API, COW, MELI, TRANSFER, SUBSCRIPTION |

#### Reglas de clasificación de restricciones CBK

| RULE_NAMES | Clasificación |
|:-----------|:-------------|
| CBK_STRONG, EXPIRED, CORONAVOUCHER_MLB | Suspendido por tarjeta amarilla |
| CBK_CAUTION, VINTAGE, GOOD_USER, LOW_AMOUNT_USER, ONLINE_PAYMENT_USER, WARNING | Suspendido por tarjeta verde |
| DC_VALID_CROSSING_TA_CHARGEBACK | Contracargo en cuenta cruzada |

#### Reglas de MP_PROD_BU_SUB_UNIT

| Valor | Mostrar como |
|:------|:------------|
| `payment_link` | Link de pago |
| `cho_api`, `default`, `preapproval`, `magento`, `opencart`, `ppp`, `prestashop`, `sdk`, `shopify`, `woocommerce`, `advanced_payments` | API |
| `checkout_pro` | COW |
| money_outflows/inflows + `account_fund` | Ingreso de dinero |
| money_outflows/inflows + `money_transfer` | Transferencias a otra cuenta |
| `subscription` | Suscripción |

#### Contrato de tabla base

Requiere `PAY_PAYMENT_ID` en `casos_base`.

> **Requiere campo adicional**: `PAY_PAYMENT_ID` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Chargebacks (cruzado, distribución por estado y tipificación)
-- Usa casos_base generada por el agente — debe incluir PAY_PAYMENT_ID
WITH
casos_base AS ( /* generada por el agente — debe incluir PAY_PAYMENT_ID */ ),

cbk AS (
    SELECT
        cb.CAS_CASE_ID,
        C.FRD_CAS_INSERT_DATE,
        C.FRD_CST_TYPIFICATION_PAYER,
        C.FRD_CAS_FLOW_TYPE,
        C.FRD_CST_DISABLE_BUY_MP,
        C.FRD_CST_NEGOT_STAT_SEL_ID,
        C.FRD_CST_NEGOT_STAT_BUY_ID,
        C.FRD_CST_FREEZE_SEL_MONEY,
        C.FRD_CAS_TARGET_AMOUNT_USD,
        C.CBK_CASE_AMOUNT_RECOVERED,
        C.CBK_CASE_TRANSACTION_TYPE
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.BT_FRAUD_CBK_CASES` C
        ON C.PAYMENT_ID = cb.PAY_PAYMENT_ID
)

SELECT
    CASE WHEN FRD_CAS_INSERT_DATE IS NOT NULL THEN 'Con CBK' ELSE 'Sin CBK' END AS flag_cbk,
    FRD_CST_TYPIFICATION_PAYER,
    FRD_CAS_FLOW_TYPE,
    FRD_CST_DISABLE_BUY_MP,
    FRD_CST_FREEZE_SEL_MONEY,
    COUNT(*) AS casos,
    ROUND(AVG(FRD_CAS_TARGET_AMOUNT_USD), 2) AS avg_monto_usd
FROM cbk
GROUP BY 1, 2, 3, 4, 5
ORDER BY casos DESC
```

---

## 4. ¿Cómo se muestra?

> **Nota para el agente — Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.

**¿Hay columnas que NO hace falta mostrar?**
`CAS_CASE_ID`, `CUS_CUST_ID`, `PAY_PAYMENT_ID`, `PAYOUT_ID` no se muestran. Para Dato 3, no mostrar `RESTRICCION` crudo — solo `RESTRICCION_FINAL` o `RESTRICCION_UNIFICADA`.

**¿Hay alguna nota o contexto importante?**
- **Dato 1 (Fraud Prevention)**: La clasificación PRODUCTO_PAGO depende de la combinación payment+payout. Un caso puede tener solo payment (intra), solo payout (inter) o ambos.
- **Dato 2 (Denuncia timing)**: CX_ANTES = el usuario contactó para abrir la denuncia. CX_DEPOIS = contactó para consultar estado post-apertura. La diferencia en minutos ayuda a entender la urgencia.
- **Dato 3 (Restricciones)**: NUNCA usar RESTRICCION crudo — DANGEROUS_CROSSING infla artificialmente esa categoría. Siempre RESTRICCION_FINAL.
- **Dato 4 (Chargebacks)**: Distinguir buyer (suspensión de cuenta) vs seller (dinero retenido). FRD_CST_DISABLE_BUY_MP=1 indica cuenta suspendida; FRD_CST_FREEZE_SEL_MONEY=1 indica retención.

**¿Formato especial?**
Montos en USD para chargebacks. Minutos con signo para diferencia temporal.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial — consolidado de Fraud Prevention + Restricciones + Chargeback |
