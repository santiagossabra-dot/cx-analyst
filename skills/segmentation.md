# Skill: Segmentación Sellers / Buyers

> Módulo invocado cuando el análisis requiere filtrar por tipo de usuario.
> Default: **Todos** (sin filtro ni JOIN adicional).

---

## Jerarquía de Segmentación

```
Segmento (CUST_TYPE_PYL)
├── Sellers (SELLER)
│   └── Sub-segmento (SEL_SEGMENT)
│       ├── Longtail (~13.6M)
│       │   └── Sub-sub-segmento (SEL_SUB_SEGMENT)
│       │       ├── LOLO (~10.6M)
│       │       ├── HILO (~2.7M)
│       │       └── MILO (~304K)
│       ├── SMB (~837K)
│       │   └── SMB1, SMB2, SMB3, SMB_ASESORADO
│       └── Big Sellers (~25K)
│           └── LM1, LM2, CORP
├── Buyers (INDIVIDUO) (~141M)
│     ⚠️ Sub-segmentos de Buyers (IND_SEGMENT) aún no implementados
└── Todos (default — sin filtro)
```

**⚠️ Nota sobre Buyers:** Filtra por `CUST_TYPE_PYL = 'INDIVIDUO'` sin sub-segmentación. El campo `IND_SEGMENT` (BRONZE/SILVER/GOLD/PLATINUM) existe en la tabla pero **no está implementado**. Si el usuario pide sub-segmento de Buyers → informar que no está disponible y ofrecer Buyers completo.

---

## Flujo de Preguntas (solo si el usuario elige Sellers)

```
PASO 1 → Segmento: Sellers / Buyers / Todos
         Si "Sellers" ↓

PASO 2 → ¿Sub-segmento de Sellers?
         a) Todos los Sellers
         b) Longtail
         c) SMB
         d) Big Sellers
         Si elige uno ↓

PASO 3 → ¿Sub-segmento específico dentro de [selección]?
         Longtail → LOLO / HILO / MILO
         SMB      → SMB1 / SMB2 / SMB3
         Big Sellers → LM1 / LM2 / CORP
```

- En cualquier paso, elegir "Todos" corta la cadena y avanza.
- Si el usuario escribe todo junto (ej: "Sellers Longtail HILO") → parsear directo sin preguntas.

---

## Tabla y Campos SQL

**Tabla:** `meli-bi-data.WHOWNER.LK_MP_MAUS_SEGMENTATION`

| Campo | Nivel | Valores | Uso |
|-------|-------|---------|-----|
| `CUST_TYPE_PYL` | Segmento | `INDIVIDUO`, `SELLER` | Filtro principal |
| `SEL_SEGMENT` | Sub-segmento | `LONGTAIL`, `SMB`, `BIG SELLERS`, `NA` | Sub-segmento de Sellers |
| `SEL_SUB_SEGMENT` | Sub-sub-segmento | `LOLO`, `HILO`, `MILO`, `SMB1`, `SMB2`, `SMB3`, `LM1`, `LM2`, `CORP` | Detalle del sub-segmento |
| `IND_SEGMENT` | (Buyers) | `BRONZE`, `SILVER`, `GOLD`, `PLATINUM`, `MENOR_EDAD` | No implementado |
| `cus_cust_id` | JOIN | ID numérico | JOIN con `BT_CX_CONTACTS.CUS_CUST_ID` |
| `tim_month_id` | JOIN | YYYYMM (int) | JOIN con `FORMAT_DATE('%Y%m', FIRST_OUTGOING_CASE_DATE)` |

---

## SQL: JOIN para Aplicar Segmento

Agregar a **todas las queries de incoming** cuando Segmento ≠ Todos:

```sql
LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_MAUS_SEGMENTATION` SEG
    ON INC.CUS_CUST_ID = SEG.cus_cust_id
    AND CAST(FORMAT_DATE('%Y%m', INC.FIRST_OUTGOING_CASE_DATE) AS INT64) = SEG.tim_month_id
```

---

## SQL: Filtros WHERE por Nivel (acumulativos)

```sql
-- Sellers (todos):
AND SEG.CUST_TYPE_PYL = 'SELLER'

-- Sellers > Longtail:
AND SEG.CUST_TYPE_PYL = 'SELLER'
AND SEG.SEL_SEGMENT = 'LONGTAIL'

-- Sellers > Longtail > HILO:
AND SEG.CUST_TYPE_PYL = 'SELLER'
AND SEG.SEL_SEGMENT = 'LONGTAIL'
AND SEG.SEL_SUB_SEGMENT = 'HILO'

-- Buyers:
AND SEG.CUST_TYPE_PYL = 'INDIVIDUO'

-- Todos (default):
-- No agregar JOIN ni filtro
```

---

## Reglas de Uso

1. Si el usuario no especifica segmento → asumir **Todos** (no agregar el JOIN)
2. Si el usuario especifica segmento → agregar el JOIN a **todas las queries de incoming**
3. El segmento **NO afecta** la query del driver (el driver es por producto, no por usuario)
4. En el output, **siempre indicar** el segmento completo: "Segmento: Sellers > Longtail > HILO"
5. El JOIN agrega ~5-10 min de ejecución → solo usar cuando el usuario lo pide

**⚠️ Sobre drivers con segmento:**
Cuando se filtra por segmento, el incoming se reduce pero el driver se mantiene igual.
El CR calculado representa la porción atribuible a ese segmento.
Aclarar en el output: *"CR calculado sobre el driver total del producto (no segmentado)."*

**Excepción SMB:** SMB tiene driver propio (TPN Sell Tools + Transferencias) e incoming override.
Ver sección SMB en `cr-analysis/reference/drivers.md` antes de proceder.

---

## Segmentación por Producto (Overrides)

Algunos productos usan segmentación propia en lugar de `LK_MP_MAUS_SEGMENTATION`.
Cuando aplica un override → usar el filtro del producto, **NO** el JOIN estándar.

### Online Payments — Segmentación por Proceso

**Cuándo aplica:** `MP_PRODUCT = 'Online Payments'` + Segmento = Buyers o Sellers.

Online Payments segmenta Buyers/Sellers por `PROCESS_ID` en `BT_CX_CONTACTS`, no por tipo de cliente.

**Buyers** (9 procesos):
```sql
AND INC.PROCESS_ID IN (715, 1113, 1397, 1398, 1399, 1424, 1433, 1972, 1973)
```

**Sellers** (complemento):
```sql
AND INC.PROCESS_ID NOT IN (715, 1113, 1397, 1398, 1399, 1424, 1433, 1972, 1973)
```

**Reglas:**
- **No requiere JOIN** a `LK_MP_MAUS_SEGMENTATION` — el campo `PROCESS_ID` ya está en `BT_CX_CONTACTS`
- **No hay sub-segmentos** — saltar pregunta de sub-segmento en FASE 0 P2
- **Aplica a incoming Y sampling** — ambos tipos de query usan el mismo filtro por `PROCESS_ID`
- **Driver sin segmentar** — misma regla que segmentación estándar: el driver no cambia
- **Nota output:** *"CR calculado sobre el driver total del producto (no segmentado). Segmentación Buyer/Seller por proceso."*
