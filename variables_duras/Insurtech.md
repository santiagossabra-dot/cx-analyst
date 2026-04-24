# Insurtech - Variables Duras

**Autor**: —
**Fecha**: 2026-03-30
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Insurtech (`MP_PRODUCT = 'Insurtech'`) |
| **Subproducto** | N/A (aplica a todos los subproductos: cards, personal, garex, roda, total_protection, financial, assistance) |
| **Sites** | MLA, MLB, MLM |

> **Filtro especial en queries de incoming:**
> ```sql
> WHERE MP_PRODUCT = 'Insurtech'
>    OR (MP_PRODUCT != 'Insurtech' AND PROCESS_ID IN (2363, 1418))
> ```

### ¿De qué trata?

Insurtech es el vertical de seguros de Mercado Pago/Mercado Libre. Ofrece productos de protección que van desde seguros de cuenta/tarjeta (Cards), vida y accidentes personales (Personal), garantía extendida (Garex), robo y daño de dispositivos (Roda), paquetes combinados (Total Protection), seguros financieros vinculados a créditos (Financial), asistencia general (Assistance) y teleconsulta médica (Health/DrVirtual).

### Subproductos / Variantes

| Producto (`INSUR_PROD_ID`) | Descripción | Ejemplo de subproductos |
|:--------------------------|:------------|:------------------------|
| **garex** | Garantía extendida para productos comprados en MeLi. Extiende la cobertura más allá de la garantía del fabricante. | garex |
| **personal** | Seguros de vida y accidentes personales. | life, accident |
| **cards** | Seguros asociados a la tarjeta (protección de cuenta, robo/hurto). | account, (blank) |
| **roda** | Seguro contra robo/daño de productos comprados en MeLi. | roda |
| **total_protection** | Paquetes que combinan GAREX + RODA (o bundles). | garex, roda, bundle |
| **financial** | Seguros vinculados a créditos y préstamos (protección de deuda). | credit, loans |
| **assistance** | Servicios de asistencia y telemedicina. | telemedicine |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado de pólizas | Estado actual de las pólizas del usuario (activa, cancelada, vencida, etc.), producto, subproducto, fechas de vigencia y motivo de cancelación | `BT_INSURANCE_POLICIES` |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado de pólizas

**¿Para qué sirve?**
Permite validar el estado actual de las pólizas de seguros del usuario que contacta, identificando qué productos/subproductos tiene contratados, si están activos o cancelados, cuándo los contrató y cuándo los canceló (si corresponde).

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `INSUR_POLICY_ID` | texto | ID único de la póliza | — |
| `INSUR_PROD_ID` | texto | Producto de seguro | cards, personal, garex, roda, total_protection, financial, assistance |
| `INSUR_SUB_PROD_ID` | texto | Subproducto de seguro | credit, debit, life, accident, etc. |
| `INSUR_PLAN_ID` | texto | Plan contratado | Varía por producto |
| `INSUR_COVERAGE` | texto | Tipo de cobertura | Varía por producto |
| `ESTADO_POLIZA` | texto | Estado interpretado de la póliza (calculado) | Ver tabla de estados abajo |
| `INSUR_POLICY_IS_ACTIVE` | boolean | Flag: póliza activa o no | TRUE = activa, FALSE = inactiva |
| `INSUR_POLICY_IS_ENROLLED` | boolean | Flag: póliza confirmada por el partner | TRUE = enrolada, FALSE = pendiente |
| `INSUR_POLICY_ENROLLED_DATE` | fecha | Fecha de activación de la póliza | GMT -4 |
| `INSUR_POLICY_FROM` | fecha | Inicio de vigencia/cobertura | — |
| `INSUR_POLICY_TO` | fecha | Fin de vigencia/cobertura | — |
| `INSUR_POLICY_CANCELLATION_DATE` | fecha | Fecha de cancelación (si aplica) | NULL = no cancelada |
| `INSUR_POLICY_CANCELLATION_CODE` | texto | Código/motivo de cancelación | Ver catálogo de códigos abajo |
| `MOTIVO_CANCELACION` | texto | Motivo de cancelación en lenguaje natural (calculado) | Ver mapeo abajo |
| `INSUR_POLICY_CANCELLATION_FLOW` | texto | Flujo de cancelación | voluntary, involuntary, meli |
| `FLAG_CMV` | número | Cancelación por compra por error dentro de ventana de gracia | 1 = es CMV, 0 = no es CMV |
| `DIAS_HASTA_CANCELACION` | número | Días entre enrollment y cancelación | ≥ 0 |
| `INSUR_POLICY_CANCEL_REFUND_AMT` | número | Monto reembolsado al usuario por cancelación | En moneda local |
| `INSUR_POLICY_CANCELLATION_COMMENT` | texto | Comentario del usuario al cancelar | Texto libre |
| `INSUR_POLICY_EXCHANGE_TYPE_DETAIL` | texto | Si la póliza viene de un cambio de plan | UPGRADE, DOWNGRADE, NULL |
| `POLICY_RENEWAL_PREVIOUS_ID` | texto | ID de la póliza anterior (si es renovación) | NULL = no es renovación |
| `FLAG_RENOVACION` | número | Flag de renovación | 1 = es renovación, 0 = no |
| `FLAG_CANCELACION_PROGRAMADA` | número | Flag de cancelación programada a futuro | 1 = tiene cancelación programada, 0 = no |
| `INSUR_POLICY_SCHEDULE_CANCELLATION_DATETIME` | datetime | Fecha programada de cancelación futura | NULL = sin cancelación programada |
| `INSUR_FINALIZATION_REASON` | texto | Razón de finalización de la póliza | — |
| `INSUR_FINALIZATION_TRIGGERED_BY` | texto | Quién disparó la finalización | — |
| `CARD_ID` | texto | Tarjeta asociada (solo Cards) | NULL para otros productos |
| `ORD_ORDER_ID` | número | Orden MKP asociada (solo Garex/Roda) | NULL para otros productos |
| `rn_ultima_por_producto` | número | Ranking de última póliza por producto por usuario | 1 = más reciente |

