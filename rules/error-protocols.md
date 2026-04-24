# Rules: Error Protocols

> Catálogo de los 20 errores críticos que invalidan el análisis.
> **Verificar antes de entregar cualquier output.**

---

## Error 1: Incoming sin PRODUCT_MIX

**Síntoma:** CR inflado hasta 3x el valor real.

**Causa:** Uso de `COUNT(*)` o `COUNT(DISTINCT CAS_CASE_ID)` en lugar de la suma ponderada.

**Fix:**
```sql
-- ❌ NUNCA:
COUNT(*) AS incoming
COUNT(DISTINCT CAS_CASE_ID) AS incoming

-- ✅ SIEMPRE:
SUM(INC.INCOMING_PRODUCT_MIX) AS incoming
-- Usando FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
-- (el campo INCOMING_PRODUCT_MIX ya está pre-calculado en la tabla _WITH_MIX)
```

---

## Error 2: Driver Incorrecto o Inexistente

**Síntoma:** CR > 100 bps o números sin sentido.

**Fix:** Verificar en `cr-analysis/reference/drivers.md`. Leer la sección COMPLETA del driver antes de escribir la query. Si el producto no está → preguntar al analista.

---

## Error 3: No Validar Output de Queries

**Síntoma:** Reportar datos vacíos o valores imposibles.

**Fix:** Siempre verificar resultado después de cada query. CR típico: 0.01 - 10 bps. Si CR < 0.1 bps → revisar multiplicador. Si CR > 100 bps → revisar query completa.

---

## Error 4: Confundir CR con Handoff Rate

**Síntoma:** Reportar "Contact Rate 10.6%".

**Fix:**
- CR = **BPS** (viene de `BT_CX_CONTACTS_WITH_MIX`)
- Handoff Rate = **%** (viene de Maxwell)
Son métricas distintas. No mezclar.

---

## Error 5: Reportar Variaciones Solo como Porcentaje

**Síntoma:** "CR empeoró +33%".

**Fix:** Siempre BPS primero: "+0.02 bps (↑33%)"

---

## Error 6: No Ejecutar Queries yo Mismo

**Síntoma:** Pedir al analista que ejecute queries.

**Fix:** Siempre ejecutar con `bq query --use_legacy_sql=false`. El agente resuelve y reintenta solo.

---

## Error 7: No Muestrear Conversaciones

**Síntoma:** Hipótesis basadas solo en números, sin evidencia cualitativa.

**Fix:** Mínimo 30 conversaciones por elemento priorizado. Ver `cr-analysis/skills/sampling.md`.

---

## Error 8: No Seguir las Cursorrules

**Síntoma:** Saltear pasos, inventar metodología, ignorar reglas.

**Fix:** Releer `CLAUDE.md` antes de cada análisis. Es el GPS.

---

## Error 9: Olvidar Migración Maxwell (Dic 2025)

**Síntoma:** Maxwell retorna 0 conversaciones para uno de los períodos.

**Fix:** Usar UNION ALL con filtros diferenciados:
- Pre-Dic: `SUBPRODUCT = 'X'`
- Post-Dic: `CLASSIFICATION.PRODUCT = 'Y'`

Ver query completa en `cr-analysis/reference/maxwell_metrics.md`.

---

## Error 10: No Incluir Métricas Maxwell

**Síntoma:** Análisis sin CSAT/Deflection/Promotores.

**Fix:** SIEMPRE consultar `BT_MAXWELL_CONVERSATION_DETAILS` y reportar métricas Maxwell. Es obligatorio.

---

## Error 11: Dar Recomendaciones o Asignar Owners

**Síntoma:** El análisis incluye sección "Recomendaciones", "Próximos pasos" o asigna responsables.

**Fix:** El agente **NO da recomendaciones ni asigna owners**. Solo presenta hallazgos con evidencia. Las decisiones son del analista/negocio.

**Secciones prohibidas en el output:**
- ❌ "Recomendaciones"
- ❌ "Oportunidades identificadas"
- ❌ "Próximos pasos"
- ❌ "Acciones sugeridas"
- ❌ Asignación de owners/responsables

