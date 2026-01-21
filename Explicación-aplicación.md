# Explicación de la Aplicación

Esta guía explica todas las funcionalidades principales de Bar Manolo.

---

## Pantalla Principal

Al abrir la aplicación, se muestra la pantalla principal con:

- **Logo del Bar**: Identificación visual del establecimiento
- **Lista de Pedidos Activos**: Muestra todos los pedidos actuales con:
  - Número de mesa
  - Cantidad total de productos
  - Precio total del pedido

### Acciones Disponibles

- **Ver detalle**: Pulsa sobre un pedido para ver su información completa
- **Eliminar pedido**: Desliza un pedido hacia la izquierda para eliminarlo
- **Crear pedido**: Pulsa el botón flotante (+) para crear uno nuevo

![Pantalla Principal](../assets/manolo.png)

---

## Crear un Nuevo Pedido

### Pasos para Crear un Pedido

1. **Pulsar el botón flotante (+)** en la pantalla principal
2. **Introducir el número de mesa** (obligatorio, debe ser entre 1-100)
3. **Pulsar "Añadir Producto"** para seleccionar los productos
4. **Visualizar el resumen provisional** con los productos y el total
5. **Guardar el pedido** pulsando el botón "Guardar"

### Opciones Adicionales

- **Cancelar**: Descarta el pedido y vuelve a la pantalla principal
- **Resumen**: Muestra una vista previa detallada antes de guardar

### Validaciones

- ✅ El número de mesa es obligatorio
- ✅ Debe ser un número entre 1 y 100
- ✅ Debe haber al menos un producto en el pedido
- ℹ️ Si la mesa ya tiene un pedido, se mostrará un mensaje informativo

---

## Seleccionar Productos

En la pantalla de selección de productos puedes ver todos los productos disponibles y añadirlos al pedido.

### Visualización de Productos

Cada producto muestra:
- 🖼️ Imagen representativa
- 📝 Nombre del producto
- 💰 Precio unitario
- 🔢 Cantidad actual en el pedido

### Añadir/Quitar Productos

- **Botón +**: Incrementa la cantidad del producto en 1 unidad
- **Botón -**: Disminuye la cantidad del producto en 1 unidad
- **Cantidad**: Se muestra entre ambos botones

### Confirmar o Cancelar

- **Confirmar**: Guarda los productos seleccionados y vuelve a la pantalla de creación
- **Cancelar**: Descarta los cambios y vuelve sin guardar

> **💡 Nota**: Si editas un pedido existente, los productos ya seleccionados aparecerán con sus cantidades actuales.

---

## Ver Detalle del Pedido

La vista de detalle muestra toda la información del pedido de forma clara y organizada.

### Información Mostrada

**Encabezado**:
- Número de mesa del pedido

**Lista de Productos**:
Para cada producto se muestra:
- Imagen
- Nombre
- Cantidad pedida
- Precio unitario
- Subtotal (cantidad × precio)

**Total del Pedido**:
- Suma total de todos los productos

### Uso de esta Pantalla

Esta vista es útil para:
- ✅ Verificar que el pedido está correcto
- ✅ Confirmar los productos antes de servir
- ✅ Revisar el total a cobrar
- ✅ Mostrar el pedido al cliente si es necesario

---

## Eliminar un Pedido

Cuando un pedido ha sido completado o debe cancelarse, puedes eliminarlo fácilmente.

### Pasos para Eliminar

1. **En la pantalla principal**, localiza el pedido a eliminar
2. **Desliza el pedido hacia la izquierda**
3. Aparecerá un fondo rojo con icono de papelera 🗑️
4. **Suelta** para confirmar la eliminación
5. Se mostrará un mensaje de confirmación

### ⚠️ Importante

- Esta acción **no se puede deshacer**
- El pedido se eliminará permanentemente
- Asegúrate de eliminar solo los pedidos ya completados o cancelados

---

## Consejos de Uso

### ✅ Buenas Prácticas

1. **Verifica el número de mesa** antes de guardar el pedido
2. **Revisa el total** en el resumen provisional antes de confirmar
3. **Usa el detalle** para confirmar con el cliente antes de servir
4. **Elimina los pedidos** solo cuando estén completados

### ⚡ Atajos Rápidos

- Deslizar para eliminar es más rápido que usar botones
- Los tooltips en los botones te ayudan a saber qué hace cada uno
- La validación automática previene errores comunes

---

**[[⬅️ Volver al Índice|Índice]]** | **[[➡️ Preguntas Frecuentes]]**
