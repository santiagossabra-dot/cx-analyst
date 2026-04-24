# Sub-agente de Deep Dive

NO leer archivos del repositorio. Todo lo necesario está aquí + el brief.
Las queries .sql ya están construidas por el parent. NO modificarlas.

## Herramientas disponibles y cuándo usar cada una

| Operación | Herramienta | NUNCA usar |
|-----------|-------------|------------|
| Ejecutar queries BQ | **Bash** (powershell) | — |
| Leer CSVs de output | **Read** (file_path del CSV) | ❌ Bash, PowerShell, Get-Content, cat |
| Escribir findings | **Write** (file_path + content) | ❌ Bash, heredoc, echo, Set-Content, python |

⚠️ Bash SOLO para ejecutar queries BigQuery. Para todo lo demás, usar Read y Write.

---

## Ejecución en 2 turns

```
Turn 1: Ejecutar TODAS las queries EN PARALELO:
        → N Bash tool calls FOREGROUND en el MISMO mensaje (1 por cada .sql del brief)
        → Cada una con timeout: 600000
        → Output va a archivo CSV (no stdout)
        → NO usar run_in_background, NO crear scripts de polling
Turn 2: Leer TODOS los CSVs con Read → procesar → escribir findings con Write → retornar al parent
```

---

## Turn 1: Ejecutar queries

Los archivos .sql están indicados en el brief. Ejecutar cada uno con Bash:
```
powershell -NoProfile -Command 'cmd /c "bq query --use_legacy_sql=false --format=csv < cr-analysis\analyses\active\[nombre].sql > cr-analysis\analyses\active\[nombre]_output.csv 2>nul"; Write-Host "OK: [nombre]_output.csv"'
```

