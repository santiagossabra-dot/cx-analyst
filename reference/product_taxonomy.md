# Taxonomía Producto → Subproducto

**Propósito**: Mapeo oficial de la jerarquía de productos en `BT_CX_CONTACTS_WITH_MIX`.

**Última actualización**: Febrero 2026

---

## Campos en BT_CX_CONTACTS_WITH_MIX

| Campo | Nivel | Descripción |
|-------|-------|-------------|
| `MP_PRODUCT_WITH_MIX` | Producto | Categoría de alto nivel (con reclasificación MIX aplicada) |
| `MP_PRODUCT_DETAIL_WITH_MIX` | Subproducto | Detalle específico dentro del producto (con reclasificación MIX aplicada) |

> **Nota**: Los campos `MP_PRODUCT` y `MP_PRODUCT_DETAIL` (sin `_WITH_MIX`) siguen existiendo en la tabla pero reflejan la clasificación original sin MIX. Usar siempre los campos `_WITH_MIX` para análisis de incoming. La tabla `LK_CX_CASES_PRODUCTS_BY_MIX` ya no se necesita como JOIN separado.

---

## Cómo usar esta taxonomía

**Caso 1: Usuario pide un subproducto específico**
```sql
WHERE INC.MP_PRODUCT_DETAIL_WITH_MIX = 'Cuenta Remunerada'
```

**Caso 2: Usuario pide un producto (nivel alto) por subproducto**
```sql
WHERE INC.MP_PRODUCT_WITH_MIX = 'Cuentas Digitales'
-- Y abrir por MP_PRODUCT_DETAIL_WITH_MIX
```

---

## Mapeo Completo

### Cuentas Digitales

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Retiros | 349K | ✅ Money Out |
| Fondeos | 298K | - |
| Money Transfer | 152K | ✅ Money Out |
| Reportes | 77K | - |
| Deudas | 68K | ✅ Tu Dinero |
| Money In | 64K | ✅ TPN fondeos |
| Cuenta Remunerada | 61K | ✅ Usuarios invertidos |
| Anses | 34K | ✅ TPN Anses (MLA) |
| CDB | 26K | ✅ (Brasil) |
| Dolar MEP | 24K | ✅ TPN compra/venta + transfers (MLA) |
| Criptomonedas | 24K | - |
| Llaves PIX | 22K | - |
| Portabilidad Salarial | 21K | ✅ TPN portabilidad (MLB) |
| Deudas y liberación de dinero | 20K | ✅ Tu Dinero |
| Reservas | 16K | ✅ Usuarios con saldo |
| Bugs | 15K | - |
| Mi dinero | 14K | ✅ Tu Dinero |
| Cash Out | 12K | ✅ Transacciones |
| Fondos de inversión | 11K | ✅ FCI (MLB) |
| Dólar | 9K | ✅ TPN compra/venta + transfers (MLA) |
| Tu Dinero | 6K | ✅ Tu Dinero |
| Cash In | 3K | ✅ TPN depósitos |
| Tus cuentas bancarias | 2K | - |
| Benefícios / Beneficios | 2K | - |
| Remesas | 1K | ✅ TPN remesas (MLM) |
| LCI/LCA | 1K | - |
| MGM | 1K | - |
| Spendings | <1K | - |

> **Nota**: Subproductos con volumen <100 (Point, Redelcom, ATO, Tarjeta de Credito, etc.) son reclasificaciones residuales via MIX y no se listan.

**Driver a nivel producto**: TPN retiros + P2P + transfers + fondeos (RETIROS_TPN_P2P_FONDEOS)

---

### Cards

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Híbrida - Virtual | 362K | ✅ TPN débito |
| Tarjeta Híbrida | 181K | ✅ TPN débito |
| Híbrida - Física | 122K | ✅ TPN débito |
| Cards | 64K | ✅ TPN débito |
| Híbrida - NFC | 12K | ✅ TPN débito |

**Driver a nivel producto**: TPN (pagos + extracciones débito)

---

### Credit Cards

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Tarjeta de Crédito | 2.3M | ✅ TPN crédito |

**Driver a nivel producto**: TPN crédito

---

### Consumer Credits

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Consumer Credits | 3.5M | ✅ Créditos activos |
| Financiamiento de vehículos | 18K | - |
| MGM | 4K | - |
| Bugs | 3K | - |

**Driver a nivel producto**: Créditos activos en cartera (Consumer)

---

### Merchant Credits

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Merchant Credits | 278K | ✅ Créditos activos |

**Driver a nivel producto**: Créditos activos en cartera (Merchant)

---

### User Accounts

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Seguridad | 810K | ✅ Usuarios logueados |
| MP Security | 568K | ✅ Usuarios logueados |
| ATO | 522K | ✅ Usuarios logueados |
| KYC | 328K | ✅ Usuarios logueados |
| Modificación de datos | 139K | ✅ Usuarios logueados |
| Cancel Accounts | 91K | ✅ Usuarios logueados |
| Cambio de Titularidad | 82K | ✅ Usuarios logueados |
| Registro | 61K | ✅ Usuarios logueados |
| Relaciones entre cuentas | 35K | ✅ Usuarios logueados |
| Data privacy | 4K | ✅ Usuarios logueados |

**Driver a nivel producto**: Usuarios logueados

---

### Denuncias y Bloqueos

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Bloqueos | 612K | ✅ Usuarios logueados |
| Fraud Prevention | 517K | ✅ Usuarios logueados |
| Chargeback | 313K | ✅ Usuarios logueados |

