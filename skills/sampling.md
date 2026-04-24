# Skill: Muestreo Cualitativo

> Módulo invocado en PASO 4 de la FASE 1.5.
> Objetivo: obtener evidencia cualitativa (citas, patrones, sentimiento) para cada elemento priorizado.

> **⚠️ Delegación:** El **parent** lee este archivo para construir las queries .sql de sampling (PASO 4.2). El sub-agente (`cr-analysis/agents/sampling-agent.md`) solo ejecuta los .sql pre-construidos y procesa resultados — NO construye queries ni lee este archivo.

---

## Regla Crítica: Muestreo = Hallazgos (bidireccional)

| Situación | Acción |
|-----------|--------|
| Elemento muestreado | **OBLIGATORIO** incluir en Hallazgos Clave con evidencia |
| Elemento en Hallazgos Clave | **OBLIGATORIO** tener muestreo previo |
| Elemento sin muestreo | Marcar como "⚠️ Hipótesis" — sin citas ni patrones |

---

## Secuencia Obligatoria

1. Ejecutar **peak detection ANTES** del muestreo (ver `cr-analysis/reference/peak_detection.md`)
2. Determinar la **dirección del CR** (subió o bajó)
3. Identificar elementos priorizados en ESA dirección (regla 80%)
4. Ejecutar muestreo **período principal** (ponderado por picos si los hay)
5. Ejecutar muestreo **período contexto** (30 fijo, uniforme)
6. **NO muestrear** elementos en dirección opuesta al cambio general

---

## Tamaño de Muestra

```
Muestra = 10% del incoming del elemento
Mínimo:  30 conversaciones
Máximo: 150 conversaciones
```

| Incoming elemento | 10% | Muestra final |
|-------------------|-----|---------------|
| 100 | 10 | **30** (mín) |
| 500 | 50 | 50 |
| 1,500+ | 150+ | **150** (máx) |

---

## Dos Sets Obligatorios

| Set | Período | Estrategia | LIMIT |
|-----|---------|------------|-------|
| **Set 1: Principal** | Según dirección CR | Ponderado 70/30 si hay pico, uniforme si no hay pico | 30-150 |
| **Set 2: Contexto** | El OTRO período | Uniforme siempre | 30 fijo por elemento |

**⚠️ AMBOS SETS SON OBLIGATORIOS** — sin el Set 2 no hay baseline para comparar patrones.
**⚠️ Regla de estrategia es BINARIA**: ¿Hay pico detectado? → 70/30. ¿No hay pico? → uniforme. El % de Peak Impact NO cambia la estrategia (solo describe el tipo de pico para el narrativo).

### Dirección del muestreo:

| Dirección CR | Período PRINCIPAL | Período CONTEXTO |
|--------------|-------------------|------------------|
| CR subió (empeoró) | **P2** | P1 (30 conv, uniforme) |
| CR bajó (mejoró) | **P1** | P2 (30 conv, uniforme) |

---

## Query: Muestreo Ponderado 70/30 (con pico)

