# Práctica 04 — Caso 04: Entrega fallida y recolección en punto autorizado

## 1. Objetivo

Simular una compra de **tres productos distintos de un mismo proveedor**, registrar un método **SPEI** como alternativa, efectuar **un único pago en efectivo**, documentar un primer intento de entrega fallido y finalizar la compra mediante **recolección del comprador en un punto establecido**.

> **Alcance:** ejecución académica en MySQL 8.x sobre `db_test_7b`. No se realizó una transferencia bancaria SPEI ni una entrega física real. Los registros de cobro y envío son simulados.

## 2. Datos utilizados

| Dato | Resultado comprobado |
|---|---|
| Base de datos | `db_test_7b` |
| Comprador | Usuario **16**, `sim03_t1_00004` |
| Vendedor / proveedor | Usuario **11**, `maria` |
| Carrito | **5** |
| Orden | **5** |
| Productos diferentes | **3** |
| Unidades totales | **4** |
| Importe único | **$16,596.00 MXN** |
| Pago | ID **11**, **CASH**, autorizado |
| SPEI | Registrado, **no utilizado** |
| Primer intento de envío | ID **5**, guía `P04-CASO4-INTENTO-0001` |
| Recolección | Envío ID **6**, guía `P04-CASO4-PICKUP-0002` |
| Estado final | **`Delivered`** |

### Productos de la orden

| ID | Producto | Precio unitario (MXN) | Cantidad | Subtotal (MXN) |
|---:|---|---:|---:|---:|
| 1 | Laptop Lenovo IdeaPad 3 | $14,999.00 | 1 | $14,999.00 |
| 2 | Mouse Logitech M170 | $349.00 | 2 | $698.00 |
| 3 | Teclado Redragon Kumara K552 | $899.00 | 1 | $899.00 |
| | **Total** | | **4** | **$16,596.00** |

## 3. Resumen del procedimiento

1. **Validación:** se verificó la existencia y activación de comprador y vendedor, asociación del proveedor y productos con existencias suficientes.
2. **Estructura logística:** se creó, de ser necesario, la tabla auxiliar `p04_case04_delivery_events`, que diferencia los eventos `FAILED_DELIVERY`, `AVAILABLE_PICKUP` y `COLLECTED`.
3. **Carrito:** se creó el carrito del comprador 16 y se agregaron los productos 1, 2 y 3 con cantidades 1, 2 y 1.
4. **Orden:** se registró la orden 5 en `tb_buyer_orders`, y se guardaron sus artículos y precios en `tbd_order_items`.
5. **Domicilios:** se registraron `Casa Caso 4` y `Punto de recoleccion Caso 4`, con sus componentes de dirección ficticios.
6. **Métodos de pago:** el usuario recibió SPEI como opción disponible y CASH como método aplicado al cobro; no se duplicó la transacción.
7. **Pago único:** se creó un pago autorizado por $16,596.00 y la referencia simulada `SIM-P04-CASO4-CASH-AUTORIZADO`.
8. **Primer intento:** se generó el envío 5 y el evento `FAILED_DELIVERY` porque no se localizó al destinatario en el domicilio simulado.
9. **Recolección:** se registró el envío 6 y los eventos `AVAILABLE_PICKUP` y `COLLECTED`; el comprador simulado recogió el pedido.
10. **Cierre:** se dejó la orden en estado `Delivered` y se descontaron las cuatro unidades vendidas del inventario de los tres productos.

### Resultado del inventario

| Producto ID | Unidades vendidas | Existencia final | Existencia previa inferida* |
|---:|---:|---:|---:|
| 1 | 1 | 9 | 10 |
| 2 | 2 | 21 | 23 |
| 3 | 1 | 11 | 12 |

*La existencia previa es un cálculo (`stock_actual + unidades_vendidas`) de la consulta de evidencia, no una captura histórica del valor antes del proceso. Las capturas y la ejecución SQL son consistentes con un descuento de 1, 2 y 1 unidades, respectivamente.*

## 4. Consultas y scripts

Archivos incluidos en esta carpeta:

- [`01_Caso04_Proceso.sql`](01_Caso04_Proceso.sql): verificación de precondiciones, tabla auxiliar, procedimiento `p04_case04_ejecutar()`, transacción, inserciones, cambios de estado, gestión de eventos y descuento de existencias.
- [`02_Caso04_Evidencias.sql`](02_Caso04_Evidencias.sql): trece consultas `SELECT` para obtener cada captura.

El procedimiento usa una transacción y un manejador `SQLEXCEPTION` que realiza `ROLLBACK` cuando falla una validación o inserción. **No se debe volver a ejecutar después de registrar la orden 5**, pues se podrían duplicar acciones de negocio; de hecho, el procedimiento comprueba si ya existe la orden del comprador 16 con el vendedor 11.

### Consulta final de control