**Driver a nivel producto**: Usuarios logueados

---

### Point

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Point | 715K | ✅ MAD |
| Redelcom | 247K | - |
| Software | 5K | ✅ MASP |

**Driver a nivel producto**: MAD (Monthly Active Devices)

---

### Online Payments

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| COW | 297K | ✅ TPN |
| Link de Pago | 202K | ✅ TPN |
| API | 53K | ✅ TPN |
| Wallet Connect | 29K | ✅ TPN |
| Suscripciones | 21K | ✅ TPN |
| Online Payments | 15K | ✅ TPN |
| Wallet Button | 10K | ✅ TPN |
| Merchant Services | 8K | - |
| API/COW | 8K | ✅ TPN |

**Driver a nivel producto**: TPN pagos online

---

### Single Player (ex-Wallet)

> **Cambio Ene 2026**: Wallet se dividió en Single Player y QR. En BQ, los contactos siguen como `MP_PRODUCT_WITH_MIX = 'Wallet'`. Para aislar Single Player, excluir Proximity, QR y QR Interoperable del incoming:
> ```sql
> WHERE INC.MP_PRODUCT_WITH_MIX = 'Wallet'
>   AND INC.MP_PRODUCT_DETAIL_WITH_MIX NOT IN ('Proximity', 'QR', 'QR Interoperable')
> ```

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Utilities | 119K | ✅ TPN POSPAGO + PREPAGO + PIX COBRANCA |
| Cellphone Recharge | 68K | ✅ TPN POSPAGO + PREPAGO + PIX COBRANCA |
| MGM | 42K | - |
| Tolls | 34K | ✅ TPN POSPAGO + PREPAGO + PIX COBRANCA |
| Single Player | 31K | ✅ TPN POSPAGO + PREPAGO + PIX COBRANCA |
| Transport | 12K | ✅ TPN POSPAGO + PREPAGO + PIX COBRANCA |

**Driver a nivel producto**: TPN POSPAGO + TPN PREPAGO + TPN PIX COBRANCA

---

### Selling Capabilities

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Selling Capabilities | 237K | ✅ MAS |

**Driver a nivel producto**: MAS (Monthly Active Sellers)

---

### Insurtech

| Subproducto | Volumen 2025 | Driver disponible |
|-------------|--------------|-------------------|
| Cards Insurance | 13K | ✅ Pólizas activas |
| Personal | 11K | ✅ Pólizas activas |
| Garex | 10K | ✅ Pólizas activas |
| Assistance | 5K | ✅ Pólizas activas |
| Roda | 2K | ✅ Pólizas activas |
| Financial | 1K | ✅ Pólizas activas |
| Total Protections | 1K | ✅ Pólizas activas |

**Driver a nivel producto**: Pólizas activas (suma de todos los tipos)

---

### QR

> **Cambio Ene 2026**: QR ahora incluye tanto buyer como seller. Los subproductos QR y QR Interoperable que estaban bajo Wallet migraron a `MP_PRODUCT = 'QR'`.

| Subproducto | Volumen 2025 | Driver disponible | Nota |
|-------------|--------------|-------------------|------|
| QR | 100K (ex-Wallet) + 4K | ✅ TPN QR | Buyer + Seller |
| QR Interoperable | 30K (ex-Wallet) + 1K | ✅ TPN QR | Buyer + Seller |
| Seller QR | 1K | ✅ TPN QR | Solo Seller |

**Driver a nivel producto**: TPN QR (⚠️ En MLB: `TPN_QR - TPN_PIX_COBRANCA` para evitar doble conteo con Single Player)

---

### Otros (sin driver definido)

| Producto | Subproductos principales |
|----------|--------------------------|
| Marketplace | Marketplace, CBT - MP Retiros, Proximity (ex-Wallet, desde Ene 2026) |
| Ouvidoria | Ouvidoria |
| Reclame Aqui | Reclame Aqui |
| Redes | Redes |
| Bugs CROSS | Bugs CROSS, No Clasificado |

> Para estos productos, reportar que **no hay driver disponible** si el usuario los solicita.

---

## Notas importantes

1. **"Asignar Producto por Mix"** (1.8M casos): En `BT_CX_CONTACTS_WITH_MIX`, estos casos ya tienen su `MP_PRODUCT_WITH_MIX` y `MP_PRODUCT_DETAIL_WITH_MIX` correctamente asignados por el MIX. No usar `MP_PRODUCT = 'Asignar Producto por Mix'` como filtro — usar siempre los campos `_WITH_MIX`.

2. **Subproductos genéricos**: Algunos subproductos tienen el mismo nombre que el producto (ej: "Point" dentro de Point). Esto es normal.

3. **Bugs dentro de cada producto**: Casi todos los productos tienen un subproducto "Bugs" para casos de errores/incidentes.

4. **Volúmenes**: Los números son de 2025 y sirven como referencia de relevancia, no como valores exactos.

5. **Reestructura Wallet (Ene 2026)**: Wallet dejó de existir como producto. Se dividió en **Single Player** (`MP_PRODUCT_WITH_MIX = 'Wallet'` sin Proximity/QR/QR Interoperable) y **QR** (`MP_PRODUCT_WITH_MIX = 'QR'`, buyer + seller). Proximity migró a Marketplace. Para análisis que comparen períodos pre y post Ene 2026 (ej: Dic 2025 vs Ene 2026), advertir al usuario que la estructura cambió y los resultados no son directamente comparables bajo el viejo esquema de "Wallet".
