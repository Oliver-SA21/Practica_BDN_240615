# Práctica 04 — Caso 03: Cancelación parcial y reembolso

## 1. Objetivo

Simular una compra de **tres productos asociados a una misma categoría**, registrar un medio digital Spin como opción de pago, realizar **un único cobro en efectivo simulado**, cancelar **uno de los tres artículos**, registrar el reembolso parcial correspondiente y entregar los **dos productos restantes**, conservando los movimientos originales en la base de datos.

> **Alcance de la evidencia:** se revisó el contenido del archivo `Caso03_CancelacionParcial.rar` y se confirmó que contiene las **23 imágenes** enumeradas abajo. Se pudieron inspeccionar directamente algunas capturas de resultados (orden, pago, reembolso y entrega); otras imágenes estaban comprimidas en RAR y no pudieron abrirse en este entorno. Por tanto, las operaciones adicionales se describen según el procedimiento ejecutado durante la práctica y el nombre de sus evidencias, sin presentarlas como verificadas independientemente. **No se incluye evidencia del descuento final de inventario.**

## 2. Entorno de trabajo

- **Gestor:** MySQL 8.0 y MySQL Workbench.
- **Base de datos:** `db_test_7b`.
- **Comprador:** `tb_users.ID = 14` — `sim03_t1_00002`.
- **Vendedor/proveedor:** `tb_users.ID = 11` — `maria`.
- **Carrito:** ID `3`.
- **Orden:** ID `3`.
- **Categoría:** `Maternidad`, ID `61` (según las relaciones registradas en la BD).
- **Pago:** ID `9`, tipo `CASH`, aprobado mediante operación simulada.
- **Reembolso:** ID `1`.
- **Guía de envío:** `P04-CASO3-ENVIO-0001`.

**Nota de calidad de datos:** los nombres de los tres productos no parecen propios de la categoría Maternidad. La práctica utiliza la clasificación realmente registrada en MySQL, no una reclasificación inventada.

## 3. Productos y cantidades

| Producto ID | Producto | Cantidad original | Precio unitario (MXN) | Resultado |
|---:|---|---:|---:|---|
| 20 | Total Compresor | 1 | $4,642.99 | Se conserva y entrega |
| 29 | Lenovo Laptop Basic | 1 | $14,854.50 | Cancelado y reembolsado |
| 36 | Nike Casco | 1 | $11,935.99 | Se conserva y entrega |
| | **Total inicial** | **3** | **$31,433.48** | |

### Conciliación económica

| Concepto | MXN |
|---|---:|
| Cobro único original en efectivo simulado | $31,433.48 |
| Reembolso por producto 29 | −$14,854.50 |
| **Importe neto conservado** | **$16,578.98** |

La orden original conserva su subtotal histórico de `$31,433.48`; el importe neto se obtiene **restando** el registro de `tb_refunds`. No se registró un segundo cobro por Spin.

## 4. Desarrollo del caso

### 4.1. Selección del comprador y de los productos

Se consultaron `tb_users`, `tbc_categories` y `tbd_products_categorias` para escoger un comprador existente y tres productos activos de una categoría común. Se escogió la categoría `61` y los productos `20`, `29` y `36`.

```sql
USE db_test_7b;

SELECT ID AS comprador_ID, nick AS usuario, email, status + 0 AS activo
FROM tb_users
WHERE ID = 14;

SELECT c.ID AS categoria_ID, c.name AS categoria,
       p.ID AS producto_ID, p.name AS producto,
       p.current_price AS precio, p.current_stock AS inventario
FROM tbc_categories c
JOIN tbd_products_categorias pc ON pc.category_id = c.ID
JOIN tb_products p ON p.ID = pc.product_id
WHERE c.ID = 61
  AND c.status = b'1' AND pc.status = b'1' AND p.status = b'1'
  AND p.ID IN (20, 29, 36)
ORDER BY p.ID;
```

### 4.2. Asociación al vendedor y creación del carrito

Los productos quedaron asociados al proveedor de pruebas `11` mediante `tbd_products_users_providers`. Se utilizó el carrito `3` del comprador `14` para agregar una unidad de cada artículo.

```sql
SELECT pp.user_id AS vendedor_ID, pp.product_id AS producto_ID,
       p.name AS producto, c.name AS categoria,
       p.current_price AS precio, p.current_stock AS inventario
FROM tbd_products_users_providers pp
JOIN tb_products p ON p.ID = pp.product_id
JOIN tbd_products_categorias pc ON pc.product_id = p.ID
JOIN tbc_categories c ON c.ID = pc.category_id
WHERE pp.user_id = 11 AND pp.product_id IN (20, 29, 36)
  AND c.ID = 61
ORDER BY pp.product_id;

SELECT ci.product_ID, p.name, ci.quantity, p.current_price,
       ci.quantity * p.current_price AS subtotal
FROM tb_carts c
JOIN tbd_carts_items ci ON ci.cart_ID = c.ID
JOIN tb_products p ON p.ID = ci.product_ID
WHERE c.user_ID = 14 AND ci.provider_ID = 11
ORDER BY ci.product_ID;
```

### 4.3. Orden de compra

Se generó la **orden 3** para comprador `14` y vendedor `11`. Al comprobar el detalle, se determinó que la orden ya existía: se evitó duplicarla y se verificaron los tres artículos. Los importes de cabecera y detalle coincidieron en `$31,433.48`.

```sql
SELECT o.ID AS orden_ID, o.buyer_ID AS comprador, o.seller_ID AS vendedor,
       o.subtotal AS total_orden, o.fulfillment_status AS estado,
       COUNT(oi.ID) AS productos, SUM(oi.quantity) AS unidades,
       SUM(oi.subtotal) AS total_detalle
FROM tb_buyer_orders o
JOIN tbd_order_items oi ON oi.seller_order_ID = o.ID
WHERE o.ID = 3
GROUP BY o.ID, o.buyer_ID, o.seller_ID, o.subtotal, o.fulfillment_status;
```

### 4.4. Método digital Spin y efectivo simulado

Se registró una tarjeta digital simulada con referencia `P04-CASO3-SPIN-14`, últimos cuatro dígitos `3456` y tipo `DIGITAL_CARD`. Para atender la especificación del ejercicio, **Spin quedó registrada como método disponible**, mientras que el **único cobro efectivo** se asoció a un método `CASH` con referencia `P04-CASO3-EFECTIVO-14`.

Esto evita declarar falsamente que un pago en efectivo fue procesado mediante tarjeta digital.

### 4.5. Pago único y autorización

Se registró el pago `9` por `$31,433.48`, asociado a la orden `3`, y se confirmó con la referencia de transacción simulada `SIM-P04-CASO3-EFECTIVO-0001`. El pago pasó de `Pendiente` a `AUTORIZADO`.

```sql
SELECT p.ID AS pago_ID, p.order_ID AS orden_ID, p.amount AS importe,
       t.code AS metodo_pago, pt.transaction_ref AS referencia,
       CASE WHEN p.status = b'1' THEN 'AUTORIZADO'
            WHEN p.status = b'0' THEN 'RECHAZADO'
            ELSE 'PENDIENTE' END AS resultado
FROM tb_payments p
JOIN tb_payment_transaction pt ON pt.payment_ID = p.ID
JOIN tbd_user_payment_methods m ON m.ID = p.user_payment_method_ID
JOIN tbc_payment_methods_types t ON t.ID = m.payment_method_type_ID
WHERE p.order_ID = 3;
```

### 4.6. Cancelación parcial del producto 29

Mediante `tb_returns` y `tbd_return_items` se registró la cancelación de **una unidad de Lenovo Laptop Basic (ID 29)** antes del envío. La cancelación no borra el artículo de `tbd_order_items`: se preserva el detalle original y se identifica qué unidad fue excluida de la entrega.

```sql
SELECT r.ID AS cancelacion_ID, r.order_ID AS orden_ID,
       ri.product_ID, ri.quantity AS cantidad_cancelada,
       oi.product_name, oi.unit_price AS importe,
       r.reason AS motivo
FROM tb_returns r
JOIN tbd_return_items ri ON ri.return_ID = r.ID
JOIN tbd_order_items oi
  ON oi.seller_order_ID = r.order_ID AND oi.product_ID = ri.product_ID
WHERE r.order_ID = 3 AND ri.product_ID = 29;
```

### 4.7. Reembolso parcial

Se registró en `tb_refunds` el **reembolso ID 1** por `$14,854.50`, vinculado a la orden `3` y a la cancelación parcial. En la evidencia de conciliación, el importe neto fue `$16,578.98`.

```sql
SELECT rf.ID AS reembolso_ID, rf.order_ID AS orden,
       rf.amount AS monto_reembolsado, rf.reason AS motivo,
       rf.status + 0 AS activo
FROM tb_refunds rf
WHERE rf.order_ID = 3;

SELECT o.ID AS orden, o.subtotal AS pago_original,
       COALESCE(SUM(rf.amount), 0) AS total_reembolsado,
       o.subtotal - COALESCE(SUM(rf.amount), 0) AS importe_neto
FROM tb_buyer_orders o
LEFT JOIN tb_refunds rf ON rf.order_ID = o.ID AND rf.status = b'1'
WHERE o.ID = 3
GROUP BY o.ID, o.subtotal;
```

> `tb_refunds.status` es un indicador `BIT` de registro activo. No proporciona por sí solo comprobación bancaria real de la devolución del dinero: se trata de una **simulación SQL**.

### 4.8. Preparación, envío y entrega

Se identificaron como artículos restantes el producto `20` y el `36`. Se creó el domicilio ficticio **Casa Caso 3** y se procesó la orden mediante los estados `Pending` → `Accepted` → `Preparing` → `Sent` → **`Delivered`**.

El envío se registró con la guía `P04-CASO3-ENVIO-0001` y la transportadora `DHL SIMULADO`. La evidencia final muestra **orden 3**, **comprador 14**, **estado Delivered** y destino **Casa Caso 3**.

```sql
SELECT o.ID AS orden_ID, o.buyer_ID AS comprador,
       o.fulfillment_status AS estado,
       s.tracking_number AS guia,
       a.address_label AS domicilio
FROM tb_buyer_orders o
JOIN tb_shipments s ON s.order_ID = o.ID
JOIN tb_user_addresses a ON a.ID = s.address_ID
WHERE o.ID = 3
  AND s.tracking_number = 'P04-CASO3-ENVIO-0001';
```

### 4.9. Inventario: verificación pendiente

La cancelación del producto 29 ocurrió **antes del envío**. Por eso, al contabilizar existencias, la venta debe afectar únicamente **una unidad del producto 20** y **una unidad del producto 36**. No se debe descontar el producto 29 por una venta cancelada, ni reponerlo por duplicado.

**Estado:** el `.rar` no incluye evidencia de la consulta final de existencias ni del movimiento de inventario. En consecuencia, no se afirma que el inventario ya esté ajustado. Se recomienda comprobar el stock y los movimientos antes de cualquier `UPDATE` para no descontar dos veces.

```sql
-- Revisión de lectura; no modifica datos.
SELECT p.ID AS producto_ID, p.name AS producto,
       p.current_stock AS stock_actual,
       oi.quantity AS cantidad_ordenada,
       CASE WHEN p.ID = 29 THEN 'CANCELADO'
            ELSE 'ENTREGADO EN SIMULACION' END AS resultado
FROM tb_products p
JOIN tbd_order_items oi ON oi.product_ID = p.ID
WHERE oi.seller_order_ID = 3
  AND p.ID IN (20, 29, 36)
ORDER BY p.ID;
```

