# Práctica 04 — Caso 02: Compra a crédito, rechazo de mensualidad, reclamación y reenvío

**Base de datos:** `db_test_7b`  
**Gestor:** MySQL 8.0 / MySQL Workbench  
**Modalidad:** Simulación académica, sin operaciones bancarias ni entregas reales  
**Estado documentado:** compra original entregada, reclamación registrada y envío de reemplazo generado. La entrega efectiva del reemplazo **no fue confirmada**.

## 1. Objetivo

Simular el proceso de compra de diez productos de un usuario ya registrado, con domicilio laboral y tarjeta de crédito de prueba. Registrar seis mensualidades; autorizar las primeras cinco y rechazar la sexta por exceso del límite de crédito. Después, registrar la entrega original, una reclamación por un artículo dañado y un segundo envío de reemplazo, preservando el historial de la compra y sin generar cargos adicionales.

> **Alcance:** todos los datos de pago, paquetería y direcciones empleados en esta práctica son simulados. El saldo de la sexta mensualidad **no se considera liquidado**. El estado `Delivered` de la orden identifica la **entrega original**; no demuestra la recepción posterior del reemplazo.

## 2. Datos de la simulación

| Concepto | Dato |
|---|---|
| Comprador existente | `tb_users.ID = 13`, usuario `sim03_t1_00001` |
| Vendedor de prueba | `tb_users.ID = 11`, usuario `maria` |
| Orden | `tb_buyer_orders.ID = 2` |
| Número de productos distintos | 10 |
| Unidades compradas | 30 |
| Subtotal y costo total de la orden | **$38,637.34 MXN** (envío $0.00) |
| Dirección | Etiqueta `Trabajo`, domicilio ficticio en Xicotepec, Puebla |
| Método de pago | `CREDIT_CARD`, proveedor `SIMULADOR_P04`, terminación ficticia `5678` |
| Plazo | 6 mensualidades |
| Pagos autorizados | 5 |
| Pago rechazado | 1, motivo simulado: límite de crédito excedido |
| Saldo de la mensualidad rechazada | **$6,439.54 MXN** |
| Artículo reclamado | Producto 6330, teclado mecánico retroiluminado Azul S2-1322 |
| Cantidad de reemplazo | 1 unidad |
| Envío original | ID 2, guía `P04-CASO2-ENVIO-0001` |
| Envío de reemplazo | ID 3, guía `P04-CASO2-REEMPLAZO-0002` |

### Productos de la orden

Los diez productos se eligieron con una consulta aleatoria de inventario disponible. Se conservaron sus IDs para que los datos de la operación coincidieran con la captura original.

| ID | Producto (nombre abreviado) | Cantidad | Precio unitario (MXN) | Subtotal (MXN) |
|---:|---|---:|---:|---:|
| 404 | Milwaukee Pulidora Compacto | 1 | 1,869.99 | 1,869.99 |
| 2305 | Tommy Hilfiger Cinturón Max | 2 | 307.00 | 614.00 |
| 2665 | Hot Wheels Set de arte Dorado | 5 | 821.50 | 4,107.50 |
| 2964 | Home Depot Sofá Max Verde | 2 | 1,082.50 | 2,165.00 |
| 5343 | Cuaderno profesional cuadrícula Gris S2-0335 | 3 | 175.68 | 527.04 |
| 5352 | Juego de herramientas de jardín de acero inoxidable | 3 | 860.87 | 2,582.61 |
| 5746 | Silla ergonómica respaldo de malla Beige S2-0738 | 4 | 3,434.54 | 13,738.16 |
| 5953 | Correa para perro ajustable Plata S2-0945 | 4 | 592.02 | 2,368.08 |
| 6260 | Sartén antiadherente 24 cm Gris S2-1252 | 1 | 692.56 | 692.56 |
| 6330 | Teclado mecánico retroiluminado Azul S2-1322 | 5 | 1,994.48 | 9,972.40 |
| **Total** | **10 productos distintos** | **30** | | **38,637.34** |

## 3. Desarrollo de la práctica

