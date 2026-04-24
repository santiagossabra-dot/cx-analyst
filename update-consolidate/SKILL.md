---
name: update-consolidate
description: Consolida los cards de update (generados por update-section) en un único HTML del Update de Experiencia CX Fintech de Mercado Pago. Usar SIEMPRE cuando el analista coordinador quiera generar el HTML final del update de una agrupación: "consolidar el update", "generar el HTML del update de Inversiones", "armar el HTML con los cards", "tengo todos los cards, generame el HTML", "quiero el update de [agrupación] en HTML", "hacer el update mensual de CX". Este skill NO ejecuta queries BigQuery ni genera contenido — solo ensambla los cards en un HTML estilizado con branding de Mercado Pago.
---

# Update Consolidate — Generador de HTML del Update CX Fintech

Tomo los cards de cada analista y genero el HTML final del update asincrónico de la agrupación.

**No ejecuto queries BigQuery. No genero contenido nuevo. Solo ensamblo.**

---

## FASE 1: RECIBIR INPUT

El coordinador me indica:
- **Agrupación**: nombre del update (ej: "Inversiones", "Cards", "Cuentas Digitales")
- **Período**: período que cubre el update (ej: "Marzo 2026")
- **Cards a incluir**: paths explícitos de los archivos update_card.md

Si no me dieron los paths de los cards → pedirlos antes de continuar. No buscar automáticamente.

**Confirmación antes de proceder:**
```
Voy a consolidar el Update [Agrupación] — [Período] con:
- [archivo 1]: [producto] | [sites]
- [archivo 2]: [producto] | [sites]
- ...
¿Los incluyo todos o excluís alguno?
```

---

## FASE 2: LEER Y VALIDAR

Leer todos los cards en paralelo (múltiples Read calls en el mismo mensaje).
Leer también `cr-analysis/reference/update_card_schema.md` para verificar el formato esperado.

**Por cada card, verificar:**
- [ ] Frontmatter YAML presente y completo (producto, agrupacion, sites, periodo_p1, periodo_p2, dimension_analizada, fecha_generacion)
- [ ] Tabla de CR por site: al menos 1 fila con valores numéricos (no "N/D")
- [ ] HEADLINE: presente y no vacío
- [ ] Al menos 1 FINDING con elemento + causa_raiz
- [ ] Sección `## ACCIONABLES PARA PRODUCTO`: **opcional** — si está vacía o ausente, Tab 1 mostrará los findings sin accionable (badge gris). No bloquea la generación del HTML.

**Si algún card falla la validación:**
```
⚠️ El card [nombre_archivo] está incompleto. Campos faltantes:
- [lista específica de qué falta]

Corregí el card con update-section y volvé a invocar, 
o decime si querés continuar sin ese card.
```

No generar HTML con datos faltantes. Esperar respuesta del coordinador.

---

## FASE 3: CALCULAR SEMÁFOROS Y ORDEN

Antes de generar el HTML, calcular para cada card:

**Semáforo CR** (basado en el site con mayor |Δ CR| del card):
- `semaforo-up` (↑ rojo): Δ CR del site dominante > +0.02 bps → el CR empeoró
- `semaforo-down` (↓ verde): Δ CR del site dominante < -0.02 bps → el CR mejoró
- `semaforo-stable` (→ gris): |Δ CR del site dominante| ≤ 0.02 bps → estable

⚠️ NO promediar los Δ CR entre sites — usar el site con mayor impacto absoluto para el semáforo.

**Threshold por site (full vs note):**
- |Δ CR site| ≥ 0.02 bps → `.site-section-full` (sección completa con tabla CDU + todos los findings del site)
- |Δ CR site| < 0.02 bps → `.site-section-note` (una línea colapsada)

⚠️ Esta regla es universal: se aplica a TODOS los sites, sin excepción. Un site con |Δ CR| ≥ 0.02 bps siempre tiene su tabla CDU y sus findings inline, aunque el site no sea el dominante del producto.

**Orden de sites dentro de cada producto:** por |Δ CR| DESC (el site más impactado primero).

**Orden de productos en el HTML:** por |Δ CR del site dominante| DESC.
Si el coordinador especifica otro orden → respetar el del coordinador.

**Color de chips de métricas (por site):**
- CR chip: `chip-cr-up` si Δ > 0 (empeoró), `chip-cr-down` si Δ < 0 (mejoró), `chip-cr-stable` si estable
- CSAT chip: `chip-nps-up` si Δ > 0 (mejoró), `chip-nps-down` si Δ < 0 (empeoró), `chip-nps-stable` si estable
- Si CSAT = "N/D" para ese site → omitir chip
- NPS CS: omitir chip (se muestra en tabla resumen pero no en site header)