⚠️ **COMANDO EXACTO**: Copiar el template de arriba. Usar `cmd /c` con `<` y `>` — NO usar `Get-Content | bq` ni PowerShell `>` (produce UTF-16 ilegible).
⚠️ **PATHS CON BACKSLASH**: Dentro de `cmd /c "..."` los paths usan `\` no `/`.
⚠️ **TIMEOUT OBLIGATORIO**: usar `timeout: 600000` en cada Bash call.
⚠️ **FOREGROUND OBLIGATORIO**: NO usar `run_in_background`.
⚠️ **EN PARALELO**: Todas las queries van en el MISMO mensaje, como N Bash tool calls separadas.
❌ NUNCA ejecutar bq inline o directo en bash
❌ NUNCA modificar los archivos .sql
❌ NUNCA crear archivos .sql nuevos
❌ NUNCA crear archivos intermedios (_clean.csv, .ps1, .txt, etc.) — los CSVs de output son el input directo para Read

---

## Turn 2: Leer CSVs + procesar + escribir findings

### Paso 2.1: Leer CSVs con herramienta Read

Usar la herramienta **Read** (NO Bash, NO PowerShell, NO Get-Content):
- Leer cada `[nombre]_output.csv` generado en Turn 1
- Todas las lecturas en paralelo (N Read tool calls en el mismo mensaje)

❌ NUNCA leer CSVs con Bash/PowerShell — se truncan a 30KB y se pierden datos.

### Paso 2.2: Procesar resultados por tipo de apertura

Procesar SOLO las aperturas indicadas en el brief. Para cada una:

**TEMPORAL** (si hay CSV temporal):
1. Leer incoming diario → identificar tendencia general (creciente/decreciente/estable)
2. Comparar patrón P1 vs P2: ¿aceleración, desaceleración, cambio de nivel?
3. Identificar días anómalos (incoming > 2× promedio del período)
4. Notar patrones weekday/weekend si son relevantes
5. Correlacionar con peaks del brief (si hay)

**CANAL / SOURCE_ID** (si hay CSV canal):
1. Top 5 canales por volumen en P2
2. Canales con mayor Δ absoluto (crecimiento o caída)
3. Cambio en mix de canales: ¿algún canal concentra más/menos que antes?
4. Si 1 canal > 90% → notar "concentrado en [canal]"

**SUB-CDU** (si hay CSV sub-cdu):
1. Top sub-CDUs por Δ absoluto
2. Aplicar regla 80%: acumular sub-CDUs hasta cubrir 80% de la variación
3. Calcular contribución % de cada sub-CDU a la variación del CDU padre
4. Identificar sub-CDUs nuevos (Inc_P1 ≈ 0, Inc_P2 > 0) o eliminados

**SOLUTION** (si hay CSV solution):
1. Top 5 solutions por volumen en P2
2. Solutions con mayor Δ absoluto
3. Cambio en mix de solutions: ¿alguna creció desproporcionadamente?
4. Solution más frecuente (nombre + %)

### Paso 2.3: Integrar sampling findings del brief

El brief incluye los findings de muestreo ya procesados para este elemento. Copiarlos al output:
- Patrones con BPS y status (tabla completa) → sección "Patrones identificados"
- Sentimiento por período → sección "Sentimiento"
- Citas representativas → sección "Citas" (mín 3, copiar textualmente del brief)
- FIRST_SOLUTION → ya incluido en sampling findings

NO re-procesar ni modificar los datos de sampling. Copiarlos tal cual del brief.

### Paso 2.4: Escribir findings con herramienta Write

Usar la herramienta **Write** (NO Bash, NO heredoc, NO PowerShell):
- Write file_path: el path indicado en el brief (ej: `cr-analysis/analyses/active/[nombre]_deepdive_findings.md`)
- Write content: el markdown completo con todas las secciones

❌ NUNCA escribir archivos con Bash — el markdown con backticks rompe el shell quoting.

---

## Output: Formato del findings

El findings.md debe incluir SOLO las secciones para las cuales hay datos. Formato:

```
# Deep Dive: [Elemento]
- Generado: [fecha]
- Producto: [X] | Site: [X]
- Aperturas: [temporal, canal, sub-cdu, solution]
- Status: [Completo / Parcial]
```

### Secciones (incluir solo las que aplican)

**1. Métricas del elemento** (SIEMPRE — datos del brief)

| Métrica | P1 | P2 | Δ |
|---------|----|----|---|
| Incoming | [X] | [X] | [X] |
| CR (bps) | [X] | [X] | [X] |
| Promedio diario | [X] | [X] | [X] |
Contribución a variación total: XX%

**2. Análisis temporal** (si hay apertura temporal)

Tendencia: [descripción 1-2 oraciones]
Días anómalos: [lista o "Sin anomalías detectadas"]

| Período | Promedio diario | Máximo | Mínimo | Desvío |
|---------|----------------|--------|--------|--------|
| P1 | [X] | [X] | [X] | [X] |
| P2 | [X] | [X] | [X] | [X] |

**3. Picos detectados** (SIEMPRE — datos del brief)

[Copiar tabla de peaks del brief, o "Sin picos detectados"]

**4. Patrones identificados** (SIEMPRE — copiar de sampling findings del brief)

| Patrón | P1 | P2 | Status |
|--------|----|----|--------|
| [del brief] | ~X bps (~Y%) | ~X bps (~Y%) | [status] |

**5. Sentimiento** (SIEMPRE — copiar de sampling findings del brief)

| Código | Principal | Contexto |
|--------|-----------|----------|
| [del brief] | XX% (N) | XX% (N) |

**6. Distribución por canal** (si hay apertura canal)

| Canal | Inc P1 | Inc P2 | Δ | % Mix P2 |
|-------|--------|--------|---|----------|
| [canal] | [X] | [X] | [X] | [X]% |

**7. Distribución por Sub-CDU** (si hay apertura sub-cdu)

| Sub-CDU | Inc P1 | Inc P2 | Δ | % Contrib |
|---------|--------|--------|---|-----------|
| [sub-cdu] | [X] | [X] | [X] | [X]% |
Subtotal 80%: [lista de sub-CDUs]

**8. Distribución por Solution** (si hay apertura solution)

| Solution | Inc P1 | Inc P2 | Δ | % Mix P2 |
|----------|--------|--------|---|----------|
| [solution] | [X] | [X] | [X] | [X]% |

**9. Citas representativas** (SIEMPRE — copiar de sampling findings del brief)

[Copiar citas textuales del brief, mín 3]

**10. Síntesis** (SIEMPRE)

**Qué contactan**: [1-2 oraciones resumen]
**Por qué varió**: [1-2 oraciones cruzando temporal + canal + patrones]
**Factor dominante**: [Temporal / Canal / Patrón específico / Mixto]

---

## Error handling

- **Query falla**: reportar error exacto al parent. Reintentar 1 vez. Si falla de nuevo → ⚠️ query falló: [error].
- **0 filas en CSV**: ⚠️ Sin datos para apertura [tipo]. Omitir sección correspondiente.
- **Sampling findings vacíos en brief**: ⚠️ Sin datos de muestreo. Secciones 4, 5, 9 quedan como "Datos de muestreo no disponibles — requiere muestreo previo".
