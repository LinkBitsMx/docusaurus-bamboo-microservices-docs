---
sidebar_position: 3
title: Endpoints
---

# Endpoints

## 1. Consulta de pedido

Obtiene la informacion general de un pedido.

```http
GET https://orders-bamboonetapi.ddns.net/api/pedidos/{folio}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folio` | string | Si | Folio del pedido. Ejemplo: `2605-00005` |

### Respuesta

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

## 2. Estatus de pedido

Obtiene el avance actual del pedido.

```http
GET https://orders-bamboonetapi.ddns.net/api/pedidos/{folio}/estatus
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folio` | string | Si | Folio del pedido. Ejemplo: `2605-00005` |

```json
{
  "pedidoId": 78832,
  "estatus": "En proceso de surtido",
  "fechaEstatus": "2026-05-08T16:27:54.58"
}
```

## 3. Consulta de envio

Obtiene la informacion de envio asociada a un folio de pedido. Un mismo folio puede dividirse en mas de un pedido interno, por eso la respuesta es un arreglo agrupado por `pedidoId`.

```http
GET https://orders-bamboonetapi.ddns.net/api/envios/{folio}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folio` | string | Si | Folio del pedido. Ejemplo: `2509-03200` |

:::note
Cada elemento de la respuesta representa un pedido interno (`pedidoId`). El arreglo `guias` contiene todas las guias y URLs de rastreo asociadas a ese pedido.

Debido al proceso operativo, una paqueteria puede estar disponible antes de que exista una guia. En ese caso el pedido sigue apareciendo en la respuesta con `guia: "Sin guia"` y `trackingUrl: null`.
:::

### Respuesta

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

## 4. Precios de producto

Obtiene precios por codigo interno o SKU.

```http
GET https://orders-bamboonetapi.ddns.net/api/precios/productos/{identificador}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `identificador` | string | Si | Codigo interno o SKU. Ejemplos: `000001`, `FDA07` |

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

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `productoId` | string | Id interno del producto. |
| `codigo` | string | Codigo interno. |
| `nombre` | string | Nombre del producto. |
| `sku` | string | SKU (modelo). |
| `descripcion` | string? | Descripcion del producto (`starnet_products.descrip_corta`): la lista de caracteristicas de la ficha del producto, en un solo texto. Conserva los saltos de linea (`
`) y las viñetas `*` tal como se capturaron en el ERP. `null` cuando el producto no tiene descripcion. |
| `preciosPorSucursal` | array | Precio de mayoreo (`precioMayoreo`) y de caja (`precioCaja`) en las sucursales México y Monterrey. |

## 5. Consulta de garantia

Obtiene los productos asociados a un folio de garantia.

```http
GET https://orders-bamboonetapi.ddns.net/api/garantias/{folioTicket}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folioTicket` | string | Si | Folio del ticket de garantia |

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

## 6. Pre-ordenes

Permite que un sistema externo de clientes envie una **pre-orden** (una solicitud de cotizacion sin confirmar). Se guarda con estatus `PENDIENTE` para que un vendedor la tome despues y la convierta en cotizacion. Este recurso tambien expone endpoints de lectura para listar y revisar las pre-ordenes recibidas.

### 6.1 Crear pre-orden

Crea una pre-orden en estatus `PENDIENTE`. El servidor calcula el `amount` de cada renglon (`quantity * unitPrice`), el `total` de la orden y un `folio` legible con formato `{customerCode}-{id:D5}` (por ejemplo `C00123-00012`).

```http
POST https://orders-bamboonetapi.ddns.net/api/PreOrdenes
```