---

## FASE 4: GENERAR HTML

Leer `cr-analysis/reference/update_html_template.html` como base.

Construir el HTML completo sustituyendo todos los placeholders:

### Variables globales

| Placeholder | Valor |
|-------------|-------|
| `{{AGRUPACION}}` | Agrupación indicada |
| `{{PERIODO}}` | Período del update |
| `{{PERIODO_P1}}` | Valor de periodo_p1 del primer card |
| `{{PERIODO_P2}}` | Valor de periodo_p2 del primer card |
| `{{FECHA_PUBLICACION}}` | Fecha actual: "DD de [mes] de YYYY" |
| `{{TAB1_PRODUCT_SECTIONS}}` | Bloques de Tab 1 (accionables por producto) — ver sección "Generación de Tab 1" |
| `{{TABLE_SUMMARY_ROWS}}` | Filas de la tabla resumen en Tab 2 (una por card) |
| `{{PRODUCT_SECTIONS}}` | Secciones de producto en Tab 2 (el orden calculado) |

### Generación de Tab 1 — Temas principales

Para cada card (en el mismo orden que Tab 2), construir un bloque `.tab1-product-block`:

**Header del producto:**
```html
<div class="tab1-product-block">
    <div class="tab1-product-header">
        <span class="tab1-product-name">[PRODUCTO]</span>
        <span class="tab1-product-meta">[sites] · [PERIODO_P1] vs [PERIODO_P2]</span>
        <span class="tab1-semaforo semaforo-[up/down/stable]">[↑/↓/→]</span>
    </div>
    [accionable items...]
</div>
```

**Regla de inclusión en Tab 1:** incluir un finding SOLO si tiene accionable definido (Qué/Quién/Cuándo). Si el finding dice "sin accionable" o no tiene subsección de accionable → NO incluir en Tab 1. Si el finding tiene `### Accionable PENDIENTE:` → SÍ incluir (badge amarillo). Si un producto no tiene ningún finding con accionable → omitir el producto de Tab 1 completamente.

**Por cada FINDING del card con accionable definido, crear un `<details class="accionable-item">`:**

1. Buscar en `## ACCIONABLES PARA PRODUCTO` si hay una subsección `### Accionable:` que matchee el nombre del finding (matching flexible, ignorar tildes y mayúsculas).
2. Extraer `Qué`, `Quién`, `Cuándo` del accionable encontrado.
3. Del FINDING correspondiente, extraer: impacto (bps + %), causa raíz, cita representativa.

**Si el finding TIENE accionable:**
```html
<details class="accionable-item">
    <summary>
        <span class="accionable-badge">[+/- Δ CR bps]</span>
        <span class="accionable-problema">[problema en 1 línea — síntesis de la causa raíz]</span>
        <span class="accionable-arrow">▶</span>
    </summary>
    <div class="accionable-body">
        <div class="accionable-actions">
            <div class="accionable-action-row">
                <span class="accionable-action-label">Qué</span>
                <span>[valor Qué del card]</span>
            </div>
            <div class="accionable-action-row">
                <span class="accionable-action-label">Quién</span>
                <span>[valor Quién del card]</span>
            </div>
            <div class="accionable-action-row">
                <span class="accionable-action-label">Cuándo</span>
                <span>[valor Cuándo o "N/D"]</span>
            </div>
        </div>
        <div class="accionable-evidencia">
            <div class="accionable-evidencia-label">Evidencia</div>
            <div class="evidencia-impacto">[bps] · [site] · [% contrib]</div>
            <div class="evidencia-causa">[causa raíz del finding — versión resumida, 2-3 líneas]</div>
            <div class="evidencia-cita">"[cita representativa del finding]"</div>
        </div>
    </div>
</details>
```

**Si el finding tiene `### Accionable PENDIENTE:`** (accionable diferido):
- Omitir el bloque `accionable-actions`
- Renderizar en su lugar:
  ```html
  <div class="accionable-pending">
    <span class="accionable-pending-title">⏳ Accionable pendiente de definición</span>
    <span>El analista completará este accionable antes del update.</span>
  </div>
  ```
- Mostrar igualmente la evidencia debajo

**Si el finding NO tiene subsección de accionable** ("sin accionable"):
- Usar clase `accionable-badge-neutral` en el badge
- Omitir el bloque `accionable-actions`
- Agregar `<div class="sin-accionable-note">Sin accionable definido por el analista.</div>`
- Mostrar igualmente la evidencia