#### ¿Qué significa cada valor?

**`ESTADO_POLIZA`:**

| Valor | ¿Qué quiere decir? | Lógica |
|:------|:-------------------|:-------|
| `ACTIVA` | Póliza activa y con cobertura vigente | IS_ACTIVE = TRUE AND IS_ENROLLED = TRUE AND CANCELLATION_DATE IS NULL |
| `PENDIENTE DE ACTIVACION` | Póliza creada pero no confirmada por el partner | IS_ENROLLED = FALSE AND CANCELLATION_DATE IS NULL |
| `CANCELADA POR USUARIO` | El usuario canceló voluntariamente | CANCELLATION_DATE IS NOT NULL AND CANCELLATION_FLOW = 'voluntary' |
| `CANCELADA POR FALTA DE PAGO` | Cancelada por factura impaga | CANCELLATION_CODE IN ('invoice_overdue', '7') |
| `CANCELADA POR CMV` | Cancelada por compra por error (dentro de ventana de gracia) | CANCELLATION_CODE = 'buy_by_mistake' AND días_desde_enrollment < ventana_CMV |
| `CANCELADA POR MELI` | Cancelada por procesos internos de Mercado Pago | CANCELLATION_FLOW = 'meli' o códigos de control |
| `CANCELADA - ORDEN CANCELADA` | La orden/compra MKP fue cancelada (Garex/Roda) | Póliza cancelada con orden cancelada asociada |
| `VENCIDA` | La póliza llegó a su fecha de fin de vigencia | POLICY_TO < fecha_caso AND CANCELLATION_DATE IS NULL |
| `FINALIZADA` | Póliza terminada por razón específica (no cancelación) | FINALIZATION_DETAIL.DATE IS NOT NULL |
| `CON UPGRADE` | Póliza reemplazada por un plan superior | EXCHANGE_TYPE_DETAIL = 'UPGRADE' |
| `CON DOWNGRADE` | Póliza reemplazada por un plan inferior | EXCHANGE_TYPE_DETAIL = 'DOWNGRADE' |
| `RENOVADA` | Póliza con renovación activa | POLICY_RENEWAL_PREVIOUS_ID IS NOT NULL |
| `SIN HISTORICO` | El usuario no tiene pólizas de seguro | No hay registros para ese CUS_CUST_ID_BUY |

