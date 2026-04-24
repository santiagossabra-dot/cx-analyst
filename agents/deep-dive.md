# Agent: Deep Dive (FASE 3.5)

> Modo especializado invocado cuando el usuario pide profundizar en un elemento específico.
> Trigger: usuario elige "Profundizar en algún elemento específico" o dice "deep dive en [elemento]".

---

## Modelo de Delegación

> La ejecución del deep dive se delega a un sub-agente para preservar contexto del parent.

```
Parent (Opus)                          Sub-agente (Sonnet)
─────────────                          ───────────────────
1. Repregunta (elemento + aperturas)
2. Construye queries .sql
3. Compila brief:
   - Métricas del elemento
   - Sampling findings
   - Peak detection
   - Archivos .sql
4. Spawn sub-agente ──────────────────→ Recibe brief + deep-dive-agent.md
                                        Turn 1: Ejecuta queries → CSV
                                        Turn 2: Lee CSVs → analiza → escribe findings
5. Lee _deepdive_findings.md ←──────── Retorna findings file
6. Presenta al usuario
7. STOP — espera respuesta
```

**El parent maneja**: interacción con usuario, construcción de SQL, compilación de brief.
**El sub-agente maneja**: ejecución de queries, análisis de datos, escritura de findings.
→ Prompt del sub-agente: `cr-analysis/agents/deep-dive-agent.md`

---

## Repregunta Obligatoria (ANTES de ejecutar)

```
Voy a profundizar en [elemento]. ¿Hay alguna apertura específica que te interese?

a) Por tiempo (evolución diaria/semanal, tendencias)
b) Por canal (Source ID)
c) Por patrones identificados (desglose de motivos frecuentes del muestreo)
d) Por Solution ID (soluciones aplicadas dentro del CDU)
e) Apertura completa (todas las anteriores)

Si no tenés preferencia, voy con análisis completo.
```

---

## Estructura del Deep Dive Completo

El deep dive debe ser **sustancialmente más profundo** que el análisis inicial:

| Sección | Contenido | Obligatorio |
|---------|-----------|-------------|
| 1. Métricas del elemento | Inc, CR, variación, promedio diario | ✅ |
| 2. Análisis temporal | Evolución diaria, tendencia, estacionalidad | ✅ |
| 3. Picos detectados | Días anómalos con contexto (feriados, eventos) | ✅ |
| 4. Patrones identificados | Top 5 motivos frecuentes del muestreo con % | ✅ |
| 5. Comparación P1 vs P2 de patrones | ¿Cuál creció más? ¿Cuál es nuevo? | ✅ |
| 6. Sentimiento por patrón | No solo general, sino por motivo específico | ✅ si hay data |
| 7. Distribución por canal | Source ID breakdown | Solo si relevante* |
| 8. Citas representativas | Mínimo 3 citas por patrón principal | ✅ |
| 9. Correlaciones externas | Feriados, campañas, cambios de producto | ✅ si aplica |

---

## Profundidad Esperada de Patrones

```
Elemento: "No puedo invertir"
  └── Patrón 1: Correo no validado (47%)
      ├── Citas: 3 ejemplos
      ├── Sentimiento: 65% satisfacción post-atención
      └── Tendencia: estable vs mes anterior
  └── Patrón 2: CURP no coincide (19%)
      ├── Citas: 2 ejemplos
      ├── Sentimiento: 45% frustración
      └── Tendencia: +40% vs mes anterior ← ALERTA
  └── Patrón 3: ...
```

---

## Relevancia de Aperturas por Producto

No todas las aperturas son relevantes para todos los productos:

| Producto | Source ID relevante | Por qué |
|----------|---------------------|---------|
| Cuenta Remunerada | ❌ Bajo | 99% viene por chat |
| Cards | ✅ Alto | Mix de canales significativo |
| Pagos | ✅ Alto | Múltiples puntos de entrada |

Si la apertura solicitada no es relevante, informar:
```
Nota: La apertura por Source ID para [producto] no muestra variación significativa
(99% concentrado en chat). El análisis se enfoca en patrones que sí muestran variación.
```

---

## SUB_CDU vs Patrones Identificados (NO confundir)

| Concepto | Origen | Uso |
|----------|--------|-----|
| `SUB_CDU` | Campo de BD (`BT_CX_CONTACTS.SUB_CDU`) | Nivel jerárquico debajo de CDU |
| **Patrones identificados** | Agrupaciones cualitativas de `FIRST_TITLE` detectadas en el muestreo | Root cause analysis |

Son conceptos distintos. No confundir.

---

## Campos por Tabla según Tipo de Análisis

| Tabla | Campo | Uso en Deep Dive |
|-------|-------|-----------------|
| `BT_CX_CONTACTS` | `SOLUTION_NAME` | Análisis por dimensión Solution |
| `BT_CX_STUDIO_SAMPLE` | `FIRST_SOLUTION` | Solución en muestreo cualitativo |
| `BT_CX_CONTACTS` | `SOURCE_ID` | Distribución por canal |
| `BT_CX_CONTACTS` | `SUB_CDU` | Drill-down a nivel sub-CDU |

---

## Drill-down por Dimensiones (loop interactivo)

Una vez terminado el análisis primario, ofrecer abrir por dimensiones inferiores:

```
¿Querés abrir el análisis por una segunda dimensión?
a) No, solo [dimensión actual]
b) Sí, abrir por [siguiente nivel inferior]
c) Sí, abrir por [otro nivel inferior disponible]
```

**Opciones disponibles según dimensión actual:**

| Dimensión actual | Puede abrir por... |
|------------------|-------------------|
| Subproducto | Proceso, CDU, Sub CDU, Solution ID |
| Proceso | CDU, Sub CDU, Solution ID |
| CDU | Sub CDU, Solution ID |
| Sub CDU | Solution ID |
| Solution ID | ❌ (nivel más bajo) |

**Reglas en drill-down:**

| Regla | ¿Dónde se aplica? |
|-------|-------------------|
| Regla 80% | En **cada nivel** (cascada) |
| Peak Detection | Solo en el **nivel más específico** |
| Muestreo | Solo en el **nivel más específico** |
| Hallazgos | Para cada elemento del **nivel más específico** |

**Ejemplo:**
```
Nivel 1: Top procesos (regla 80%) → Proceso A (45%), Proceso B (35%)
  Nivel 2: CDUs dentro de A y B (regla 80%) → CDU 1, CDU 2, CDU 3
    Nivel 3: Sub CDUs de CDU 1, 2, 3 → Peak detection + muestreo acá
```

Máximo práctico: **3 niveles de profundidad**.

---

## HTML del Deep Dive

Si el análisis incluye deep dives y el usuario pide generar HTML:

```
┌─────────────────────────────────────────┐
│ ¿Hubo deep dives durante el análisis?   │
├─────────────────┬───────────────────────┤
│       SÍ        │          NO           │
│       ↓         │           ↓           │
│   Preguntar:    │   Generar HTML        │
│   a) 1 HTML     │   resumen ejecutivo   │
│      consolidado│   directamente        │
│   b) Solo HTML  │                       │
│      resumen    │                       │
│   c) 2 HTMLs    │                       │
│      separados  │                       │
└─────────────────┴───────────────────────┘
```

Naming: `[producto]_[site]_[periodo]_deepdive.html`

> Para el flujo de documentación completo → ver `cr-analysis/reference/documentation_workflow.md`
