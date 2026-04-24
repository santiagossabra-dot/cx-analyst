# [Nombre del producto] - Variables Duras

**Autor**: [tu nombre]  
**Fecha**: [fecha]  
**Status**: Borrador / Revisado / Aprobado

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | [Nombre del producto como aparece en los reportes] |
| **Subproducto** | [Si aplica. Si no, poner "N/A"] |
| **Sites** | [En qué países está disponible. Ej: MLA, MLB, MLM] |

### ¿De qué trata?

[Explicá en 2-3 oraciones qué es el producto, para quién es y qué hace. Escribí como si se lo explicaras a alguien de otro equipo que no lo conoce.]

**Ejemplo**:
> La Cuenta Remunerada permite a los usuarios invertir su dinero disponible en Mercado Pago y obtener rendimientos diarios. El usuario puede depositar y retirar en cualquier momento.

### Subproductos / Variantes

[Si el producto tiene variantes o subproductos, listalos acá con una descripción breve de cada uno. Si no tiene, eliminá esta subsección.]

**Ejemplo**:
> - **Dinero Express (DE)**: Línea de crédito rotativa. El usuario toma total o parcialmente, y al pagar se renueva.
> - **Cuota Fija (CF)**: Crédito a devolver en cuotas fijas con intereses.

---

## 2. ¿Qué datos tenés disponibles?

Listá los bloques de información que se pueden consultar para este producto. Cada bloque es un tipo de dato distinto que puede ser útil para entender la situación del usuario.

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

**Ejemplo**:

| # | Nombre del dato | ¿Qué muestra? | Tabla principal en BigQuery |
|:-:|:----------------|:---------------|:---------------------------|
| 1 | Estado de inversión | Si el usuario tiene saldo, si está disponible o bloqueado | `DM_MP_INVESTMENTS` |
| 2 | Embargos judiciales | Si el usuario tiene embargos confirmados | `BT_MP_CI_LEVIES` |

---

## 3. Detalle de cada dato

Completá una de estas fichas por cada dato que listaste arriba.  
**Para agregar más datos**: copiá y pegá todo el bloque desde `### Dato N` hasta la línea `---`.

---

### Dato [N]: [Nombre del dato]

**¿Para qué sirve?**  
[Una oración. ¿Qué pregunta responde este dato?]

**Ejemplo**:
> Permite saber si el usuario tiene dinero bloqueado por un embargo o medida judicial.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Sites disponibles** | [En qué sites funciona esta query. Ej: MLA, MLB, MLM. El agente NO ofrecerá este dato para sites que no estén en esta lista.] |
| **Modo default** | `cruzado` o `agregado` |
| **Tiempo estimado** | `rapida` (<1 min) / `media` (1-5 min) / `pesada` (5+ min) |
| **Requiere tabla base** | `sí` o `no` |

**Modo default**: Define cómo se ejecuta la query principal.
- `cruzado`: La query cruza con los `CUS_CUST_ID` de los usuarios que contactaron/encuestados en el período. Muestra el estado **de esos usuarios específicos**.
- `agregado`: La query muestra métricas a nivel producto/base total, sin cruzar con contactos individuales.

**Requiere tabla base**: Define si la query necesita una lista de casos como input.
- `sí`: La query espera una CTE llamada `casos_base` que el agente genera automáticamente según su contexto (CR, NPS, etc.). Ver sección "Contrato de tabla base" abajo.
- `no`: La query es autocontenida. Solo usa los parámetros estándar (`{SITE}`, `{FROM_DATE}`, `{TO_DATE}`).

#### Columnas

Listá las columnas más importantes de este dato y explicá qué significa cada una.

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `NOMBRE_COLUMNA` | texto / número / fecha | [Explicación breve] | [Valores posibles, o "cualquier número"] |

**Ejemplo**:

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `ASSET_INVESTED_AMT` | número | Monto que el usuario tiene invertido | > 0 = tiene saldo activo |
| `UNAVAILABLE_AMT` | número | Monto que el usuario tiene bloqueado | > 0 = tiene dinero bloqueado |
| `ASSET_MGMT_STAT_ID` | texto | Estado de la cuenta de inversión | `investing`, `banned_pending` |

#### ¿Qué significa cada valor?

Para las columnas que tienen valores específicos (estados, categorías, flags), explicá qué significa cada valor en lenguaje simple.

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `COLUMNA` | `valor_1` | "[Explicación en lenguaje simple]" |
| `COLUMNA` | `valor_2` | "[Explicación en lenguaje simple]" |

**Ejemplo**:

| Columna | Valor técnico | ¿Qué quiere decir? |
|:--------|:-------------|:--------------------|
| `ASSET_MGMT_STAT_ID` | `investing` | "Cuenta activa, funcionando normal" |
| `ASSET_MGMT_STAT_ID` | `banned_pending` | "Cuenta baneada, pendiente de revisión" |
| `ESTADO_LINEA_DE` | `EN CURSO DE` | "Tiene una línea de crédito activa" |
| `ESTADO_LINEA_DE` | `DE PAUSADO POR MORA` | "Línea pausada porque debe plata" |

#### Reglas importantes

