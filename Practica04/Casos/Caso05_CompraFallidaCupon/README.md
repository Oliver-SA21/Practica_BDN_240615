# Caso 05 — Compra fallida por falta de inventario y reemisión de cupón

**Práctica 04 — Procesos de Simulación de Compra**  
**Base de datos:** `db_test_7b` · **Motor:** MySQL 8.0  
**Estado de la simulación:** Verificado con las 11 capturas incluidas en `evidencias/`.

## 1. Objetivo

Simular un intento de compra mediante un cupón de regalo en el que la cantidad solicitada supera el inventario, de modo que el pago no se autorice, la orden se cancele, el stock no se modifique y el cupón utilizado sea invalidado y sustituido por otro de igual valor. Todo se realiza con datos ficticios y sin transferencias monetarias reales.

## 2. Datos del escenario verificado

| Elemento | Valor comprobado |
|---|---|
| Comprador | ID `15` — `sim03_t1_00003`, activo |
| Vendedor | ID `11` |
| Producto | ID `20` — Total Compresor |
| Inventario disponible | **311 unidades** |
| Cantidad solicitada | **312 unidades** |
| Unidades faltantes | **1** |
| Precio unitario | **$4,642.99 MXN** |
| Importe del intento | **$1,448,612.88 MXN** |
| Carrito | ID `4` |
| Orden | ID `4`, estado `Canceled` |
| Método de pago | `GIFT_COUPON` (ID `6`), activo |
| Pago simulado | ID `10`, **rechazado** (`status = 0`) |
| Referencia de rechazo | `P04-C5-RECHAZO-SIN-INVENTARIO` |
| Cancelación | ID `1`, asociada a orden `4` y producto `20` |
| Cupón original | `P04-C5-CUPON-ORIGINAL-15` → `INVALIDATED` |
| Cupón de reposición | `P04-C5-CUPON-REEMITIDO-15` → `ISSUED` |
| Cupones reemitidos | `1` |
| Envíos registrados | `0` |
| Inventario al finalizar | **311 unidades** |

> **Interpretación:** El importe de $1,448,612.88 representa el valor **intentado**, no una venta cobrada. La orden se conserva para auditoría, pero no se completó.

## 3. Desarrollo del caso

1. **Validar el comprador y el método de pago.** Se identificó al usuario 15 y se comprobó que `GIFT_COUPON` estaba activo.
2. **Provocar falta de stock sin alterar existencias.** El artículo 20 tenía 311 unidades y el comprador solicitó 312, una más de las disponibles.
3. **Crear el cupón inicial.** Se registró un cupón ficticio para el usuario en `tb_p04_coupons`, una extensión exclusiva de esta simulación.
4. **Registrar carrito e intento de orden.** Se creó el carrito 4 y la orden 4 con el importe del intento, preservando los datos del artículo solicitado.
5. **Rechazar el intento de pago.** Se guardó el pago 10 y una transacción con `status = 0`, sin autorización ni cargo real.
6. **Cancelar el pedido.** La orden cambió a `Canceled` y se registró la cancelación relacionada con el producto 20.
7. **Reemitir el cupón.** El original quedó `INVALIDATED`; el nuevo se creó como `ISSUED`, vinculado al cupón anterior y habilitado como método simulado.
8. **Verificar el resultado.** Se comprobó que había 0 pagos autorizados, 1 rechazado, 1 cancelación, 1 cupón nuevo, 0 envíos y existencias inalteradas.

### Aclaración sobre los cupones

El esquema consultado originalmente no tenía una tabla de cupones. Por ello se añadió **`tb_p04_coupons` como tabla auxiliar de prueba**, manteniendo relación con el usuario, la orden y el cupón original. Los estados `ISSUED`, `ATTEMPTED` e `INVALIDATED` son internos de la simulación. No representan saldos ni cupones utilizables fuera de esta base de datos.

## 4. Evidencias de MySQL Workbench