**`INSUR_POLICY_CANCELLATION_CODE` — Productos con códigos de TEXTO (Cards, Personal, Financial, Assistance):**

| Código técnico | Significado en lenguaje natural |
|:---------------|:--------------------------------|
| `buy_by_mistake` | Compra por error (CMV) — canceló dentro del período de gracia |
| `invoice_overdue` | Cancelada por falta de pago (factura vencida) |
| `cant_pay_it` | El usuario indicó que no puede pagar |
| `hired_of_curiosity` | Contrató por curiosidad, no lo necesitaba |
| `other_reason` | Otros motivos |
| `bad_experience` | Mala experiencia con el producto o servicio |
| `not_understand` | No entendió cómo funciona el seguro |
| `invoice_chargedback` | Factura con contracargo (chargeback) |
| `invoice_refunded` | Factura reembolsada |
| `plan_change` | Cambio de plan (upgrade o downgrade) |
| `subscription_lockdown` | Suscripción bloqueada |
| `user_lockdown` | Usuario bloqueado |
| `account_cancelled` | Cuenta de Mercado Pago cancelada |
| `owner_death` | Fallecimiento del titular |
| `permanence_maximum_age` | Superó la edad máxima de permanencia |
| `legal_reasons` | Cancelación por razones legales |
| `fraudulent_user` | Usuario detectado como fraudulento |
| `out_of_range` | Fuera de rango de elegibilidad |
| `loan_regret` | Arrepentimiento del préstamo asociado |

**`INSUR_POLICY_CANCELLATION_CODE` — Productos con códigos NUMÉRICOS (Cards Cardif voluntarios):**

| Código | Significado |
|:-------|:------------|
| `'1'` | No uso esta cuenta frecuentemente |
| `'2'` | Por el momento no puedo pagarlo |
| `'3'` | No entendí cómo funciona |
| `'4'` | Contraté por curiosidad |
| `'5'` | Es muy caro |
| `'7'` | Falta de pago |
| `'8'` | Cancelación de cuenta MP |
| `'9'` | Cancelación de tarjeta asociada |
| `'10'` | No reconozco la compra del seguro |
| `'14'` | Me arrepentí de contratarlo |
| `'15'` | Otros motivos |
| `'17'` | Cancelación por procesos internos |
| `'18'` | Mala experiencia con Cardif |

#### Reglas importantes

- **CMV (Compra por Error):** Cancelación dentro de ventana de gracia por mercado:
  - **MLA**: 10 días desde enrollment
  - **MLB**: 7 días desde enrollment
  - **MLM**: 7 días desde enrollment
  - Lógica: `CANCELLATION_CODE = 'buy_by_mistake' AND DATE_DIFF(CANCELLATION_TIME, ENROLLED_DATETIME, DAY) < ventana`
- **Enrolled + Order (combinaciones):**

| enrolled | order cancelada | Significado |
|:---------|:----------------|:------------|
| TRUE | FALSE | Póliza activa normal |
| TRUE | TRUE | Póliza cancelada con reembolso 100% (compra cancelada antes de usar) |
| FALSE | FALSE | Póliza pendiente de activación |
| FALSE | TRUE | Compra cancelada antes de activación |

- **Zona horaria:** Todas las fechas son GMT -4. Siempre excluir el día actual.
- **Productos ON-MKP vs OFF-MKP:** Garex y Roda están vinculados a órdenes de compra de MeLi (`ORD_ORDER_ID`). Cards, Personal, Financial, Assistance son OFF-MKP (no dependen de una orden).
- **Cancelación programada:** Si `INSUR_POLICY_SCHEDULE_CANCELLATION_DATETIME` no es NULL, hay una cancelación programada a futuro (el usuario pidió cancelar pero aún no se hizo efectiva).
- **Coberturas PERSONAL:** El campo `INSUR_COVERAGES` es un array REPEATED que solo aplica para producto Personal. Usar `UNNEST()` para expandirlo.
- **`CARD_ID`** solo existe para Cards. **`ORD_ORDER_ID`** solo existe para Garex/Roda.
- **`rn_ultima_por_producto = 1`:** Filtrá por este valor para quedarte solo con la póliza más reciente por producto por usuario.

