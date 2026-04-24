# User Accounts - Variables Duras

**Autor**: —
**Fecha**: 2026-04-10
**Status**: Borrador

---

## 1. Sobre el producto

| Campo | Valor |
|:------|:------|
| **Producto** | User Accounts (`MP_PRODUCT = 'User Accounts'`) |
| **Subproducto** | Seguridad, MP Security, ATO, KYC, Modificación de datos, Cancel Accounts, Cambio de Titularidad, Registro, Relaciones entre cuentas, Data privacy |
| **Sites** | MLA, MLB, MLM, MLC |

### ¿De qué trata?

User Accounts agrupa todo lo relacionado con la gestión de cuentas de usuario: seguridad de acceso (login, recovery, factores de autenticación), validación de identidad (KYC), invasiones de cuenta (ATO/DTO/ITO), cancelación, cambio de titularidad, menores de edad y usuarios fallecidos.

### Subproductos clave

| Subproducto | MP_PRODUCT_DETAIL | Descripción |
|:------------|:------------------|:------------|
| **Seguridad** | `Seguridad` | Login, Recovery, Factors, Reauth, Screenlock — acceso y autenticación |
| **ATO** | `ATO` | Account/Device/Identity Takeover — invasiones de cuenta |
| **KYC** | `KYC` | Know Your Customer — validación de identidad, challenges, packs |
| **Cancel Accounts** | `Cancel Accounts` | Cancelación de cuenta — restricciones para cancelar |
| **Cambio de Titularidad** | `Cambio de Titularidad` | PF→PJ, PF→PF, PJ→PJ. Misma data que Modificación de datos |
| **Modificación de datos** | `Modificación de datos` | Cambio de nombre/apellido/documento. Comparte queries con Cambio de Titularidad |
| **Relaciones entre cuentas** | `Relaciones entre cuentas` | Menores de edad y colaboradores |

---

## 2. ¿Qué datos tenés disponibles?

| # | Nombre del dato | Aplica a (`MP_PRODUCT_DETAIL`) | ¿Qué muestra? | Tabla principal |
|:-:|:----------------|:-------------------------------|:---------------|:----------------|
| 1 | Embudo ATO | **ATO** | Flujo completo: formulario → denuncia → ATO confirmado/descartado | `UAGUARDIANS.BT_SECURITY_ALERTS_V2` + sandbox |
| 2 | Challenge KYC pendiente | **KYC** | Último challenge, iniciativa, diferencia temporal entre intento y contacto | Tablas KYC múltiples |
| 3 | Autogestión cancelación | **Cancel Accounts** | Si tuvo autogestión previa, tareas pendientes, facturas pendientes | `LK_CANCEL_FORENSIC_TRACKS` |
| 4 | Nivel KYC y multicuentas | **Seguridad** | Nivel KYC del usuario + cantidad de cuentas vinculadas | `LK_HISTORY_USER_KNOWLEDGE_VAULT` + `SBOX_PF_MKT.PW_MULTICUENTAS_PF` |
| 5 | Restricción usuario fallecido | **Cancel Accounts** (agregado) | Cuántos usuarios tuvieron restricción de fallecido por mes | `BT_RES_RESTRICTIONS_SENTENCES` |
| 6 | Status KYC del usuario | **Cambio de Titularidad**, **Modificación de datos** | Nivel KYC (verified/declared/unknown) al momento del caso | `LK_HISTORY_USER_KNOWLEDGE_VAULT` |
| 7 | Menor de edad / Mayor responsable | **Relaciones entre cuentas** | Si el usuario es menor de edad o mayor responsable | `LK_UNDER_AGE_RELATIONS` |

---

## 3. Detalle de cada dato

---

### Dato 1: Embudo ATO

