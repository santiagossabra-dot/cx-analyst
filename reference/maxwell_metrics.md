# Métricas Maxwell - Referencia

**Propósito**: Guía para consultar CSAT, Deflection y Promotores.

**Tabla principal:** `BT_MAXWELL_CONVERSATION_DETAILS`

---

## Campos Clave

| Campo | Uso |
|-------|-----|
| `CSAT.SCORE` | Puntuación de satisfacción (1-5) - STRUCT |
| `DEFLECTED` | Boolean - si se resolvió sin agente |
| `CONV_CREATED_DT` | Fecha de conversación |
| `SITE_ID` | Site (MLA, MLB, etc.) |

---

## Regla Crítica: Base de Conversaciones

La base para reportar Maxwell SIEMPRE es **conversaciones totales**, NO solo las que respondieron CSAT.

| Métrica | Base | Nota |
|---------|------|------|
| Conversaciones | COUNT(*) | Total de conversaciones Maxwell |
| Deflection | COUNT(*) | Sobre TODAS las conversaciones |
| CSAT | Solo respondieron | Indicar tamaño de muestra (n=X) |
| Promotores | Solo respondieron | Indicar tamaño de muestra (n=X) |

---

## Fórmulas SQL

```sql
-- Conversaciones totales (BASE)
COUNT(*) as total_conversations

-- Deflection Rate (sobre TODAS las conversaciones)
COUNTIF(DEFLECTED = TRUE) * 100.0 / COUNT(*) as deflection_pct

-- CSAT en PORCENTAJE (solo sobre quienes respondieron)
-- Fórmula: (AVG / 5) × 100 para convertir score 1-5 a %
AVG(CSAT.SCORE) * 100.0 / 5 as csat_pct  -- WHERE CSAT.SCORE IS NOT NULL

-- % Promotores (CSAT >= 4, sobre quienes respondieron)
COUNTIF(CSAT.SCORE >= 4) * 100.0 / 
  NULLIF(COUNTIF(CSAT.SCORE IS NOT NULL), 0) as promoters_pct
```

**⚠️ CSAT se reporta como PORCENTAJE, no como score:**
- Score 3.18 → (3.18 / 5) × 100 = **63.6%**
- Score 4.0 → (4.0 / 5) × 100 = **80%**

---

## Formato de Reporte

```
| Quarter | Conversaciones | Deflection | CSAT* | Promotores* |
| Q3 | 3,262 | 83.9% | 63.6% (n=17) | 52.9% (n=17) |
```
*Indicar siempre el tamaño de muestra para CSAT/Promotores.

---

## Rangos Esperados (Sanity Check)

| Métrica | Rango Normal | Si está fuera |
|---------|--------------|---------------|
| CSAT | 60% - 90% | Revisar filtros |
| Deflection | 75% - 95% | Revisar producto/período |

---

## ⚠️ Migración de Taxonomía (Dic 2025)

En Diciembre 2025 hubo reestructuración de clasificación en Maxwell:

| Período | Filtro de Producto |
|---------|-------------------|
| **Pre-Dic 2025** | `SUBPRODUCT = '[nombre]'` |
| **Post-Dic 2025** | `CLASSIFICATION.PRODUCT = '[nombre]'` |

### Tabla de Mapeo (SUBPRODUCT → CLASSIFICATION.PRODUCT)

| Subproducto (BT_CX_CONTACTS) | SUBPRODUCT (pre-Dic) | CLASSIFICATION.PRODUCT (post-Dic) | Estado |
|------------------------------|---------------------|----------------------------------|--------|
| Cuenta Remunerada | Cuenta Remunerada | `Account Interests` | ✅ Confirmado |
| Reservas | Reservas | `Money Reserve` | ⚠️ Probable |
| CDB | CDB | `CDB` | ⚠️ Probable |
| FCI (Fondos) | FCI | `Investment Funds` | ⚠️ Probable |
| Retiros | Retiros | `Withdrawals` | ⚠️ Probable |
| Money Transfer | Money Transfer | `Transfers` | ⚠️ Probable |
| Cash In | Cash In | `Cash In` | ⚠️ Probable |
| Money In (MLB) | - | `Pix` | ⚠️ Probable |
| Crypto | Crypto | `Crypto` | ⚠️ Probable |
| Dólar MEP | Dólar | `Dollar` | ⚠️ Probable |

### Valores disponibles en CLASSIFICATION.PRODUCT (post-Dic 2025)

```
'Transfers'
'International Transfers'
'Anses'
'Deposits'
'Withdrawals'
'Salary Portability'
'Money Reserve'
'Pix'
'Account Interests'
'Investments'
'Crypto'
'Dollar'
'Bank Account Statement'
'Financial Reporting'
'Cash In'
'CDB'
'LCI/LCA'
'Investment Funds'
```

**⚠️ Si Maxwell retorna 0 conversaciones:** Probar con valores de esta lista que coincidan semánticamente con el producto.

### Ejemplo Cuenta Remunerada