¿Hay reglas de negocio que alguien necesita saber para leer correctamente este dato? Listalas acá.

**Ejemplo**:
> - Si pasaron más de 45 días desde la cancelación, se considera sin oferta vigente.
> - Si `UNAVAILABLE_AMT > 0`, el usuario tiene dinero bloqueado (puede ser por embargo judicial).
> - Si `FLAG_RENOVA = 1`, el usuario tiene disponible un monto extra (Renova).

- [Regla 1]
- [Regla 2]
- [Regla 3]

#### Contrato de tabla base (solo si "Requiere tabla base" = `sí`)

> **Si "Requiere tabla base" = `no` → eliminá esta sección entera.**

Cuando la query necesita cruzar datos con una lista de casos, usa una CTE llamada `casos_base`. **Vos no tenés que escribir esa CTE.** La genera el agente automáticamente según su contexto (CR, NPS, etc.).

Lo único que necesitás hacer es escribir tu query **asumiendo que `casos_base` ya existe** con estos campos disponibles:

| Campo | Tipo | Siempre disponible |
|:------|:-----|:-------------------|
| `CAS_CASE_ID` | número | Sí |
| `CUS_CUST_ID` | número | Sí |
| `SIT_SITE_ID` | texto | Sí |
| `fecha_caso` | fecha | Sí |
| `CDU` | texto | Sí |
| `SUB_CDU` | texto | Sí |

**Ejemplo**: Si tu query necesita cruzar con los IDs de los usuarios, hacé referencia a `casos_base` directamente:
```sql
WITH
casos_base AS ( /* generada por el agente */ ),
mi_dato AS (
    SELECT ...
    FROM mi_tabla T
    INNER JOIN casos_base cb ON T.CUS_CUST_ID = cb.CUS_CUST_ID
    WHERE ...
)
SELECT * FROM mi_dato;
```

El agente reemplaza el comentario `/* generada por el agente */` con la CTE real antes de ejecutar.

#### Consulta SQL (principal)

Pegá acá la consulta SQL **principal** que trae este dato. Esta es la que el agente ejecuta por defecto.

**Instrucciones para la consulta**:
- Donde vaya el **site** (país), escribí `'{SITE}'` en lugar del valor fijo.
- Donde vayan las **fechas**, usá `'{FROM_DATE}'` para la fecha de inicio y `'{TO_DATE}'` para la fecha de fin.
- Si la consulta usa un **ID de caso** específico, usá `'{CAS_CASE_ID}'`.
- **Si "Requiere tabla base" = `sí`**: Escribí tu query asumiendo que `casos_base` ya existe (ver sección anterior).

Esto permite que la consulta se reutilice para cualquier país, período y contexto sin tener que editarla cada vez.

```sql
-- [Nombre del dato] - [Producto]
-- Pegá tu consulta acá
```

#### Consulta SQL alternativa (opcional)

Si existe una versión alternativa de la consulta (por ejemplo, una versión agregada si la principal es cruzada, o viceversa), pegala acá. **Si no hay alternativa, eliminá esta sección.**

**¿Cuándo se usa?**  
[Explicá en qué caso se usaría esta query en lugar de la principal. Ej: "Como fallback si la principal tarda más de 5 minutos" o "Si el usuario quiere ver el dato a nivel base total".]

```sql
-- [Nombre del dato] - [Producto] - Alternativa
-- Pegá tu consulta acá
```

#### Ejemplo de salida

Pegá una fila de ejemplo para que se vea cómo se ven los datos de salida. Puede ser con datos reales (anonimizados) o inventados.

| Columna_1 | Columna_2 | Columna_3 |
|:----------|:----------|:----------|
| valor | valor | valor |

---

*[Copiá todo el bloque anterior (desde `### Dato [N]` hasta `---`) para agregar más datos]*

---

## 4. ¿Cómo se muestra?

Estas preguntas nos ayudan a entender cómo presentar los datos de la mejor manera.

> **Nota para el agente - Presentación de datos cruzados:**  
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos. Esto es porque la tabla base (`casos_base`) cuenta casos distintos sin aplicar PRODUCT_MIX, por lo que los totales no coinciden con el incoming del análisis. Los porcentajes sí son comparables entre períodos.  
> Formato de tabla para datos cruzados:
> ```
> > Base: X casos distintos (P1) / Y casos distintos (P2) — conteo pre-PRODUCT_MIX
> 
> | Estado | Significado | % P1 | % P2 | Δ pp |
> ```
> Los datos con modo `agregado` se presentan en valores absolutos (no dependen de la base de contactos).

**¿Hay columnas que NO hace falta mostrar?**  
[Si hay columnas técnicas o internas que no aportan al análisis, listalas acá. Si no, escribí "Mostrar todas".]

**¿Hay alguna nota o contexto importante para entender estos datos?**  
[Información que alguien necesita saber antes de mirar los datos. Ej: "Los embargos son judiciales, Mercado Pago no los controla" o "Los montos están en moneda local de cada site".]

**¿Formato especial?**  
[Si los montos tienen algún formato particular, si las fechas están en alguna zona horaria específica, o cualquier otra aclaración de formato.]

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| [YYYY-MM-DD] | Creación inicial |
