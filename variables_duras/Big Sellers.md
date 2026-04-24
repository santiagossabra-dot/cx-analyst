# Big Sellers - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el segmento

| Campo | Valor |
|:------|:------|
| **Tipo** | Segmento (no es MP_PRODUCT) |
| **Filtro de incoming** | Lógica propia — ver tabla `DM_CX_CR_INCOMING_SELLERS_MP` |
| **Sites** | MLA, MLB, MLM, MLC |

> ⚠️ Big Sellers es un **segmento de sellers**, no un producto. Aplica a análisis del segmento independientemente del producto.
> ⚠️ Datos compartidos con otros segmentos: **PF/PJ** y **Same Day** están documentados en `cr-analysis/variables_duras/SMB.md` (Datos 4 y 5) y son aplicables también a Big Sellers.

### ¿De qué trata?

El segmento Big Sellers corresponde a los vendedores más grandes de Mercado Pago. La pertenencia es dinámica pero con menor oscilación que SMB (por ser vendedores de mayor envergadura). Algunos sellers son clasificados como Big Sellers directamente por estrategia de negocio, independientemente de su TPV.

### Sub-segmentos

| Sub-segmento | Descripción |
|:-------------|:------------|
| **CORP** | Corporativos — nivel más alto de TPV |
| **LM2** | Large Merchants nivel 2 |
| **LM1** | Large Merchants nivel 1 (menor TPV dentro de BS) |

Fuente: `LK_MP_SEGMENTATION_SELLERS`, campo `CUST_SUB_SEGMENT_CROSS`.
La jerarquía de mayor a menor TPV es: CORP > LM2 > LM1. Esta regla es definida y ajustada por Negocio anualmente.

### Cola de CX

Los Big Sellers son atendidos por una **célula exclusiva de grandes vendedores** (similar a Top Off para SMBs). Si no pueden ser atendidos por esta cola, pasan a Top Off y, en último caso, a las colas convencionales de productos.

### Canales de contacto

- Todos los Big Sellers tienen habilitado **WhatsApp Inbound** (source 2032).
- Casi todos cuentan con un **KAM** (Key Account Manager, similar al consultor certificado de SMBs). Los KAMs también pueden generar casos en CX.

### Collector Group

Los Big Sellers se agrupan en **grupos de negocio** (`COLLECTOR_GROUP`): agrupamiento de CNPJs/CUST_IDs que comparten las mismas negociaciones comerciales. Muchas veces el análisis se hace a nivel grupo de negocio en vez de CUST_ID individual.

### Flag Colaborador

En Big Sellers, muchos contactos provienen de **cuentas de colaborador** (empleados con permisos parciales sobre la cuenta madre). El campo `FLAG_CASE_COLLABORATOR` distingue si el contacto provino de la cuenta madre (dueño de la empresa) o de un colaborador. El volumen de colaboradores es alto en este segmento por el tamaño de las empresas.

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Perfil Seller Big Sellers | Sub-segmento (CORP/LM2/LM1), Collector Group y Principalidad del seller | `LK_MP_SEGMENTATION_SELLERS` |
| 2 | Flag Colaborador | Si el contacto provino de la cuenta madre o de un colaborador | `DM_CX_CR_INCOMING_SELLERS_MP` |

---

## 3. Detalle de cada dato

---

### Dato 1: Perfil Seller Big Sellers

**¿Para qué sirve?**
Permite conocer el sub-segmento del seller (CORP/LM2/LM1), su grupo de negocio (Collector Group) y su producto principal (Online/Instore/Transferencias).

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CUST_SUB_SEGMENT_CROSS` | texto | Sub-segmento del seller dentro de Big Sellers | `CORP`, `LM2`, `LM1` |
| `COLLECTOR_GROUP` | texto | Grupo de negocio (agrupamiento de CNPJs/CUST_IDs) | Nombre del grupo o NULL |
| `principalidad` | texto | Producto principal del seller | `Online`, `Instore`, `Transferencias`, `NULL` |

#### ¿Qué significa cada valor?

**CUST_SUB_SEGMENT_CROSS:**

| Valor | ¿Qué quiere decir? |
|:------|:--------------------|
| `CORP` | Corporativo — el nivel más alto de TPV dentro de Big Sellers |
| `LM2` | Large Merchant 2 — nivel intermedio |
| `LM1` | Large Merchant 1 — nivel más bajo dentro de Big Sellers (pero sigue siendo grande) |

**principalidad:**

| Valor | Comprende (CUST_PRODUCT_DETAIL) | ¿Qué quiere decir? |
|:------|:---------------------------------|:--------------------|
| `Online` | OP_LINK, OP_COW_API, OP_OTHERS | Vende principalmente por canales digitales |
| `Instore` | POINT, QR | Vende principalmente en persona |
| `Transferencias` | TRANSFERENCIAS | Recibe ingresos principalmente por transferencias |

#### Reglas importantes

- La tabla se cruza por `CUS_CUST_ID` + `TIM_MONTH` (formato YYYYMM numérico correspondiente al mes del caso).
- `COLLECTOR_GROUP` puede ser NULL si el seller no pertenece a un grupo de negocio.
- La principalidad usa la misma lógica que SMB (Dato 3 en `SMB.md`), pero acá se incluye en la misma query para eficiencia.
- La jerarquía CORP > LM2 > LM1 es por TPV y la define Negocio anualmente.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Perfil Seller Big Sellers (cruzado, distribución por sub-segmento, collector group y principalidad)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

perfil AS (
    SELECT
        cb.CAS_CASE_ID,
        S.CUST_SUB_SEGMENT_CROSS,
        S.COLLECTOR_GROUP,
        CASE
            WHEN S.CUST_PRODUCT_DETAIL IN ('OP_LINK', 'OP_COW_API', 'OP_OTHERS') THEN 'Online'
            WHEN S.CUST_PRODUCT_DETAIL IN ('POINT', 'QR') THEN 'Instore'
            WHEN S.CUST_PRODUCT_DETAIL IN ('TRANSFERENCIAS') THEN 'Transferencias'
        END AS principalidad
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
        ON S.CUS_CUST_ID = cb.CUS_CUST_ID
        AND S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', cb.fecha_caso) AS NUMERIC)
)

SELECT
    CUST_SUB_SEGMENT_CROSS,
    COLLECTOR_GROUP,
    principalidad,
    COUNT(*) AS casos
FROM perfil
GROUP BY 1, 2, 3
ORDER BY casos DESC
```