Los fragmentos siguientes documentan las operaciones principales. Son consultas representativas de los pasos ejecutados; los IDs de orden, carrito, método y devolución pueden cambiar si se repite la práctica en otra base. **No se deben volver a ejecutar inserciones o actualizaciones sobre este caso ya realizado**: sirven como referencia documental.

### Paso 1. Revisar usuarios, proveedores e inventario

Se consultaron usuarios activos que ya existían antes de la simulación, asociaciones proveedor-producto y diez artículos sin proveedor activo, con precio positivo y stock suficiente.

```sql
USE db_test_7b;

SELECT ID, nick, email
FROM tb_users
WHERE ID IN (11, 13);

SELECT p.ID, p.name, p.current_price, p.current_stock
FROM tb_products p
WHERE p.status = b'1'
  AND p.current_stock >= 5
  AND p.current_price > 0
  AND NOT EXISTS (
      SELECT 1 FROM tbd_products_users_providers pp
      WHERE pp.product_id = p.ID AND pp.status = b'1'
  )
ORDER BY RAND()
LIMIT 10;
```

Se fijaron los IDs seleccionados para asegurar reproducibilidad: `404, 2305, 5352, 5953, 6330, 6260, 2964, 5343, 5746, 2665`.

### Paso 2. Asociar los artículos al vendedor

Se registró la relación comercial de los diez artículos con el usuario vendedor 11 y el tipo de titularidad `Reseller`, evitando asociaciones duplicadas.

```sql
INSERT INTO tbd_products_users_providers
    (user_id, product_id, type_ownership, status)
SELECT 11, p.ID, 'Reseller', b'1'
FROM tb_products p
WHERE p.ID IN (404,2305,5352,5953,6330,6260,2964,5343,5746,2665)
  AND p.status = b'1'
  AND p.current_stock >= 5
  AND NOT EXISTS (
    SELECT 1 FROM tbd_products_users_providers pp
    WHERE pp.user_id = 11 AND pp.product_id = p.ID
  );
```

### Pasos 3 y 4. Crear el carrito y añadir los diez artículos

Se creó o recuperó el carrito activo del usuario 13 y se añadieron los diez productos con cantidades predeterminadas de 1 a 5 unidades.

```sql
INSERT INTO tb_carts (user_ID, status)
SELECT 13, b'1'
WHERE NOT EXISTS (SELECT 1 FROM tb_carts WHERE user_ID = 13);

-- Cantidades utilizadas en el carrito:
-- 404=1, 2305=2, 5352=3, 5953=4, 6330=5,
-- 6260=1, 2964=2, 5343=3, 5746=4, 2665=5.

SELECT c.ID AS carrito_ID,
       COUNT(*) AS productos,
       SUM(ci.quantity) AS unidades,
       SUM(ci.quantity * p.current_price) AS total
FROM tb_carts c
JOIN tbd_carts_items ci ON ci.cart_ID = c.ID
JOIN tb_products p ON p.ID = ci.product_ID
WHERE c.user_ID = 13 AND ci.provider_ID = 11
GROUP BY c.ID;
```

**Resultado:** 10 artículos distintos, 30 unidades y $38,637.34 MXN.

### Paso 5. Crear la orden y sus partidas

Se generó una orden pendiente vinculada al comprador y vendedor, y se copiaron las diez partidas desde `tbd_carts_items` hacia `tbd_order_items`. En este esquema la columna `buyer_ID` ya había sido agregada durante el Caso 1.

```sql
-- Esquema de la inserción realizada:
INSERT INTO tb_buyer_orders
    (buyer_ID, seller_ID, subtotal, shipping_cost, fulfillment_status, status)
VALUES (13, 11, 38637.34, 0.00, 'Pending', b'1');

-- Para el caso ejecutado, la orden creada fue ID = 2.
-- Las partidas se registraron en tbd_order_items usando
-- seller_order_ID=2, los nombres/precios vigentes y
-- las cantidades copiadas del carrito.

SELECT oi.product_ID, oi.product_name, oi.quantity,
       oi.unit_price, oi.subtotal
FROM tbd_order_items oi
WHERE oi.seller_order_ID = 2
ORDER BY oi.product_ID;
```

### Paso 6. Registrar domicilio laboral

Se creó una dirección no predeterminada (`Trabajo`) para el comprador 13 en `tb_user_addresses`, acompañada por sus componentes de calle, colonia, ciudad, estado, código postal y país en `tbd_address_components`.

```sql
SELECT a.ID, a.user_ID, a.address_label,
       ac.component_type, ac.value
FROM tb_user_addresses a
JOIN tbd_address_components ac ON ac.address_ID = a.ID
WHERE a.user_ID = 13 AND a.address_label = 'Trabajo'
ORDER BY ac.ID;
```

### Paso 7. Registrar tarjeta de crédito simulada

Se añadió un método de pago del catálogo `CREDIT_CARD` con la referencia de prueba `P04-CASO2-CREDITO-13` y únicamente los últimos cuatro dígitos `5678`. **No se registró un número real de tarjeta.**

```sql
SELECT m.ID, m.user_ID, t.code AS tipo,
       m.provider, m.provider_method_ref, m.last_four
FROM tbd_user_payment_methods m
JOIN tbc_payment_methods_types t
  ON t.ID = m.payment_method_type_ID
WHERE m.user_ID = 13
  AND m.provider_method_ref = 'P04-CASO2-CREDITO-13';
```

### Paso 8. Registrar seis mensualidades

Se insertaron seis registros en `tb_payments` inicialmente pendientes (`status IS NULL`). Los cinco primeros se calcularon con `ROUND(subtotal / 6, 2)` y el último ajustó la diferencia de centavos.

| Mensualidad | Importe (MXN) | Resultado final |
|---:|---:|---|
| 1 | 6,439.56 | Autorizada |
| 2 | 6,439.56 | Autorizada |
| 3 | 6,439.56 | Autorizada |
| 4 | 6,439.56 | Autorizada |
| 5 | 6,439.56 | Autorizada |
| 6 | **6,439.54** | **Rechazada: límite de crédito excedido** |
| **Total** | **38,637.34** | **Saldo rechazado: 6,439.54** |

```sql
SELECT p.ID, p.order_ID, p.amount,
       CASE WHEN p.status IS NULL THEN 'Pendiente'
            WHEN p.status = b'1' THEN 'Autorizado'
            ELSE 'Rechazado' END AS estado
FROM tb_payments p
WHERE p.order_ID = 2
ORDER BY p.ID;
```

**Nota de modelado:** `tb_payments` no guarda el número de mensualidad ni su fecha de vencimiento; se identificó su secuencia por el orden de IDs para esta simulación. No se implementó un calendario de cobranza recurrente.

### Paso 9. Registrar la respuesta del banco simulado

Se generaron seis movimientos en `tb_payment_transaction`: cinco aprobados (`status=b'1'`) y uno rechazado (`status=b'0'`). El motivo se expresó mediante la referencia `SIM-P04-C2-LIMITE-EXCEDIDO-06`, ya que el esquema no tiene un campo especializado para código de rechazo.

```sql
SELECT p.ID AS pago_ID, p.amount,
       t.transaction_ref,
       CASE WHEN p.status = b'1' THEN 'AUTORIZADO'
            WHEN p.status = b'0' THEN 'RECHAZADO'
            ELSE 'PENDIENTE' END AS resultado
FROM tb_payments p
JOIN tb_payment_transaction t ON t.payment_ID = p.ID
WHERE p.order_ID = 2
ORDER BY p.ID;
```

**Resultado:** cinco operaciones autorizadas, una rechazada y saldo de **$6,439.54 MXN**. No se modificó el rechazo para fingir un pago completo.

### Pasos 10 y 11. Aceptar, preparar y enviar el pedido

La orden avanzó `Pending` → `Accepted` → `Preparing` → `Sent`. Se insertó en `tb_shipments` el primer envío al domicilio `Trabajo`, con paquetería `DHL SIMULADO` y guía `P04-CASO2-ENVIO-0001`. Su procesamiento pese al último pago rechazado forma parte del escenario académico de compra financiada.

### Pasos 12 y 13. Confirmar entrega original y elegir producto dañado

La orden avanzó de `Sent` a `Delivered` al simular la entrega inicial. Se revisaron las diez partidas y se seleccionó el **producto 6330**, del cual se compraron **5 unidades**, para reclamar **1 unidad dañada**.

### Paso 14. Registrar la reclamación

El esquema real revisado en Workbench contiene las siguientes tablas:

- `tb_returns`: `ID`, `order_ID`, `reason`, `status` (BIT), `creation_date`, `created_at`, `created_by`, `last_update`.
- `tbd_return_items`: `return_ID`, `product_ID`, `quantity`, `creation_date`, `created_at`, `created_by`, `last_update`.

Se registró una reclamación activa para la orden 2 y un detalle vinculado al producto 6330 con cantidad 1.

```sql
SELECT r.ID AS reclamacion_ID, r.order_ID,
       ri.product_ID, ri.quantity,
       r.reason, r.status + 0 AS activa
FROM tb_returns r
JOIN tbd_return_items ri ON ri.return_ID = r.ID
WHERE r.order_ID = 2 AND ri.product_ID = 6330;
```

**Limitación:** `tb_returns.status` es un BIT de activación, no un flujo de estados `Requested / Approved / Completed`. Por tanto, el registro activo **no prueba una aprobación o resolución formal**.

### Paso 15. Registrar el envío de reemplazo

Se creó un segundo registro en `tb_shipments` para la misma orden y el mismo domicilio laboral, sin modificar la orden original ni registrar un nuevo cargo al comprador.

```sql
SELECT s.ID AS envio_ID, s.order_ID,
       s.tracking_number, s.carrier,
       a.address_label AS domicilio
FROM tb_shipments s
JOIN tb_user_addresses a ON a.ID = s.address_ID
WHERE s.order_ID = 2
  AND s.tracking_number IN (
      'P04-CASO2-ENVIO-0001',
      'P04-CASO2-REEMPLAZO-0002'
  )
ORDER BY s.ID;
```

| Envío | ID | Guía | Domicilio |
|---|---:|---|---|
| Original | 2 | `P04-CASO2-ENVIO-0001` | Trabajo |
| Reemplazo | 3 | `P04-CASO2-REEMPLAZO-0002` | Trabajo |

El `COMMIT` del envío de reemplazo aparece en el historial de ejecución de Workbench.

### Paso 16. Revisar inventario y auditoría

Se verificó que el teclado 6330 tenía 167 unidades, con 5 unidades en la compra y 1 en la reclamación. La consulta de auditoría de `tb_logs` por producto 6330 mostró únicamente el evento de creación, sin una actualización previa visible en ese filtro. Esto motivó la comprobación y ajuste explícito de existencias.

### Paso 17. Actualizar inventarios

Se descontaron las 30 unidades de la compra original y **1 unidad adicional** correspondiente al reemplazo del teclado 6330. Se usaron condiciones contra los inventarios iniciales para evitar un segundo descuento accidental. Workbench mostró **10 filas actualizadas**, con los siguientes inventarios finales:

| Producto ID | Existencias iniciales | Compradas | Reemplazo | Existencias finales |
|---:|---:|---:|---:|---:|
| 404 | 7 | 1 | 0 | 6 |
| 2305 | 26 | 2 | 0 | 24 |
| 2665 | 725 | 5 | 0 | 720 |
| 2964 | 88 | 2 | 0 | 86 |
| 5343 | 445 | 3 | 0 | 442 |
| 5352 | 97 | 3 | 0 | 94 |
| 5746 | 355 | 4 | 0 | 351 |
| 5953 | 54 | 4 | 0 | 50 |
| 6260 | 527 | 1 | 0 | 526 |
| 6330 | 167 | 5 | 1 | **161** |