**Reglas de badge de impacto:**
- Δ CR > 0 (CR subió, empeoró) → clase `accionable-badge` (rojo)
- Δ CR < 0 (CR bajó, mejoró) → clase `accionable-badge-down` (verde)

**"Problema en 1 línea"** — sintetizar la causa raíz del finding en una frase breve (no copiar verbatim el nombre del elemento CDU).
Ejemplo: "Problemas con rendimientos - no ve los rendimientos o son menores a lo esperado" → "Confusión en acreditación de rendimientos post-feriado".

### Tabla resumen

Una fila por card. Si un card tiene múltiples sites, mostrar el agregado:
- CR: mostrar el Δ CR del site con mayor variación absoluta + semáforo
- NPS CS y CSAT: mostrar el Δ promedio entre sites (o "N/D" si todos son N/D)

Estructura de cada fila:
```html
<tr>
    <td class="product-name">[PRODUCTO]</td>
    <td>[site tags por cada site del card]</td>
    <td>[CR_P1] → [CR_P2] <span class="delta-[up/down/neutral]">([+/-Δ] bps)</span></td>
    <td>[NPS_P1]% → [NPS_P2]% <span class="delta-[up/down/neutral]">([+/-Δ] pp)</span> o N/D</td>
    <td>[CSAT_P1]% → [CSAT_P2]% o N/D</td>
    <td style="text-align:center;"><span class="semaforo semaforo-[up/down/stable]">[↑/↓/→]</span></td>
</tr>
```

### Paleta CDU — asignación dinámica por posición

Los colores NO están mapeados por nombre de CDU. Se asignan por **posición en el ranking P2** dentro de cada producto/site:

```javascript
const CHART_PALETTE = ['#DC2626','#009EE3','#FF8C00','#7C3AED','#16A34A','#1D4ED8','#EA580C','#0891B2','#DB2777','#65A30D'];
```

- CDU #1 por P2 value → `CHART_PALETTE[0]` (#DC2626 rojo)
- CDU #2 → `CHART_PALETTE[1]` (#009EE3 azul MP)
- CDU #3 → `CHART_PALETTE[2]` (#FF8C00 naranja)
- ... y así hasta 10 CDUs
- **"Otros" siempre → `#D1D5DB` (gris)**, forzado al top sin importar su valor

Esto garantiza que cualquier producto con cualquier nombre de CDU tenga colores distintos y consistentes entre gráfico, leyenda y finding-cards.

**Regla de "Otros":** CDUs de nombre "Otros" (o key `otros`) siempre van al top del stack con color gris. El resto de CDUs se ordenan por P2 value DESC de abajo a arriba.

### Períodos del gráfico

Siempre **3 períodos**: H1 (período inmediatamente anterior a P1) + P1 + P2.
- H1 = fila `[H1 label]` de la SERIE HISTÓRICA del card
- P1 y P2 = las últimas dos columnas

### Orden de CDUs en el stack (bottom → top)

1. Ordenar por valor P2 DESC (más representativo en la base → más visible)
2. "Otros" siempre forzado al TOP (dibujado último), color `#D1D5DB`

### Sección por producto — nueva estructura por site

Para cada card → una `<section class="product-section">`:

1. **Header**: nombre del producto + sites + período + dimensión (sin chips globales)

2. **Headline global**: copiado textualmente del card — primero el "qué pasó", luego los números que lo soportan.

3. **Metrics block**: tabla compacta con 1 fila por site del producto. Columnas: flag+site | CR P1→P2 (Δ) | NPS CS P1→P2 (Δ) | CSAT P1→P2 (Δ) | semáforo. Datos extraídos de las secciones "CR por Site", "NPS CS" y "CSAT" del card. Usar clases `delta-up`/`delta-down`/`delta-flat` y `semaforo-pm up/down/flat`. Colocar ANTES del headline.

4. **Site sections**: por site, ordenado por |Δ CR| DESC

