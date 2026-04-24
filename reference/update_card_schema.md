# Update Card Schema — Update CX Fintech

Este archivo define el formato del card que genera el skill `update-section` y consume el skill `update-consolidate`.
Es el contrato entre los dos skills — no modificar la estructura sin actualizar ambos.

---

## Naming

```
[producto]_[sites]_[periodo]_update_card.md
```

Normalización: lowercase, sin acentos, espacios → guiones bajos, sites separados por guión.

**Ejemplos:**
- `cuenta_remunerada_mla-mlb_mar_2026_update_card.md`
- `fondos_inversion_mlb_mar_2026_update_card.md`
- `dolar_mla_mar_2026_update_card.md`
- `cards_debito_mla-mlb-mlm_feb_vs_mar_2026_update_card.md`

**Ubicación:** `cr-analysis/analyses/active/`

---

## Campos Obligatorios vs Opcionales

| Sección | Obligatorio |
|---------|-------------|
| METADATA completo | ✅ |
| CR por site (tabla) | ✅ |
| SERIE HISTÓRICA | ✅ |
| HEADLINE | ✅ |
| Al menos 1 FINDING | ✅ |
| DISTRIBUCIÓN (resumen) | ✅ |
| NPS CS | ❌ (puede ser "N/D") |
| CSAT | ❌ (puede ser "N/D") |
| DEEP DIVE | ❌ solo si se ejecutó |
| CONTENIDO VISUAL | ❌ solo si el analista aportó |
| ACCIONES | ❌ manual, solo si aplica |

---

## Formato Completo del Archivo

