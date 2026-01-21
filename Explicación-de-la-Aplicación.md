# 📱 Funcionamiento de Bar Manolo

Esta guía detalla paso a paso cómo utilizar las funcionalidades principales de la aplicación para gestionar el servicio diario.

---

## 1. Pantalla Principal

Es el centro de control de la aplicación. Aquí tendrás una visión global del estado del bar.

### 📋 Elementos Visuales
* **Logo del Bar:** Identificación visual del establecimiento.
* **Lista de Pedidos Activos:** Tarjetas individuales que muestran:
    * 🏷️ Número de mesa.
    * 📦 Cantidad de productos.
    * 💶 Precio total acumulado.

### 👆 Acciones Disponibles

| Acción | Gesto / Botón | Descripción |
| :--- | :---: | :--- |
| **Ver Detalle** | Pulsar | Abre la información completa del pedido. |
| **Eliminar** | Deslizar ⬅️ | Borra el pedido (Swipe-to-delete). |
| **Crear Nuevo** | Botón `(+)` | Inicia el proceso de un nuevo pedido. |

<div align="center">
<img width="335" height="719" alt="Captura de pantalla 2026-01-21 a las 22 35 53" src="https://github.com/user-attachments/assets/d4b2016f-1971-4374-872b-273a8dcc457b" />
  <br>
  <em>Vista de la Pantalla Principal</em>
</div>

---

## 2. Crear un Nuevo Pedido

El proceso de alta de pedidos está diseñado para ser rápido y sin errores.

### 📝 Pasos a seguir

1.  Pulsa el **botón flotante (+)** en la pantalla principal.
2.  Introduce el **Número de Mesa**.
3.  Pulsa **"Añadir Producto"** para ir al catálogo.
4.  Selecciona lo que el cliente desea (ver sección siguiente).
5.  Revisa el **resumen provisional** (productos y total).
6.  Pulsa **"Guardar"** para confirmar.

### ✅ Validaciones del Sistema
El sistema te ayudará a evitar errores comunes:
* 🔴 **Obligatorio:** No puedes guardar sin número de mesa.
* 🔢 **Rango:** La mesa debe estar entre la 1 y la 100.
* 🛒 **Contenido:** Debes añadir al menos un producto.
* ℹ️ **Duplicados:** Si la mesa ya está ocupada, verás un aviso.

---

## 3. Seleccionar Productos

En esta pantalla gestionas el contenido del pedido.

### Ficha de Producto
Cada ítem del catálogo muestra:
* 🖼️ Imagen y Nombre.
* 💰 Precio unitario.
* 🔢 Cantidad seleccionada actualmente.

### 🎛️ Cómo ajustar cantidades

* **Botón `(+)`**: Añade 1 unidad.
* **Botón `(-)`**: Resta 1 unidad.
* **Confirmar**: Guarda la selección y vuelve al resumen.
* **Cancelar**: Vuelve atrás sin guardar cambios.

> **💡 Nota:** Si estás editando un pedido que ya existía, los contadores aparecerán con las cantidades que ya habías marcado previamente.

---

## 4. Ver Detalle del Pedido

Antes de cobrar o servir, es útil revisar el detalle completo.

### Información en Pantalla

1.  **Encabezado:** Número de mesa bien visible.
2.  **Desglose de Productos:**
    * Imagen y Nombre.
    * `Cantidad` × `Precio Unitario` = **Subtotal**.
3.  **Total Final:** La suma de todos los conceptos.

### ¿Cuándo usar esta vista?
* ✅ Para verificar la comanda antes de enviarla a cocina.
* ✅ Para confirmar los productos con el cliente.
* ✅ Para revisar el importe final a cobrar.

---

## 5. Eliminar un Pedido

### 🗑️ Proceso de Eliminación

1.  Localiza el pedido en la **Pantalla Principal**.
2.  **Desliza el dedo hacia la izquierda** sobre la tarjeta del pedido.
3.  Verás un fondo rojo con un icono de papelera.
4.  **Suelta** el dedo para confirmar.
5.  Un mensaje (Snackbar) confirmará la acción.

> **⚠️ IMPORTANTE**
> * Esta acción **NO se puede deshacer**.
> * El pedido se borrará permanentemente de la base de datos.
> * Elimina solo los pedidos que ya hayan sido cobrados o cancelados por el cliente.

---

## 6. Consejos de Uso

### ⚡ Buenas Prácticas y Atajos

* **Validación visual:** Acostúmbrate a revisar el total en el resumen provisional antes de guardar.
* **Rapidez:** El gesto de deslizar es mucho más rápido que entrar al detalle para borrar. Úsalo en horas punta.
* **Ayuda:** Si no sabes qué hace un botón, mantén el dedo pulsado sobre él para ver un **Tooltip** de ayuda.
* **Orden:** Intenta mantener la lista de pedidos limpia, eliminando las mesas que ya han pagado.

---

[⬅ Volver al Índice](Manual-de-Usuario)