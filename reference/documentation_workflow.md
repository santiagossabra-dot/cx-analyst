# Documentación y Cierre - Workflow

**Propósito**: Guía para cerrar análisis y generar documentación.

---

## Trigger: Usuario dice "Análisis completo"

---

## Paso 1: Generar Resumen Ejecutivo

Crear `cr-analysis/analyses/active/[producto]_[site]_[periodo].md` con:
- Parámetros del análisis (producto, site, período, dimensión)
- Resumen ejecutivo (3 bullets)
- Métricas consolidadas
- Distribución por dimensión y hallazgos clave
- Fecha de generación

### Naming Convention

```
[producto]_[site]_[periodo].md
```

| Elemento | Normalización | Ejemplo |
|----------|---------------|---------|
| Producto | snake_case lowercase | "Cuenta Remunerada" → `cuenta_remunerada` |
| Site | lowercase | "MLA" → `mla` |
| Período | formato corto | "Nov vs Dic 2025" → `nov_vs_dic_2025` |

**Ejemplos:**
- `cuenta_remunerada_mla_nov_vs_dic_2025.md`
- `reservas_mlb_q3_vs_q4_2025.md`
- `cards_debito_mla_mlb_q3_vs_q4_2025.md`

---

## Paso 2: Ofrecer Opciones

```
Análisis cerrado. ¿Qué querés hacer con los documentos generados?

A) Eliminar todos (queries + resumen)
B) Conservar solo el resumen ejecutivo
C) Conservar todo en cr-analysis/analyses/completed/
D) Generar HTML ejecutivo
```

---

## Paso 3: Ejecutar Según Opción

| Opción | Acción |
|--------|--------|
| A | Eliminar todo en `cr-analysis/analyses/active/` |
| B | Eliminar `.sql`, conservar resumen en `cr-analysis/analyses/active/` |
| C | Mover todo a `cr-analysis/analyses/completed/[producto]_[site]_[periodo]/` |
| D | Generar HTML ejecutivo (ver flujo abajo) |

---

## Opción D: Flujo HTML Ejecutivo

> **⚠️ Prerequisito obligatorio:** El MD de resumen ejecutivo debe existir antes de generar HTML.
> Si el usuario pide HTML y NO hay un MD del análisis en `active/` o `completed/`:
> 1. **No generar HTML con datos de memoria**
> 2. Avisar: *"Necesito generar el resumen ejecutivo (.md) primero para asegurar que el HTML tenga datos correctos. ¿Procedemos?"*
> 3. Generar el MD → luego proceder con el HTML

```
┌─────────────────────────────────────────┐
│ ¿Hubo deep dives durante el análisis?   │
├─────────────────┬───────────────────────┤
│       SÍ        │          NO           │
│       │         │           │           │
│       ▼         │           ▼           │
│   Preguntar:    │   Generar HTML        │
│   a) 1 HTML     │   resumen ejecutivo   │
│      consolidado│                       │
│   b) Solo HTML  │                       │
│      resumen    │                       │
│   c) 2 HTMLs    │                       │
│      separados  │                       │
└─────────────────┴───────────────────────┘
         │
         ▼
   Generar HTML(s) usando template de `cr-analysis/reference/html_template.html`
         │
         ▼
   Volver a mostrar opciones A, B, C
```

### Naming HTML

- Resumen: `[producto]_[site]_[periodo].html`
- Deep dive: `[producto]_[site]_[periodo]_deepdive.html`

---

## Estructura de Carpetas

```
cr-analysis/
├── analyses/
│   ├── active/           ← trabajo en curso
│   └── completed/        ← análisis archivados (opción C)
│       └── cuenta_remunerada_mla_nov_vs_dic_2025/
│           ├── cuenta_remunerada_mla_nov_vs_dic_2025.md
│           ├── cuenta_remunerada_mla_nov_vs_dic_2025.html
│           └── *.sql
└── reference/
    ├── drivers.md
    ├── peak_detection.md
    └── html_template.html
```

---

## ⚠️ Importante: Análisis en `active/` son SOLO ejemplos

Los archivos `.md` y `.html` en `analyses/active/` (y sus subcarpetas) son **ejemplos de output** para mostrar el formato esperado.

**NO deben usarse como:**
- Fuente de datos para nuevos análisis
- Templates para copiar contenido
- Referencia de valores o métricas

**Cada análisis nuevo debe:**
- Partir de cero ejecutando queries propias
- Seguir las reglas de `CLAUDE.md`
- Usar únicamente `reference/` como fuente de referencia técnica
