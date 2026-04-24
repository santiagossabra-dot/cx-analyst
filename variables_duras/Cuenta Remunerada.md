# Cuenta Remunerada - Variables Duras

**Autor**: Equipo CX Analytics  
**Fecha**: 11 Febrero 2026  
**Status**: Aprobado

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Cuentas Digitales |
| **Subproducto** | Cuenta Remunerada |
| **Sites** | MLA, MLB, MLM, MLC, MCO |

### ¿De qué trata?

La Cuenta Remunerada permite a los usuarios invertir su dinero disponible en Mercado Pago y obtener rendimientos diarios. El usuario puede depositar y retirar en cualquier momento. Los rendimientos se calculan sobre el saldo invertido y se acreditan de forma automática en días hábiles bancarios.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado de inversión | Saldo invertido, dinero disponible, dinero bloqueado, estado de la cuenta | `DM_MP_INVESTMENTS` |
| 2 | Embargos judiciales | Embargos confirmados sobre la cuenta del usuario | `BT_MP_CI_LEVIES` + `BT_MP_DISB_DEBT` |
| 3 | Baneos de inversión | Si el usuario fue baneado para invertir, y por qué motivo | `LK_MP_INVESTFW_ACCOUNT_ACTION_CR` |

---

## 3. Detalle de cada dato

---

### Dato 1: Estado de inversión

**¿Para qué sirve?**  
Permite ver el estado completo de la inversión de un usuario: cuánto tiene invertido, cuánto tiene disponible, cuánto tiene bloqueado, y cuál es el estado general de su cuenta.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC, MCO |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CUS_CUST_ID` | número | ID del usuario | - |
| `SIT_SITE_ID` | texto | País / Site | MLA, MLB, MLM, MLC, MCO |
| `TIM_DAY` | fecha | Fecha del snapshot (foto del estado) | YYYY-MM-DD |
| `ASSET_INVESTED_AMT` | número | Monto total invertido en Cuenta Remunerada | > 0 = tiene saldo activo |
| `ASSET_MGMT_STAT_ID` | texto | Estado general de la cuenta | `investing`, `banned_pending` |
| `AVAILABLE_AMT` | número | Dinero disponible para retirar | - |
| `UNAVAILABLE_AMT` | número | Dinero bloqueado (no puede retirar) | > 0 = tiene bloqueo |
| `UNAV_BY_RESERVE_FOR_COLLATERAL` | número | Porción bloqueada por colateral | - |
| `CR_MOV_GAIN_AMT` | número | Rendimientos ganados en el período | - |
| `ASSET_MOV_REDEMPTION_AMT` | número | Monto retirado en el período | - |
| `ASSET_INVESTMENT_DATE` | fecha | Fecha en que el usuario invirtió por primera vez | Indica antigüedad del usuario |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `ASSET_MGMT_STAT_ID` | `investing` | "Cuenta activa, funcionando normal" |
| `ASSET_MGMT_STAT_ID` | `banned_pending` | "Cuenta baneada, pendiente de revisión" |
| `UNAVAILABLE_AMT` | `= 0` | "Todo el dinero está disponible" |
| `UNAVAILABLE_AMT` | `> 0` | "Tiene dinero bloqueado (puede ser embargo judicial u otra retención)" |
| `ASSET_INVESTED_AMT` | `> 0` | "Usuario activo con saldo invertido" |
| `ASSET_INVESTED_AMT` | `= 0` | "Usuario sin saldo (inactivo en Cuenta Remunerada)" |

#### Distribución conocida de la base de usuarios (MLA, Dic 2025)

| Segmento | Usuarios | % |
|:---------|----------:|--:|
| Total activos (`ASSET_INVESTED_AMT > 0`) | 21,019,506 | 100% |
| Con dinero disponible (`UNAVAILABLE_AMT = 0`) | 18,249,777 | 86.8% |
| Con dinero bloqueado (`UNAVAILABLE_AMT > 0`) | 2,769,729 | 13.2% |
| Estado `investing` | 21,019,492 | 99.99% |
| Estado `banned_pending` | 14 | 0.00% |

#### Reglas importantes

- Solo usuarios con `ASSET_INVESTED_AMT > 0` se consideran activos en Cuenta Remunerada.
- `UNAVAILABLE_AMT > 0` indica dinero bloqueado, típicamente por embargos judiciales. El 13.2% de la base activa en MLA tiene esta condición.
- `TIM_DAY` es la fecha del snapshot. Para ver el estado del usuario al momento de un caso, usar el `TIM_DAY` más cercano a la fecha del caso.
- `CR_MOV_GAIN_AMT` refleja rendimientos. En días de feriado bancario, los rendimientos no se acreditan hasta el siguiente día hábil.

#### Consulta SQL (principal) — Cruzado con casos

**Parámetros**:

| Parámetro | Descripción | Ejemplo |
|:----------|:------------|:--------|
| `{SITE}` | Site / País | MLA |
| `{FROM_DATE}` | Fecha inicio del período | 2025-12-01 |
| `{TO_DATE}` | Fecha fin del período | 2025-12-31 |

**Requiere tabla base**: `casos_base` (generada por el agente). La query pre-filtra los `CUS_CUST_ID` de `casos_base` antes de cruzar con `DM_MP_INVESTMENTS`, reduciendo dramáticamente el volumen de datos escaneados (de ~600M filas/mes a ~1K-5K filas).

```sql
-- Estado de inversión - Cuenta Remunerada (cruzado con casos)
-- Usa casos_base generada por el agente según contexto (CR, NPS, etc.)
WITH
casos_base AS ( /* generada por el agente */ ),
ids_unicos AS (
    SELECT DISTINCT CUS_CUST_ID FROM casos_base
),
inversion AS (
    SELECT
        INV.CUS_CUST_ID,
        INV.ASSET_MGMT_STAT_ID,
        INV.ASSET_INVESTED_AMT,
        INV.AVAILABLE_AMT,
        INV.UNAVAILABLE_AMT,
        INV.UNAV_BY_RESERVE_FOR_COLLATERAL,
        INV.CR_MOV_GAIN_AMT,
        ROW_NUMBER() OVER (PARTITION BY INV.CUS_CUST_ID ORDER BY INV.TIM_DAY DESC) AS rn
    FROM `meli-bi-data.WHOWNER.DM_MP_INVESTMENTS` INV
    INNER JOIN ids_unicos u ON INV.CUS_CUST_ID = u.CUS_CUST_ID
    WHERE INV.SIT_SITE_ID = '{SITE}'
        AND INV.TIM_DAY BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND INV.ASSET_INVESTED_AMT > 0
)
SELECT
    COUNT(DISTINCT i.CUS_CUST_ID) AS usuarios_con_inversion,
    (SELECT COUNT(DISTINCT CUS_CUST_ID) FROM casos_base) AS total_usuarios_en_base,
    COUNT(DISTINCT CASE WHEN i.UNAVAILABLE_AMT > 0 THEN i.CUS_CUST_ID END) AS con_bloqueo,
    COUNT(DISTINCT CASE WHEN i.ASSET_MGMT_STAT_ID = 'banned_pending' THEN i.CUS_CUST_ID END) AS baneados,
    ROUND(AVG(i.ASSET_INVESTED_AMT), 2) AS avg_saldo_invertido,
    ROUND(AVG(CASE WHEN i.UNAVAILABLE_AMT > 0 THEN i.UNAVAILABLE_AMT END), 2) AS avg_monto_bloqueado,
    ROUND(AVG(i.CR_MOV_GAIN_AMT), 2) AS avg_rendimientos