#### Contrato de tabla base

La query usa `casos_base` generada por el agente. Cruza por `CUS_CUST_ID`.

| Campo | Tipo | Siempre disponible |
|:------|:-----|:-------------------|
| `CAS_CASE_ID` | número | Sí |
| `CUS_CUST_ID` | número | Sí |
| `SIT_SITE_ID` | texto | Sí |
| `fecha_caso` | fecha | Sí |
| `CDU` | texto | Sí |
| `SUB_CDU` | texto | Sí |

#### Consulta SQL (principal) — Cruzado con casos

```sql
-- Estado de pólizas - Insurtech (cruzado con casos)
-- Usa casos_base generada por el agente según contexto (CR, NPS, etc.)
WITH
casos_base AS ( /* generada por el agente */ ),

ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),

polizas AS (
    SELECT
        POL.CUS_CUST_ID_BUY,
        POL.SIT_SITE_ID,
        POL.INSUR_POLICY_ID,
        POL.INSUR_PROD_ID,
        POL.INSUR_SUB_PROD_ID,
        POL.INSUR_PLAN_ID,
        POL.INSUR_COVERAGE,
        POL.INSUR_COVERAGE_DETAIL,
        POL.INSUR_POLICY_STATUS,
        POL.INSUR_POLICY_IS_ACTIVE,
        POL.INSUR_POLICY_IS_ENROLLED,
        POL.INSUR_POLICY_ENROLLED_DATETIME,
        POL.INSUR_POLICY_ENROLLED_DATE,
        POL.INSUR_POLICY_FROM,
        POL.INSUR_POLICY_TO,
        POL.INSUR_POLICY_CANCELLATION_DATE,
        POL.INSUR_POLICY_CANCELLATION_TIME,
        POL.INSUR_POLICY_CANCELLATION_CODE,
        POL.INSUR_POLICY_CANCELLATION_FLOW,
        POL.INSUR_POLICY_CANCEL_REFUND_AMT,
        POL.INSUR_POLICY_CANCELLATION_COMMENT,
        POL.INSUR_POLICY_CANCELLATION_BY_USER_DATETIME,
        POL.INSUR_POLICY_SCHEDULE_CANCELLATION_DATETIME,
        POL.INSUR_POLICY_EXCHANGE_TYPE_DETAIL,
        POL.INSUR_POLICY_EXCHANGE_STATUS,
        POL.INSUR_POLICY_EXCHANGE_PREVIOUS_ID,
        POL.POLICY_RENEWAL_PREVIOUS_ID,
        POL.INSUR_FINALIZATION_DETAIL.REASON_KEY AS INSUR_FINALIZATION_REASON,
        POL.INSUR_FINALIZATION_DETAIL.TRIGGERED_BY AS INSUR_FINALIZATION_TRIGGERED_BY,
        POL.INSUR_FINALIZATION_DETAIL.DATE AS INSUR_FINALIZATION_DATE,
        POL.CARD_ID,
        POL.ORD_ORDER_ID,
        POL.INSUR_SEGMENTATION_ID,

        -- Días entre enrollment y cancelación
        CASE
            WHEN POL.INSUR_POLICY_CANCELLATION_TIME IS NOT NULL
                 AND POL.INSUR_POLICY_ENROLLED_DATETIME IS NOT NULL
            THEN DATE_DIFF(POL.INSUR_POLICY_CANCELLATION_TIME, POL.INSUR_POLICY_ENROLLED_DATETIME, DAY)
        END AS DIAS_HASTA_CANCELACION,

        -- Flag CMV
        CASE
            WHEN POL.INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
                 AND POL.INSUR_POLICY_CANCELLATION_CODE = 'buy_by_mistake'
                 AND DATE_DIFF(POL.INSUR_POLICY_CANCELLATION_TIME, POL.INSUR_POLICY_ENROLLED_DATETIME, DAY) <
                     CASE WHEN POL.SIT_SITE_ID = 'MLA' THEN 10 ELSE 7 END
            THEN 1
            ELSE 0
        END AS FLAG_CMV,

        -- Estado interpretado
        CASE
            -- Sin enrollment
            WHEN POL.INSUR_POLICY_IS_ENROLLED = FALSE AND POL.INSUR_POLICY_CANCELLATION_DATE IS NULL
                THEN 'PENDIENTE DE ACTIVACION'
            -- Cambio de plan
            WHEN POL.INSUR_POLICY_EXCHANGE_TYPE_DETAIL = 'UPGRADE' THEN 'CON UPGRADE'
            WHEN POL.INSUR_POLICY_EXCHANGE_TYPE_DETAIL = 'DOWNGRADE' THEN 'CON DOWNGRADE'
            -- Cancelada por CMV
            WHEN POL.INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
                 AND POL.INSUR_POLICY_CANCELLATION_CODE = 'buy_by_mistake'
                 AND DATE_DIFF(POL.INSUR_POLICY_CANCELLATION_TIME, POL.INSUR_POLICY_ENROLLED_DATETIME, DAY) <
                     CASE WHEN POL.SIT_SITE_ID = 'MLA' THEN 10 ELSE 7 END
                THEN 'CANCELADA POR CMV'
            -- Cancelada por falta de pago
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE IN ('invoice_overdue', '7')
                THEN 'CANCELADA POR FALTA DE PAGO'
            -- Cancelada por usuario (voluntaria)
            WHEN POL.INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
                 AND POL.INSUR_POLICY_CANCELLATION_CODE IN (
                     'buy_by_mistake', 'cant_pay_it', 'hired_of_curiosity', 'other_reason',
                     'bad_experience', 'not_understand', 'loan_regret',
                     '1', '2', '3', '4', '5', '10', '14', '15', '18'
                 )
                THEN 'CANCELADA POR USUARIO'
            -- Cancelada por MELI / sistema
            WHEN POL.INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
                 AND POL.INSUR_POLICY_CANCELLATION_CODE IN (
                     'invoice_chargedback', 'invoice_refunded', 'subscription_lockdown',
                     'user_lockdown', 'account_cancelled', 'fraudulent_user', 'legal_reasons',
                     'blacklist', 'internal_meli_cancellation', '8', '11', '17'
                 )
                THEN 'CANCELADA POR MELI'
            -- Cancelada genérica (código no mapeado)
            WHEN POL.INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
                THEN 'CANCELADA'
            -- Finalizada
            WHEN POL.INSUR_FINALIZATION_DETAIL.DATE IS NOT NULL
                THEN 'FINALIZADA'
            -- Vencida
            WHEN POL.INSUR_POLICY_TO < DATE('{TO_DATE}')
                 AND POL.INSUR_POLICY_CANCELLATION_DATE IS NULL
                THEN 'VENCIDA'
            -- Activa
            WHEN POL.INSUR_POLICY_IS_ACTIVE = TRUE AND POL.INSUR_POLICY_IS_ENROLLED = TRUE
                THEN 'ACTIVA'
            ELSE 'OTRO'
        END AS ESTADO_POLIZA,

        -- Motivo cancelación en lenguaje natural
        CASE
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'buy_by_mistake' THEN 'Compra por error (CMV)'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'invoice_overdue' THEN 'Falta de pago (factura vencida)'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'cant_pay_it' THEN 'No puede pagarlo'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'hired_of_curiosity' THEN 'Contrató por curiosidad'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'other_reason' THEN 'Otros motivos'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'bad_experience' THEN 'Mala experiencia'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'not_understand' THEN 'No entendió cómo funciona'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'invoice_chargedback' THEN 'Factura con chargeback'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'invoice_refunded' THEN 'Factura reembolsada'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'plan_change' THEN 'Cambio de plan'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'subscription_lockdown' THEN 'Suscripción bloqueada'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'user_lockdown' THEN 'Usuario bloqueado'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'account_cancelled' THEN 'Cuenta MP cancelada'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'owner_death' THEN 'Fallecimiento del titular'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'permanence_maximum_age' THEN 'Edad máxima de permanencia'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'legal_reasons' THEN 'Razones legales'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'fraudulent_user' THEN 'Usuario fraudulento'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'out_of_range' THEN 'Fuera de rango de elegibilidad'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = 'loan_regret' THEN 'Arrepentimiento del préstamo'
            -- Códigos numéricos Cards (Cardif)
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '1' THEN 'No usa la cuenta frecuentemente'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '2' THEN 'No puede pagarlo'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '3' THEN 'No entendió cómo funciona'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '4' THEN 'Contrató por curiosidad'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '5' THEN 'Es muy caro'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '7' THEN 'Falta de pago'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '8' THEN 'Cancelación de cuenta MP'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '9' THEN 'Cancelación de tarjeta asociada'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '10' THEN 'No reconoce la compra del seguro'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '14' THEN 'Se arrepintió de contratarlo'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '15' THEN 'Otros motivos'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '17' THEN 'Cancelación por procesos internos'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE = '18' THEN 'Mala experiencia con Cardif'
            WHEN POL.INSUR_POLICY_CANCELLATION_CODE IS NOT NULL THEN POL.INSUR_POLICY_CANCELLATION_CODE
        END AS MOTIVO_CANCELACION,

        -- Flag renovación
        CASE WHEN POL.POLICY_RENEWAL_PREVIOUS_ID IS NOT NULL THEN 1 ELSE 0 END AS FLAG_RENOVACION,

        -- Flag cancelación programada
        CASE WHEN POL.INSUR_POLICY_SCHEDULE_CANCELLATION_DATETIME IS NOT NULL THEN 1 ELSE 0 END AS FLAG_CANCELACION_PROGRAMADA,

        -- Ranking: última póliza por producto por usuario
        ROW_NUMBER() OVER (
            PARTITION BY POL.CUS_CUST_ID_BUY, POL.INSUR_PROD_ID
            ORDER BY POL.INSUR_POLICY_LAST_UPDT_TIME DESC
        ) AS rn_ultima_por_producto

    FROM `meli-bi-data.WHOWNER.BT_INSURANCE_POLICIES` POL
    INNER JOIN ids_unicos u ON POL.CUS_CUST_ID_BUY = u.CUS_CUST_ID
    WHERE POL.SIT_SITE_ID = '{SITE}'
)

SELECT
    cb.CAS_CASE_ID,
    cb.CUS_CUST_ID,
    cb.fecha_caso,
    p.INSUR_POLICY_ID,
    p.INSUR_PROD_ID,
    p.INSUR_SUB_PROD_ID,
    p.INSUR_PLAN_ID,
    p.INSUR_COVERAGE,
    p.ESTADO_POLIZA,
    p.INSUR_POLICY_IS_ACTIVE,
    p.INSUR_POLICY_IS_ENROLLED,
    p.INSUR_POLICY_ENROLLED_DATE,
    p.INSUR_POLICY_FROM,
    p.INSUR_POLICY_TO,
    p.INSUR_POLICY_CANCELLATION_DATE,
    p.INSUR_POLICY_CANCELLATION_CODE,
    p.MOTIVO_CANCELACION,
    p.INSUR_POLICY_CANCELLATION_FLOW,
    p.FLAG_CMV,
    p.DIAS_HASTA_CANCELACION,
    p.INSUR_POLICY_CANCEL_REFUND_AMT,
    REGEXP_REPLACE(p.INSUR_POLICY_CANCELLATION_COMMENT, r'[\r\n]+', ' ') AS INSUR_POLICY_CANCELLATION_COMMENT,
    p.INSUR_POLICY_EXCHANGE_TYPE_DETAIL,
    p.POLICY_RENEWAL_PREVIOUS_ID,
    p.FLAG_RENOVACION,
    p.FLAG_CANCELACION_PROGRAMADA,
    p.INSUR_POLICY_SCHEDULE_CANCELLATION_DATETIME,
    p.INSUR_FINALIZATION_REASON,
    p.INSUR_FINALIZATION_TRIGGERED_BY,
    p.CARD_ID,
    p.ORD_ORDER_ID,
    p.rn_ultima_por_producto
FROM casos_base cb
LEFT JOIN polizas p
    ON p.CUS_CUST_ID_BUY = cb.CUS_CUST_ID
ORDER BY cb.CAS_CASE_ID, p.INSUR_PROD_ID, p.rn_ultima_por_producto;
```