La carpeta `evidencias/` debe estar junto a este `README.md`. Cada nombre a continuación coincide exactamente con el contenido del `.rar` revisado.

| Nº | Evidencia | Qué demuestra |
|---|---|---|
| 01 | [Evidencia_01_Comprador.png](evidencias/Evidencia_01_Comprador.png) | Comprador activo (ID 15) |
| 02 | [Evidencia_02_Metodo_Cupon.png](evidencias/Evidencia_02_Metodo_Cupon.png) | Método GIFT_COUPON activo |
| 03 | [Evidencia_03_Producto_Stock.png](evidencias/Evidencia_03_Producto_Stock.png) | Producto 20: stock 311, solicitud 312 |
| 04 | [Evidencia_04_Cupon_Original.png](evidencias/Evidencia_04_Cupon_Original.png) | Cupón original vinculado a la orden 4; estado final INVALIDATED |
| 05 | [Evidencia_05_Carrito.png](evidencias/Evidencia_05_Carrito.png) | Carrito 4 con 312 unidades solicitadas |
| 06 | [Evidencia_06_Orden_Fallida.png](evidencias/Evidencia_06_Orden_Fallida.png) | Orden 4 cancelada por inventario insuficiente |
| 07 | [Evidencia_07_Pago_Rechazado.png](evidencias/Evidencia_07_Pago_Rechazado.png) | Intento de pago y transacción rechazados |
| 08 | [Evidencia_08_Cancelacion_Stock.png](evidencias/Evidencia_08_Cancelacion_Stock.png) | Cancelación 1 registrada sobre el producto 20 |
| 09 | [Evidencia_09_Cupon_Reemitido.png](evidencias/Evidencia_09_Cupon_Reemitido.png) | Cupón anterior invalidado y cupón nuevo emitido |
| 10 | [Evidencia_10_Verificacion_Final.png](evidencias/Evidencia_10_Verificacion_Final.png) | Resumen final de pagos, cancelación, cupones y envíos |
| 11 | [Evidencia_11_Stock_Sin_Cambios.png](evidencias/Evidencia_11_Stock_Sin_Cambios.png) | Stock final: 311 unidades (sin descuento) |

### Capturas integradas

**Evidencia 01 — Comprador activo (ID 15)**

![Comprador activo (ID 15)](evidencias/Evidencia_01_Comprador.png)

**Evidencia 02 — Método GIFT_COUPON activo**

![Método GIFT_COUPON activo](evidencias/Evidencia_02_Metodo_Cupon.png)

**Evidencia 03 — Producto 20: stock 311, solicitud 312**

![Producto 20: stock 311, solicitud 312](evidencias/Evidencia_03_Producto_Stock.png)

**Evidencia 04 — Cupón original vinculado a la orden 4; estado final INVALIDATED**

![Cupón original vinculado a la orden 4; estado final INVALIDATED](evidencias/Evidencia_04_Cupon_Original.png)

**Evidencia 05 — Carrito 4 con 312 unidades solicitadas**

![Carrito 4 con 312 unidades solicitadas](evidencias/Evidencia_05_Carrito.png)

**Evidencia 06 — Orden 4 cancelada por inventario insuficiente**

![Orden 4 cancelada por inventario insuficiente](evidencias/Evidencia_06_Orden_Fallida.png)

**Evidencia 07 — Intento de pago y transacción rechazados**

![Intento de pago y transacción rechazados](evidencias/Evidencia_07_Pago_Rechazado.png)

**Evidencia 08 — Cancelación 1 registrada sobre el producto 20**

![Cancelación 1 registrada sobre el producto 20](evidencias/Evidencia_08_Cancelacion_Stock.png)

**Evidencia 09 — Cupón anterior invalidado y cupón nuevo emitido**

![Cupón anterior invalidado y cupón nuevo emitido](evidencias/Evidencia_09_Cupon_Reemitido.png)