**¿Para qué sirve?**
Permite analizar el flujo completo de ATO: cuántos usuarios completaron el formulario, cuántos enviaron denuncia, cuántos llegaron a CX y cuántos tuvieron ATO confirmado. Cierra la visión end-to-end del embudo.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'ATO'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ Usa tablas sandbox: `meli-sbox.UAGUARDIANS.*` y `SBOX_PFFINTECHATO.*`. Requiere permisos.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `origin` | texto | Origen del formulario ATO | Autogestión o CX |
| `report_risk` | texto | Veredicto de IA sobre el caso | `HIGH` (alto riesgo), `LOW` (bajo riesgo). NULL/vacío = HIGH |
| `users_fin_de_flujo` | número | Si el usuario finalizó sin enviar denuncia | `1` (sí, fin de flujo), `0` (continuó) |
| `users_submit_reports` | número | Si el usuario envió denuncia | `1` (sí), `0` (no) |
| `eficiencia_caso` | número | Si el ATO fue confirmado (de tabla PF) | `1` (confirmado), `0` (descartado) |

#### Tipos de invasión

| Tipo | Descripción | Flujo |
|:-----|:------------|:------|
| **ATO** (Account Takeover) | Invasión de cuenta por tercero | Formulario → IA evalúa riesgo → PF (HIGH) o CX (LOW) |
| **DTO** (Device Takeover) | Robo/pérdida de dispositivo | Formulario → siempre derivado a PF |
| **ITO** (Identity Takeover) | Cuenta creada a nombre del usuario sin su conocimiento | Solo vía CX → PF verifica → CX responde |

#### Reglas importantes

- `users_fin_de_flujo = 1`: el usuario no desconoció movimientos (no tenía o eligió no reportar).
- `report_risk` NULL o vacío → tratar como HIGH.
- Cruce con CX: solo para casos con `users_submit_reports = 1`. Excluir `FLAG_AUTO = 0` y `FLAG_EXCLUDE_NUMERATOR_CR = 0`.
- ATO confirmado: viene de la tabla de PF (`SBOX_PFFINTECHATO.base_ato_escalabilidad_final`), campo `eficiencia_caso`.

#### Contrato de tabla base

Requiere `CAS_CASE_ID` en `casos_base`. El cruce se hace por `case_id` de las tablas de formulario.

#### Consulta SQL (principal — distribución embudo)

```sql
-- Embudo ATO (cruzado, distribución por etapa del flujo)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

formularios AS (
    SELECT
        A.case_id,
        A.origin,
        A.report_risk,
        A.users_fin_de_flujo,
        A.users_submit_reports
    FROM `meli-sbox.UAGUARDIANS.BT_SECURITY_ALERTS_V2` A
    WHERE A.event_date BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
        AND A.site_id = '{SITE}'
),

ato_confirmado AS (
    SELECT
        CRM AS case_id,
        eficiencia_caso
    FROM `meli-bi-data.SBOX_PFFINTECHATO.base_ato_escalabilidad_final`
)

SELECT
    COALESCE(f.report_risk, 'HIGH') AS report_risk,
    CASE
        WHEN f.case_id IS NULL THEN 'Sin formulario asociado'
        WHEN f.users_fin_de_flujo = 1 THEN 'Fin de flujo (sin denuncia)'
        WHEN f.users_submit_reports = 1 THEN 'Denuncia enviada'
        ELSE 'Otro'
    END AS etapa_embudo,
    CASE
        WHEN ac.eficiencia_caso = 1 THEN 'ATO confirmado'
        WHEN ac.eficiencia_caso = 0 THEN 'ATO descartado'
        ELSE 'Sin dato PF'
    END AS resultado_ato,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN formularios f ON CAST(f.case_id AS STRING) = CAST(cb.CAS_CASE_ID AS STRING)
LEFT JOIN ato_confirmado ac ON CAST(ac.case_id AS STRING) = CAST(cb.CAS_CASE_ID AS STRING)
GROUP BY 1, 2, 3
ORDER BY casos DESC
```

---

### Dato 2: Challenge KYC pendiente

