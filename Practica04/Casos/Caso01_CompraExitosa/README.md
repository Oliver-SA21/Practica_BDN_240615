# Caso de Prueba 1 — Compra exitosa, sin modificaciones

**Práctica 04: Procesos de Simulación de Compra**  
**Base de datos:** `db_test_7b` · **Gestor:** MySQL 8.0 / MySQL Workbench  
**Escenario:** registro de un comprador nuevo, selección de cinco productos, carrito, orden, domicilio, débito simulado, pago único, autorización, atención y entrega.

> **Alcance:** La compra, el pago bancario y el envío son **simulaciones dentro de la base de datos**. No se procesó dinero real ni se efectuó una entrega física. Se documentan los resultados observados y se distinguen los requisitos aún no comprobados.

## 1. Objetivo

Simular y comprobar una compra sin cambios ni cancelaciones, desde el registro de un usuario nuevo hasta la entrega de su pedido. Validar la integridad de los datos entre usuarios, vendedores, productos, carritos, órdenes, domicilios, métodos de pago, transacciones, envíos y movimientos de inventario, conservando evidencias de cada etapa.

## 2. Datos de la simulación

| Concepto | Valor utilizado |
|---|---|
| Comprador | Alejandro Martínez García |
| ID del comprador | `7513` |
| Cuenta | `CompradorP04Caso1` |
| Correo de prueba | `comprador.p04.caso1@example.com` |
| Vendedor representado | `maria` — ID `11` |
| Carrito | ID `1` |
| Orden | ID `1` |
| Dirección | ID `1`, etiqueta `Casa` |
| Método de pago | ID `1`, `DEBIT_CARD`, tarjeta simulada terminación `1234` |
| Pago | ID `1` |
| Transacción | ID `1`, `SIM-BANCO-P04-CASO1-0001` |
| Envío | ID `1`, `DHL SIMULADO` |
| Guía de envío | `P04-CASO1-ENVIO-0001` |
| Artículos distintos / unidades | **5 / 15** |
| Importe total | **$37,585.00 MXN** |
| Estado final de la orden | `Delivered` |

### Productos seleccionados

| ID | Producto | Cantidad | Precio unitario (MXN) | Subtotal (MXN) | Inventario inicial | Inventario final observado |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Laptop Lenovo IdeaPad 3 | 1 | $14,999.00 | $14,999.00 | 10 | 9 |
| 2 | Mouse Logitech M170 | 2 | $349.00 | $698.00 | 25 | 23 |
| 3 | Teclado Redragon Kumara K552 | 3 | $899.00 | $2,697.00 | 15 | 12 |
| 4 | Monitor Samsung 24\" | 4 | $3,299.00 | $13,196.00 | 12 | 8 |
| 5 | Audífonos Sony WH-CH520 | 5 | $1,199.00 | $5,995.00 | 18 | 13 |
| **Total** | | **15** | | **$37,585.00** | | |

## 3. Preparación del catálogo (actividad previa)

La revisión inicial mostró **7,508 usuarios**, **7,008 productos**, **6,922 activos**, **6,327 con al menos cinco unidades**, **0 relaciones proveedor-producto**, **0 carritos** y **0 órdenes**. Para posibilitar la simulación se relacionaron los productos 1–5 con el usuario de plataforma `maria` (ID 11), mediante `tbd_products_users_providers` y `type_ownership = 'Reseller'`.

```sql
USE db_test_7b;

INSERT INTO tbd_products_users_providers
  (user_id, product_id, type_ownership, status)
SELECT 11, p.ID, 'Reseller', b'1'
FROM tb_products p
JOIN tb_users u ON u.ID = 11
WHERE p.ID IN (1,2,3,4,5)
  AND p.status = b'1'
  AND p.current_stock >= 5
  AND p.current_price > 0
  AND u.status = b'1'
  AND NOT EXISTS (
    SELECT 1 FROM tbd_products_users_providers pp
    WHERE pp.user_id = 11 AND pp.product_id = p.ID
  );
```

**Resultado:** cinco asociaciones activas. Esta asignación representa un vendedor **de prueba**; el rol comercial dentro de las tablas no equivale a un rol MySQL.

## 4. Desarrollo de los once pasos

### Paso 1. Registrar al usuario nuevo

Se insertó una cuenta en `tb_users` y su ficha personal en `tb_people`. La cuenta creada recibió el ID **7513**.