**Evidencia 10 — Resumen final de pagos, cancelación, cupones y envíos**

![Resumen final de pagos, cancelación, cupones y envíos](evidencias/Evidencia_10_Verificacion_Final.png)

**Evidencia 11 — Stock final: 311 unidades (sin descuento)**

![Stock final: 311 unidades (sin descuento)](evidencias/Evidencia_11_Stock_Sin_Cambios.png)

## 5. Consultas SQL utilizadas

Estos son los códigos de referencia del caso. **Se incluyen para documentación; no deben ejecutarse nuevamente sobre una base donde la simulación ya exista**, porque podrían generar duplicados u operaciones parciales. La ejecución original se hizo en secciones y con comprobaciones entre pasos.

### 5.1 Proceso completo de la simulación

```sql
-- PRACTICA 04 / CASO 05: Compra fallida por stock y reemision del cupon
-- MySQL 8.0 / Base: db_test_7b
-- Ejecutar SECCION POR SECCION, en orden, en la MISMA pestana de Workbench.
-- IMPORTANTE: haz respaldo antes. NO ejecutes todo el archivo a ciegas.
-- No se cambia el stock de tb_products. No hay cobro real.
-- Escenario: comprador 15, vendedor 11, producto 20, cantidad = stock + 1.
-- La tabla tb_p04_coupons es una extension de SIMULACION porque el esquema actual
-- no dispone de tabla de cupones (confirmado con SHOW TABLES).

USE db_test_7b;

-- 00. PREVALIDACION. NO CONTINUAR si alguna fila falta o ya existe caso5 previo.
SELECT u.ID, u.nick, u.status+0 AS activo FROM tb_users u WHERE u.ID IN (11,15);
SELECT p.ID, p.name, p.current_stock, p.current_price, p.status+0 AS activo,
       pp.user_id AS vendedor, pp.status+0 AS asociacion_activa
FROM tb_products p JOIN tbd_products_users_providers pp
ON pp.product_id=p.ID AND pp.user_id=11 WHERE p.ID=20;
SELECT ID, code, status+0 AS activo FROM tbc_payment_methods_types WHERE code='GIFT_COUPON';
SELECT ID, buyer_ID, seller_ID, fulfillment_status FROM tb_buyer_orders
WHERE buyer_ID=15 AND seller_ID=11;
SELECT c.ID, ci.product_ID, ci.quantity FROM tb_carts c
LEFT JOIN tbd_carts_items ci ON ci.cart_ID=c.ID WHERE c.user_ID=15;
-- Si la cuenta no esta activa, producto 20 no tiene asociacion activa,
-- hay una orden previa del comprador 15/vendedor 11 o carrito no vacio,
-- DETENER y revisar antes de ejecutar el resto.

-- 01. TABLA DE CUPONES DE SIMULACION (DDL; crea estructura, sin cambiar otros casos).
CREATE TABLE IF NOT EXISTS tb_p04_coupons (
  ID INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  coupon_code VARCHAR(80) NOT NULL UNIQUE,
  user_ID INT NOT NULL,
  order_ID INT UNSIGNED NULL,
  original_coupon_ID INT UNSIGNED NULL,
  coupon_amount DECIMAL(12,2) NOT NULL,
  coupon_status ENUM('ISSUED','ATTEMPTED','INVALIDATED') NOT NULL DEFAULT 'ISSUED',
  reason VARCHAR(255) NULL,
  creation_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_p04_coupon_user FOREIGN KEY (user_ID) REFERENCES tb_users(ID),
  CONSTRAINT fk_p04_coupon_order FOREIGN KEY (order_ID) REFERENCES tb_buyer_orders(ID),
  CONSTRAINT fk_p04_coupon_original FOREIGN KEY (original_coupon_ID) REFERENCES tb_p04_coupons(ID)
);

-- 02. CONFIGURACION DEL ESCENARIO. Validar resultados antes de continuar.
SET @comprador5=15, @vendedor5=11, @producto5=20;
SELECT @stock5:=p.current_stock, @precio5:=p.current_price,
       @cantidad5:=p.current_stock+1,
       @total5:=ROUND((p.current_stock+1)*p.current_price,2)
FROM tb_products p WHERE p.ID=@producto5 AND p.status=b'1';
SELECT @producto5 AS producto, @stock5 AS stock_disponible,
       @cantidad5 AS unidades_solicitadas,
       @precio5 AS precio_unitario, @total5 AS total_intento,
       CASE WHEN @cantidad5>@stock5 THEN 'SIN STOCK SUFICIENTE' ELSE 'ERROR' END AS resultado;
-- Guardar esta verificacion; NO continuar si resultado = ERROR.

-- 03. REGISTRAR CUPON ORIGINAL (ficticio, con valor de la compra de prueba).
INSERT INTO tb_p04_coupons
(coupon_code,user_ID,coupon_amount,coupon_status,reason)
SELECT 'P04-C5-CUPON-ORIGINAL-15',15,@total5,'ISSUED','Cupon de regalo simulado para el Caso 5'
WHERE @total5>0 AND NOT EXISTS
(SELECT 1 FROM tb_p04_coupons WHERE coupon_code='P04-C5-CUPON-ORIGINAL-15');
SELECT * FROM tb_p04_coupons WHERE coupon_code='P04-C5-CUPON-ORIGINAL-15';

-- 04. CREAR CARRITO Y ARTICULO SOLICITADO > STOCK.
START TRANSACTION;
INSERT INTO tb_carts(user_ID,status)
SELECT 15,b'1' FROM tb_users u
WHERE u.ID=15 AND u.status=b'1'
AND NOT EXISTS (SELECT 1 FROM tb_carts WHERE user_ID=15);
SET @carrito5=(SELECT ID FROM tb_carts WHERE user_ID=15 AND status=b'1' ORDER BY ID LIMIT 1);
INSERT INTO tbd_carts_items(cart_ID,provider_ID,product_ID,quantity)
SELECT @carrito5,11,20,@cantidad5 FROM tb_products p
JOIN tbd_products_users_providers pp ON pp.product_id=p.ID AND pp.user_id=11
WHERE p.ID=20 AND p.status=b'1' AND pp.status=b'1'
AND p.current_stock=@stock5 AND @cantidad5>@stock5
AND NOT EXISTS (SELECT 1 FROM tbd_carts_items ci WHERE ci.cart_ID=@carrito5);
SELECT c.ID AS carrito,ci.product_ID,ci.quantity,p.current_stock,
       ci.quantity-p.current_stock AS unidades_faltantes
FROM tb_carts c JOIN tbd_carts_items ci ON ci.cart_ID=c.ID
JOIN tb_products p ON p.ID=ci.product_ID WHERE c.user_ID=15;
-- Esperado: un articulo 20; unidades_faltantes = 1.
-- Si es correcto, COMMIT; si no, ROLLBACK y detener.
COMMIT;

-- 05. CREAR ORDEN COMO INTENTO (Pending). NO SE DESCUENTA INVENTARIO.
START TRANSACTION;
INSERT INTO tb_buyer_orders(buyer_ID,seller_ID,subtotal,shipping_cost,fulfillment_status,status)
SELECT 15,11,ROUND(ci.quantity*p.current_price,2),0,'Pending',b'1'
FROM tb_carts c JOIN tbd_carts_items ci ON ci.cart_ID=c.ID
JOIN tb_products p ON p.ID=ci.product_ID
WHERE c.user_ID=15 AND ci.product_ID=20 AND ci.provider_ID=11
AND ci.quantity>p.current_stock
AND NOT EXISTS (SELECT 1 FROM tb_buyer_orders o WHERE o.buyer_ID=15 AND o.seller_ID=11);
SET @n_orden5=ROW_COUNT();
SET @orden5=IF(@n_orden5=1,LAST_INSERT_ID(),NULL);
INSERT INTO tbd_order_items
(seller_order_ID,product_ID,provider_ID,product_name,quantity,unit_price)
SELECT @orden5,20,11,p.name,ci.quantity,p.current_price
FROM tb_carts c JOIN tbd_carts_items ci ON ci.cart_ID=c.ID
JOIN tb_products p ON p.ID=ci.product_ID
WHERE c.user_ID=15 AND ci.product_ID=20 AND @orden5 IS NOT NULL;
SELECT @orden5 AS orden_ID,@n_orden5 AS ordenes_creadas,
       (SELECT COUNT(*) FROM tbd_order_items WHERE seller_order_ID=@orden5) AS detalles;
-- Esperado: 1 orden, 1 detalle. Si no coincide: ROLLBACK y detener.
COMMIT;

-- 06. ASOCIAR CUPON ORIGINAL CON LA ORDEN E IDENTIFICAR INTENTO.
UPDATE tb_p04_coupons
SET order_ID=@orden5,coupon_status='ATTEMPTED',
    reason='Intento de compra; cantidad solicitada excede stock disponible'
WHERE coupon_code='P04-C5-CUPON-ORIGINAL-15' AND coupon_status='ISSUED'
AND @orden5 IS NOT NULL;
INSERT INTO tbd_user_payment_methods
(user_ID,payment_method_type_ID,provider,provider_method_ref,label,is_default,status)
SELECT 15,t.ID,'SIMULADOR_P04','P04-C5-CUPON-ORIGINAL-15',
       'Cupon original Caso 5',0,b'1'
FROM tbc_payment_methods_types t WHERE t.code='GIFT_COUPON' AND t.status=b'1'
AND NOT EXISTS (SELECT 1 FROM tbd_user_payment_methods m
WHERE m.provider='SIMULADOR_P04' AND m.provider_method_ref='P04-C5-CUPON-ORIGINAL-15');

-- 07. REGISTRAR INTENTO RECHAZADO. No equivale a pago cobrado.
START TRANSACTION;
INSERT INTO tb_payments(order_ID,user_payment_method_ID,amount,status)
SELECT @orden5,m.ID,o.subtotal,b'0' FROM tb_buyer_orders o
JOIN tbd_user_payment_methods m ON m.user_ID=o.buyer_ID
WHERE o.ID=@orden5 AND m.provider='SIMULADOR_P04'
AND m.provider_method_ref='P04-C5-CUPON-ORIGINAL-15'
AND EXISTS(SELECT 1 FROM tbd_order_items oi JOIN tb_products p ON p.ID=oi.product_ID
WHERE oi.seller_order_ID=o.ID AND oi.quantity>p.current_stock)
AND NOT EXISTS(SELECT 1 FROM tb_payments x WHERE x.order_ID=o.ID);
SET @pago5=(SELECT p.ID FROM tb_payments p WHERE p.order_ID=@orden5 ORDER BY p.ID LIMIT 1);
INSERT INTO tb_payment_transaction(payment_ID,transaction_ref,amount,status)
SELECT @pago5,'P04-C5-RECHAZO-SIN-INVENTARIO',p.amount,b'0'
FROM tb_payments p WHERE p.ID=@pago5 AND p.status=b'0'
AND NOT EXISTS(SELECT 1 FROM tb_payment_transaction t WHERE t.payment_ID=p.ID);
SELECT p.ID AS pago,p.amount,p.status+0 AS autorizado,
       t.transaction_ref,t.status+0 AS transaccion_autorizada
FROM tb_payments p JOIN tb_payment_transaction t ON t.payment_ID=p.ID
WHERE p.order_ID=@orden5;
-- Esperado: 0 y 0; no existe cargo autorizado. Luego COMMIT.
COMMIT;

-- 08. CANCELAR ORDEN POR FALTA DE STOCK Y DEJAR TRAZA.
START TRANSACTION;
INSERT INTO tb_order_cancellations(order_ID,reason,status,created_by)
SELECT o.ID,'CASO5: Compra fallida por falta de inventario. Cupon debe reemitirse.',b'1',CURRENT_USER()
FROM tb_buyer_orders o WHERE o.ID=@orden5 AND o.fulfillment_status='Pending'
AND EXISTS(SELECT 1 FROM tbd_order_items oi JOIN tb_products p ON p.ID=oi.product_ID
WHERE oi.seller_order_ID=o.ID AND oi.quantity>p.current_stock)
AND NOT EXISTS(SELECT 1 FROM tb_order_cancellations x WHERE x.order_ID=o.ID);
SET @cancel5=(SELECT ID FROM tb_order_cancellations WHERE order_ID=@orden5 ORDER BY ID LIMIT 1);
INSERT INTO tbd_cancellation_items(cancellation_ID,product_ID,quantity,created_by)
SELECT @cancel5,20,oi.quantity,CURRENT_USER() FROM tbd_order_items oi
WHERE oi.seller_order_ID=@orden5 AND oi.product_ID=20 AND @cancel5 IS NOT NULL
AND NOT EXISTS(SELECT 1 FROM tbd_cancellation_items x
WHERE x.cancellation_ID=@cancel5 AND x.product_ID=20);
UPDATE tb_buyer_orders SET fulfillment_status='Canceled'
WHERE ID=@orden5 AND buyer_ID=15 AND fulfillment_status='Pending'
AND EXISTS(SELECT 1 FROM tb_order_cancellations x WHERE x.order_ID=@orden5);
SELECT o.ID,o.fulfillment_status,c.reason,ci.product_ID,ci.quantity
FROM tb_buyer_orders o JOIN tb_order_cancellations c ON c.order_ID=o.ID
JOIN tbd_cancellation_items ci ON ci.cancellation_ID=c.ID
WHERE o.ID=@orden5;
-- Esperado: Canceled, producto 20. Luego COMMIT.
COMMIT;

-- 09. INVALIDAR CUPON ANTERIOR Y EMITIR UNO NUEVO, SIN COBRO.
START TRANSACTION;
UPDATE tb_p04_coupons SET coupon_status='INVALIDATED',
reason='Intento cancelado sin cargo: reemitido mediante nuevo codigo'
WHERE coupon_code='P04-C5-CUPON-ORIGINAL-15' AND coupon_status='ATTEMPTED'
AND EXISTS(SELECT 1 FROM tb_buyer_orders o WHERE o.ID=order_ID AND o.fulfillment_status='Canceled');
UPDATE tbd_user_payment_methods SET status=b'0'
WHERE user_ID=15 AND provider='SIMULADOR_P04'
AND provider_method_ref='P04-C5-CUPON-ORIGINAL-15';
INSERT INTO tb_p04_coupons
(coupon_code,user_ID,original_coupon_ID,coupon_amount,coupon_status,reason)
SELECT 'P04-C5-CUPON-REEMITIDO-15',15,c.ID,c.coupon_amount,'ISSUED',
       'Reemision porque el pedido original fallo por stock'
FROM tb_p04_coupons c WHERE c.coupon_code='P04-C5-CUPON-ORIGINAL-15'
AND c.coupon_status='INVALIDATED'
AND NOT EXISTS(SELECT 1 FROM tb_p04_coupons x WHERE x.coupon_code='P04-C5-CUPON-REEMITIDO-15');
INSERT INTO tbd_user_payment_methods
(user_ID,payment_method_type_ID,provider,provider_method_ref,label,is_default,status)
SELECT 15,t.ID,'SIMULADOR_P04','P04-C5-CUPON-REEMITIDO-15',
       'Cupon reemitido Caso 5',0,b'1'
FROM tbc_payment_methods_types t
WHERE t.code='GIFT_COUPON' AND t.status=b'1'
AND EXISTS(SELECT 1 FROM tb_p04_coupons c WHERE c.coupon_code='P04-C5-CUPON-REEMITIDO-15'
AND c.coupon_status='ISSUED')
AND NOT EXISTS(SELECT 1 FROM tbd_user_payment_methods m
WHERE m.provider='SIMULADOR_P04' AND m.provider_method_ref='P04-C5-CUPON-REEMITIDO-15');
SELECT c.coupon_code,c.coupon_amount,c.coupon_status,c.original_coupon_ID,
       m.status+0 AS metodo_activo
FROM tb_p04_coupons c JOIN tbd_user_payment_methods m
ON m.provider_method_ref=c.coupon_code AND m.provider='SIMULADOR_P04'
WHERE c.user_ID=15 ORDER BY c.ID;
-- Esperado: ORIGINAL INVALIDATED y REEMITIDO ISSUED/activo=1.
COMMIT;

-- 10. CONCLUSION: usar las consultas del segundo archivo para sacar las evidencias.
-- NOTAS: no hemos descontado inventario ni cobrado dinero; solo un intento
-- fallido, cancelacion y reemision de cupon. El valor del cupon es una
-- representacion monetaria FICTICIA y no implica saldo externo real.
```

