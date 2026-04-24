# Skill: Data Dura

> Módulo invocado en FASE 3 cuando el usuario pide incorporar variables duras del producto.
> Trigger: usuario elige "Incorporar data dura" o pide explícitamente "traer data dura".

---

## Detección Automática de Data Disponible

Al llegar a FASE 3 (post-análisis), verificar si existe archivo de data dura para el producto analizado.

**Búsqueda dinámica** — listar archivos en `{SKILL_DIR}/variables_duras/` (excluyendo `Template.md`) y matchear por nombre:
1. Buscar archivo cuyo nombre coincida con el **subproducto** (`MP_PRODUCT_DETAIL`) del análisis
2. Si no hay match → buscar por **nombre del producto** (`MP_PRODUCT`)
3. Si no hay match → consultar **Mapa de Herencia** (sección más abajo) y verificar si el subproducto tiene entrada
   → Si tiene entrada → usar el archivo heredado indicado en el mapa
4. Si no hay archivo → **no ofrecer data dura** (silenciosamente, sin informar al usuario)

---

## Mapa de Herencia

Subproductos sin archivo propio que heredan data dura de un archivo padre:

| Subproducto (`MP_PRODUCT_DETAIL_WITH_MIX`) | Archivo heredado | Datos relevantes |
|--------------------------------------------|------------------|------------------|
| Money Transfer | Money Out.md | Payouts, Withdrawals, Andes, PIX |
| Retiros | Money Out.md | Withdrawals, Andes |

> Para agregar una entrada: identificar el archivo en `{SKILL_DIR}/variables_duras/` que documenta ese subproducto en su sección "Subproductos / Variantes", y agregar la fila correspondiente.

---

## Flujo de Ejecución

```
┌─────────────────────────────────────────────────────────────────┐
│ PASO 1: LEER DOCUMENTO DE DATA DURA                             │
│ 1.1 Leer variables_duras/[Producto].md                          │
│ 1.2 Identificar datos disponibles                               │
│ 1.3 Filtrar por site: SOLO ofrecer datos donde el site del      │
│     análisis esté en "Sites disponibles" de la metadata         │
├─────────────────────────────────────────────────────────────────┤
│ PASO 2: OFRECER OPCIONES AL USUARIO                             │
│                                                                  │
│ Tengo N datos disponibles para [Producto] en [Site]:            │
│ (Si archivo heredado: agregar nota de herencia antes del listado│
│  ℹ️ Data dura de [ARCHIVO]: cubre [SUBPRODUCTO] como           │
│  subproducto. Los datos son de [ARCHIVO_HEREDADO].)             │
│                                                                  │
│ 1. [Nombre] - [Descripción breve]                               │
│    Modo: [cruzado/agregado] | Tiempo: [rapida/media/pesada]     │
│ 2. [Nombre] - [Descripción breve]                               │
│    Modo: [cruzado/agregado] | Tiempo: [rapida/media/pesada]     │
│                                                                  │
│ ¿Cuáles querés traer? (podés elegir varios)                     │
├─────────────────────────────────────────────────────────────────┤
│ PASO 3: EJECUTAR QUERIES                                        │
│ 3.1 Para cada dato seleccionado:                                │
│     - Leer metadata (modo default, tiempo estimado)             │
│     - Reemplazar parámetros ({SITE}, {FROM_DATE}, {TO_DATE})    │
│     - Si "Requiere tabla base" = sí → generar CTE casos_base   │
│     - Ejecutar query PRINCIPAL                                  │
│ 3.2 Si query principal FALLA (error de BQ):                     │
│     - Si hay query alternativa → ejecutar alternativa           │
│     - Si no hay alternativa → reportar como no disponible       │
│     ⚠️ NO hay límite de tiempo. Si tarda → esperar.            │
│     Solo usar alternativa si FALLA, no por lentitud.            │
│ 3.3 NO interpretar ni correlacionar los resultados              │
├─────────────────────────────────────────────────────────────────┤
│ PASO 4: PRESENTAR RESULTADOS                                    │
│ 4.1 Presentar cada dato en una sección separada                 │
│ 4.2 Indicar modo usado (cruzado/agregado)                       │
│ 4.3 Datos CRUZADOS → distribución PORCENTUAL (no absolutos)    │
│     Indicar N total pre-MIX como nota.                          │
│     Datos AGREGADOS → valores absolutos.                        │
│ 4.4 NO dar recomendaciones ni correlacionar                     │
│ 4.5 Dejar la interpretación al usuario                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Generación de `casos_base`

Cuando una query de data dura requiere `casos_base` ("Requiere tabla base" = sí), generarla automáticamente:

```sql
casos_base AS (
    SELECT DISTINCT
        INC.CAS_CASE_ID,
        INC.CUS_CUST_ID,
        INC.SIT_SITE_ID,
        DATE(INC.FIRST_OUTGOING_CASE_DATE) AS fecha_caso,
        INC.CDU,
        INC.SUB_CDU
    FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
    WHERE INC.MP_PRODUCT_DETAIL_WITH_MIX = '{PRODUCTO}'
        AND INC.SIT_SITE_ID = '{SITE}'
        AND DATE(INC.FIRST_OUTGOING_CASE_DATE) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND INC.FLAG_EXCLUDE_NUMERATOR_HR = 0
        AND CAST(INC.FLAG_AUTO AS INT64) = 0
        AND INC.MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL
)
```

**Reglas:**
- Reemplazar `{PRODUCTO}` con el nombre del producto del análisis en curso
- Reemplazar `{SITE}`, `{FROM_DATE}`, `{TO_DATE}` con los valores del análisis
- Insertar en lugar del placeholder `/* generada por el agente */` en la query del documento
- **Campos opcionales**: Si la metadata del dato indica que cruza por un campo adicional (ej: `PAY_PAYMENT_ID` en Cards), agregar ese campo al SELECT de `casos_base`. El campo debe existir en `BT_CX_CONTACTS`.

---

## Formato de Presentación

### Datos Cruzados (cruzan con contactos)

```markdown
## Data Dura: [Producto]