**¿Para qué sirve?**
Identifica el último challenge de KYC que el usuario intentó antes de contactar CX, la iniciativa asociada, cuánto tiempo pasó entre el último intento y el contacto, y la plataforma/app utilizada.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'KYC'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `media` (1-5 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `LAST_CHALLENGE` | texto | ID del challenge con último intento antes del contacto CX | IDs de challenges KYC |
| `KYC_INITIATIVE_ID` | texto | Iniciativa asociada al último challenge | IDs de iniciativas (ej: ko-bacen, ko-uif) |
| `DIFERENCIA_DIAS_CONTACTO_PANTALLA` | número | Días entre último intento y contacto CX | ≥ 0 |
| `DIFERENCIA_HORAS_CONTACTO_PANTALLA` | número | Horas entre último intento y contacto CX | ≥ 0 |
| `KYC_PLATFORM_ID` | texto | Plataforma utilizada | — |
| `KYC_APP_ID` | texto | App utilizada | — |

#### Contexto de KYC (Packs y Challenges)

| Pack | Descripción | Qué pide |
|:-----|:------------|:---------|
| **Declarado** | Info básica autodeclarativa | Nombre, email, teléfono |
| **Verificado (IV)** | Validación de identidad | Documento de identidad + selfie/prueba de vida |
| **Regulado** | Info para productos regulados | Nacionalidad, estado civil, comprobante de ingresos |
| **Ampliado (AML)** | Indicadores de riesgo | Comprobante de ingresos |
| **Fiscal** | Info tributaria para empresas | Dirección fiscal, régimen tributario |

Status de challenge: **Compliant** (verificado), **Pendiente** (sin cargar / cargado esperando revisión / rechazado), **Bloqueado** (sospecha ITO o cruzamiento de cuentas).

#### Contrato de tabla base

Requiere `INCOMING_CASE_DATETIME` en `casos_base`. La query de KYC es extremadamente larga y compleja.

> ⚠️ **Query omitida por longitud y complejidad** (~200+ líneas, múltiples JOINs a tablas KYC). Consultar archivo fuente `User Accounts - KYC.md` para la query completa. Adaptar reemplazando `BT_CX_CONTACTS` por `casos_base`.

---

### Dato 3: Autogestión cancelación

**¿Para qué sirve?**
Identifica si el usuario que quiere cancelar su cuenta tuvo una autogestión previa (intentó cancelar por su cuenta), si tiene tareas pendientes de restricciones y si tiene facturas pendientes que le impiden cancelar.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Cancel Accounts'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `AUTOGESTION_PREVIA` | texto | Si el usuario intentó cancelar por autogestión antes de contactar CX | `SI`, `NO` |
| `TAREAS_PENDIENTES` | texto | Si tiene tareas pendientes de restricciones para poder cancelar | `SI`, `NO` |
| `FACTURAS_PENDIENTES` | texto | Si tiene facturas/documentos pendientes que bloquean la cancelación | `SI`, `NO` |

#### Reglas importantes

- La ventana de lookback es de **5 días** previos al contacto (`TIMESTAMP_SUB(..., INTERVAL 5 DAY)`).
- Las restricciones para cancelar incluyen: saldo en cuenta, tarjeta de crédito, préstamos activos, facturas pendientes, integraciones.
- Facturas pendientes son resolución automática (el usuario no puede forzar el cierre — debe esperar).
- La cancelación es **irreversible**.
- Excluir CDU = 'Usuario fallecido' (es otro dato, ver Dato 5).

#### Contrato de tabla base

Requiere `FIRST_OUTGOING_CASE_DATE` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Autogestión cancelación (cruzado, distribución por tipo de restricción)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente */ ),

