# Manual de Usuario - App Bar

---

## **Portada**

- **Versión:** 1.0  
- **Fecha:** 02/02/2026  
- **Desarrollado por:** [Tu Nombre]  
- **Contacto:** tuemail@dominio.com  

---

## **Índice**

1. [Explicación de la aplicación](#explicación-de-la-aplicación)  
2. [Preguntas frecuentes (FAQ)](#preguntas-frecuentes-faq)  
3. [Contacto y soporte](#contacto-y-soporte)  

---

## **Explicación de la aplicación**

### 1. Pantalla principal - Pedidos
- Al abrir la aplicación verás la lista de pedidos actuales.  
- Cada pedido muestra: nombre de la mesa, número de productos y total.  
- **Crear nuevo pedido:** presiona el botón flotante (+) en la esquina inferior derecha.  
- **Tooltip:** si mantienes presionado el botón, verás "Crear un nuevo pedido".  

### 2. Crear pedido
- Ingresa el nombre o número de la mesa.  
- Selecciona los productos que deseas añadir al pedido:  
  - Pulsa “Seleccionar productos”.  
  - Marca o desmarca los productos tocando sobre ellos.  
  - Los productos seleccionados muestran un icono de eliminar (quitar).  
  - Tooltips indican la acción de cada botón.  
- Puedes ver un **resumen provisional** con número de productos y total.  
- Presiona **Guardar pedido** para añadirlo a la lista.  
  - Si no ingresaste mesa o no seleccionaste productos, se mostrará un **SnackBar** indicando el error.  
- Presiona **Ver resumen** para ver todos los productos y total antes de guardar.  

### 3. Seleccionar productos
- Lista con todos los productos del bar.  
- Toca un producto para seleccionarlo o deseleccionarlo.  
- SnackBars indican si agregaste o quitaste un producto.  
- Confirmar seleccionados devuelve los productos a la pantalla de creación de pedido.  
- Cancelar descarta los cambios.  

### 4. Resumen del pedido
- Muestra todos los productos del pedido con cantidad y precio.  
- Muestra el total del pedido.  
- Botón **Volver** para regresar a la pantalla anterior.  

---

## **Preguntas frecuentes (FAQ)**

**Q1:** ¿Qué pasa si intento guardar un pedido sin ingresar la mesa?  
**A1:** Aparecerá un mensaje de error indicando que debes ingresar el nombre o número de la mesa.

**Q2:** ¿Qué pasa si no selecciono ningún producto?  
**A2:** Aparecerá un mensaje de error indicando que debes seleccionar al menos un producto.

**Q3:** ¿Puedo eliminar un producto de un pedido antes de guardarlo?  
**A3:** Sí, toca el icono de eliminar en el producto o vuelve a tocar el producto seleccionado.

**Q4:** ¿Cómo veo el resumen de un pedido antes de guardarlo?  
**A4:** Pulsa el botón **Ver resumen** en la pantalla de creación de pedido.

**Q5:** ¿Puedo cancelar un pedido que estoy creando?  
**A5:** Sí, pulsa **Cancelar** y volverás a la pantalla principal sin guardar el pedido.

---

## **Contacto y soporte**

- **Desarrollador:** [Tu Nombre]  
- **Correo electrónico:** tuemail@dominio.com  
- Para dudas o incidencias, escribe un email detallando tu problema.  
- También puedes abrir un **issue en el repositorio de GitHub** para reportar errores o sugerencias.
