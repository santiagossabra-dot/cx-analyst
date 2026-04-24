# Aliases de Productos - Referencia

**Propósito**: Mapear variaciones comunes de nombres de productos al valor **EXACTO** usado en `BT_CX_CONTACTS.MP_PRODUCT_DETAIL`.

**Última actualización**: Febrero 2026 (query exploratoria ejecutada)

---

## Cómo usar esta tabla

1. Si el usuario escribe una variación → buscar en la sección "Aliases"
2. El **Valor Exacto BD** es el que se usa en el filtro SQL (copiar literal)
3. Si no hay match pero se puede inferir → usar inferencia + confirmar con el usuario
4. Si hay ambigüedad → preguntar

⚠️ **IMPORTANTE**: El campo `MP_PRODUCT_DETAIL` es case-sensitive y tiene valores SIN tildes en algunos casos (ej: "Tarjeta de Credito", no "Crédito").

---

## Valores Exactos en Base de Datos

**Fuente**: Query exploratoria sobre `BT_CX_CONTACTS` + `LK_CX_CASES_PRODUCTS_BY_MIX` (Enero 2026)

### Top 50 subproductos por incoming (valores literales de la BD)

| Valor Exacto en BD | Incoming Ene26 | Notas |
|--------------------|----------------|-------|
| `Tarjeta de Credito` | 95,756 | ⚠️ SIN tilde |
| `Consumer Credits` | 44,115 | |
| `Bloqueos` | 38,217 | |
| `Point` | 34,616 | |
| `ATO` | 33,939 | Account Takeover |
| `Proximity` | 29,933 | |
| `Seguridad` | 29,644 | |
| `COW` | 29,254 | |
| `Fraud Prevention` | 25,132 | |
| `Hibrída - Virtual` | 24,790 | Cards Virtual (encoding issue en export) |
| `Money In` | 21,951 | |
| `Ouvidoria` | 15,855 | Solo Brasil |
| `KYC` | 15,834 | |
| `Link de Pago` | 13,433 | |
| `Retiros` | 13,348 | |
| `Chargeback` | 12,523 | |
| `Merchant Credits` | 12,137 | |
| `Reclame Aqui` | 10,780 | Solo Brasil |
| `Tarjeta Híbrida` | 10,716 | Cards Físico (encoding issue en export) |
| `Selling Capabilities` | 10,580 | |
| `Money Transfer` | 10,126 | |
| `Tu Dinero` | 9,911 | |
| `Cancel Accounts` | 8,991 | |
| `Hibrída - Fisica` | 8,623 | Cards Físico (encoding issue en export) |
| `Modificación de datos` | 8,066 | (encoding issue en export) |
| `Marketplace` | 7,342 | |
| `CBT - MP Retiros` | 6,988 | Cross-border |
| `Reportes` | 6,193 | |
| `Bugs` | 5,517 | |
| `Utilities` | 5,279 | |
| `API` | 5,229 | |
| `Cambio de Titularidad` | 5,106 | |
| `Bugs CROSS` | 4,605 | |
| `QR` | 4,249 | |
| `No Clasificado` | 4,235 | |
| `Registro` | 4,182 | |
| `Redelcom` | 3,022 | Solo Chile |
| `Tolls` | 2,964 | Peajes |
| `Cuenta Remunerada` | 2,691 | |
| `Cards` | 2,581 | Genérico |
| `Relaciones entre cuentas` | 2,087 | |
| `Cellphone Recharge` | 1,959 | Recargas celular |
| `MGM` | 1,833 | Member Get Member |
| `Suscripciones` | 1,798 | |
| `Single Player` | 1,791 | |
| `Wallet Connect` | 1,557 | |
| `Online Payments` | 1,548 | |
| `Dólar` | 1,354 | (encoding issue en export) |
| `Wallet Button` | 1,122 | |
| `Financiamiento de vehículos` | 1,102 | (encoding issue en export) |

---

## Tabla de Aliases → Valor Exacto

