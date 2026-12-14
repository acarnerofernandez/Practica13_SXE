# Práctica Odoo — ParguelaPlus S.L.

## 1. Almacenes
* **Almacén central (`WH`):** configurado para *Comprar para reabastecer*.
  ![Almacén central](Imagenes/img.png)

* **Tienda Vigo (`TIE`):** configurada para *Reabastecer desde: almacén central*.
  ![Tienda Vigo](Imagenes/img_1.png)

## 2. Productos e Inventario Inicial
* **Portátil Pro 14" (`HW-001`):** seguimiento por número de serie único.
  ![Portátil Pro 14"](Imagenes/img_2.png)

* **Portátil Básico 15" (`HW-002`):** seguimiento por número de serie único.
  ![Portátil Básico 15"](Imagenes/img_3.png)

* **Inventario físico inicial:** carga de stock y números de serie en `WH`.
  ![Inventario inicial](Imagenes/img_4.png)

## 3. Facturación y Cobros
* **Factura `F2026-0101`:** emitida a *Distribuciones Atlántico S.L.*
  ![Factura F2026-0101](Imagenes/img_5.png)

* **Registro de pago:** asistente de cobro por banco.
  ![Registro de pago](Imagenes/img_6.png)

* **Estado Pagado (`F2026-0101`):**
  ![Factura pagada](Imagenes/img_7.png)

* **Pago parcial (`F2026-0103`):** cobro de `150,00 €` a *Ferretería O Castro*.
  ![Pago parcial](Imagenes/img_8.png)

* **Estado Parcial (`F2026-0103`):** pendiente `164,24 €`.
  ![Factura parcial](Imagenes/img_9.png)

* **Resumen de facturas de cliente:**
  ![Facturas cliente](Imagenes/img_10.png)

* **Resumen de facturas de proveedor:**
  ![Facturas proveedor](Imagenes/img_11.png)

## 4. Ciclo de Compra (`P00001`)
* **Pedido de compra:** 3 uds. de `HW-001` a *Infodistribución Galicia S.A.*
  ![Pedido compra](Imagenes/img_12.png)

* **Recepción (`WH/IN/00001`):** entrada con números de serie `HW001-0003` a `HW001-0005`.
  ![Recepción compra](Imagenes/img_13.png)

* **Factura de proveedor (`FACTU/2026/12/0001`):**
  ![Factura compra](Imagenes/img_14.png)

## 5. Ciclo de Venta (`S00001`)
* **Pedido de venta:** 3 uds. de `HW-001` para *Distribuciones Atlántico S.L.*
  ![Pedido venta](Imagenes/img_15.png)

* **Primera entrega parcial (`WH/OUT/00001`):** salida de 2 uds. (`HW001-0001` y `HW001-0002`).
  ![Entrega parcial](Imagenes/img_16.png)

* **Factura de la entrega (`F2026-0107`):**
  ![Factura venta](Imagenes/img_17.png)

* **Pedido completado (`S00001`):**
  ![Pedido completado](Imagenes/img_18.png)

* **Trazabilidad `HW001-0003`:**
  ![Trazabilidad HW001-0003](Imagenes/img_19.png)

* **Trazabilidad `HW001-0001`:**
  ![Trazabilidad HW001-0001](Imagenes/img_20.png)

* **Stock restante en almacén:** `HW001-0004` y `HW001-0005`.
  ![Stock restante](Imagenes/img_21.png)

## 6. Traslados Internos
* **Orden de traslado (`WH/INT/00001`):** 8 uds. de `HW-004` de `WH/stock` a `TIE/Stock`.
  ![Traslado WH/INT/00001](Imagenes/img_22.png)

* **Validación parcial (`WH/INT/00001`):** 5 uds. enviadas.
  ![Traslado parcial](Imagenes/img_23.png)

* **Entrega restante (`WH/INT/00002`):** 3 uds. enviadas.
  ![Traslado restante](Imagenes/img_24.png)

* **Stock final `HW-004`:** 7 uds. en `WH` y 8 uds. en `TIE`.
  ![Stock final HW-004](Imagenes/img_25.png)

## 7. Variantes y Presupuesto
* **Variantes de Funda portátil:** tamaños `14"` (`FU-001-14`) y `15"` (`FU-001-15`).
  ![Variantes funda](Imagenes/img_26.png)

* **Presupuesto de venta:** 6 uds. de cada talla para *Academia Castelao S.Coop.*
  ![Presupuesto venta](Imagenes/img_27.png)


## Declaración de errores

| Fecha | Problema | Solución |
| :--- | :--- | :--- |
| **11/12/2026** | No se veían los números de serie en el informe de Stock de `HW-001`. | Desplegar los grupos y activar las columnas ocultas de número de serie y ubicación. |
| **11/12/2026** | No sabía dónde indicar el distribuidor en el producto *Funda para portátil*. | Entrar en la pestaña **Compra** del producto y pulsar *Agregar una línea*. |

## Declaración de uso de IA

* **Herramienta utilizada:** Gemini (Google).
* **Finalidad:** Resolución de dudas y creacion de la estructura del readme