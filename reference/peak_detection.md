# Peak Detection - Metodología

**Propósito**: Identificar días anómalos que explican variaciones de CR

---

## ¿Qué es un Peak?

Un día con incoming significativamente mayor al baseline del período.

```
Incoming Diario - Ejemplo

300 ┤                    ●  ← Peak Day
250 ┤                   ●│●
200 ┤                  ● │ ●
150 ┤──────────────────────────  ← Threshold
100 ┤ ●  ●    ● ●   ●  ●   ●  ●  ← Baseline
```

---

## Regla Direccional (CRÍTICA)

| Dirección CR | Período a Analizar | Razón |
|--------------|-------------------|-------|
| **CR bajó** (mejora) | **SOLO** Período **ANTERIOR** | Buscar qué problema desapareció |
| **CR subió** (empeoramiento) | **SOLO** Período **ACTUAL** | Buscar qué problema apareció |

**⚠️ NUNCA analizar ambos períodos juntos.** Esto diluye los patrones y genera picos irrelevantes.

**Ejemplo incorrecto:**
```sql
-- ❌ NO hacer esto
WHERE DATE BETWEEN '2025-07-01' AND '2025-12-31'  -- 6 meses
```

**Ejemplo correcto (CR bajó → analizar P1):**
```sql
-- ✅ Solo el período anterior
WHERE DATE BETWEEN '2025-07-01' AND '2025-09-30'  -- Solo Q3
```

---

## Método de Detección (Statistical)

```
threshold = mean + (1.5 × std_deviation)
peak = incoming > threshold
```

**Sensitivity 1.5** = peaks moderados (recomendado para 90% de análisis)

---

## Query SQL

**⚠️ Importante:** `[FECHA_INICIO]` y `[FECHA_FIN]` deben corresponder a **UN SOLO período** según la regla direccional.

```sql
-- Peak detection para UN período específico (no ambos)
-- Si CR bajó → usar fechas de P1
-- Si CR subió → usar fechas de P2

WITH daily_incoming AS (
    SELECT
        DATE(INC.FIRST_OUTGOING_CASE_DATE) AS date,
        SUM(INC.INCOMING_PRODUCT_MIX) AS incoming
    FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
    WHERE INC.CDU = '[CDU]'
        AND INC.SIT_SITE_ID = '[SITE]'
        AND DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FECHA_INICIO_PERIODO]' AND '[FECHA_FIN_PERIODO]'
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
    GROUP BY date
),
stats AS (
    SELECT
        AVG(incoming) AS baseline_avg,
        STDDEV(incoming) AS baseline_std
    FROM daily_incoming
)
SELECT
    d.date,
    d.incoming,
    ROUND(s.baseline_avg, 1) AS baseline_avg,
    ROUND(s.baseline_avg + 1.5 * s.baseline_std, 1) AS threshold,
    ROUND((d.incoming - s.baseline_avg) / NULLIF(s.baseline_std, 0), 2) AS z_score,
    CASE 
        WHEN d.incoming > (s.baseline_avg + 1.5 * s.baseline_std) THEN 'PEAK'
        ELSE 'Normal'
    END AS is_peak
FROM daily_incoming d
CROSS JOIN stats s
WHERE d.incoming > (s.baseline_avg + 1.5 * s.baseline_std)  -- Solo mostrar peaks
ORDER BY d.incoming DESC
```

---

## Query Consolidada (Múltiples Elementos)

Cuando se analizan 2+ elementos priorizados en PASO 3, usar esta query en vez de ejecutar N queries individuales.

**⚠️ CRÍTICO:** El `WHERE` final **SOLO retorna filas PEAK**. No incluir CASE WHEN 'PEAK'/'Normal' — eso devolvería TODOS los días y genera output innecesariamente grande.

```sql
-- Peak detection consolidado — MÚLTIPLES elementos en 1 query
-- Reemplazar [DIMENSION] con el campo de la dimensión (CDU, PROCESO, etc.)
-- Si CR bajó → usar fechas de P1 / Si CR subió → usar fechas de P2

WITH daily_incoming AS (
    SELECT
        INC.[DIMENSION] AS elemento,
        DATE(INC.FIRST_OUTGOING_CASE_DATE) AS date,
        SUM(INC.INCOMING_PRODUCT_MIX) AS incoming
    FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
    WHERE INC.[DIMENSION] IN ('[ELEM_1]', '[ELEM_2]', '[ELEM_3]')
        AND INC.SIT_SITE_ID = '[SITE]'
        AND DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FECHA_INICIO]' AND '[FECHA_FIN]'
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
    GROUP BY elemento, date
),
stats AS (
    SELECT
        elemento,
        AVG(incoming) AS baseline_avg,
        STDDEV(incoming) AS baseline_std
    FROM daily_incoming
    GROUP BY elemento
)
SELECT
    d.elemento,
    d.date,
    d.incoming,
    ROUND(s.baseline_avg, 1) AS baseline_avg,
    ROUND(s.baseline_avg + 1.5 * s.baseline_std, 1) AS threshold,
    ROUND((d.incoming - s.baseline_avg) / NULLIF(s.baseline_std, 0), 2) AS z_score
FROM daily_incoming d
JOIN stats s ON d.elemento = s.elemento
WHERE d.incoming > (s.baseline_avg + 1.5 * s.baseline_std)  -- ⚠️ SOLO peaks
ORDER BY d.elemento, d.incoming DESC
```

**Diferencias vs query individual:**
| Aspecto | Individual | Consolidada |
|---------|-----------|-------------|
| Stats | `CROSS JOIN` (1 solo baseline) | `JOIN ON elemento` (baseline por elemento) |
| Elementos | `WHERE CDU = '[CDU]'` | `WHERE [DIMENSION] IN (...)` |
| SELECT | Sin columna elemento | Con columna `elemento` |
| Resultado | Peaks de 1 CDU | Peaks de todos los elementos |

**Si un elemento tiene 0 peaks** → no aparece en el resultado. Reportar como "Sin picos detectados" (no es error).

**Output esperado:** Típicamente 0-5 peaks por elemento × 3-5 elementos = 0-25 filas máximo. Si el output supera ~50 filas, algo está mal (probablemente falta el WHERE filter).

---

## Interpretación de Peak Impact

```
Peak Impact (%) = Incoming en peaks / Incoming total × 100
```

| Peak Impact | Interpretación (para narrativo) |
|-------------|----------------------------------|
| **> 50%** | Variación concentrada → **Incidente puntual** |
| **30-50%** | Variación moderada → **Evento temporal** |
| **< 30%** | Variación distribuida → **Problema sistémico** |

> ⚠️ Esta tabla es para **describir** el pico, NO para decidir la estrategia de muestreo. Si hay pico detectado → muestreo 70/30 SIEMPRE, independientemente del % de impact.

---

## Ejemplo de Uso

**Contexto**: CR bajó de 18.5 bps (Sep) a 15.2 bps (Oct) = mejora

**Acción**: Analizar **Septiembre** (período anterior)

**Resultado**:
- Peaks: 02-06/Sep (5 días consecutivos)
- Peak Impact: 72%
- **Conclusión**: Incidente puntual en Sep que se resolvió

---

## Best Practice

1. Detectar peaks
2. Calcular peak impact
3. **Muestrear conversaciones priorizando días pico** (para hipótesis de calidad)
4. Documentar método y sensitivity usados
