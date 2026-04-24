# Análisis Multi-Site - Referencia

**Propósito**: Definir la estructura de output para análisis de CR con múltiples sites.

**Última actualización**: Enero 2026

---

## Cross-site: OPCIONAL

El análisis cross-site es **opcional**. Se incluye solo si el usuario lo solicita.

**Pregunta obligatoria antes de confirmar:**
```
¿Querés incluir métricas cross-site?

a) Sí - Analiza TODOS los sites con incoming del producto para dar contexto regional
   ⚠️ Nota: Requiere consultar un volumen significativo de datos adicionales.
   El tiempo de ejecución puede extenderse algunos minutos.

b) No - Solo analizar los sites seleccionados (más rápido)
```

---

## Estructura de output

```
┌─────────────────────────────────────────────────────────────┐
│ 1. MÉTRICAS CROSS-SITE (solo si usuario eligió "Sí")        │
│    → Incluye TODOS los sites con incoming del producto      │
│    → CR consolidado global                                  │
│    → Contribución por site al Δ global                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. ANÁLISIS POR SITE (SIEMPRE)                              │
│    → Solo los sites SELECCIONADOS por el usuario            │
│    → Un segmento separado por cada site                     │
│    → Métricas Maxwell + Distribución + Hallazgos            │
└─────────────────────────────────────────────────────────────┘
```

---

## Paso 0: Query previa (OBLIGATORIA)

Antes de ejecutar el análisis, detectar TODOS los sites con incoming del producto:

```sql
-- Detectar sites con incoming del producto en el período
SELECT 
    SIT_SITE_ID,
    SUM(INC.INCOMING_PRODUCT_MIX) as incoming
FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
WHERE INC.MP_PRODUCT_DETAIL_WITH_MIX = '[PRODUCTO]'
    AND DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '[FECHA_INI]' AND '[FECHA_FIN]'
    AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
    AND CAST(INC.FLAG_AUTO AS INT64) = 0
    AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
GROUP BY SIT_SITE_ID
HAVING incoming > 0
ORDER BY incoming DESC
```

Esta query retorna TODOS los sites que tienen incoming. Usar para:
1. Calcular métricas cross-site (todos los sites)
2. Calcular contribución por site al delta global

---

## Bloque 1: Métricas Cross-Site (OPCIONAL)

**Se incluye solo si el usuario eligió "Sí"** en la pregunta de cross-site. Da contexto del peso relativo del site seleccionado vs el total del producto.

### Qué incluir

| Componente | Descripción |
|------------|-------------|
| **CR Global** | CR calculado con incoming y driver de TODOS los sites con incoming |
| **Tabla por site** | Inc P1, Inc P2, Δ Inc, **Driver**, **CR P1**, **CR P2**, **Δ CR** para CADA site |
| **Contribución** | % que cada site aporta al Δ Incoming global |

### ¿Por qué incluir CR y no solo Incoming?

Un site puede tener mucho incoming pero mucho driver (CR bajo), o poco incoming pero poco driver (CR alto). **El CR da la perspectiva real del impacto.**

Ejemplo:
- Site A: 1,000 incoming, 50M driver → CR = 0.02 bps (bajo)
- Site B: 100 incoming, 1M driver → CR = 0.10 bps (alto)

Sin el CR, parecería que Site A es el problema. Con el CR, se ve que Site B tiene 5x más contactabilidad.

### Ejemplo de tabla

```
| Site | Inc P1 | Inc P2 | Δ Inc | Driver P2 | CR P1 | CR P2 | Δ CR | % Contrib |
|------|--------|--------|-------|-----------|-------|-------|------|-----------|
| MLA  | 1,024  | 614    | -410  | 21.6M     | 0.47  | 0.28  | -0.19| 68%       |
| MLB  | 512    | 729    | +217  | 18.9M     | 0.27  | 0.39  | +0.12| 36%       |
| MLM  | 150    | 180    | +30   | 5.2M      | 0.29  | 0.35  | +0.06| 5%        |
| MLC  | 80     | 95     | +15   | 2.1M      | 0.38  | 0.45  | +0.07| 2%        |
|**Total**|1,766| 1,618  | -148  | 47.8M     | 0.37  | 0.34  | -0.03| 100%      |
```

**Nota:** Esta tabla incluye TODOS los sites con incoming, no solo los seleccionados.

