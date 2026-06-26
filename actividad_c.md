# C. Actividades de apropiación del conocimiento

## 1. Código de Estado HTTP (Status Codes)

**¿Cuál es la diferencia técnica entre un error 400, 404 y 500?**

La diferencia entre estos códigos de estado HTTP es la siguiente:

* **Error 400 (Bad Request):** Significa que la solicitud enviada por el cliente está mal escrita o contiene datos inválidos, por lo que el servidor no puede procesarla.

* **Error 404 (Not Found):** Significa que el servidor no encontró la ruta, archivo o recurso solicitado.

* **Error 500 (Internal Server Error):** Significa que ocurrió un error interno en el servidor o en el código de la aplicación mientras procesaba la solicitud.

---

## 2. Persistencia de la Estructura

**¿Por qué es vital para un desarrollador de Frontend que el JSON de respuesta siempre tenga las mismas llaves (`success`, `data`, `message`), incluso cuando hay un error?**

Es importante porque el desarrollador de Frontend siempre sabrá dónde encontrar la información dentro de la respuesta (`success`, `data` y `message`).

Además:

* Reduce los errores, ya que no es necesario comprobar si la respuesta utiliza diferentes nombres como `error`, `mensaje` o `resultado`.
* Simplifica el código, porque se puede utilizar la misma lógica para procesar todas las respuestas del servidor.
* Facilita el mantenimiento del proyecto, ya que todos los desarrolladores conocen la estructura de las respuestas.
* Permite mostrar mensajes claros al usuario, porque el Frontend solo necesita leer la propiedad `message` para informar lo que ocurrió.

---

## 3. Middleware

**En el contexto de Node.js, ¿cuál es la función de un componente que se ejecuta "en medio" de la petición y la respuesta final?**

Un **middleware** es una función que se ejecuta entre la solicitud (**request**) del cliente y la respuesta (**response**) que envía el servidor.

Su función principal es procesar, validar o modificar la petición antes de que llegue a la ruta final. También puede interceptar la respuesta antes de enviarla al cliente.

### Un middleware puede:

* Validar los datos enviados por el usuario.
* Verificar la autenticación y los permisos.
* Manejar errores.
* Modificar los objetos `req` o `res`.
* Ejecutar código antes de que la petición llegue al controlador.