### 5.2 Consultas para obtener las evidencias

```sql
-- PRACTICA 04 / CASO 05 / EVIDENCIAS
-- Cada bloque SELECT se ejecuta por separado y se captura su Result Grid.
USE db_test_7b;

-- Evidencia_01_Comprador.png
SELECT ID AS comprador_ID,nick,email,status+0 AS activo FROM tb_users WHERE ID=15;

-- Evidencia_02_Metodo_Cupon.png
SELECT ID AS metodo_ID,code,description,status+0 AS activo
FROM tbc_payment_methods_types WHERE code='GIFT_COUPON';

-- Evidencia_03_Producto_Stock.png
SELECT p.ID AS producto_ID,p.name AS producto,p.current_stock AS stock_actual,
       oi.quantity AS cantidad_solicitada,
       oi.quantity-p.current_stock AS unidades_faltantes,
       p.current_price AS precio
FROM tbd_order_items oi JOIN tb_products p ON p.ID=oi.product_ID
JOIN tb_buyer_orders o ON o.ID=oi.seller_order_ID
WHERE o.buyer_ID=15 AND o.seller_ID=11 AND oi.product_ID=20;

-- Evidencia_04_Cupon_Original.png
SELECT coupon_code,user_ID,coupon_amount,coupon_status,order_ID
FROM tb_p04_coupons WHERE coupon_code='P04-C5-CUPON-ORIGINAL-15';
-- Este SELECT representa el estado FINAL (invalidado). Si quieres fotografiar
-- ISSUED, toma esa captura justo despues de la seccion 03 del proceso.

-- Evidencia_05_Carrito.png
SELECT c.ID AS carrito,c.user_ID,ci.provider_ID,ci.product_ID,ci.quantity,
       p.current_stock AS stock_disponible
FROM tb_carts c JOIN tbd_carts_items ci ON ci.cart_ID=c.ID
JOIN tb_products p ON p.ID=ci.product_ID WHERE c.user_ID=15;

-- Evidencia_06_Orden_Fallida.png
SELECT o.ID AS orden_ID,o.buyer_ID,o.seller_ID,o.subtotal,o.fulfillment_status,
       oi.product_ID,oi.quantity
FROM tb_buyer_orders o JOIN tbd_order_items oi ON oi.seller_order_ID=o.ID
WHERE o.buyer_ID=15 AND o.seller_ID=11;

-- Evidencia_07_Pago_Rechazado.png
SELECT p.ID AS pago_ID,p.order_ID,p.amount,p.status+0 AS pago_autorizado,
       t.transaction_ref,t.status+0 AS transaccion_autorizada
FROM tb_payments p JOIN tb_payment_transaction t ON t.payment_ID=p.ID
JOIN tb_buyer_orders o ON o.ID=p.order_ID
WHERE o.buyer_ID=15 AND o.seller_ID=11;

-- Evidencia_08_Cancelacion_Stock.png
SELECT c.ID AS cancelacion_ID,c.order_ID,c.reason,c.status+0 AS activa,
       ci.product_ID,ci.quantity
FROM tb_order_cancellations c JOIN tbd_cancellation_items ci
ON ci.cancellation_ID=c.ID
JOIN tb_buyer_orders o ON o.ID=c.order_ID
WHERE o.buyer_ID=15 AND o.seller_ID=11;

-- Evidencia_09_Cupon_Reemitido.png
SELECT c.ID,c.coupon_code,c.coupon_status,c.coupon_amount,
       c.original_coupon_ID,m.status+0 AS metodo_activo
FROM tb_p04_coupons c JOIN tbd_user_payment_methods m
ON m.provider_method_ref=c.coupon_code AND m.provider='SIMULADOR_P04'
WHERE c.user_ID=15 ORDER BY c.ID;

-- Evidencia_10_Verificacion_Final.png
SELECT o.ID AS orden_ID,o.fulfillment_status AS estado_orden,
       (SELECT COUNT(*) FROM tb_payments p WHERE p.order_ID=o.ID AND p.status=b'1') AS pagos_autorizados,
       (SELECT COUNT(*) FROM tb_payments p WHERE p.order_ID=o.ID AND p.status=b'0') AS pagos_rechazados,
       (SELECT COUNT(*) FROM tb_order_cancellations ca WHERE ca.order_ID=o.ID) AS cancelaciones,
       (SELECT COUNT(*) FROM tb_p04_coupons c WHERE c.user_ID=o.buyer_ID AND c.coupon_status='ISSUED' AND c.original_coupon_ID IS NOT NULL) AS cupones_reemitidos,
       (SELECT COUNT(*) FROM tb_shipments s WHERE s.order_ID=o.ID) AS envios
FROM tb_buyer_orders o WHERE o.buyer_ID=15 AND o.seller_ID=11;

-- Evidencia_11_Stock_Sin_Cambios.png
-- Si capturaste stock inicial durante seccion 02, usa esta consulta para comparar.
SELECT p.ID,p.name,p.current_stock AS stock_final,
       (SELECT oi.quantity FROM tbd_order_items oi JOIN tb_buyer_orders o
        ON o.ID=oi.seller_order_ID WHERE o.buyer_ID=15 AND o.seller_ID=11 AND oi.product_ID=p.ID LIMIT 1)
       AS unidades_solicitadas
FROM tb_products p WHERE p.ID=20;
```

## 6. Comprobaciones principales

La evidencia 10 confirma la combinación siguiente para la orden 4:

- `estado_orden = Canceled`
- `pagos_autorizados = 0`
- `pagos_rechazados = 1`
- `cancelaciones = 1`
- `cupones_reemitidos = 1`
- `envios = 0`

La evidencia 9 presenta el cupón original con estado `INVALIDATED`, método inactivo (`0`), y el cupón reemitido con estado `ISSUED`, método activo (`1`). La evidencia 11 registra un inventario final de **311 unidades**, igual al valor mostrado en la evidencia 3: no hubo descuento por la compra cancelada.

**Límite de verificación:** este README documenta los resultados visibles en las capturas; no constituye una consulta directa a la instancia MySQL actual ni demuestra que exista una integración con una entidad bancaria o un proveedor real de cupones.

## 7. Conclusión

El Caso 5 cumple el objetivo de simulación: se detectó la insuficiencia de inventario antes de completar la venta, el intento de pago quedó rechazado, la orden se canceló, no se generó envío y se emitió un nuevo cupón ficticio para reemplazar el que estaba asociado al intento fallido. Se preservó la trazabilidad de las operaciones sin alterar las 311 unidades disponibles del producto.
