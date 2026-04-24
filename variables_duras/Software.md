# Software - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | Software (`MP_PRODUCT = 'Software'` o subproducto dentro de otro producto) |
| **Subproducto** | N/A |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

Software o sistema de gestión es un producto que ofrece funcionalidades a los sellers para gestionar su negocio. Los sellers pagan una suscripción (mensual o anual) para acceder al sistema, principalmente desde desktop (PC). Algunas funcionalidades son compatibles con Point devices y celular.

### Features principales

| Feature | Descripción |
|:--------|:------------|
| **Catálogo de productos** | Cargar productos con códigos de barra, stock, precios de venta y costos de compra |
| **Facturador** | Crear notas fiscales y facturas a partir de ventas. Requiere configuración de información fiscal |
| **Punto de venta / Frente de caja** | Gestión de ventas de productos catalogados, medios de pago, seguimiento de ventas, movimientos de caja |
| **Proveedores** | Listado de proveedores asociados a sus cuentas MP con datos empresariales |
| **Compras** | Envío de pagos a proveedores por compra de insumos/productos |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Nivel MASU del Seller | Nivel de engagement del seller con el sistema de gestión (Undercut / Light / Core / Power) | `LK_MP_SWE_MASU_ENGAGE_MONTHLY` |

---

## 3. Detalle de cada dato

---

### Dato 1: Nivel MASU del Seller

**¿Para qué sirve?**
Identifica el nivel de uso que el seller le da al sistema de gestión. Permite entender si los sellers que contactan son usuarios activos del sistema (Core/Power) o si pagan pero no lo usan (Undercut).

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
| `nivel_masu` | texto | Nivel de engagement del seller con Software | `Undercut`, `Light MASU`, `Core MASU`, `Power MASU` |
| `TIM_MONTH_DT` | fecha | Mes de la medición | Primer día del mes |

#### ¿Qué significa cada valor?

| Valor | TPN catalogado | Features usadas | ¿Qué quiere decir? |
|:------|:---------------|:----------------|:--------------------|
| `Undercut` | 0-4% | 0 | Paga suscripción pero no usa el sistema |
| `Light MASU` | 5-19% | ≥ 1 | Uso superficial — solo ventas catalogadas básicas |
| `Core MASU` | 20-49% | ≥ 3 | Usa múltiples funcionalidades (catálogo + facturación + caja, etc.) |
| `Power MASU` | 50%+ | ≥ 4 | El sistema es crítico para su operación diaria |

> **Nota**: El menor de los dos criterios (% TPN catalogado o cantidad de features) es el que define la categoría. Un seller con 60% de TPN pero 2 features entra como Light (por features), no Power (por TPN).

#### Reglas importantes

- La tabla es mensual (`TIM_MONTH_DT`). Cruzar por el mes correspondiente al caso.
- Un seller Undercut que contacta es relevante: está pagando pero no usa el sistema — posible churn.
- Un seller Power que contacta probablemente tiene un problema operativo crítico — el sistema es central para su negocio.

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Nivel MASU del Seller (cruzado, distribución por nivel de engagement)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

masu AS (
    SELECT
        cb.CAS_CASE_ID,
        M.nivel_masu
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_MP_SWE_MASU_ENGAGE_MONTHLY` M
        ON M.CUS_CUST_ID = cb.CUS_CUST_ID
        AND M.SIT_SITE_ID = '{SITE}'
        AND M.TIM_MONTH_DT = DATE_TRUNC(cb.fecha_caso, MONTH)
)

SELECT
    COALESCE(nivel_masu, 'Sin dato') AS nivel_masu,
    COUNT(*) AS casos
FROM masu
GROUP BY 1
ORDER BY casos DESC
```

#### Ejemplo de salida

| nivel_masu | casos |
|:-----------|------:|
| Core MASU | 680 |
| Power MASU | 520 |
| Light MASU | 310 |
| Undercut | 180 |
| Sin dato | 45 |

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
`CAS_CASE_ID`, `CUS_CUST_ID`, `TIM_MONTH_DT` no se muestran.

**¿Hay alguna nota o contexto importante para entender estos datos?**
- **Undercut es una señal de riesgo**: seller que paga pero no usa → probable cancelación de suscripción.
- **Power contactando es urgente**: si un Power MASU contacta, el sistema es central para su negocio — el impacto operativo es alto.
- La distribución esperable varía por site y madurez del producto.

**¿Formato especial?**
Porcentajes con 1 decimal.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial |
