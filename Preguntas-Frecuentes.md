# ❓ Preguntas Frecuentes

Respuestas a las dudas más comunes sobre el uso y funcionamiento de Bar Manolo.

---

## 🛒 Gestión de Pedidos

<details>
<summary><strong>¿Puedo modificar un pedido ya creado?</strong></summary>
<br>

**Sí.** Si intentas crear un nuevo pedido para una mesa que ya tiene uno activo, la aplicación detectará que existe y te permitirá añadir productos.

**Cómo hacerlo:**
1. Crea un nuevo pedido con el mismo número de mesa.
2. Añade los productos que desees.
3. Al guardar, se actualizarán los productos del pedido existente sumando los nuevos.
</details>

<details>
<summary><strong>¿Puedo crear un pedido sin productos?</strong></summary>
<br>

**No.** La aplicación requiere que añadas al menos un producto antes de poder guardar. Esto evita la creación accidental de pedidos vacíos.

Si intentas guardar sin productos, verás el mensaje: *"Debe engadir polo menos un produto"*.
</details>

<details>
<summary><strong>¿Cómo sé el total del pedido antes de guardarlo?</strong></summary>
<br>

Hay dos formas de consultar el importe:
1. **Resumen Provisional:** En la pantalla de creación, el total se actualiza en tiempo real al añadir items.
2. **Botón Resumen:** Muestra un desglose detallado con subtotales por producto antes de confirmar.
</details>

<details>
<summary><strong>¿Cuántos productos puedo añadir a un pedido?</strong></summary>
<br>

**No hay límite técnico.** Puedes añadir tantos productos y cantidades como necesites. La lista permite desplazamiento vertical (scroll) para visualizar todos los elementos.
</details>

<details>
<summary><strong>¿Qué pasa si elimino un pedido por error?</strong></summary>
<br>

**Importante:** No se puede recuperar un pedido eliminado. La eliminación es permanente.

Recomendamos eliminar los pedidos únicamente cuando la mesa haya sido cobrada o cancelada definitivamente.
</details>

---

## ⚙️ Aspectos Técnicos

<details>
<summary><strong>¿Qué pasa si introduzco un número de mesa inválido?</strong></summary>
<br>

El sistema valida automáticamente que el número de mesa cumpla tres condiciones:
* Ser un número válido (sin letras).
* Ser mayor que 0.
* Ser menor que 100.

Si no se cumplen, aparecerá un mensaje de error impidiendo guardar el pedido.
</details>

<details>
<summary><strong>¿Los pedidos se guardan si cierro la aplicación?</strong></summary>
<br>

**Actualmente no.** Los pedidos se mantienen en memoria solo durante la sesión activa.

* Si cierras la aplicación completamente o reinicias el dispositivo, los datos se perderán.
* Estamos trabajando en la persistencia de datos para futuras versiones.
</details>

<details>
<summary><strong>¿Necesito conexión a internet para usar la app?</strong></summary>
<br>

**No.** Las funciones principales (crear, editar y eliminar pedidos) funcionan totalmente offline.

*Nota:* Las imágenes de los productos se cargan desde internet. Si no tienes conexión, la aplicación funcionará correctamente, pero no verás las fotos de los productos.
</details>

---

## 📱 Dispositivos y Otros

<details>
<summary><strong>¿Puedo usar la aplicación en tablet?</strong></summary>
<br>

**Sí.** La interfaz se adapta automáticamente a pantallas más grandes, lo que permite visualizar mejor las listas de pedidos y las imágenes de los productos.
</details>

<details>
<summary><strong>¿Está disponible en otros idiomas?</strong></summary>
<br>

Actualmente la aplicación está disponible principalmente en **gallego**. Se planea el soporte multiidioma completo en próximas actualizaciones.
</details>

<details>
<summary><strong>¿Cómo puedo sugerir una nueva funcionalidad?</strong></summary>
<br>

Para sugerencias o reporte de errores, por favor consulta la sección de **[[Contacto y Soporte]]**.
</details>

---

[⬅ Volver al Índice](Manual-de-Usuario)