| Aliases (lo que dice el usuario) | Valor Exacto BD | Filtro SQL |
|----------------------------------|-----------------|------------|
| cuenta remu, remu, cta remu, remunerada | Cuenta Remunerada | `= 'Cuenta Remunerada'` |
| reservas, pots, alcancías | Reservas | `= 'Reservas'` |
| cdb | CDB | `= 'CDB'` |
| fondos, fci, fondos de inversion | Fondos de inversión | `= 'Fondos de inversión'` |
| retiros, withdrawals | Retiros | `= 'Retiros'` |
| transferencias, money transfer, p2p | Money Transfer | `= 'Money Transfer'` |
| money out, salida de dinero | (combinado) | `IN ('Retiros', 'Money Transfer')` |
| **tarjeta credito, credit cards, tc** | **Tarjeta de Credito** | `= 'Tarjeta de Credito'` ⚠️ SIN TILDE |
| cards debito, tarjeta debito, hibrida | (múltiples) | `LIKE 'Hibr%'` o `IN ('Cards', 'Tarjeta Híbrida')` |
| cash out, cashout, extracciones | Cash Out | `= 'Cash Out'` |
| consumer credits, prestamos personales | Consumer Credits | `= 'Consumer Credits'` |
| merchant credits, creditos comerciales | Merchant Credits | `= 'Merchant Credits'` |
| point, mpos, posnet | Point | `= 'Point'` |
| qr, qr sellers | QR | `= 'QR'` |
| proximity, tap to pay | Proximity | `= 'Proximity'` |
| bloqueos | Bloqueos | `= 'Bloqueos'` |
| ato, account takeover | ATO | `= 'ATO'` |
| seguridad | Seguridad | `= 'Seguridad'` |
| kyc, verificacion identidad | KYC | `= 'KYC'` |
| link de pago, payment link | Link de Pago | `= 'Link de Pago'` |
| chargeback, contracargos | Chargeback | `= 'Chargeback'` |
| money in, ingresos, depositos | Money In | `= 'Money In'` |
| tu dinero, dinero retenido | (combinado) | `IN ('Deudas', 'Deudas y liberacion de dinero', 'Mi dinero', 'Tu Dinero')` |
| marketplace | Marketplace | `= 'Marketplace'` |
| utilities, servicios | Utilities | `= 'Utilities'` |
| cripto, criptomonedas | Criptomonedas | `= 'Criptomonedas'` |
| dolar, dolares | Dólar | `= 'Dólar'` |
| dolar mep, mep, dólar mep | Dolar MEP | `= 'Dolar MEP'` ⚠️ distinto de 'Dólar' |
| anses, anses argentina, pagos anses | Anses | `= 'Anses'` |
| cash in, deposito fisico, efectivo, rapipago, pago facil | Cash In | `= 'Cash In'` |
| portabilidad salarial, portabilidad | Portabilidad Salarial | `= 'Portabilidad Salarial'` |
| remesas, remittances, envio internacional | Remesas | `= 'Remesas'` |
| fondeos | Fondeos | `= 'Fondeos'` ⚠️ sin driver |
| llaves pix, pix keys, chaves pix | Llaves PIX | `= 'Llaves PIX'` ⚠️ sin driver |
| tus cuentas bancarias, cbu, cvu bancaria | Tus cuentas bancarias | `= 'Tus cuentas bancarias'` ⚠️ sin driver |
| beneficios | Benefícios / Beneficios | `LIKE 'Benef%'` ⚠️ sin driver (encoding issue) |
| lci lca, lci/lca | LCI/LCA | `= 'LCI/LCA'` ⚠️ sin driver (Brasil) |
| spendings | Spendings | `= 'Spendings'` ⚠️ sin driver |
| mp security, seguridad mp | MP Security | `= 'MP Security'` |
| data privacy, privacidad, privacidad datos | Data privacy | `= 'Data privacy'` |
| modificacion de datos, modificar datos | Modificación de datos | `LIKE 'Modificaci%n de datos'` (encoding) |
| cancel accounts, baja cuenta, cierre cuenta | Cancel Accounts | `= 'Cancel Accounts'` |
| cambio de titularidad, titularidad | Cambio de Titularidad | `= 'Cambio de Titularidad'` |
| registro, alta cuenta, registro usuario | Registro | `= 'Registro'` |
| relaciones entre cuentas, cuentas vinculadas | Relaciones entre cuentas | `= 'Relaciones entre cuentas'` |
| user accounts, cuentas de usuario | User Accounts (producto) | `MP_PRODUCT_WITH_MIX = 'User Accounts'` |
| denuncias y bloqueos, denuncias, fraudes | Denuncias y Bloqueos (producto) | `MP_PRODUCT_WITH_MIX = 'Denuncias y Bloqueos'` |
| hibrida nfc, nfc, tap and go | Híbrida - NFC | `= 'Híbrida - NFC'` |
| financiamiento vehiculos, credito auto | Financiamiento de vehículos | `LIKE 'Financiamiento de veh%'` ⚠️ sin driver (encoding) |
| software, software point | Software | `= 'Software'` |
| redelcom | Redelcom | `= 'Redelcom'` ⚠️ sin driver |
| wallet button | Wallet Button | `= 'Wallet Button'` |
| api/cow, apicow | API/COW | `= 'API/COW'` |
| merchant services | Merchant Services | `= 'Merchant Services'` ⚠️ sin driver |
| transport, transporte | Transport | `= 'Transport'` |
| selling capabilities, sc, selling | Selling Capabilities | `= 'Selling Capabilities'` |
| insurtech, seguros, polizas | Insurtech (producto) | `MP_PRODUCT_WITH_MIX = 'Insurtech'` |
| cards insurance | Cards Insurance | `= 'Cards Insurance'` |
| garex | Garex | `= 'Garex'` |
| roda | Roda | `= 'Roda'` |
| assistance | Assistance | `= 'Assistance'` |
| financial (insurtech) | Financial | `= 'Financial'` |
| total protections | Total Protections | `= 'Total Protections'` |
| qr interoperable | QR Interoperable | `= 'QR Interoperable'` |
| seller qr, qr seller | Seller QR | `= 'Seller QR'` |
| ouvidoria | Ouvidoria | `= 'Ouvidoria'` ⚠️ sin driver |
| reclame aqui, reclame | Reclame Aqui | `= 'Reclame Aqui'` ⚠️ sin driver |
| bugs cross, bugs cruzados | Bugs CROSS | `= 'Bugs CROSS'` ⚠️ sin driver |

