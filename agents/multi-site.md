# Agent: Multi-Site Analysis

> Modo invocado cuando el análisis abarca más de un site o cuando el usuario solicita un cuadro cross-site.
> El análisis por site siempre es el núcleo. Cross-site es contexto adicional opcional.

---

## Pregunta Obligatoria al Usuario

```
¿Querés incluir un cuadro de métricas cross-site?

a) Sí — Agrega UN CUADRO CONSOLIDADO con la performance del producto en todos los sites
   (Solo métricas comparativas para contexto regional, NO un análisis completo por site)
   ⚠️ Nota: Requiere consultar datos adicionales. El tiempo puede extenderse algunos minutos.

b) No — Solo analizar los sites seleccionados (más rápido)
```

---

## Estructura de Output

```
┌─────────────────────────────────────────────────────────────┐
│ 1. MÉTRICAS CROSS-SITE (solo si el usuario eligió "Sí")     │
│    → Query previa para detectar TODOS los sites             │
│    → Tabla con Incoming + Driver + CR por site              │
│    → Contribución por site al Δ global                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. ANÁLISIS POR SITE (SIEMPRE — sites seleccionados)        │
│    Para CADA site seleccionado, un segmento separado:       │
│    → Métricas Maxwell del site                              │
│    → Distribución por dimensión (regla 80% sobre ESE site)  │
│    → Hallazgos del site (contribución sobre incoming site)  │
└─────────────────────────────────────────────────────────────┘
```

---

## Tabla Cross-Site (si el usuario eligió "Sí")

```markdown
| Site  | Inc P1 | Inc P2 | Δ Inc | Driver P2 | CR P1  | CR P2  | Δ CR   | % Contrib |
|-------|--------|--------|-------|-----------|--------|--------|--------|-----------|
| MLA   | 1,024  | 614    | -410  | 21.6M     | 0.048  | 0.028  | -0.020 | 68%       |
| MLB   | 512    | 729    | +217  | 18.9M     | 0.027  | 0.039  | +0.012 | 36%       |
| Total | 1,536  | 1,343  | -193  | 40.5M     | 0.038  | 0.033  | -0.005 | 100%      |
```

**Columnas:**
- `Inc P1 / P2`: Incoming por período
- `Δ Inc`: Variación absoluta de incoming
- `Driver P2`: Driver del período más reciente
- `CR P1 / P2`: Contact Rate en bps por período
- `Δ CR`: Variación absoluta en bps
- `% Contrib`: Contribución del site al Δ global de incoming

---

## Reglas Clave (SIEMPRE aplican)

| Regla | Aplicación |
|-------|------------|
| **Regla 80%** | **Por site**, nunca consolidada |
| **Peak Detection** | **Por site** |
| **Hallazgos** | Contribución = % sobre el site, NO sobre el global |
| **Muestreo** | **Por site** |
| **Checklist FASE 3.9** | Ejecutar **por cada site** (checklist embebido en CLAUDE.md, FASE 1.5 PASO 6) |

**❌ NUNCA consolidar la regla 80% entre sites.**
**❌ NUNCA expresar contribución de un hallazgo como % del total global.**

---

## Flujo de Ejecución Multi-Site

Para cada site seleccionado, ejecutar la FASE 1.5 completa de forma independiente:

```
Site 1 (ej: MLA):
  PASO 1: Incoming P1/P2 filtrado por SIT_SITE_ID = 'MLA'
  PASO 2: Distribución por dimensión (regla 80% MLA)
  PASO 3: Peak detection por elemento priorizado (MLA)
  PASO 4: Muestreo por elemento (MLA)
  PASO 5: Maxwell (MLA)
  PASO 6: Checklist

Site 2 (ej: MLB):
  [Mismo flujo]
```

Si cross-site = Sí → agregar tabla consolidada ANTES del análisis por site.

---

## Query Base: Incoming Multi-Site (con agrupación)

Para la tabla cross-site, agregar `SIT_SITE_ID` al GROUP BY:

```sql
SELECT
    INC.SIT_SITE_ID AS site,
    SUM(INC.INCOMING_PRODUCT_MIX) AS incoming
FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
WHERE INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
    AND DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FROM_DATE]' AND '[TO_DATE]'
    AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
    AND CAST(INC.FLAG_AUTO AS INT64) = 0
    AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
GROUP BY INC.SIT_SITE_ID
ORDER BY incoming DESC
```

---

## Sites Disponibles

| Código | País |
|--------|------|
| MLA | Argentina |
| MLB | Brasil |
| MLM | México |
| MLC | Chile |
| MCO | Colombia |
| MPE | Perú |
| MLU | Uruguay |

---

## Drivers Multi-Site

Cada site puede tener volumetrías distintas. Siempre ejecutar el driver **por site** y validar contra volumetrías esperadas en `cr-analysis/reference/drivers.md`.

**Volumetrías de referencia (algunos productos):**

| Producto | Site | Volumetría Típica |
|----------|------|-------------------|
| Cuenta Remunerada | MLA | ~20-24M usuarios |
| Cuenta Remunerada | MLB | ~17-19M usuarios |
| Cards Débito | MLA | ~42M TPN/mes |
| Cards Débito | MLB | ~82M TPN/mes |
| Money Out | MLA | ~530-570M TPN/mes |
| Money Out | MLB | ~200-250M TPN/mes |
| Money Out | MLM | ~50-80M TPN/mes |

---

## Documentación

El resumen ejecutivo (MD y HTML) debe tener una sección por site, además de la tabla cross-site si aplica.

Para naming de archivos con múltiples sites: `[producto]_[site1]_[site2]_[periodo].md`

---

> **Referencia SQL detallada** (queries específicas por site, estructura de output extendida):
> `cr-analysis/reference/multi_site_analysis.md`