```sql
START TRANSACTION;
INSERT INTO tb_users (email, nick, password, status)
VALUES ('comprador.p04.caso1@example.com', 'CompradorP04Caso1',
        SHA2('ClaveTemporalP04_2026!', 256), b'1');
SET @comprador_ID = LAST_INSERT_ID();
INSERT INTO tb_people
  (user_ID, given_names, family_names, gender, country_code, phone, status)
VALUES (@comprador_ID, 'Alejandro', 'Martinez Garcia', 'Hombre', 'MX',
        '5512345678', b'1');
COMMIT;
```

**Verificación:** `tb_users` y `tb_people` devolvieron un registro activo vinculado al ID 7513. La contraseña del ejemplo es exclusivamente de prueba: SHA-256 simple **no** es un esquema apropiado de almacenamiento de contraseñas en producción.

![Registro del comprador](evidencias/Evidencia_01_Registro.png)

### Paso 2. Seleccionar cinco productos disponibles

Se consultaron `tb_products` y `tbd_products_users_providers` para comprobar estado activo, proveedor activo y stock suficiente para cantidades de 1 a 5.

```sql
SELECT p.ID AS producto_ID, p.name AS producto, pp.user_id AS vendedor_ID,
       p.current_price AS precio, p.current_stock AS inventario,
       p.ID AS cantidad_solicitada, p.status + 0 AS producto_activo,
       pp.status + 0 AS proveedor_activo
FROM tb_products p
JOIN tbd_products_users_providers pp ON pp.product_id = p.ID
WHERE pp.user_id = 11 AND p.ID IN (1,2,3,4,5)
  AND p.status = b'1' AND pp.status = b'1'
  AND p.current_stock >= p.ID
ORDER BY p.ID;
```

**Resultado:** cinco productos disponibles y activos.

![Productos seleccionados](evidencias/Evidencia_02_Productos.png)

### Paso 3. Crear el carrito

Se creó el carrito **1** para el usuario **7513**. El trigger de auditoría creó un registro `Create` en `tb_logs` (ID observado **22146**).

```sql
INSERT INTO tb_carts (user_ID, status) VALUES (7513, b'1');
SELECT ID, user_ID, status + 0 AS activo
FROM tb_carts WHERE user_ID = 7513;

SELECT ID, table_name, table_operation, operation_date
FROM tb_logs WHERE table_name = 'tb_carts'
ORDER BY ID DESC LIMIT 5;
```

![Carrito creado](evidencias/Evidencia_03_Carrito.png)

![Auditoría del carrito](evidencias/Evidencia_03_Auditoria.png)

### Paso 4. Agregar cinco productos con cantidades diferentes

Se insertaron los cinco artículos en `tbd_carts_items`, con vendedor **11**, carrito **1** y cantidades **1, 2, 3, 4 y 5**.

```sql
INSERT INTO tbd_carts_items (cart_ID, provider_ID, product_ID, quantity)
SELECT 1, 11, p.ID, p.ID
FROM tb_products p
JOIN tbd_products_users_providers pp
  ON pp.product_id = p.ID AND pp.user_id = 11
WHERE p.ID IN (1,2,3,4,5)
  AND p.status = b'1' AND pp.status = b'1'
  AND p.current_stock >= p.ID
  AND NOT EXISTS (
    SELECT 1 FROM tbd_carts_items ci
    WHERE ci.cart_ID = 1 AND ci.provider_ID = 11 AND ci.product_ID = p.ID
  );

SELECT COUNT(*) AS productos_diferentes,
       SUM(ci.quantity) AS unidades_totales,
       SUM(ci.quantity * p.current_price) AS total_carrito
FROM tbd_carts_items ci
JOIN tb_products p ON p.ID = ci.product_ID
WHERE ci.cart_ID = 1;
```

**Resultado:** **5 productos, 15 unidades, $37,585.00 MXN**.

![Detalle del carrito](evidencias/Evidencia_04_Productos_Carrito.png)

![Total del carrito](evidencias/Evidencia_04_Total_Carrito.png)

### Paso 5. Generar la orden de compra

La tabla `tb_buyer_orders` no tenía columna para el comprador; se incorporó `buyer_ID` con clave foránea a `tb_users`. Luego se creó la orden **1** con vendedor **11**, comprador **7513**, subtotal **$37,585.00**, envío **$0.00** y estado `Pending`. Los cinco artículos se copiaron a `tbd_order_items` y la transacción de creación fue confirmada con `COMMIT`.