```sql
-- Pre-Dic 2025
WHERE SUBPRODUCT = 'Cuenta Remunerada'

-- Post-Dic 2025
WHERE CLASSIFICATION.PRODUCT = 'Account Interests'
```

### Solución Cross-Period

Usar `UNION ALL` con filtros diferenciados por fecha:

```sql
-- Q3 (Pre-migración)
SELECT ... FROM BT_MAXWELL_CONVERSATION_DETAILS
WHERE DATE(CONV_CREATED_DT) BETWEEN '2025-07-01' AND '2025-09-30'
  AND SUBPRODUCT = 'Cuenta Remunerada'

UNION ALL

-- Q4 (Post-migración)
SELECT ... FROM BT_MAXWELL_CONVERSATION_DETAILS
WHERE DATE(CONV_CREATED_DT) BETWEEN '2025-10-01' AND '2025-12-31'
  AND CLASSIFICATION.PRODUCT = 'Account Interests'
```

---

## ⚠️ QUERY TEMPLATE VALIDADA (USAR ESTA)

**Esta query está probada y funciona.** Usar como base para todos los análisis de Maxwell.

```sql
-- Maxwell Metrics - Template Validada
-- Reemplazar: {site}, {subproduct_pre}, {classification_post}, {fecha_inicio_p1}, {fecha_fin_p1}, {fecha_inicio_p2}, {fecha_fin_p2}
-- ⚠️ El OR en P1 es necesario SOLO cuando P1 incluye o bordea Dic 2025 (período de migración).
--    Si P1 es completamente post-Dic 2025 (ej: Ene 2026 vs Feb 2026), reemplazar el OR por:
--    AND CLASSIFICATION.PRODUCT = '{classification_post}'

WITH maxwell_data AS (
    -- Período 1 (usar OR solo si P1 incluye o bordea Dic 2025; si P1 es post-migración, usar solo CLASSIFICATION.PRODUCT)
    SELECT 
        'P1' as periodo,
        DEFLECTED,
        CSAT.SCORE as csat_score
    FROM `meli-bi-data.WHOWNER.BT_MAXWELL_CONVERSATION_DETAILS`
    WHERE DATE(CONV_CREATED_DT) BETWEEN '{fecha_inicio_p1}' AND '{fecha_fin_p1}'
        AND SITE_ID = '{site}'
        AND (SUBPRODUCT = '{subproduct_pre}' OR CLASSIFICATION.PRODUCT = '{classification_post}')
    
    UNION ALL
    
    -- Período 2 (post-migración: solo CLASSIFICATION.PRODUCT)
    SELECT 
        'P2' as periodo,
        DEFLECTED,
        CSAT.SCORE as csat_score
    FROM `meli-bi-data.WHOWNER.BT_MAXWELL_CONVERSATION_DETAILS`
    WHERE DATE(CONV_CREATED_DT) BETWEEN '{fecha_inicio_p2}' AND '{fecha_fin_p2}'
        AND SITE_ID = '{site}'
        AND CLASSIFICATION.PRODUCT = '{classification_post}'
)

SELECT 
    periodo,
    COUNT(*) as conversaciones,
    ROUND(COUNTIF(DEFLECTED = TRUE) * 100.0 / COUNT(*), 1) as deflection_pct,
    ROUND(AVG(csat_score) * 100.0 / 5, 1) as csat_pct,
    COUNTIF(csat_score IS NOT NULL) as csat_n,
    ROUND(COUNTIF(csat_score >= 4) * 100.0 / NULLIF(COUNTIF(csat_score IS NOT NULL), 0), 1) as promotores_pct
FROM maxwell_data
GROUP BY periodo
ORDER BY periodo
```

### Ejemplo: Cuenta Remunerada MLA Dic 2025 vs Ene 2026

```sql
-- Valores usados:
-- site: MLA
-- subproduct_pre: Cuenta Remunerada
-- classification_post: Account Interests
-- P1: 2025-12-01 a 2025-12-31
-- P2: 2026-01-01 a 2026-01-31

-- Resultado obtenido (validado 2026-02-03):
-- Dic 2025: 20,347 conv | Deflection 99.1% | CSAT 80.4% (n=882) | Promotores 75.3%
-- Ene 2026: 27,751 conv | Deflection 99.2% | CSAT 81.6% (n=2182) | Promotores 77.8%
```

### Campos correctos (NO usar otros)

| Campo | ✅ Correcto | ❌ Incorrecto |
|-------|-------------|---------------|
| Fecha | `CONV_CREATED_DT` | `DATETIME`, `CONVERSATION_DATETIME` |
| CSAT | `CSAT.SCORE` | `CSAT_SCORE`, `SCORE` |
| Producto (post-Dic) | `CLASSIFICATION.PRODUCT` | `PRODUCT`, `SUBPRODUCT` (solo) |

---

## Importante

**CR (BPS) ≠ Maxwell metrics (%)**. No confundir:
- CR se calcula con `BT_CX_CONTACTS` y expresa contactos/driver en BPS
- Deflection/CSAT se calculan con `BT_MAXWELL_CONVERSATION_DETAILS` y expresan % o score