#### Consulta SQL alternativa — Solo distribución por sub-segmento (sin Collector Group)

**¿Cuándo se usa?** Cuando el Collector Group genera demasiadas filas y se quiere ver solo la distribución por sub-segmento y principalidad.

```sql
-- Perfil Seller Big Sellers — solo sub-segmento y principalidad
WITH
casos_base AS ( /* generada por el agente */ ),

perfil AS (
    SELECT
        cb.CAS_CASE_ID,
        S.CUST_SUB_SEGMENT_CROSS,
        CASE
            WHEN S.CUST_PRODUCT_DETAIL IN ('OP_LINK', 'OP_COW_API', 'OP_OTHERS') THEN 'Online'
            WHEN S.CUST_PRODUCT_DETAIL IN ('POINT', 'QR') THEN 'Instore'
            WHEN S.CUST_PRODUCT_DETAIL IN ('TRANSFERENCIAS') THEN 'Transferencias'
        END AS principalidad
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SEGMENTATION_SELLERS` S
        ON S.CUS_CUST_ID = cb.CUS_CUST_ID
        AND S.TIM_MONTH = CAST(FORMAT_DATE('%Y%m', cb.fecha_caso) AS NUMERIC)
)

SELECT
    CUST_SUB_SEGMENT_CROSS,
    principalidad,
    COUNT(*) AS casos
FROM perfil
GROUP BY 1, 2
ORDER BY casos DESC
```

#### Ejemplo de salida (principal)

| CUST_SUB_SEGMENT_CROSS | COLLECTOR_GROUP | principalidad | casos |
|:-----------------------|:----------------|:--------------|------:|
| LM1 | Grupo ABC | Instore | 450 |
| LM2 | Grupo XYZ | Online | 280 |
| CORP | Grupo DEF | Online | 120 |
| LM1 | NULL | Transferencias | 85 |

---

### Dato 2: Flag Colaborador

**¿Para qué sirve?**
Identifica si el contacto provino de la cuenta madre (dueño de la empresa) o de una cuenta de colaborador (empleado con permisos parciales). Es especialmente relevante en Big Sellers por el alto número de empleados por empresa.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `FLAG_CASE_COLLABORATOR` | texto/número | Si el contacto provino de cuenta madre o colaborador | Valores específicos TBD — verificar en la tabla |

#### Reglas importantes

- La tabla `DM_CX_CR_INCOMING_SELLERS_MP` es una tabla de incoming específica para sellers. Contiene `CAS_CASE_ID` para el cruce.
- El filtro `ACTIVE_SELLER = 1` es obligatorio en esta tabla.
- El campo `FLAG_CASE_COLLABORATOR` distingue cuenta madre vs colaborador. Un colaborador tiene permisos parciales sobre la cuenta principal.
- El volumen de colaboradores suele ser alto en Big Sellers (empresas grandes con muchos empleados que contactan CX).

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CAS_CASE_ID`.

#### Consulta SQL (principal)

```sql
-- Flag Colaborador Big Sellers (cruzado, distribución)
-- Usa casos_base generada por el agente
-- Tabla: DM_CX_CR_INCOMING_SELLERS_MP (incoming específico de sellers)
WITH
casos_base AS ( /* generada por el agente */ ),

colaborador AS (
    SELECT DISTINCT
        cb.CAS_CASE_ID,
        inc.FLAG_CASE_COLLABORATOR,
        inc.COLLECTOR_GROUP
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.DM_CX_CR_INCOMING_SELLERS_MP` inc
        ON inc.CAS_CASE_ID = cb.CAS_CASE_ID
        AND inc.ACTIVE_SELLER = 1
)

SELECT
    FLAG_CASE_COLLABORATOR,
    COUNT(*) AS casos
FROM colaborador
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| FLAG_CASE_COLLABORATOR | casos |
|:----------------------|------:|
| 0 | 1800 |
| 1 | 650 |
| NULL | 45 |

---

## 4. ¿Cómo se muestra?

> **Nota para el agente — Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
>
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```

**¿Hay columnas que NO hace falta mostrar?**
`CAS_CASE_ID` y `CUS_CUST_ID` no se muestran. Mostrar todas las demás.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Collector Group**: Al analizar Big Sellers, el equipo a veces prefiere ver la distribución por Collector Group en vez de por CUST_ID individual. Si un solo grupo concentra muchos contactos, puede indicar un problema puntual de esa empresa.
- **Flag Colaborador**: Un alto % de colaboradores puede explicar patrones de contacto distintos (ej: problemas operativos de empleados vs problemas de negocio del dueño).
- **Sub-segmento**: La distribución CORP/LM2/LM1 contextualiza la magnitud del seller. Un problema en CORPs tiene mayor impacto de revenue que en LM1s.
- **Datos compartidos**: PF/PJ (Dato 4 en SMB.md) y Same Day (Dato 5 en SMB.md) también aplican a Big Sellers.

**¿Formato especial?**
Porcentajes con 1 decimal.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial |
