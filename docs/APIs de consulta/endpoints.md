---
sidebar_position: 3
title: Endpoints
---

# Endpoints

## 1. Order query

Gets general order information.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/pedidos/{folio}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folio` | string | Yes | Order folio. Example: `2605-00005` |

### Response

```json
{
  "pedidoId": 78832,
  "folio": "2605-00005",
  "cliente": "JESUS ADIEL DOMINGO MONSIVAIS",
  "fecha": "2026-05-08T16:27:21.947",
  "total": 450.0,
  "estatus": "ACTIVO"
}
```

## 2. Order status

Gets the current progress of the order.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/pedidos/{folio}/estatus
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folio` | string | Yes | Order folio. Example: `2605-00005` |

```json
{
  "pedidoId": 78832,
  "estatus": "En proceso de surtido",
  "fechaEstatus": "2026-05-08T16:27:54.58"
}
```

## 3. Shipment query

Gets the shipment information associated with an order folio. A single folio can be split into more than one internal order, so the response is an array grouped by `pedidoId`.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/envios/{folio}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folio` | string | Yes | Order folio. Example: `2509-03200` |

:::note
Each item in the response represents one internal order (`pedidoId`). The `guias` array contains every tracking number and URL associated with that order.

Due to the operational process, a carrier may be available before a tracking number exists. In that case, the order still appears in the response with `guia: "Sin guia"` and `trackingUrl: null`.
:::

### Response

```json
[
  {
    "pedidoId": "25086",
    "paqueteria": "FLETERA",
    "guias": [
      {
        "guia": "Sin guia",
        "trackingUrl": null
      }
    ],
    "estatusEnvio": "activo",
    "fechaPedido": "2025-09-18T12:35:39.553"
  },
  {
    "pedidoId": "25087",
    "paqueteria": "PAQUETEXPRESS",
    "guias": [
      {
        "guia": "MEX01PP3469501006006",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006006"
      },
      {
        "guia": "MEX01PP3469501006005",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006005"
      },
      {
        "guia": "MEX01PP3469501006004",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006004"
      },
      {
        "guia": "MEX01PP3469501006003",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006003"
      },
      {
        "guia": "MEX01PP3469501006002",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006002"
      },
      {
        "guia": "MEX01PP3469501006001",
        "trackingUrl": "https://www.paquetexpress.com.mx/rastreo/MEX01PP3469501006001"
      }
    ],
    "estatusEnvio": "activo",
    "fechaPedido": "2025-09-18T12:35:39.557"
  }
]
```

## 4. Product prices

Gets prices by internal code or SKU.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/precios/productos/{identificador}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `identificador` | string | Yes | Internal code or SKU. Examples: `000001`, `FDA07` |

```json
{
  "productoId": "1871813",
  "codigo": "003553",
  "nombre": "BOCINA X1",
  "sku": "X1",
  "descripcion": "*	Bocina mini portátil
*	Conectividad: Bluetooth con función TWS
*	Potencia de salida: 3W
*	Batería: Litio 300 mAh, 3.7V
*	Colores disponibles: Negro, rosa, morado",
  "preciosPorSucursal": [
    {
      "sucursal": "México",
      "precioMayoreo": 21.5,
      "precioCaja": 18.0,
      "moneda": "MXN",
      "incluyeIva": true
    },
    {
      "sucursal": "Sucursal Monterrey",
      "precioMayoreo": 22.0,
      "precioCaja": 18.5,
      "moneda": "MXN",
      "incluyeIva": true
    }
  ]
}
```

| Field | Type | Description |
| --- | --- | --- |
| `productoId` | string | Internal id of the product. |
| `codigo` | string | Internal code. |
| `nombre` | string | Product name. |
| `sku` | string | SKU (model). |
| `descripcion` | string? | Product description (`starnet_products.descrip_corta`): the list of features shown on the product sheet, as a single text. It keeps the line breaks (`
`) and the `*` bullets as they were captured in the ERP. `null` when the product has no description. |
| `preciosPorSucursal` | array | Wholesale (`precioMayoreo`) and box (`precioCaja`) prices for the México and Monterrey branches. |

## 5. Warranty query

Gets the products associated with a warranty ticket folio.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/garantias/{folioTicket}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folioTicket` | string | Yes | Warranty ticket folio |

```json
{
  "folioTicket": "CMIC1E101898-D20260401-ID8503",
  "productos": [
    {
      "producto": "BOCINA KTS-1853",
      "fechaIngreso": "2026-04-01T10:07:13.94",
      "resultado": "No reparado",
      "estatus": "finalizado"
    }
  ]
}
```

## 6. Pre-orders

Lets an external customer system submit a **pre-order** (an unconfirmed quotation request). It is stored with status `PENDIENTE` so a salesperson can later take it and turn it into a quotation. This resource also exposes read endpoints to list and review incoming pre-orders.

### 6.1 Create pre-order