```
---
producto: [nombre del producto o subproducto exacto]
agrupacion: [Cuentas Digitales / Cards / Inversiones / otra]
sites: [MLA / MLA, MLB / MLB, MLM / etc. — separados por coma]
periodo_p1: [ej: Feb 2026]
periodo_p2: [ej: Mar 2026]
dimension_analizada: [CDU / Proceso / Source ID / Subproducto / Solution]
segmento: [Todos / Buyers / Sellers / etc.]
fecha_generacion: [YYYY-MM-DD]
subheadline_mlb: [1 frase conclusión para MLB — ej: "CR sube por incidente de inestabilidad el 9-Abr"]
subheadline_mla: [1 frase conclusión para MLA — ej: "CR estable, sin drivers relevantes"]
# subheadline_[site]: agregar uno por cada site del análisis. Omitir si el site es irrelevante (|Δ CR| < 0.02 bps).
---

## MÉTRICAS

### CR por Site

| Site | Driver P1 | Driver P2 | Inc P1 | Inc P2 | CR P1 (bps) | CR P2 (bps) | Δ CR (bps) |
|------|-----------|-----------|--------|--------|-------------|-------------|------------|
| MLA  | X,XXX,XXX | X,XXX,XXX | X,XXX  | X,XXX  | X.XX        | X.XX        | +X.XX      |
| MLB  | X,XXX,XXX | X,XXX,XXX | X,XXX  | X,XXX  | X.XX        | X.XX        | -X.XX      |

> CR (bps) = (Incoming / Driver) × 10,000

### SERIE HISTÓRICA — CR por [Dimensión] (bps)

| Elemento | [H3 label] | [H2 label] | [H1 label] | [P1 label] | [P2 label] |
|----------|-----------|-----------|-----------|-----------|-----------|
| [Elem 1] | X.XX      | X.XX      | X.XX      | X.XX      | X.XX      |
| [Elem 2] | X.XX      | X.XX      | X.XX      | X.XX      | X.XX      |
| TOTAL    | X.XX      | X.XX      | X.XX      | X.XX      | X.XX      |

> **Reglas:**
> - Labels de columna: usar formato corto según granularidad — "Sem1-Mar" (semanal), "1Q-Mar" (quincenal), "Mar'26" (mensual), "Q1'26" (trimestral)
> - Ordenar por |P2 − P1| DESC; TOTAL siempre al final
> - Mostrar TODOS los elementos de la dimensión (no solo los del 80%) — máx. 20 filas
> - Valores con 2 decimales en bps
> - Solo dato numérico — ninguna explicación en esta tabla. El análisis cualitativo está en FINDINGS.
> - Driver usado: [nombre del driver]. Si todos los períodos caen en el mismo mes → mismo driver para todos.

### NPS CS

| Site | P1 | P2 | Δ (pp) | n P1 | n P2 |
|------|----|----|--------|------|------|
| MLA  | XX | XX | +/-X   | XXX  | XXX  |
| MLB  | XX | XX | +/-X   | XXX  | XXX  |

> Fuente: DM_CX_NPS_CS_WITH_MIX | Escala -100 a +100 | PASO 5b del skill
> NPS CS = (PROMOTERS - DETRACTORS) / SURVEYS × 100 — NO es % Promotores de Maxwell.
> Incluir siempre el n (total_surveys) por site/período para indicar el nivel de confianza estadística.
> Si retorna 0 encuestas → poner "N/D". Si n < 50 → agregar ⚠️ junto al valor.

### CSAT

| Site | P1 (%) | P2 (%) | Δ (pp) |
|------|--------|--------|--------|
| MLA  | XX.X   | XX.X   | +/-X.X |

> Si no hay datos Maxwell: poner "N/D".

---

## HEADLINE

[Una oración. Incluye: qué pasó con el CR (subió/bajó + bps) + site principal + causa raíz dominante.
Ejemplo: "CR sube +0.08 bps en MLB por incremento en consultas de informe de rendimientos, impulsado por errores en la descarga del informe en marzo."]

---

## DISTRIBUCIÓN POR [DIMENSIÓN] — Elementos Priorizados

Elementos que explican ≥80% del cambio:

| Elemento | Site | Inc P1 | Inc P2 | Δ Inc | CR P1 (bps) | CR P2 (bps) | Δ CR (bps) | % Contrib |
|----------|------|--------|--------|-------|-------------|-------------|------------|-----------|
| [Elem 1] | MLA  | X,XXX  | X,XXX  | +XXX  | X.XX        | X.XX        | +X.XX      | XX%       |
| [Elem 2] | MLB  | X,XXX  | X,XXX  | +XXX  | X.XX        | X.XX        | +X.XX      | XX%       |

---

## FINDINGS

### Finding 1: [Nombre del elemento] — [Site]
- **Impacto**: +/-X.XX bps (XX% del Δ CR del site)
- **Causa raíz**: [insight sobre la fricción — qué le pasa al usuario y por qué varió. Sin conteos de conversaciones, sin "período principal/contexto".]
- **Cita representativa**: "[texto copiado literalmente del SUMMARY_CX_STUDIO]"

### Finding 2: [Nombre del elemento] — [Site]
- **Impacto**: +/-X.XX bps (XX% del Δ CR del site)
- **Causa raíz**: [...]
- **Cita representativa**: "[...]"

> ⚠️ Hipótesis (sin cita): si un elemento no tuvo datos en BT_CX_STUDIO_SAMPLE, marcar así y omitir cita.
> Sin límite máximo de findings. Todos los sites con |Δ CR| ≥ 0.02 bps deben tener al menos 1 finding documentado.

---

## DEEP DIVE (solo si se ejecutó)

### Elemento: [nombre] | Site: [site]
#### Apertura por [temporal / canal / solution / sub-dimension]

[Resumen del hallazgo en 2-3 oraciones: qué reveló la apertura adicional.]

| [Dimensión] | Inc P1 | Inc P2 | Δ Inc | Δ CR (bps) |
|-------------|--------|--------|-------|------------|
| [valor 1]   | X,XXX  | X,XXX  | +XXX  | +X.XX      |
| [valor 2]   | X,XXX  | X,XXX  | -XXX  | -X.XX      |

---

## CONTENIDO VISUAL (solo si el analista aportó)

### Captura: [nombre/descripción breve]
<!-- imagen_base64: [datos base64 de la imagen] -->
<!-- imagen_tipo: [image/png o image/jpeg] -->
[Descripción de qué muestra la captura y por qué es relevante para el análisis. 1-2 oraciones.]

### Conversación representativa: [contexto breve]
<!-- tipo: maxwell_transcript -->
**Contexto**: [Por qué esta conversación es representativa — 1 oración]

> Usuario: [texto del usuario]
> Agente/Maxwell: [respuesta]
> [continúa si aplica]

---

## ACCIONABLES PARA PRODUCTO

> Esta sección la completa el skill automáticamente a partir de las respuestas del analista (PASO POST-DRAFT en FASE U4).
> Si un finding no tiene accionable, omitir esa subsección.
> Máximo 2 accionables por finding.

### Accionable: [nombre del finding / elemento]
- **Qué**: [descripción del accionable — 1 frase]
- **Quién**: [área o equipo responsable, ej: "Producto App", "Engineering Payments"]
- **Cuándo**: [deadline o "N/D"]

### Accionable 2: [nombre del finding / elemento] — (solo si aplica un segundo accionable para el mismo finding)
- **Qué**: [...]
- **Quién**: [...]
- **Cuándo**: [...]

### Accionable PENDIENTE: [nombre del finding / elemento]
> Accionable diferido. El analista lo completará con el comando "completar accionables del card [X]".
```

---

## Notas para el skill update-consolidate

Al leer los cards, el consolidador debe:
- Parsear el YAML del frontmatter para metadatos
- Usar CR P1/P2/Δ de la tabla "CR por Site" para la tabla resumen y chips
- Si NPS o CSAT tienen "N/D" → omitir chip de esa métrica en el HTML
- El semáforo CR se calcula sobre el Δ CR promedio entre sites (o el único site si solo hay uno)
- Las imágenes en CONTENIDO VISUAL están marcadas con `<!-- imagen_base64: ... -->` para identificarlas
- Los transcripts están marcados con `<!-- tipo: maxwell_transcript -->`
- La sección ACCIONES es opcional: incluirla en el HTML solo si tiene al menos 1 fila con datos