```sql
-- ⚠️ Si Segmento ≠ Todos → agregar filtro segmentación (ver segmentation.md). Online Payments usa PROCESS_ID, no JOIN.
-- Muestra del día pico (70%)
WITH muestra_pico AS (
    SELECT
        S.SUMMARY_CX_STUDIO,
        S.FIRST_TITLE,
        S.FIRST_SOLUTION,
        S.SENTIMENT_CODE,
        DATE(INC.FIRST_OUTGOING_CASE_DATE) AS fecha
    FROM `meli-bi-data.WHOWNER.BT_CX_STUDIO_SAMPLE` S
    INNER JOIN `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC ON S.CAS_CASE_ID = INC.CAS_CASE_ID
    WHERE DATE(INC.FIRST_OUTGOING_CASE_DATE) = '[DIA_PICO]'
        AND INC.SIT_SITE_ID = '[SITE]'
        AND INC.CDU = '[CDU]'
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
    ORDER BY RAND() LIMIT 70
),
-- Muestra del resto del período (30%)
muestra_resto AS (
    SELECT
        S.SUMMARY_CX_STUDIO,
        S.FIRST_TITLE,
        S.FIRST_SOLUTION,
        S.SENTIMENT_CODE,
        DATE(INC.FIRST_OUTGOING_CASE_DATE) AS fecha
    FROM `meli-bi-data.WHOWNER.BT_CX_STUDIO_SAMPLE` S
    INNER JOIN `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC ON S.CAS_CASE_ID = INC.CAS_CASE_ID
    WHERE DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FECHA_INICIO]' AND '[FECHA_FIN]'
        AND DATE(INC.FIRST_OUTGOING_CASE_DATE) != '[DIA_PICO]'
        AND INC.SIT_SITE_ID = '[SITE]'
        AND INC.CDU = '[CDU]'
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
    ORDER BY RAND() LIMIT 30
)
SELECT * FROM muestra_pico UNION ALL SELECT * FROM muestra_resto
```

---

## Query: Muestreo Uniforme (sin pico / contexto)

```sql
-- Muestreo de contexto — período CONTRARIO al principal
-- 30 conversaciones por CDU, distribución uniforme
-- ⚠️ Si Segmento ≠ Todos → agregar filtro segmentación (ver segmentation.md). Online Payments usa PROCESS_ID, no JOIN.
SELECT
    '[CDU]' AS cdu,
    'contexto' AS tipo_muestra,
    S.SUMMARY_CX_STUDIO,
    S.FIRST_TITLE,
    S.FIRST_SOLUTION,
    S.SENTIMENT_CODE,
    DATE(INC.FIRST_OUTGOING_CASE_DATE) AS fecha
FROM `meli-bi-data.WHOWNER.BT_CX_STUDIO_SAMPLE` S
INNER JOIN `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC ON S.CAS_CASE_ID = INC.CAS_CASE_ID
WHERE DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FECHA_INICIO_CONTEXTO]' AND '[FECHA_FIN_CONTEXTO]'
    AND INC.SIT_SITE_ID = '[SITE]'
    AND INC.CDU = '[CDU]'
    AND INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
    AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
    AND CAST(INC.FLAG_AUTO AS INT64) = 0
    AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
ORDER BY RAND() LIMIT 30
```

---

## Consolidación de Queries (Optimización)

Cuando hay múltiples elementos priorizados, agrupar con CTEs + UNION ALL para reducir ejecuciones:

```sql
-- Ejemplo: 4 CDUs, Set 1 (Principal) en 1 query
-- Usar CTEs por CDU y UNION ALL al final
-- Cada CDU mantiene su propio LIMIT y lógica de pico
```

Ver ejemplo de consolidación en `cr-analysis/reference/queries_para_optimizar.md`.

---

## Tablas y Campos Clave

### `BT_CX_STUDIO_SAMPLE`
| Campo | Uso |
|-------|-----|
| `SUMMARY_CX_STUDIO` | Resumen de IA de la conversación |
| `FIRST_TITLE` | Título corto del caso |
| `FIRST_SOLUTION` | Solución aplicada |
| `SENTIMENT_CODE` | Sentimiento: 2=Satisfacción, 5=Insatisfacción, 6=Frustración |
| `RESOLUTION_CODE` | Código de resolución |

### `BT_CX_CONTACTS_WITH_MIX`
| Campo | Uso |
|-------|-----|
| `FIRST_OUTGOING_CASE_DATE` | Fecha del caso |
| `SIT_SITE_ID` | Site (MLA, MLB, etc.) |
| `CDU` | CDU del caso |
| `SOURCE_ID` | Canal de entrada |

### Join crítico:
```sql
FROM `meli-bi-data.WHOWNER.BT_CX_STUDIO_SAMPLE` S
INNER JOIN `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
    ON S.CAS_CASE_ID = INC.CAS_CASE_ID
```

---

## Protocolo: CDU sin datos en BT_CX_STUDIO_SAMPLE

Si un CDU priorizado no tiene conversaciones:

1. Intentar con matching exacto: `WHERE INC.CDU = 'Nombre del CDU'`
2. Si retorna 0 → reintentar con LIKE truncando antes del carácter problemático:
   ```sql
   WHERE INC.CDU LIKE '%Problemas con mi inversi%'
   ```
3. Si sigue en 0 → reportar explícitamente en el hallazgo:

```markdown
### N. [CDU] (XX% contribución)
- **Muestreo**: ⚠️ Sin datos disponibles en `BT_CX_STUDIO_SAMPLE`
- **Hipótesis** (pendiente validación): [Descripción basada en nombre del CDU]
- **Acción requerida**: Investigar cobertura de muestreo para este CDU
```

---

## Output Esperado del Muestreo

- Causa raíz identificada con frecuencia (ej: "47/50 = feriado bancario")
- Distribución por Source ID (si relevante)
- Sentimiento post-atención (% por código)
- Citas textuales representativas (mínimo 2-3 por patrón)
- `FIRST_SOLUTION` más frecuente

> Para el formato completo de hallazgos → ver `cr-analysis/skills/output-format.md`