---

## Sites

| Aliases | Valor Canónico |
|---------|----------------|
| argentina, arg, ar | **MLA** |
| brasil, brazil, br | **MLB** |
| mexico, mx | **MLM** |
| chile, cl | **MLC** |
| colombia, co | **MCO** |
| peru, pe | **MPE** |
| uruguay, uy | **MLU** |

---

## Dimensiones

| Aliases | Valor Canónico |
|---------|----------------|
| cdu, caso de uso, motivo | **CDU** |
| proceso, etapa, journey | **Proceso** |
| source, source id, canal, canales | **Source ID** |
| subproducto, sub producto, detalle | **Subproducto** |

---

## Notas

- Los aliases son **case-insensitive** (cuenta remu = Cuenta Remu = CUENTA REMU)
- Si el usuario escribe algo con typo obvio (ej: "cuetna") → corregir e inferir
- **Siempre confirmar** el valor canónico antes de ejecutar
- Esta tabla se irá expandiendo según el uso real

---

## Ambigüedades conocidas

| Input | Posibles interpretaciones | Qué hacer |
|-------|---------------------------|-----------|
| "cards", "tarjetas" | Cards (débito) vs Tarjeta de Credito vs Ambos | **Preguntar siempre** |
| "retiros" | Retiros (solo) vs Money Out (retiros + transfers) | Preguntar |
| "creditos" | Consumer Credits vs Merchant Credits vs Tarjeta de Credito | Preguntar |
| "seguros" | Insurtech general vs subproducto específico (Roda, Garex, etc.) | Preguntar |
| "hibrida" | Híbrida Virtual vs Híbrida Física vs NFC vs Todas | Preguntar |
| "deudas", "mi dinero" | Subproducto individual vs Tu Dinero (agrupado) | Preguntar |

---

## Preguntas de clarificación obligatorias

Cuando el usuario dice alguno de estos términos, **SIEMPRE preguntar** antes de continuar:

### Cards / Tarjetas

```
¿Te referís a:
a) **Cards Débito** (Híbrida Virtual, Híbrida Física, NFC) → Driver: TPN débito
b) **Tarjeta de Crédito** → Driver: TPN crédito
c) **Ambos** → Análisis separado de cada uno

¿Cuál querés analizar?
```

**⚠️ Cards Débito y Tarjeta de Crédito son PRODUCTOS DISTINTOS** con drivers distintos. No se pueden mezclar en un análisis agregado.

Si elige "Ambos":
- Ejecutar 2 análisis separados
- NO combinar drivers ni incoming

---

### Tu Dinero / Deudas / Mi Dinero

```
Detecté que mencionaste "[subproducto]". Este subproducto forma parte de "Tu Dinero" (dinero retenido y deudas).

¿Querés analizar:
a) **Solo [subproducto]** → Análisis específico de ese subproducto
b) **Tu Dinero completo** → Incluye Deudas, Deudas y liberacion de dinero, Mi dinero, Tu Dinero

¿Cuál preferís?
```

**Subproductos que disparan esta pregunta:** Deudas, Deudas y liberacion de dinero, Mi dinero, Tu Dinero

**⚠️ Si elige "Tu Dinero completo"**: Usar filtro `IN ('Deudas', 'Deudas y liberacion de dinero', 'Mi dinero', 'Tu Dinero')` y el driver documentado en `cr-analysis/reference/drivers.md`.

---

## Valores con encoding issues

Algunos valores en la BD tienen problemas de encoding al exportar a CSV. Los valores reales son:

| Aparece en CSV | Valor real en BD |
|----------------|------------------|
| `Hibr�da - Virtual` | `Hibrída - Virtual` |
| `Hibr�da - Fisica` | `Hibrída - Fisica` |
| `Tarjeta H�brida` | `Tarjeta Híbrida` |
| `Modificaci�n de datos` | `Modificación de datos` |
| `D�lar` | `Dólar` |
| `Fondos de inversi�n` | `Fondos de inversión` |

**Recomendación**: Para filtrar valores con caracteres especiales, usar `LIKE` como fallback si el matching exacto falla.