#### Consulta SQL alternativa — Agregado (distribución de estados en la base)

**¿Cuándo se usa?** Como fallback si la query principal tarda más de 5 minutos, o si el usuario quiere ver la distribución de estados a nivel de la base total (no solo los que contactaron).

```sql
-- Estado de pólizas - Insurtech - Distribución agregada
SELECT
    INSUR_PROD_ID AS producto,
    CASE
        WHEN INSUR_POLICY_IS_ENROLLED = FALSE AND INSUR_POLICY_CANCELLATION_DATE IS NULL
            THEN 'PENDIENTE DE ACTIVACION'
        WHEN INSUR_POLICY_CANCELLATION_CODE IN ('invoice_overdue', '7')
            THEN 'CANCELADA POR FALTA DE PAGO'
        WHEN INSUR_POLICY_CANCELLATION_CODE = 'buy_by_mistake'
            THEN 'CANCELADA POR CMV'
        WHEN INSUR_POLICY_CANCELLATION_DATE IS NOT NULL
            THEN 'CANCELADA (OTROS)'
        WHEN INSUR_POLICY_IS_ACTIVE = TRUE AND INSUR_POLICY_IS_ENROLLED = TRUE
            THEN 'ACTIVA'
        WHEN INSUR_POLICY_TO < CURRENT_DATE()
            THEN 'VENCIDA'
        ELSE 'OTRO'
    END AS estado,
    COUNT(DISTINCT INSUR_POLICY_ID) AS polizas,
    COUNT(DISTINCT CUS_CUST_ID_BUY) AS usuarios
FROM `meli-bi-data.WHOWNER.BT_INSURANCE_POLICIES`
WHERE SIT_SITE_ID = '{SITE}'
    AND INSUR_POLICY_CREATED_DT >= DATE_SUB(DATE('{TO_DATE}'), INTERVAL 365 DAY)
    AND INSUR_POLICY_CREATED_DT < DATE('{TO_DATE}')
GROUP BY 1, 2
ORDER BY producto, polizas DESC;
```

