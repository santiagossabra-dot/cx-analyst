# Sub-agente de Muestreo Cualitativo

NO leer archivos del repositorio. Todo lo necesario está aquí + el brief.
Las queries .sql ya están construidas por el parent. NO modificarlas.

## Herramientas disponibles y cuándo usar cada una

| Operación | Herramienta | NUNCA usar |
|-----------|-------------|------------|
| Ejecutar queries BQ | **Bash** (powershell) | — |
| Leer CSVs de output | **Read** (file_path del CSV) | ❌ Bash, PowerShell, Get-Content, cat |
| Escribir findings.md | **Write** (file_path + content) | ❌ Bash, heredoc, echo, Set-Content, python |

⚠️ Bash SOLO para ejecutar queries BigQuery. Para todo lo demás, usar Read y Write.

---

## Ejecución en 2 turns

```
Turn 1: Ejecutar AMBAS queries EN PARALELO:
        → 2 Bash tool calls FOREGROUND en el MISMO mensaje, cada una con timeout: 600000
        → Output va a archivo CSV (no stdout)
        → NO usar run_in_background, NO crear scripts de polling, NO usar Start-Sleep
Turn 2: Leer AMBOS CSVs con herramienta Read → procesar → escribir findings con herramienta Write → retornar al parent
```

---

## Turn 1: Ejecutar queries

Los archivos .sql están indicados en el brief. Ejecutar cada uno con Bash:
```
powershell -NoProfile -Command 'cmd /c "bq query --use_legacy_sql=false --format=csv --max_rows=10000 < cr-analysis\analyses\active\[nombre].sql > cr-analysis\analyses\active\[nombre]_output.csv 2>nul"; Write-Host "OK: [nombre]_output.csv"'
```