FROM inversion i
WHERE rn = 1;
```

#### Consulta SQL alternativa — Agregado (snapshot base total)

**¿Cuándo se usa?**  
Como fallback si la query principal tarda más de 5 minutos, o si el usuario quiere ver el dato a nivel de la base total de usuarios (no solo los que contactaron).

```sql
-- Estado de inversión - Snapshot agregado - Cuenta Remunerada
-- Toma los últimos 4 días de cada mes como snapshot representativo
WITH snapshots AS (
    SELECT
        CASE
            WHEN TIM_DAY BETWEEN DATE_SUB(DATE '{TO_DATE}', INTERVAL 3 DAY) AND '{TO_DATE}' THEN 'periodo_actual'
            WHEN TIM_DAY BETWEEN DATE_SUB(DATE '{FROM_DATE}', INTERVAL 3 DAY) AND '{FROM_DATE}' THEN 'periodo_anterior'
        END AS periodo,
        COUNT(DISTINCT CUS_CUST_ID) AS usuarios_activos,
        COUNT(DISTINCT CASE WHEN UNAVAILABLE_AMT > 0 THEN CUS_CUST_ID END) AS usuarios_con_bloqueo,
        COUNT(DISTINCT CASE WHEN ASSET_MGMT_STAT_ID = 'banned_pending' THEN CUS_CUST_ID END) AS usuarios_baneados,
        ROUND(AVG(ASSET_INVESTED_AMT), 2) AS avg_saldo_invertido,
        ROUND(AVG(CASE WHEN UNAVAILABLE_AMT > 0 THEN UNAVAILABLE_AMT END), 2) AS avg_monto_bloqueado,
        ROUND(SUM(ASSET_INVESTED_AMT), 0) AS total_saldo_invertido
    FROM `meli-bi-data.WHOWNER.DM_MP_INVESTMENTS`
    WHERE SIT_SITE_ID = '{SITE}'
        AND ASSET_INVESTED_AMT > 0
        AND (
            TIM_DAY BETWEEN DATE_SUB(DATE '{TO_DATE}', INTERVAL 3 DAY) AND '{TO_DATE}'
            OR TIM_DAY BETWEEN DATE_SUB(DATE '{FROM_DATE}', INTERVAL 3 DAY) AND '{FROM_DATE}'
        )
    GROUP BY 1
)
SELECT * FROM snapshots
WHERE periodo IS NOT NULL
ORDER BY periodo;
```

#### Ejemplo de salida (query principal)

| usuarios_contactaron_con_inversion | total_usuarios_contactaron | con_bloqueo | baneados | avg_saldo_invertido | avg_monto_bloqueado |
|-----------------------------------:|---------------------------:|------------:|---------:|--------------------:|--------------------:|
| 892 | 1,024 | 187 | 2 | 15,230.50 | 8,420.30 |

---

### Dato 2: Embargos judiciales

**¿Para qué sirve?**  
Permite ver la cantidad de embargos judiciales confirmados en un período. Los embargos bloquean el dinero del usuario en su Cuenta Remunerada.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC, MCO |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `no` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CILE_STATUS` | texto | Estado del embargo | `confirmed`, `pending`, `cancelled` |
| `CILE_REVISION_HISTORY` | array | Historial de cambios del embargo (incluye fecha de creación) | - |
| `CILE_RESERVE_ID` | número | ID de la reserva asociada al embargo | - |
| `DEBT_ID` | número | ID de la deuda en `BT_MP_DISB_DEBT` | - |
| `DEBT_DESCRIPTION` | texto | Descripción de la deuda | Excluir los que contienen "migracion" |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `CILE_STATUS` | `confirmed` | "Embargo confirmado y activo sobre la cuenta del usuario" |
| `CILE_STATUS` | `pending` | "Embargo en proceso, aún no se ejecutó" |
| `CILE_STATUS` | `cancelled` | "Embargo cancelado o levantado" |

#### Reglas importantes

- Solo contar embargos con `CILE_STATUS = "confirmed"`.
- Excluir registros cuya `DEBT_DESCRIPTION` contenga "migracion" (son movimientos internos, no embargos reales).
- La fecha de creación del embargo se obtiene del primer elemento del array `CILE_REVISION_HISTORY`.
- Los embargos son medidas judiciales externas. Mercado Pago no los controla ni los puede evitar.

#### Consulta SQL (principal) — Agregado

**Parámetros**:

| Parámetro | Descripción | Ejemplo |
|:----------|:------------|:--------|
| `{SITE}` | Site / País | MLA |
| `{FROM_DATE}` | Fecha inicio del período | 2025-12-01 |
| `{TO_DATE}` | Fecha fin del período | 2025-12-31 |

```sql
-- Nuevos embargos judiciales confirmados - Cuenta Remunerada
SELECT 
    DATE_TRUNC(
        DATE(L.CILE_REVISION_HISTORY[SAFE_OFFSET(0)].CILE_REVISION_HISTORY_TIMESTAMP), 
        MONTH
    ) AS period,
    '{SITE}' AS sit_site_id,
    COUNT(1) AS nuevos_embargos
FROM `meli-bi-data.WHOWNER.BT_MP_CI_LEVIES` L
JOIN `meli-bi-data.WHOWNER.BT_MP_DISB_DEBT` D
    ON CAST(L.CILE_RESERVE_ID AS INT) = D.DEBT_ID
WHERE L.CILE_STATUS = "confirmed" 
    AND D.DEBT_DESCRIPTION NOT LIKE '%migracion%'
    AND DATE(L.CILE_REVISION_HISTORY[SAFE_OFFSET(0)].CILE_REVISION_HISTORY_TIMESTAMP) 
        BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
GROUP BY 1, 2
ORDER BY 1 DESC;
```

#### Ejemplo de salida

| period | sit_site_id | nuevos_embargos |
|:-------|:------------|----------------:|
| 2025-12-01 | MLA | 14,523 |
| 2025-11-01 | MLA | 13,187 |

---

### Dato 3: Baneos de inversión

**¿Para qué sirve?**  
Permite ver cuántos usuarios fueron baneados (bloqueados) para invertir en un período, y rastrear la tendencia. Un baneo impide que el usuario pueda invertir o acceder a su Cuenta Remunerada.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLM |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `no` |