```sql
SELECT p.ID, p.name, p.current_stock AS inventario_final
FROM tb_products p
WHERE p.ID IN (404,2305,2665,2964,5343,5352,5746,5953,6260,6330)
ORDER BY p.ID;
```

La verificación de la captura confirma los valores finales; si se consulta una sesión nueva, también puede confirmarse que la transacción fue persistida.

### Paso 18. Verificación general

La última consulta consolidada devolvió:

| Orden | Estado | Pagos autorizados | Pagos rechazados | Saldo rechazado | Reclamaciones | Envíos |
|---:|---|---:|---:|---:|---:|---:|
| **2** | **Delivered** | **5** | **1** | **$6,439.54** | **1** | **2** |

```sql
SELECT o.ID AS orden,
       o.fulfillment_status AS estado_orden,
       (SELECT COUNT(*) FROM tb_payments p
        WHERE p.order_ID=o.ID AND p.status=b'1') AS pagos_autorizados,
       (SELECT COUNT(*) FROM tb_payments p
        WHERE p.order_ID=o.ID AND p.status=b'0') AS pagos_rechazados,
       (SELECT COALESCE(SUM(p.amount),0) FROM tb_payments p
        WHERE p.order_ID=o.ID AND p.status=b'0') AS saldo_rechazado,
       (SELECT COUNT(*) FROM tb_returns r
        JOIN tbd_return_items ri ON ri.return_ID=r.ID
        WHERE r.order_ID=o.ID AND ri.product_ID=6330) AS reclamaciones,
       (SELECT COUNT(*) FROM tb_shipments s
        WHERE s.order_ID=o.ID) AS envios
FROM tb_buyer_orders o
WHERE o.ID=2 AND o.buyer_ID=13;
```

## 4. Evidencias

Las capturas se guardan en la carpeta `evidencias/` junto a este README. Los vínculos siguientes utilizan los nombres propuestos durante el desarrollo: **comprueba que los archivos realmente estén presentes con estos nombres** (en GitHub las mayúsculas y minúsculas importan).

| # | Evidencia | Descripción |
|---:|---|---|
| 01 | [Evidencia_01_Usuarios.png](evidencias/Evidencia_01_Usuarios.png) | Usuarios activos previamente registrados |
| 02 | [Evidencia_02_Proveedores.png](evidencias/Evidencia_02_Proveedores.png) | Productos con proveedor registrado |
| 03 | [Evidencia_03_Productos.png](evidencias/Evidencia_03_Productos.png) | Diez productos aleatorios seleccionados |
| 04 | [Evidencia_04_Productos_Proveedor.png](evidencias/Evidencia_04_Productos_Proveedor.png) | Asociación de los diez productos al vendedor |
| 05 | [Evidencia_05_Carrito.png](evidencias/Evidencia_05_Carrito.png) | Carrito del comprador 13 |
| 06 | [Evidencia_06_Productos_Carrito.png](evidencias/Evidencia_06_Productos_Carrito.png) | Partidas del carrito |
| 07 | [Evidencia_07_Total_Carrito.png](evidencias/Evidencia_07_Total_Carrito.png) | Cantidad y total del carrito |
| 08 | [Evidencia_08_Orden_Compra.png](evidencias/Evidencia_08_Orden_Compra.png) | Orden de compra creada |
| 09 | [Evidencia_09_Detalle_Orden.png](evidencias/Evidencia_09_Detalle_Orden.png) | Diez partidas de la orden |
| 10 | [Evidencia_10_Domicilio_Trabajo.png](evidencias/Evidencia_10_Domicilio_Trabajo.png) | Dirección laboral |
| 11 | [Evidencia_11_Tarjeta_Credito.png](evidencias/Evidencia_11_Tarjeta_Credito.png) | Método de crédito ficticio |
| 12 | [Evidencia_12_Mensualidades.png](evidencias/Evidencia_12_Mensualidades.png) | Seis cuotas registradas |
| 13 | [Evidencia_13_Total_Mensualidades.png](evidencias/Evidencia_13_Total_Mensualidades.png) | Verificación de suma de cuotas |
| 14 | [Evidencia_14_Transacciones_Bancarias.png](evidencias/Evidencia_14_Transacciones_Bancarias.png) | Cinco autorizaciones y un rechazo |
| 15 | [Evidencia_15_Resumen_Pagos.png](evidencias/Evidencia_15_Resumen_Pagos.png) | Resumen financiero y saldo pendiente |
| 16 | [Evidencia_16_Orden_Preparada.png](evidencias/Evidencia_16_Orden_Preparada.png) | Estado de preparación de orden |
| 17 | [Evidencia_17_Envio_Inicial.png](evidencias/Evidencia_17_Envio_Inicial.png) | Primera guía de envío |
| 18 | [Evidencia_18_Primera_Entrega.png](evidencias/Evidencia_18_Primera_Entrega.png) | Primera entrega confirmada |
| 19 | [Evidencia_19_Productos_Entregados.png](evidencias/Evidencia_19_Productos_Entregados.png) | Diez artículos entregados |
| 20 | [Evidencia_20_Reclamacion_Producto.png](evidencias/Evidencia_20_Reclamacion_Producto.png) | Reclamación del producto 6330 |
| 21 | [Evidencia_21_Envio_Reemplazo.png](evidencias/Evidencia_21_Envio_Reemplazo.png) | Envío original y nuevo envío de reemplazo |
| 22 | [Evidencia_22_Inventario_Final.png](evidencias/Evidencia_22_Inventario_Final.png) | Existencias finales actualizadas |
| 23 | [Evidencia_23_Verificacion_Final.png](evidencias/Evidencia_23_Verificacion_Final.png) | Resumen de pagos, reclamación y envíos |