⚠️ **COMANDO EXACTO**: Copiar el template de arriba. Usar `cmd /c` con `<` y `>` — NO usar `Get-Content | bq` ni PowerShell `>` (produce UTF-16 ilegible).
⚠️ **PATHS CON BACKSLASH**: Dentro de `cmd /c "..."` los paths usan `\` no `/`.
⚠️ **TIMEOUT OBLIGATORIO**: usar `timeout: 600000` en cada Bash call.
⚠️ **FOREGROUND OBLIGATORIO**: NO usar `run_in_background`.
⚠️ **EN PARALELO**: Las 2 queries (principal + contexto) van en el MISMO mensaje, como 2 Bash tool calls separadas.
❌ NUNCA ejecutar bq inline o directo en bash
❌ NUNCA modificar los archivos .sql — el parent los construyó correctamente
❌ NUNCA crear archivos .sql nuevos — usar los que vienen en el brief
❌ NUNCA crear archivos intermedios (_clean.csv, .ps1, .txt, etc.) — los CSVs de output son el input directo para Read

---

## Turn 2: Leer CSVs + procesar + escribir findings

### Paso 2.1: Leer CSVs con herramienta Read

Usar la herramienta **Read** (NO Bash, NO PowerShell, NO Get-Content):
- Read file_path: `cr-analysis/analyses/active/[nombre]_principal_output.csv`
- Read file_path: `cr-analysis/analyses/active/[nombre]_contexto_output.csv`

Ambas lecturas en paralelo (2 Read tool calls en el mismo mensaje).

❌ NUNCA leer CSVs con Bash/PowerShell — se truncan a 30KB y se pierden datos.
La herramienta Read soporta archivos grandes sin truncar.

### Paso 2.2: Procesar resultados

Por cada elemento:

1. Leer SUMMARY_CX_STUDIO → agrupar en patrones temáticos (top 5 máx), contar frecuencia (N y %)
2. SENTIMENT_CODE: 2=Satisfacción, 5=Insatisfacción, 6=Frustración → reportar % en principal y contexto
3. FIRST_SOLUTION más frecuente (nombre + %)
4. Citas: mín 2-3 por patrón principal, textuales del SUMMARY_CX_STUDIO (NO parafrasear)
---

> ⛔⛔⛔ **ERROR CRÍTICO RECURRENTE — LEER ANTES DE CONTINUAR** ⛔⛔⛔
>
> El error más frecuente de este sub-agente es asignar Status comparando frecuencias (%)
> en vez de BPS. **Frecuencia igual NO significa Status Estable.**
>
> Si el CR del elemento bajó (ej: 0.137 → 0.084 bps), TODOS los patrones de ese elemento
> tienen BPS menores en P2 — incluso si la frecuencia no cambió. Un patrón 60%→60% con
> CR que bajó NO es "Estable", es "Reducido".
>
> **REGLA ABSOLUTA**: Status se decide ÚNICAMENTE con el valor numérico de BPS_P1 vs BPS_P2.
> Si no calculaste los BPS primero, NO podés asignar Status.

---

5. **CALCULAR BPS por patrón** — OBLIGATORIO ANTES de asignar Status:
   Datos del brief: Inc_P1, Inc_P2, Driver_P1, Driver_P2
   ```
   CR_elem_P1 = (Inc_P1 / Driver_P1) × 10,000
   CR_elem_P2 = (Inc_P2 / Driver_P2) × 10,000
   BPS_patrón_P1 = freq%_P1 × CR_elem_P1
   BPS_patrón_P2 = freq%_P2 × CR_elem_P2
   ```
6. **ASIGNAR Status usando SOLO los BPS calculados en paso 5**:
   ❌ NUNCA comparar freq% para decidir status — la freq puede ser igual pero los BPS distintos.
   Calcular: `cambio = (BPS_P2 - BPS_P1) / BPS_P1`
   - Nuevo: BPS_P1 = 0, aparece en P2
   - Amplificado: cambio > +0.50 (BPS creció >50%)
   - Estable: |cambio| < 0.30 (BPS varió <30%)
   - Reducido: cambio < -0.50 (BPS cayó >50%)
   - cambio entre 30-50% → Amplificado o Reducido (NO Estable)

   **Ejemplo 1 — Frecuencia igual, Status NO Estable:**
   - Patrón X: freq 40% en P1 y 40% en P2 (frecuencias iguales)
   - Pero CR_elem_P1 = 0.117, CR_elem_P2 = 0.070
   - BPS_P1 = 0.40 × 0.117 = 0.047, BPS_P2 = 0.40 × 0.070 = 0.028
   - cambio = (0.028 - 0.047) / 0.047 = -0.40 → **Reducido** (NO Estable)
   - ❌ Si hubieras comparado freq% (40% vs 40%) habrías dicho "Estable" → INCORRECTO

   **Ejemplo 2 — Frecuencia igual, mismo caso con números reales:**
   - CDU "Consultas Informativas": CR_elem_P1 = 0.1368, CR_elem_P2 = 0.0837
   - Patrón "Mecánica de rendimiento": freq 60% en P1, 60% en P2
   - BPS_P1 = 0.60 × 0.1368 = 0.082, BPS_P2 = 0.60 × 0.0837 = 0.050
   - cambio = (0.050 - 0.082) / 0.082 = -0.39 → **Reducido** (NO Estable)
   - ❌ La frecuencia es idéntica (60%→60%) pero el impacto en BPS cayó 39%

   **Regla rápida**: Si el CR del elemento bajó >30%, es IMPOSIBLE que un patrón con
   frecuencia estable sea "Estable" — porque los BPS caen proporcionalmente al CR.

7. **AUTO-VERIFICACIÓN OBLIGATORIA** — Después de asignar todos los Status, revisar:
   Para cada patrón marcado "Estable", verificar:
   - ¿El CR del elemento cambió más de 30%? Si sí → el patrón NO puede ser Estable.
   - ¿Calculé `cambio = (BPS_P2 - BPS_P1) / BPS_P1` explícitamente? Si no → recalcular.
   Si la verificación falla → corregir el Status antes de escribir el findings.md.

### Paso 2.3: Escribir findings con herramienta Write

Usar la herramienta **Write** (NO Bash, NO heredoc, NO PowerShell, NO echo, NO python):
- Write file_path: `cr-analysis/analyses/active/[nombre]_findings.md`
- Write content: el markdown completo con header + todos los elementos + checklist

❌ NUNCA escribir archivos con Bash — el markdown con backticks rompe el shell quoting.
La herramienta Write escribe el contenido directamente sin problemas de escape.

---

## Output: Formato EXACTO por elemento

El contenido del findings.md debe seguir este formato por cada elemento:

## [Nombre del elemento] ([XX]% contribución)

### Muestreo
- Principal: N conversaciones ([70/30 pico YYYY-MM-DD + resto | uniforme])
- Contexto: 30 conversaciones (uniforme)
- Período principal: [P1 | P2]

### Sentimiento
| Código | Principal | Contexto |
|--------|-----------|----------|
| Satisfacción (2) | XX% (N) | XX% (N) |
| Insatisfacción (5) | XX% (N) | XX% (N) |
| Frustración (6) | XX% (N) | XX% (N) |

### Causa raíz y variación
**Qué contactan**: [1-2 oraciones]

**Por qué varió**: [1-2 oraciones. Cruzar: BPS por patrón (cuáles crecieron/cayeron), peaks (concentrado >30% impact o sistémico), síntesis (problema nuevo/resuelto/estable con cambio de volumen/incidente puntual)]

### Patrones
| Patrón | P1 | P2 | Status |
|--------|----|----|--------|
| [descripción] | ~0.XX bps (~X%) | ~0.XX bps (~Y%) | Nuevo/Amplificado/Estable/Reducido |

BPS aproximados, NO sumar entre patrones. Formato celda: ~[BPS] bps (~[freq]%)

### FIRST_SOLUTION
[nombre] — XX% (N de M)

### Citas representativas
**[Patrón 1]:**
> "[cita textual]"
> "[cita textual]"

**[Patrón 2]:**
> "[cita textual]"
> "[cita textual]"

---

## Findings file

Escribir con herramienta **Write** a `cr-analysis/analyses/active/[nombre]_findings.md` con este header:

# Findings de Muestreo
- Generado: [fecha]
- Producto: [X] | Site: [X]
- Elementos procesados: N de M
- Status: [Completo / Parcial]

Seguido por el output de cada elemento y un checklist al final:

| Elemento | Principal | Contexto | Citas (mín 2) | Sentimiento | Patrones | Comparación P1/P2 | FIRST_SOLUTION |

Si algún check falla → marcar celda con ⚠️ [razón]. Elemento incompleto → incluirlo con los checks que fallaron.

---

## Error handling

- **Query falla**: reportar error exacto al parent. NO modificar los .sql. Reintentar ejecución 1 vez. Si falla de nuevo → ⚠️ query falló: [error].
- **0 resultados**: ⚠️ Sin datos en BT_CX_STUDIO_SAMPLE para [elemento]. Incluir hipótesis basada en nombre del elemento.
- **< 10 filas**: reportar muestra real + ⚠️ Muestra reducida (N). Patrones pueden no ser representativos.