cancel AS (
    SELECT
        cb.CAS_CASE_ID,
        MAX(CASE WHEN D.USER_ID IS NOT NULL THEN 'SI' ELSE 'NO' END) AS AUTOGESTION_PREVIA,
        MAX(CASE WHEN D.PATH = '/cancel_account/pending_actions/restrictions' THEN 'SI' ELSE 'NO' END) AS TAREAS_PENDIENTES,
        MAX(CASE WHEN D.EVENT_DATA LIKE '%documents%' THEN 'SI' ELSE 'NO' END) AS FACTURAS_PENDIENTES
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_CANCEL_FORENSIC_TRACKS` D
        ON D.USER_ID = CAST(cb.CUS_CUST_ID AS STRING)
        AND TIMESTAMP_SUB(CAST(D.USER_TIMESTAMP AS TIMESTAMP), INTERVAL 5 DAY) < CAST(cb.FIRST_OUTGOING_CASE_DATE AS TIMESTAMP)
    GROUP BY cb.CAS_CASE_ID
)

SELECT
    AUTOGESTION_PREVIA,
    TAREAS_PENDIENTES,
    FACTURAS_PENDIENTES,
    COUNT(*) AS casos
FROM cancel
GROUP BY 1, 2, 3
ORDER BY casos DESC
```

---

### Dato 4: Nivel KYC y multicuentas

**¿Para qué sirve?**
Identifica el nivel de KYC del usuario al momento del contacto (verified, declared, unknown) y cuántas cuentas de misma titularidad tiene.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Seguridad'` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `KYC_LEVEL` | texto | Nivel de KYC del usuario | `verified`, `declared`, `unknown` |
| `cantidad_cuentas` | número | Cantidad de cuentas de misma titularidad | ≥ 1 |

#### Reglas importantes

- El nivel KYC debe ser el que tenía el usuario **al momento de crear el caso** (`INCOMING_CASE_DATETIME BETWEEN START_DATETIME AND EXPIRATION_DATETIME`).
- Multicuentas viene de `SBOX_PF_MKT.PW_MULTICUENTAS_PF` — tabla sandbox, puede requerir permisos.

#### Contrato de tabla base

Requiere `INCOMING_CASE_DATETIME` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Nivel KYC y multicuentas (cruzado)
-- Usa casos_base generada por el agente
WITH
casos_base AS ( /* generada por el agente — debe incluir INCOMING_CASE_DATETIME */ ),

kyc AS (
    SELECT
        cb.CAS_CASE_ID,
        K.KYC_KNOWLEDGE_LEVEL AS KYC_LEVEL
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_HISTORY_USER_KNOWLEDGE_VAULT` K
        ON K.CUS_CUST_ID = cb.CUS_CUST_ID
        AND cb.INCOMING_CASE_DATETIME BETWEEN K.START_DATETIME AND COALESCE(K.EXPIRATION_DATETIME, CURRENT_DATETIME())
),

multicuentas AS (
    SELECT
        cb.CAS_CASE_ID,
        MC.cantidad_cuentas
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.SBOX_PF_MKT.PW_MULTICUENTAS_PF` MC
        ON MC.CUS_CUST_ID = cb.CUS_CUST_ID
)

SELECT
    COALESCE(k.KYC_LEVEL, 'Sin dato') AS KYC_LEVEL,
    CASE
        WHEN m.cantidad_cuentas IS NULL THEN 'Sin dato'
        WHEN m.cantidad_cuentas = 1 THEN '1 cuenta'
        WHEN m.cantidad_cuentas BETWEEN 2 AND 3 THEN '2-3 cuentas'
        ELSE '4+ cuentas'
    END AS rango_multicuentas,
    COUNT(*) AS casos
FROM casos_base cb
LEFT JOIN kyc k ON k.CAS_CASE_ID = cb.CAS_CASE_ID
LEFT JOIN multicuentas m ON m.CAS_CASE_ID = cb.CAS_CASE_ID
GROUP BY 1, 2
ORDER BY casos DESC
```

---

### Dato 5: Restricción usuario fallecido

**¿Para qué sirve?**
Muestra cuántos usuarios tuvieron aplicada la restricción de fallecido por mes. Es un dato agregado que permite contextualizar el volumen de este tipo de gestión.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Cancel Accounts'` (subconjunto — CDU 'Usuario fallecido') |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `agregado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `no` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `user_id` | número | ID del usuario fallecido | — |
| `sentence_date` | fecha | Fecha de aplicación de la restricción | — |

#### Reglas importantes

- La restricción se aplica desde CX tras validar certificado de defunción.
- Es permanente pero reversible (se puede levantar desde CX).
- Un familiar contacta para reportar el fallecimiento, inhabilitar la cuenta y/o retirar fondos.

#### Consulta SQL (principal)

```sql
-- Restricciones de usuario fallecido (agregado, por mes)
SELECT
    DATE_TRUNC(sentence_date, MONTH) AS mes,
    COUNT(DISTINCT user_id) AS usuarios_fallecidos
FROM `meli-bi-data.WHOWNER.BT_RES_RESTRICTIONS_SENTENCES`
WHERE UPPER(infraction_type) = 'USUARIO_FALLECIDO'
    AND DATE(sentence_date) BETWEEN '{FROM_DATE}' AND '{TO_DATE}'
GROUP BY 1
ORDER BY 1
```

---

### Dato 6: Status KYC del usuario (Cambio de Titularidad / Modificación de datos)

**¿Para qué sirve?**
Identifica el nivel de KYC (verified, declared, unknown) del usuario que contacta por cambio de titularidad o modificación de datos.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL IN ('Cambio de Titularidad', 'Modificación de datos')` |
| **Sites disponibles** | MLA, MLB, MLM, MLC |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `KYC_KNOWLEDGE_LEVEL` | texto | Nivel de KYC al momento del caso | `verified`, `declared`, `unknown`, NULL |

#### Reglas importantes

- El nivel KYC debe ser el vigente al momento del caso: `FIRST_OUTGOING_CASE_DATETIME BETWEEN START_DATETIME AND EXPIRATION_DATETIME`.
- Si `EXPIRATION_DATETIME` es NULL → el nivel sigue vigente (usar COALESCE con CURRENT_DATE).
- Las queries son idénticas para Cambio de Titularidad y Modificación de datos.

#### Contrato de tabla base

Requiere `FIRST_OUTGOING_CASE_DATETIME` en `casos_base`.

#### Consulta SQL (principal)

```sql
-- Status KYC (cruzado, distribución por nivel)
-- Usa casos_base generada por el agente — debe incluir FIRST_OUTGOING_CASE_DATETIME
WITH
casos_base AS ( /* generada por el agente — debe incluir FIRST_OUTGOING_CASE_DATETIME */ ),

kyc AS (
    SELECT
        cb.CAS_CASE_ID,
        K.KYC_KNOWLEDGE_LEVEL
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_HISTORY_USER_KNOWLEDGE_VAULT` K
        ON K.CUS_CUST_ID = cb.CUS_CUST_ID
        AND cb.FIRST_OUTGOING_CASE_DATETIME BETWEEN DATETIME(K.START_DATETIME) AND COALESCE(DATETIME(K.EXPIRATION_DATETIME), CURRENT_DATETIME())
)