```sql
-- Ajuste estructural realizado una sola vez:
ALTER TABLE tb_buyer_orders
  ADD COLUMN buyer_ID INT NULL,
  ADD CONSTRAINT fk_buyer_orders_buyer
    FOREIGN KEY (buyer_ID) REFERENCES tb_users(ID);

-- Ejemplo de creación (ya ejecutado: NO repetir):
START TRANSACTION;
INSERT INTO tb_buyer_orders
  (buyer_ID, seller_ID, subtotal, shipping_cost, fulfillment_status, status)
SELECT 7513, 11, SUM(ci.quantity * p.current_price), 0.00, 'Pending', b'1'
FROM tbd_carts_items ci JOIN tb_products p ON p.ID = ci.product_ID
WHERE ci.cart_ID = 1 AND ci.provider_ID = 11
HAVING COUNT(*) = 5;
SET @orden_ID = LAST_INSERT_ID();
INSERT INTO tbd_order_items
  (seller_order_ID, product_ID, provider_ID, product_name, quantity, unit_price)
SELECT @orden_ID, ci.product_ID, ci.provider_ID, p.name,
       ci.quantity, p.current_price
FROM tbd_carts_items ci JOIN tb_products p ON p.ID = ci.product_ID
WHERE ci.cart_ID = 1 AND ci.provider_ID = 11;
COMMIT;
```

**Resultado:** orden **1**, cinco productos, 15 unidades, subtotal igual al detalle ($37,585.00).

![Orden creada](evidencias/Evidencia_05_Orden.png)

![Detalle de la orden](evidencias/Evidencia_05_Detalle_Orden.png)

### Paso 6. Registrar domicilio de envío

Se creó el domicilio ficticio **ID 1** con etiqueta `Casa` y seis componentes en `tbd_address_components`: calle, colonia, ciudad, estado, código postal y país. El domicilio está asociado al comprador **7513**.

```sql
START TRANSACTION;
INSERT INTO tb_user_addresses
  (user_ID, address_label, recipient_name, recipient_phone,
   delivery_instructions, is_default, status)
VALUES (7513, 'Casa', 'Alejandro Martinez Garcia', '5512345678',
        'Domicilio ficticio para la Practica 04', 1, b'1');
SET @direccion_ID = LAST_INSERT_ID();
INSERT INTO tbd_address_components
  (address_ID, value, component_type, status)
VALUES
(@direccion_ID, 'Calle Ejemplo 123', 'street', b'1'),
(@direccion_ID, 'Colonia Simulacion', 'neighborhood', b'1'),
(@direccion_ID, 'Xicotepec', 'city', b'1'),
(@direccion_ID, 'Puebla', 'state', b'1'),
(@direccion_ID, '73080', 'postal_code', b'1'),
(@direccion_ID, 'Mexico', 'country', b'1');
COMMIT;
```

![Domicilio registrado](evidencias/Evidencia_06_Domicilio.png)

### Paso 7. Registrar método de pago con débito simulado

Inicialmente el catálogo de tipos de pago estaba vacío. Se registraron seis tipos para los casos de la práctica: `DEBIT_CARD`, `CREDIT_CARD`, `DIGITAL_CARD`, `CASH`, `SPEI` y `GIFT_COUPON`. Se registró para Alejandro el método de débito **ID 1** en `tbd_user_payment_methods`.

```sql
-- Tipo de débito: ID 1, obtenido del catálogo.
INSERT INTO tbd_user_payment_methods
  (user_ID, payment_method_type_ID, provider, provider_method_ref,
   label, last_four, is_default, status)
SELECT 7513, t.ID, 'SIMULADOR_P04', 'P04-CASO1-TARJETA-7513',
       'Tarjeta de debito simulada', '1234', 1, b'1'
FROM tbc_payment_methods_types t
WHERE t.code = 'DEBIT_CARD' AND t.status = b'1'
  AND NOT EXISTS (
    SELECT 1 FROM tbd_user_payment_methods m
    WHERE m.provider = 'SIMULADOR_P04'
      AND m.provider_method_ref = 'P04-CASO1-TARJETA-7513'
  );
```

**Resultado:** método **1**, tipo `DEBIT_CARD`, activo, predeterminado, tarjeta representada como `**** **** **** 1234`. **No se almacenó el número completo de 16 dígitos ni se utilizó una tarjeta real.**

![Tarjeta de débito simulada](evidencias/Evidencia_07_Tarjeta_Debito.png)

### Paso 8. Registrar un pago único

Se creó el pago **ID 1**, vinculado a la orden **1** y al método de débito **1**, por **$37,585.00 MXN**. Inicialmente se mantuvo `status = NULL` como valor pendiente *interpretado por la consulta de verificación* (no es un estado bancario formal del esquema).