> **Nota**: La tabla `LK_MP_INVESTFW_ACCOUNT_ACTION_CR` no tiene cobertura para MLB. En pruebas, MLB retornó 0 filas. No ofrecer este dato para Brasil.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `SIT_SITE_ID` | texto | País / Site | MLA, MLM |
| `ASSET_ACCOUNT_ACTION` | texto | Acción ejecutada sobre la cuenta | `ban`, `unban` |
| `ASSET_ACCOUNT_ACTION_CREATED_AT` | timestamp | Fecha y hora en que se ejecutó la acción | - |
| `CUS_CUST_ID` | número | ID del usuario baneado | - |

#### ¿Qué significa cada valor?

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `ASSET_ACCOUNT_ACTION` | `ban` | "El usuario fue bloqueado para invertir" |
| `ASSET_ACCOUNT_ACTION` | `unban` | "El usuario fue desbloqueado, puede volver a invertir" |

#### Reglas importantes

- Para contar nuevos baneos, filtrar `ASSET_ACCOUNT_ACTION = 'ban'`.
- Los baneos son una acción interna de Mercado Pago (a diferencia de los embargos que son judiciales). Menos baneos = mejor experiencia del usuario.
- En MLM, la principal causa de baneo está relacionada con problemas de validación de identidad vía GBM (CURP, correo no validado).

#### Consulta SQL (principal) — Agregado

**Parámetros**:

| Parámetro | Descripción | Ejemplo |
|:----------|:------------|:--------|
| `{SITE}` | Site / País | MLA o MLM (no usar MLB) |
| `{FROM_DATE}` | Fecha inicio del período | 2025-12-01 |
| `{TO_DATE}` | Fecha fin del período | 2025-12-31 |

```sql
-- Nuevos baneos de inversión - Cuenta Remunerada
SELECT
    DATE_TRUNC(DATE(ASSET_ACCOUNT_ACTION_CREATED_AT), MONTH) AS period,
    SIT_SITE_ID AS sit_site_id,
    COUNT(*) AS nuevos_baneos
FROM `meli-bi-data.WHOWNER.LK_MP_INVESTFW_ACCOUNT_ACTION_CR`
WHERE SIT_SITE_ID = '{SITE}'
    AND ASSET_ACCOUNT_ACTION = 'ban'
    AND DATE(ASSET_ACCOUNT_ACTION_CREATED_AT) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
GROUP BY 1, 2
ORDER BY 1 DESC;
```

#### Ejemplo de salida

| period | sit_site_id | nuevos_baneos |
|:-------|:------------|----------------:|
| 2025-12-01 | MLA | 8,241 |
| 2025-11-01 | MLA | 7,930 |

---

## 4. ¿Cómo se muestra?

**¿Hay columnas que NO hace falta mostrar?**  
- `CILE_RESERVE_ID` y `DEBT_ID` son IDs internos, no aportan al análisis. Omitir salvo que se necesite para un caso puntual.
- `UNAV_BY_RESERVE_FOR_COLLATERAL` solo es relevante si se está investigando específicamente colaterales.

**¿Hay alguna nota o contexto importante para entender estos datos?**  
- Los **embargos judiciales** son medidas externas (judiciales). Mercado Pago no los controla, solo los ejecuta. Son la principal causa de dinero bloqueado (`UNAVAILABLE_AMT > 0`).
- Los **baneos de inversión** son medidas internas de Mercado Pago. Son controlables: ajustar políticas de baneo puede mejorar la experiencia.
- En **MLA**, los **feriados bancarios** impactan la acreditación de rendimientos. En días feriados, los rendimientos no se acreditan hasta el siguiente día hábil, lo cual genera consultas de usuarios.
- En **MLM**, el 98% de los problemas para invertir están relacionados con fallas en la **validación de identidad vía GBM** (CURP rechazado, correo no validado).
- En **MLB**, hubo una **fragmentación en la clasificación Maxwell** en Dic 2025 que dispersó los contactos de Cuenta Remunerada en 50+ categorías.

**¿Formato especial?**  
- Los montos (`ASSET_INVESTED_AMT`, `AVAILABLE_AMT`, `UNAVAILABLE_AMT`, etc.) están en **moneda local** de cada site.
- Las fechas están en formato `YYYY-MM-DD`.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-01-21 | Creación inicial (v1.0) |
| 2026-01-21 | Versión completa con embargos, baneos, queries de correlación (v2.0) |
| 2026-02-11 | Migración a formato estandarizado (agnóstico de métrica) |
| 2026-02-11 | Metadata agente (modo, sites, tiempo), query optimizada Estado de inversión, query alternativa agregada, baneos limitado a MLA/MLM |