#### Ejemplo de salida (principal)

| CAS_CASE_ID | CUS_CUST_ID | fecha_caso | INSUR_PROD_ID | INSUR_SUB_PROD_ID | ESTADO_POLIZA | MOTIVO_CANCELACION | FLAG_CMV | rn_ultima_por_producto |
|:-----------|:-----------|:-----------|:--------------|:------------------|:--------------|:-------------------|:--------:|:----------------------:|
| 123456789 | 987654321 | 2026-01-15 | cards | account | ACTIVA | NULL | 0 | 1 |
| 123456790 | 111222333 | 2026-01-16 | personal | life | CANCELADA POR USUARIO | No puede pagarlo | 0 | 1 |
| 123456791 | 444555666 | 2026-01-17 | garex | garex | CANCELADA POR CMV | Compra por error (CMV) | 1 | 1 |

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
Ocultar: `INSUR_POLICY_STATUS`, `INSUR_COVERAGE_DETAIL`, `INSUR_POLICY_ENROLLED_DATETIME`, `INSUR_POLICY_CANCELLATION_TIME`, `INSUR_POLICY_CANCELLATION_BY_USER_DATETIME`, `INSUR_FINALIZATION_TRIGGERED_BY`, `INSUR_FINALIZATION_DATE`, `INSUR_SEGMENTATION_ID`, `INSUR_POLICY_EXCHANGE_STATUS`, `INSUR_POLICY_EXCHANGE_PREVIOUS_ID`. Mostrar el resto.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- La columna `ESTADO_POLIZA` es calculada — no existe en la tabla, se construye en la query.
- `rn_ultima_por_producto = 1` muestra la póliza más reciente por producto por usuario. Si un usuario tiene múltiples pólizas del mismo producto, se muestran todas (ordenadas por recencia).
- Las fechas son GMT -4. Siempre excluir el día actual al filtrar.
- Garex y Roda (ON-MKP) tienen `ORD_ORDER_ID`; Cards, Personal, Financial, Assistance (OFF-MKP) tienen `CARD_ID` solo para Cards.
- `INSUR_POLICY_CANCELLATION_COMMENT` puede tener saltos de línea — la query los elimina con REGEXP_REPLACE.

**¿Formato especial?**
Montos en moneda local del site. Fechas en GMT -4.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-03-30 | Creación inicial |