---

## Error 12: CR Multiplicado por 1,000 en vez de 10,000

**Síntoma:** CR con valores siempre muy bajos (ej: 0.03 bps en lugar de 0.3 bps), siempre con "0." adelante.

**Fix:** La fórmula es `(Incoming / Driver) × 10,000`, **NO × 1,000**. Verificar el multiplicador.

---

## Error 13: Query por Elemento Retorna 0 Filas (Encoding)

**Aplica a:** Peak Detection, Muestreo, cualquier query que filtre por CDU/Proceso/elemento.

**Síntoma:** El elemento aparece en la distribución con incoming > 0, pero la query específica retorna 0 filas.

**Causa:** Encoding de caracteres especiales (acentos, ñ, ó, í) difiere entre la query escrita y los datos en la base.

**Protocolo de fallback:**
1. **Primero**: Intentar con matching exacto `WHERE INC.CDU = 'Nombre del CDU'`
2. **Si retorna 0**: Reintentar con LIKE truncando antes del carácter problemático:
   ```sql
   WHERE INC.CDU LIKE '%Problemas con mi inversi%'
   ```
3. **Si sigue en 0**:
   - Peak Detection → reportar "sin picos detectados" para ese elemento
   - Muestreo → muestrear sin filtro de CDU y reportar como hipótesis

**⚠️ NO usar LIKE por defecto** — solo como fallback cuando el matching exacto falla.

---

## Error 14: Driver Inflado por Query Incompleta

**Síntoma:** Driver muy por encima de la volumetría esperada (>20% diferencia vs `drivers.md`).

**Causa:** No leer la sección COMPLETA del driver, saltándose exclusiones críticas (special collectors, status cancelled, filtros por site).

**Protocolo obligatorio:**
1. **ANTES de escribir la query**: Leer la sección COMPLETA del driver en `cr-analysis/reference/drivers.md`
2. **Identificar**: Exclusiones, filtros por site, condiciones específicas
3. **Usar la query de referencia EXACTA** — no simplificar ni "optimizar"
4. **DESPUÉS de ejecutar**: Comparar resultado vs volumetría esperada
5. **Si diferencia > 20%**: PARAR análisis y revisar query

**⚠️ Primero lógica correcta, después optimización.**

---

## Error 15: Números Incorrectos en HTML

**Síntoma:** Los valores numéricos del HTML no coinciden con el análisis/MD.

**Causa:** El agente "reconstruye" el análisis de memoria en lugar de copiar del MD.

**Protocolo obligatorio:**
1. **Generar MD primero** con todos los datos del análisis
2. **LEER el MD** antes de generar el HTML
3. **COPIAR literalmente** todos los valores numéricos del MD al HTML
4. **Validar** que CR, Incoming y Driver coincidan exactamente
5. El texto puede mejorar, pero los números **NUNCA** deben cambiar

**⚠️ NO reconstruir el análisis de memoria. COPIAR del MD.**

---

## Error 16: Números Inventados en MD / Resumen Ejecutivo

**Síntoma:** Los valores del resumen ejecutivo no coinciden con los mostrados durante el análisis.

**Causa:** En análisis con muchos datos, el agente "reconstruye" valores de memoria en lugar de copiar los datos reales.

**Protocolo obligatorio:**
1. **Al generar el resumen**: Buscar los valores EXACTOS que se obtuvieron de las queries
2. **Validar totales**: ¿La suma de incoming por elemento = incoming total reportado?
3. **Validar CR**: ¿CR = (Incoming / Driver) × 10,000 con los valores del resumen?
4. **Si hay discrepancia**: Corregir ANTES de entregar

**Ejemplo de error:**
```
Durante el análisis mostró: Incoming P1 = 24,117
En el resumen escribió:     Incoming P1 = 3,818  ← INCORRECTO
```

**⚠️ NUNCA inventar números. Si no se recuerda el valor exacto, buscarlo en el historial de ejecución.**

---

## Error 17: Loop de Reintentos sin Protocolo de Abort

