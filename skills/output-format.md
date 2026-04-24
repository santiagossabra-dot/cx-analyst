# Skill: Formato de Output y Estructura de Hallazgos

> Módulo invocado en PASO 7 de la FASE 1.5 (OUTPUT).
> Define cómo presentar tablas, hallazgos, comparaciones P1 vs P2 y conclusiones.

---

## Pirámide Invertida (5 Niveles)

| Nivel | Contenido | Tiempo de lectura |
|-------|-----------|-------------------|
| 1 | Resumen Ejecutivo (3 bullets) | 30 segundos |
| 2 | Métricas Consolidadas (tablas) | 2 minutos |
| 3 | Distribución por Dimensión + Hipótesis | 5 minutos |
| 4 | Muestreo Cualitativo (conversaciones reales) | 10 minutos |
| 5 | Hallazgos Confirmados con Datos | 15+ minutos |

---

## Tabla de Contact Rate

**Columnas obligatorias:**

| Columna | Descripción |
|---------|-------------|
| Período | P1 / P2 |
| Incoming | Con PRODUCT_MIX |
| Driver | Valor del driver |
| CR (bps) | (Incoming / Driver) × 10,000 |
| Δ CR | Variación absoluta en bps |
| Δ % | Variación porcentual |

**Columna "Días" (condicional):**

| Tipo de CR usado | Mostrar columna "Días" | Nota adicional |
|------------------|------------------------|----------------|
| CR Total (meses completos) | ❌ NO — es ruido visual | — |
| CR Diario (normalizado) | ✅ SÍ — es relevante para entender normalización | — |
| CR Mensualizado (P2 proyectado) | ✅ SÍ — mostrar días transcurridos / días totales | Agregar nota bajo la tabla: "Driver P2 = Driver P1. Incoming P2 proyectado de X a Y días." |

---

## Tabla de Distribución por Dimensión

**Título:** `Distribución por [Dimensión]` (CDU / Proceso / Source ID / Subproducto)

**Columnas obligatorias:**

| Columna | Descripción |
|---------|-------------|
| Elemento | Nombre del CDU / Proceso / etc. |
| Inc P1 | Incoming período anterior |
| Inc P2 | Incoming período actual |
| Δ Inc | Variación absoluta |
| CR P1 (bps) | CR del elemento en P1 |
| CR P2 (bps) | CR del elemento en P2 |
| Δ CR (bps) | Variación de CR |
| % Contrib | Contribución a la variación total |

**❌ NUNCA omitir CR por elemento.**

**Fórmula CR por elemento:**
```
CR_elemento (bps) = (Incoming elemento / Driver producto) × 10,000
```

**Regla de visualización (umbral 5%):**
```
Si (Inc elemento / Inc Total) en P1 > 5% OR en P2 > 5% → mostrar individual
Si en AMBOS períodos < 5% → agrupar en "Otros"
```

**Estructura de filas según cantidad de elementos:**

| Cantidad | Estructura |
|----------|------------|
| < 5 elementos | Solo elementos individuales + **Total** |
| ≥ 5 elementos | Elementos + **Subtotal (80%)** + Otros + **Total** |

La tabla **SIEMPRE** debe sumar 100%.

**⚠️ Nota automática obligatoria** si hay elementos en direcciones opuestas:
```
> Nota: La contribución % puede sumar >100% porque hay elementos
> con variaciones en direcciones opuestas que se compensan parcialmente.
```

---

## Estructura Obligatoria de Hallazgos

Cada elemento muestreado **DEBE** tener esta estructura completa:

```markdown
### N. [Nombre del CDU/Elemento] (XX% contribución)
- **Variación**: +/- X casos (+/- Y%)
- **Muestreo**: N conversaciones (principal) + 30 (contexto)
- **Sentimiento**: X% Satisfacción, Y% Frustración, Z% Insatisfacción

**Causa raíz y variación**:
- **Qué contactan**: [Descripción de patrones dominantes basada en el muestreo]
- **Por qué varió**: [Explicación cruzando patrones + peaks + BPS — 1-2 oraciones]

**Patrones P1 vs P2**:
⚠️ Formato obligatorio por celda: `~0.XX bps (~X%)` — bps primero, % entre paréntesis. NUNCA solo porcentaje.
⚠️ Columnas SIEMPRE cronológicas (P1, P2). Status SIEMPRE desde perspectiva de P2.

| Patrón | P1 | P2 | Status |
|--------|----|----|--------|
| [Patrón 1] | ~0.XX bps (~X%) | ~0.XX bps (~Y%) | [Status] |
| [Patrón 2] | ~0.XX bps (~X%) | ~0.XX bps (~Y%) | [Status] |

BPS por patrón ≈ (% frecuencia en muestreo) × CR del elemento (bps)

**Citas representativas** (mínimo 2-3):
> *"[Cita textual del usuario]"* — [Contexto breve]

**Solution Name más frecuente**: "[Valor de SOLUTION_NAME]"
```