---

## Bloque 2: Análisis por Site

### Estructura de cada segmento

Para **cada site SELECCIONADO** por el usuario, crear un segmento separado:

```markdown
---

## Análisis: [SITE]

### Métricas Maxwell

| Período | Conversaciones | Deflection | CSAT (n) | Promotores |
|---------|----------------|------------|----------|------------|
| P1      | X              | X%         | X.XX (n) | X%         |
| P2      | X              | X%         | X.XX (n) | X%         |

### Distribución por [Dimensión]

| Elemento | Inc P1 | Inc P2 | Δ Inc | CR P1 | CR P2 | Δ CR | % Contrib |
|----------|--------|--------|-------|-------|-------|------|-----------|
| CDU A    | ...    | ...    | ...   | ...   | ...   | ...  | XX%       |
| CDU B    | ...    | ...    | ...   | ...   | ...   | ...  | XX%       |
| Otros    | ...    | ...    | ...   | -     | -     | -    | XX%       |

**Elementos priorizados (regla 80%)**: CDU A, CDU B

### Hallazgos Clave

#### 1. CDU A (XX% contribución sobre [SITE])
[Hallazgo completo con evidencia...]

#### 2. CDU B (XX% contribución sobre [SITE])
[Hallazgo completo con evidencia...]

---
```

### Reglas críticas por site

| Regla | Cómo aplicar |
|-------|--------------|
| **Regla 80%** | Calcular sobre el incoming DEL SITE, no del global |
| **% Contribución en hallazgos** | Sobre el incoming DEL SITE, no del global |
| **Peak Detection** | Por cada elemento priorizado DEL SITE |
| **Muestreo** | Conversaciones DEL SITE específico |
| **Checklist FASE 3.9** | Ejecutar para CADA site (checklist embebido en CLAUDE.md, FASE 1.5 PASO 6) |

---

## Cálculo de métricas

### Driver consolidado

| Tipo | Cómo consolidar |
|------|-----------------|
| **Flow** (transacciones) | Sumar drivers de todos los sites |
| **Stock** (usuarios) | Sumar drivers de todos los sites* |

*Asumiendo usuarios únicos por site (no hay overlap entre MLA y MLB)

### CR Global

```
CR_global = (Σ Incoming_todos_sites / Σ Driver_todos_sites) × 10,000
```

### Contribución por site

```
% Contrib_site = |Δ Incoming_site| / |Δ Incoming_global| × 100
```

---

## Diferencia clave: Global vs Site

| Aspecto | Global (Bloque 1) | Por Site (Bloque 2) |
|---------|-------------------|---------------------|
| Sites incluidos | TODOS con incoming | Solo los SELECCIONADOS |
| Regla 80% | NO aplica | Sí, sobre incoming del site |
| Peak Detection | NO aplica | Sí, por elemento priorizado |
| Muestreo | NO aplica | Sí, conversaciones del site |
| Hallazgos | NO | Sí, con evidencia cualitativa |
| Métricas Maxwell | NO | Sí, por site |

---

## Errores comunes

| Error | Consecuencia | Cómo evitarlo |
|-------|--------------|---------------|
| Calcular regla 80% sobre global | CDU irrelevante en un site aparece como top | Regla 80% SIEMPRE sobre el site |
| Contribución en hallazgos sobre global | % no refleja impacto real en el site | Contribución SIEMPRE sobre incoming del site |
| Omitir sites no seleccionados en cross-site | Vista incompleta del producto | Query previa detecta TODOS los sites |
| Peak detection consolidado | Pico de un site se diluye | Peak detection SIEMPRE por site |

---

## Checklist pre-entrega

Para CADA site seleccionado:
- [ ] ¿Se incluyeron métricas Maxwell?
- [ ] ¿Se calculó la distribución con regla 80% sobre el site?
- [ ] ¿Se ejecutó peak detection por elemento priorizado?
- [ ] ¿Se muestrearon conversaciones del site específico?
- [ ] ¿Cada hallazgo tiene contribución % sobre el site?
- [ ] ¿Cada hallazgo tiene citas textuales del site?

Si el usuario eligió cross-site = Sí:
- [ ] ¿Se incluyeron TODOS los sites con incoming?
- [ ] ¿Se calculó contribución por site al delta global?
- [ ] ¿La tabla cross-site incluye CR (no solo incoming)?
