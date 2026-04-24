# Agent: Volume Mode (Producto = Todos)

> Modo alternativo invocado cuando el usuario no especifica un producto concreto.
> En este modo no se puede calcular CR (no hay driver único) → la métrica principal es **volumen de incoming**.

---

## Trigger

Aplica cuando:
- El usuario indica "Todos" explícitamente
- El usuario no especifica producto (cualquier combinación de parámetros sin producto)

**Aplica independientemente de otros parámetros**: Proceso específico, Segmento específico, cualquier dimensión.

---

## Excepción: Segmentos con Driver Propio

Antes de asumir modo volumen, verificar si el segmento/sub-segmento tiene driver dedicado en `cr-analysis/reference/drivers.md`.

```
Producto = Todos
    → ¿El segmento tiene driver propio en drivers.md?
        → SÍ → Usar ese driver → CR se puede calcular → flujo estándar
        → NO → Modo volumen (sin CR)
```

| Segmento | ¿Driver propio? | ¿Incoming propio? | Acción |
|----------|-----------------|-------------------|--------|
| SMB | ✅ Sí (TPN Sell Tools + Transferencias) | ✅ Sí | CR con queries propias → ver `drivers.md` sección SMB |
| Sellers (genérico) | ❌ No | ❌ No | Modo volumen |
| Buyers | ❌ No | ❌ No | Modo volumen |
| Longtail / Big Sellers | ❌ No | ❌ No | Modo volumen |

**⚠️ SMB — INCOMING OVERRIDE:** La query de incoming de SMB es distinta a la estándar. Excluye sellers cuya única actividad es Mercado Libre (no MP). Usar la query de incoming documentada en `drivers.md` sección SMB → "INCOMING OVERRIDE". **NO usar la query estándar con filtro de segmentación.**

Si el segmento tiene driver propio → **NO mostrar la pregunta desambiguadora**. Proceder con flujo estándar.

---

## Pregunta Desambiguadora (solo si no hay driver de segmento)

```
Detecto que no especificaste un producto (Producto = Todos).
En este caso solo puedo hacer análisis de volumen (incoming), no de CR (no hay driver único).

¿Cómo querés avanzar?
a) Análisis de volumen → Arranco directo con incoming por [dimensión]
b) Identificar primero qué producto domina → Si concentra >80%,
   puedo calcular CR con su driver como proxy
```

---

## Ejemplos de Uso

| Escenario | Producto | Otros parámetros | Resultado |
|-----------|----------|------------------|-----------|
| Análisis Sellers cross-producto | Todos | Segmento = Sellers | Volumen de incoming de Sellers por [dimensión] |
| Análisis proceso específico | Todos | Proceso = "Rendimientos en cuenta" | Volumen del proceso por [dimensión] |
| Panorama general | Todos | Dimensión = Producto | Volumen por producto |
| **Análisis SMB** | **Todos** | **Segmento = SMB** | **CR con driver propio** ← excepción |

---

## Adaptaciones a la FASE 1.5 (Ejecución)

Seguir la misma FASE 1.5, con estas excepciones:

| Paso estándar | Adaptación en Volume Mode |
|--------------|---------------------------|
| 1.2 Query driver | ❌ No aplica (sin producto único) |
| 1.3 Calcular CR | ❌ Solo volumen (incoming) |
| 1.4 Dirección CR | Usar dirección del **incoming** en su lugar |
| 2.1 Distribución | Tabla sin columnas de CR (solo incoming y contribución %) |
| 5. Maxwell | Usar proxy con producto dominante (ver regla abajo) |
| **Nuevo paso al cierre** | **Ofrecer apertura por producto** (ver abajo) |

**Lo que NO cambia:**
- Regla 80% aplica igual sobre la dimensión elegida
- Peak detection sigue siendo por elemento priorizado
- Muestreo sigue siendo bidireccional (principal + contexto)
- Estructura de hallazgos no cambia (excepto que no hay CR por elemento)
- Checklist FASE 3.9 aplica completo

---

## Regla del Proxy de Maxwell

```
Si un producto concentra >80% del incoming:
  → Usar ese producto para Maxwell (con nota aclaratoria en el output)
Si ningún producto concentra >80%:
  → Omitir Maxwell o consultar al analista qué producto usar como proxy
```

---

## Apertura por Producto (ofrecer proactivamente al cierre)

```
Como paso final, ¿querés ver la distribución por producto?
Esto permite identificar:
- Qué producto concentra el volumen
- Si hay misclasificaciones (productos inesperados)
- Si vale la pena calcular CR con el driver del producto dominante
```

---

## Nota de Misclasificación Automática

Si la apertura por producto muestra productos inesperados (ej: KYC en "Rendimientos en cuenta") con <5% del incoming:

```
⚠️ Se detectaron X productos con <5% del incoming que probablemente
son misclasificaciones: [lista]. Representan N casos (X% del total).
```

---

## Interacción con Segmento

El filtro de Segmento se aplica **independientemente** de Producto. Ambos son ortogonales:

- Segmento = Sellers + Producto = Todos → JOIN a `LK_MP_MAUS_SEGMENTATION` activo, sin driver → análisis de volumen filtrado por Sellers.
- Excepción: segmentos con driver propio (SMB) → ver tabla de excepciones arriba.