## 5. Evidencias

Las **23 imágenes** enumeradas aquí existen en el archivo adjunto. Las rutas son relativas a este README cuando se coloque junto a la carpeta `evidencias`.

| N.º | Evidencia | Archivo |
|---:|---|---|
| 01 | Comprador existente | [Ver](evidencias/Evidencia_01_Comprador.png) |
| 02 | Categorías disponibles | [Ver](evidencias/Evidencia_02_Categorias.png) |
| 03 | Productos por categoría | [Ver](evidencias/Evidencia_03_Productos_Categoria.png) |
| 04 | Tres productos seleccionados | [Ver](evidencias/Evidencia_04_Tres_Productos.png) |
| 05 | Asociación al proveedor | [Ver](evidencias/Evidencia_05_Productos_Proveedor.png) |
| 06 | Carrito | [Ver](evidencias/Evidencia_06_Carrito.png) |
| 07 | Productos del carrito | [Ver](evidencias/Evidencia_07_Productos_Carrito.png) |
| 08 | Total del carrito | [Ver](evidencias/Evidencia_08_Total_Carrito.png) |
| 09 | Orden de compra | [Ver](evidencias/Evidencia_09_Orden_Compra.png) |
| 10 | Detalle de orden | [Ver](evidencias/Evidencia_10_Detalle_Orden.png) |
| 11 | Tarjeta Spin simulada | [Ver](evidencias/Evidencia_11_Tarjeta_Spin.png) |
| 12 | Métodos digitales y efectivo | [Ver](evidencias/Evidencia_12_Metodos_Pago.png) |
| 13 | Método en efectivo | [Ver](evidencias/Evidencia_13_Metodo_Efectivo.png) |
| 14 | Pago único registrado | [Ver](evidencias/Evidencia_14_Pago_Unico.png) |
| 15 | Pago autorizado | [Ver](evidencias/Evidencia_15_Pago_Autorizado.png) |
| 16 | Cancelación parcial | [Ver](evidencias/Evidencia_16_Cancelacion_Parcial.png) |
| 17 | Reembolso parcial | [Ver](evidencias/Evidencia_17_Reembolso_Parcial.png) |
| 18 | Importe neto | [Ver](evidencias/Evidencia_18_Importe_Neto.png) |
| 19 | Productos restantes | [Ver](evidencias/Evidencia_19_Productos_Restantes.png) |
| 20 | Domicilio de entrega | [Ver](evidencias/Evidencia_20_Domicilio_Entrega.png) |
| 21 | Orden preparada | [Ver](evidencias/Evidencia_21_Orden_Preparada.png) |
| 22 | Orden enviada | [Ver](evidencias/Evidencia_22_Envio.png) |
| 23 | Entrega confirmada | [Ver](evidencias/Evidencia_23_Entrega.png) |

## 6. Estructura de carpetas

```text
Practica04/
└── Casos/
    └── Caso03_CancelacionParcial/
        ├── README.md
        └── evidencias/
            ├── Evidencia_01_Comprador.png
            ├── ...
            └── Evidencia_23_Entrega.png
```

## 7. Conclusión

En el Caso 03 se documentó una compra inicial de **tres productos** por `$31,433.48`, un **cobro único simulado en efectivo**, la **cancelación parcial** de la Lenovo Laptop Basic (ID `29`), el **reembolso** de `$14,854.50` y la **entrega simulada** de los otros dos productos mediante la orden `3`.

El resultado económico registrado es de **$16,578.98 MXN**. La operación conserva la trazabilidad de la orden original, el pago, la cancelación y el reembolso, en vez de eliminar registros históricos. **Queda pendiente documentar el ajuste y la comprobación final del inventario** para cerrar también la conciliación de existencias.