| Campo | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `customerCode` | string | Si | Codigo de cliente. Max 200 caracteres. |
| `email` | string | No | Email de contacto. Max 200 caracteres, debe ser un email valido. |
| `phone` | string | No | Telefono de contacto. Max 50 caracteres. |
| `notes` | string | No | Notas libres para el vendedor. |
| `items` | array | Si | Se requiere al menos un item. |
| `items[].productCode` | string | Si | Codigo de producto o SKU. Max 50 caracteres. |
| `items[].quantity` | integer | Si | Debe ser mayor a cero. |
| `items[].unitPrice` | decimal | Si | No puede ser negativo. |
| `branchCode` | string | Condicional | Sucursal del pedido: `departments.code` (por ejemplo `801010306`, Sucursal Izazaga), sin puntos. Debe existir. La pre-orden y la cotizacion quedan en esa sucursal y la ven sus usuarios. Obligatorio cuando `deliveryMethod` es `RECOLECCION` (salvo que se mande `warehouseGroup`, recoleccion en bodega) y cuando se manda `pickupWarehouseCode`. |
| `deliveryMethod` | string | No | `RECOLECCION`, `PAQUETERIA` o `FLETERA`. Ver [Entrega, domicilio y pago](#entrega-domicilio-y-pago). |
| `pickupWarehouseCode` | string | No | Almacen donde recoge el cliente un pedido de sucursal (por ejemplo `80105`, o `101301` Peru). Solo con `RECOLECCION` y `branchCode`. Los valores validos son los almacenes que la cotizacion del ERP-MX le ofrece a esa sucursal para surtir, mas todos los CEDIS habilitados: `cedis[]` de [6.5](#65-opciones-de-entrega) consultado con el mismo `branchCode`. Si no viene, el cliente recoge en la sucursal. |
| `sellerCode` | string | No | Vendedor del pedido: su codigo de vendedor en Kingdee, el mismo que tiene en ERP-MX (por ejemplo `SsalesCDMX-081_GW008002_6130535`). Se manda solo el codigo, sin el nombre. Debe ser de un usuario activo. El vendedor ve la pre-orden en ERP-MX y la cotizacion queda a su nombre. Maximo 100 caracteres. |
| `deliveryServiceId` | integer | Condicional | Servicio de paqueteria. Obligatorio con `PAQUETERIA` y solo se acepta con ella. |
| `fleteraCode` | string | Condicional | Codigo de la fletera. Obligatorio con `FLETERA` y solo se acepta con ella. Max 50 caracteres. |
| `shippingAddress` | object | Condicional | Domicilio de entrega. Obligatorio con `PAQUETERIA` o `FLETERA`; no se acepta en los demas casos. |
| `shippingAddress.recipient` | string | Si | Nombre del destinatario. Max 250 caracteres. |
| `shippingAddress.phone` | string | No | Max 200 caracteres. |
| `shippingAddress.postalCode` | string | Condicional | Max 10 caracteres. Obligatorio con `PAQUETERIA`. |
| `shippingAddress.street` | string | No | Calle y numero. Max 500 caracteres. |
| `shippingAddress.neighborhood` | string | No | Colonia. Max 250 caracteres. |
| `shippingAddress.city` | string | No | Ciudad. Max 250 caracteres. |
| `shippingAddress.state` | string | No | Estado. Max 250 caracteres. |
| `shippingAddress.references` | string | No | Referencias. Max 1000 caracteres. |
| `shippingAddress.businessName` | string | No | Razon social, para envios por fletera. Max 250 caracteres. |
| `shippingAddress.taxId` | string | No | RFC, para envios por fletera. Max 20 caracteres. |
| `payments` | array | No | Formas de pago que el cliente dice que va a usar. Si se envian, los montos deben sumar el `total` menos `couponDiscount`. |
| `payments[].method` | string | Si | `EFECTIVO`, `TARJETA_CREDITO`, `TARJETA_DEBITO`, `TRANSFERENCIA` o `DEPOSITO`. |
| `payments[].amount` | decimal | Si | Mayor a cero. |
| `payments[].paymentDate` | date | No | Fecha en que el cliente va a pagar (`yyyy-MM-dd`). |
| `paymentSchedule` | string | No | Horario o turno que indica el cliente. Max 100 caracteres. |
| `branchNote` | string | No | Nota para la sucursal. Max 1000 caracteres. |
| `orderNo` | string | No | Numero de pedido en el sistema de origen. Max 50 caracteres. Si se manda, el mismo pedido solo se acepta una vez. |
| `orderDate` | date | No | Fecha del pedido en el sistema de origen (`yyyy-MM-dd`). Contra ella se revisa la vigencia de los cupones. |
| `warehouseGroup` | string | No | Grupo de almacenes que eligio el cliente: `CDMX`, `GDL` o `CDMX+GDL`. Ver [Almacenes, cupones y numero de pedido](#almacenes-cupones-y-numero-de-pedido). |
| `warehouses` | array | No | Almacenes fisicos del grupo. |
| `warehouses[].code` | string | Si | Codigo de almacen de Kingdee (por ejemplo `80103`). Debe existir. |
| `warehouses[].name` | string | No | Nombre del almacen. Solo informativo. |
| `items[].warehouseCodes` | array de string | No | Codigos de los almacenes desde donde se puede surtir ese producto. Si se manda `warehouses`, deben estar en esa lista. Las lineas de servicio (`FLETE`, `LB00001`) no lo llevan. |
| `couponDiscount` | decimal | Condicional | Descuento total por cupones. Obligatorio si se envian `coupons`; debe ser la suma de `coupons[].faceValue`. |
| `coupons` | array | No | Cupones usados en el pedido. Maximo 2: uno general y uno de productos designados. |
| `coupons[].code` | string | Si | Folio del cupon en el sistema de origen. Max 100 caracteres. Cada folio se acepta una sola vez. |
| `coupons[].faceValue` | decimal | Si | Valor del cupon. Mayor a cero. |
| `coupons[].minTotal` | decimal | No | Compra minima para usar el cupon. |
| `coupons[].validFrom` | date | No | Inicio de vigencia (`yyyy-MM-dd`). |
| `coupons[].validUntil` | date | No | Fin de vigencia (`yyyy-MM-dd`). |
| `coupons[].scopeCount` | integer | No | Productos designados. `0` o vacio = cupon general. |
| `coupons[].scopeTotal` | decimal | No | Subtotal sobre el que aplica el cupon. Si no viene, se usa el `total`. |

Cuerpo de la peticion:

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

Todos los campos despues de `items` son opcionales, asi que un cuerpo como el de arriba, sin datos de entrega ni de pago, sigue funcionando.

Respuesta — `201 Created`. Regresa la pre-orden tal como se guardo, incluyendo el `id` generado, el `folio`, los totales calculados y `createdAt`.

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

#### Entrega, domicilio y pago

El metodo de entrega sigue las tres "Formas de Entrega" de una cotizacion en ERP-MX, asi el vendedor recibe la cotizacion ya llena cuando aprueba la pre-orden:

| `deliveryMethod` | Que significa | Que mas se envia |
| --- | --- | --- |
| `RECOLECCION` | El cliente recoge el pedido en la sucursal (`branchCode`), en un CEDIS (`branchCode` + `pickupWarehouseCode`) o en la bodega si se manda `warehouseGroup`. | `branchCode`, `pickupWarehouseCode` o `warehouseGroup`. Sin domicilio. |
| `PAQUETERIA` | Envio por un servicio de paqueteria. Nuestra "Entrega a Domicilio" (id `4`) es uno de esos servicios. | `deliveryServiceId` y `shippingAddress` con `postalCode`. El servicio debe estar activo y cubrir ese codigo postal. |
| `FLETERA` | Envio por una fletera. | `fleteraCode` y `shippingAddress` (acepta `businessName` y `taxId`). |

Usa [6.5 Opciones de entrega](#65-opciones-de-entrega) para obtener los `deliveryServiceId` validos para un codigo postal, la lista de `fleteraCode` y los CEDIS de `pickupWarehouseCode`.

**Pedidos de sucursal.** Cuando el pedido lo hace una sucursal desde la Tienda Online, se manda su `branchCode`. Si el cliente recoge en un CEDIS en lugar de la sucursal, se agrega `pickupWarehouseCode`:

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

La pre-orden queda en la sucursal `801010313`, la ven los usuarios de esa sucursal en la pestaña de pre-ordenes y, al convertirla, la cotizacion es de esa sucursal con la entrega "Recoleccion en CEDIS 80105".

Si antes se usaba `POST /api/compra-anticipada/preordenes` (seccion 14), estas son las equivalencias:

| Compra Anticipada (seccion 14) | Pre-ordenes (esta seccion) |
| --- | --- |
| `branchCode` | `branchCode` (igual) |
| `cedisCode` | `deliveryMethod: "RECOLECCION"` + `pickupWarehouseCode` |
| `items[].materialNumber` / `items[].qty` | `items[].productCode` / `items[].quantity` (entero) |
| `items[].warehouseCode` | `items[].warehouseCodes` (lista) |
| Sin precio (lo calculaba Bamboo) | `items[].unitPrice` **obligatorio** |
| `customerCode` opcional | `customerCode` **obligatorio** |
| `sellerId`, `createdBy`, `terminalCode`, `status` | No se mandan: el vendedor de la sucursal toma la pre-orden en BambooERP |
| `orderNo`, `orderDate`, `notes`, `coupons`, `couponDiscount` | Iguales |
| `shippingAddress` | Igual, pero solo con `PAQUETERIA` o `FLETERA` |

Los `payments` son lo que el cliente dice que va a pagar. Son solo informativos: no se registra ningun pago en BambooERP. Si se envian, la suma de `payments[].amount` debe coincidir con el `total` de los items menos `couponDiscount`, con una tolerancia de `0.01`.

Si alguna de estas reglas no se cumple, la API regresa `400` con un mensaje:

```json
{ "message": "La paquetería 3 no está activa o no tiene cobertura en el C.P. 06000." }
{ "message": "pickupWarehouseCode '80104' no es un punto de recolección de la sucursal '801010306'. Consulta GET /api/PreOrdenes/opciones-entrega?branchCode=801010306." }
{ "message": "pickupWarehouseCode solo aplica cuando deliveryMethod es RECOLECCION." }
{ "message": "branchCode es obligatorio cuando se manda pickupWarehouseCode (sucursal que hace el pedido)." }
{ "message": "sellerCode 'X' no corresponde a ningún vendedor activo en ERP-MX." }
```

Cuerpo de la peticion con datos de entrega y pago:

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

La respuesta incluye los mismos datos, como se muestra en [6.3](#63-detalle-de-pre-orden-por-id).

:::note Costo de envio
El `total` no incluye el costo de envio. ERP-MX lo calcula cuando el vendedor guarda la cotizacion, asi que el total de la cotizacion puede quedar arriba de lo que el cliente dijo que pagaria.
:::

#### Almacenes, cupones y numero de pedido

Estos campos los usa la Tienda Online (REGIONES). Todos son opcionales.

**Almacenes.** El cliente no elige un almacen, elige un grupo (`warehouseGroup`). `warehouses[]` lista los almacenes fisicos del grupo y `items[].warehouseCodes` dice desde cuales se puede surtir cada producto. Los codigos son los de Kingdee y tienen que existir en BambooERP. Al convertir la pre-orden, el vendedor solo puede elegir almacenes de esa lista para cada producto.

| Grupo | Almacenes |
| --- | --- |
| `CDMX` | `80103` Cedis Pantaco 105, `80104` Cedis Ceylan, `80105` Cedis Vallejo, `80106` Cedis Pantaco 31, `80107` Cedis Montevideo, `101301` Peru |
| `GDL` | `80108` Almacen Gonzalez Gallo, `80110` Almacen Molina, `80111` Almacen San Martin |
| `CDMX+GDL` | Los 9 |

**Cupones.** El cupon ya viene descontado: `payments` suma `total - couponDiscount`. La API revisa que:

- `couponDiscount` sea la suma de `coupons[].faceValue`.
- No haya mas de un cupon general (`scopeCount` 0) ni mas de uno de productos designados.
- La fecha del pedido (`orderDate`, o el dia en que llega si no se manda) este dentro de `validFrom` y `validUntil`.
- `scopeTotal` (o el `total`) alcance `minTotal` y no sea menor que `faceValue`.
- El folio del cupon no este en otra pre-orden que siga activa. Un cupon de una pre-orden o cotizacion cancelada se puede volver a mandar.

El sistema de origen solo manda el cupon; BambooERP lo crea y lo liquida en Kingdee (ver [6.6](#66-que-pasa-cuando-se-aprueba-la-pre-orden)).

**Numero de pedido.** Si se manda `orderNo`, un segundo envio del mismo pedido regresa `400`. Asi un reintento no duplica la pre-orden.

Cuerpo de la peticion (pedido real de la Tienda Online, recortado):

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

Los items suman `6345`; con el cupon de `100` se pagan `6245`.

Errores posibles:

```json
{ "message": "La suma de payments (6345.00) no cuadra con el total de la pre-orden menos el cupón (6245.00)." }
{ "message": "couponDiscount (50.00) no cuadra con la suma de coupons.faceValue (100.00)." }
{ "message": "El cupón 'vchr2026102700000001' ya está en otra pre-orden que no se ha cancelado." }
{ "message": "El cupón 'vchr2026102700000001' ya había vencido el 2026-10-29 (vigente hasta 2026-10-28)." }
{ "message": "El pedido '20261027001' ya se recibió en la pre-orden GUA1D100845-00012." }
{ "message": "Almacenes que no existen en el catálogo: 99999." }
```

### 6.2 Listar pre-ordenes

Lista las pre-ordenes, opcionalmente filtradas por estatus y/o por el numero de pedido del sistema origen. Los resultados se ordenan por `createdAt` descendente.

```http
GET https://orders-bamboonetapi.ddns.net/api/PreOrdenes?status={status}
GET https://orders-bamboonetapi.ddns.net/api/PreOrdenes?orderNo={orderNo}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | Filtra por estatus (sin distinguir mayusculas). Ejemplo: `PENDIENTE`. Si se omite, regresa todas. |
| `orderNo` | string | No | El `orderNo` que se mando al crear la pre-orden (coincidencia exacta). Regresa esa pre-orden, o una lista vacia `[]` si no existe. Con el `id` se consulta el detalle completo en `6.3`. |

### Respuesta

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

### 6.3 Detalle de pre-orden por id

Obtiene el detalle completo de una pre-orden, incluyendo sus items. Regresa `404` si no existe ninguna pre-orden con el `id` dado.

Ademas de los campos base, **cada item incluye el desglose de existencias por almacen de venta** (almacenes con `sales_enabled = 1`), usando el stock entregable (`deliverable_qty`). Esto refleja la vista "Almacen a surtir (stock)" de la pantalla de cotizacion.

```http
GET https://orders-bamboonetapi.ddns.net/api/PreOrdenes/{id}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `id` | integer | Si | Id de la pre-orden. |

Campos de stock por item:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `stockDisponible` | integer | Stock entregable total sumando todos los almacenes de venta. |
| `cantidadCubierta` | integer | Cuanto de lo pedido se puede cubrir con el stock disponible. |
| `cantidadAgotada` | integer | Cuanto no se puede cubrir (faltante). |
| `estadoSurtido` | string | `CUBIERTA` (un solo almacen lo cubre todo), `DISTRIBUIR` (hay stock suficiente pero repartido), `AGOTADO_PARCIAL` (falta stock) o `SIN_STOCK` (ningun almacen tiene existencia). |
| `almacenes[]` | array | Solo almacenes con stock, ordenados de mayor a menor. |
| `almacenes[].almacenId` | integer | Id del almacen. |
| `almacenes[].almacen` | string | Nombre del almacen. |
| `almacenes[].stockDisponible` | integer | Piezas entregables en este almacen. |
| `almacenes[].cantidadSurtir` | integer | Piezas sugeridas a surtir desde este almacen (reparto greedy). |

Campos de entrega y pago (ver [Entrega, domicilio y pago](#entrega-domicilio-y-pago)). Vienen en `null` o vacios en las pre-ordenes que se crearon sin ellos:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `branchCode` | string | Codigo de la sucursal (`departments.code`). |
| `branchName` | string | Nombre de la sucursal. |
| `sellerCode` | string | Codigo de vendedor en Kingdee; `null` si no se mando. |
| `sellerName` | string | Nombre del vendedor en ERP-MX; `null` si no se mando. |
| `deliveryMethod` | string | `RECOLECCION`, `PAQUETERIA` o `FLETERA`. |
| `deliveryServiceId` | integer | Id del servicio de paqueteria (solo `PAQUETERIA`). |
| `deliveryServiceName` | string | Nombre del servicio, por ejemplo `Entrega a Domicilio`. |
| `fleteraCode` | string | Codigo de la fletera (solo `FLETERA`). |
| `shippingAddress` | object | Domicilio de entrega, con los mismos campos que se enviaron. |
| `payments[]` | array | `method`, `paymentFormId` (`sat_FormaPago.ID`), `amount` y `paymentDate`. |
| `paymentSchedule` | string | Horario o turno. |
| `branchNote` | string | Nota para la sucursal. |
| `orderNo` | string | Numero de pedido en el sistema de origen. |
| `orderDate` | date | Fecha del pedido en el sistema de origen. |
| `warehouseGroup` | string | `CDMX`, `GDL` o `CDMX+GDL`. |
| `warehouseCodes[]` | array de string | Codigos de los almacenes del grupo. |
| `items[].warehouseCodes[]` | array de string | Almacenes desde donde se puede surtir el producto. Vacio = cualquiera. |
| `couponDiscount` | decimal | Descuento total por cupones. |
| `coupons[]` | array | Los campos que se enviaron, mas `kingdeeCode` (folio del cupon en Kingdee, `null` mientras no se crea), `applied` (`true` cuando ya se aplico como pago en la cotizacion) y `cancelled` (`true` si se cancelo la pre-orden o la cotizacion; el folio se puede volver a usar). |

### Respuesta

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

### 6.4 Listar pre-ordenes con detalle (endpoint en ingles)

Lista **todas** las pre-ordenes (opcionalmente filtradas por estatus) con el mismo detalle enriquecido por item que `6.3` (stock por almacen, cantidad cubierta/faltante, estado de surtido y reparto sugerido). El stock de todos los items se resuelve en una sola consulta.

:::info Idioma
Este endpoint esta completamente **en ingles** — ruta, nombres de campos y valores de estado — porque lo revisa el equipo de China. Los demas endpoints de pre-ordenes se mantienen en espanol. Se sirve en una ruta absoluta (`/api/preorders/detail`), fuera del prefijo `/api/PreOrdenes`.
:::

```http
GET https://orders-bamboonetapi.ddns.net/api/preorders/detail?status={status}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | Filtra por estatus en **ingles**: `PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`. Si se omite, regresa todas. |

Campos por item (equivalentes en ingles de los campos en espanol de `6.3`):

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `availableStock` | integer | Stock entregable total en todos los almacenes de venta. |
| `coveredQuantity` | integer | Cuanto de lo pedido se puede cubrir. |
| `shortageQuantity` | integer | Cuanto no se puede cubrir (faltante). |
| `fulfillmentStatus` | string | `COVERED`, `DISTRIBUTE`, `PARTIALLY_COVERED` u `OUT_OF_STOCK`. |
| `warehouses[]` | array | Solo almacenes con stock, ordenados de mayor a menor. |
| `warehouses[].warehouseId` | integer | Id del almacen. |
| `warehouses[].warehouse` | string | Nombre del almacen. |
| `warehouses[].availableStock` | integer | Piezas entregables en este almacen. |
| `warehouses[].quantityToFulfill` | integer | Piezas sugeridas a surtir desde este almacen (reparto greedy). |

El `status` de la pre-orden tambien se regresa en ingles: `PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`.

Los campos de entrega, pago, almacenes y cupones de `6.3` (incluidos `orderNo`, `warehouseGroup`, `warehouseCodes`, `couponDiscount`, `coupons[]` e `items[].warehouseCodes`) se regresan con los mismos nombres, con estos valores traducidos:

- `deliveryMethod`: `PICKUP` (`RECOLECCION`), `PARCEL` (`PAQUETERIA`) o `FREIGHT` (`FLETERA`).
- `payments[].method`: `CASH`, `CREDIT_CARD`, `DEBIT_CARD`, `TRANSFER` o `CASH_DEPOSIT`.

### Respuesta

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

### 6.5 Opciones de entrega

Regresa lo que el cliente puede elegir cuando la pre-orden se envia. Usa los mismos filtros que la pantalla de cotizacion de ERP-MX:

- `paqueterias[]`: servicios de paqueteria activos que cubren el codigo postal. `id` es el valor que se manda en `deliveryServiceId`.
- `fleteras[]`: fleteras. `code` es el valor que se manda en `fleteraCode`.
- `cedis[]`: almacenes donde se puede recoger un pedido de sucursal. Son los que la cotizacion del ERP-MX ofrece para surtir (incluido Peru `101301`), mas todos los CEDIS habilitados. Con `branchCode`, la lista exacta de esa sucursal, que puede incluir su almacen propio. Sin el, o si la sucursal no tiene almacenes ligados, los almacenes que comparten las sucursales mas los CEDIS. `code` es el valor que se manda en `pickupWarehouseCode`.

```http
GET https://orders-bamboonetapi.ddns.net/api/PreOrdenes/opciones-entrega?postalCode={postalCode}&branchCode={branchCode}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `postalCode` | string | No | Codigo postal de entrega. Si se omite, `paqueterias` regresa vacio y solo se regresan las `fleteras`. |
| `branchCode` | string | No | Sucursal del pedido (`departments.code`). Regresa en `cedis[]` sus almacenes de recoleccion. Si no existe: 400 con `message`. |

### Respuesta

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

### 6.6 Que pasa cuando se aprueba la pre-orden

Cuando el vendedor aprueba la pre-orden en ERP-MX ("Aprobar y crear cotizacion"), la cotizacion se crea con:

- **Sucursal:** la de `branchCode`. Si no viene, la del vendedor. Los almacenes que se ofrecen para surtir son los de esa sucursal.
- **Forma de entrega:**
  - `RECOLECCION` pasa a la forma 1, sin domicilio. Con `pickupWarehouseCode`, el comentario y la bitacora de la cotizacion dicen "Recoleccion en CEDIS ..." y ese CEDIS se propone primero para surtir.
  - `PAQUETERIA` pasa a la forma 2. El domicilio se guarda como domicilio del cliente con el servicio de paqueteria.
  - `FLETERA` pasa a la forma 3. El domicilio se guarda como domicilio del cliente con la fletera.
- **Almacenes:** si el producto trae `warehouseCodes`, el vendedor solo puede surtirlo de esos almacenes.
- **Comentario:** los pagos, los cupones, el horario y la nota para la sucursal van al comentario de la cotizacion. No se crea ningun pago por `payments`.
- **Costo de envio:** lo calcula ERP-MX cuando se guarda la cotizacion.

Si la pre-orden trae **cupones**:

1. Se crea **una sola cotizacion**, aunque los almacenes sean de distintas ciudades.
2. Cuando se vinculan los pagos de la cotizacion y pasa a estatus "pago sin procesar" (29), ERP-MX crea el cupon en Kingdee (`CreateGiftTicket`, tipo `LQLX003`, vigencia de 60 dias desde ese dia), lo publica al cliente (`CreateTicketsPublish`) y lo registra como un pago de la cotizacion por su `faceValue`.
3. Al generar la venta, el cupon se consume en Kingdee (`CreateTicketsReturn`), igual que los cupones de garantia.

Desde ese momento `GET /api/PreOrdenes/{id}` regresa el folio de Kingdee en `coupons[].kingdeeCode` y `applied: true`.

Si se cancela la pre-orden, o la cotizacion completa antes de generar la venta, el cupon tambien se cancela: si ya existia en Kingdee se devuelve (`CreateTicketsReturn`) y su pago en la cotizacion se rechaza. Desde ahi `GET` regresa `cancelled: true`, y BambooERP se lo informa al sistema de origen como `UNUSED` para que el cliente lo pueda volver a usar.

### 6.7 Estatus de las pre-ordenes (endpoint en ingles)

Donde va cada pre-orden de la Tienda Online dentro de Bamboo, desde que llega hasta que se recolecta:

- la pre-orden misma (`PENDING`, `TAKEN`, `CONVERTED`, `CANCELLED`, con el motivo de cancelacion);
- las **cotizaciones** en que se convirtio cuando el vendedor la tomo (una por ciudad cuando los almacenes estan en ciudades distintas);
- por cada cotizacion, cada **almacen** que la surte, con su etapa, sus fechas y los SKU y piezas que surte.

Esta pensado para consultarse cada cierto tiempo: pedir las pre-ordenes que cambiaron desde la ultima consulta (`updatedSince`) o una lista de numeros de pedido (`orderNo`).

```http
GET https://orders-bamboonetapi.ddns.net/api/preorders/status?orderNo={orderNo}&updatedSince={updatedSince}&page=1&pageSize=100
```

:::note En pruebas
Desde el 2026-12-07 solo esta publicado en la API de pruebas (`http://pfconexionlinkbits.ddns.net:50780`).
:::

Llave de lectura (`X-API-Key`), como los demas endpoints de consulta. Sin filtros regresa todas las pre-ordenes, de la mas nueva a la mas vieja, por paginas.

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `orderNo` | string | No | Numeros de pedido de la Tienda Online (`orderNo` de `6.1`), separados por comas. Hasta 500. |
| `folio` | string | No | Folios de pre-orden de Bamboo, separados por comas. Hasta 500. |
| `status` | string | No | `PENDING`, `TAKEN`, `CONVERTED` o `CANCELLED`. |
| `updatedSince` | datetime | No | Solo pre-ordenes con algun movimiento en Bamboo desde ese momento, hora de la Ciudad de Mexico (p. ej. `2026-12-07T09:00:00`). Abajo se explica que cuenta como movimiento. |
| `startDate`, `endDate` | date | No | Pre-ordenes creadas en ese rango. Una fecha sin hora cubre el dia completo. |
| `page` | integer | No | Pagina, desde `1`. Default `1`. |
| `pageSize` | integer | No | De `1` a `500`. Default `100`. |

Errores: `400` con `{ "message": "..." }` si `status`, `page`, `pageSize` o las fechas no son validos.

**Que cuenta como movimiento para `updatedSince`:** la pre-orden se creo, cambio o se cancelo; una de sus cotizaciones cambio; un almacen la recibio, empezo o termino el surtido, la validacion de Seguridad o el empaque; o se escribio algo en la bitacora de la cotizacion (ahi es donde Bamboo fecha la guia y la recoleccion). Las mismas fechas dan `lastActivityAt`. Conviene guardar el `asOf` de cada respuesta y mandarlo como el siguiente `updatedSince`.

#### Pre-orden

| Campo | Descripcion |
| --- | --- |
| `asOf` | Momento en que se leyeron los datos (hora de la Ciudad de Mexico, con su desfase). |
| `page`, `pageSize`, `totalRecords`, `totalPages` | Paginado. `totalRecords` cuenta todas las pre-ordenes del filtro. |
| `preOrders[].id`, `folio` | Id y folio de la pre-orden en Bamboo. |
| `preOrders[].orderNo`, `orderDate` | Numero y fecha del pedido en la Tienda Online, como se mandaron. |
| `preOrders[].customerCode`, `branchCode` | Como se mandaron. |
| `preOrders[].deliveryMethod` | `PICKUP`, `PARCEL` o `FREIGHT`. |
| `preOrders[].status` | `PENDING` (espera a un vendedor), `TAKEN`, `CONVERTED` (ya es cotizacion) o `CANCELLED`. |
| `preOrders[].cancelledAt`, `cancelReason` | Cuando y por que se cancelo en Bamboo. `null` si no se cancelo. |
| `preOrders[].fulfillmentStage` | Resumen de todo el pedido: la etapa **menos avanzada** entre los almacenes de sus cotizaciones (el pedido esta completo cuando dice `COLLECTED`). `null` mientras no tiene cotizacion. `CANCELLED` si se cancelo la pre-orden o todas sus cotizaciones. |
| `preOrders[].lastActivityAt` | Ultimo movimiento que Bamboo registro para la pre-orden. |

#### Cotizaciones

| Campo | Descripcion |
| --- | --- |
| `quotations[].quotationFolio` | Folio de la cotizacion en Bamboo (p. ej. `2612-00370`). |
| `quotations[].city` | Ciudad para la que se separo (`CDMX`, `GDL`, `MTY`...). `null` si la pre-orden quedo en una sola cotizacion. |
| `quotations[].status` | `PENDING_PAYMENT_VALIDATION` (Finanzas no ha validado el pago; ningun almacen la trabaja todavia), `PAYMENT_VALIDATED` (ya se mando a los almacenes) o `CANCELLED`. Cualquier otro estatus sale como `OTHER`. |
| `quotations[].statusRaw` | Nombre del estatus en Bamboo, en espanol, como lo muestra el ERP. |
| `quotations[].lastActivityAt` | Ultimo movimiento de esa cotizacion. |

#### Almacenes

Uno por almacen que surte la cotizacion. Antes de que se valide el pago la cotizacion normalmente todavia no tiene almacenes.

| Campo | Descripcion |
| --- | --- |
| `warehouses[].warehouseCode`, `warehouseName` | Almacen (mismo codigo que en Kingdee). |
| `warehouses[].stage` | Etapa de ese almacen (tabla de abajo). |
| `warehouses[].statusId`, `statusRaw` | Estatus de Bamboo de ese almacen, en espanol, como lo muestra el ERP. Sirven cuando `stage` es `OTHER`. |
| `warehouses[].assignedAt` | Cuando el almacen recibio el pedido. |
| `warehouses[].pickingStartedAt`, `pickedAt` | Inicio y fin del surtido. |
| `warehouses[].securityCheckedAt` | Fin de la validacion de Seguridad despues del surtido. |
| `warehouses[].packingStartedAt`, `packedAt` | Inicio y fin del empaque. |
| `warehouses[].boxes` | Cajas empacadas, si se registraron. |
| `warehouses[].items[]` | `sku` y `quantity` que surte ese almacen. |

No todos los almacenes pasan por todos los pasos (un pedido de recoleccion no se empaca, por ejemplo), asi que algunas fechas se quedan en `null`.

| `stage` | Estatus de Bamboo (`statusRaw`) |
| --- | --- |
| `WAITING_PAYMENT_VALIDATION` | El pago de la cotizacion todavia no se valida |
| `WAITING_PICKING` | Sin procesar, Pago Validado, Pago sin proceso, Surtido sin proceso |
| `OUT_OF_STOCK` | Agotados, Por llegar, Agotados y por llegar |
| `IN_PICKING` | Surtido en proceso, Resurtido |
| `PICKED` | Surtido |
| `IN_SECURITY_CHECK` | Validar..., Validar incidencia |
| `SECURITY_CHECKED` | Validado por Seguridad |
| `IN_PACKING` | Empacado... (en proceso) |
| `PACKED` | Empacado Finalizado |
| `IN_SHIPPING_LABEL` | Guia... (en proceso) |
| `SHIPPING_LABEL_READY` | Guia Generada, Guia Pegada |
| `READY_FOR_COLLECTION` | Pendientes Recolectar (fletera, entrega, recoleccion o paqueteria) |
| `NOT_SENT`, `SENT`, `RECEIVED` | Sin enviar, Enviado, Recibido |
| `COLLECTED` | Recolectado, Recolectado Local |
| `CANCELLED` | Cancelado |
| `OTHER` | Cualquier otro estatus; ver `statusRaw` |

### Respuesta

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

## 7. Ventas (endpoint en ingles)

Consulta detallada de las ventas registradas en BambooERP: cabecera, cliente, totales, facturacion, el detalle renglon por renglon y el estatus de cada almacen.

:::info Idioma
Esta API esta completamente **en ingles** — rutas, nombres de campos y valores de estado — porque la maneja el equipo de China, igual que `6.4`. Los demas endpoints se mantienen en espanol.
:::

### Como se modela una venta

Una venta se guarda en `quotation` (cabecera, totales y **estatus general**) y su detalle en `quotation_detail`, donde cada renglon guarda el almacen que lo surte.

- Mientras la venta esta en **cotizacion**, ese estatus general es el unico que existe: `isQuotation` es `true` y `warehouses[]` regresa vacio.
- Al validarse la cotizacion, **la orden se divide y cada almacen guarda su propio estatus**. En ese momento `isQuotation` pasa a `false` y `warehouses[]` trae el estatus vigente de cada uno.

En la practica, las ventas que aun no se dividen estan en estatus `Sin procesar` y las ya divididas en `Pago Validado`, pero `isQuotation` se calcula por la existencia real de ordenes por almacen, no por el nombre del estatus.

Cada estatus se regresa por duplicado:

| Campo | Descripcion |
| --- | --- |
| `statusRaw` | Nombre del estatus tal cual esta en BambooERP (en espanol). Sirve para rastrear el valor original. |
| `status` | Ese mismo valor normalizado a las etapas en ingles de abajo. |

**Valores posibles de `status`:**

| Valor | Significado |
| --- | --- |
| `IN_QUOTATION` | Aun en cotizacion |
| `SENT_TO_CEDIS` | Pago procesado, se mando a surtir al CEDIS |
| `IN_PICKING` | En proceso de surtido |
| `IN_PACKING_OR_REVIEW` | En proceso de empacado o revision |
| `IN_SHIPPING_LABEL` | En proceso de guias de envio |
| `DELIVERED` | Recolectado o entregado |
| `CANCELLED` | Cancelado |
| `UNKNOWN` | Estatus sin mapear |

### Sucursal y departamento

La venta llega a su sucursal a traves de su departamento:

```text
quotation.DepartamentoId -> departments.id
departments.branchId     -> starnet_branches.id
```

Filtra con `branchCode` en `7.1`, usando `starnet_branches.code` (por ejemplo `801.10.02` para Sucursal Florida). Una sucursal agrupa varios departamentos, asi que `801.01.01` (REGIONES) cubre juntas las ventas de Oficina, Rutas, Region Noreste y AEK.

El listado regresa `branchCode` y `branch` (nombre). El detalle regresa un objeto `branch` y el `department` del que proviene:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `branch.branchId` | integer | Id de la sucursal (`starnet_branches.id`). |
| `branch.code` | string | Codigo de la sucursal — el valor que toma el filtro `branchCode`. Ejemplo: `801.10.02` |
| `branch.name` | string | Nombre de la sucursal. Ejemplo: `Sucursal Florida` |
| `department.departmentId` | integer | Id del departamento (`departments.id`). |
| `department.code` | string | Codigo del departamento. Ejemplo: `801010302` |
| `department.name` | string | Nombre del departamento. |
| `department.zone` | string | Zona a la que pertenece. Ejemplo: `CDMX`, `GDL`, `MTY` |

:::note
Algunas ventas no resuelven sucursal: o no tienen departamento, o apuntan a un id de departamento que ya no existe en `departments`. En esos casos `branch` y `department` regresan `null`.
:::

### Vendedor y pagos

El vendedor que registro la venta sale de `quotation.usuarioId` con el join contra `catUsers`. El listado regresa `sellerId` y `seller` (nombre completo); el detalle regresa un objeto `seller` con codigo, correo y usuario.

El detalle tambien regresa `payments[]`, los pagos registrados contra la venta con su forma de pago. La relacion es:

```text
quotation.id                     -> rel_quotes_to_payments.Quote_id
rel_quotes_to_payments.VoucherId -> Payments.Id
```

:::note
El pago viaja en `VoucherId`, no en `payment_id`. Las filas con `VoucherId = 0` son placeholders sin pago y se omiten.
:::

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `payments[].paymentId` | integer | Id del pago (`Payments.Id`). |
| `payments[].folio` | string | Folio del pago. Ejemplo: `PAY-0726-000010` |
| `payments[].paymentDate` | datetime | Fecha del pago. |
| `payments[].amount` | decimal | Monto de este pago. |
| `payments[].paymentFormCode` | string | Codigo SAT de la forma de pago (`sat_FormaPago.vchCode`). Ejemplo: `03` |
| `payments[].paymentForm` | string | Nombre de la forma de pago. Ejemplo: `Transferencia electronica de fondos` |
| `payments[].statusRaw` | string | Estatus del pago tal cual esta en BambooERP (en espanol). |
| `payments[].status` | string | `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` o `UNKNOWN`. |
| `payments[].reference` | string | Referencia bancaria, cuando se registro. |
| `payments[].paymentType` | string | Tipo de pago tal cual se guarda. Ejemplo: `payment` |
| `payments[].createdAt` | datetime | Cuando se ligo el pago a la venta. |

Una venta puede traer varios pagos con formas distintas — por ejemplo una transferencia, varios saldos a favor y efectivo en la misma venta. `totals.paymentsTotal` suma `payments[].amount`.

:::warning
`paymentsTotal` **no** tiene por que coincidir con `total`: una venta puede quedar parcialmente pagada o traer pagos registrados por encima de su total. No lo uses para dar por liquidada una venta.
:::

### 7.1 Listar ventas

Lista paginada de ventas, ordenadas de la mas reciente a la mas antigua. Cada venta trae su estatus general y, si ya se valido la cotizacion, el estatus de la orden de cada almacen.

```http
GET https://orders-bamboonetapi.ddns.net/api/sales
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `startDate` | date | No | Limite inferior de la fecha de venta. Ejemplo: `2026-07-01` |
| `endDate` | date | No | Limite superior de la fecha de venta. Si se manda sin hora, se incluye el dia completo. |
| `customerCode` | string | No | Codigo de cliente exacto. Ejemplo: `SLP2A101255` |
| `folio` | string | No | Coincidencia parcial del folio. Ejemplo: `2607-` |
| `statusId` | integer | No | Estatus **general** de la venta (`quotation.status_id`). Solo toma 5 valores — ver el aviso de abajo. |
| `warehouseStatusId` | integer | No | Estatus de las **ordenes por almacen**: deja las ventas donde al menos un almacen esta hoy en ese estatus. Ejemplo: `21` (Recolectado) |
| `warehouseId` | integer | No | Solo ventas con renglones surtidos por ese almacen. |
| `branchCode` | string | No | Codigo de sucursal (`starnet_branches.code`). Ejemplo: `801.10.02` (Sucursal Florida) |
| `onlyQuotations` | boolean | No | `true` deja unicamente las ventas que siguen en cotizacion. |
| `deliveryMethod` | string | No | `PICKUP` (el cliente recoge), `PARCEL` (paqueteria, incluye la entrega local LinkBits) o `FREIGHT` (fletera). No distingue mayusculas; cualquier otro valor regresa `400`. |
| `includePayments` | boolean | No | `true` agrega `payments[]` y `paymentsTotal` a cada venta del listado. Default `false`. |
| `page` | integer | No | Numero de pagina. Default `1`. |
| `pageSize` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

:::warning `statusId` no es la etapa de surtido
`quotation.status_id` solo guarda 5 valores: `1` Sin procesar, `27` Pago Validado, `23` Cancelado, `28` Pago no valido y `29` Pago sin proceso.

Las etapas de surtido — `21` Recolectado, `18` Guia Generada, `15` Empacado Finalizado y las demas — viven en las **ordenes por almacen**, asi que `statusId=21` siempre regresa 0 ventas. Usa `warehouseStatusId=21` en su lugar.
:::

:::info `deliveryMethod`
Cada venta regresa su `deliveryMethod`, con la misma regla que BambooERP: primero fletera (`IsFletera = 1`), luego paqueteria (`is_deliver = 1`) y si no, recoleccion. Una cotizacion que todavia no tiene forma de entrega cuenta como `PICKUP`; para ver solo recolecciones que ya avanzan, combinalo con `statusId=27` (Pago Validado) o `warehouseStatusId`.
:::

Por default el listado **no** incluye los pagos, porque cuestan una consulta extra por pagina. Pidelos con `includePayments=true` y cada venta gana `payments[]` (los mismos campos del detalle) mas `paymentsTotal`. El endpoint de detalle siempre los regresa.

Ejemplo con filtros:

```http
GET https://orders-bamboonetapi.ddns.net/api/sales?startDate=2026-07-01&endDate=2026-07-31&pageSize=50
GET https://orders-bamboonetapi.ddns.net/api/sales?branchCode=801.01.01&startDate=2026-05-01&endDate=2026-06-01&warehouseStatusId=21&includePayments=true
GET https://orders-bamboonetapi.ddns.net/api/sales?deliveryMethod=PICKUP&branchCode=801.10.02&startDate=2026-11-01
```

:::note
Todos los filtros viajan en el **query string**. Este es un `GET`: los filtros enviados como cuerpo JSON se ignoran y la peticion regresa como si no llevara filtros.
:::

### Respuesta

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

### 7.2 Detalle de venta

Obtiene el detalle completo de una venta por folio. Regresa `404` si no existe ninguna venta con ese folio.

Ademas de la cabecera y el detalle completo, `warehouses[]` resume cada orden por almacen (estatus, piezas, renglones e importe que le tocan) y cada item indica el almacen que lo surte junto con el estatus de esa orden.

```http
GET https://orders-bamboonetapi.ddns.net/api/sales/{folio}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folio` | string | Si | Folio de la venta. Ejemplo: `2607-00037` |

`deliveryMethod` regresa `PICKUP`, `PARCEL` o `FREIGHT`, con la misma regla que el filtro `deliveryMethod` de `7.1`.

Totales:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `units` | integer | Piezas sumadas de los renglones de producto. |
| `totalLines` | integer | Numero de renglones del detalle (productos y servicios). |
| `productsSubtotal` | decimal | Suma de los renglones de producto. |
| `servicesTotal` | decimal | Suma de los renglones de servicio (envio, flete, etc.). |
| `lineDiscount` | decimal | Descuento sumado de los renglones. |
| `paymentsTotal` | decimal | Suma de `payments[].amount` — lo realmente pagado. |
| `deliveryTotal` | decimal | Columna `total_deliver` de `quotation`. |
| `assuredTotal` | decimal | Columna `total_of_assured` de `quotation`. |
| `freightCarrierTotal` | decimal | Columna `total_fletera` de `quotation`. |
| `total` | decimal | Total con el que cierra la venta (columna `total`). |
| `initialTotal` | decimal | Total antes de modificaciones (columna `total_initial`). |
| `hasDiscount` | boolean | Si la venta trae descuento. |

Campos por almacen:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `warehouses[].warehouseId` | integer | Id del almacen. |
| `warehouses[].warehouse` | string | Nombre del almacen. |
| `warehouses[].statusRaw` | string | Estatus de esa orden tal cual esta en BambooERP. |
| `warehouses[].status` | string | Ese mismo estatus normalizado en ingles. |
| `warehouses[].assignedAt` | datetime | Cuando se asigno la orden al almacen. |
| `warehouses[].units` | integer | Piezas que surte este almacen. |
| `warehouses[].totalLines` | integer | Renglones que surte este almacen. |
| `warehouses[].amount` | decimal | Importe de esos renglones. |

Campos por item:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `items[].productCode` | string | Codigo interno del producto. |
| `items[].sku` | string | SKU del producto. |
| `items[].product` | string | Nombre del producto. |
| `items[].quantity` | integer | Cantidad pedida. |
| `items[].unitPrice` | decimal | Precio unitario. |
| `items[].discount` | decimal | Descuento aplicado al renglon. |
| `items[].amount` | decimal | Importe del renglon (`quantity * unitPrice`). |
| `items[].isService` | boolean | `true` en renglones de servicio como envio o flete. |
| `items[].warehouseId` | integer | Almacen que surte el renglon (`null` en servicios). |
| `items[].warehouse` | string | Nombre del almacen. |
| `items[].warehouseStatus` | string | Estatus de esa orden por almacen (`null` mientras sigue en cotizacion). |
| `items[].notes` | string | Notas del renglon. |

### Respuesta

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

## 8. Pagos (endpoint en ingles)

Registra pagos en BambooERP (`Payments`), la misma tabla que escribe el ERP cuando se sube un comprobante. Tambien expone un endpoint de lectura para recuperar el pago por id.

:::info Idioma
Esta API esta completamente **en ingles** — rutas, nombres de campos y valores de estado — porque la maneja el equipo de China, igual que `6.4` y `7`. Los demas endpoints se mantienen en espanol.
:::

### Como se registra un pago

El pago se crea **pendiente de validacion**: estatus `4` (PENDIENTE) y todavia sin monto. El monto y el estatus final (`29` Valido / `30` Rechazado) los asigna despues quien lo valida dentro del ERP. Aun asi puedes mandar `amount` desde el alta, y `statusId` si necesitas cambiar el valor por defecto.

Hay dos cosas que hace la base de datos por si sola, asi que **no** van en la peticion:

| Lo hace | Que hace |
| --- | --- |
| Trigger `trg_GenerarFolioPayments` | Genera el `folio` con formato `PAY-MMYY-NNNNNN`, consecutivo por mes. Por eso el `folio` no se manda en el body. |
| Trigger `trg_AfterInsert_Payments_InsertRelation` | Relaciona el pago con la venta en `rel_quotes_to_payments` cuando se manda `saleFolio`. |

:::warning Mandar `saleFolio` mueve la venta
Cuando el pago se relaciona con una venta, la base de datos tambien mueve esa venta a estatus `29`. Omite `saleFolio` si solo quieres registrar el pago sin tocar la venta.
:::

La empresa receptora tampoco se manda: se deriva de la cuenta bancaria.

```text
bankId -> bancos.id
bancos.id_origen -> origen_cuenta.id   (accountId en la respuesta)
```

Cada estatus se regresa por duplicado, igual que en `7`: `statusRaw` es el valor tal cual esta en BambooERP (en espanol) y `status` es ese mismo valor normalizado a `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` o `UNKNOWN`.

### Campos de Kingdee

El pago puede traer los campos del documento de recarga de Kingdee (充值单). Seis de ellos ya salen de lo que el pago guarda hoy y **no** se mandan: se derivan de los catalogos de BambooERP. El resto son identificadores propios de Kingdee, y como Bamboo no tiene catalogo contra el cual resolverlos, se guardan en `Payments` tal cual llegan.

| Campo Kingdee | Campo del body | De donde sale |
| --- | --- | --- |
| `FBillNo` (单据编号) | `kingdeeBillNo` | Se manda. No sustituye a `folio`, que lo sigue generando la base de datos. |
| `FDate` (单据日期) | — | `paymentDate` |
| `FBizOrgId` / `FBizOrg` (业务组织) | `bizOrgId` / `bizOrgCode` | Se manda |
| `FSETTLEORGID` / `FSETTLEORG` (结算组织) | `settleOrgId` / `settleOrgCode` | Se manda |
| `FBranchID` / `Fbranch` (充值门店) | — | `departmentId` → `departments.branchId` → `starnet_branches.id` / `.code` |
| `FSalerID` / `FSaler` (业务员) | — | `sellerId` → `catUsers.code_seller`, guardado como `kingdeeId_kingdeeCode_branchId` |
| `FCashierID` / `FCashier` (收银员) | `cashierId` / `cashierCode` | Se manda. Es el cajero de Kingdee, que no necesariamente es `uploadedById`. |
| `FCustomerID` / `FCustomer` (客户) | — | `customerCode` → `customers.customer_id` / `customer_code` |
| `FSETTLECURRENCYID` / `FSETTLECURRENCY` (结算币别) | `settleCurrencyId` / `settleCurrencyCode` | Se manda |
| `FNote` (备注) | — | `comentary` |
| `FCardID` / `FCard` (卡号) | `cardId` / `cardNumber` | Se manda |
| `FMemberID` / `FMember` (会员卡号) | `memberId` / `memberCardNumber` | Se manda |
| `FAccountID` / `FAccount` (账户) | `kingdeeAccountId` / `kingdeeAccountCode` | Se manda. Es la cuenta de Kingdee, no el `accountId` de la respuesta, que es la empresa receptora. |
| `FRechargeAmount` (充值金额) | `rechargeAmount` | Se manda. Es lo que se abona a la tarjeta, a diferencia de `amount`, que es lo que se cobro. |
| `FReceiveTypeID` / `FReceiveType` (收款方式) | `receiveTypeId` / `receiveTypeCode` | Se manda. Es la forma de cobro de Kingdee, independiente de `paymentFormId` (la forma de pago del SAT). |
| `FReceiveCurrencyID` / `FReceiveCurrency` (收款币别) | `receiveCurrencyId` / `receiveCurrencyCode` | Se manda. Por defecto toma la moneda de liquidacion. |
| `FReceiveAmt` (收款金额) | — | `amount` |
| `FExchangeRate` (汇率) | `exchangeRate` | Se manda. Por defecto `1` mientras ambas monedas coincidan; **obligatorio cuando difieren**, porque BambooERP no tiene tabla de tipo de cambio. |

Todos son opcionales, asi que el body que ya manda el ERP sigue funcionando sin cambios. La respuesta incluye el bloque `kingdee` con el documento armado y los nombres `F*` escritos exactamente como los espera Kingdee (es la unica parte de la API que no va en `camelCase`).

### 8.1 Registrar pago

```http
POST https://orders-bamboonetapi.ddns.net/api/payments
```

| Campo | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `customerCode` | string | Si | Cliente al que pertenece el pago (`customers.customer_code`). Max 50 caracteres. |
| `bankId` | integer | Si | Cuenta bancaria donde se deposito (`bancos.id`). Debe existir y no estar deshabilitada. |
| `paymentFormId` | integer | Si | Forma de pago (`sat_FormaPago.ID`). Ejemplo: `3` = transferencia. |
| `uploadedById` | integer | Si | Usuario que registra el pago (`catUsers.idUsuario`). |
| `paymentDate` | date | No | Fecha del pago. Por defecto la fecha de hoy. |
| `amount` | decimal | No | Monto. Debe ser mayor a cero cuando se manda. Se deja vacio hasta la validacion, igual que en el ERP. |
| `reference` | string | No | Referencia bancaria de la transferencia o deposito. Max 250 caracteres. |
| `paymentType` | string | No | `payment` (default), `credit` o `advance`. |
| `paymentFilePath` | string | No | Ruta del archivo del comprobante. Max 250 caracteres. |
| `saleFolio` | string | No | Folio de la venta a la que se aplica el pago (`quotation.billCode`). Ver la advertencia de arriba. |
| `sellerId` | integer | No | Vendedor al que se acredita el pago (`catUsers.idUsuario`). |
| `departmentId` | integer | No | Sucursal a la que pertenece el pago (`departments.id`). Por defecto la sucursal de `uploadedById`. |
| `statusId` | integer | No | Estatus con el que se crea el pago (`catEstatus.idEstatus`). Por defecto `4` (PENDIENTE). |
| `comentary` | string | No | Comentario. Max 1500 caracteres. |
| `observations` | string | No | Observaciones. Max 500 caracteres. |

Mas los campos de Kingdee descritos arriba, todos opcionales: `kingdeeBillNo`, `bizOrgId`, `bizOrgCode`, `settleOrgId`, `settleOrgCode`, `cashierId`, `cashierCode`, `kingdeeAccountId`, `kingdeeAccountCode`, `receiveTypeId`, `receiveTypeCode`, `settleCurrencyId`, `settleCurrencyCode`, `receiveCurrencyId`, `receiveCurrencyCode`, `exchangeRate`, `cardId`, `cardNumber`, `memberId`, `memberCardNumber` y `rechargeAmount`.

Body de la peticion:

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

Respuesta — `201 Created`. Regresa el pago tal cual quedo guardado, incluyendo el `folio` que genero la base de datos.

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

#### `kingdeeSales`: el folio de la venta en Kingdee

Las ventas contra las que se aplico el pago salen de `PaymentApplications`, y el folio del documento que se genero en Kingdee vive en una de dos tablas, segun `isPOS`:

| `isPOS` | Tabla | Se busca por | Folio |
| --- | --- | --- | --- |
| `0` | `kingdee_sales_invoices` | `id = SaleId` | `bill_code`. Ejemplo: `XSCKD100949` |
| `1` | `KingDeeSalesPOS` | `Id = SaleId` | `Folio`. Ejemplo: `10040002604109633` |

Es una **lista**, no un campo unico: un mismo pago se puede repartir entre varias ventas. El pago `PAY-0526-000011`, por ejemplo, esta aplicado a tres facturas (`XSCKD100949`, `XSCKD100955`, `XSCKD100950`), cada una con su propio `amountApplied`.

:::note `saleId: 0` significa que la venta todavia no existe en Kingdee
El pago ya esta aplicado, pero la venta no se ha generado del lado de Kingdee, asi que `folio` regresa en `null`. La aplicacion se publica de todas formas en lugar de omitirse, para distinguirla de un pago que nunca se aplico — ese regresa `kingdeeSales` vacio.
:::

Todas las referencias se validan contra BambooERP antes de insertar el pago. Si alguna no existe, no se escribe nada y la API regresa `400` con el motivo:

```json
{ "message": "Customer 'NO-EXISTE' not found." }
```

| Caso | Mensaje |
| --- | --- |
| Cliente no encontrado | `Customer '{customerCode}' not found.` |
| Cuenta bancaria no encontrada | `Bank account {bankId} not found.` |
| Cuenta bancaria deshabilitada | `Bank account {bankId} is disabled.` |
| Forma de pago no encontrada | `Payment form {paymentFormId} not found.` |
| Usuario, vendedor, departamento o estatus no encontrado | `{Entidad} {id} not found.` |
| Folio de venta no encontrado | `Sale '{saleFolio}' not found.` |
| Tipo de pago invalido | `paymentType must be one of: payment, credit, advance.` |
| Monedas distintas sin tipo de cambio | `exchangeRate is required when settleCurrencyCode and receiveCurrencyCode differ.` |

### 8.2 Consultar pago

Obtiene un pago por id, con la misma estructura de la respuesta anterior. Regresa `404` si no existe un pago con ese id.

```http
GET https://orders-bamboonetapi.ddns.net/api/payments/{id}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `id` | integer | Si | Id del pago (`Payments.Id`). Ejemplo: `34076` |

### 8.3 Listar pagos por estatus

Listado paginado de pagos, del mas nuevo al mas viejo. El estatus se **filtra y se publica en ingles**, nunca con el nombre en espanol que BambooERP guarda en `catEstatus`.

```http
GET https://orders-bamboonetapi.ddns.net/api/payments
```

| `status` | `catEstatus` | Que es |
| --- | --- | --- |
| `VALID` | `29` Valido | Pago validado |
| `REJECTED` | `30` Rechazado | Pago rechazado |
| `PENDING` | `4` PENDIENTE | Registrado, todavia sin revisar — es el estatus con el que nace un pago |
| `IN_PROCESS` | `17` EN PROCESO | En proceso de validacion |
| `CANCELLED` | `8` CANCELADO | Cancelado |

Se pueden pedir varios a la vez separados por coma. Si se omite `status`, entran todos.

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

:::note Dos folios de venta, dos filtros
`saleFolio` es la venta de BambooERP — la que se publica en la respuesta como `saleFolio`. `kingdeeSaleFolio` es el documento generado en Kingdee — el que aparece en `kingdeeSales[].folio`. Son identificadores distintos de la misma operacion comercial, por eso cada uno tiene su propio filtro.

Combinar `kingdeeSaleFolio` con `kingdeeSaleStartDate`/`kingdeeSaleEndDate` exige que **la misma venta** cumpla ambas condiciones: un pago repartido entre varias facturas no entra por tener el folio en una y la fecha en otra.
:::

:::note Tres rangos de fecha, tres fechas distintas
`startDate`/`endDate` filtran por **cuando se hizo el pago**, `saleStartDate`/`saleEndDate` por **cuando se registro la venta en BambooERP**, y `kingdeeSaleStartDate`/`kingdeeSaleEndDate` por **cuando se facturo la venta en Kingdee**. Son independientes y se combinan con AND, asi que se puede pedir los pagos cobrados en agosto de ventas facturadas en Kingdee en mayo.

El rango `kingdeeSale*` consulta `PaymentApplications`, `kingdee_sales_invoices` y `KingDeeSalesPOS`. En un ambiente sin esas tablas ese filtro falla; el resto del endpoint no las toca.
:::

:::note Un estatus mal escrito es un error, no una pagina vacia
Un valor fuera de la tabla regresa `400` con la lista de los validos, para que un typo no se lea como "no hay ninguno":

```json
{ "message": "Unknown status: RECHAZADO. status must be one of: VALID, REJECTED, PENDING, IN_PROCESS, CANCELLED." }
```
:::

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | Uno o varios estatus en ingles, separados por coma. Ejemplo: `REJECTED,IN_PROCESS` |
| `statusId` | integer | No | Estatus por id interno (`catEstatus.idEstatus`), para quien trabaje con el id. Se combina con `status`. |
| `customerCode` | string | No | Codigo exacto del cliente (`customers.customer_code`). Ejemplo: `SLP2A101255` |
| `folio` | string | No | Coincidencia parcial sobre el folio del pago. Ejemplo: `PAY-0826` |
| `saleFolio` | string | No | Folio de la venta de **BambooERP** a la que se aplico el pago (`quotation.billCode`). Coincidencia exacta. Ejemplo: `2608-00022` |
| `kingdeeSaleFolio` | string | No | Folio de la venta tal como se genero en **Kingdee**: `kingdee_sales_invoices.bill_code` (ejemplo: `XSCKD100949`) o `KingDeeSalesPOS.Folio` si es ticket POS (ejemplo: `10040002604109633`). Coincidencia exacta. |
| `branchCode` | string | No | Sucursal **del pago** (`starnet_branches.code`), via `Payments.DepartmentId` → `departments.branchId`. Es la misma que se publica en `kingdee.Fbranch`. Ejemplo: `801.10.02` |
| `startDate` | date | No | Limite inferior de la **fecha de pago** (`paymentDate`). Ejemplo: `2026-08-01` |
| `endDate` | date | No | Limite superior de la **fecha de pago**. Si se manda sin hora, se incluye el dia completo. |
| `saleStartDate` | date | No | Limite inferior de la **fecha de la venta de BambooERP** (`quotation.created_at`, la venta detras de `saleFolio`). Deja fuera los pagos sin venta relacionada. |
| `saleEndDate` | date | No | Limite superior de la fecha de la venta de BambooERP. Dia completo incluido. |
| `kingdeeSaleStartDate` | date | No | Limite inferior de la **fecha de la venta en Kingdee**: `kingdee_sales_invoices.bill_date`, o `KingDeeSalesPOS.BillDate` cuando la venta es un ticket POS. Conserva el pago si al menos una de sus aplicaciones cae en el rango. |
| `kingdeeSaleEndDate` | date | No | Limite superior de la fecha de la venta en Kingdee. Dia completo incluido. |
| `paymentFormId` | integer | No | Forma de pago SAT (`sat_FormaPago.ID`). |
| `bankId` | integer | No | Cuenta bancaria (`bancos.id`). |
| `departmentId` | integer | No | Sucursal o departamento del pago (`departments.id`). |
| `sellerId` | integer | No | Vendedor al que se acredita el pago (`catUsers.idUsuario`). |
| `paymentType` | string | No | `payment`, `credit` o `advance`. |
| `page` | integer | No | Numero de pagina. Default `1`. |
| `pageSize` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

:::note
Todos los filtros viajan en el **query string**. Esto es un `GET`: los filtros enviados como cuerpo JSON se ignoran y la peticion regresa como si no tuviera filtros.
:::

### Respuesta

Cada elemento de `payments[]` es el **registro completo del pago**, identico al que regresa `8.2` — incluido el bloque `kingdee`. Ademas, `summary` desglosa **todo lo que matcheo el filtro**, no solo la pagina actual, y `totalAmount` es la suma de esos importes.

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

:::warning `amount` viene vacio hasta que el pago se valida
El ERP llena el importe cuando alguien valida el pago, por eso `PENDING` e `IN_PROCESS` suman `0.00` en `summary` aunque si tengan pagos. Ese es el dato real, no un error de la suma: solo `VALID` y `REJECTED` traen importes.
:::

`summary` lista unicamente los estatus presentes en el conjunto filtrado: pedir `status=REJECTED` regresa una sola entrada, y un filtro que no matchea nada regresa `totalRecords: 0` con `summary` y `payments` vacios.

## 9. Ventas a credito (endpoint en ingles)

Las ventas que se fueron a credito, cada una con los pagos aplicados en su contra, mas las metricas de todo lo que matcheo el filtro: cuantas ventas a credito hay y cuanto tarda el cliente en pagarlas.

:::info Idioma
Esta API esta completamente **en ingles** — rutas, nombres de campos y valores de estado — igual que `7` y `8`.
:::

### Como se modela una venta a credito

Una venta a credito **no es la `quotation`**. Es el documento generado en Kingdee — `kingdee_sales_invoices` con `isCredit = 1` y sin cancelar — que es la misma definicion que usa el propio ERP en su vista `ordersCredits`, y el unico lugar donde viven el saldo y la fecha de liquidacion de la venta.

```text
kingdee_sales_invoices.quoteId -> quotation.id
```

La venta de BambooERP — la que publica `7` — se alcanza por `quoteId`, asi que cada registro trae **dos folios de la misma operacion comercial**:

| Campo | Descripcion |
| --- | --- |
| `folio` | Folio de la venta en Kingdee (`kingdee_sales_invoices.bill_code`). Ejemplo: `XSCKD166673` |
| `saleFolio` | Folio de la misma venta en BambooERP (`quotation.billCode`). Ejemplo: `2605-05331` |
| `invoiceCode` | Folio de la factura fiscal, cuando la venta se facturo. Ejemplo: `MEX79556` |

El estado de la deuda sale directo del documento de Kingdee:

| Campo | Descripcion |
| --- | --- |
| `total` | Importe por el que se facturo la venta (`bill_total_amount`). |
| `paid` | Ya cobrado: `total - balance`. |
| `balance` | Lo que aun se debe. |
| `settledAt` | Fecha en que la venta quedo saldada (`conclusion_date`). Es `null` mientras se deba. |

### Plazo y fecha de vencimiento

Los dias de credito salen de la linea de credito del cliente (`CreditLines.creditDays`) y del proceso de su solicitud (`credits.processType`). `dueDate` y `daysRemaining` se calculan **exactamente como lo hace el ERP**, para que la API y la pantalla de creditos nunca discrepen:

| Proceso del cliente | Plazo |
| --- | --- |
| `Proceso CheckPlus` | `creditDays` planos desde `billDate` |
| Todos los demas | `creditDays + 3`, **sin contar domingos** |

### Estatus

El estatus se calcula, no se guarda, y se publica en ingles:

| `status` | ERP (`ordersCredits`) | Significado |
| --- | --- | --- |
| `PAID` | `Pagada` | `balance = 0`: la venta ya se liquido |
| `OVERDUE` | `Pago vencido` | Aun se debe y ya paso su fecha de vencimiento |
| `PENDING` | `Pendiente de pago` | Aun se debe, pero dentro del plazo |

Cada estatus se regresa por duplicado, igual que en `7`: `statusRaw` es el nombre que calcula el ERP (en espanol) y `status` es ese mismo valor en ingles.

:::note Una venta liquidada puede seguir marcando vencimiento
`status: "PAID"` con `daysOverdue > 0` no es una contradiccion: la venta se pago, pero despues de su fecha de vencimiento. Es la semantica del propio ERP y se conserva tal cual.
:::

### Los abonos

Los pagos son las aplicaciones de un pago contra el documento de Kingdee:

```text
PaymentApplications.SaleId    -> kingdee_sales_invoices.id   (StatusId = 1, isPOS = 0)
PaymentApplications.PaymentId -> Payments.Id
```

**Un pago se puede repartir entre varias ventas**, asi que lo que se publica por venta es la parte aplicada a ella, no el pago completo:

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `payments[].paymentId` | integer | Id del pago (`Payments.Id`). |
| `payments[].folio` | string | Folio del pago. Ejemplo: `PAY-0626-000900` |
| `payments[].amount` | decimal | Importe del pago **aplicado a esta venta** (`AmountApplied`). |
| `payments[].paymentAmount` | decimal | Importe del pago completo, que puede cubrir otras ventas tambien. |
| `payments[].paymentDate` | datetime | Cuando pago el cliente. |
| `payments[].appliedDate` | datetime | Cuando el ERP aplico el pago a esta venta. |
| `payments[].daysFromSale` | integer | Dias de `billDate` a `paymentDate`. Negativo cuando el cliente pago por anticipado. |
| `payments[].paymentFormCode` | string | Codigo SAT de la forma de pago (`sat_FormaPago.vchCode`). Ejemplo: `03` |
| `payments[].paymentForm` | string | Nombre de la forma de pago. Ejemplo: `Transferencia electronica de fondos` |
| `payments[].bank` | string | Banco del pago, cuando esta registrado. |
| `payments[].reference` | string | Referencia bancaria, cuando esta registrada. |
| `payments[].paymentType` | string | `payment`, `credit` o `advance`. |
| `payments[].statusRaw` | string | Estatus del pago tal cual esta en BambooERP (en espanol). |
| `payments[].status` | string | `VALID`, `REJECTED`, `PENDING`, `IN_PROCESS`, `CANCELLED` o `UNKNOWN`. |

:::note Las tablas legacy no se leen
`applyPaymentsCredits` y `paymentsCredits` son el par viejo de pagos a credito. Sus renglones se migraron a `PaymentApplications`, que es donde el ERP escribe hoy, asi que el endpoint solo lee esta ultima. Las aplicaciones que el ERP deshizo (`StatusId <> 1`) quedan fuera.
:::

### Cuanto tarda un cliente en pagarnos

Hay **dos maneras de medirlo y el endpoint publica las dos**, porque no dan la misma respuesta:

| Metrica | Se mide sobre | Que responde |
| --- | --- | --- |
| `daysToSettle` | `billDate` → `settledAt` | El dato del ERP: cuando se marco la venta como saldada. Es lo que muestra la pantalla de creditos. |
| `daysToLastPayment` | `billDate` → `paymentDate` del ultimo abono | Cuando pago **el cliente** de verdad. |

La diferencia entre ambas es el rezago del propio ERP en aplicar los pagos, no del cliente. Por eso mismo cada abono trae `paymentDate` y `appliedDate` como campos separados.

:::warning Como leer los promedios
- **`daysToSettle` de una venta sin liquidar cuenta hasta hoy**, asi que se lee como "cuanto lleva abierta". Para promediar solo lo que ya se cobro esta `avgDaysToSettle`, que toma unicamente las liquidadas; para lo que sigue abierto, `avgDaysOutstanding`.
- **`weightedAvgDaysToSettle` pondera cada venta por su importe**, asi que una factura grande pagada tarde pesa mas que una chica. Ese es el numero a leer como DSO — el promedio simple trata igual una venta de $500 que una de $500,000.
:::

### 9.1 Listar ventas a credito

Listado paginado de ventas a credito, de la mas nueva a la mas vieja.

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

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | Uno o varios estatus en ingles, separados por coma. Ejemplo: `OVERDUE,PENDING` para todo lo que sigue debiendose. |
| `startDate` | date | No | Limite inferior de la **fecha de la venta** (`billDate`). Ejemplo: `2026-05-01` |
| `endDate` | date | No | Limite superior de la fecha de la venta. Si se manda sin hora, se incluye el dia completo. |
| `customerCode` | string | No | Codigo exacto del cliente (`customers.customer_code`). Ejemplo: `AAA2A102159` |
| `folio` | string | No | Coincidencia parcial sobre el folio de Kingdee. Ejemplo: `XSCKD166` |
| `saleFolio` | string | No | Folio de la venta en BambooERP (`quotation.billCode`). Coincidencia exacta. Ejemplo: `2605-05331` |
| `branchCode` | string | No | Sucursal de la venta en Kingdee (`starnet_branches.code` via `kingdee_sales_invoices.branch_id`). Ejemplo: `801` |
| `sellerId` | integer | No | Vendedor de la venta (`quotation.usuarioId`). |
| `minDaysToSettle` | integer | No | Conserva las ventas que tardaron al menos esos dias. Una venta sin liquidar cuenta los dias que lleva abierta. |
| `maxDaysToSettle` | integer | No | El mismo limite, por arriba. |
| `includePayments` | boolean | No | Regresar los abonos de cada venta. Default `true`; con `false` la respuesta va mas ligera cuando solo importan las metricas. |
| `includeCustomerSummary` | boolean | No | Regresar el bloque `byCustomer`. Default `true`; cuesta una agregacion sobre todo el conjunto filtrado. |
| `page` | integer | No | Numero de pagina. Default `1`. |
| `pageSize` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

:::note `branchCode` no es el mismo codigo que en `7.1`
Aqui es la sucursal **de primer nivel** de Kingdee, la que trae la factura — por ejemplo `801` — no el codigo por departamento que filtra `7.1` (`801.10.02`). Una venta a credito es un documento de Kingdee, asi que carga la sucursal de Kingdee.
:::

:::note Un estatus invalido es un error, no una pagina vacia
Un valor fuera de la tabla regresa `400` con la lista de los validos, para que un typo no se lea como "no hay ninguna":

```json
{ "message": "Unknown status: PAGADA. status must be one of: PAID, OVERDUE, PENDING." }
```
:::

:::note
Todos los filtros viajan en el **query string**. Esto es un `GET`: los filtros mandados como cuerpo JSON se ignoran, y la peticion regresa como si no tuviera filtros.
:::

### Respuesta

`summary` y `byCustomer` cubren **todo lo que matcheo el filtro**, no solo la pagina actual.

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

**Campos de `summary`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `totalSales` | integer | Ventas a credito que matchearon el filtro. |
| `totalCustomers` | integer | Clientes distintos detras de esas ventas. |
| `totalAmount` | decimal | Suma de `total`: todo lo vendido a credito. |
| `paidAmount` | decimal | Suma de `paid`: cuanto se ha cobrado. |
| `outstandingBalance` | decimal | Suma de `balance`: cuanto se sigue debiendo. |
| `paidCount` | integer | Ventas en `PAID`. |
| `overdueCount` | integer | Ventas en `OVERDUE`. |
| `pendingCount` | integer | Ventas en `PENDING`. |
| `overdueBalance` | decimal | Saldo que aun deben las ventas vencidas. |
| `avgDaysToSettle` | decimal | Promedio de `daysToSettle` de las ventas **liquidadas**. Es `null` cuando ninguna se ha liquidado. |
| `weightedAvgDaysToSettle` | decimal | El mismo promedio ponderado por el importe de cada venta — la cifra de DSO. |
| `maxDaysToSettle` | integer | El `daysToSettle` mas alto entre las liquidadas. |
| `avgDaysToFirstPayment` | decimal | Promedio de dias de la venta a su primer abono. |
| `avgDaysToLastPayment` | decimal | Promedio de dias de la venta a su ultimo abono. |
| `avgDaysOutstanding` | decimal | Promedio de dias que llevan abiertas las ventas **sin liquidar**. Es `null` cuando todas las que matchearon estan liquidadas. |
| `paymentsCount` | integer | Abonos aplicados a las ventas que matchearon. |
| `paymentsTotal` | decimal | Cuanto suman esos abonos. |

`byCustomer[]` repite las mismas cifras por cliente — mas `creditLimit`, `creditUsed` y `creditDays` de su linea de credito — ordenado por saldo pendiente, de mayor a menor.

:::note Un resultado vacio tambien es una respuesta valida
Un filtro que no matchea nada regresa `totalRecords: 0` con `sales` y `byCustomer` vacios y todos los promedios de `summary` en `null`. El endpoint lee `kingdee_sales_invoices`, `PaymentApplications`, `Payments`, `CreditLines` y `credits`; en un ambiente donde `kingdee_sales_invoices` este vacia regresa cero ventas, lo que significa que ahi no hay ventas a credito que reportar — no que el endpoint haya fallado.
:::

## 10. Estado de cuenta del cliente

El estado de cuenta de un cliente: los mismos datos que muestra el ERP en su pantalla del cliente — un resumen con los saldos de la cuenta y los movimientos, cada uno con su cargo, su abono y el saldo corrido despues de el. Cada pago trae ademas su detalle y los recibos de cobro (收款单) que se mandaron a Kingdee.

:::info Idioma
Este endpoint refleja la pantalla del ERP, asi que la ruta y los nombres de los campos del JSON estan en **espanol** — a diferencia de `7`, `8` y `9`, que estan completamente en ingles.
:::

### Como se arma el estado de cuenta

El endpoint lee las mismas fuentes que la pantalla del ERP y su exportacion a Excel, asi que las cifras nunca discrepan de lo que ve el usuario en el ERP:

- **Movimientos:** los renglones de `dbo.vw_customer_ledger` del cliente — ventas de contado y a credito, todos los pagos, devoluciones, ventas POS, saldos a favor de garantias y aplicaciones de cupones — con el saldo corrido ya acumulado en orden cronologico sobre **toda** la historia del cliente. Los filtros `desde`/`hasta` y `buscar` solo acotan lo que se muestra: el saldo de cada renglon es el saldo real de la cuenta en ese momento, no el acumulado del rango filtrado.
- **Filtro de renglones:** igual que la pantalla del ERP y su exportacion a Excel, se omiten los renglones de `Pago (sobrante)`, los renglones en cero (`cargo = 0` y `abono = 0`) y los pagos derivados de otro pago (`Payments.OriginPaymentId <> 0`).
- **Orden:** los mas recientes primero (`fecha DESC, source_id DESC`), el mismo orden de la pantalla del ERP.

La vista marca cada renglon con un `tipo`:

| Tipo | Cargo / abono |
| --- | --- |
| `Venta` (contado) y `Credito` | Cargo por el `bill_total_amount` de `kingdee_sales_invoices`. |
| `Venta POS` | Cargo por el total de la venta POS (`KingDeeSalesPOS`). |
| `Pago` (cuenta, anticipo o credito) | Abono por el monto del pago (`Payments`). |
| `Devolucion` | Cargo por el monto devuelto (`PaymentRefunds`). |
| `Saldo a Favor. (Garantias)` / `Cupon. (Garantias)` | Abono por el saldo a favor o el cupon emitido. |
| `Aplicacion Nota Garantia` / `Aplicacion Nota Garantia SF` | Cargo cuando se aplica un cupon o un saldo a favor. |

### Resumen

El bloque `resumen` trae las mismas tarjetas de la pantalla del ERP, calculadas por el mismo stored procedure (`dbo.spGetKpisCustomer`), sobre toda la historia del cliente (no el rango filtrado):

| Campo | De donde sale |
| --- | --- |
| `totalCompras` | Total facturado al cliente (`kpi_total`). |
| `saldoAFavor` | Saldo a favor disponible: saldos de garantias sin aplicar, sobrantes de pedidos ya facturados, anticipos sin aplicar y cupones vigentes (`kpi_favor`). |
| `creditoUsado` | Credito usado segun `vw_credits` (`kpi_credito_usado`). Cero si el cliente no tiene linea de credito. |
| `creditoDisponible` | Linea de credito menos credito usado (`kpi_credito_dispo`). |
| `lineaCredito` | Linea de credito autorizada (`kpi_credito_linea`). |
| `saldoActual` | Saldo corrido de la cuenta (`kpi_saldo_act`): positivo si el cliente debe, negativo si los pagos superan lo facturado. |

### 10.1 Consultar el estado de cuenta de un cliente

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/estado-cuenta/{customerCode}
```

```http
GET .../api/estado-cuenta/CUST0017
GET .../api/estado-cuenta/CUST0017?desde=2026-05-01&hasta=2026-05-31
GET .../api/estado-cuenta/CUST0017?buscar=XSCKD16&pagina=1&tamanoPagina=10
GET .../api/estado-cuenta/CUST0017?buscar=PAY-0926-004439
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `customerCode` | string | Si | Codigo del cliente en la ruta (`customers.customer_code`). Ejemplo: `CUST0017` |
| `desde` | date | No | Limite inferior sobre la fecha del movimiento. Ejemplo: `2026-05-01` |
| `hasta` | date | No | Limite superior sobre la fecha del movimiento. Si se manda sin hora, incluye el dia completo. |
| `buscar` | string | No | Coincidencia parcial sobre el documento, el concepto, el tipo o el estatus. |
| `pagina` | integer | No | Numero de pagina. Default `1`. |
| `tamanoPagina` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

:::note Un cliente equivocado es un 404
Un `customerCode` que no existe en `customers` regresa `404` con `{ "message": "El cliente {customerCode} no existe." }`.
:::

### Respuesta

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
      "estatus": "FINALIZADO",
      "pago": null,
      "recibosKingdee": []
    },
    {
      "fecha": "2026-06-04T10:12:00",
      "tipo": "Pago",
      "concepto": "Pago Cuenta.",
      "documento": "PAY-0626-000900",
      "cargo": 0.00,
      "abono": 54400.00,
      "saldo": 0.00,
      "estatus": "Aplicado",
      "pago": { "...": "ver Detalle del pago y de los recibos" },
      "recibosKingdee": []
    }
  ]
}
```

**Campos de `movimientos[]`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `fecha` | datetime? | Fecha del movimiento; `null` en movimientos sin fecha (p. ej. saldos a favor aplicados). |
| `tipo` | string | Tipo de la vista: `Venta`, `Credito`, `Pago`, `Venta POS`, `Devolucion`, `Saldo a Favor. (Garantias)`, `Cupon. (Garantias)`, `Aplicacion Nota Garantia` o `Aplicacion Nota Garantia SF`. |
| `concepto` | string | Concepto del movimiento (p. ej. `Pago Anticipo.`, `Pago Cuenta.`, `Credito`). |
| `documento` | string | Folio del documento: `bill_code`, folio del pago, ticket POS o cupon. |
| `cargo` | decimal | Importe que carga saldo. Cero en los abonos. |
| `abono` | decimal | Importe que abona saldo. Cero en los cargos. |
| `saldo` | decimal | Saldo de la cuenta despues de este movimiento, en orden cronologico. |
| `estatus` | string | Estatus del movimiento segun la vista. |
| `pago` | object? | Detalle del pago (ver abajo). Solo en movimientos `Pago`; `null` en los demas. |
| `recibosKingdee` | array | Recibos de cobro (收款单) que el ERP mando a Kingdee por este movimiento (ver abajo). Vacio si no se mando ninguno. |

`totalRegistros` y `totalPaginas` cuentan los movimientos que cumplen los filtros, no solo la pagina actual.

### Detalle del pago y de los recibos

Cada movimiento de la pagina trae dos bloques extra. Solo se llenan para los movimientos de la pagina pedida, no para toda la historia.

- **`pago`** — en los movimientos `Pago`: los mismos datos de la pantalla *Informacion del Pago* del ERP (banco, numero de cuenta, CLABE, metodo de pago, referencia, cotizacion, quien lo subio y quien lo valido), mas los sobrantes que genero el pago y las ventas donde se aplico el dinero.
- **`recibosKingdee`** — los recibos de cobro (收款单, `CreateARReceiveBill`) tal como el ERP los mando, leidos de la cola de envios: encabezado, estatus del envio, el folio `SKD...` que regreso Kingdee y cada renglon (`carts[]`).
  - En una **venta** (`Venta`, `Credito`, `Venta POS`): los recibos amarrados al folio de la venta (`verify_no`), con todos sus renglones.
  - En un **pago**: los recibos donde viajo ese pago, con **solo los renglones de ese pago**. Un recibo suele llevar varios pagos, asi que `total` es la suma de los renglones que regresan, no el total del recibo.

:::caution Los sobrantes viajan con su propio folio
Cuando un pago es mayor que la venta, el ERP crea un pago de *sobrante* (`Payments.OriginPaymentId`) con el remanente, y ese sobrante es el que se aplica a la siguiente venta. Sus renglones en Kingdee llevan en `memo` el **folio del sobrante**, no el del pago original. El estado de cuenta no lista los sobrantes como movimientos, asi que vienen dentro de `pago.sobrantes`, y los `recibosKingdee` del pago original ya incluyen los renglones de todos sus sobrantes.
:::

:::note Recibos anteriores a que la cola guardara el documento
Los recibos mas viejos (de antes de que la cola guardara lo que mandaba) llegan con `tieneDetalle: false`: solo se conocen el folio `SKD`, la venta, el estatus y las fechas; los campos del encabezado y los `renglones` llegan vacios.
:::

**Ejemplo** — un movimiento `Pago` de 90,000 cuyo sobrante se aplico a otra venta:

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
    "subidoPor": "Nombre del vendedor",
    "validadoPor": "Nombre de finanzas",
    "rechazadoPor": null,
    "ultimaActualizacionPor": "Nombre de finanzas",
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
      "nombreSocio": "NOMBRE DEL CLIENTE",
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

**Campos de `pago`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `id` | integer | Id del pago (`Payments.Id`). |
| `folio` | string | Folio del pago (`PAY-MMYY-NNNNNN`). |
| `monto` | decimal | Monto del pago. |
| `fechaPago` | datetime? | Fecha del deposito o transferencia segun el comprobante. |
| `fechaRegistro` | datetime? | Cuando se subio el pago al ERP. |
| `fechaRevision` | datetime? | Cuando lo reviso finanzas. `null` si todavia no se revisa. |
| `fechaCancelacion` | datetime? | Cuando se cancelo. |
| `tipoPago` | string? | Tipo de pago del ERP (`Payments.PaymentType`). |
| `formaPagoCodigo` | string? | Codigo SAT de la forma de pago. Ejemplo: `01` |
| `formaPago` | string? | Forma de pago. Ejemplo: `Deposito en efectivo` |
| `formaPagoCodigoKingdee` | string? | Codigo de la forma de pago en el recibo de Kingdee (`SettleType_code`) segun el catalogo de **hoy**. Lo que se mando de verdad esta en `recibosKingdee[].renglones[].formaLiquidacion`. |
| `banco` | string? | Banco. |
| `numeroCuenta` | string? | Numero de cuenta del banco. |
| `clabe` | string? | CLABE del banco. |
| `cuenta` | string? | Razon social que recibe el dinero. Ejemplo: `MASSIVE HOME SA DE CV` |
| `referencia` | string? | Referencia bancaria. |
| `estatus` | string? | Estatus del pago en el ERP. Ejemplo: `Valido` |
| `departamento` | string? | Departamento del pago. |
| `cotizacion` | string? | Folio de la cotizacion a la que se subio el pago. Ejemplo: `2609-02728` |
| `cotizacionTotal` | decimal? | Total de esa cotizacion. |
| `subidoPor` / `validadoPor` / `rechazadoPor` / `ultimaActualizacionPor` | string? | Usuarios que subieron, validaron, rechazaron y actualizaron por ultima vez el pago. |
| `comentarios` / `observaciones` | string? | Texto libre capturado en el pago. |
| `sobrantes[]` | array | Pagos de sobrante que nacieron de este, de todos los niveles de la cadena: `id`, `folio`, `monto`, `fechaRegistro` y `pagoOrigen` (folio del pago del que nacio). |
| `aplicaciones[]` | array | Ventas donde se aplico el dinero, de este pago y de sus sobrantes: `folioPago` (el pago o sobrante que se aplico), `cotizacion`, `venta` (`XSCKD...` o ticket POS; `null` si la venta aun no esta en Kingdee), `esPos`, `monto` y `fecha`. |

**Campos de `recibosKingdee[]`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `folio` | string? | Folio del recibo en Kingdee (`SKD...`). `null` si Kingdee no lo creo. |
| `origen` | string | `Venta` (cobro de una cotizacion), `Venta POS` (pagos vinculados a un ticket de mostrador) o `Credito` (abono a una venta a credito). |
| `estatusEnvio` | string | `Pendiente`, `Procesando`, `Enviado`, `Fallido`, `Inconsistente` u `Omitido` (la venta no tenia pagos que mandar). |
| `error` | string? | Ultimo mensaje de rechazo de Kingdee, si lo hubo. |
| `intentos` | integer | Intentos de envio. |
| `fechaRegistro` | datetime? | Cuando el recibo entro a la cola. |
| `fechaEnvio` | datetime? | Cuando Kingdee lo acepto. `null` si `estatusEnvio` no es `Enviado`. |
| `venta` | string? | Venta a la que se amarra el recibo (`verify_no`). |
| `tieneDetalle` | boolean | `false` en recibos mandados antes de que la cola guardara el documento; los campos de abajo llegan vacios. |
| `fechaDocumento` | string? | `bill_date`. |
| `fechaValor` | string? | `value_date`. |
| `organizacion` | string? | `branch_code`. Ejemplo: `801` |
| `sucursal` | string? | `settle_branch_code`. Ejemplo: `801.01.01` |
| `departamento` | string? | `dept_code`. |
| `moneda` | string? | `currency_code`. |
| `codigoCliente` | string? | `customer_code`: el cliente, o la sucursal en las ventas de tienda. |
| `socio` | string? | `member_card_no`: el codigo del cliente del ERP. |
| `nombreSocio` | string? | `member_name`. |
| `comentario` | string? | `remark`: folios de los pagos del recibo. |
| `total` | decimal | Suma de los renglones que regresan. |
| `renglones[]` | array | Renglones (`carts[]`) del recibo, ver abajo. |

**Campos de `recibosKingdee[].renglones[]`:**

| Campo | Campo en Kingdee | Descripcion |
| --- | --- | --- |
| `folioPago` | `memo` | Folio del pago aplicado (o de su sobrante). |
| `formaLiquidacion` | `SettleType_code` | Forma de liquidacion. Ejemplo: `JSFS04_SYS` |
| `cuentaBancaria` | `receive_bank_account` | CLABE, o la cuenta fija de la sucursal. Vacia en efectivo. |
| `cuentaEfectivo` | `receive_cash_account` | Cuenta de efectivo del departamento. Vacia cuando hay banco. |
| `cuentaInterna` | `inner_account_no` | Cuenta interna del departamento. |
| `monto` | `Amount` | Monto del renglon. |
| `comision` | `handling_charge_fee` | Comision. |
| `diferencia` | `over_under_amount` | Diferencia. |
| `referencia` | `reference` | Referencia bancaria del pago. |

## 11. Clientes (endpoint en ingles)

Los datos basicos de un cliente — contacto, empresa, categoria, sucursal y datos fiscales — junto con las direcciones que tiene registradas.

:::info Idioma
Esta API esta completamente **en ingles** — rutas y nombres de campos — igual que `7`, `8` y `9`.
:::

### Las dos llaves de un cliente

La tabla `customers` tiene dos llaves distintas, y la respuesta expone ambas:

| Campo | Columna | Para que sirve |
| --- | --- | --- |
| `id` | `customers.id` | Llave primaria del renglon del cliente. Las direcciones (`customer_addresses.customer_id`) apuntan a esta. |
| `customerId` | `customers.customer_id` | El id con el que se une el resto del ERP: ventas, pagos y estado de cuenta. Es `null` en clientes que nunca lo recibieron. |

:::caution Las direcciones no cuelgan de `customerId`
A pesar del nombre de la columna, `customer_addresses.customer_id` apunta a `customers.id`, no a `customers.customer_id`. Usa `id` para relacionar una direccion con su cliente, y `customerCode` o `customerId` para relacionar al cliente con el resto de las APIs.
:::

### Estatus y categoria

| Campo | De donde sale |
| --- | --- |
| `statusId` / `status` | `customers.statusId` → `catEstatus`. Valores en uso: `1` (`ACTIVO`), `2` (`ELIMINADO`), `8` (`CANCELADO`). |
| `categoryCode` / `category` | `customers.customer_categoryId` guarda el **codigo** de `Customer_categories` (`C3`, `C5`, `C9`, …), no su id. Ejemplo: `C5` → `MIEMBRO`. |
| `branchId` / `branch` | Sucursal del cliente, tal como esta guardada en el renglon del cliente. |

### 11.1 Listar clientes

```http
GET https://orders-bamboonetapi.ddns.net/api/customers
```

```http
GET .../api/customers?search=Martinez&onlyActive=true
GET .../api/customers?categoryCode=C9&page=1&pageSize=20
GET .../api/customers?city=Monterrey&includeAddresses=false
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `search` | string | No | Coincidencia parcial sobre el codigo, nombre, razon social, email, telefono (`phone` o `phoneAlt`) o RFC. |
| `customerCode` | string | No | Codigo exacto del cliente. Es unico en el catalogo. |
| `statusId` | integer | No | Estatus del cliente: `1` (ACTIVO), `2` (ELIMINADO) u `8` (CANCELADO). |
| `onlyActive` | boolean | No | Atajo de `statusId=1`. Se ignora cuando se manda `statusId`. |
| `categoryCode` | string | No | Codigo de categoria. Ejemplo: `C5` |
| `branchId` | integer | No | Sucursal del cliente. |
| `city` | string | No | Coincidencia parcial sobre la ciudad del cliente. |
| `state` | string | No | Coincidencia parcial sobre el estado del cliente. |
| `startDate` | date | No | Clientes dados de alta en o despues de este dia (`createdAt`). |
| `endDate` | date | No | Clientes dados de alta en o antes de este dia. Si se manda sin hora, incluye el dia completo. |
| `includeAddresses` | boolean | No | Trae las direcciones de cada cliente de la pagina. Default `true`; manda `false` para omitirlas. |
| `page` | integer | No | Numero de pagina. Default `1`. |
| `pageSize` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

Los clientes se ordenan por nombre.

### Respuesta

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

**Campos de `customers[]`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `id` | integer | Llave primaria del renglon del cliente (`customers.id`). |
| `customerId` | integer? | Id del cliente que usa el resto del ERP (`customers.customer_id`). |
| `customerCode` | string | Codigo del cliente. |
| `name` | string | Nombre del cliente. |
| `statusId` / `status` | integer / string | Estatus del cliente y su nombre. |
| `phone` / `phoneAlt` | string | Telefono principal y alterno. |
| `email` | string | Email del cliente. |
| `address` | string | Direccion en texto libre guardada en el propio renglon del cliente. Es independiente de `addresses[]`. |
| `country` / `state` / `city` | string | Ubicacion del cliente. |
| `birthDate` / `gender` | date? / string | Datos personales, cuando se capturaron. |
| `companyName` / `companyType` / `companySize` | string | Datos de la empresa, cuando el cliente es empresa. |
| `categoryCode` / `category` | string | Codigo y nombre de la categoria. |
| `branchId` / `branch` | integer? / string | Sucursal del cliente. |
| `assignedUserId` | integer? | Vendedor al que esta asignado el cliente. |
| `createdAt` / `updatedAt` | datetime | Alta y ultima actualizacion del cliente. |
| `tax` | object | Datos fiscales para facturar al cliente (ver abajo). |
| `addresses` | array | Direcciones del cliente (ver abajo). Vacio cuando no tiene o cuando `includeAddresses=false`. |

**Campos de `tax`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `invoiceRequired` | boolean? | Si el cliente pide factura. |
| `taxId` | string | RFC del cliente. |
| `name` | string | Razon social para facturar. |
| `email` | string | Email al que se envian las facturas. |
| `address` | string | Domicilio fiscal. |
| `zipCode` | string | Codigo postal fiscal. |
| `regimeCode` | string | Clave de regimen fiscal del SAT. Ejemplo: `612` |
| `useCode` | string | Clave de uso de CFDI del SAT. Ejemplo: `G03` |
| `personType` | string | Si el cliente es persona fisica o moral. |

**Campos de `addresses[]`:**

| Campo | Tipo | Descripcion |
| --- | --- | --- |
| `id` | integer | Id de la direccion. |
| `addressType` | string | Tipo de direccion: `Punto de Venta`, `Envío a domicilio`, `Facturación` o `POS`. |
| `street` | string | Calle y numero. |
| `neighborhood` | string | Colonia. Puede ser `null`. |
| `postalCode` | string | Codigo postal. |
| `city` / `state` / `country` | string | Ubicacion de la direccion. |
| `createdAt` / `updatedAt` | datetime? | Alta y ultima actualizacion de la direccion. |

:::note Compara `addressType` de forma laxa
`addressType` se regresa tal cual esta guardado en el ERP. Algunos renglones viejos traen los acentos doblemente codificados (por ejemplo, una variante rota de `Envío a domicilio`), asi que no dependas de los acentos exactos al comparar este campo.
:::

`totalRecords` y `totalPages` cuentan los clientes que coinciden con los filtros, no solo la pagina actual.

### 11.2 Consultar un cliente

```http
GET https://orders-bamboonetapi.ddns.net/api/customers/{customerCode}
```

```http
GET .../api/customers/CUST0042
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `customerCode` | string | Si | Codigo del cliente en la ruta (`customers.customer_code`). Ejemplo: `CUST0042` |

Regresa un solo cliente con la misma forma que un elemento de `customers[]` en `11.1` — sin el envoltorio de paginacion — y siempre con sus direcciones.

:::note Un cliente inexistente es un 404
Un `customerCode` que no existe en `customers` regresa `404` con `{ "message": "El cliente {customerCode} no existe." }`.
:::

## 12. Envios (endpoint en ingles)

Paqueterias, peso y volumen de productos y el **calculo del envio con las mismas reglas con las que cobra BambooERP**. Solo lectura: no guarda nada.

### 12.1 Listar paqueterias

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/shipping/carriers?postalCode={postalCode}&onlyActive=true
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `postalCode` | string | No | Con el, cada paqueteria indica si entrega ahi (`covered`). |
| `onlyActive` | boolean | No | `false` tambien lista las inactivas. Default `true`. |

Regresa las paqueterias con la capacidad de su caja y el precio por caja, las fleteras y los montos fijos de las reglas.

### 12.2 Peso y volumen de productos

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/shipping/products?codes=04645,003553&departmentCode=801010307
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `codes` | string | Si | Codigos separados por coma, hasta 500. Con sus ceros a la izquierda. |
| `departmentCode` | string | No | Departamento de la venta (`departments.code`). Elige los datos de esa sucursal. |

El peso y el volumen de `starnet_products` son **por caja**, y `alias_name` trae las piezas por caja. Por pieza = valor de la caja / piezas por caja.

### 12.3 Cotizar un envio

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

| Campo | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `carrierId` | int | Uno de tres | `id` de la paqueteria (ver `12.1`). |
| `freightCarrierCode` | string | Uno de tres | `code` de la fletera (ver `12.1`). |
| `pickup` | boolean | Uno de tres | `true` cuando el cliente recoge. Costo 0. |
| `postalCode` | string | Con paqueteria | C.P. de destino (5 digitos). |
| `departmentCode` | string | No | Departamento de la venta. |
| `productsTotal` | decimal | Condicional | Importe de los productos. Obligatorio para fletera, entrega local y seguro. |
| `includeInsurance` | boolean | No | Agregar seguro (1% de los productos). Default `true`. |
| `items[].code` | string | Si | Codigo del producto. |
| `items[].quantity` | decimal | Si | Piezas. |
| `items[].warehouseId` | int | No | Almacen del que sale. Las cajas se cuentan por almacen. |

**Reglas**

| Forma | Costo |
| --- | --- |
| Paqueteria | Por almacen: peso y volumen de sus productos entre la capacidad de la caja. Cajas = la mayor de las dos proporciones, +1 si sobra 30% o mas, minimo 1. Costo = cajas × precio por caja. |
| Entrega local (`LB00365`) | Gratis desde 15,000 en productos; si no, 500 repartidos entre los almacenes. Sin seguro. |
| Fletera | 500 si los productos suman menos de 15,000; si no, gratis. |
| Recoleccion | 0 |
| Seguro | 1% de los productos, solo paqueteria. SENDEX, PAQUETEEXPRESS y ENVIA siempre lo llevan. |

### Respuesta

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
Cuando el cotizador en vivo de FedEx esta encendido en el ERP, el ERP cobra la tarifa de FedEx. Esta API siempre usa la regla de cajas.
:::

Los errores de la peticion regresan `400` con `{ "message": "..." }`.

## 13. Vendedores (endpoint en ingles)

Vendedores y los clientes que tienen asignados (`customers.assigned_user_id` → `catUsers`). La asignacion se mantiene en el ERP; esta API solo la lee.

### 13.1 Listar vendedores

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sellers?search={search}&onlyActive=true&page=1&pageSize=100
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `search` | string | No | Nombre o codigo de vendedor. |
| `onlyActive` | boolean | No | Solo usuarios activos. |
| `page` / `pageSize` | int | No | Paginado. `pageSize` hasta 500. |

Solo aparecen los usuarios con al menos un cliente asignado. Cada uno regresa `sellerId`, `name`, `sellerCode` (`catUsers.code_seller`), `email`, `active`, `roleId`, `customersCount` y `activeCustomersCount`.

### 13.2 Clientes por vendedor

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/sellers/customers?sellerId=413&onlyActiveCustomers=true&page=1&pageSize=200
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `sellerId` | int | No | Vendedor (`catUsers.idUsuario`). |
| `sellerCode` | string | No | Codigo de vendedor. |
| `search` | string | No | Codigo, nombre o empresa del cliente. |
| `onlyActiveCustomers` | boolean | No | Solo clientes activos. |
| `page` / `pageSize` | int | No | Paginado. `pageSize` hasta 1000. |

Sin filtros regresa toda la asignacion, para sincronizarla pagina por pagina. Cada renglon trae el vendedor y el cliente (`customerCode`, `customerName`, `companyName`, `customerStatus`, `branch`, `phone`, `email`, `city`, `state`).

## 14. Compra Anticipada: pre-ordenes surtidas en CEDIS

:::note Pedidos de la Tienda Online
La Tienda Online manda sus pedidos, incluidos los de sucursales que recogen en un CEDIS, por las **pre-ordenes de la seccion 6** (`POST /api/PreOrdenes` con `branchCode` y `pickupWarehouseCode`). Esta seccion es para el modulo de Compra Anticipada del ERP-MX.
:::

Son las pre-ordenes del modulo **Compra Anticipada** del ERP-MX (`PreorderPurchases`). **No son las pre-ordenes de la seccion 6**, que son solicitudes de cotizacion. El ERP-MX las crea, asigna, surte, valida y envia a Kingdee (`CMK_LS_OrderBill`).

Esta API da de alta las que **vende una sucursal pero surte un CEDIS**, porque el cliente recoge la mercancia en el CEDIS. A partir de ahi el ERP las trata como cualquier otra pre-orden, salvo que:

- Aparecen en los tableros de asignacion, surtido y validacion **del CEDIS**, con el badge *Surte: Cedis X*.
- El surtido muestra el stock y las ubicaciones del almacen del CEDIS.
- Cada renglon puede salir de su propio almacen (`items[].warehouseCode`), incluso el mismo producto desde varios almacenes. El surtidor ve de que almacen sale cada renglon.
- Si la pre-orden trae `orderNo`, la Tienda Online recibe un aviso en cada cambio de estatus (`14.5`).
- En Kingdee, la organizacion de venta (`FSalOrgId`), la tienda (`FBranchId`) y el POS (`FPOS`) son de la sucursal que vende. La organizacion de inventario (`FStockOrgId`, org `801`) y el almacen (`FStockId`) son del CEDIS.

```text
GET  /compra-anticipada/cedis
POST /compra-anticipada/preordenes
GET  /compra-anticipada/preordenes
GET  /compra-anticipada/preordenes/{orderId}
```

### 14.1 Listar CEDIS

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/cedis
```

Los valores validos de `cedisCode`: almacenes con categoria `CEDIS` que no estan bloqueados.

```json
[
  { "warehouseId": 1540418, "code": "80105", "name": "Cedis Vallejo", "salesEnabled": true },
  { "warehouseId": 4100081, "code": "80117", "name": "Almacen Peru", "salesEnabled": true }
]
```

### 14.2 Crear una pre-orden surtida en CEDIS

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
  "notes": "Recoge el jueves",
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

| Campo | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `branchCode` | string | Si | Sucursal que vende (`departments.code`). Define el folio (`{prefijo}-{año}-{######}`) y el catalogo de precios. |
| `cedisCode` | string | Si | CEDIS que surte (`code` de `14.1`). |
| `sellerId` | int | Si | Vendedor al que se atribuye la venta (`catUsers.idUsuario`, activo). |
| `createdBy` | int | No | Usuario que captura. Si no se manda, es `sellerId`. |
| `terminalCode` | string | Si | Terminal POS activa de la sucursal (`PosTerminals.PosCode`). Kingdee la usa como `FPOS` para que el POS pueda jalar la orden. |
| `customerCode` | string | No | Cliente (`customers.customer_code`). Define la lista de precios. |
| `orderNo` | string | No | Numero de pedido en la Tienda Online (maximo 50). Un mismo `orderNo` solo entra una vez, aunque la pre-orden anterior este cancelada. Solo las pre-ordenes que lo traen reciben los avisos de estatus (`14.5`). |
| `notes` | string | No | Maximo 400 caracteres. |
| `status` | string | No | `Creada` (default) la manda al tablero de asignacion del CEDIS. `Borrador` la guarda sin mandarla. |
| `items[].materialNumber` | string | Si | Codigo del producto. Debe existir en el catalogo de la sucursal. El mismo producto puede venir en varios renglones si cada uno sale de un almacen distinto (`warehouseCode`); repetido en el mismo almacen se rechaza (un renglon sin `warehouseCode` cuenta como `cedisCode`). |
| `items[].qty` | decimal | Si | Piezas. Mayor a 0. |
| `items[].warehouseCode` | string | No | Almacen del que sale este SKU (`starnet_warehouses.code`). Si no viene, `cedisCode`. Cada renglon va a Kingdee con su propio `FStockId` y la organizacion de ese almacen, y cada almacen con renglones ve la orden en su tablero. |
| `orderDate` | date | No | Fecha del pedido en el sistema de origen. La vigencia de los cupones se revisa contra ella; si no viene, contra el dia en que llega. |
| `couponDiscount` | decimal | Condicional | Descuento total por cupones. Obligatorio si se envian `coupons`; debe ser la suma de `coupons[].faceValue`. |
| `coupons` | array | No | Cupones del pedido. Mismos campos y reglas que las pre-ordenes de la Tienda Online (seccion 6): maximo 2 (uno general y uno de productos designados), vigencia, compra minima, y un folio no puede estar en otra pre-orden activa. |
| `shippingAddress` | object | No | Direccion de entrega del cliente. Mismos campos que las pre-ordenes de la Tienda Online (`recipient` obligatorio, `phone`, `postalCode`, `street`, `neighborhood`, `city`, `state`, `references`, `businessName`, `taxId`). |

El **precio no se manda**. La API lo calcula con la regla del ERP (`fn_PreorderPrecioCliente`): lista de precios del cliente, promocion vigente y precio de caja segun la cantidad. Si un producto viene en varios almacenes, el precio se calcula con la **cantidad total** del producto en la orden: todos sus renglones quedan con el mismo precio que tendria en un solo renglon.

**Una sola pre-orden por pedido**: si el pedido sale de varios almacenes, se manda una pre-orden con `warehouseCode` por renglon, no una pre-orden por almacen. Ejemplo real: el SKU `002261` con 563 piezas de `80105`, 102 de `101301` y 818 de `80103` son tres renglones de la misma pre-orden.

El cliente paga el total de los items menos `couponDiscount` (`amountToPay` en la respuesta).

:::caution Cupones en Kingdee pendientes
La orden nace en Bamboo, asi que el POS no puede aplicar el cupon: Bamboo lo tiene que generar, publicar y recuperar en Kingdee. Todavia se esta definiendo como se refleja el cupon en el `CMK_LS_OrderBill`. Mientras tanto, una pre-orden con cupones activos **no se envia a Kingdee** al validarla (para que el POS no cobre el precio completo); los cupones quedan con `status: PENDIENTE`.
:::

La orden, sus almacenes, cupones y direccion se guardan en una sola transaccion. La respuesta es `201` con el mismo cuerpo que `14.4`.

Errores posibles, con `400` y `{ "message": "..." }`:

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

### 14.3 Listar pre-ordenes

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/compra-anticipada/preordenes?fulfillmentType=CEDIS&warehouseCode=80105&status=Creada&page=1&pageSize=50
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | `Borrador`, `Creada`, `Asignada`, `Modificada`, `Surtida`, `Agotado`, `Validada` o `Cancelada`. |
| `fulfillmentType` | string | No | `TIENDA` (se surte en la sucursal) o `CEDIS`. |
| `warehouseCode` | string | No | Almacen que surte. |
| `branchCode` | string | No | Sucursal que vende (`departments.code`). |
| `orderNo` | string | No | Numero de pedido de la Tienda Online con el que se creo. |
| `page` / `pageSize` | int | No | Paginado. `pageSize` hasta 500, default 50. |

Lista todas las pre-ordenes de Compra Anticipada, incluidas las capturadas en ERP-MX. Cada renglon regresa `orderId`, `folio`, `orderNo`, `status`, `fulfillmentType`, la sucursal, el almacen, `customerName`, `sellerName`, `totalAmount`, `items` (numero de renglones), `k3Status`, `k3OrderNumber` y `createdAt`, dentro del envoltorio de paginacion (`page`, `pageSize`, `totalRecords`, `totalPages`, `preordenes`).

### 14.4 Detalle de una pre-orden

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

| Campo | Descripcion |
| --- | --- |
| `orderNo` | Numero de pedido de la Tienda Online; `null` si no vino. |
| `status` | Estatus del flujo del ERP: `Creada` → `Asignada` → `Surtida` (o `Agotado` si falto stock) → `Validada`. `Cancelada` en cualquier punto antes de validar. |
| `warehouse*` | Almacen que surte: el CEDIS cuando `fulfillmentType = CEDIS`. |
| `k3Status` | Resultado del envio a Kingdee al validar: `created`, `audited` o `error`. |
| `k3OrderNumber` | Folio en Kingdee (`YBAMBOO...`). |
| `createdAt` / `updatedAt` | En UTC, como los guarda el ERP. |
| `items[].qtyPicked` | Cantidad surtida por el almacen. |
| `items[].valStatus` | Validacion del renglon: `ok`, `diff` (con la cantidad real en `valQty`) o `null`. |
| `items[].warehouseId` / `warehouseCode` / `warehouseName` | Almacen del que sale el renglon (el de la orden si el renglon no trae uno). |
| `couponDiscount` / `amountToPay` | Descuento por cupones y lo que paga el cliente (`totalAmount - couponDiscount`). |
| `coupons[]` | Los cupones que se enviaron, mas `kingdeeCode` (folio de Kingdee, `null` mientras no se crea), `status` (`PENDIENTE`, `CREADO`, `PUBLICADO`, `CONSUMIDO`, `DEVUELTO` o `CANCELADO`) y `cancelled` (`true` si se cancelo el cupon o la pre-orden; el folio se puede volver a usar). |
| `shippingAddress` | Direccion de entrega, con los mismos campos que se enviaron; `null` si no trae. |

Un `orderId` que no existe regresa `404`.

### 14.5 Avisos de estatus a la Tienda Online

Para las pre-ordenes que se crearon con `orderNo`, el ERP-MX avisa cada cambio de estatus a la Tienda Online con un callback (guia de callbacks v1.1):

```http
POST {url de la Tienda Online}/api/bamboo/preorder-status
X-API-Key: {llave}
Content-Type: application/json
```

Se manda **un evento por almacen**: si la orden tiene renglones de tres almacenes, cada cambio genera tres eventos, uno con cada `warehouseCode`.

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

| Momento en el ERP | `status` |
| --- | --- |
| El CEDIS asigna la orden a un surtidor (`Asignada`) | `SENT_TO_CEDIS` |
| Primera pieza surtida de un almacen, o la orden queda `Surtida` | `IN_PICKING` |
| La orden se valida (`Validada`) | `IN_PACKING_OR_REVIEW` |
| La orden se cancela (`Cancelada`) | `CANCELLED`, con `cancelledAt` |

| Campo | Descripcion |
| --- | --- |
| `orderNo` | El `orderNo` con el que se creo la pre-orden. |
| `customerCode` | Cliente de la pre-orden; vacio si no trae. |
| `bambooUpdatedAt` / `cancelledAt` | Fecha y hora del cambio en UTC (ISO 8601). |
| `bambooFolio` / `bambooOrderId` | Folio y `orderId` de la pre-orden en Bamboo. |
| `cedisCode` / `cedisName` | CEDIS de la orden (`cedisCode` con el que se creo). |
| `warehouseCode` | Almacen al que se refiere el evento (el de sus renglones). |

Reglas:

- Cada estatus se avisa **una sola vez por almacen**; volver a pasar por el mismo estatus no repite el aviso.
- `Agotado` y `Modificada` no generan aviso: para la tienda la orden sigue en `IN_PICKING`.
- `CONVERTED_TO_ORDER` no se manda: la respuesta `201` del `POST` (`14.2`) es la confirmacion de que el pedido se convirtio en pre-orden.
- `DELIVERED` todavia no se manda: la entrega ocurre en el POS al cobrar la orden de Kingdee y el ERP aun no la recibe.
- Si el aviso falla, la operacion del ERP no se detiene; el aviso queda registrado como pendiente en Bamboo.

---

## 15. Reabastecimientos (endpoint en ingles)

Solicitudes de reabastecimiento: mercancia que una tienda le pide a un CEDIS. Solo lectura: no modifica ni borra nada.

### Como se modela un reabastecimiento

Una solicitud pasa por dos documentos de Kingdee y una o mas camionetas:

1. **Surtido**: cuando el CEDIS cierra el surtido, Kingdee recibe la salida (`kingdeeDeliveryFolio`, `FBDC…`). Desde ese momento **las piezas ya salieron del CEDIS en Kingdee**, aunque fisicamente sigan ahi.
2. **Envios**: lo surtido se sube a una o mas camionetas (`shipments[]`). Una solicitud puede viajar en varias entregas.
3. **Recepcion**: cada entrega se recibe por separado cuando la tienda la confirma; eso crea la transferencia de entrada en Kingdee (`shipments[].kingdeeReceiptFolio`, `FBDR…`).

Por eso cada solicitud trae estas cantidades:

| Campo | Descripcion |
| --- | --- |
| `requested` | Piezas que pidio la tienda. |
| `picked` | Piezas que surtio el CEDIS (salida de Kingdee). |
| `shipped` | Piezas subidas a camioneta (todas las entregas). |
| `received` | Piezas de las entregas que la tienda ya recibio. |
| `inTransit` | `shipped − received`: en camino, sin recibir. |
| `pendingReceipt` | `picked − received`: ya salio del CEDIS en Kingdee pero la tienda no lo ha recibido (sigue en el CEDIS o en camino). **Es lo traspasado en sistema que fisicamente no ha llegado.** |

Cuando parte de una solicitud queda pendiente, el ERP la separa en una solicitud nueva (`BH2608-00001-02`): `parentFolio` apunta a la que la origino y `rootFolio` a la original.

**Pedidos del sistema de reabastecimiento (§16).** Cuando IT aprueba un pedido que llego por `POST /api/replenishment-orders`, Bamboo crea una solicitud (`BH…`) por cada CEDIS que tiene algo que surtir. Esa solicitud, y las que se separen de ella, traen `externalOrderNo` (el `order_no` del pedido) y `bambooOrderNo` (su `REAB-…` de ese CEDIS). En las solicitudes creadas en Bamboo los dos vienen en `null`. Antes de que IT apruebe, o si el CEDIS no tuvo nada que surtir, el `REAB-…` todavia no tiene solicitud: su estatus esta en `GET /api/replenishment-orders/{order_no}`.

### Estatus

| `status` | `statusRaw` en BambooERP | Significado |
| --- | --- | --- |
| `DRAFT` | Borrador | Carrito de la tienda; todavia no es solicitud. **Se excluye salvo que se pida.** |
| `PENDING` | Sin procesar | Enviada al CEDIS, sin empezar a surtir. |
| `IN_PICKING` | Surtido sin proceso, Surtido en proceso | Surtiendose. |
| `PICKED` | Surtido, Validar proceso, Validado por Seguridad, Sin enviar | Surtida (ya tiene salida en Kingdee), sin enviar. |
| `SHIPPED` | Enviado | En camino. |
| `RECEIVED` | Recibido | Recibida por la tienda. |
| `CANCELLED` | Cancelado | Cancelada. |

### 15.1 Listado de reabastecimientos

```http
GET https://orders-bamboonetapi.ddns.net/api/replenishments
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `status` | string | No | Uno o varios estatus separados por coma. Sin el, regresa todos menos `DRAFT`. Valores desconocidos regresan `400`. |
| `startDate` | date | No | Limite inferior de la fecha de creacion. |
| `endDate` | date | No | Limite superior de la fecha de creacion. Sin hora se incluye el dia completo. |
| `folio` | string | No | Coincidencia parcial en `folio` o `rootFolio`. |
| `branchCode` | string | No | Sucursal que recibe la mercancia (`starnet_branches.code`). Ejemplo: `801.10.02` |
| `warehouseCode` | string | No | Almacen que recibe la mercancia (la tienda). Ejemplo: `100202` |
| `sourceWarehouseCode` | string | No | Almacen que envia la mercancia (el CEDIS). Ejemplo: `80105` |
| `externalOrderNo` | string | No | `order_no` de pedidos del sistema de reabastecimiento, separados por comas (hasta 200): solo las solicitudes que salieron de ellos. Ejemplo: `BH20261207-801010301-001` |
| `page` | integer | No | Numero de pagina. Default `1`. |
| `pageSize` | integer | No | Tamano de pagina. Default `50`, maximo `200`. |

Ejemplos:

```http
GET https://orders-bamboonetapi.ddns.net/api/replenishments?status=PICKED,SHIPPED&warehouseCode=100202
GET https://orders-bamboonetapi.ddns.net/api/replenishments?branchCode=801.10.02&startDate=2026-11-01
GET https://orders-bamboonetapi.ddns.net/api/replenishments?folio=BH2608-00001
GET https://orders-bamboonetapi.ddns.net/api/replenishments?externalOrderNo=BH20261207-801010301-001,BH20261207-801010302-001
```

`status=PICKED,SHIPPED` responde "que ya se traspaso en sistema a esta tienda y no ha llegado": lean `quantities.pendingReceipt` de cada solicitud.

`pickedAt` es cuando se cerro el surtido (fecha de la salida de Kingdee, `kingdeeDeliveryFolio`); es `null` mientras la solicitud no se ha surtido. Como todas las fechas de esta API, va en hora local de Ciudad de Mexico sin offset.

### Respuesta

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
      "requestedBy": "Nombre del usuario",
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

### 15.2 Detalle de reabastecimiento

```http
GET https://orders-bamboonetapi.ddns.net/api/replenishments/{folio}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `folio` | string | Si | Folio exacto de la solicitud (`BH2609-00002`) o el `REAB-…` de un pedido del sistema de reabastecimiento (`REAB-000069`), que regresa la solicitud que se creo para el. |

Regresa `404` si ninguna solicitud tiene ese folio. Para un `REAB-…` sin solicitud (sin aprobar, rechazado, cancelado o sin nada que surtir) el `404` trae un `message` que lo explica. Misma cabecera que `15.1`, mas:

| Campo | Descripcion |
| --- | --- |
| `items[]` | Un renglon por producto **pedido**, incluidos los que no se surtieron. Cada uno con `productCode`, `product`, `model` (modelo del producto, p. ej. `LV22W35B`; `null` si no tiene), `requested`, `picked`, `shipped`, `received`, `inTransit`, `pendingReceipt` y `remark`. |
| `shipments[]` | Camionetas (entregas): `shipmentId`, `createdAt`, `received` (`true` cuando la tienda la confirmo), `receivedAt`, `kingdeeReceiptFolio` (`FBDR…`), `remark`, `units` e `items[]` (`productCode`, `quantity`). |

Los codigos de producto conservan los ceros a la izquierda: `03959` y `003959` son productos distintos.

### Respuesta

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

### 15.3 Inventario comprometido de los CEDIS

Existencia de cada CEDIS que Bamboo ya comprometio y que **Kingdee todavia cuenta**, por almacen y SKU. Solo da totales: no dice para que pedido ni para que destino. Es la misma regla con la que Bamboo topa lo que surte un CEDIS al aprobar un pedido de reabastecimiento (el "disponible" que ve IT), asi que `availableQty` aqui y en Bamboo coinciden.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/inventory/committed?warehouseCodes=80103,80105&skus=000449
X-API-Key: {llave de lectura}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `warehouseCodes` | string | No | Codigos de almacen separados por coma. Sin el: los CEDIS (almacenes que se llaman "Cedis" o con categoria CEDIS). |
| `skus` | string | No | SKUs separados por coma (hasta 500). Sin el: todos los SKU con algo comprometido. |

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

| Campo | Descripcion |
| --- | --- |
| `asOf` | Momento en que se leyeron los datos (hora de la Ciudad de Mexico). Los datos son en vivo: se leen en cada llamada. |
| `erpStock` | Existencia del almacen segun la copia de Kingdee que tiene Bamboo. |
| `committedSalesQty` | Apartado por ventas en surtido, empaque o esperando salir. |
| `committedReplenishmentQty` | Apartado por reabastecimientos de este CEDIS que aun no salen (de revision a surtido), para **cualquier** destino, incluidos los que se crean al aprobar pedidos de la API (seccion 16). |
| `committedQty` | `committedSalesQty + committedReplenishmentQty`. |
| `availableQty` | `erpStock − committedQty`, nunca menor a 0. Lo que el CEDIS todavia puede dar. |
| `pendingApiQty` | Piezas de pedidos de la API que siguen en revision (seccion 16, con la cantidad ya cambiada por IT si la cambio). **No** esta en `committedQty`: el inventario se aparta al aprobar el pedido. |

- Solo salen los pares con algo comprometido o pendiente; un par que no sale no tiene nada comprometido (`availableQty = erpStock`).
- Cuando la mercancia sale del CEDIS, Kingdee la descuenta y deja de contar como comprometida aqui.

---

### 15.4 Bloqueos de reabastecimiento por tienda

Lo que cada tienda **no puede pedir, o solo puede pedir hasta un maximo al dia**, por tienda y SKU, tal como lo aplica Bamboo cuando una tienda pide un reabastecimiento. Reemplaza las listas en Excel: sincronizarlo cada 5–10 minutos. Los datos son en vivo (se leen en cada llamada).

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/reab/blocks?storeCode=801010306&page=1&pageSize=200
X-API-Key: {llave de lectura}
```

| Parametro | Tipo | Requerido | Descripcion |
| --- | --- | --- | --- |
| `storeCode` | string | No | Una tienda (`store_code` de la seccion 16.4, p. ej. `801010306`), o `*`. Sin el: todas las tiendas. Una tienda que no existe responde `400`. |
| `skus` | string | No | SKUs separados por coma. Sin el: todos los SKU con alguna restriccion. |
| `page` | int | No | Pagina, desde 1. Por omision 1. |
| `pageSize` | int | No | Renglones por pagina. Por omision 200, hasta 2000. |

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

| Campo | Descripcion |
| --- | --- |
| `storeCode` | Tienda del sistema de reabastecimiento, o `*`: las reglas de todas las tiendas, para una tienda que no esta en la tabla de tiendas. |
| `blockMode` | `ALWAYS`: la tienda nunca lo puede pedir. `GE2`: lo puede pedir solo mientras su existencia **disponible** sea 0 o 1 pieza (con 2 o mas queda bloqueado), hasta `maxPieces` al dia. `NONE`: sin bloqueo, solo el maximo al dia. |
| `maxPieces` | Lo mas que la tienda puede pedir del SKU **en un dia, sumando todas las solicitudes de ese dia** (no por pedido). `0` con `ALWAYS`. `null`: sin maximo al dia, o el maximo esta en cajas y el SKU no tiene piezas por caja en Bamboo (entonces Bamboo no lo topa). |
| `maxBoxes` | Maximo al dia en cajas cuando se capturo en cajas; `null` si se capturo en piezas. |
| `piecesPerBox` | Piezas por caja en Bamboo; `null` si no esta capturado. |
| `maxRaw` | El maximo como se capturo: `2箱` (cajas), `5` (piezas) o `0`. |
| `ruleText` / `ruleTextEs` | La regla en palabras, en chino y en espanol. |
| `sources` | Listas de Bamboo donde esta el SKU: `DEFINITIVE` (bloqueado en todas las tiendas), `STORE_DEFINITIVE` (bloqueado en esta tienda), `CLEARANCE` (liquidacion en todas), `STORE_CLEARANCE` (liquidacion en esta tienda), `IN_STOCK` (con existencia no se pide) y `DAILY_MAX`. |

Como convierte Bamboo sus listas en `blockMode` y `maxPieces`:

| Lista de Bamboo | `blockMode` | `maxPieces` |
| --- | --- | --- |
| Bloqueo definitivo (todas las tiendas o solo esta) | `ALWAYS` | `0` |
| Liquidacion (todas las tiendas o solo esta) o "con existencia no se pide" | `GE2` | Su maximo al dia; sin maximo, 3 cajas si el SKU tiene mas de 1 pieza por caja |
| Solo maximo al dia | `NONE` | Su maximo al dia |

- **Los renglones de una tienda estan completos**: ya incluyen las reglas de todas las tiendas. No sumar los renglones `*` a una tienda que tiene los suyos.
- Una tienda + SKU que no sale no tiene restriccion.
- El "disponible" de `GE2` es la existencia de la tienda menos lo que Bamboo ya le aparta (ventas en surtido), sumando la sucursal y su almacen; no es la existencia bruta.
- Una regla capturada para un almacen de la tienda (piso o bodega) vale para toda la tienda.
- Los CEDIS no tienen restricciones.

---

### 15.5 Reservas de clientes dentro de la existencia de la tienda

Piezas que **Kingdee cuenta como existencia de una tienda pero que no están ahí físicamente**. Cuando un CEDIS surte el pedido de un cliente, al cerrar el surtido la mercancía pasa a la tienda solo en papel, y sale con el ticket de venta. Mientras tanto la tienda muestra existencia que no tiene. Hay que restar `reservedQty` de la existencia de la tienda antes de calcular los días de rotación y la cantidad sugerida.

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/inventory/store-reservations?storeCodes=801010308&skus=000449
X-API-Key: {llave de lectura}
```

| Parámetro | Tipo | Requerido | Descripción |
| --- | --- | --- | --- |
| `storeCodes` | string | No | Tiendas (`store_code` de la sección 16.4), separadas por coma. Sin él: todas. Una tienda desconocida responde `400`. |
| `skus` | string | No | SKUs separados por coma (hasta 500). Sin él: todos los SKU con reservas o pedidos por surtir. |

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

| Campo | Descripción |
| --- | --- |
| `asOf` | Momento en que se leyeron los datos (hora de la Ciudad de México). Se leen en vivo en cada llamada. |
| `storeCode` | Tienda del sistema de reabastecimiento. |
| `warehouseCode` | Almacén de la tienda que tiene la reserva en Kingdee. |
| `erpStock` | Existencia de ese almacén según la copia de Kingdee en Bamboo, **con las reservas incluidas**. |
| `reservedQty` | Piezas de pedidos de clientes que no están en la tienda. |
| `stockWithoutReservations` | `erpStock − reservedQty`, nunca menor a 0. |
| `pendingOrdersQty` | Piezas de pedidos de clientes, con el pago validado o pendiente de validar, que el CEDIS no ha terminado de surtir. **No están en `erpStock`: no se restan.** Las cotizaciones sin pagar no se incluyen. |

- **Se resta del mismo almacén.** Las reservas entran al almacén de exhibición (p. ej. `100801`), que puede ser distinto del `warehouse_code` de la tienda en la sección 16.4 (p. ej. `100802`). Si suman los almacenes de la tienda, resten la suma de sus renglones; si solo leen `100802`, ahí no hay nada que restar.
- Un pedido pasa por los dos campos, nunca al mismo tiempo: está en `pendingOrdersQty` hasta que el CEDIS termina de surtirlo y entonces pasa a `reservedQty`. Si lo surten varios CEDIS, cada parte pasa por separado.
- `pendingOrdersQty` se reporta en el almacén de exhibición de la tienda que vendió, que es a donde va a entrar la mercancía. No cuenta lo que la tienda toma de su propia existencia. Solo se consideran pedidos de los últimos 120 días.
- Solo aparecen los pares con reservas o pedidos por surtir; el que no aparece no tiene. `reservedQty` puede venir en 0 cuando solo hay pedidos por surtir.
- Una reserva sale de la lista cuando se genera el ticket, la mercancía regresa al CEDIS o el pedido se cancela.
- Hay que leerla al mismo tiempo que la existencia. La copia de la existencia en Bamboo puede ir algunos minutos atrás, así que en una reserva nueva `reservedQty` puede ser mayor que `erpStock` por un momento.
- No resten la sección 15.3 de la existencia de la tienda: eso es lo que tiene comprometido el **CEDIS**.

---

## 16. Pedidos de reabastecimiento: escritura (endpoint en ingles)

Pedidos que manda **el sistema de reabastecimiento de tiendas a Bamboo** ("Pestaña 1" de la propuesta de reabastecimiento V0.2, contrato V1.3). Bamboo los valida, los guarda y contesta.

:::warning Solo en pruebas
Disponible solo en el servidor de pruebas (`http://pfconexionlinkbits.ddns.net:50780`) desde el 2026-12-02. En produccion estas rutas responden `404` hasta que se activen.

Todo pedido aceptado entra en `pending_it_review`. Desde el 2026-12-07 IT de la region es el **unico** paso de aprobacion (Defina ya no aprueba): IT puede cambiar la cantidad y el CEDIS de cada renglon, y al aprobar se crean las solicitudes de surtido de cada CEDIS y se mandan a bodega. Los callbacks ya estan hechos pero apagados (esperan la llave y la URL del sistema de reabastecimiento).
:::

| Accion | Metodo | Ruta |
| --- | --- | --- |
| Enviar un pedido | POST | `/api/replenishment-orders` |
| Cancelar un pedido | POST | `/api/replenishment-orders/{order_no}/cancel` |
| Consultar un pedido | GET | `/api/replenishment-orders/{order_no}` |

### Autenticacion

Encabezado `X-API-Key` con la **llave de escritura**. Es distinta de la llave de lectura que usan las demas secciones y se entrega por privado. Con la llave de lectura (o sin llave) la respuesta es `401`:

```json
{ "code": 40101, "message": "Missing or invalid X-API-Key (write key).", "data": null }
```

A diferencia del resto de esta API, los campos van en **snake_case** y toda respuesta trae `code`, `message` y `data`.

### 16.1 Enviar un pedido

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders
Content-Type: application/json
X-API-Key: {llave de escritura}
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

| Campo | Requerido | Regla | Error |
| --- | --- | --- | --- |
| `order.order_no` | Si | Llave de idempotencia. Letras, digitos, `.`, `_` o `-`, hasta 50 | 40004 |
| `order.store_code` | Si | Codigo Kingdee de la tienda (`801010301`), **no** `801.10.01`. Debe estar en la tabla de 16.4 | 40002 |
| — | — | Tienda habilitada (piloto) | 40005 |
| `order.original_order_no` | No | Solo al reenviar un pedido rechazado o cancelado | 40004 |
| `order.sku_count` | No | Si se manda, igual al numero de `sku_id` distintos | 40004 |
| `order.total_replenish_qty` | No | Si se manda, igual a la suma de `replenish_qty` | 40004 |
| `order.created_at` | No | ISO 8601 con offset | 40004 |
| `items[]` | Si | Al menos un renglon; una tienda por pedido | 40004 |
| `items[].line_no` | Si | Mayor a 0, sin repetir | 40004 |
| `items[].sku_id` | Si | Codigo Kingdee **como texto, tal cual**. No siempre son 6 digitos (`04854`): no rellenar ni recortar | 40004 / 40001 si no existe |
| `items[].source_warehouse_code` | Si | Codigo de CEDIS permitido para esa tienda (16.4) | 40003 |
| `items[].replenish_qty` | Si | Entero mayor a 0 (`1.5` se rechaza) | 40004 |
| `items[].carton_spec` | No | Mayor a 0 | 40004 |

- No se puede repetir el mismo `sku_id` + `source_warehouse_code` en dos renglones.
- `replenish_days`, `remark`, `operator_name`, `store_name`, `sku_model`, `source_warehouse_name` y `carton_spec` se guardan solo como referencia. Los demas campos extra se aceptan y se ignoran.
- El pedido se acepta o se rechaza completo; si se rechaza, no se guarda nada.

#### Datos de la tienda (V1.3, opcionales)

Desde el contrato V1.3 cada renglon puede traer una foto de la tienda **al momento del pedido**. Son solo de referencia: Bamboo se los muestra a IT mientras revisa el pedido (7 columnas en la tabla de partidas y los 12 en el detalle de cada renglon) y no los usa en ningun calculo.

```json
{ "line_no": 1, "sku_id": "000449", "source_warehouse_code": "80103", "replenish_qty": 12, "carton_spec": 12,
  "display_qty": 1679, "warehouse_qty": 1300, "transit_qty": 5300, "committed_qty": 0, "sales_30d": 45515,
  "monthly_sales": 21823.00, "total_turnover_days": 11.4, "replenished_turnover_days": 11.4,
  "unit_volume_m3": 0.000460, "carton_count": 1.00, "line_volume_m3": 0.006,
  "source_warehouse_available_qty": 498877 }
```

| Campo | Tipo (como se guarda) | Significado | En la tabla de partidas |
| --- | --- | --- | --- |
| `items[].display_qty` | int | Stock de exhibicion de la tienda | Si |
| `items[].warehouse_qty` | int | Stock de bodega de la tienda | Si |
| `items[].transit_qty` | int | Transito Kingdee: traspasos sin recibir | Si |
| `items[].committed_qty` | int | Pedido sin surtir | Si |
| `items[].sales_30d` | int | Venta de los ultimos 30 dias. Se omite si no hay dato | Si |
| `items[].monthly_sales` | decimal, 2 posiciones | Venta mensual promedio | Detalle |
| `items[].total_turnover_days` | decimal, 1 posicion | Rotacion antes del pedido: (exhibicion + bodega + transito) × 30 ÷ monthly_sales; `0.0` si monthly_sales es 0 | Si |
| `items[].replenished_turnover_days` | decimal, 1 posicion | Rotacion despues del pedido: (exhibicion + bodega + transito + cantidad final) × 30 ÷ monthly_sales | Si |
| `items[].unit_volume_m3` | decimal, 6 posiciones | Volumen de una pieza (caja exterior) en m³ | Detalle |
| `items[].carton_count` | decimal, 2 posiciones | Cajas del renglon: replenish_qty ÷ carton_spec | Detalle |
| `items[].line_volume_m3` | decimal, 3 posiciones | Volumen del renglon: replenish_qty × unit_volume_m3 | Detalle |
| `items[].source_warehouse_available_qty` | int | Disponible del CEDIS surtidor segun el sistema de reabastecimiento | Detalle |

- Todos son opcionales y **nunca rechazan un pedido**. Un valor que no es numero, o que no cabe en la columna, se guarda vacio. Los numeros pueden venir como texto o con exponente (`4.6e-05`); se redondean (la mitad hacia arriba) a las posiciones de la tabla.
- Son parte del contenido del pedido: reenviar el mismo `order_no` con cualquier valor distinto contesta `40901`.
- Los pedidos que llegaron antes de que Bamboo guardara estos campos se rellenaron con el cuerpo original de su llamada aceptada. Si ningun renglon del pedido los trae, Bamboo no muestra estas columnas.

**Aceptado** (HTTP 200). Bamboo crea **una solicitud por CEDIS**:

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

**Rechazado**. `code` es el del primer renglon con error y `errors[]` trae **todos**. Los errores de cabecera llevan `line_no: null`.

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

| HTTP | code | Caso | Que hacer |
| --- | --- | --- | --- |
| 200 | 0 | Aceptado, o reintento del mismo pedido | Guardar los `bamboo_order_no` |
| 400 | 40001 | El SKU no existe en Bamboo | Corregir; mandar `order_no` nuevo con `original_order_no` |
| 400 | 40002 | La tienda no esta en la tabla | Igual |
| 400 | 40003 | CEDIS no permitido para esa tienda | Igual |
| 400 | 40004 | Datos faltantes, mal formados o que no cuadran | Igual |
| 400 | 40005 | Tienda no habilitada (fuera del piloto) | Igual |
| 401 | 40101 | Falta la llave de escritura o es invalida | Revisar la llave |
| 409 | 40901 | El mismo `order_no` ya llego con otro contenido | Revision manual |
| 500 | 50000 | Error interno | Reintentar con el **mismo** `order_no` |

**Idempotencia:** el mismo `order_no` con el mismo contenido devuelve la **respuesta original** (los mismos `REAB-…`), aunque el pedido se haya cancelado despues. Con contenido distinto devuelve `40901`.

### 16.2 Cancelar un pedido

```http
POST http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders/{order_no}/cancel
Content-Type: application/json
X-API-Key: {llave de escritura}

{ "reason": "La tienda ya no lo necesita" }
```

`reason` es opcional (hasta 500 caracteres).

```json
{ "code": 0, "message": "success",
  "data": { "order_no": "BH20261202-801010301-001", "status": "cancelled", "cancelled_at": "2026-12-02T10:05:00.123" } }
```

- Solo antes de la aprobacion (`pending_it_review`, `rejected`). Se cancelan todas las solicitudes Bamboo del pedido.
- Cancelar dos veces devuelve el mismo exito.
- `404` / `40401`: el `order_no` no existe. `409` / `40902`: ya hay una solicitud aprobada; pedirlo a IT de Bamboo.
- No hay modificacion: se cancela y se manda otro pedido con `original_order_no`.

### 16.3 Consultar un pedido

```http
GET http://pfconexionlinkbits.ddns.net:50780/api/replenishment-orders/{order_no}
X-API-Key: {llave de escritura}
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

| Campo | Significado |
| --- | --- |
| `rejected_step` | Quien lo rechazo: `it_review` (IT de la region; `approval` solo en pedidos que rechazo Defina antes del 2026-12-07). `null` si nunca se rechazo |
| `rejected_at`, `reject_reason` | Cuando y por que se rechazo (en Bamboo el motivo es obligatorio) |
| `bamboo_orders[]` | Una por CEDIS. Si IT movio un renglon a un CEDIS que el pedido no tenia, Bamboo agrega aqui un `REAB-…` nuevo. Una solicitud cuyos renglones se movieron todos a otro CEDIS se queda con `lines` = `0` |
| `bamboo_orders[].supply_order_no` | Folio de la solicitud de surtido del CEDIS (`BH…`), que se crea cuando aprueba IT. `null` antes, o si el CEDIS no tiene nada que surtir |
| `bamboo_orders[].supply_status` | Mismos valores que el callback: `approved`, `picking`, `picked`, `shipped`, `received`, `cancelled` (`cancelled` tambien cuando el CEDIS no tenia disponible). `null` antes de aprobar |
| `items[].source_warehouse_code`, `items[].bamboo_order_no` | CEDIS que surte el renglon y su solicitud **despues** de la revision de IT (IT puede cambiar el CEDIS; ver 16.5) |
| `items[].reviewed_qty` | Cantidad despues de la revision: IT de la region puede subirla, bajarla o dejarla en `0` (en multiplos de `carton_spec`, con motivo). Es igual a `replenish_qty` si nadie la cambio |
| `items[].approved_qty` | Piezas que surte el CEDIS: `reviewed_qty` topado a su disponible neto, redondeado hacia abajo a `carton_spec`. `0` = no se surte. `null` antes de aprobar |

La aprobacion de IT sustituye la revision del CEDIS: la solicitud de surtido pasa directo a surtido.

Las fechas de Bamboo van en hora local de Ciudad de Mexico sin offset. `order_no` desconocido: `404` / `40401`.

### 16.4 Tiendas y CEDIS permitidos

| `store_code` | Tienda | `source_warehouse_code` permitidos |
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
| 801020114 | Sucursal Merida | 80103, 80105, 80107 |

CEDIS: `80103` Pantaco 105, `80105` Vallejo, `80107` Montevideo, `101301` Peru, `80108` Gonzalez Gallo, `80110` Molina, `80111` San Martin, `80102` Apodaca.

:::note Catalogo de pruebas
La base de pruebas tiene un catalogo de productos mas viejo: algunos SKU nuevos (por ejemplo `004269`) responden `40001` en pruebas aunque existan en produccion.
:::

### 16.5 Estatus y callback

Estatus de un pedido y de cada solicitud Bamboo: `pending_it_review` → `approved` (o `rejected`) → `picking` → `picked` → `shipped` → `received`, o `cancelled`. `pending_approval` (Defina) ya no se usa desde el 2026-12-07.

Bamboo hace `POST` de un callback al sistema de reabastecimiento en cada cambio, **un callback por solicitud Bamboo** (por CEDIS), con `event_id` como llave de idempotencia (apagado en pruebas hasta que el sistema de reabastecimiento de su llave y su URL):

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

`change_log` trae cada cambio que hizo IT en la revision: de cantidad (`qty_after` = `0` significa que ese SKU no se surte) y de CEDIS (`source_warehouse_before` → `source_warehouse_after`; los dos en `null` si solo cambio la cantidad). `requested_qty` conserva la cantidad original.

Las cantidades son acumuladas; `change_type` (`unchanged`, `modified`, `added`, `deleted`) compara lo aprobado contra lo pedido, por SKU de esa solicitud.

**Cambio de CEDIS.** IT puede mover un renglon a cualquier almacen de Bamboo cuyo nombre diga "CEDIS" (por ejemplo `100702` Cedis Arcos o `80104` Cedis Ceylan), con motivo. El renglon sale de la solicitud del CEDIS que pidieron y pasa a la del CEDIS nuevo; si el pedido no tenia una para ese CEDIS, Bamboo la crea (un `REAB-…` nuevo que el sistema de reabastecimiento no recibio en la respuesta de 16.1). En los callbacks:

- solicitud del CEDIS que pidieron: el SKU viene con su `requested_qty` y `approved_qty` = `0`, `change_type` = `deleted`;
- solicitud del CEDIS nuevo: el SKU viene con `requested_qty` = `0` y lo aprobado, `change_type` = `added`;
- el cambio sale en el `change_log` de las dos solicitudes.

Un mismo SKU no puede ir dos veces en un CEDIS del mismo pedido; en ese caso IT cambia la cantidad del renglon que ya existe.