---

## Cálculo de BPS por Patrón

```
BPS patrón por período:
  BPS_P1 ≈ (freq% del patrón en P1) × CR_elemento_P1 (bps)
  BPS_P2 ≈ (freq% del patrón en P2) × CR_elemento_P2 (bps)

Donde: CR_elemento_PX = (Incoming_PX / Driver_PX) × 10,000

Ejemplo: Patrón "Rechazo GBM" — freq ~40% en ambos períodos
  CR_elem_P1 = 0.30 bps | CR_elem_P2 = 0.20 bps
  BPS_P1 ≈ 0.40 × 0.30 = ~0.12 bps
  BPS_P2 ≈ 0.40 × 0.20 = ~0.08 bps
  → 0.08/0.12 = 0.67 → diff 33% > 30% → Status: Reducido
  (Por frecuencia sería "Estable" — pero el impacto real en BPS bajó)
```

> ⚠️ Los BPS por patrón son **aproximados** y **no deben sumarse** — un caso puede pertenecer a más de un patrón. Usar como referencia de magnitud individual.
> ⚠️ El status se calcula comparando **BPS** entre períodos, no frecuencia. Un patrón puede mantener la misma frecuencia relativa pero cambiar de status si el CR del elemento varió.

---

## Status de Patrones (SIEMPRE desde perspectiva del ÚLTIMO período)

⚠️ **Status es SIEMPRE P2 relativo a P1**, independientemente de cuál sea el período "principal" de muestreo.

| Status | Criterio (BPS P2 vs BPS P1) | Color en HTML |
|--------|------------------------------|---------------|
| **Nuevo** | BPS_P1 = 0, aparece en P2 | Rojo |
| **Amplificado** | BPS_P2 > BPS_P1 × 1.5 (+50%+) | Amarillo |
| **Estable** | Diferencia BPS < 30% | Verde |
| **Reducido** | BPS_P2 < BPS_P1 × 0.5 (-50%+) | Azul |

> Si diferencia entre 30-50% → clasificar como Reducido/Amplificado (errar hacia el cambio, no hacia la estabilidad).

---

## Hallazgo SIN Muestreo (Hipótesis)

```markdown
### N. [CDU] (XX% contribución)
⚠️ **Hipótesis** (sin muestreo): [Descripción basada en nombre/contexto]
- Variación: +/- X casos
- Pendiente: Muestreo cualitativo para confirmar causa raíz
```

---

## Presentación de Variaciones

Siempre BPS primero, porcentaje después:

| ❌ Incorrecto | ✅ Correcto |
|---------------|-------------|
| CR empeoró +33% | CR empeoró **+0.02 bps** (↑33%) |

---

## Restricciones de Output

**Secciones PROHIBIDAS:**
- ❌ "Recomendaciones"
- ❌ "Oportunidades identificadas"
- ❌ "Próximos pasos"
- ❌ "Acciones sugeridas"
- ❌ Asignación de owners/responsables

**El análisis termina con "Conclusiones"** — tabla comparativa de hallazgos — no con sugerencias de acción.

---

## Tabla de Conclusiones (cierre del análisis)

```markdown
## Conclusiones

| Elemento | Δ Inc | % Contrib | Causa raíz | Por qué varió | Status vs P1 |
|----------|-------|-----------|------------|---------------|--------------|
| [CDU A]  | +X    | XX%       | [Causa]    | [Síntesis 1 frase] | Nuevo / Amplificado / Estable |
| [CDU B]  | +X    | XX%       | [Causa]    | [Síntesis 1 frase] | Estable |
```

---

## Campos de Solution (no confundir)

| Tabla | Campo | Uso |
|-------|-------|-----|
| `BT_CX_CONTACTS` | `SOLUTION_NAME` | Análisis por dimensión Solution (drill-down) |
| `BT_CX_STUDIO_SAMPLE` | `FIRST_SOLUTION` | Muestreo cualitativo |

**⚠️ En muestreo usar `FIRST_SOLUTION`. En drill-down usar `SOLUTION_NAME`. Son distintos.**

---

## Validez de Hallazgos

**Lo que hace INVÁLIDO un hallazgo:**
- ❌ "Demoras en tiempos de procesamiento" (sin citas ni frecuencias)
- ❌ "Problemas técnicos" (demasiado genérico)
- ❌ Hallazgo sin comparación P1 vs P2 (falta contexto temporal)

**Lo que hace VÁLIDO un hallazgo:**
- ✅ "40% transferencias no visibles en movimientos, 25% cuentas bloqueadas"
- ✅ Cita: *"Hice dos transferencias y no tengo comprobante"*
- ✅ Solution Name: "General Bugs — Esperando resolución del caso/error"
- ✅ Comparación: "Patrón X: P1 ~0.07 bps (~10%) → P2 ~0.16 bps (~35%) (Amplificado)"