SELECT
    COALESCE(KYC_KNOWLEDGE_LEVEL, 'Sin dato KYC') AS KYC_KNOWLEDGE_LEVEL,
    COUNT(*) AS casos
FROM kyc
GROUP BY 1
ORDER BY casos DESC
```

---

### Dato 7: Menor de edad / Mayor responsable

**¿Para qué sirve?**
Identifica si el usuario que contacta es un menor de edad (con adulto responsable) o el mayor responsable de un menor. Solo disponible en MLA y MLB.

#### Metadata para el agente

| Campo | Valor |
|:------|:------|
| **Aplica a** | `MP_PRODUCT_DETAIL = 'Relaciones entre cuentas'` |
| **Sites disponibles** | MLA, MLB |
| **Modo default** | `cruzado` |
| **Tiempo estimado** | `rapida` (<1 min) |
| **Requiere tabla base** | `sí` |

> ⚠️ **Solo MLA y MLB.** En otros sites los menores no pueden tener cuenta.

#### Columnas

| Columna | Tipo | ¿Qué significa? | Valores posibles |
|:--------|:-----|:-----------------|:-----------------|
| `CUST_TYPE` | texto | Tipo de usuario en relación de edad | `Menor de Edad`, `Mayor Responsable`, NULL (no aplica) |

#### Reglas importantes

- Si `CUS_CUST_ID = DEPENDENT_CUST_ID` → Menor de Edad.
- Si `CUS_CUST_ID = RESPONSIBLE_CUST_ID` → Mayor Responsable.
- Si no hay match → NULL (el usuario no tiene relación de edad registrada).
- Un usuario puede ser simultáneamente dependiente y responsable en diferentes registros (edge case).

#### Contrato de tabla base

La query usa `casos_base` estándar. Cruza por `CUS_CUST_ID`.

#### Consulta SQL (principal)

```sql
-- Menor de edad / Mayor responsable (cruzado, distribución)
-- Usa casos_base generada por el agente
-- Solo MLA y MLB
WITH
casos_base AS ( /* generada por el agente */ ),