```sql
INSERT INTO tb_payments
  (order_ID, user_payment_method_ID, amount, status, creation_date, created_by)
SELECT o.ID, m.ID, o.subtotal + o.shipping_cost,
       NULL, NOW(), CURRENT_USER()
FROM tb_buyer_orders o
JOIN tbd_user_payment_methods m ON m.user_ID = o.buyer_ID
WHERE o.ID = 1 AND o.buyer_ID = 7513 AND m.ID = 1
  AND m.status = b'1'
  AND NOT EXISTS (SELECT 1 FROM tb_payments p WHERE p.order_ID = o.ID);
```

![Pago único registrado](evidencias/Evidencia_08_Pago_Unico.png)

### Paso 9. Registrar y autorizar la transacción simulada

Se creó la transacción **ID 1** con referencia `SIM-BANCO-P04-CASO1-0001`, monto **$37,585.00** y `status = b'1'`. El pago fue actualizado a activo/autorizado en la simulación. La consulta conjunta devolvió `AUTORIZADA` y la transacción fue confirmada con `COMMIT`.

```sql
START TRANSACTION;
INSERT INTO tb_payment_transaction
  (payment_ID, transaction_ref, amount, status, creation_date, created_by)
SELECT p.ID, 'SIM-BANCO-P04-CASO1-0001', p.amount,
       b'1', NOW(), CURRENT_USER()
FROM tb_payments p
WHERE p.ID = 1 AND p.order_ID = 1 AND p.amount = 37585.00
  AND p.status IS NULL
  AND NOT EXISTS (
    SELECT 1 FROM tb_payment_transaction t WHERE t.payment_ID = p.ID
  );
UPDATE tb_payments p SET p.status = b'1'
WHERE p.ID = 1
  AND EXISTS (
    SELECT 1 FROM tb_payment_transaction t
    WHERE t.payment_ID = p.ID
      AND t.transaction_ref = 'SIM-BANCO-P04-CASO1-0001'
      AND t.status = b'1' AND t.amount = p.amount
  );
COMMIT;
```

![Transacción autorizada](evidencias/Evidencia_09_Transaccion_Autorizada.png)

### Paso 10. Procesar la orden como atendida

Se actualizó `fulfillment_status` de `Pending` a `Accepted`, después de verificar la autorización del pago.

```sql
UPDATE tb_buyer_orders
SET fulfillment_status = 'Accepted'
WHERE ID = 1 AND buyer_ID = 7513
  AND fulfillment_status = 'Pending'
  AND EXISTS (
    SELECT 1 FROM tb_payments p
    JOIN tb_payment_transaction t ON t.payment_ID = p.ID
    WHERE p.order_ID = 1 AND p.status = b'1'
      AND t.status = b'1' AND t.amount = p.amount
  );
```

**Resultado:** orden 1, estado `Accepted`.

![Orden atendida](evidencias/Evidencia_10_Orden_Atendida.png)

### Paso 11. Registrar envío y recepción en casa

Se creó el envío **ID 1**, vinculado a la orden **1** y la dirección **1**, con paquetería `DHL SIMULADO` y guía `P04-CASO1-ENVIO-0001`. Posteriormente, `fulfillment_status` cambió a `Delivered`.

```sql
START TRANSACTION;
INSERT INTO tb_shipments
  (order_ID, address_ID, carrier, tracking_number,
   status, creation_date, created_by)
SELECT o.ID, a.ID, 'DHL SIMULADO', 'P04-CASO1-ENVIO-0001',
       b'1', NOW(), CURRENT_USER()
FROM tb_buyer_orders o
JOIN tb_user_addresses a ON a.user_ID = o.buyer_ID
WHERE o.ID = 1 AND o.buyer_ID = 7513
  AND o.fulfillment_status = 'Accepted'
  AND a.ID = 1 AND a.status = b'1'
  AND NOT EXISTS (
    SELECT 1 FROM tb_shipments s WHERE s.order_ID = o.ID
  );
COMMIT;

UPDATE tb_buyer_orders
SET fulfillment_status = 'Delivered'
WHERE ID = 1 AND buyer_ID = 7513
  AND fulfillment_status = 'Accepted'
  AND EXISTS (
    SELECT 1 FROM tb_shipments s
    WHERE s.order_ID = 1 AND s.address_ID = 1 AND s.status = b'1'
  );
```

**Resultado:** orden **1**, `Delivered`, destinatario en domicilio `Casa`, monto **$37,585.00**. Se trata de una **entrega simulada**.

![Envío registrado](evidencias/Evidencia_11_Envio.png)