**Síntoma:** Una query falla repetidamente y el agente sigue reintentando indefinidamente, o avanza con datos incompletos sin avisar.

**Regla:**
- Máximo **2 reintentos** por query (intento original + 2 correcciones).
- Si falla en el 3er intento → **PARAR y reportar al analista**:
  1. Qué query falló
  2. El error exacto recibido
  3. Qué datos quedan incompletos como resultado
  4. **No continuar el análisis** con esos datos faltantes

**Fix:**
```
Intento 1 → falla → analizar error → corregir query
Intento 2 → falla → analizar error → corregir query
Intento 3 → falla → ABORT: reportar al analista y pedir instrucciones
```

**⚠️ NUNCA avanzar con datos parciales sin avisar explícitamente al analista.**

---

## Error 19: Filtro de Producto sin campo _WITH_MIX

**Síntoma:** Incoming subestimado (~10-20% menos) para productos donde el MIX reclasifica contactos.

**Causa:** Filtrar con `INC.MP_PRODUCT = 'X'` o `INC.MP_PRODUCT_DETAIL = 'X'` en vez de los campos `_WITH_MIX` de la tabla `BT_CX_CONTACTS_WITH_MIX`. El MIX redistribuye contactos al producto correcto — sin los campos `_WITH_MIX` se pierden los contactos reclasificados.

**Ejemplo real:** Credit Cards pierde ~11,626 contactos/mes al filtrar solo por `INC.MP_PRODUCT`.

**Fix:**
```sql
-- ❌ NUNCA (a nivel MP_PRODUCT):
WHERE INC.MP_PRODUCT = 'Credit Cards'

-- ❌ NUNCA (a nivel MP_PRODUCT_DETAIL):
WHERE INC.MP_PRODUCT_DETAIL = '[Subproducto]'

-- ✅ SIEMPRE (a nivel MP_PRODUCT):
WHERE INC.MP_PRODUCT_WITH_MIX = 'Credit Cards'

-- ✅ SIEMPRE (a nivel MP_PRODUCT_DETAIL):
WHERE INC.MP_PRODUCT_DETAIL_WITH_MIX = '[Subproducto]'
-- Usando FROM `meli-bi-data.WHOWNER.BT_CX_CONTACTS_WITH_MIX` INC
```

**⚠️ La regla aplica a AMBOS niveles de producto.** Solo sampling (`BT_CX_STUDIO_SAMPLE`) usa `INC.MP_PRODUCT_DETAIL_WITH_MIX` directamente (join a `BT_CX_CONTACTS_WITH_MIX`).

---

## Error 20: Driver con Estado Actual en vez de Foto de Fin de Mes

**Síntoma:** Driver de un mes pasado difiere del valor reportado históricamente. El CR calculado no coincide con el CR oficial.

**Causa:** Tablas transaccionales (como `BT_CCARD_PURCHASE`) reflejan el estado ACTUAL de las transacciones, no el estado al cierre del mes. Las transacciones cambian de estado con el tiempo (ej: `pending` → `processed`, `pending` → `cancelled`).

**Productos afectados:** Credit Cards (confirmado), potencialmente otros drivers Flow sobre tablas transaccionales.

**Fix:** Verificar si el driver file tiene instrucciones de foto de fin de mes. Si la tabla tiene columna de carga (`LOAD_DT`, `DL_LOAD_ID`) → usarla para limitar al cierre del período. Si no → advertir al analista que el driver puede diferir del valor histórico.

**⚠️ Drivers Stock (Credits, Insurtech) ya usan `LAST_DAY` correctamente. Este error aplica principalmente a drivers Flow sobre tablas transaccionales.**

---

## Error 18: Muestreo Ejecutado en el Parent Agent

**Síntoma:** El parent agent ejecuta queries de muestreo (`BT_CX_STUDIO_SAMPLE`) directamente en su contexto. El CSV de conversaciones llena el context window. Luego pierde contexto de pasos anteriores y re-ejecuta en loop.

**Causa:** No delegar PASO 4 al sub-agente de muestreo.