relaciones AS (
    SELECT DISTINCT
        cb.CAS_CASE_ID,
        CASE
            WHEN cb.CUS_CUST_ID = lk.DEPENDENT_CUST_ID THEN 'Menor de Edad'
            WHEN cb.CUS_CUST_ID = lk.RESPONSIBLE_CUST_ID THEN 'Mayor Responsable'
            ELSE NULL
        END AS CUST_TYPE
    FROM casos_base cb
    LEFT JOIN `meli-bi-data.WHOWNER.LK_UNDER_AGE_RELATIONS` lk
        ON cb.CUS_CUST_ID = lk.DEPENDENT_CUST_ID OR cb.CUS_CUST_ID = lk.RESPONSIBLE_CUST_ID
)

SELECT
    COALESCE(CUST_TYPE, 'Sin relación de edad') AS CUST_TYPE,
    COUNT(*) AS casos
FROM relaciones
GROUP BY 1
ORDER BY casos DESC
```

---

## 4. ¿Cómo se muestra?

> **Nota para el agente — Presentación de datos cruzados:**
> Los datos con modo `cruzado` se presentan como **distribución porcentual**, no en valores absolutos.
> El Dato 5 (Usuario fallecido) es agregado — presentar valores absolutos.

**¿Hay columnas que NO hace falta mostrar?**
`CAS_CASE_ID`, `CUS_CUST_ID`, `USER_ID` no se muestran en distribuciones.

**¿Hay alguna nota o contexto importante?**
- **Dato 1 (ATO)**: El embudo tiene 3 etapas: formulario → denuncia → confirmación PF. No todos los contactos CX pasan por el formulario (ITO se inicia directamente en CX).
- **Dato 2 (KYC)**: Query muy compleja — si falla, verificar permisos a las tablas KYC y consultar fuente original.
- **Dato 3 (Cancel Accounts)**: Facturas pendientes son resolución automática — el usuario no puede hacer nada, solo esperar.
- **Dato 4 (Seguridad)**: Multicuentas viene de sandbox. Si no hay permisos, reportar solo KYC level.
- **Dato 5 (Fallecido)**: Es agregado — no cruza con contactos, solo cuenta restricciones aplicadas por mes.
- **Dato 6 (Titularidad)**: Aplica igual a Cambio de Titularidad y Modificación de datos.
- **Dato 7 (Menores)**: Solo en MLA y MLB. No ofrecer para otros sites.

**¿Formato especial?**
Porcentajes con 1 decimal. Diferencias temporales (Dato 2) en días y horas.

---

## 5. Historial de cambios

| Fecha | Qué cambió |
|:------|:-----------|
| 2026-04-10 | Creación inicial — consolidado de ATO, KYC, Cancel Accounts, Seguridad, Usuario Fallecido, Cambio de Titularidad, Relaciones entre Cuentas |