Creates a pre-order in status `PENDIENTE`. The server computes each line `amount` (`quantity * unitPrice`), the order `total`, and a readable `folio` with the format `{customerCode}-{id:D5}` (for example `C00123-00012`).

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/PreOrdenes
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `customerCode` | string | Yes | Customer code. Max 200 chars. |
| `email` | string | No | Contact email. Max 200 chars, must be a valid email. |
| `phone` | string | No | Contact phone. Max 50 chars. |
| `notes` | string | No | Free-text notes for the salesperson. |
| `items` | array | Yes | At least one item is required. |
| `items[].productCode` | string | Yes | Product code or SKU. Max 50 chars. |
| `items[].quantity` | integer | Yes | Must be greater than zero. |
| `items[].unitPrice` | decimal | Yes | Cannot be negative. |
| `branchCode` | string | Conditional | Branch of the order: `departments.code` (for example `801010306`, Sucursal Izazaga), without dots. Must exist. The pre-order and the quotation belong to that branch and its users see it. Required when `deliveryMethod` is `RECOLECCION` (unless `warehouseGroup` is sent, pickup at the warehouse) and when `pickupWarehouseCode` is sent. |
| `deliveryMethod` | string | No | `RECOLECCION`, `PAQUETERIA` or `FLETERA`. See [Delivery, address and payment](#delivery-address-and-payment). |
| `pickupWarehouseCode` | string | No | Warehouse where the customer picks up a branch order (for example `80105`, or `101301` Peru). Only with `RECOLECCION` and `branchCode`. Valid values are the warehouses that the ERP-MX quotation offers that branch for fulfillment, plus every enabled CEDIS: `cedis[]` of [6.5](#65-delivery-options) called with the same `branchCode`. Without it, the customer picks up at the branch. |
| `sellerCode` | string | No | Salesperson of the order: their Kingdee seller code, the same one they have in ERP-MX (for example `SsalesCDMX-081_GW008002_6130535`). Send only the code, without the name. Must belong to an active user. The salesperson sees the pre-order in ERP-MX and the quotation is created under their name. Max 100 chars. |
| `deliveryServiceId` | integer | Conditional | Parcel service. Required with `PAQUETERIA` and only allowed with it. |
| `fleteraCode` | string | Conditional | Freight carrier code. Required with `FLETERA` and only allowed with it. Max 50 chars. |
| `shippingAddress` | object | Conditional | Delivery address. Required with `PAQUETERIA` or `FLETERA`; not allowed otherwise. |
| `shippingAddress.recipient` | string | Yes | Recipient name. Max 250 chars. |
| `shippingAddress.phone` | string | No | Max 200 chars. |
| `shippingAddress.postalCode` | string | Conditional | Max 10 chars. Required with `PAQUETERIA`. |
| `shippingAddress.street` | string | No | Street and number. Max 500 chars. |
| `shippingAddress.neighborhood` | string | No | Neighborhood (colonia). Max 250 chars. |
| `shippingAddress.city` | string | No | Max 250 chars. |
| `shippingAddress.state` | string | No | Max 250 chars. |
| `shippingAddress.references` | string | No | Max 1000 chars. |
| `shippingAddress.businessName` | string | No | Company name, for freight shipments. Max 250 chars. |
| `shippingAddress.taxId` | string | No | RFC, for freight shipments. Max 20 chars. |
| `payments` | array | No | Payment methods the customer says they will use. If sent, the amounts must add up to the `total` minus `couponDiscount`. |
| `payments[].method` | string | Yes | `EFECTIVO`, `TARJETA_CREDITO`, `TARJETA_DEBITO`, `TRANSFERENCIA` or `DEPOSITO`. |
| `payments[].amount` | decimal | Yes | Greater than zero. |
| `payments[].paymentDate` | date | No | Date the customer will pay (`yyyy-MM-dd`). |
| `paymentSchedule` | string | No | Time slot or shift given by the customer. Max 100 chars. |
| `branchNote` | string | No | Note for the branch. Max 1000 chars. |
| `orderNo` | string | No | Order number in the source system. Max 50 chars. If sent, the same order is accepted only once. |
| `orderDate` | date | No | Order date in the source system (`yyyy-MM-dd`). Coupon validity is checked against it. |
| `warehouseGroup` | string | No | Warehouse group chosen by the customer: `CDMX`, `GDL` or `CDMX+GDL`. See [Warehouses, coupons and order number](#warehouses-coupons-and-order-number). |
| `warehouses` | array | No | Physical warehouses of the group. |
| `warehouses[].code` | string | Yes | Kingdee warehouse code (for example `80103`). Must exist. |
| `warehouses[].name` | string | No | Warehouse name. Informative only. |
| `items[].warehouseCodes` | array of string | No | Warehouses the product can be fulfilled from. If `warehouses` is sent, they must be in that list. Service lines (`FLETE`, `LB00001`) don't carry it. |
| `couponDiscount` | decimal | Conditional | Total coupon discount. Required when `coupons` is sent; must equal the sum of `coupons[].faceValue`. |
| `coupons` | array | No | Coupons used in the order. Max 2: one general and one for designated products. |
| `coupons[].code` | string | Yes | Coupon code in the source system. Max 100 chars. Each code is accepted only once. |
| `coupons[].faceValue` | decimal | Yes | Coupon value. Greater than zero. |
| `coupons[].minTotal` | decimal | No | Minimum purchase to use the coupon. |
| `coupons[].validFrom` | date | No | Start of validity (`yyyy-MM-dd`). |
| `coupons[].validUntil` | date | No | End of validity (`yyyy-MM-dd`). |
| `coupons[].scopeCount` | integer | No | Designated products. `0` or empty = general coupon. |
| `coupons[].scopeTotal` | decimal | No | Subtotal the coupon applies to. If missing, the `total` is used. |

Request body:

```json
{
  "customerCode": "C00123",
  "email": "cliente@example.com",
  "phone": "8112345678",
  "notes": "Entregar por la tarde",
  "items": [
    { "productCode": "FDA07", "quantity": 2, "unitPrice": 560.00 },
    { "productCode": "000001", "quantity": 1, "unitPrice": 450.00 }
  ]
}
```

All the fields after `items` are optional, so a body like the one above, without delivery or payment data, keeps working.

Response — `201 Created`. Returns the pre-order as it was persisted, including the generated `id`, `folio`, computed totals, and `createdAt`.

```json
{
  "id": 12,
  "folio": "C00123-00012",
  "customerCode": "C00123",
  "email": "cliente@example.com",
  "phone": "8112345678",
  "notes": "Entregar por la tarde",
  "status": "PENDIENTE",
  "isApproved": false,
  "total": 1570.00,
  "createdAt": "2026-07-01T10:15:30.123",
  "items": [
    { "id": 45, "productCode": "FDA07", "quantity": 2, "unitPrice": 560.00, "amount": 1120.00 },
    { "id": 46, "productCode": "000001", "quantity": 1, "unitPrice": 450.00, "amount": 450.00 }
  ]
}
```

#### Delivery, address and payment

The delivery method follows the three delivery forms ("Forma de Entrega") of a quotation in ERP-MX, so the salesperson gets the quotation already filled in when the pre-order is approved:

| `deliveryMethod` | What it means | What else to send |
| --- | --- | --- |
| `RECOLECCION` | The customer picks the order up at the branch (`branchCode`), at a CEDIS (`branchCode` + `pickupWarehouseCode`), or at the warehouse when `warehouseGroup` is sent. | `branchCode`, `pickupWarehouseCode` or `warehouseGroup`. No address. |
| `PAQUETERIA` | Shipment through a parcel service. Our own home delivery ("Entrega a Domicilio", id `4`) is one of these services. | `deliveryServiceId` and `shippingAddress` with `postalCode`. The service must be active and cover that postal code. |
| `FLETERA` | Shipment through a freight carrier. | `fleteraCode` and `shippingAddress` (it accepts `businessName` and `taxId`). |

Use [6.5 Delivery options](#65-delivery-options) to get the valid `deliveryServiceId` for a postal code, the list of `fleteraCode` values and the CEDIS for `pickupWarehouseCode`.

**Branch orders.** When a branch places the order from the Online Store, send its `branchCode`. If the customer picks up at a CEDIS instead of the branch, add `pickupWarehouseCode`:

```json
{
  "customerCode": "GUA1D100845",
  "orderNo": "20261112001",
  "branchCode": "801010313",
  "deliveryMethod": "RECOLECCION",
  "pickupWarehouseCode": "80105",
  "sellerCode": "SsalesCDMX-081_GW008002_6130535",
  "items": [
    { "productCode": "002261", "quantity": 563, "unitPrice": 155, "warehouseCodes": ["80105"] }
  ]
}
```

The pre-order belongs to branch `801010313`, that branch's users see it on the pre-orders tab and, when it is converted, the quotation belongs to that branch with delivery "Recolección en CEDIS 80105".

If you used `POST /api/compra-anticipada/preordenes` (section 14) before, these are the equivalents:

| Advance purchase (section 14) | Pre-orders (this section) |
| --- | --- |
| `branchCode` | `branchCode` (same) |
| `cedisCode` | `deliveryMethod: "RECOLECCION"` + `pickupWarehouseCode` |
| `items[].materialNumber` / `items[].qty` | `items[].productCode` / `items[].quantity` (integer) |
| `items[].warehouseCode` | `items[].warehouseCodes` (list) |
| No price (Bamboo calculated it) | `items[].unitPrice` **required** |
| `customerCode` optional | `customerCode` **required** |
| `sellerId`, `createdBy`, `terminalCode`, `status` | Not sent: the branch salesperson takes the pre-order in BambooERP |
| `orderNo`, `orderDate`, `notes`, `coupons`, `couponDiscount` | Same |
| `shippingAddress` | Same, but only with `PAQUETERIA` or `FLETERA` |

The `payments` are what the customer says they will pay. They are informative only: no payment is registered in BambooERP. If sent, the sum of `payments[].amount` must match the `total` of the items minus `couponDiscount`, with a tolerance of `0.01`.

If any of these rules is not met, the API returns `400` with a message:

```json
{ "message": "La paquetería 3 no está activa o no tiene cobertura en el C.P. 06000." }
{ "message": "pickupWarehouseCode '80104' no es un punto de recolección de la sucursal '801010306'. Consulta GET /api/PreOrdenes/opciones-entrega?branchCode=801010306." }
{ "message": "pickupWarehouseCode solo aplica cuando deliveryMethod es RECOLECCION." }
{ "message": "branchCode es obligatorio cuando se manda pickupWarehouseCode (sucursal que hace el pedido)." }
{ "message": "sellerCode 'X' no corresponde a ningún vendedor activo en ERP-MX." }
```

Request body with delivery and payment data:

```json
{
  "customerCode": "AAA2A101505",
  "notes": "Pedido Catalogo #43",
  "branchCode": "801010306",
  "deliveryMethod": "PAQUETERIA",
  "deliveryServiceId": 4,
  "shippingAddress": {
    "recipient": "Karina Martínez",
    "phone": "5512345678",
    "postalCode": "06000",
    "street": "Izazaga 89",
    "neighborhood": "Centro",
    "city": "Cuauhtémoc",
    "state": "CDMX",
    "references": "Portón negro"
  },
  "payments": [
    { "method": "EFECTIVO", "amount": 680.00, "paymentDate": "2026-10-20" },
    { "method": "TRANSFERENCIA", "amount": 200.00, "paymentDate": "2026-10-20" }
  ],
  "paymentSchedule": "Turno matutino",
  "branchNote": "Llamar antes de entregar",
  "items": [
    { "productCode": "BS-19", "quantity": 1, "unitPrice": 198.00 },
    { "productCode": "SM-2110", "quantity": 1, "unitPrice": 250.00 },
    { "productCode": "BS-05", "quantity": 1, "unitPrice": 432.00 }
  ]
}
```

The response includes the same data, as shown in [6.3](#63-get-pre-order-by-id).

:::note Shipping cost
The `total` does not include the shipping cost. ERP-MX calculates it when the salesperson saves the quotation, so the quotation total can be higher than the amount the customer said they would pay.
:::

#### Warehouses, coupons and order number

These fields are used by the Online Store (REGIONES). All of them are optional.

**Warehouses.** The customer doesn't pick a warehouse, they pick a group (`warehouseGroup`). `warehouses[]` lists the physical warehouses of the group and `items[].warehouseCodes` says which ones each product can be fulfilled from. The codes are Kingdee's and must exist in BambooERP. When the pre-order is converted, the salesperson can only pick warehouses from that list for each product.

| Group | Warehouses |
| --- | --- |
| `CDMX` | `80103` Cedis Pantaco 105, `80104` Cedis Ceylan, `80105` Cedis Vallejo, `80106` Cedis Pantaco 31, `80107` Cedis Montevideo, `101301` Peru |
| `GDL` | `80108` Almacen Gonzalez Gallo, `80110` Almacen Molina, `80111` Almacen San Martin |
| `CDMX+GDL` | All 9 |

**Coupons.** The coupon is already discounted: `payments` adds up to `total - couponDiscount`. The API checks that:

- `couponDiscount` is the sum of `coupons[].faceValue`.
- There is at most one general coupon (`scopeCount` 0) and at most one for designated products.
- The order date (`orderDate`, or the day it arrives if not sent) is between `validFrom` and `validUntil`.
- `scopeTotal` (or the `total`) reaches `minTotal` and is not lower than `faceValue`.
- The coupon code isn't in another pre-order that is still active. A coupon from a cancelled pre-order or quotation can be sent again.

The source system only sends the coupon; BambooERP creates and settles it in Kingdee (see [6.6](#66-what-happens-when-the-pre-order-is-approved)).

**Order number.** If `orderNo` is sent, a second submission of the same order returns `400`, so a retry doesn't duplicate the pre-order.

Request body (real Online Store order, trimmed):

```json
{
  "customerCode": "GUA1D100845",
  "orderNo": "20261027001",
  "orderDate": "2026-10-27",
  "notes": "Pedido Catalogo #85 / Bodega: CDMX / Cupon: vchr2026102700000001 / Descuento: $100.00",
  "warehouseGroup": "CDMX",
  "warehouses": [
    { "code": "80103", "name": "Cedis Pantaco 105" },
    { "code": "101301", "name": "Peru" }
  ],
  "items": [
    { "productCode": "002470", "quantity": 4, "unitPrice": 155, "warehouseCodes": ["80103", "101301"] },
    { "productCode": "003752", "quantity": 5, "unitPrice": 965, "warehouseCodes": ["80103", "101301"] },
    { "productCode": "FLETE", "quantity": 1, "unitPrice": 900 }
  ],
  "couponDiscount": 100,
  "coupons": [
    { "code": "vchr2026102700000001", "faceValue": 100, "minTotal": 1000, "validFrom": "2026-10-26", "validUntil": "2026-10-28", "scopeCount": 0, "scopeTotal": 5445 }
  ],
  "payments": [
    { "method": "EFECTIVO", "amount": 3000, "paymentDate": "2026-10-27" },
    { "method": "TARJETA_CREDITO", "amount": 3245, "paymentDate": "2026-10-27" }
  ],
  "deliveryMethod": "RECOLECCION",
  "branchNote": "Recoger en bodega (sin flete)"
}
```

The items add up to `6345`; with the `100` coupon, `6245` is paid.

Possible errors (the messages are in Spanish):

```json
{ "message": "La suma de payments (6345.00) no cuadra con el total de la pre-orden menos el cupón (6245.00)." }
{ "message": "couponDiscount (50.00) no cuadra con la suma de coupons.faceValue (100.00)." }
{ "message": "El cupón 'vchr2026102700000001' ya está en otra pre-orden que no se ha cancelado." }
{ "message": "El cupón 'vchr2026102700000001' ya había vencido el 2026-10-29 (vigente hasta 2026-10-28)." }
{ "message": "El pedido '20261027001' ya se recibió en la pre-orden GUA1D100845-00012." }
{ "message": "Almacenes que no existen en el catálogo: 99999." }
```

### 6.2 List pre-orders

Lists pre-orders, optionally filtered by status and/or by the source system's order number. Results are ordered by `createdAt` descending.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/PreOrdenes?status={status}
GET http://pfconexionlinkbits.ddns.net:50780/api/PreOrdenes?orderNo={orderNo}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | Filter by status (case-insensitive). Example: `PENDIENTE`. If omitted, returns all pre-orders. |
| `orderNo` | string | No | The `orderNo` sent when creating the pre-order (exact match). Returns that pre-order, or an empty list `[]` if it doesn't exist. Use the `id` with `6.3` for the full detail. |

### Response

```json
[
  {
    "id": 12,
    "folio": "C00123-00012",
    "orderNo": "20261112001",
    "customerCode": "C00123",
    "status": "PENDIENTE",
    "total": 1570.00,
    "totalItems": 2,
    "createdAt": "2026-07-01T10:15:30.123"
  }
]
```

### 6.3 Get pre-order by id

Gets the full detail of a pre-order, including its items. Returns `404` if no pre-order exists with the given `id`.

Besides the base fields, **each item includes the stock breakdown per sales warehouse** (warehouses with `sales_enabled = 1`), using the deliverable stock (`deliverable_qty`). This mirrors the "Almacén a surtir (stock)" view of the quotation screen.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/PreOrdenes/{id}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | Yes | Pre-order id. |

Per-item stock fields (Spanish, same language as the rest of this endpoint):

| Field | Type | Description |
| --- | --- | --- |
| `stockDisponible` | integer | Total deliverable stock summed across all sales warehouses. |
| `cantidadCubierta` | integer | How much of the requested quantity can be fulfilled with the available stock. |
| `cantidadAgotada` | integer | How much cannot be fulfilled (shortage / out of stock). |
| `estadoSurtido` | string | `CUBIERTA` (a single warehouse covers it all), `DISTRIBUIR` (enough stock but spread across warehouses), `AGOTADO_PARCIAL` (stock is short) or `SIN_STOCK` (no warehouse has stock). |
| `almacenes[]` | array | Only warehouses that hold stock, ordered from most to least. |
| `almacenes[].almacenId` | integer | Warehouse id. |
| `almacenes[].almacen` | string | Warehouse name. |
| `almacenes[].stockDisponible` | integer | Deliverable units in this warehouse. |
| `almacenes[].cantidadSurtir` | integer | Units suggested to fulfill from this warehouse (greedy allocation). |

Delivery and payment fields (see [Delivery, address and payment](#delivery-address-and-payment)). They are `null` or empty on pre-orders that were created without them:

| Field | Type | Description |
| --- | --- | --- |
| `branchCode` | string | Branch code (`departments.code`). |
| `branchName` | string | Branch name. |
| `sellerCode` | string | Salesperson's Kingdee seller code; `null` if it wasn't sent. |
| `sellerName` | string | Salesperson's name in ERP-MX; `null` if it wasn't sent. |
| `deliveryMethod` | string | `RECOLECCION`, `PAQUETERIA` or `FLETERA`. |
| `deliveryServiceId` | integer | Parcel service id (only `PAQUETERIA`). |
| `deliveryServiceName` | string | Parcel service name, for example `Entrega a Domicilio`. |
| `fleteraCode` | string | Freight carrier code (only `FLETERA`). |
| `shippingAddress` | object | Delivery address, with the same fields that were sent. |
| `payments[]` | array | `method`, `paymentFormId` (`sat_FormaPago.ID`), `amount` and `paymentDate`. |
| `paymentSchedule` | string | Time slot or shift. |
| `branchNote` | string | Note for the branch. |
| `orderNo` | string | Order number in the source system. |
| `orderDate` | date | Order date in the source system. |
| `warehouseGroup` | string | `CDMX`, `GDL` or `CDMX+GDL`. |
| `warehouseCodes[]` | array of string | Codes of the group's warehouses. |
| `items[].warehouseCodes[]` | array of string | Warehouses the product can be fulfilled from. Empty = any. |
| `couponDiscount` | decimal | Total coupon discount. |
| `coupons[]` | array | The fields that were sent, plus `kingdeeCode` (coupon code in Kingdee, `null` until it's created), `applied` (`true` once it was applied as a payment in the quotation) and `cancelled` (`true` if the pre-order or the quotation was cancelled; the code can be used again). |

### Response

```json
{
  "id": 12,
  "folio": "C00123-00012",
  "customerCode": "C00123",
  "email": "cliente@example.com",
  "phone": "8112345678",
  "notes": "Entregar por la tarde",
  "status": "PENDIENTE",
  "isApproved": false,
  "total": 1570.00,
  "createdAt": "2026-07-01T10:15:30.123",
  "branchCode": "801010306",
  "branchName": "Sucursal Izazaga",
  "deliveryMethod": "PAQUETERIA",
  "deliveryServiceId": 4,
  "deliveryServiceName": "Entrega a Domicilio",
  "fleteraCode": null,
  "shippingAddress": {
    "recipient": "Juan Pérez",
    "phone": "5512345678",
    "postalCode": "06000",
    "street": "Izazaga 89",
    "neighborhood": "Centro",
    "city": "Cuauhtémoc",
    "state": "CDMX",
    "references": null,
    "businessName": null,
    "taxId": null
  },
  "payments": [
    { "method": "EFECTIVO", "paymentFormId": 1, "amount": 1570.00, "paymentDate": "2026-07-02T00:00:00" }
  ],
  "paymentSchedule": null,
  "branchNote": null,
  "items": [
    {
      "id": 45,
      "productCode": "FDA07",
      "quantity": 2,
      "unitPrice": 560.00,
      "amount": 1120.00,
      "stockDisponible": 1236,
      "cantidadCubierta": 2,
      "cantidadAgotada": 0,
      "estadoSurtido": "CUBIERTA",
      "almacenes": [
        { "almacenId": 1540424, "almacen": "Almacen San Martin", "stockDisponible": 970, "cantidadSurtir": 2 },
        { "almacenId": 1540415, "almacen": "Almacen Apodaca",     "stockDisponible": 266, "cantidadSurtir": 0 }
      ]
    },
    {
      "id": 46,
      "productCode": "000001",
      "quantity": 1,
      "unitPrice": 450.00,
      "amount": 450.00,
      "stockDisponible": 0,
      "cantidadCubierta": 0,
      "cantidadAgotada": 1,
      "estadoSurtido": "SIN_STOCK",
      "almacenes": []
    }
  ]
}
```

### 6.4 List pre-orders with detail (English endpoint)

Lists **every** pre-order (optionally filtered by status) with the same enriched per-item detail as `6.3` (stock per warehouse, covered/shortage quantity, fulfillment status and suggested allocation). The stock for all items is resolved in a single query.

:::info Language
This endpoint is fully **in English** — route, JSON field names, and status values — because it is reviewed by the China team. The other pre-order endpoints stay in Spanish. It is served on an absolute route (`/api/preorders/detail`), outside the `/api/PreOrdenes` prefix.
:::

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/preorders/detail?status={status}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | Filter by status in **English**: `PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`. If omitted, returns all pre-orders. |

Per-item fields (English equivalents of the Spanish fields in `6.3`):

| Field | Type | Description |
| --- | --- | --- |
| `availableStock` | integer | Total deliverable stock across all sales warehouses. |
| `coveredQuantity` | integer | How much of the requested quantity can be fulfilled. |
| `shortageQuantity` | integer | How much cannot be fulfilled (shortage). |
| `fulfillmentStatus` | string | `COVERED`, `DISTRIBUTE`, `PARTIALLY_COVERED` or `OUT_OF_STOCK`. |
| `warehouses[]` | array | Only warehouses that hold stock, ordered from most to least. |
| `warehouses[].warehouseId` | integer | Warehouse id. |
| `warehouses[].warehouse` | string | Warehouse name. |
| `warehouses[].availableStock` | integer | Deliverable units in this warehouse. |
| `warehouses[].quantityToFulfill` | integer | Units suggested to fulfill from this warehouse (greedy allocation). |

The pre-order `status` is also returned in English: `PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`.

The delivery, payment, warehouse and coupon fields of `6.3` (including `orderNo`, `warehouseGroup`, `warehouseCodes`, `couponDiscount`, `coupons[]` and `items[].warehouseCodes`) are returned with the same names, with these values translated:

- `deliveryMethod`: `PICKUP` (`RECOLECCION`), `PARCEL` (`PAQUETERIA`) or `FREIGHT` (`FLETERA`).
- `payments[].method`: `CASH`, `CREDIT_CARD`, `DEBIT_CARD`, `TRANSFER` or `CASH_DEPOSIT`.

### Response

```json
[
  {
    "id": 21,
    "folio": "NLN2A101766-00021",
    "customerCode": "NLN2A101766",
    "email": null,
    "phone": null,
    "notes": null,
    "status": "PENDING",
    "isApproved": false,
    "total": 153190.00,
    "createdAt": "2026-07-27T09:40:00.000",
    "items": [
      {
        "id": 84,
        "productCode": "001135",
        "quantity": 40,
        "unitPrice": 929.00,
        "amount": 37160.00,
        "availableStock": 1710,
        "coveredQuantity": 40,
        "shortageQuantity": 0,
        "fulfillmentStatus": "COVERED",
        "warehouses": [
          { "warehouseId": 1540424, "warehouse": "Almacen San Martin", "availableStock": 819, "quantityToFulfill": 40 },
          { "warehouseId": 1540418, "warehouse": "Cedis Vallejo",       "availableStock": 283, "quantityToFulfill": 0 }
        ]
      }
    ]
  }
]
```

### 6.5 Delivery options

Returns what the customer can choose when the pre-order is shipped. It uses the same filters as the quotation screen in ERP-MX:

- `paqueterias[]`: active parcel services that cover the postal code. `id` is the value to send in `deliveryServiceId`.
- `fleteras[]`: freight carriers. `code` is the value to send in `fleteraCode`.
- `cedis[]`: warehouses where a branch order can be picked up. They are the warehouses that the ERP-MX quotation offers for fulfillment (including Peru `101301`), plus every enabled CEDIS. With `branchCode`, the exact list for that branch, which may include its own warehouse. Without it, or if the branch has no linked warehouses, the warehouses shared by the branches plus the CEDIS. `code` is the value to send in `pickupWarehouseCode`.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/PreOrdenes/opciones-entrega?postalCode={postalCode}&branchCode={branchCode}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `postalCode` | string | No | Delivery postal code. If omitted, `paqueterias` comes back empty and only `fleteras` is returned. |
| `branchCode` | string | No | Branch of the order (`departments.code`). Returns that branch's pickup warehouses in `cedis[]`. If it does not exist: 400 with `message`. |

### Response

```json
{
  "postalCode": "06000",
  "branchCode": "801010306",
  "paqueterias": [
    { "id": 4, "name": "Entrega a Domicilio" },
    { "id": 3, "name": "PAQUETEEXPRESS" }
  ],
  "fleteras": [
    { "code": "FLT-0001", "name": "FLETERA EJEMPLO" }
  ],
  "cedis": [
    { "code": "101301", "name": "Peru" },
    { "code": "80102", "name": "Almacen Apodaca" },
    { "code": "80103", "name": "Cedis Pantaco 105" },
    { "code": "80104", "name": "Cedis Ceylan" },
    { "code": "80105", "name": "Cedis Vallejo" },
    { "code": "80107", "name": "Cedis Montevideo" },
    { "code": "80108", "name": "Almacen Gonzalez Gallo" },
    { "code": "80110", "name": "Almacen Molina" },
    { "code": "80111", "name": "Almacen San Martin" }
  ]
}
```

### 6.6 What happens when the pre-order is approved

When the salesperson approves the pre-order in ERP-MX ("Aprobar y crear cotización"), the quotation is created with:

- **Branch:** the one in `branchCode`. Without it, the branch of the salesperson. The warehouses offered for picking are that branch's.
- **Delivery form:**
  - `RECOLECCION` becomes form 1, without an address. With `pickupWarehouseCode`, the quotation comment and log say "Recolección en CEDIS ..." and that CEDIS is proposed first for picking.
  - `PAQUETERIA` becomes form 2. The address is saved as a customer address with the parcel service.
  - `FLETERA` becomes form 3. The address is saved as a customer address with the freight carrier.
- **Warehouses:** if the product carries `warehouseCodes`, the salesperson can only fulfill it from those warehouses.
- **Comment:** the payments, coupons, time slot and branch note go into the quotation comment. No payment is created from `payments`.
- **Shipping cost:** ERP-MX calculates it when the quotation is saved.

If the pre-order carries **coupons**:

1. **A single quotation** is created, even if the warehouses are in different cities.
2. When the quotation's payments are linked and it moves to status "payment not processed" (29), ERP-MX creates the coupon in Kingdee (`CreateGiftTicket`, type `LQLX003`, valid for 60 days from that day), publishes it to the customer (`CreateTicketsPublish`) and registers it as a payment of the quotation for its `faceValue`.
3. When the sale is generated, the coupon is consumed in Kingdee (`CreateTicketsReturn`), just like warranty coupons.

From then on, `GET /api/PreOrdenes/{id}` returns the Kingdee code in `coupons[].kingdeeCode` and `applied: true`.

If the pre-order is cancelled, or the whole quotation is cancelled before the sale, the coupon is cancelled too: if it already existed in Kingdee it is returned (`CreateTicketsReturn`) and its payment in the quotation is declined. `GET` then returns `cancelled: true`, and BambooERP reports it to the source system as `UNUSED` so the customer can use it again.

### 6.7 Pre-order status (English endpoint)

Where each pre-order of the Online Store is in Bamboo, from the moment it arrives until it is collected:

- the pre-order itself (`PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`, with the cancel reason);
- the **quotations** it became when the salesperson converted it (one per city when the warehouses are in different cities);
- for each quotation, every **warehouse** that supplies it, with its fulfillment stage, its dates and the SKUs and pieces it supplies.

It is meant to be polled: ask for the pre-orders that changed since your last call (`updatedSince`) or for a list of your order numbers (`orderNo`).

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/preorders/status?orderNo={orderNo}&updatedSince={updatedSince}&page=1&pageSize=100
```

Read key (`X-API-Key`), like the other read endpoints. Without filters it returns every pre-order, newest first, paged.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `orderNo` | string | No | Online Store order numbers (`orderNo` of `6.1`), separated by commas. Up to 500. |
| `folio` | string | No | Bamboo pre-order folios, separated by commas. Up to 500. |
| `status` | string | No | `PENDING`, `TAKEN`, `CONVERTED` or `CANCELLED`. |
| `updatedSince` | datetime | No | Only pre-orders with any activity in Bamboo since this moment, Mexico City time (e.g. `2026-12-07T09:00:00`). See below what counts as activity. |
| `startDate`, `endDate` | date | No | Pre-orders created in this range. A date without time covers the whole day. |
| `page` | integer | No | Page, from `1`. Default `1`. |
| `pageSize` | integer | No | `1` to `500`. Default `100`. |

Errors: `400` with `{ "message": "..." }` when `status`, `page`, `pageSize` or the dates are not valid.

**What counts as activity for `updatedSince`:** the pre-order was created, changed or cancelled; one of its quotations changed; a warehouse got it, started or finished picking, the security check or packing; or anything was written to the quotation log (that is where Bamboo dates the shipping label and the collection). The same dates give `lastActivityAt`. Keep the `asOf` of each response and send it as the next `updatedSince`.

#### Pre-order

| Field | Description |
| --- | --- |
| `asOf` | Moment the data was read (Mexico City time, with offset). |
| `page`, `pageSize`, `totalRecords`, `totalPages` | Paging. `totalRecords` counts every pre-order of the filter. |
| `preOrders[].id`, `folio` | Bamboo id and folio of the pre-order. |
| `preOrders[].orderNo`, `orderDate` | Order number and date in the Online Store, as they were sent. |
| `preOrders[].customerCode`, `branchCode` | As they were sent. |
| `preOrders[].deliveryMethod` | `PICKUP`, `PARCEL` or `FREIGHT`. |
| `preOrders[].status` | `PENDING` (waiting for a salesperson), `TAKEN`, `CONVERTED` (it became a quotation) or `CANCELLED`. |
| `preOrders[].cancelledAt`, `cancelReason` | When and why it was cancelled in Bamboo. `null` if it was not. |
| `preOrders[].fulfillmentStage` | Summary of the whole order: the **least advanced** stage among the warehouses of its quotations (the order is complete when it says `COLLECTED`). `null` while it has no quotation. `CANCELLED` when the pre-order or all its quotations were cancelled. |
| `preOrders[].lastActivityAt` | Latest activity Bamboo recorded for the pre-order. |

#### Quotations

| Field | Description |
| --- | --- |
| `quotations[].quotationFolio` | Folio of the quotation in Bamboo (e.g. `2612-00370`). |
| `quotations[].city` | City it was split for (`CDMX`, `GDL`, `MTY`...). `null` when the pre-order became a single quotation. |
| `quotations[].status` | `PENDING_PAYMENT_VALIDATION` (Finance has not validated the payment; no warehouse is working on it yet), `PAYMENT_VALIDATED` (sent to the warehouses) or `CANCELLED`. Any other status comes as `OTHER`. |
| `quotations[].statusRaw` | Bamboo status name, in Spanish, as the ERP shows it. |
| `quotations[].lastActivityAt` | Latest activity of this quotation. |

#### Warehouses

One per warehouse that supplies the quotation. Before the payment is validated a quotation usually has no warehouses yet.

| Field | Description |
| --- | --- |
| `warehouses[].warehouseCode`, `warehouseName` | Warehouse (same code as in Kingdee). |
| `warehouses[].stage` | Fulfillment stage of this warehouse (table below). |
| `warehouses[].statusId`, `statusRaw` | Bamboo status of this warehouse, in Spanish, as the ERP shows it. Use them when `stage` is `OTHER`. |
| `warehouses[].assignedAt` | When the warehouse got the order. |
| `warehouses[].pickingStartedAt`, `pickedAt` | Picking started and finished. |
| `warehouses[].securityCheckedAt` | End of the security check after picking. |
| `warehouses[].packingStartedAt`, `packedAt` | Packing started and finished. |
| `warehouses[].boxes` | Boxes packed, when recorded. |
| `warehouses[].items[]` | `sku` and `quantity` this warehouse supplies. |

Not every warehouse goes through every step (a pickup order is not packed, for example), so some dates stay `null`.

| `stage` | Bamboo status (`statusRaw`) |
| --- | --- |
| `WAITING_PAYMENT_VALIDATION` | The quotation's payment is not validated yet |
| `WAITING_PICKING` | Sin procesar, Pago Validado, Pago sin proceso, Surtido sin proceso |
| `OUT_OF_STOCK` | Agotados, Por llegar, Agotados y por llegar |
| `IN_PICKING` | Surtido en proceso, Resurtido |
| `PICKED` | Surtido |
| `IN_SECURITY_CHECK` | Validar..., Validar incidencia |
| `SECURITY_CHECKED` | Validado por Seguridad |
| `IN_PACKING` | Empacado... (in process) |
| `PACKED` | Empacado Finalizado |
| `IN_SHIPPING_LABEL` | Guia... (in process) |
| `SHIPPING_LABEL_READY` | Guia Generada, Guia Pegada |
| `READY_FOR_COLLECTION` | Pendientes Recolectar (freight, delivery, pickup or parcel) |
| `NOT_SENT`, `SENT`, `RECEIVED` | Sin enviar, Enviado, Recibido |
| `COLLECTED` | Recolectado, Recolectado Local |
| `CANCELLED` | Cancelado |
| `OTHER` | Any other status; read `statusRaw` |

### Response

```json
{
  "asOf": "2026-12-07T11:40:19.109-06:00",
  "page": 1,
  "pageSize": 100,
  "totalRecords": 1,
  "totalPages": 1,
  "preOrders": [
    {
      "id": 938,
      "folio": "CMX2A100000-00938",
      "orderNo": "801010313-20261201001",
      "orderDate": "2026-12-01T00:00:00",
      "customerCode": "CMX2A100000",
      "branchCode": "801010313",
      "deliveryMethod": "PICKUP",
      "status": "CONVERTED",
      "createdAt": "2026-12-01T18:02:11.400",
      "cancelledAt": null,
      "cancelReason": null,
      "fulfillmentStage": "COLLECTED",
      "lastActivityAt": "2026-12-05T11:31:51.233",
      "quotations": [
        {
          "quotationFolio": "2612-00370",
          "city": "CDMX",
          "status": "PAYMENT_VALIDATED",
          "statusRaw": "Pago Validado",
          "lastActivityAt": "2026-12-05T11:31:51.233",
          "warehouses": [
            {
              "warehouseCode": "80103",
              "warehouseName": "Cedis Pantaco 105",
              "stage": "COLLECTED",
              "statusId": 21,
              "statusRaw": "Recolectado",
              "assignedAt": "2026-12-02T14:01:29.123",
              "pickingStartedAt": "2026-12-02T15:07:39.173",
              "pickedAt": "2026-12-02T16:34:50.863",
              "securityCheckedAt": null,
              "packingStartedAt": null,
              "packedAt": null,
              "boxes": null,
              "items": [
                { "sku": "003471", "quantity": 15 },
                { "sku": "003487", "quantity": 3 }
              ]
            }
          ]
        },
        {
          "quotationFolio": "2612-00371",
          "city": "GDL",
          "status": "PAYMENT_VALIDATED",
          "statusRaw": "Pago Validado",
          "lastActivityAt": "2026-12-04T12:32:07.703",
          "warehouses": [
            {
              "warehouseCode": "80102",
              "warehouseName": "Almacen Apodaca",
              "stage": "COLLECTED",
              "statusId": 21,
              "statusRaw": "Recolectado",
              "assignedAt": "2026-12-02T14:01:47.097",
              "pickingStartedAt": "2026-12-02T15:22:08.850",
              "pickedAt": "2026-12-02T15:37:37.237",
              "securityCheckedAt": "2026-12-02T15:40:15.800",
              "packingStartedAt": null,
              "packedAt": null,
              "boxes": 45,
              "items": [
                { "sku": "001300", "quantity": 10 }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## 7. Sales (English endpoint)

Detailed query of the sales registered in BambooERP: header, customer, totals, invoicing, the line-by-line detail and the status of each warehouse.

:::info Language
This API is fully **in English** — routes, JSON field names, and status values — because it is handled by the China team, same as `6.4`. The other endpoints stay in Spanish.
:::

### How a sale is modelled

A sale is stored in `quotation` (header, totals and **overall status**) and its detail in `quotation_detail`, where every line holds the warehouse that fulfills it.

- While the sale is a **quotation**, that overall status is the only one that exists: `isQuotation` is `true` and `warehouses[]` comes back empty.
- Once the quotation is validated, **the order is split and each warehouse keeps its own status**. At that point `isQuotation` turns `false` and `warehouses[]` carries the current status of each one.

In practice, sales not split yet sit in status `Sin procesar` and split ones in `Pago Validado`, but `isQuotation` is computed from the actual existence of per-warehouse orders, not from the status name.

Every status is returned twice:

| Field | Description |
| --- | --- |
| `statusRaw` | Status name exactly as stored in BambooERP (in Spanish). Useful to trace the original value. |
| `status` | That same value normalized to the English stages below. |

**Possible values of `status`:**

| Value | Meaning |
| --- | --- |
| `IN_QUOTATION` | Still being quoted |
| `SENT_TO_CEDIS` | Payment processed, sent to the CEDIS |
| `IN_PICKING` | Being picked |
| `IN_PACKING_OR_REVIEW` | Being packed or reviewed |
| `IN_SHIPPING_LABEL` | Shipping label in process |
| `DELIVERED` | Collected or delivered |
| `CANCELLED` | Cancelled |
| `UNKNOWN` | Status not mapped |

### Branch and department

A sale reaches its branch through its department:

```text
quotation.DepartamentoId -> departments.id
departments.branchId     -> starnet_branches.id
```

Filter with `branchCode` in `7.1`, using `starnet_branches.code` (for example `801.10.02` for Sucursal Florida). One branch groups several departments, so `801.01.01` (REGIONES) covers the sales of Oficina, Rutas, Region Noreste, and AEK together.

The list returns `branchCode` and `branch` (name). The detail returns a `branch` object and the `department` it came from:

| Field | Type | Description |
| --- | --- | --- |
| `branch.branchId` | integer | Branch id (`starnet_branches.id`). |
| `branch.code` | string | Branch code — the value the `branchCode` filter takes. Example: `801.10.02` |
| `branch.name` | string | Branch name. Example: `Sucursal Florida` |
| `department.departmentId` | integer | Department id (`departments.id`). |
| `department.code` | string | Department code. Example: `801010302` |
| `department.name` | string | Department name. |
| `department.zone` | string | Zone it belongs to. Example: `CDMX`, `GDL`, `MTY` |

:::note
A few sales do not resolve a branch: either they have no department, or they point to a department id that no longer exists in `departments`. In those cases `branch` and `department` come back as `null`.
:::

### Seller and payments

The salesperson who registered the sale comes from `quotation.usuarioId` joined against `catUsers`. The list returns `sellerId` and `seller` (full name); the detail returns a `seller` object with code, email, and username.

The detail also returns `payments[]`, the payments registered against the sale with their payment form. The relation goes:

```text
quotation.id                     -> rel_quotes_to_payments.Quote_id
rel_quotes_to_payments.VoucherId -> Payments.Id
```

:::note
The payment is carried by `VoucherId`, not by `payment_id`. Rows with `VoucherId = 0` are placeholders without a payment and are skipped.
:::

| Field | Type | Description |
| --- | --- | --- |
| `payments[].paymentId` | integer | Payment id (`Payments.Id`). |
| `payments[].folio` | string | Payment folio. Example: `PAY-0726-000010` |
| `payments[].paymentDate` | datetime | Date of the payment. |
| `payments[].amount` | decimal | Amount of this payment. |
| `payments[].paymentFormCode` | string | SAT code of the payment form (`sat_FormaPago.vchCode`). Example: `03` |
| `payments[].paymentForm` | string | Payment form name. Example: `Transferencia electronica de fondos` |
| `payments[].statusRaw` | string | Payment status as stored in BambooERP (in Spanish). |
| `payments[].status` | string | `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` or `UNKNOWN`. |
| `payments[].reference` | string | Bank reference, when registered. |
| `payments[].paymentType` | string | Payment type as stored. Example: `payment` |
| `payments[].createdAt` | datetime | When the payment was tied to the sale. |

A sale can carry several payments with different forms — for example a transfer, a set of credit-note balances, and cash on the same sale. `totals.paymentsTotal` sums `payments[].amount`.

:::warning
`paymentsTotal` does **not** have to match `total`: a sale can be partially paid, or carry payments registered above its total. Do not use it to infer that a sale is settled.
:::

### 7.1 List sales

Paged list of sales, ordered from newest to oldest. Every sale carries its overall status and, once the quotation has been validated, the status of each warehouse order.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sales
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | No | Lower bound of the sale date. Example: `2026-07-01` |
| `endDate` | date | No | Upper bound of the sale date. If sent without a time part, the whole day is included. |
| `customerCode` | string | No | Exact customer code. Example: `SLP2A101255` |
| `folio` | string | No | Partial match on the folio. Example: `2607-` |
| `statusId` | integer | No | **Overall** status of the sale (`quotation.status_id`). Only 5 values ever reach it — see the warning below. |
| `warehouseStatusId` | integer | No | Status of the **per-warehouse orders**: keeps sales where at least one warehouse is currently in that status. Example: `21` (Recolectado) |
| `warehouseId` | integer | No | Only sales with lines fulfilled by that warehouse. |
| `branchCode` | string | No | Branch code (`starnet_branches.code`). Example: `801.10.02` (Sucursal Florida) |
| `onlyQuotations` | boolean | No | `true` keeps only the sales still in quotation. |
| `deliveryMethod` | string | No | `PICKUP` (the customer picks the order up), `PARCEL` (parcel service, including LinkBits local delivery) or `FREIGHT` (freight carrier). Case-insensitive; any other value returns `400`. |
| `includePayments` | boolean | No | `true` adds `payments[]` and `paymentsTotal` to every sale in the list. Default `false`. |
| `page` | integer | No | Page number. Default `1`. |
| `pageSize` | integer | No | Page size. Default `50`, maximum `200`. |

:::warning `statusId` is not the fulfillment stage
`quotation.status_id` only ever holds 5 values: `1` Sin procesar, `27` Pago Validado, `23` Cancelado, `28` Pago no valido and `29` Pago sin proceso.

The fulfillment stages — `21` Recolectado, `18` Guia Generada, `15` Empacado Finalizado, and the rest — live on the **per-warehouse orders**, so `statusId=21` always returns 0 sales. Use `warehouseStatusId=21` instead.
:::

:::info `deliveryMethod`
Every sale returns its `deliveryMethod`, worked out with the same rule BambooERP uses: freight carrier first (`IsFletera = 1`), then parcel (`is_deliver = 1`), otherwise pickup. A quotation whose delivery has not been chosen yet counts as `PICKUP`, so for pickups that are really going ahead, combine it with `statusId=27` (Pago Validado) or `warehouseStatusId`.
:::

By default the list does **not** include payments, because they cost one extra query per page. Ask for them with `includePayments=true` and every sale gains `payments[]` (same fields as the detail) plus `paymentsTotal`. The detail endpoint always returns them.

Example with filters:

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sales?startDate=2026-07-01&endDate=2026-07-31&pageSize=50
GET http://pfconexionlinkbits.ddns.net:50780/api/sales?branchCode=801.01.01&startDate=2026-05-01&endDate=2026-06-01&warehouseStatusId=21&includePayments=true
GET http://pfconexionlinkbits.ddns.net:50780/api/sales?deliveryMethod=PICKUP&branchCode=801.10.02&startDate=2026-11-01
```

:::note
All filters travel in the **query string**. This is a `GET`: filters sent as a JSON body are ignored, and the request comes back as if it had no filters at all.
:::

### Response

```json
{
  "page": 1,
  "pageSize": 50,
  "totalRecords": 46,
  "totalPages": 1,
  "sales": [
    {
      "saleId": 78989,
      "folio": "2607-00037",
      "date": "2026-07-21T15:58:26.343",
      "customerCode": "SLP2A101255",
      "customer": "JESUS ADIEL DOMINGO MONSIVAIS",
      "branchCode": "801.10.02",
      "branch": "Sucursal Florida",
      "sellerId": 167,
      "seller": "Fernando Dominguez Garcia",
      "deliveryMethod": "PARCEL",
      "statusId": 27,
      "statusRaw": "Pago Validado",
      "status": "SENT_TO_CEDIS",
      "isQuotation": false,
      "units": 7600,
      "totalLines": 7,
      "total": 130997.0,
      "warehouses": [
        {
          "warehouseId": 1540420,
          "warehouse": "Cedis Motevideo",
          "statusId": 17,
          "statusRaw": "Guia en proceso",
          "status": "IN_SHIPPING_LABEL"
        },
        {
          "warehouseId": 1540418,
          "warehouse": "Cedis Vallejo",
          "statusId": 11,
          "statusRaw": "Empacado sin procesar",
          "status": "IN_PACKING_OR_REVIEW"
        }
      ]
    }
  ]
}
```

### 7.2 Sale detail

Gets the full detail of a sale by folio. Returns `404` if no sale exists with that folio.

On top of the header and the full detail, `warehouses[]` summarizes each per-warehouse order (status, units, lines and amount it accounts for) and every item states the warehouse fulfilling it along with the status of that order.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sales/{folio}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folio` | string | Yes | Sale folio. Example: `2607-00037` |

`deliveryMethod` returns `PICKUP`, `PARCEL` or `FREIGHT`, with the same rule as the `deliveryMethod` filter of `7.1`.

Totals:

| Field | Type | Description |
| --- | --- | --- |
| `units` | integer | Units summed from the product lines. |
| `totalLines` | integer | Number of detail lines (products and services). |
| `productsSubtotal` | decimal | Sum of the product lines. |
| `servicesTotal` | decimal | Sum of the service lines (shipping, freight, etc.). |
| `lineDiscount` | decimal | Discount summed from the detail lines. |
| `paymentsTotal` | decimal | Sum of `payments[].amount` — what has actually been paid. |
| `deliveryTotal` | decimal | Column `total_deliver` of `quotation`. |
| `assuredTotal` | decimal | Column `total_of_assured` of `quotation`. |
| `freightCarrierTotal` | decimal | Column `total_fletera` of `quotation`. |
| `total` | decimal | The amount the sale closes with (column `total`). |
| `initialTotal` | decimal | Total before any modification (column `total_initial`). |
| `hasDiscount` | boolean | Whether the sale carries a discount. |

Per-warehouse fields:

| Field | Type | Description |
| --- | --- | --- |
| `warehouses[].warehouseId` | integer | Warehouse id. |
| `warehouses[].warehouse` | string | Warehouse name. |
| `warehouses[].statusRaw` | string | Status of that warehouse order as stored in BambooERP. |
| `warehouses[].status` | string | Same status normalized to English. |
| `warehouses[].assignedAt` | datetime | When the order was assigned to the warehouse. |
| `warehouses[].units` | integer | Units this warehouse fulfills. |
| `warehouses[].totalLines` | integer | Detail lines this warehouse fulfills. |
| `warehouses[].amount` | decimal | Amount those lines account for. |

Per-item fields:

| Field | Type | Description |
| --- | --- | --- |
| `items[].productCode` | string | Internal product code. |
| `items[].sku` | string | Product SKU. |
| `items[].product` | string | Product name. |
| `items[].quantity` | integer | Quantity ordered. |
| `items[].unitPrice` | decimal | Unit price. |
| `items[].discount` | decimal | Discount applied to the line. |
| `items[].amount` | decimal | Line amount (`quantity * unitPrice`). |
| `items[].isService` | boolean | `true` for service lines such as shipping or freight. |
| `items[].warehouseId` | integer | Warehouse fulfilling the line (`null` for services). |
| `items[].warehouse` | string | Warehouse name. |
| `items[].warehouseStatus` | string | Status of that warehouse order (`null` while still a quotation). |
| `items[].notes` | string | Line notes. |

### Response

```json
{
  "saleId": 78989,
  "folio": "2607-00037",
  "date": "2026-07-21T15:58:26.343",
  "customer": {
    "customerCode": "SLP2A101255",
    "name": "JESUS ADIEL DOMINGO MONSIVAIS",
    "email": "",
    "phone": "",
    "branch": null
  },
  "seller": {
    "sellerId": 167,
    "name": "Fernando Dominguez Garcia",
    "code": "testLuisilloPillo",
    "email": "Fernando.DominguezGarcia@gmail.com",
    "username": "1369"
  },
  "branch": {
    "branchId": 1148512,
    "code": "801.10.02",
    "name": "Sucursal Florida"
  },
  "department": {
    "departmentId": 10,
    "code": "801010302",
    "name": "Sucursal Florida",
    "zone": "CDMX"
  },
  "deliveryMethod": "PARCEL",
  "status": {
    "statusId": 27,
    "statusRaw": "Pago Validado",
    "status": "SENT_TO_CEDIS",
    "isQuotation": false,
    "statusDate": "2026-07-21T16:37:14.49"
  },
  "totals": {
    "units": 7600,
    "totalLines": 7,
    "productsSubtotal": 129700.0,
    "servicesTotal": 6127.0,
    "lineDiscount": 0.0,
    "paymentsTotal": 135827.0,
    "deliveryTotal": 0.0,
    "assuredTotal": 1297.0,
    "freightCarrierTotal": 0.0,
    "total": 130997.0,
    "initialTotal": null,
    "hasDiscount": false
  },
  "invoicing": {
    "requiresInvoice": false,
    "invoiced": false,
    "isCredit": false,
    "isDirectSale": false
  },
  "warehouses": [
    {
      "warehouseId": 1540418,
      "warehouse": "Cedis Vallejo",
      "statusId": 11,
      "statusRaw": "Empacado sin procesar",
      "status": "IN_PACKING_OR_REVIEW",
      "assignedAt": "2026-07-21T16:26:10.67",
      "units": 5400,
      "totalLines": 3,
      "amount": 34900.0
    },
    {
      "warehouseId": 1540420,
      "warehouse": "Cedis Motevideo",
      "statusId": 17,
      "statusRaw": "Guia en proceso",
      "status": "IN_SHIPPING_LABEL",
      "assignedAt": "2026-07-21T16:26:10.67",
      "units": 2200,
      "totalLines": 2,
      "amount": 94800.0
    }
  ],
  "items": [
    {
      "itemId": 711380,
      "productCode": "000449",
      "sku": "B03W10",
      "product": "FOCO LED B03W10",
      "quantity": 5000,
      "unitPrice": 5.0,
      "discount": 0.0,
      "amount": 25000.0,
      "isService": false,
      "warehouseId": 1540418,
      "warehouse": "Cedis Vallejo",
      "warehouseStatus": "IN_PACKING_OR_REVIEW",
      "notes": null
    },
    {
      "itemId": 711385,
      "productCode": "LB00001",
      "sku": null,
      "product": "ENVIO %",
      "quantity": 1,
      "unitPrice": 1297.0,
      "discount": 0.0,
      "amount": 1297.0,
      "isService": true,
      "warehouseId": null,
      "warehouse": null,
      "warehouseStatus": null,
      "notes": null
    }
  ],
  "payments": [
    {
      "paymentId": 34049,
      "folio": "PAY-0726-000010",
      "paymentDate": "2026-07-21T00:00:00",
      "amount": 135827.0,
      "paymentFormCode": "01",
      "paymentForm": "Efectivo",
      "statusId": 29,
      "statusRaw": "Valido",
      "status": "VALID",
      "reference": null,
      "paymentType": "payment",
      "createdAt": "2026-07-21T16:36:06.54"
    }
  ]
}
```

## 8. Payments (English endpoint)

Registers payments in BambooERP (`Payments`), the same table the ERP writes when a voucher is uploaded. It also exposes a read endpoint to get a payment back by id.

:::info Language
This API is fully **in English** — routes, JSON field names, and status values — because it is handled by the China team, same as `6.4` and `7`. The other endpoints stay in Spanish.
:::

### How a payment is registered

A payment is created **pending validation**: status `4` (PENDIENTE) and no amount yet. The amount and the final status (`29` Valido / `30` Rechazado) are set later by whoever validates it inside the ERP. You can still send `amount` at creation time, and `statusId` if you need to override the default.

Two things are done by the database itself, so they are **not** part of the request:

| Done by | What it does |
| --- | --- |
| Trigger `trg_GenerarFolioPayments` | Generates `folio` with the format `PAY-MMYY-NNNNNN`, a consecutive per month. That is why `folio` is not sent in the body. |
| Trigger `trg_AfterInsert_Payments_InsertRelation` | Relates the payment to the sale in `rel_quotes_to_payments` when `saleFolio` is sent. |

:::warning Sending `saleFolio` moves the sale
When the payment is related to a sale, the database also moves that sale to status `29`. Omit `saleFolio` if you only want to register the payment without touching the sale.
:::

The receiving company is not sent either: it is derived from the bank account.

```text
bankId -> bancos.id
bancos.id_origen -> origen_cuenta.id   (accountId in the response)
```

Every status is returned twice, same as in `7`: `statusRaw` is the value as stored in BambooERP (in Spanish) and `status` is that value normalized to `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` or `UNKNOWN`.

### Kingdee fields

The payment can carry the fields of the Kingdee recharge document (充值单). Six of them are already covered by what the payment stores and must **not** be sent — they are derived from BambooERP catalogs. The rest are Kingdee's own identifiers: BambooERP has no catalog to resolve them against, so they are stored on `Payments` exactly as they arrive.

| Kingdee field | Body field | Where it comes from |
| --- | --- | --- |
| `FBillNo` (单据编号) | `kingdeeBillNo` | Sent. It does not replace `folio`, which the database keeps generating. |
| `FDate` (单据日期) | — | `paymentDate` |
| `FBizOrgId` / `FBizOrg` (业务组织) | `bizOrgId` / `bizOrgCode` | Sent |
| `FSETTLEORGID` / `FSETTLEORG` (结算组织) | `settleOrgId` / `settleOrgCode` | Sent |
| `FBranchID` / `Fbranch` (充值门店) | — | `departmentId` → `departments.branchId` → `starnet_branches.id` / `.code` |
| `FSalerID` / `FSaler` (业务员) | — | `sellerId` → `catUsers.code_seller`, stored as `kingdeeId_kingdeeCode_branchId` |
| `FCashierID` / `FCashier` (收银员) | `cashierId` / `cashierCode` | Sent. The cashier in Kingdee, which is not necessarily `uploadedById`. |
| `FCustomerID` / `FCustomer` (客户) | — | `customerCode` → `customers.customer_id` / `customer_code` |
| `FSETTLECURRENCYID` / `FSETTLECURRENCY` (结算币别) | `settleCurrencyId` / `settleCurrencyCode` | Sent |
| `FNote` (备注) | — | `comentary` |
| `FCardID` / `FCard` (卡号) | `cardId` / `cardNumber` | Sent |
| `FMemberID` / `FMember` (会员卡号) | `memberId` / `memberCardNumber` | Sent |
| `FAccountID` / `FAccount` (账户) | `kingdeeAccountId` / `kingdeeAccountCode` | Sent. Kingdee's account — unrelated to `accountId` in the response, which is the receiving company. |
| `FRechargeAmount` (充值金额) | `rechargeAmount` | Sent. What is credited to the card, as opposed to `amount`, which is what was collected. |
| `FReceiveTypeID` / `FReceiveType` (收款方式) | `receiveTypeId` / `receiveTypeCode` | Sent. Kingdee's receipt method, independent from `paymentFormId` (the SAT payment form). |
| `FReceiveCurrencyID` / `FReceiveCurrency` (收款币别) | `receiveCurrencyId` / `receiveCurrencyCode` | Sent. Defaults to the settlement currency. |
| `FReceiveAmt` (收款金额) | — | `amount` |
| `FExchangeRate` (汇率) | `exchangeRate` | Sent. Defaults to `1` while both currencies match; **required when they differ**, since BambooERP has no exchange rate table. |

All of them are optional, so the body the ERP already sends keeps working unchanged. The response carries a `kingdee` block with the document assembled and the `F*` names spelled exactly as Kingdee expects them (that block is the only part of the API that is not `camelCase`).

### 8.1 Register payment

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/payments
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `customerCode` | string | Yes | Customer the payment belongs to (`customers.customer_code`). Max 50 chars. |
| `bankId` | integer | Yes | Bank account the money was deposited into (`bancos.id`). Must exist and not be disabled. |
| `paymentFormId` | integer | Yes | Payment form (`sat_FormaPago.ID`). Example: `3` = transferencia. |
| `uploadedById` | integer | Yes | User registering the payment (`catUsers.idUsuario`). |
| `paymentDate` | date | No | Date of the payment. Defaults to today. |
| `amount` | decimal | No | Amount. Must be greater than zero when sent. Left empty until validation, same as the ERP. |
| `reference` | string | No | Bank reference of the transfer or deposit. Max 250 chars. |
| `paymentType` | string | No | `payment` (default), `credit` or `advance`. |
| `paymentFilePath` | string | No | Path of the uploaded voucher file. Max 250 chars. |
| `saleFolio` | string | No | Folio of the sale the payment is applied to (`quotation.billCode`). See the warning above. |
| `sellerId` | integer | No | Salesperson the payment is credited to (`catUsers.idUsuario`). |
| `departmentId` | integer | No | Branch the payment belongs to (`departments.id`). Defaults to the branch of `uploadedById`. |
| `statusId` | integer | No | Status the payment is created with (`catEstatus.idEstatus`). Defaults to `4` (PENDIENTE). |
| `comentary` | string | No | Comment. Max 1500 chars. |
| `observations` | string | No | Observations. Max 500 chars. |

Plus the Kingdee fields described above, all optional: `kingdeeBillNo`, `bizOrgId`, `bizOrgCode`, `settleOrgId`, `settleOrgCode`, `cashierId`, `cashierCode`, `kingdeeAccountId`, `kingdeeAccountCode`, `receiveTypeId`, `receiveTypeCode`, `settleCurrencyId`, `settleCurrencyCode`, `receiveCurrencyId`, `receiveCurrencyCode`, `exchangeRate`, `cardId`, `cardNumber`, `memberId`, `memberCardNumber` and `rechargeAmount`.

Request body:

```json
{
  "customerCode": "SIN2A100652",
  "paymentDate": "2026-08-05",
  "bankId": 7,
  "paymentFormId": 3,
  "amount": 504.70,
  "reference": "0123456789",
  "paymentType": "payment",
  "paymentFilePath": "comprobante-1785955090.jpeg",
  "saleFolio": "2608-00012",
  "uploadedById": 426,
  "sellerId": 123,
  "comentary": "Transferencia recibida",

  "kingdeeBillNo": "SKCZD000123",
  "bizOrgId": 847244,
  "bizOrgCode": "801",
  "settleOrgId": 847244,
  "settleOrgCode": "801",
  "cashierId": 1772,
  "cashierCode": "GW000041",
  "kingdeeAccountId": 100012,
  "kingdeeAccountCode": "BANK001",
  "receiveTypeId": 5,
  "receiveTypeCode": "SKFS03",
  "settleCurrencyId": 1,
  "settleCurrencyCode": "MXN",
  "receiveCurrencyId": 1,
  "receiveCurrencyCode": "MXN",
  "exchangeRate": 1.0,
  "cardId": 5001,
  "cardNumber": "6234567890",
  "memberId": 8801,
  "memberCardNumber": "VIP00034",
  "rechargeAmount": 504.70
}
```

Response — `201 Created`. Returns the payment as it was persisted, including the `folio` generated by the database.

```json
{
  "paymentId": 34076,
  "folio": "PAY-0826-000024",
  "customerCode": "SIN2A100652",
  "customer": "BAUDELIO GONZALEZ VAZQUEZ",
  "paymentDate": "2026-08-05T00:00:00",
  "amount": 504.70,
  "paymentFormId": 3,
  "paymentFormCode": "03",
  "paymentForm": "Transferencia electronica de fondos",
  "accountId": 3,
  "account": "XIAN INTERNATIONAL SA DE CV",
  "bankId": 7,
  "bank": "BBVA",
  "bankAccountNumber": "0124482190",
  "statusId": 4,
  "statusRaw": "PENDIENTE",
  "status": "PENDING",
  "reference": "0123456789",
  "paymentType": "payment",
  "saleId": 79021,
  "saleFolio": "2608-00012",
  "departmentId": 16,
  "department": "Sucursal Ramon Corona",
  "uploadedById": 426,
  "sellerId": 123,
  "paymentFilePath": "comprobante-1785955090.jpeg",
  "comentary": "Transferencia recibida",
  "observations": null,
  "createdAt": "2026-08-05T13:03:30.61",
  "kingdee": {
    "FBillNo": "SKCZD000123",
    "FDate": "2026-08-05T00:00:00",
    "FBizOrgId": 847244,
    "FBizOrg": "801",
    "FSETTLEORGID": 847244,
    "FSETTLEORG": "801",
    "FBranchID": 1148514,
    "Fbranch": "801.10.04",
    "FSalerID": 1772,
    "FSaler": "GW000041",
    "FCashierID": 1772,
    "FCashier": "GW000041",
    "FCustomerID": 5966485,
    "FCustomer": "SIN2A100652",
    "FSETTLECURRENCYID": 1,
    "FSETTLECURRENCY": "MXN",
    "FNote": "Transferencia recibida",
    "FCardID": 5001,
    "FCard": "6234567890",
    "FMemberID": 8801,
    "FMember": "VIP00034",
    "FAccountID": 100012,
    "FAccount": "BANK001",
    "FRechargeAmount": 504.70,
    "FReceiveTypeID": 5,
    "FReceiveType": "SKFS03",
    "FReceiveCurrencyID": 1,
    "FReceiveCurrency": "MXN",
    "FReceiveAmt": 504.70,
    "FExchangeRate": 1.0
  },
  "kingdeeSales": [
    {
      "saleId": 201363,
      "isPos": false,
      "folio": "XSCKD100949",
      "amountApplied": 5166.67,
      "appliedDate": "2026-05-18T17:29:44.433"
    }
  ]
}
```

#### `kingdeeSales`: the folio of the sale in Kingdee

The sales the payment was applied to come from `PaymentApplications`, and the folio of the document generated in Kingdee lives in one of two tables, picked by `isPOS`:

| `isPOS` | Table | Looked up by | Folio |
| --- | --- | --- | --- |
| `0` | `kingdee_sales_invoices` | `id = SaleId` | `bill_code`. Example: `XSCKD100949` |
| `1` | `KingDeeSalesPOS` | `Id = SaleId` | `Folio`. Example: `10040002604109633` |

It is a **list**, not a single field: one payment can be split across several sales. Payment `PAY-0526-000011`, for instance, is applied to three invoices (`XSCKD100949`, `XSCKD100955`, `XSCKD100950`), each with its own `amountApplied`.

:::note `saleId: 0` means the sale does not exist in Kingdee yet
The payment is already applied, but the sale has not been generated on the Kingdee side, so `folio` comes back `null`. The application is still published instead of being dropped, so it can be told apart from a payment that was never applied — that one returns `kingdeeSales` empty.
:::

Every reference is checked against BambooERP before the payment is inserted. If one does not exist, nothing is written and the API returns `400` with the reason:

```json
{ "message": "Customer 'NO-EXISTE' not found." }
```

| Case | Message |
| --- | --- |
| Customer not found | `Customer '{customerCode}' not found.` |
| Bank account not found | `Bank account {bankId} not found.` |
| Bank account disabled | `Bank account {bankId} is disabled.` |
| Payment form not found | `Payment form {paymentFormId} not found.` |
| User, seller, department or status not found | `{Entity} {id} not found.` |
| Sale folio not found | `Sale '{saleFolio}' not found.` |
| Invalid payment type | `paymentType must be one of: payment, credit, advance.` |
| Currencies differ without a rate | `exchangeRate is required when settleCurrencyCode and receiveCurrencyCode differ.` |

### 8.2 Get payment

Gets a payment by id, with the same structure as the response above. Returns `404` if no payment exists with that id.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/payments/{id}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | Yes | Payment id (`Payments.Id`). Example: `34076` |

### 8.3 List payments by status

Paged list of payments, newest first. The status is **filtered and published in English**, never with the Spanish name BambooERP stores in `catEstatus`.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/payments
```

| `status` | `catEstatus` | What it is |
| --- | --- | --- |
| `VALID` | `29` Valido | Payment validated |
| `REJECTED` | `30` Rechazado | Payment rejected |
| `PENDING` | `4` PENDIENTE | Registered, not reviewed yet — the status a payment is born with |
| `IN_PROCESS` | `17` EN PROCESO | Being validated |
| `CANCELLED` | `8` CANCELADO | Cancelled |

Several statuses can be asked for at once, comma separated. Omitting `status` returns every one of them.

```http
GET .../api/payments?status=REJECTED
GET .../api/payments?status=REJECTED,IN_PROCESS
GET .../api/payments?status=VALID&startDate=2026-08-01&endDate=2026-08-07
GET .../api/payments?status=VALID&customerCode=SLP2A101255&pageSize=100
GET .../api/payments?branchCode=801.10.02&status=VALID
GET .../api/payments?saleFolio=2608-00022
GET .../api/payments?kingdeeSaleFolio=XSCKD100949
GET .../api/payments?saleStartDate=2026-07-01&saleEndDate=2026-07-31
GET .../api/payments?kingdeeSaleStartDate=2026-05-01&kingdeeSaleEndDate=2026-05-31
```

:::note Two sale folios, two filters
`saleFolio` is the BambooERP sale — the one published in the response as `saleFolio`. `kingdeeSaleFolio` is the document generated in Kingdee — the one in `kingdeeSales[].folio`. They are different identifiers for the same commercial operation, so each has its own filter.

Combining `kingdeeSaleFolio` with `kingdeeSaleStartDate`/`kingdeeSaleEndDate` requires **the same sale** to satisfy both: a payment split across several invoices does not match by having the folio on one and the date on another.
:::

:::note Three date ranges, three different dates
`startDate`/`endDate` filter on **when the payment was made**, `saleStartDate`/`saleEndDate` on **when the sale was registered in BambooERP**, and `kingdeeSaleStartDate`/`kingdeeSaleEndDate` on **when the sale was billed in Kingdee**. They are independent and combine with AND, so a query can ask for payments collected in August against sales invoiced in Kingdee in May.

The `kingdeeSale*` range reads `PaymentApplications`, `kingdee_sales_invoices` and `KingDeeSalesPOS`. On an environment without those tables that filter fails; the rest of the endpoint does not touch them.
:::

:::note A wrong status is an error, not an empty page
A value outside the table returns `400` with the list of valid ones, so a typo cannot be read as "there are none":

```json
{ "message": "Unknown status: RECHAZADO. status must be one of: VALID, REJECTED, PENDING, IN_PROCESS, CANCELLED." }
```
:::

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | One or more statuses in English, comma separated. Example: `REJECTED,IN_PROCESS` |
| `statusId` | integer | No | Status by internal id (`catEstatus.idEstatus`), for callers working with the id. Combines with `status`. |
| `customerCode` | string | No | Exact customer code (`customers.customer_code`). Example: `SLP2A101255` |
| `folio` | string | No | Partial match on the payment folio. Example: `PAY-0826` |
| `saleFolio` | string | No | Folio of the **BambooERP** sale the payment was applied to (`quotation.billCode`). Exact match. Example: `2608-00022` |
| `kingdeeSaleFolio` | string | No | Folio of the sale as generated in **Kingdee**: `kingdee_sales_invoices.bill_code` (example: `XSCKD100949`) or `KingDeeSalesPOS.Folio` for a POS ticket (example: `10040002604109633`). Exact match. |
| `branchCode` | string | No | Branch **of the payment** (`starnet_branches.code`), reached through `Payments.DepartmentId` → `departments.branchId`. Same branch published as `kingdee.Fbranch`. Example: `801.10.02` |
| `startDate` | date | No | Lower bound of the **payment date** (`paymentDate`). Example: `2026-08-01` |
| `endDate` | date | No | Upper bound of the **payment date**. If sent without a time part, the whole day is included. |
| `saleStartDate` | date | No | Lower bound of the **BambooERP sale date** (`quotation.created_at`, the sale behind `saleFolio`). Leaves out payments with no related sale. |
| `saleEndDate` | date | No | Upper bound of the BambooERP sale date. Whole day included. |
| `kingdeeSaleStartDate` | date | No | Lower bound of the **Kingdee sale date**: `kingdee_sales_invoices.bill_date`, or `KingDeeSalesPOS.BillDate` when the sale is a POS ticket. Keeps the payment when at least one of its applications falls in the range. |
| `kingdeeSaleEndDate` | date | No | Upper bound of the Kingdee sale date. Whole day included. |
| `paymentFormId` | integer | No | SAT payment form (`sat_FormaPago.ID`). |
| `bankId` | integer | No | Bank account (`bancos.id`). |
| `departmentId` | integer | No | Branch or department of the payment (`departments.id`). |
| `sellerId` | integer | No | Salesperson the payment is credited to (`catUsers.idUsuario`). |
| `paymentType` | string | No | `payment`, `credit` or `advance`. |
| `page` | integer | No | Page number. Default `1`. |
| `pageSize` | integer | No | Page size. Default `50`, maximum `200`. |

:::note
All filters travel in the **query string**. This is a `GET`: filters sent as a JSON body are ignored, and the request comes back as if it had no filters at all.
:::

### Response

Every entry in `payments[]` is the **full payment record**, identical to the one `8.2` returns — the `kingdee` block included. On top of that, `summary` breaks down **everything the filter matched**, not just the current page, and `totalAmount` is the sum of those amounts.

```json
{
  "page": 1,
  "pageSize": 50,
  "totalRecords": 1002,
  "totalPages": 21,
  "totalAmount": 6132011.20,
  "summary": [
    {
      "statusId": 17,
      "statusRaw": "EN PROCESO",
      "status": "IN_PROCESS",
      "count": 5,
      "amount": 0.00
    },
    {
      "statusId": 30,
      "statusRaw": "Rechazado",
      "status": "REJECTED",
      "count": 997,
      "amount": 6132011.20
    }
  ],
  "payments": [
    {
      "paymentId": 34091,
      "folio": "PAY-0826-000039",
      "customerCode": "SLP2A101255",
      "customer": "JESUS ADIEL DOMINGO MONSIVAIS",
      "paymentDate": "2026-08-07T00:00:00",
      "amount": 6.00,
      "paymentFormId": 1,
      "paymentFormCode": "01",
      "paymentForm": "Efectivo",
      "statusId": 29,
      "statusRaw": "Valido",
      "status": "VALID",
      "saleId": 79032,
      "saleFolio": "2608-00022",
      "kingdee": { "FBillNo": null, "FDate": "2026-08-07T00:00:00" }
    }
  ]
}
```

:::warning `amount` is empty until the payment is validated
The ERP fills the amount when someone validates the payment, so `PENDING` and `IN_PROCESS` add up to `0.00` in `summary` even when they do have payments. That is the real data, not a bug in the sum — only `VALID` and `REJECTED` carry amounts.
:::

`summary` only lists the statuses actually present in the filtered set: asking for `status=REJECTED` returns a single entry, and a filter matching nothing returns `totalRecords: 0` with `summary` and `payments` empty.

## 9. Credit sales (English endpoint)

The sales that went on credit, each one with the payments applied against it, plus the metrics of the whole filtered set: how many credit sales there are and how long the customer takes to pay them.

:::info Language
This API is fully **in English** — routes, JSON field names, and status values — same as `7` and `8`.
:::

### How a credit sale is modelled

A credit sale is **not the `quotation`**. It is the document generated in Kingdee — `kingdee_sales_invoices` with `isCredit = 1` and not cancelled — which is the same definition the ERP itself uses in its `ordersCredits` view, and the only place where the balance and the settlement date of the sale live.

```text
kingdee_sales_invoices.quoteId -> quotation.id
```

The BambooERP sale — the one `7` publishes — is reached through `quoteId`, so every record carries **two folios for the same commercial operation**:

| Field | Description |
| --- | --- |
| `folio` | Folio of the sale in Kingdee (`kingdee_sales_invoices.bill_code`). Example: `XSCKD166673` |
| `saleFolio` | Folio of the same sale in BambooERP (`quotation.billCode`). Example: `2605-05331` |
| `invoiceCode` | Fiscal invoice folio, when the sale was invoiced. Example: `MEX79556` |

The state of the debt comes straight from the Kingdee document:

| Field | Description |
| --- | --- |
| `total` | Amount the sale was billed for (`bill_total_amount`). |
| `paid` | Already collected: `total - balance`. |
| `balance` | Still owed. |
| `settledAt` | Date the sale was fully paid (`conclusion_date`). `null` while it is owed. |

### Credit terms and due date

The days of credit come from the customer's credit line (`CreditLines.creditDays`) and the process of their credit request (`credits.processType`). `dueDate` and `daysRemaining` are computed **exactly as the ERP does it**, so the API and the credits screen never disagree:

| Customer process | Term |
| --- | --- |
| `Proceso CheckPlus` | `creditDays` flat from `billDate` |
| Everyone else | `creditDays + 3`, **not counting Sundays** |

### Status

The status is computed, not stored, and is published in English:

| `status` | ERP (`ordersCredits`) | Meaning |
| --- | --- | --- |
| `PAID` | `Pagada` | `balance = 0`: the sale is settled |
| `OVERDUE` | `Pago vencido` | Still owed and past its due date |
| `PENDING` | `Pendiente de pago` | Still owed, but within the term |

Every status is returned twice, same as in `7`: `statusRaw` is the name the ERP computes (in Spanish) and `status` is that value in English.

:::note A settled sale can still be overdue
`status: "PAID"` with `daysOverdue > 0` is not a contradiction: the sale was paid, but after its due date. That is the ERP's own semantics and it is preserved as is.
:::

### The abonos

The payments are the applications of a payment against the Kingdee document:

```text
PaymentApplications.SaleId    -> kingdee_sales_invoices.id   (StatusId = 1, isPOS = 0)
PaymentApplications.PaymentId -> Payments.Id
```

**One payment can be split across several sales**, so what is published per sale is the part applied to it, not the whole payment:

| Field | Type | Description |
| --- | --- | --- |
| `payments[].paymentId` | integer | Payment id (`Payments.Id`). |
| `payments[].folio` | string | Payment folio. Example: `PAY-0626-000900` |
| `payments[].amount` | decimal | Amount of the payment **applied to this sale** (`AmountApplied`). |
| `payments[].paymentAmount` | decimal | Amount of the whole payment, which may cover other sales too. |
| `payments[].paymentDate` | datetime | When the customer paid. |
| `payments[].appliedDate` | datetime | When the ERP applied the payment to this sale. |
| `payments[].daysFromSale` | integer | Days from `billDate` to `paymentDate`. Negative when the customer paid in advance. |
| `payments[].paymentFormCode` | string | SAT code of the payment form (`sat_FormaPago.vchCode`). Example: `03` |
| `payments[].paymentForm` | string | Payment form name. Example: `Transferencia electronica de fondos` |
| `payments[].bank` | string | Bank of the payment, when registered. |
| `payments[].reference` | string | Bank reference, when registered. |
| `payments[].paymentType` | string | `payment`, `credit` or `advance`. |
| `payments[].statusRaw` | string | Payment status as stored in BambooERP (in Spanish). |
| `payments[].status` | string | `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` or `UNKNOWN`. |

:::note The legacy tables are not read
`applyPaymentsCredits` and `paymentsCredits` are the old credit-payments pair. Their rows were migrated into `PaymentApplications`, which is what the ERP writes today, so the endpoint reads only the latter. Applications undone by the ERP (`StatusId <> 1`) are left out.
:::

### How long a customer takes to pay

There are **two ways to measure it and the endpoint publishes both**, because they do not give the same answer:

| Metric | Measured on | What it answers |
| --- | --- | --- |
| `daysToSettle` | `billDate` → `settledAt` | The ERP figure: when the sale was marked as settled. This is what the credits screen shows. |
| `daysToLastPayment` | `billDate` → `paymentDate` of the last payment | When **the customer** actually paid. |

The gap between them is the ERP's own lag in applying payments, not the customer's. That is also why every payment carries `paymentDate` and `appliedDate` as separate fields.

:::warning Reading the averages
- **`daysToSettle` on an unsettled sale counts up to today**, so it reads as "how long it has been open". To average only what was actually collected use `avgDaysToSettle`, which takes settled sales only; for what is still open, `avgDaysOutstanding`.
- **`weightedAvgDaysToSettle` weighs each sale by its amount**, so a large invoice paid late counts for more than a small one. That is the figure to read as DSO — the plain average treats a $500 sale the same as a $500,000 one.
:::

### 9.1 List credit sales

Paged list of credit sales, ordered from newest to oldest.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/credit-sales
```

```http
GET .../api/credit-sales?status=OVERDUE
GET .../api/credit-sales?status=OVERDUE,PENDING&includePayments=false
GET .../api/credit-sales?customerCode=AAA2A102159
GET .../api/credit-sales?startDate=2026-05-01&endDate=2026-05-31&status=PAID
GET .../api/credit-sales?minDaysToSettle=60
GET .../api/credit-sales?folio=XSCKD166
GET .../api/credit-sales?saleFolio=2605-05331
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | One or more statuses in English, comma separated. Example: `OVERDUE,PENDING` for everything still owed. |
| `startDate` | date | No | Lower bound of the **sale date** (`billDate`). Example: `2026-05-01` |
| `endDate` | date | No | Upper bound of the sale date. If sent without a time part, the whole day is included. |
| `customerCode` | string | No | Exact customer code (`customers.customer_code`). Example: `AAA2A102159` |
| `folio` | string | No | Partial match on the Kingdee folio. Example: `XSCKD166` |
| `saleFolio` | string | No | Folio of the sale in BambooERP (`quotation.billCode`). Exact match. Example: `2605-05331` |
| `branchCode` | string | No | Branch of the sale in Kingdee (`starnet_branches.code` through `kingdee_sales_invoices.branch_id`). Example: `801` |
| `sellerId` | integer | No | Salesperson of the sale (`quotation.usuarioId`). |
| `minDaysToSettle` | integer | No | Keeps the sales that took at least this many days. An unsettled sale counts the days it has been open. |
| `maxDaysToSettle` | integer | No | Same bound, upper end. |
| `includePayments` | boolean | No | Return the payments of every sale. Default `true`; `false` gives a lighter payload when only the metrics matter. |
| `includeCustomerSummary` | boolean | No | Return the `byCustomer` block. Default `true`; it costs one aggregation over the whole filtered set. |
| `page` | integer | No | Page number. Default `1`. |
| `pageSize` | integer | No | Page size. Default `50`, maximum `200`. |

:::note `branchCode` is not the same code as in `7.1`
Here it is the **top-level** Kingdee branch reached from the invoice — for example `801` — not the department-derived code `7.1` filters by (`801.10.02`). A credit sale is a Kingdee document, so it carries the Kingdee branch.
:::

:::note A wrong status is an error, not an empty page
A value outside the table returns `400` with the list of valid ones, so a typo cannot be read as "there are none":

```json
{ "message": "Unknown status: PAGADA. status must be one of: PAID, OVERDUE, PENDING." }
```
:::

:::note
All filters travel in the **query string**. This is a `GET`: filters sent as a JSON body are ignored, and the request comes back as if it had no filters at all.
:::

### Response

`summary` and `byCustomer` cover **everything the filter matched**, not just the current page.

```json
{
  "page": 1,
  "pageSize": 50,
  "totalRecords": 8957,
  "totalPages": 180,
  "summary": {
    "totalSales": 8957,
    "totalCustomers": 166,
    "totalAmount": 398789624.49,
    "paidAmount": 352466184.35,
    "outstandingBalance": 46323440.14,
    "paidCount": 7957,
    "overdueCount": 1000,
    "pendingCount": 0,
    "overdueBalance": 46323440.14,
    "avgDaysToSettle": 38.70,
    "weightedAvgDaysToSettle": 42.55,
    "maxDaysToSettle": 452,
    "avgDaysToFirstPayment": 33.54,
    "avgDaysToLastPayment": 35.85,
    "avgDaysOutstanding": 150.36,
    "paymentsCount": 10051,
    "paymentsTotal": 351504525.98
  },
  "byCustomer": [
    {
      "customerId": 1738652,
      "customerCode": "AAA2A102159",
      "customer": "WILLY JINCHAO WU LI",
      "creditLimit": 3000000.00,
      "creditUsed": 2811865.00,
      "creditDays": 30,
      "sales": 24,
      "totalAmount": 1802394.00,
      "paidAmount": 1802394.00,
      "outstandingBalance": 0.00,
      "paidCount": 24,
      "overdueCount": 0,
      "pendingCount": 0,
      "overdueBalance": 0.00,
      "avgDaysToSettle": 23.21,
      "weightedAvgDaysToSettle": 22.34,
      "maxDaysToSettle": 31,
      "avgDaysToLastPayment": 22.92,
      "avgDaysOutstanding": null
    }
  ],
  "sales": [
    {
      "invoiceId": 267078,
      "folio": "XSCKD166673",
      "saleFolio": "2605-05331",
      "saleId": 98698,
      "invoiceCode": null,
      "billDate": "2026-05-30T12:44:49.483",
      "customerId": 1738163,
      "customerCode": "MIC3A100158",
      "customer": "QUINTANA CASILLAS IVAN",
      "branchCode": "801",
      "branch": "Mexico",
      "warehouse": "Cedis Ceylan",
      "sellerId": 131,
      "seller": "Juan Osvaldo Perea Ceja",
      "total": 54400.00,
      "paid": 54400.00,
      "balance": 0.00,
      "creditDays": 30,
      "dueDate": "2026-07-07T00:00:00",
      "settledAt": "2026-06-11T16:05:32.33",
      "daysToSettle": 12,
      "isSettled": true,
      "daysRemaining": 21,
      "daysOverdue": 0,
      "status": "PAID",
      "statusRaw": "Pagada",
      "firstPaymentDate": "2026-06-04T00:00:00",
      "lastPaymentDate": "2026-06-04T00:00:00",
      "daysToFirstPayment": 5,
      "daysToLastPayment": 5,
      "paymentsCount": 1,
      "paymentsTotal": 54400.00,
      "payments": [
        {
          "paymentId": 44650,
          "folio": "PAY-0626-000900",
          "amount": 54400.00,
          "paymentAmount": 54400.00,
          "paymentDate": "2026-06-04T00:00:00",
          "appliedDate": "2026-06-11T16:05:32.357",
          "daysFromSale": 5,
          "paymentFormCode": "03",
          "paymentForm": "Transferencia electronica de fondos",
          "bank": "MIFEL",
          "reference": "9069923",
          "paymentType": "credit",
          "statusId": 29,
          "statusRaw": "Valido",
          "status": "VALID"
        }
      ]
    }
  ]
}
```

**Fields of `summary`:**

| Field | Type | Description |
| --- | --- | --- |
| `totalSales` | integer | Credit sales the filter matched. |
| `totalCustomers` | integer | Distinct customers behind those sales. |
| `totalAmount` | decimal | Sum of `total`: everything sold on credit. |
| `paidAmount` | decimal | Sum of `paid`: how much has been collected. |
| `outstandingBalance` | decimal | Sum of `balance`: how much is still owed. |
| `paidCount` | integer | Sales in `PAID`. |
| `overdueCount` | integer | Sales in `OVERDUE`. |
| `pendingCount` | integer | Sales in `PENDING`. |
| `overdueBalance` | decimal | Balance still owed by the overdue sales. |
| `avgDaysToSettle` | decimal | Average `daysToSettle` of the **settled** sales. `null` when none is settled yet. |
| `weightedAvgDaysToSettle` | decimal | Same average weighted by the amount of each sale — the DSO figure. |
| `maxDaysToSettle` | integer | Longest `daysToSettle` among the settled sales. |
| `avgDaysToFirstPayment` | decimal | Average days from the sale to its first payment. |
| `avgDaysToLastPayment` | decimal | Average days from the sale to its last payment. |
| `avgDaysOutstanding` | decimal | Average days the **unsettled** sales have been open. `null` when every matching sale is settled. |
| `paymentsCount` | integer | Payments applied to the matched sales. |
| `paymentsTotal` | decimal | What those payments add up to. |

`byCustomer[]` repeats the same figures per customer — plus `creditLimit`, `creditUsed` and `creditDays` from their credit line — ordered by outstanding balance, highest first.

:::note An empty result is still a valid answer
A filter matching nothing returns `totalRecords: 0` with `sales` and `byCustomer` empty and every average in `summary` as `null`. The endpoint reads `kingdee_sales_invoices`, `PaymentApplications`, `Payments`, `CreditLines` and `credits`; on an environment where `kingdee_sales_invoices` is empty it returns zero sales, which means there are no credit sales to report there — not that the endpoint failed.
:::

## 10. Customer account statement

The account statement of a customer: the same data the ERP shows on its customer screen — a summary with the balances of the account and the movements, each one with its charge, its payment and the running balance after it.

:::info Language
This endpoint mirrors the ERP screen, so the route and the JSON field names are in **Spanish** — unlike `7`, `8` and `9`, which are fully in English.
:::

### How the statement is built

The endpoint reads the same sources the ERP screen and its Excel export use, so the
figures never disagree with what the user sees in the ERP:

- **Movements:** the rows of `dbo.vw_customer_ledger` for the customer — cash and credit
  sales, all payments, refunds, POS sales, warranty balances in favor and coupon
  applications — with the running balance already accumulated in chronological order
  over the **whole** history of the customer. The `desde`/`hasta` and `buscar` filters
  only narrow what is shown: the balance of each row is the real balance of the account
  at that moment, not the accumulation of the filtered range.
- **Row filter:** exactly as the ERP screen and its Excel export, the statement omits
  `Pago (sobrante)` rows, zero rows (`cargo = 0` and `abono = 0`) and payments derived
  from another payment (`Payments.OriginPaymentId <> 0`).
- **Order:** most recent first (`fecha DESC, source_id DESC`), the same order as the ERP
  screen.

The ledger view tags each row with a `tipo`:

| Type | Charge / payment |
| --- | --- |
| `Venta` (cash) and `Credito` | Charge for the `bill_total_amount` of `kingdee_sales_invoices`. |
| `Venta POS` | Charge for the total of the POS sale (`KingDeeSalesPOS`). |
| `Pago` (account, advance or credit) | Payment for the amount of the payment (`Payments`). |
| `Devolucion` | Charge for the refunded amount (`PaymentRefunds`). |
| `Saldo a Favor. (Garantias)` / `Cupon. (Garantias)` | Payment for the balance in favor or the issued coupon. |
| `Aplicacion Nota Garantia` / `Aplicacion Nota Garantia SF` | Charge when a coupon or a balance in favor is applied. |

### Summary

The `resumen` block carries the same cards as the ERP screen, computed by the same
stored procedure (`dbo.spGetKpisCustomer`), over the whole history of the customer (not
the filtered range):

| Field | Where it comes from |
| --- | --- |
| `totalCompras` | Total billed to the customer (`kpi_total`). |
| `saldoAFavor` | Available balance in favor: unapplied warranty balances, leftovers of already invoiced orders, unapplied advances and valid coupons (`kpi_favor`). |
| `creditoUsado` | Credit used according to `vw_credits` (`kpi_credito_usado`). Zero when the customer has no credit line. |
| `creditoDisponible` | Credit line minus credit used (`kpi_credito_dispo`). |
| `lineaCredito` | Authorized credit line (`kpi_credito_linea`). |
| `saldoActual` | Running balance of the account (`kpi_saldo_act`): positive when the customer owes, negative when the payments exceed what was billed. |

### 10.1 Get the account statement of a customer

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/estado-cuenta/{customerCode}
```

```http
GET .../api/estado-cuenta/CUST0017
GET .../api/estado-cuenta/CUST0017?desde=2026-05-01&hasta=2026-05-31
GET .../api/estado-cuenta/CUST0017?buscar=XSCKD16&pagina=1&tamanoPagina=10
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `customerCode` | string | Yes | Customer code in the path (`customers.customer_code`). Example: `CUST0017` |
| `desde` | date | No | Lower bound over the movement date. Example: `2026-05-01` |
| `hasta` | date | No | Upper bound over the movement date. If sent without a time part, the whole day is included. |
| `buscar` | string | No | Partial match on the document, the concept, the type or the status. |
| `pagina` | integer | No | Page number. Default `1`. |
| `tamanoPagina` | integer | No | Page size. Default `50`, maximum `200`. |

:::note A wrong customer is a 404
A `customerCode` that does not exist in `customers` returns `404` with `{ "message": "El cliente {customerCode} no existe." }`.
:::

### Response

```json
{
  "codigoCliente": "CUST0017",
  "cliente": "ITBS S.A. DE C.V.",
  "resumen": {
    "totalCompras": 54400.00,
    "saldoAFavor": 0.00,
    "creditoUsado": 2811865.00,
    "creditoDisponible": 188135.00,
    "lineaCredito": 3000000.00,
    "saldoActual": 0.00
  },
  "pagina": 1,
  "tamanoPagina": 50,
  "totalRegistros": 2,
  "totalPaginas": 1,
  "movimientos": [
    {
      "fecha": "2026-05-30T12:44:49.483",
      "tipo": "Credito",
      "concepto": "Credito",
      "documento": "XSCKD166673",
      "cargo": 54400.00,
      "abono": 0.00,
      "saldo": 54400.00,
      "estatus": "FINALIZADO"
    },
    {
      "fecha": "2026-06-04T10:12:00",
      "tipo": "Pago",
      "concepto": "Pago Cuenta.",
      "documento": "PAY-0626-000900",
      "cargo": 0.00,
      "abono": 54400.00,
      "saldo": 0.00,
      "estatus": "Aplicado"
    }
  ]
}
```

**Fields of `movimientos[]`:**

| Field | Type | Description |
| --- | --- | --- |
| `fecha` | datetime? | Date of the movement; `null` on movements without a date (e.g. applied balances in favor). |
| `tipo` | string | Type of the ledger view: `Venta`, `Credito`, `Pago`, `Venta POS`, `Devolucion`, `Saldo a Favor. (Garantias)`, `Cupon. (Garantias)`, `Aplicacion Nota Garantia` or `Aplicacion Nota Garantia SF`. |
| `concepto` | string | Concept of the movement (e.g. `Pago Anticipo.`, `Pago Cuenta.`, `Credito`). |
| `documento` | string | Folio of the document: `bill_code`, payment folio, POS ticket or coupon. |
| `cargo` | decimal | Amount that charges balance. Zero on payments. |
| `abono` | decimal | Amount that pays balance. Zero on charges. |
| `saldo` | decimal | Balance of the account after this movement, in chronological order. |
| `estatus` | string | Status of the movement as the ledger view computes it. |
| `pago` | object? | Detail of the payment (see below). Only on `Pago` movements; `null` on the rest. |
| `recibosKingdee` | array | Receipts (收款单) the ERP sent to Kingdee for this movement (see below). Empty when none was sent. |

`totalRegistros` and `totalPaginas` count the movements that match the filters, not just
the current page.

### Payment and receipt detail

Every movement of the page carries two extra blocks. They are filled only for the movements
of the requested page, not for the whole history.

- **`pago`** — on `Pago` movements: the same data the ERP shows on its *Información del
  Pago* screen (bank, account number, CLABE, payment method, reference, quotation, who
  uploaded and validated it), plus the leftovers the payment generated and the sales the
  money was applied to.
- **`recibosKingdee`** — the receipts (收款单, `CreateARReceiveBill`) exactly as the ERP sent
  them, read from the send queue: header, status of the send, the `SKD...` folio Kingdee
  returned and every line (`carts[]`).
  - On a **sale** (`Venta`, `Credito`, `Venta POS`): the receipts tied to the sale folio
    (`verify_no`), with all their lines.
  - On a **payment**: the receipts where that payment traveled, with **only the lines of
    that payment**. A receipt usually carries several payments, so `total` is the sum of
    the lines returned, not the total of the receipt.

:::caution Leftovers travel under their own folio
When a payment is larger than the sale, the ERP creates a *leftover* payment
(`Payments.OriginPaymentId`) with the remainder, and that leftover is what gets applied to the
next sale. Its lines in Kingdee carry the **leftover folio** in `memo`, not the folio of the
original payment. The statement does not list leftovers as movements, so they come inside
`pago.sobrantes`, and `recibosKingdee` of the original payment already includes the lines of
all its leftovers.
:::

:::note Receipts sent before the queue kept the document
The oldest receipts (before the queue started saving what it sent) come with
`tieneDetalle: false`: only the `SKD` folio, the sale, the status and the dates are known, and
the header fields and `renglones` come empty.
:::

**Example** — a `Pago` movement of 90,000 whose leftover was applied to another sale:

```json
{
  "fecha": "2026-09-21T11:06:46.777",
  "tipo": "Pago",
  "concepto": "Pago Cuenta.",
  "documento": "PAY-0926-004439",
  "cargo": 0.00,
  "abono": 90000.00,
  "saldo": 82427.50,
  "estatus": "Aplicado",
  "pago": {
    "id": 66299,
    "folio": "PAY-0926-004439",
    "monto": 90000.00,
    "fechaPago": "2026-09-19T00:00:00",
    "fechaRegistro": "2026-09-21T11:06:46.777",
    "fechaRevision": "2026-09-21T11:11:55.877",
    "fechaCancelacion": null,
    "tipoPago": "payment",
    "formaPagoCodigo": "01",
    "formaPago": "Deposito en efectivo",
    "formaPagoCodigoKingdee": "JSFS04_SYS",
    "banco": "BBVA",
    "numeroCuenta": "0113216772",
    "clabe": "012320001132167724",
    "cuenta": "MASSIVE HOME SA DE CV",
    "referencia": "000054632",
    "estatus": "Valido",
    "departamento": "Rutas",
    "cotizacion": "2609-02728",
    "cotizacionTotal": 168018.00,
    "subidoPor": "Seller Name",
    "validadoPor": "Finance Name",
    "rechazadoPor": null,
    "ultimaActualizacionPor": "Finance Name",
    "comentarios": "2609-02728 BBVA $90,000.00 (19-09-26)",
    "observaciones": "CONFIRMADO",
    "sobrantes": [
      {
        "id": 66619,
        "folio": "PAY-0926-004759",
        "monto": 45556.00,
        "fechaRegistro": "2026-09-22T10:46:58.063",
        "pagoOrigen": "PAY-0926-004439"
      }
    ],
    "aplicaciones": [
      {
        "folioPago": "PAY-0926-004439",
        "cotizacion": "2609-02728",
        "venta": "XSCKD218937",
        "esPos": false,
        "monto": 38924.00,
        "fecha": "2026-09-22T10:41:53.18"
      },
      {
        "folioPago": "PAY-0926-004759",
        "cotizacion": "2609-02944",
        "venta": "XSCKD218942",
        "esPos": false,
        "monto": 13800.00,
        "fecha": "2026-09-22T10:50:24.383"
      }
    ]
  },
  "recibosKingdee": [
    {
      "folio": "SKD00166573",
      "origen": "Venta",
      "estatusEnvio": "Enviado",
      "error": null,
      "intentos": 1,
      "fechaRegistro": "2026-09-22T10:43:31.453",
      "fechaEnvio": "2026-09-22T10:43:33.203",
      "venta": "XSCKD218937",
      "tieneDetalle": true,
      "fechaDocumento": "2026-09-21",
      "fechaValor": "2026-09-21",
      "organizacion": "801",
      "sucursal": "801.01.01",
      "departamento": "801010102",
      "moneda": "PRE008",
      "codigoCliente": "CUST0017",
      "socio": "CUST0017",
      "nombreSocio": "CUSTOMER NAME",
      "comentario": "PAY-0926-004437, PAY-0926-004438, PAY-0926-004439",
      "total": 38924.00,
      "renglones": [
        {
          "folioPago": "PAY-0926-004439",
          "formaLiquidacion": "JSFS04_SYS",
          "cuentaBancaria": "012320001132167724",
          "cuentaEfectivo": null,
          "cuentaInterna": "REGIONES",
          "monto": 38924.00,
          "comision": 0.00,
          "diferencia": 0.00,
          "referencia": "000054632"
        }
      ]
    }
  ]
}
```

**Fields of `pago`:**

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Id of the payment (`Payments.Id`). |
| `folio` | string | Folio of the payment (`PAY-MMYY-NNNNNN`). |
| `monto` | decimal | Amount of the payment. |
| `fechaPago` | datetime? | Date of the deposit or transfer, as stated in the voucher. |
| `fechaRegistro` | datetime? | When the payment was uploaded to the ERP. |
| `fechaRevision` | datetime? | When finance reviewed it. `null` if not reviewed yet. |
| `fechaCancelacion` | datetime? | When it was cancelled. |
| `tipoPago` | string? | Payment type of the ERP (`Payments.PaymentType`). |
| `formaPagoCodigo` | string? | SAT code of the payment method. Example: `01` |
| `formaPago` | string? | Payment method. Example: `Deposito en efectivo` |
| `formaPagoCodigoKingdee` | string? | Code of the payment method in the Kingdee receipt (`SettleType_code`) according to **today's** catalog. What was actually sent is in `recibosKingdee[].renglones[].formaLiquidacion`. |
| `banco` | string? | Bank. |
| `numeroCuenta` | string? | Account number of the bank. |
| `clabe` | string? | CLABE of the bank. |
| `cuenta` | string? | Company that receives the money. Example: `MASSIVE HOME SA DE CV` |
| `referencia` | string? | Bank reference. |
| `estatus` | string? | Status of the payment in the ERP. Example: `Valido` |
| `departamento` | string? | Department of the payment. |
| `cotizacion` | string? | Folio of the quotation the payment was uploaded to. Example: `2609-02728` |
| `cotizacionTotal` | decimal? | Total of that quotation. |
| `subidoPor` / `validadoPor` / `rechazadoPor` / `ultimaActualizacionPor` | string? | Users who uploaded, validated, declined and last updated the payment. |
| `comentarios` / `observaciones` | string? | Free text captured on the payment. |
| `sobrantes[]` | array | Leftover payments born from this one, at every level of the chain: `id`, `folio`, `monto`, `fechaRegistro` and `pagoOrigen` (folio of the payment it was born from). |
| `aplicaciones[]` | array | Sales the money was applied to, from this payment and its leftovers: `folioPago` (the payment or leftover applied), `cotizacion`, `venta` (`XSCKD...` or POS ticket; `null` if the sale is not in Kingdee yet), `esPos`, `monto` and `fecha`. |

**Fields of `recibosKingdee[]`:**

| Field | Type | Description |
| --- | --- | --- |
| `folio` | string? | Folio of the receipt in Kingdee (`SKD...`). `null` if Kingdee did not create it. |
| `origen` | string | `Venta` (payment of a quotation), `Venta POS` (payments linked to a counter ticket) or `Credito` (payment of a credit sale). |
| `estatusEnvio` | string | `Pendiente`, `Procesando`, `Enviado`, `Fallido`, `Inconsistente` or `Omitido` (the sale had no payments to send). |
| `error` | string? | Last rejection message from Kingdee, if any. |
| `intentos` | integer | Send attempts. |
| `fechaRegistro` | datetime? | When the receipt entered the queue. |
| `fechaEnvio` | datetime? | When Kingdee accepted it. `null` unless `estatusEnvio` is `Enviado`. |
| `venta` | string? | Sale the receipt is tied to (`verify_no`). |
| `tieneDetalle` | boolean | `false` on receipts sent before the queue saved the document; the fields below come empty. |
| `fechaDocumento` | string? | `bill_date`. |
| `fechaValor` | string? | `value_date`. |
| `organizacion` | string? | `branch_code`. Example: `801` |
| `sucursal` | string? | `settle_branch_code`. Example: `801.01.01` |
| `departamento` | string? | `dept_code`. |
| `moneda` | string? | `currency_code`. |
| `codigoCliente` | string? | `customer_code`: the customer, or the branch on store sales. |
| `socio` | string? | `member_card_no`: the customer code of the ERP. |
| `nombreSocio` | string? | `member_name`. |
| `comentario` | string? | `remark`: folios of the payments of the receipt. |
| `total` | decimal | Sum of the lines returned. |
| `renglones[]` | array | Lines (`carts[]`) of the receipt, see below. |

**Fields of `recibosKingdee[].renglones[]`:**

| Field | Kingdee field | Description |
| --- | --- | --- |
| `folioPago` | `memo` | Folio of the payment applied (or of its leftover). |
| `formaLiquidacion` | `SettleType_code` | Settlement type. Example: `JSFS04_SYS` |
| `cuentaBancaria` | `receive_bank_account` | CLABE, or the fixed account of the branch. Empty on cash. |
| `cuentaEfectivo` | `receive_cash_account` | Cash account of the department. Empty when there is a bank. |
| `cuentaInterna` | `inner_account_no` | Internal account of the department. |
| `monto` | `Amount` | Amount of the line. |
| `comision` | `handling_charge_fee` | Handling fee. |
| `diferencia` | `over_under_amount` | Over/under amount. |
| `referencia` | `reference` | Bank reference of the payment. |

## 11. Customers (English endpoint)

The basic data of a customer — contact, company, category, branch and tax data — together with the addresses registered for it.

:::info Language
This API is fully in **English** — routes and field names — like `7`, `8` and `9`.
:::

### The two keys of a customer

The `customers` table carries two different keys, and the response exposes both:

| Field | Column | What it is for |
| --- | --- | --- |
| `id` | `customers.id` | Primary key of the customer row. The addresses (`customer_addresses.customer_id`) point at this one. |
| `customerId` | `customers.customer_id` | The id the rest of the ERP joins on: sales, payments and the account statement. `null` on customers that never got one. |

:::caution The addresses do not hang off `customerId`
Despite the name of the column, `customer_addresses.customer_id` points at `customers.id`, not at `customers.customer_id`. Use `id` to relate an address to its customer, and `customerCode` or `customerId` to relate the customer to the rest of the APIs.
:::

### Status and category

| Field | Where it comes from |
| --- | --- |
| `statusId` / `status` | `customers.statusId` → `catEstatus`. Values in use: `1` (`ACTIVO`), `2` (`ELIMINADO`), `8` (`CANCELADO`). |
| `categoryCode` / `category` | `customers.customer_categoryId` stores the **code** of `Customer_categories` (`C3`, `C5`, `C9`, …), not its id. Example: `C5` → `MIEMBRO`. |
| `branchId` / `branch` | Branch of the customer, as stored on the customer row. |

### 11.1 List customers

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/customers
```

```http
GET .../api/customers?search=Martinez&onlyActive=true
GET .../api/customers?categoryCode=C9&page=1&pageSize=20
GET .../api/customers?city=Monterrey&includeAddresses=false
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | No | Partial match on the customer code, name, company name, e-mail, phone (`phone` or `phoneAlt`) or tax id (RFC). |
| `customerCode` | string | No | Exact customer code. It is unique in the catalog. |
| `statusId` | integer | No | Status of the customer: `1` (ACTIVO), `2` (ELIMINADO) or `8` (CANCELADO). |
| `onlyActive` | boolean | No | Shortcut for `statusId=1`. Ignored when `statusId` is sent. |
| `categoryCode` | string | No | Category code. Example: `C5` |
| `branchId` | integer | No | Branch of the customer. |
| `city` | string | No | Partial match on the city of the customer. |
| `state` | string | No | Partial match on the state of the customer. |
| `startDate` | date | No | Customers registered on or after this day (`createdAt`). |
| `endDate` | date | No | Customers registered on or before this day. If sent without a time part, the whole day is included. |
| `includeAddresses` | boolean | No | Bring the addresses of every customer in the page. Default `true`; send `false` to skip them. |
| `page` | integer | No | Page number. Default `1`. |
| `pageSize` | integer | No | Page size. Default `50`, maximum `200`. |

Customers are ordered by name.

### Response

```json
{
  "page": 1,
  "pageSize": 50,
  "totalRecords": 18,
  "totalPages": 1,
  "customers": [
    {
      "id": 1024,
      "customerId": 500123,
      "customerCode": "CUST0042",
      "name": "Laura Martinez Rios",
      "statusId": 1,
      "status": "ACTIVO",
      "phone": "8112345678",
      "phoneAlt": null,
      "email": "cliente@ejemplo.com",
      "address": "Av. Constitucion 100",
      "country": "Mexico",
      "state": "Nuevo León",
      "city": "Monterrey",
      "birthDate": "1990-01-01T00:00:00",
      "gender": "F",
      "companyName": null,
      "companyType": null,
      "companySize": null,
      "categoryCode": "C5",
      "category": "MIEMBRO",
      "branchId": 100,
      "branch": "Sucursal Monterrey",
      "assignedUserId": null,
      "createdAt": "2026-06-16T13:40:19.583",
      "updatedAt": "2026-06-16T13:40:19.583",
      "tax": {
        "invoiceRequired": true,
        "taxId": "XAXX010101000",
        "name": "LAURA MARTINEZ RIOS",
        "email": "facturas@ejemplo.com",
        "address": "Av. Constitucion 100",
        "zipCode": "64000",
        "regimeCode": "612",
        "useCode": "G03",
        "personType": "Fisica"
      },
      "addresses": [
        {
          "id": 2048,
          "addressType": "Punto de Venta",
          "street": "Av. Constitucion 100",
          "neighborhood": "Centro",
          "postalCode": "64000",
          "city": "Monterrey",
          "state": "Nuevo León",
          "country": "Mexico",
          "createdAt": "2026-06-16T13:40:19.583",
          "updatedAt": null
        }
      ]
    }
  ]
}
```

**Fields of `customers[]`:**

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Primary key of the customer row (`customers.id`). |
| `customerId` | integer? | Customer id used by the rest of the ERP (`customers.customer_id`). |
| `customerCode` | string | Customer code. |
| `name` | string | Name of the customer. |
| `statusId` / `status` | integer / string | Status of the customer and its name. |
| `phone` / `phoneAlt` | string | Main and alternate phone. |
| `email` | string | E-mail of the customer. |
| `address` | string | Free-text address kept on the customer row itself. It is independent of `addresses[]`. |
| `country` / `state` / `city` | string | Location of the customer. |
| `birthDate` / `gender` | date? / string | Personal data, when captured. |
| `companyName` / `companyType` / `companySize` | string | Company data, when the customer is a company. |
| `categoryCode` / `category` | string | Category code and name. |
| `branchId` / `branch` | integer? / string | Branch of the customer. |
| `assignedUserId` | integer? | Seller the customer is assigned to. |
| `createdAt` / `updatedAt` | datetime | Registration and last update of the customer. |
| `tax` | object | Tax data used to invoice the customer (see below). |
| `addresses` | array | Addresses of the customer (see below). Empty when it has none or when `includeAddresses=false`. |

**Fields of `tax`:**

| Field | Type | Description |
| --- | --- | --- |
| `invoiceRequired` | boolean? | Whether the customer asks for an invoice. |
| `taxId` | string | RFC of the customer. |
| `name` | string | Legal name for invoicing. |
| `email` | string | E-mail where the invoices are sent. |
| `address` | string | Tax address. |
| `zipCode` | string | Tax postal code. |
| `regimeCode` | string | SAT tax regime code. Example: `612` |
| `useCode` | string | SAT CFDI use code. Example: `G03` |
| `personType` | string | Whether the customer is a person or a company. |

**Fields of `addresses[]`:**

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Id of the address. |
| `addressType` | string | Kind of address: `Punto de Venta`, `Envío a domicilio`, `Facturación` or `POS`. |
| `street` | string | Street and number. |
| `neighborhood` | string | Neighborhood (colonia). May be `null`. |
| `postalCode` | string | Postal code. |
| `city` / `state` / `country` | string | Location of the address. |
| `createdAt` / `updatedAt` | datetime? | Registration and last update of the address. |

:::note Compare `addressType` leniently
`addressType` is returned exactly as stored in the ERP. A handful of old rows carry double-encoded accents (for example a broken variant of `Envío a domicilio`), so do not rely on the exact accents when matching on this field.
:::

`totalRecords` and `totalPages` count the customers that match the filters, not just the current page.

### 11.2 Get a customer

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/customers/{customerCode}
```

```http
GET .../api/customers/CUST0042
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `customerCode` | string | Yes | Customer code in the path (`customers.customer_code`). Example: `CUST0042` |

Returns a single customer with the same shape as an item of `customers[]` in `11.1` — without the paging envelope — and always with its addresses.

:::note A wrong customer is a 404
A `customerCode` that does not exist in `customers` returns `404` with `{ "message": "El cliente {customerCode} no existe." }`.
:::

## 12. Shipping (English endpoint)

Carriers, product weight and volume, and the **shipping quote with the same rules BambooERP charges with**. Read only: nothing is saved.

### 12.1 List carriers

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/shipping/carriers?postalCode={postalCode}&onlyActive=true
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `postalCode` | string | No | With it, each carrier says whether it delivers there (`covered`). |
| `onlyActive` | boolean | No | `false` also lists inactive carriers. Default `true`. |

Returns the carriers (paqueterias) with their box capacity and price per box, the freight carriers (fleteras) and the fixed amounts of the pricing rules.

### 12.2 Product weight and volume

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/shipping/products?codes=04645,003553&departmentCode=801010307
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `codes` | string | Yes | Product codes, comma separated, up to 500. Keep the leading zeros. |
| `departmentCode` | string | No | Department of the sale (`departments.code`). Picks that branch's product data. |

Weight and volume in `starnet_products` are **per box**, and `alias_name` holds the pieces per box. Per piece = box value / pieces per box.

### 12.3 Quote a shipment

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/shipping/quote
```

```json
{
  "carrierId": 3,
  "postalCode": "77500",
  "departmentCode": "801010307",
  "productsTotal": 6240,
  "items": [{ "code": "04645", "quantity": 24, "warehouseId": 1540415 }]
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `carrierId` | int | One of three | Carrier `id` from `12.1`. |
| `freightCarrierCode` | string | One of three | Freight carrier `code` from `12.1`. |
| `pickup` | boolean | One of three | `true` when the customer picks the order up. Cost 0. |
| `postalCode` | string | With a carrier | Destination postal code (5 digits). |
| `departmentCode` | string | No | Department of the sale. |
| `productsTotal` | decimal | Conditional | Value of the products. Required for freight carriers, local delivery and insurance. |
| `includeInsurance` | boolean | No | Add insurance (1% of the products). Default `true`. |
| `items[].code` | string | Yes | Product code. |
| `items[].quantity` | decimal | Yes | Pieces. |
| `items[].warehouseId` | int | No | Warehouse it ships from. Boxes are counted per warehouse. |

**Rules**

| Mode | Cost |
| --- | --- |
| Carrier | Per warehouse: weight and volume of its products divided by the carrier's box capacity. Boxes = the larger of both ratios, +1 if 30% or more is left over, minimum 1. Cost = boxes × price per box. |
| Local delivery (`LB00365`) | Free from 15,000 in products; otherwise 500 split among the warehouses. No insurance. |
| Freight carrier | 500 if the products add up to less than 15,000; otherwise free. |
| Pickup | 0 |
| Insurance | 1% of the products, carriers only. SENDEX, PAQUETEEXPRESS and ENVIA always carry it. |

### Response

```json
{
  "mode": "CARRIER",
  "carrier": { "id": 3, "name": "PAQUETEEXPRESS", "productCode": "LB00380", "boxMaxWeightKg": 42.0, "boxMaxVolumeM3": 0.22, "pricePerBox": 430.0, "active": true, "mandatoryInsurance": true, "covered": true },
  "postalCode": "77500",
  "covered": true,
  "productsTotal": 6240,
  "shippingCost": 2580.0,
  "insurance": 62.4,
  "total": 2642.4,
  "warehouses": [{ "warehouseId": 1540415, "weightKg": 112.32, "volumeM3": 1.335204, "boxes": 6, "pricePerBox": 430.0, "cost": 2580.0 }],
  "productsWithoutWeight": [],
  "productsNotFound": [],
  "notes": ["Boxes per warehouse: ...", "PAQUETEEXPRESS always carries insurance."]
}
```

:::note FedEx
When the FedEx live quote is turned on in the ERP, the ERP charges the live FedEx rate. This API always uses the box rule.
:::

Request errors return `400` with `{ "message": "..." }`.

## 13. Sellers (English endpoint)

Sellers and the customers assigned to them (`customers.assigned_user_id` → `catUsers`). The assignment is maintained in the ERP; this API only reads it.

### 13.1 List sellers

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sellers?search={search}&onlyActive=true&page=1&pageSize=100
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | No | Name or seller code. |
| `onlyActive` | boolean | No | Only active users. |
| `page` / `pageSize` | int | No | Paging. `pageSize` up to 500. |

Only users with at least one customer assigned are listed. Each one returns `sellerId`, `name`, `sellerCode` (`catUsers.code_seller`), `email`, `active`, `roleId`, `customersCount` and `activeCustomersCount`.

### 13.2 Customers by seller

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sellers/customers?sellerId=413&onlyActiveCustomers=true&page=1&pageSize=200
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `sellerId` | int | No | Seller (`catUsers.idUsuario`). |
| `sellerCode` | string | No | Seller code. |
| `search` | string | No | Customer code, name or company. |
| `onlyActiveCustomers` | boolean | No | Only active customers. |
| `page` / `pageSize` | int | No | Paging. `pageSize` up to 1000. |

Without filters it returns the whole assignment, to sync it page by page. Each row carries the seller and the customer (`customerCode`, `customerName`, `companyName`, `customerStatus`, `branch`, `phone`, `email`, `city`, `state`).

## 14. Advance purchase: pre-orders fulfilled at a CEDIS

:::note Online Store orders
The Online Store sends its orders, including branch orders picked up at a CEDIS, through the **pre-orders of section 6** (`POST /api/PreOrdenes` with `branchCode` and `pickupWarehouseCode`). This section is for the ERP-MX advance purchase module.
:::

These are the pre-orders of the **Compra Anticipada** (advance purchase) module of ERP-MX (`PreorderPurchases`). **They are not the pre-orders of section 6**, which are quotation requests. ERP-MX creates them, assigns them, fulfills them, validates them and sends them to Kingdee (`CMK_LS_OrderBill`).

This API creates the ones that a **branch sells but a CEDIS fulfills**, because the customer picks the goods up at the CEDIS. From then on the ERP handles them like any other pre-order, except that:

- They show up on the **CEDIS** assignment, picking and validation boards, with a *Surte: Cedis X* badge.
- Picking shows the stock and locations of the CEDIS warehouse.
- Each line can ship from its own warehouse (`items[].warehouseCode`), even the same product from several warehouses. The picker sees which warehouse each line ships from.
- If the pre-order has an `orderNo`, the Online Store gets a callback on every status change (`14.5`).
- In Kingdee, the sales organization (`FSalOrgId`), store (`FBranchId`) and POS (`FPOS`) belong to the selling branch. The inventory organization (`FStockOrgId`, org `801`) and the warehouse (`FStockId`) belong to the CEDIS.

```text
GET  /compra-anticipada/cedis
POST /compra-anticipada/preordenes
GET  /compra-anticipada/preordenes
GET  /compra-anticipada/preordenes/{orderId}
```

### 14.1 List CEDIS

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/cedis
```

The valid values of `cedisCode`: warehouses with category `CEDIS` that are not locked.

```json
[
  { "warehouseId": 1540418, "code": "80105", "name": "Cedis Vallejo", "salesEnabled": true },
  { "warehouseId": 4100081, "code": "80117", "name": "Almacen Peru", "salesEnabled": true }
]
```

### 14.2 Create a pre-order fulfilled at a CEDIS

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/preordenes
```

```json
{
  "branchCode": "801010308",
  "cedisCode": "80105",
  "sellerId": 426,
  "terminalCode": "100803",
  "customerCode": "C000123",
  "orderNo": "TO-2026-000123",
  "notes": "Picks up on Thursday",
  "status": "Creada",
  "items": [
    { "materialNumber": "000095", "qty": 3 },
    { "materialNumber": "000099", "qty": 1, "warehouseCode": "80107" },
    { "materialNumber": "000095", "qty": 5, "warehouseCode": "80103" }
  ],
  "couponDiscount": 50,
  "coupons": [
    { "code": "vchr2026111000000001", "faceValue": 50, "minTotal": 100, "validFrom": "2026-11-01", "validUntil": "2026-11-30", "scopeCount": 0 }
  ],
  "shippingAddress": {
    "recipient": "Juan Perez",
    "phone": "5512345678",
    "postalCode": "06000",
    "street": "Peru 10",
    "neighborhood": "Centro",
    "city": "CDMX",
    "state": "CDMX"
  }
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `branchCode` | string | Yes | Selling branch (`departments.code`). It sets the folio (`{prefix}-{year}-{######}`) and the price catalog. |
| `cedisCode` | string | Yes | CEDIS that fulfills the order (`code` from `14.1`). |
| `sellerId` | int | Yes | Seller the sale is attributed to (`catUsers.idUsuario`, active). |
| `createdBy` | int | No | User who captures it. Defaults to `sellerId`. |
| `terminalCode` | string | Yes | Active POS terminal of the branch (`PosTerminals.PosCode`). Kingdee uses it as `FPOS` so the POS can pull the order. |
| `customerCode` | string | No | Customer (`customers.customer_code`). It sets the price list. |
| `orderNo` | string | No | Order number in the Online Store (max 50). The same `orderNo` is accepted only once, even if the previous pre-order was cancelled. Only pre-orders that have it receive the status callbacks (`14.5`). |
| `notes` | string | No | Max 400 chars. |
| `status` | string | No | `Creada` (default) sends it to the CEDIS assignment board. `Borrador` saves it as a draft. |
| `items[].materialNumber` | string | Yes | Product code. It must exist in the branch catalog. The same product can come in several lines if each one ships from a different warehouse (`warehouseCode`); repeated in the same warehouse is rejected (a line without `warehouseCode` counts as `cedisCode`). |
| `items[].qty` | decimal | Yes | Pieces. Greater than 0. |
| `items[].warehouseCode` | string | No | Warehouse this SKU ships from (`starnet_warehouses.code`). Defaults to `cedisCode`. Each line goes to Kingdee with its own `FStockId` and the organization of that warehouse, and every warehouse with lines sees the order on its board. |
| `orderDate` | date | No | Order date in the source system. Coupon validity is checked against it; defaults to the day it arrives. |
| `couponDiscount` | decimal | Conditional | Total coupon discount. Required with `coupons`; it must be the sum of `coupons[].faceValue`. |
| `coupons` | array | No | Coupons of the order. Same fields and rules as the Online Store pre-orders (section 6): max 2 (one general and one for designated products), validity, minimum purchase, and a code can't be in another active pre-order. |
| `shippingAddress` | object | No | Customer delivery address. Same fields as the Online Store pre-orders (`recipient` required, `phone`, `postalCode`, `street`, `neighborhood`, `city`, `state`, `references`, `businessName`, `taxId`). |

The **price is not sent**. The API calculates it with the ERP rule (`fn_PreorderPrecioCliente`): the customer's price list, the current promotion and the box price depending on the quantity. If a product comes from several warehouses, the price is calculated with the product's **total quantity** in the order: all its lines get the same price they would have in a single line.

**One pre-order per order**: if the order ships from several warehouses, send one pre-order with `warehouseCode` per line, not one pre-order per warehouse. Real example: SKU `002261` with 563 pieces from `80105`, 102 from `101301` and 818 from `80103` are three lines of the same pre-order.

The customer pays the items total minus `couponDiscount` (`amountToPay` in the response).

:::caution Coupons in Kingdee are pending
The order is created in Bamboo, so the POS can't apply the coupon: Bamboo has to create, publish and redeem it in Kingdee. How the coupon is reflected in the `CMK_LS_OrderBill` is still being defined. Until then, a pre-order with active coupons is **not sent to Kingdee** when it is validated (so the POS doesn't charge the full price); the coupons are stored with `status: PENDIENTE`.
:::

The order, its warehouses, coupons and address are saved in a single transaction. The response is `201` with the same body as `14.4`.

Possible errors return `400` with `{ "message": "..." }` (in Spanish):

```json
{ "message": "branchCode '801019999' no existe o no está ligada a una sucursal." }
{ "message": "cedisCode '100201' no es un almacén CEDIS. Consulta GET /api/compra-anticipada/cedis." }
{ "message": "terminalCode '3000' no es una terminal activa de Sucursal Ramon Corona." }
{ "message": "Materiales que no existen en el catálogo de Sucursal Ramon Corona: ABC-1." }
{ "message": "Materiales sin precio para este cliente: 000092." }
{ "message": "Almacenes que no existen en el catálogo: 99999." }
{ "message": "Materiales repetidos: 002261 en el almacén 80105. Suma la cantidad en un solo renglón por almacén." }
{ "message": "El pedido 'TO-2026-000123' ya se recibió en la pre-orden 1I-2026-000021." }
{ "message": "couponDiscount (50.00) no cuadra con la suma de coupons.faceValue (100.00)." }
{ "message": "El cupón 'vchr2026111000000001' ya está en otra pre-orden que no se ha cancelado." }
```

### 14.3 List pre-orders

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/preordenes?fulfillmentType=CEDIS&warehouseCode=80105&status=Creada&page=1&pageSize=50
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | `Borrador`, `Creada`, `Asignada`, `Modificada`, `Surtida`, `Agotado`, `Validada` or `Cancelada`. |
| `fulfillmentType` | string | No | `TIENDA` (fulfilled at the branch) or `CEDIS`. |
| `warehouseCode` | string | No | Warehouse that fulfills the order. |
| `branchCode` | string | No | Selling branch (`departments.code`). |
| `orderNo` | string | No | Online Store order number the pre-order was created with. |
| `page` / `pageSize` | int | No | Paging. `pageSize` up to 500, default 50. |

Lists every advance-purchase pre-order, the ones created in ERP-MX included. Each row returns `orderId`, `folio`, `orderNo`, `status`, `fulfillmentType`, the branch, the warehouse, `customerName`, `sellerName`, `totalAmount`, `items` (number of lines), `k3Status`, `k3OrderNumber` and `createdAt`, inside the paging envelope (`page`, `pageSize`, `totalRecords`, `totalPages`, `preordenes`).

### 14.4 Get a pre-order

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/preordenes/{orderId}
```

```json
{
  "orderId": 69,
  "folio": "1I-2026-000021",
  "orderNo": "TO-2026-000123",
  "status": "Creada",
  "fulfillmentType": "CEDIS",
  "branchId": "1148518",
  "branchName": "Sucursal Ramon Corona",
  "warehouseId": 1540418,
  "warehouseCode": "80105",
  "warehouseName": "Cedis Vallejo",
  "terminalCode": "100803",
  "customerId": null,
  "customerCode": null,
  "customerName": null,
  "notes": null,
  "totalAmount": 82.5,
  "sellerId": 426,
  "sellerName": "Angell",
  "createdBy": 426,
  "createdByName": "Angell",
  "assignedToName": null,
  "k3Status": null,
  "k3OrderNumber": null,
  "createdAt": "2026-11-10T20:51:36",
  "updatedAt": "2026-11-10T20:51:36",
  "items": [
    {
      "entryId": 1, "lineSeq": 1, "materialNumber": "000095", "materialName": "BOCINA VA371T",
      "qty": 3, "price": 27.5, "amount": 82.5, "qtyPicked": 0, "isItemComplete": false,
      "valStatus": null, "valQty": null
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `orderNo` | Online Store order number; `null` if it wasn't sent. |
| `status` | Local status of the ERP flow: `Creada` → `Asignada` → `Surtida` (or `Agotado` if stock ran out) → `Validada`. `Cancelada` at any point before validation. |
| `warehouse*` | Warehouse that fulfills the order: the CEDIS for `fulfillmentType = CEDIS`. |
| `k3Status` | Result of sending it to Kingdee when it is validated: `created`, `audited` or `error`. |
| `k3OrderNumber` | Folio in Kingdee (`YBAMBOO...`). |
| `createdAt` / `updatedAt` | In UTC, as the ERP stores them. |
| `items[].qtyPicked` | Quantity picked by the warehouse. |
| `items[].valStatus` | Validation of the line: `ok`, `diff` (with the real quantity in `valQty`) or `null`. |
| `items[].warehouseId` / `warehouseCode` / `warehouseName` | Warehouse the line ships from (the order's warehouse if the line has none). |
| `couponDiscount` / `amountToPay` | Coupon discount and what the customer pays (`totalAmount - couponDiscount`). |
| `coupons[]` | The coupons that were sent, plus `kingdeeCode` (Kingdee folio, `null` until it's created), `status` (`PENDIENTE`, `CREADO`, `PUBLICADO`, `CONSUMIDO`, `DEVUELTO` or `CANCELADO`) and `cancelled` (`true` if the coupon or the pre-order was cancelled; the code can be used again). |
| `shippingAddress` | Delivery address, with the same fields that were sent; `null` if none. |

An `orderId` that does not exist returns `404`.

### 14.5 Status callbacks to the Online Store

For the pre-orders created with `orderNo`, ERP-MX sends every status change to the Online Store as a callback (callbacks guide v1.1):

```http
POST {Online Store url}/api/bamboo/preorder-status
X-API-Key: {key}
Content-Type: application/json
```

There is **one event per warehouse**: if the order has lines from three warehouses, each change sends three events, one with each `warehouseCode`.

```json
{
  "orderNo": "TO-2026-000123",
  "customerCode": "C000123",
  "status": "SENT_TO_CEDIS",
  "bambooUpdatedAt": "2026-11-11T18:30:00Z",
  "bambooFolio": "1I-2026-000021",
  "bambooOrderId": "69",
  "cedisCode": "80105",
  "cedisName": "Cedis Vallejo",
  "warehouseCode": "80103"
}
```

| When it happens in the ERP | `status` |
| --- | --- |
| The CEDIS assigns the order to a picker (`Asignada`) | `SENT_TO_CEDIS` |
| First piece picked in a warehouse, or the order becomes `Surtida` | `IN_PICKING` |
| The order is validated (`Validada`) | `IN_PACKING_OR_REVIEW` |
| The order is cancelled (`Cancelada`) | `CANCELLED`, with `cancelledAt` |

| Field | Description |
| --- | --- |
| `orderNo` | The `orderNo` the pre-order was created with. |
| `customerCode` | Customer of the pre-order; empty if none. |
| `bambooUpdatedAt` / `cancelledAt` | Date and time of the change in UTC (ISO 8601). |
| `bambooFolio` / `bambooOrderId` | Folio and `orderId` of the pre-order in Bamboo. |
| `cedisCode` / `cedisName` | CEDIS of the order (the `cedisCode` it was created with). |
| `warehouseCode` | Warehouse the event refers to (the one of its lines). |

Rules:

- Each status is sent **only once per warehouse**; going through the same status again doesn't repeat the callback.
- `Agotado` and `Modificada` don't send a callback: for the store the order stays `IN_PICKING`.
- `CONVERTED_TO_ORDER` is not sent: the `201` response of the `POST` (`14.2`) is the confirmation that the order became a pre-order.
- `DELIVERED` is not sent yet: delivery happens at the POS when it charges the Kingdee order, and the ERP doesn't receive it yet.
- If a callback fails, the ERP operation is not stopped; the callback is recorded as pending in Bamboo.

---

## 15. Replenishments (English endpoint)

Replenishment requests: goods a store asks a CEDIS for. Read only: nothing is modified or deleted.

### How a replenishment is modelled

A request travels through two Kingdee documents and one or more truck loads:

1. **Picking**: when the CEDIS closes picking, Kingdee gets the outbound document (`kingdeeDeliveryFolio`, `FBDC…`). From this moment **the units are out of the CEDIS in Kingdee**, even if they are still physically there.
2. **Shipments**: what was picked is loaded on one or more trucks (`shipments[]`). A request can travel in several deliveries.
3. **Receipt**: each delivery is received on its own when the store confirms it; that creates the inbound transfer in Kingdee (`shipments[].kingdeeReceiptFolio`, `FBDR…`).

That is why every request carries these quantities:

| Field | Description |
| --- | --- |
| `requested` | Units the store asked for. |
| `picked` | Units the CEDIS picked (Kingdee outbound document). |
| `shipped` | Units loaded on a truck (all deliveries). |
| `received` | Units of the deliveries the store already received. |
| `inTransit` | `shipped − received`: on the road, not received yet. |
| `pendingReceipt` | `picked − received`: already out of the CEDIS in Kingdee but not received by the store (still at the CEDIS or on the road). **This is what has been transferred in the system but has not physically arrived.** |

When part of a request is left pending, the ERP splits it into a new request (`BH2608-00001-02`): `parentFolio` points to the one it came from and `rootFolio` to the original.

**Orders from the replenishment system (§16).** When IT approves an order sent with `POST /api/replenishment-orders`, Bamboo creates one request (`BH…`) per CEDIS that has stock to supply. That request, and any request split from it, carries `externalOrderNo` (the `order_no` of the order) and `bambooOrderNo` (its `REAB-…` for that CEDIS). Both are `null` in requests created in Bamboo. Before IT approves, or when the CEDIS had nothing to supply, the `REAB-…` has no request yet: its status is in `GET /api/replenishment-orders/{order_no}`.

### Status

| `status` | `statusRaw` in BambooERP | Meaning |
| --- | --- | --- |
| `DRAFT` | Borrador | The store's cart; not a request yet. **Excluded unless asked for.** |
| `PENDING` | Sin procesar | Sent to the CEDIS, picking not started. |
| `IN_PICKING` | Surtido sin proceso, Surtido en proceso | Being picked. |
| `PICKED` | Surtido, Validar proceso, Validado por Seguridad, Sin enviar | Picked (Kingdee outbound document created), not shipped yet. |
| `SHIPPED` | Enviado | On the road. |
| `RECEIVED` | Recibido | Received by the store. |
| `CANCELLED` | Cancelado | Cancelled. |

### 15.1 List replenishments

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | No | One or more statuses, comma separated. Without it every status except `DRAFT` is returned. Unknown values return `400`. |
| `startDate` | date | No | Lower bound of the creation date. |
| `endDate` | date | No | Upper bound of the creation date. Without a time part the whole day is included. |
| `folio` | string | No | Partial match on `folio` or `rootFolio`. |
| `branchCode` | string | No | Branch that receives the goods (`starnet_branches.code`). Example: `801.10.02` |
| `warehouseCode` | string | No | Warehouse that receives the goods (the store). Example: `100202` |
| `sourceWarehouseCode` | string | No | Warehouse that ships the goods (the CEDIS). Example: `80105` |
| `externalOrderNo` | string | No | `order_no` of replenishment-system orders, comma separated (up to 200): only the requests created from them. Example: `BH20261207-801010301-001` |
| `page` | integer | No | Page number. Default `1`. |
| `pageSize` | integer | No | Page size. Default `50`, maximum `200`. |

Examples:

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments?status=PICKED,SHIPPED&warehouseCode=100202
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments?branchCode=801.10.02&startDate=2026-11-01
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments?folio=BH2608-00001
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments?externalOrderNo=BH20261207-801010301-001,BH20261207-801010302-001
```

`status=PICKED,SHIPPED` answers "what was already transferred to this store in the system and has not arrived": read `quantities.pendingReceipt` of each request.

`pickedAt` is when picking was closed (date of the Kingdee outbound document, `kingdeeDeliveryFolio`); it is `null` while the request has not been picked. Like every date of this API, it is Mexico City local time without offset.

### Response

```json
{
  "page": 1,
  "pageSize": 50,
  "totalRecords": 1,
  "totalPages": 1,
  "replenishments": [
    {
      "replenishmentId": 12277,
      "folio": "BH2608-00001-02",
      "rootFolio": "BH2608-00001",
      "parentFolio": "BH2608-00001",
      "externalOrderNo": null,
      "bambooOrderNo": null,
      "createdAt": "2026-08-08T12:50:51.323",
      "statusId": 35,
      "statusRaw": "Enviado",
      "status": "SHIPPED",
      "branchCode": "801.10.02",
      "branch": "Sucursal Florida",
      "warehouse": { "warehouseId": 1540445, "code": "100202", "name": "Almacen Florida" },
      "sourceWarehouse": { "warehouseId": 1540418, "code": "80105", "name": "Cedis Vallejo" },
      "requestedBy": "User name",
      "remark": null,
      "validatedAt": null,
      "deliveryDate": null,
      "kingdeeDeliveryFolio": "FBDC069699",
      "pickedAt": "2026-08-08T11:40:00",
      "quantities": {
        "totalLines": 1,
        "requested": 900.00,
        "picked": 500.00,
        "shipped": 500.00,
        "received": 0.00,
        "inTransit": 500.00,
        "pendingReceipt": 500.00
      }
    }
  ]
}
```

### 15.2 Replenishment detail

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishments/{folio}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `folio` | string | Yes | Exact folio of the request (`BH2609-00002`) or the `REAB-…` of a replenishment-system order (`REAB-000069`), which returns the request created for it. |

Returns `404` if no request has that folio. For a `REAB-…` without a request (not approved yet, rejected, cancelled or nothing to supply) the `404` comes with a `message` that says so. Same header as `15.1`, plus:

| Field | Description |
| --- | --- |
| `items[]` | One line per product **requested**, including the ones that were not picked. Each one with `productCode`, `product`, `model` (product model, e.g. `LV22W35B`; `null` if it has none), `requested`, `picked`, `shipped`, `received`, `inTransit`, `pendingReceipt` and `remark`. |
| `shipments[]` | Truck loads (deliveries): `shipmentId`, `createdAt`, `received` (`true` once the store confirmed it), `receivedAt`, `kingdeeReceiptFolio` (`FBDR…`), `remark`, `units` and `items[]` (`productCode`, `quantity`). |

Product codes keep their leading zeros: `03959` and `003959` are different products.

### Response

```json
{
  "replenishmentId": 12281,
  "folio": "BH2609-00002",
  "rootFolio": "BH2609-00002",
  "parentFolio": null,
  "externalOrderNo": null,
  "bambooOrderNo": null,
  "status": "RECEIVED",
  "kingdeeDeliveryFolio": "FBDC-PRUEBA01",
  "pickedAt": "2026-09-10T15:25:23.92",
  "quantities": {
    "totalLines": 8,
    "requested": 2610.00,
    "picked": 1350.00,
    "shipped": 1350.00,
    "received": 1350.00,
    "inTransit": 0.00,
    "pendingReceipt": 0.00
  },
  "items": [
    { "productCode": "001663", "product": "…", "model": "…", "requested": 300.00, "picked": 180.00, "shipped": 180.00, "received": 180.00, "inTransit": 0.00, "pendingReceipt": 0.00, "remark": null },
    { "productCode": "04920", "product": "…", "model": "…", "requested": 1000.00, "picked": 0.00, "shipped": 0.00, "received": 0.00, "inTransit": 0.00, "pendingReceipt": 0.00, "remark": null }
  ],
  "shipments": [
    {
      "shipmentId": 11020,
      "createdAt": "2026-09-10T15:25:24.283",
      "received": true,
      "receivedAt": "2026-09-10T15:25:24.467",
      "kingdeeReceiptFolio": "FBDR-PRUEBA01",
      "remark": null,
      "units": 1350.00,
      "items": [ { "productCode": "001663", "quantity": 180.00 } ]
    }
  ]
}
```

### 15.3 Committed stock of the CEDIS

Stock of each CEDIS that Bamboo already committed and **Kingdee still counts**, per warehouse and SKU. It gives totals only: it does not say for which order or destination. It is the same rule Bamboo uses to cap what a CEDIS supplies when a replenishment order is approved (the "available" IT sees), so `availableQty` here and in Bamboo match.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/inventory/committed?warehouseCodes=80103,80105&skus=000449
X-API-Key: {read key}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `warehouseCodes` | string | No | Warehouse codes, comma separated. Without it: the CEDIS (warehouses named "Cedis" or with category CEDIS). |
| `skus` | string | No | SKUs, comma separated (up to 500). Without it: every SKU with something committed. |

```json
{
  "asOf": "2026-12-07T10:39:08.6445783-06:00",
  "totalRecords": 1,
  "items": [
    {
      "warehouseCode": "80103",
      "warehouseName": "Cedis Pantaco 105",
      "sku": "000449",
      "erpStock": 588844,
      "committedSalesQty": 0,
      "committedReplenishmentQty": 1300,
      "committedQty": 1300,
      "availableQty": 587544,
      "pendingApiQty": 7700
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `asOf` | Moment the data was read (Mexico City time). The data is live: it is read on every call. |
| `erpStock` | Stock of the warehouse according to Bamboo's copy of Kingdee. |
| `committedSalesQty` | Held by sales orders being picked, packed or waiting to leave. |
| `committedReplenishmentQty` | Held by replenishments from this CEDIS that did not leave yet (from review to picked), for **any** destination, including the ones created from approved API orders (section 16). |
| `committedQty` | `committedSalesQty + committedReplenishmentQty`. |
| `availableQty` | `erpStock − committedQty`, never below 0. What the CEDIS can still give. |
| `pendingApiQty` | Pieces of API orders still waiting for review (section 16, with the quantity after any change by IT). **Not** in `committedQty`: the stock is held when the order is approved. |

- Only pairs with something committed or pending are listed; a pair that is not listed has nothing committed (`availableQty = erpStock`).
- Once goods leave the CEDIS, Kingdee subtracts them and they stop being committed here.

---

### 15.4 Replenishment blocks per store

What each store **cannot order, or can order only up to a daily maximum**, per store and SKU, as Bamboo applies it when a store asks for a replenishment. It replaces the manual Excel lists: sync it every 5–10 minutes. The data is live (read on every call).

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/reab/blocks?storeCode=801010306&page=1&pageSize=200
X-API-Key: {read key}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `storeCode` | string | No | One store (`store_code` of section 16.4, e.g. `801010306`), or `*`. Without it: every store. An unknown store answers `400`. |
| `skus` | string | No | SKUs, comma separated. Without it: every SKU with a restriction. |
| `page` | int | No | Page, from 1. Default 1. |
| `pageSize` | int | No | Rows per page. Default 200, up to 2000. |

```json
{
  "asOf": "2026-12-18T11:05:41.2-06:00",
  "page": 1,
  "pageSize": 200,
  "totalRecords": 1868,
  "totalPages": 10,
  "items": [
    {
      "storeCode": "801010306",
      "storeName": "Sucursal Izazaga",
      "sku": "001774",
      "productName": "TIRA LED T5050RGB08",
      "blockMode": "NONE",
      "maxPieces": 100,
      "maxBoxes": 2,
      "piecesPerBox": 50,
      "maxRaw": "2箱",
      "ruleText": "无封锁限制，可直接下单，每天最多2箱(100件)",
      "ruleTextEs": "Sin bloqueo, hasta 2 cajas (100 piezas) al día.",
      "sources": ["DAILY_MAX"]
    },
    {
      "storeCode": "801010306",
      "storeName": "Sucursal Izazaga",
      "sku": "M00050",
      "productName": "DISPENSADOR DE JABON, DM-08",
      "blockMode": "ALWAYS",
      "maxPieces": 0,
      "maxBoxes": null,
      "piecesPerBox": 8,
      "maxRaw": "0",
      "ruleText": "始终禁止下单",
      "ruleTextEs": "Bloqueado siempre: no se puede pedir.",
      "sources": ["DEFINITIVE", "CLEARANCE"]
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `storeCode` | Store of the replenishment system, or `*`: the rules for every store, for a store that is not in the store table. |
| `blockMode` | `ALWAYS`: the store can never order it. `GE2`: it can order it only while its **available** stock is 0 or 1 piece (2 or more = blocked), up to `maxPieces` a day. `NONE`: no block, only the daily maximum. |
| `maxPieces` | Most pieces the store can order of the SKU **in one day, adding up every request of that day** (not per order). `0` with `ALWAYS`. `null`: no daily maximum, or the maximum is in boxes and the SKU has no pieces per box in Bamboo (Bamboo does not cap it then). |
| `maxBoxes` | Daily maximum in boxes when it was set in boxes; `null` if it was set in pieces. |
| `piecesPerBox` | Pieces per box in Bamboo; `null` if it is not captured. |
| `maxRaw` | The maximum as it was set: `2箱` (boxes), `5` (pieces) or `0`. |
| `ruleText` / `ruleTextEs` | The rule in words, in Chinese and in Spanish. |
| `sources` | Bamboo lists the SKU is in: `DEFINITIVE` (blocked in every store), `STORE_DEFINITIVE` (blocked in this store), `CLEARANCE` (clearance in every store), `STORE_CLEARANCE` (clearance in this store), `IN_STOCK` (not ordered while the store has stock) and `DAILY_MAX`. |

How Bamboo turns its lists into `blockMode` and `maxPieces`:

| Bamboo list | `blockMode` | `maxPieces` |
| --- | --- | --- |
| Definitive block (every store, or only this store) | `ALWAYS` | `0` |
| Clearance (every store, or only this store) or "not ordered with stock" | `GE2` | Its daily maximum; without one, 3 boxes if the SKU has more than 1 piece per box |
| Only a daily maximum | `NONE` | Its daily maximum |

- **The rows of a store are complete**: they already include the rules for every store. Do not add the `*` rows to a store that has its own rows.
- A store + SKU that is not listed has no restriction.
- "Available" in `GE2` is the store's stock minus what Bamboo already holds for it (sales being picked), counting its store and its warehouse together; it is not the gross stock.
- A rule set for one warehouse of a store (shop or back warehouse) applies to the whole store.
- CEDIS have no restrictions.

---

### 15.5 Customer reservations inside the stock of a store

Pieces that **Kingdee counts as stock of a store but are not physically there**. When a customer order is supplied by a CEDIS, closing the picking moves the goods to the store on paper, and the sale ticket takes them out. In between, the store shows stock it does not have. Subtract `reservedQty` from the stock of the store before calculating days of rotation and the suggested quantity.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/inventory/store-reservations?storeCodes=801010308&skus=000449
X-API-Key: {read key}
```

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `storeCodes` | string | No | Stores (`store_code` of section 16.4), comma separated. Without it: every store. An unknown store answers `400`. |
| `skus` | string | No | SKUs, comma separated (up to 500). Without it: every SKU with reservations or pending orders. |

```json
{
  "asOf": "2026-12-30T16:22:06.1411743-06:00",
  "totalRecords": 1,
  "items": [
    {
      "storeCode": "801010308",
      "storeName": "Sucursal Ramon Corona",
      "warehouseCode": "100801",
      "warehouseName": "Sucursal Ramon Corona",
      "sku": "000449",
      "erpStock": 11017,
      "reservedQty": 11000,
      "stockWithoutReservations": 17,
      "pendingOrdersQty": 0
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `asOf` | Moment the data was read (Mexico City time). The data is live: it is read on every call. |
| `storeCode` | Store of the replenishment system. |
| `warehouseCode` | Warehouse of the store that holds the reservation in Kingdee. |
| `erpStock` | Stock of that warehouse according to Bamboo's copy of Kingdee, **reservations included**. |
| `reservedQty` | Pieces of customer orders that are not in the store. |
| `stockWithoutReservations` | `erpStock − reservedQty`, never below 0. |
| `pendingOrdersQty` | Pieces of customer orders, with the payment validated or waiting for validation, that the CEDIS has not finished picking. **They are not in `erpStock`: do not subtract them.** Unpaid quotations are not included. |

- **Subtract it from the same warehouse.** Reservations enter the shop warehouse (e.g. `100801`), which can be different from the `warehouse_code` of the store in section 16.4 (e.g. `100802`). If you add up the warehouses of a store, subtract the sum of its rows; if you only read `100802`, there is nothing to subtract there.
- An order goes through both fields, never at the same time: it is in `pendingOrdersQty` until the CEDIS finishes picking it, then it moves to `reservedQty`. If several CEDIS supply the order, each part moves on its own.
- `pendingOrdersQty` is reported in the shop warehouse of the store that sold, where the goods will enter. Goods that the store takes from its own stock are not counted. Only orders of the last 120 days are considered.
- Only pairs with reservations or pending orders are listed; a pair that is not listed has none. `reservedQty` can be 0 when there are only pending orders.
- A reservation leaves the list when its sale ticket is issued, the goods return to the CEDIS or the order is cancelled.
- Read it at the same moment as the stock. Bamboo's copy of the stock can be some minutes behind, so for a new reservation `reservedQty` can be greater than `erpStock` for a short time.
- Do not subtract section 15.3 from the stock of a store: that is what the **CEDIS** has committed.

---

## 16. Replenishment orders: write (English endpoint)

Orders sent **by the store-replenishment system to Bamboo** ("Tab 1" of the replenishment proposal V0.2, contract V1.3). Bamboo validates them, stores them and answers.

:::warning Test environment only
Available only on the test server (`http://pfconexionlinkbits.ddns.net:50780`) since 2026-12-02. In production these routes answer `404` until they are enabled.

Every accepted order starts in `pending_it_review`. Since 2026-12-07 the regional IT is the **only** approval step (Defina no longer approves): IT can change the quantity and the CEDIS of each line, and approving creates the CEDIS supply orders and sends them to the warehouse. The callbacks are built but not switched on yet (they wait for the key and URL of the replenishment system).
:::

| Action | Method | Route |
| --- | --- | --- |
| Send an order | POST | `/api/replenishment-orders` |
| Cancel an order | POST | `/api/replenishment-orders/{order_no}/cancel` |
| Get an order | GET | `/api/replenishment-orders/{order_no}` |

### Authentication

`X-API-Key` header with the **write key**. It is a different key from the read key used by every other section; it is delivered privately. With the read key (or without a key) the answer is `401`:

```json
{ "code": 40101, "message": "Missing or invalid X-API-Key (write key).", "data": null }
```

Unlike the rest of this API, field names are **snake_case** and every answer carries `code`, `message` and `data`.

### 16.1 Send an order

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders
Content-Type: application/json
X-API-Key: {write key}
```

```json
{
  "order": {
    "order_no": "BH20261202-801010305-001",
    "original_order_no": null,
    "source_system": "store-replenishment",
    "store_code": "801010305",
    "store_name": "Sucursal Argentina",
    "replenish_days": 0,
    "sku_count": 1,
    "total_replenish_qty": 200,
    "operator_name": "admin",
    "created_at": "2026-12-02T01:21:03-06:00",
    "remark": "Requisicion tienda"
  },
  "items": [
    { "line_no": 1, "sku_id": "000449", "sku_model": "B03W10",
      "source_warehouse_name": "Cedis Pantaco 105", "source_warehouse_code": "80103",
      "replenish_qty": 200, "carton_spec": 100 }
  ]
}
```

| Field | Required | Rule | Error |
| --- | --- | --- | --- |
| `order.order_no` | Yes | Idempotency key. Letters, digits, `.`, `_` or `-`, up to 50 | 40004 |
| `order.store_code` | Yes | Kingdee store code (`801010301`), **not** `801.10.01`. Must be in the table of 16.4 | 40002 |
| — | — | Store enabled (pilot) | 40005 |
| `order.original_order_no` | No | Only when resending a rejected or cancelled order | 40004 |
| `order.sku_count` | No | If sent, equal to the number of different `sku_id` | 40004 |
| `order.total_replenish_qty` | No | If sent, equal to the sum of `replenish_qty` | 40004 |
| `order.created_at` | No | ISO 8601 with offset | 40004 |
| `items[]` | Yes | At least one line; one store per order | 40004 |
| `items[].line_no` | Yes | Greater than 0, not repeated | 40004 |
| `items[].sku_id` | Yes | Kingdee code **as text, as it is**. Not always 6 digits (`04854`): do not pad or trim | 40004 / 40001 if it does not exist |
| `items[].source_warehouse_code` | Yes | CEDIS code allowed for that store (16.4) | 40003 |
| `items[].replenish_qty` | Yes | Integer greater than 0 (`1.5` is rejected) | 40004 |
| `items[].carton_spec` | No | Greater than 0 | 40004 |

- The same `sku_id` + `source_warehouse_code` cannot appear in two lines.
- `replenish_days`, `remark`, `operator_name`, `store_name`, `sku_model`, `source_warehouse_name` and `carton_spec` are stored as reference only. Other extra fields are accepted and ignored.
- The whole order is accepted or rejected; nothing is saved when it is rejected.

#### Reference data of the store (V1.3, optional)

Since contract V1.3 each line may carry a snapshot of the store **at the moment of the order**. They are reference only: Bamboo shows them to IT while it reviews the order (7 columns in the lines table, all 12 in the detail of each line) and does not use them in any calculation.

```json
{ "line_no": 1, "sku_id": "000449", "source_warehouse_code": "80103", "replenish_qty": 12, "carton_spec": 12,
  "display_qty": 1679, "warehouse_qty": 1300, "transit_qty": 5300, "committed_qty": 0, "sales_30d": 45515,
  "monthly_sales": 21823.00, "total_turnover_days": 11.4, "replenished_turnover_days": 11.4,
  "unit_volume_m3": 0.000460, "carton_count": 1.00, "line_volume_m3": 0.006,
  "source_warehouse_available_qty": 498877 }
```

| Field | Type (stored as) | Meaning | In the lines table |
| --- | --- | --- | --- |
| `items[].display_qty` | int | Display stock of the store | Yes |
| `items[].warehouse_qty` | int | Back-room stock of the store | Yes |
| `items[].transit_qty` | int | Kingdee transit: transfers not received yet | Yes |
| `items[].committed_qty` | int | Ordered and not shipped yet | Yes |
| `items[].sales_30d` | int | Sales of the last 30 days. Omitted when there is no data | Yes |
| `items[].monthly_sales` | decimal, 2 places | Average monthly sales | Detail |
| `items[].total_turnover_days` | decimal, 1 place | Turnover before the order: (display + warehouse + transit) × 30 ÷ monthly_sales; `0.0` when monthly_sales is 0 | Yes |
| `items[].replenished_turnover_days` | decimal, 1 place | Turnover after the order: (display + warehouse + transit + final quantity) × 30 ÷ monthly_sales | Yes |
| `items[].unit_volume_m3` | decimal, 6 places | Volume of one unit (outer carton) in m³ | Detail |
| `items[].carton_count` | decimal, 2 places | Cartons of the line: replenish_qty ÷ carton_spec | Detail |
| `items[].line_volume_m3` | decimal, 3 places | Volume of the line: replenish_qty × unit_volume_m3 | Detail |
| `items[].source_warehouse_available_qty` | int | Available stock of the supplying CEDIS according to the replenishment system | Detail |

- All of them are optional and **never reject an order**. A value that is not a number, or does not fit the column, is stored empty. Numbers may come as text or in exponent notation (`4.6e-05`); they are rounded half away from zero to the places of the table.
- They are part of the order content: resending the same `order_no` with any different value answers `40901`.
- Orders received before Bamboo stored these fields were filled in from the original body of their accepted call. When no line of the order carries them, Bamboo does not show these columns.

**Accepted** (HTTP 200). Bamboo creates **one request per CEDIS**:

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "order_no": "BH20261202-801010301-001",
    "status": "pending_it_review",
    "accepted_lines": 16,
    "warnings": 0,
    "bamboo_orders": [
      { "source_warehouse_code": "80105", "bamboo_order_no": "REAB-000002", "status": "pending_it_review", "lines": 7 },
      { "source_warehouse_code": "80107", "bamboo_order_no": "REAB-000003", "status": "pending_it_review", "lines": 4 },
      { "source_warehouse_code": "80103", "bamboo_order_no": "REAB-000004", "status": "pending_it_review", "lines": 5 }
    ]
  }
}
```

**Rejected**. `code` is the one of the first line with an error and `errors[]` lists **all** of them. Header errors carry `line_no: null`.

```json
{
  "code": 40001,
  "message": "Order rejected: 2 error(s). Nothing was saved.",
  "data": {
    "order_no": "BH20261202-801010301-002",
    "errors": [
      { "line_no": 1, "sku_id": "999999", "source_warehouse_code": "80105", "code": 40001, "message": "sku_id '999999' does not exist in Bamboo." },
      { "line_no": 2, "sku_id": "000449", "source_warehouse_code": "80108", "code": 40003, "message": "CEDIS '80108' is not allowed for store '801010301'." }
    ]
  }
}
```

| HTTP | code | Case | What to do |
| --- | --- | --- | --- |
| 200 | 0 | Accepted, or a retry of the same order | Store the `bamboo_order_no` values |
| 400 | 40001 | SKU does not exist in Bamboo | Fix; send a new `order_no` with `original_order_no` |
| 400 | 40002 | Store not in the table | Same |
| 400 | 40003 | CEDIS not allowed for that store | Same |
| 400 | 40004 | Missing, malformed or inconsistent data | Same |
| 400 | 40005 | Store not enabled (outside the pilot) | Same |
| 401 | 40101 | Missing or invalid write key | Check the key |
| 409 | 40901 | Same `order_no` already received with different content | Manual review |
| 500 | 50000 | Internal error | Retry with the **same** `order_no` |

**Idempotency:** the same `order_no` with the same content returns the **original answer** (same `REAB-…` numbers), even if the order was cancelled afterwards. Different content returns `40901`.

### 16.2 Cancel an order

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders/{order_no}/cancel
Content-Type: application/json
X-API-Key: {write key}

{ "reason": "Store no longer needs it" }
```

`reason` is optional (up to 500 characters).

```json
{ "code": 0, "message": "success",
  "data": { "order_no": "BH20261202-801010301-001", "status": "cancelled", "cancelled_at": "2026-12-02T10:05:00.123" } }
```

- Allowed only before approval (`pending_it_review`, `rejected`). Every Bamboo request of the order is cancelled.
- Cancelling twice returns the same success.
- `404` / `40401`: the `order_no` does not exist. `409` / `40902`: a request is already approved; ask Bamboo IT.
- There is no modification: cancel and send a new order with `original_order_no`.

### 16.3 Get an order

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders/{order_no}
X-API-Key: {write key}
```

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "order_no": "BH20261202-801010305-001",
    "original_order_no": null,
    "store_code": "801010305",
    "status": "approved",
    "received_at": "2026-12-02T09:56:39.88",
    "cancelled_at": null,
    "cancel_reason": null,
    "rejected_step": null,
    "rejected_at": null,
    "reject_reason": null,
    "bamboo_orders": [
      { "source_warehouse_code": "80103", "bamboo_order_no": "REAB-000001", "status": "approved", "lines": 2,
        "supply_order_no": "BH2612-00009", "supply_status": "picking" },
      { "source_warehouse_code": "80105", "bamboo_order_no": "REAB-000002", "status": "approved", "lines": 1,
        "supply_order_no": null, "supply_status": "cancelled" }
    ],
    "items": [
      { "line_no": 1, "sku_id": "000449", "source_warehouse_code": "80103", "replenish_qty": 100, "reviewed_qty": 100, "bamboo_order_no": "REAB-000001", "approved_qty": 100 },
      { "line_no": 2, "sku_id": "000371", "source_warehouse_code": "80103", "replenish_qty": 100, "reviewed_qty": 100, "bamboo_order_no": "REAB-000001", "approved_qty": 30 },
      { "line_no": 3, "sku_id": "004113", "source_warehouse_code": "80105", "replenish_qty": 100, "reviewed_qty": 0, "bamboo_order_no": "REAB-000002", "approved_qty": 0 }
    ]
  }
}
```

| Field | Meaning |
| --- | --- |
| `rejected_step` | Who rejected it: `it_review` (regional IT; `approval` only in orders rejected by Defina before 2026-12-07). `null` if it was never rejected |
| `rejected_at`, `reject_reason` | When and why it was rejected (the reason is required in Bamboo) |
| `bamboo_orders[]` | One per CEDIS. If IT moved a line to a CEDIS the order did not have, Bamboo adds a new `REAB-…` here. A request whose lines were all moved to another CEDIS stays with `lines` = `0` |
| `bamboo_orders[].supply_order_no` | Folio of the CEDIS supply order (`BH…`), created when IT approves. `null` before that, or when the CEDIS has nothing to supply |
| `bamboo_orders[].supply_status` | Same values as the callback: `approved`, `picking`, `picked`, `shipped`, `received`, `cancelled` (`cancelled` also when the CEDIS had nothing available). `null` before approval |
| `items[].source_warehouse_code`, `items[].bamboo_order_no` | CEDIS that supplies the line and its request **after** the IT review (IT can change the CEDIS; see 16.5) |
| `items[].reviewed_qty` | Quantity after the review: regional IT can raise it, lower it or set it to `0` (in multiples of `carton_spec`, with a reason). Equals `replenish_qty` when nobody changed it |
| `items[].approved_qty` | Pieces the CEDIS supplies: `reviewed_qty` capped to its net available, rounded down to `carton_spec`. `0` = not supplied. `null` before approval |

The IT approval replaces the CEDIS review: the supply order goes straight to picking.

Bamboo dates are Mexico City local time without offset. Unknown `order_no`: `404` / `40401`.

### 16.4 Stores and allowed CEDIS

| `store_code` | Store | Allowed `source_warehouse_code` |
| --- | --- | --- |
| 801010301 | Sucursal Uruguay | 80103, 80105, 80107, 101301 |
| 801010302 | Sucursal Florida | 80103, 80105, 80107, 101301 |
| 801010303 | Sucursal Mesones | 80103, 80105, 80107, 101301 |
| 801010304 | Sucursal Corregidora | 80103, 80105, 80107, 101301 |
| 801010305 | Sucursal Argentina | 80103, 80105, 80107, 80111, 101301 |
| 801010306 | Sucursal Izazaga | 80103, 80105, 80107, 101301 |
| 801010307 | Sucursal Arcos | 80103, 80105, 80107, 101301 |
| 801010308 | Sucursal Ramon Corona | 80108, 80110, 80111 |
| 801010309 | Sucursal Bruselas | 80108, 80110, 80111 |
| 801010310 | Sucursal Dionisio | 80105, 80108, 80110, 80111, 101301 |
| 801010312 | Sucursal Monterrey | 80102, 80103, 80105, 80111 |
| 801020114 | Sucursal Mérida | 80103, 80105, 80107 |

CEDIS: `80103` Pantaco 105, `80105` Vallejo, `80107` Montevideo, `101301` Peru, `80108` Gonzalez Gallo, `80110` Molina, `80111` San Martin, `80102` Apodaca.

:::note Test catalog
The test database has an older product catalog: some new SKUs (for example `004269`) answer `40001` in test although they exist in production.
:::

### 16.5 Status and callback

Statuses of an order and of each Bamboo request: `pending_it_review` → `approved` (or `rejected`) → `picking` → `picked` → `shipped` → `received`, or `cancelled`. `pending_approval` (Defina) is no longer used since 2026-12-07.

Bamboo `POST`s a callback to the replenishment system on every change, **one callback per Bamboo request** (per CEDIS), with `event_id` as idempotency key (switched off in test until the replenishment system gives its key and URL):

```json
{
  "event_id": "REAB-000002-0004",
  "origin": "replenishment_api",
  "order_no": "BH20261202-801010301-001",
  "bamboo_order_no": "REAB-000002",
  "store_code": "801010301",
  "source_warehouse_code": "80105",
  "status": "shipped",
  "updated_at": "2026-12-05T09:15:00-06:00",
  "final_items": [
    { "sku_id": "002873", "source_warehouse_code": "80105", "requested_qty": 48, "approved_qty": 24,
      "picked_qty": 24, "received_qty": 0, "change_type": "modified" }
  ],
  "change_log": [
    { "sku_id": "002873", "user": "Nombre Apellido", "at": "2026-12-04T11:02:00-06:00",
      "qty_before": 48, "qty_after": 24,
      "source_warehouse_before": null, "source_warehouse_after": null,
      "reason": "Cobertura arriba de 30 dias" }
  ]
}
```

`change_log` lists every change made by IT during the review: quantity (`qty_after` = `0` means the SKU is not supplied) and CEDIS (`source_warehouse_before` → `source_warehouse_after`; both `null` when only the quantity changed). `requested_qty` keeps the original quantity.

Quantities are cumulative; `change_type` (`unchanged`, `modified`, `added`, `deleted`) compares what was approved against what was requested, per SKU of that request.

**CEDIS change.** IT can move a line to any Bamboo warehouse whose name says "CEDIS" (for example `100702` Cedis Arcos or `80104` Cedis Ceylan), with a reason. The line leaves the request of the CEDIS that was asked and goes to the request of the new CEDIS; if the order had none for it, Bamboo creates it (a new `REAB-…` that the replenishment system did not receive in the answer of 16.1). In the callbacks:

- request of the CEDIS that was asked: the SKU comes with its `requested_qty` and `approved_qty` = `0`, `change_type` = `deleted`;
- request of the new CEDIS: the SKU comes with `requested_qty` = `0` and the approved quantity, `change_type` = `added`;
- the change appears in the `change_log` of both requests.

The same SKU cannot be twice in one CEDIS of the same order; IT changes the quantity of the existing line instead.