### Estructura sugerida del repositorio

```text
Practica04/
└── Casos/
    └── Caso02_ReclamacionReenvio/
        ├── README.md
        └── evidencias/
            ├── Evidencia_01_Usuarios.png
            ├── ...
            └── Evidencia_23_Verificacion_Final.png
```

## 5. Observaciones técnicas

1. **No hay operación bancaria real.** La autorización y el rechazo fueron registrados en tablas de prueba.
2. **La sexta cuota permanece rechazada.** El saldo de $6,439.54 MXN continúa pendiente; no debe describirse la orden como totalmente pagada.
3. **El estado `Delivered` corresponde al pedido original.** El segundo envío está registrado, pero los campos existentes no demuestran una entrega efectiva del reemplazo.
4. **La reclamación existe, pero no tiene un estado de resolución granular.** El campo `status` de `tb_returns` es BIT, no un catálogo de aprobación, devolución o resolución.
5. **La guía de reemplazo no identifica por sí sola el producto reenviado.** La vinculación con el teclado ID 6330 queda documentada por la reclamación y el contexto de la simulación; para trazabilidad completa en un sistema real convendría una relación explícita entre envío y artículos reemplazados.
6. **La actualización del inventario fue manual y verificada.** Se descontaron las existencias de la compra inicial y la unidad de reemplazo; antes de repetir la práctica conviene utilizar un respaldo o una nueva orden para no descontar dos veces.
7. **Capturas y nombres.** Los nombres en esta lista son los establecidos durante la práctica. Es necesario conservarlos o corregir las rutas si fueron guardados con nombres diferentes.

## 6. Conclusión

Se simuló una compra de diez productos por **$38,637.34 MXN**, registrada mediante una tarjeta de crédito ficticia y dividida en seis mensualidades. Se autorizaron cinco pagos y se rechazó el último, dejando **$6,439.54 MXN** de saldo pendiente. El pedido original fue marcado como entregado en el domicilio laboral. Posteriormente se registró una reclamación por **una unidad dañada del teclado ID 6330** y se creó un segundo envío de reemplazo sin cargo adicional, preservando la primera guía y actualizando el inventario de los diez productos.

El caso cumple la simulación del **registro del reclamo y generación del reenvío**. Como límites documentales quedan pendientes la confirmación de entrega del reemplazo y una resolución formal de la reclamación, operaciones que el flujo realizado y los campos actuales no acreditan.