```sql
USE db_test_7b;

SELECT
    o.ID AS orden,
    o.fulfillment_status AS estado,
    COUNT(DISTINCT oi.product_ID) AS productos,
    MAX(CASE WHEN p.status = b'1' THEN p.amount ELSE 0 END) AS monto_pagado,
    (SELECT COUNT(*) FROM tb_shipments s WHERE s.order_ID = o.ID) AS envios,
    (SELECT COUNT(*) FROM p04_case04_delivery_events e
     WHERE e.order_ID = o.ID AND e.event_type = 'FAILED_DELIVERY') AS intentos_fallidos,
    (SELECT COUNT(*) FROM p04_case04_delivery_events e
     WHERE e.order_ID = o.ID AND e.event_type = 'COLLECTED') AS recolecciones_confirmadas
FROM tb_buyer_orders o
JOIN tbd_order_items oi ON oi.seller_order_ID = o.ID
LEFT JOIN tb_payments p ON p.order_ID = o.ID
WHERE o.buyer_ID = 16 AND o.seller_ID = 11
GROUP BY o.ID, o.fulfillment_status;
```

**Resultado observado:** orden **5**; estado `Delivered`; **3** productos; **$16,596.00** pagados; **2** envíos; **1** intento fallido; **1** recolección confirmada.

## 5. Evidencias de MySQL Workbench

Las trece imágenes recibidas fueron inspeccionadas y presentan resultados consistentes con el flujo documentado. Para visualizar los enlaces desde GitHub, mantén la carpeta `evidencias/` al lado de este README.

| Nº | Archivo | Qué demuestra |
|---:|---|---|
| 01 | [Evidencia_01_Comprador_Proveedor.png](evidencias/Evidencia_01_Comprador_Proveedor.png) | Usuarios 11 (vendedor) y 16 (comprador), ambos activos. |
| 02 | [Evidencia_02_Productos_Mismo_Proveedor.png](evidencias/Evidencia_02_Productos_Mismo_Proveedor.png) | Productos 1, 2 y 3 asociados al vendedor 11 y cantidades previstas. |
| 03 | [Evidencia_03_Carrito.png](evidencias/Evidencia_03_Carrito.png) | Carrito 5, tres artículos diferentes y cuatro unidades. |
| 04 | [Evidencia_04_Orden.png](evidencias/Evidencia_04_Orden.png) | Orden 5, importe de $16,596.00 y estado Delivered. |
| 05 | [Evidencia_05_Detalle_Orden.png](evidencias/Evidencia_05_Detalle_Orden.png) | Detalle y subtotales de cada producto. |
| 06 | [Evidencia_06_Domicilios.png](evidencias/Evidencia_06_Domicilios.png) | Dirección de casa y punto de recolección, con componentes de dirección. |
| 07 | [Evidencia_07_SPEI_y_Efectivo.png](evidencias/Evidencia_07_SPEI_y_Efectivo.png) | SPEI registrado sin usar y CASH registrado como usado. |
| 08 | [Evidencia_08_Pago_Unico_Efectivo.png](evidencias/Evidencia_08_Pago_Unico_Efectivo.png) | Pago 11, por $16,596.00, transacción CASH autorizada. |
| 09 | [Evidencia_09_Intento_Fallido.png](evidencias/Evidencia_09_Intento_Fallido.png) | Evento FAILED_DELIVERY del primer envío, sin destinatario localizado. |
| 10 | [Evidencia_10_Punto_Recoleccion.png](evidencias/Evidencia_10_Punto_Recoleccion.png) | Eventos AVAILABLE_PICKUP y COLLECTED del envío de recolección. |
| 11 | [Evidencia_11_Envios.png](evidencias/Evidencia_11_Envios.png) | Dos registros: intento fallido (envío 5) y recolección (envío 6). |
| 12 | [Evidencia_12_Inventario_Final.png](evidencias/Evidencia_12_Inventario_Final.png) | Existencias actuales de productos 1, 2 y 3: 9, 21 y 11. |
| 13 | [Evidencia_13_Verificacion_Final.png](evidencias/Evidencia_13_Verificacion_Final.png) | Orden 5 Delivered; 3 productos, $16,596.00, 2 envíos, 1 fallo y 1 recogida. |

## 6. Aclaraciones técnicas y límites

- La columna `tb_shipments.status` es de tipo `BIT`; **no es un catálogo de estados logísticos**. La evidencia explícita de intento fallido y recolección está en `p04_case04_delivery_events`.
- El estado `Delivered` indica el cierre **simulado** de la orden tras el evento `COLLECTED`. No se confunde con una entrega exitosa en el primer domicilio.
- Se registraron opciones `SPEI` y `CASH`, pero **el único pago efectuado fue CASH**. No se hizo ni se documenta una transferencia SPEI.
- Los domicilios y la paquetería son ficticios para efectos del laboratorio.
- La evidencia de inventario confirma las existencias finales y permite inferir las anteriores; no constituye por sí sola una auditoría histórica independiente.

## 7. Estructura de carpetas

```text
Practica04/
└── Casos/
    └── Caso04_EntregaRecoleccion/
        ├── README.md
        ├── 01_Caso04_Proceso.sql
        ├── 02_Caso04_Evidencias.sql
        └── evidencias/
            ├── Evidencia_01_Comprador_Proveedor.png
            ├── ...
            └── Evidencia_13_Verificacion_Final.png
```

## 8. Conclusión

El Caso 4 documenta una orden pagada en efectivo que **no pudo entregarse en el domicilio inicial**, pero se completó mediante **recolección posterior**. El historial conserva el primer intento fallido y el evento de recogida sin generar un segundo cobro. El registro final presenta tres productos comprados a un solo proveedor, cuatro unidades despachadas, importe autorizado de **$16,596.00 MXN** y estado `Delivered`. Esto cumple el flujo de prueba planteado, dentro del alcance de una simulación académica.