![Entrega simulada](evidencias/Evidencia_11_Entrega.png)

## 5. Validaciones adicionales

### Inventario después de la compra

La comprobación inicial reveló que los productos aún tenían inventario sin descontar. Por eso se aplicó una corrección sobre los cinco productos de la orden y se verificaron los valores **9, 23, 12, 8 y 13**. La captura mostró **5 filas actualizadas**. En las capturas disponibles **no consta el `COMMIT` final de este ajuste**; se debe comprobar su persistencia en una nueva consulta o guardar la evidencia de confirmación.

```sql
-- Verificación no destructiva del inventario actual
SELECT ID, name, current_stock
FROM tb_products
WHERE ID BETWEEN 1 AND 5
ORDER BY ID;
```

![Inventario luego de la compra](evidencias/Evidencia_Final_Inventario.png)

### Roles y cuentas de conexión de MySQL — **pendiente de cumplir**

El caso exige que, al realizar el pago, la conexión de aplicación active el rol `buyer`. Las consultas mostraron que:

- La conexión usada fue `oliver.sanchez@localhost`, autenticada como `oliver.sanchez@%`.
- Existe `'buyer'@'%'`, pero `SHOW GRANTS` mostró únicamente `GRANT USAGE ON *.* TO 'buyer'@'%'`.
- No se encontraron asignaciones del rol `buyer` en `mysql.role_edges`.
- No aparecieron cuentas de conexión `AppWeb` o `AppMobile`.
- La cuenta/rol `buyer` apareció con `account_locked = Y`; ello es habitual en roles que no deben iniciar sesión directamente.

**Conclusión de este requisito:** el registro de la compra fue exitoso a nivel de datos, pero **no se ha acreditado la activación del rol `buyer` por una conexión `AppWeb`/`AppMobile`**. No debe marcarse ese requisito como cumplido hasta configurar y verificar una conexión autorizada y sus permisos mínimos. Tampoco se debe desbloquear el rol ni otorgarlo a una cuenta administrativa por conveniencia.

```sql
SHOW GRANTS FOR 'buyer'@'%';
SELECT USER() AS usuario_conectado, CURRENT_USER() AS cuenta_autenticada;
SELECT FROM_USER, FROM_HOST, TO_USER, TO_HOST
FROM mysql.role_edges
WHERE FROM_USER = 'buyer' OR TO_USER = 'buyer';
```

## 6. Resultado y conclusión

La simulación registró un comprador nuevo, cinco productos del vendedor de prueba, carrito y orden por **$37,585.00 MXN**, un domicilio, un método de débito ficticio, un pago único, una transacción simulada autorizada, una orden atendida y finalmente marcada como entregada. También se verificó la actualización posterior del inventario. Los registros fueron comprobados mediante consultas en MySQL Workbench y se prepararon capturas para cada etapa.

**Estado del Caso 1:** **flujo comercial simulado completado**. Quedan **pendientes de acreditación** la activación del rol MySQL `buyer` en una cuenta de aplicación autorizada y la confirmación persistente del ajuste de inventario si no se guardó el `COMMIT`.

## 7. Organización de archivos

Colocar este archivo con el nombre `README.md` dentro de `Practica04/Casos/Caso01_CompraExitosa/`, junto a la carpeta `evidencias/`.

```text
Practica04/
└── Casos/
    └── Caso01_CompraExitosa/
        ├── README.md
        └── evidencias/
            ├── Evidencia_01_Registro.png
            ├── Evidencia_02_Productos.png
            ├── Evidencia_03_Carrito.png
            ├── Evidencia_03_Auditoria.png
            ├── Evidencia_04_Productos_Carrito.png
            ├── Evidencia_04_Total_Carrito.png
            ├── Evidencia_05_Orden.png
            ├── Evidencia_05_Detalle_Orden.png
            ├── Evidencia_06_Domicilio.png
            ├── Evidencia_07_Tarjeta_Debito.png
            ├── Evidencia_08_Pago_Unico.png
            ├── Evidencia_09_Transaccion_Autorizada.png
            ├── Evidencia_10_Orden_Atendida.png
            ├── Evidencia_11_Envio.png
            ├── Evidencia_11_Entrega.png
            └── Evidencia_Final_Inventario.png
```

> **Nota sobre los scripts:** varios `INSERT` y `UPDATE` anteriores son un **registro de las operaciones ya ejecutadas**. No hay que ejecutar todo este README de nuevo sobre la misma base: se duplicarían algunos registros o fallaría el `ALTER TABLE`. El documento se utiliza como evidencia y referencia, no como script de instalación repetible.