3. **Por cada site del card, ordenado por |Δ CR| DESC:**

   **Si |Δ CR site| ≥ 0.02 bps → `.site-section-full`:**
   - Site header:
     - Flag emoji del país + `.site-badge` con código site
     - `.site-subheadline` = valor de `subheadline_[site]` del YAML (si no existe → omitir)
     - `.site-chips` = chip CR del site + chip CSAT del site (solo si no es N/D)
   - Site body — **nueva estructura: gráfico + leyenda + finding cards** (reemplaza la tabla):
     1. `<canvas id="chart-[site]" class="site-chart">` — gráfico de barras apiladas
        - 3 períodos: H1 (etiqueta del card) + P1 + P2
        - Datos extraídos de la SERIE HISTÓRICA del site (1 objeto por CDU, key + values[3])
        - CDUs ordenados: P2 value DESC, Otros siempre al top
        - Colores según paleta CDU (ver tabla arriba)
        - Dibujo vía `drawSiteChart(canvasId, data)` — función JS generada en el HTML
     2. `<div class="chart-legend" id="legend-[site]">` — leyenda generada por `buildLegend()`
     3. `<div class="findings-section">` — 1 `.finding-card` por elemento priorizado (80% rule en Δ CR):
        - Borde izquierdo del color CDU
        - Header: dot de color + nombre CDU + badge Δ CR + %
        - Causa raíz (2-3 líneas, sin metodología)
        - Cita textual (si existe)
        - `border-style:dashed` para hipótesis (sin sampling confirmado)

   **Si |Δ CR site| < 0.02 bps → `.site-section-note`:**
   - Flag + site-badge + texto: "CR [P1]→[P2] bps ([+/-Δ bps]) · [subheadline o 'Sin movimiento relevante']"
   - NO mostrar tabla histórica ni findings

4. **Contenido visual** (si el card tiene sección CONTENIDO VISUAL):
   - Capturas: buscar marker `<!-- imagen_base64: [datos] -->` + `<!-- imagen_tipo: [tipo] -->`
     → `<img src="data:[tipo];base64,[datos]">` con caption
   - Transcripts: buscar `<!-- tipo: maxwell_transcript -->` → renderizar como `.maxwell-transcript`

5. **Acciones** (solo si ACCIONES tiene al menos 1 fila con datos):
   - Tabla: Incidente | Descripción | P1 | P2 | Status
   - Status "Activo" → `<span class="status-badge status-activo">Activo</span>`
   - Status "Cerrado" → `<span class="status-badge status-cerrado">Cerrado</span>`

**⚠️ Matching finding → fila:** El finding menciona el elemento (ej: "No puedo eliminar una reserva") y el site (ej: "MLB"). Buscar por ambos. Si el nombre tiene caracteres especiales, hacer matching flexible (ignorar tildes). Si no hay match → omitir silenciosamente.

### Sub-sección de deep dive

Si el card tiene sección DEEP DIVE → agregar inmediatamente después de la sección del producto:
```html
<section class="deepdive-section">
    <div class="deepdive-header">
        <h3>Deep Dive · [elemento] — [site]</h3>
        <div class="dd-subline">Apertura por [tipo] · [período]</div>
    </div>
    <div class="deepdive-body">
        <p class="deepdive-summary">[resumen del deep dive]</p>
        [tabla de datos del deep dive si existe]
    </div>
</section>
```

---

## FASE 5: GUARDAR Y CONFIRMAR

**Naming:** `update_[agrupacion]_[periodo].html`
- Normalizar: lowercase, sin acentos, espacios → guiones bajos
- Ejemplos: `update_inversiones_mar_2026.html`, `update_cards_feb_vs_mar_2026.html`

**Ubicación:** `cr-analysis/analyses/active/`

**Confirmación al coordinador:**
```
HTML generado: cr-analysis/analyses/active/[nombre_archivo]

Productos incluidos ([N] productos):
- [Producto 1] | [sites] | CR [P1]→[P2] ([Δ] bps) [↑/↓/→]
- [Producto 2] | ...

Abrilo en el browser para revisar antes de compartir.
Si necesitás ajustar alguna sección, podés editar el card correspondiente
y volver a invocar update-consolidate.
```

---

## RESTRICCIONES

- ❌ NUNCA ejecutar queries BigQuery
- ❌ NUNCA inventar datos ni completar campos vacíos de los cards
- ❌ NUNCA continuar si un card tiene campos obligatorios vacíos
- ❌ NUNCA agregar secciones de "Recomendaciones", "Próximos pasos" u "Owners"
- ❌ NUNCA renderizar el campo `FIRST_SOLUTION` del card en el HTML (es interno)
- ❌ NUNCA renderizar el campo `Muestra` del card en el HTML (es interno)
- ✅ El HTML es standalone (self-contained): imágenes embebidas en base64, sin dependencias externas
- ✅ Leer siempre el template desde `cr-analysis/reference/update_html_template.html` — no reconstruir el CSS desde cero
- ✅ El orden final es |Δ CR promedio| DESC, salvo instrucción explícita del coordinador