### [Nombre del dato]
**Modo**: Cruzado con contactos | **Período**: [P1 vs P2] | **Site**: [SITE]

> Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX

| Estado | Significado | % P1 | % P2 | Δ pp |
|--------|-------------|------|------|------|
| ...    | ...         | X%   | Y%   | ±Z   |
```

### Datos Agregados (métricas de base total)

```markdown
### [Nombre del dato]
**Modo**: Agregado (base total) | **Período**: [P1 vs P2] | **Site**: [SITE]

| Métrica | P1 | P2 | Δ |
|---------|----|----|---|
| ...     | valor | valor | ±valor |
```

---

## Reglas Clave

- **NO correlacionar**: El agente presenta datos crudos. El usuario interpreta.
- **NO recomendar**: Sin secciones de "Conclusiones" ni "Implicaciones" sobre data dura.
- **Filtrar por site**: Si un dato no está disponible para el site del análisis, NO ofrecerlo.
- **Fallback transparente**: Si se usó la query alternativa, informar al usuario.
- **Respetar modo default**: Ejecutar siempre el modo que indica la metadata. No preguntar al usuario qué modo quiere.
- Datos cruzados → **SIEMPRE en porcentajes** (los absolutos no coinciden con el incoming por el PRODUCT_MIX).
- Datos agregados → en valores absolutos (son independientes de la base de contactos).

---

## Documentación en Cierre

Si hubo data dura durante el análisis, el resumen ejecutivo (MD y HTML) **DEBE** incluir una sección "Data Dura" al final:
- Copiar valores exactos de las queries ejecutadas
- Indicar qué datos se solicitaron y cuáles se obtuvieron
- NO interpretar ni correlacionar → presentar como dato objetivo

> Para estructura de archivos de variables duras → ver `cr-analysis/variables_duras/Template.md`