**Fix:** El muestreo SIEMPRE se delega al sub-agente (`cr-analysis/agents/sampling-agent.md`). El parent:
1. Compila el brief con parámetros y elementos priorizados
2. Spawn sub-agente via Task tool
3. Recibe hallazgos estructurados (sin CSV raw)

```
❌ NUNCA ejecutar queries de BT_CX_STUDIO_SAMPLE en el parent
✅ SIEMPRE delegar via sub-agente
```

**Señales de alerta:**
- El parent está por escribir una query con `BT_CX_STUDIO_SAMPLE` → PARAR y delegar
- FASE 3.9 detecta "muestreo faltante" después de haberlo ejecutado → el contexto se perdió, leer `_findings.md`
- El parent está re-ejecutando muestreo que ya hizo → loop detectado, leer `_findings.md`

---

## Error 21: CR Mensualizado con Pocos Días de Datos

**Síntoma:** CR Mensualizado calculado con <7 días transcurridos en P2. La proyección lineal produce valores extremos o poco representativos (ej: 3 días proyectados a 30 generan factor ×10).

**Causa:** El usuario eligió CR Mensualizado pero P2 tiene muy pocos días de datos para una proyección confiable.

**Fix:** Advertir al analista antes de presentar resultados:
```
⚠️ P2 tiene solo X días de datos — la proyección mensualizada (factor ×Y) puede ser poco representativa.
Considerar usar CR Diario como alternativa si los resultados parecen atípicos.
```

**Señales de alerta:**
- Factor de proyección > ×4 (menos de ~7 días de un mes de 30)
- CR Mensualizado > 2× el CR de P1 sin causa evidente
- Δ Inc proyectado muy alto comparado con variaciones históricas del producto

---

## Error 22: Uso de Tablas y Campos Deprecados

**Síntoma:** Query falla con error de tabla/campo no encontrado, o CR incorrecto por falta del MIX pre-calculado.

**Causa:** Uso de la tabla `BT_CX_CONTACTS` (deprecada) en lugar de `BT_CX_CONTACTS_WITH_MIX`, o uso de patrones `COALESCE(MIX.INCOMING_PRODUCT_MIX, 1.0)` con `LEFT JOIN LK_CX_CASES_PRODUCTS_BY_MIX`.

**Tabla de sustitución:**

| Deprecado | Vigente |
|-----------|---------|
| `FROM BT_CX_CONTACTS INC` | `FROM BT_CX_CONTACTS_WITH_MIX INC` |
| `LEFT JOIN LK_CX_CASES_PRODUCTS_BY_MIX MIX ON ...` | **Eliminar** — ya no existe JOIN separado |
| `SUM(COALESCE(MIX.INCOMING_PRODUCT_MIX, 1.0))` | `SUM(INC.INCOMING_PRODUCT_MIX)` |
| `COALESCE(MIX.MP_PRODUCT_DETAIL, INC.MP_PRODUCT_DETAIL)` | `INC.MP_PRODUCT_DETAIL_WITH_MIX` |
| `COALESCE(MIX.MP_PRODUCT, INC.MP_PRODUCT)` | `INC.MP_PRODUCT_WITH_MIX` |
| `DATE(INC.INCOMING_CASE_DATE)` | `DATE(INC.FIRST_OUTGOING_CASE_DATE)` |
| `COALESCE(INC.CI_REASON_ID, 0) NOT IN (2592, 6588)` | **Eliminar** — cubierto por `FLAG_EXCLUDE_NUMERATOR_HR` |
| `FLAG_EXCLUDE_NUMERATOR_CR = 0 OR ORIGIN_TABLE = 'BT_CX_CLAIMS_CR'` | `FLAG_EXCLUDE_NUMERATOR_HR = 0` + `CAST(FLAG_AUTO AS INT64) = 0` + `MP_PRODUCT_DETAIL_WITH_MIX IS NOT NULL` |

**Fix:** Reemplazar sistemáticamente en todo snippet SQL que use incoming de `BT_CX_CONTACTS`. La tabla `BT_CX_CONTACTS_WITH_MIX` ya incorpora el JOIN a `LK_CX_CASES_PRODUCTS_BY_MIX` internamente.
