# Validaciones y errores

En esta página se resume cómo se validan los datos en la aplicación y qué tipos de errores puede devolver la API.

La idea de estas validaciones es evitar que se guarden datos incorrectos y responder de una forma más clara cuando algo falla.

---

## Dónde se validan los datos

Las validaciones se hacen en dos niveles:

### En el frontend

Antes de enviar algunos formularios, se hacen comprobaciones básicas para mejorar la experiencia del usuario.

Por ejemplo:

- comprobar si hay campos obligatorios vacíos
- comprobar si la URL de la imagen tiene un formato válido
- evitar enviar formularios claramente incorrectos

Estas validaciones ayudan al usuario, pero no sustituyen la validación del backend.

### En el backend

El backend vuelve a validar los datos usando `express-validator`.

Esto es importante porque la API debe ser capaz de controlar errores aunque la petición no venga del frontend, por ejemplo si se prueba directamente desde Postman.

---

## Qué se valida en equipos

En las rutas de equipos se comprueban cosas como:

- que `name` no esté vacío
- que `city` no esté vacía
- que `sport` no esté vacío
- que `image_url`, si se envía, sea una URL válida
- que el `id` usado en la ruta sea un entero válido

### Ejemplos de errores posibles

```json
{
  "message": "El nombre es obligatorio"
}
```

```json
{
  "message": "La ciudad es obligatoria"
}
```

```json
{
  "message": "La imagen debe ser una URL válida"
}
```

```json
{
  "message": "El id del equipo debe ser un número entero válido"
}
```

---

## Qué se valida en jugadores

En las rutas de jugadores se comprueban cosas como:

- que `name` no esté vacío
- que `birth_date` no esté vacía
- que `birth_date` tenga formato `dd-mm-yyyy`
- que `position` no esté vacía
- que `id_team` sea un entero válido
- que el `id` del jugador usado en la ruta sea correcto
- que en la búsqueda exista el parámetro `name`

### Ejemplos de errores posibles

```json
{
  "message": "El nombre es obligatorio"
}
```

```json
{
  "message": "La fecha debe tener formato dd-mm-yyyy"
}
```

```json
{
  "message": "La posición es obligatoria"
}
```

```json
{
  "message": "El parámetro name es obligatorio"
}
```

---

## Validaciones de lógica de negocio

Además de validar el formato de los datos, hay comprobaciones que dependen de la lógica de la aplicación.

Estas comprobaciones no son solo de formato, sino de consistencia.

### Ejemplos

- no se puede crear o modificar un jugador con un `id_team` que no exista
- no se puede eliminar un equipo si tiene jugadores asociados
- no se puede modificar o eliminar un elemento que no existe

### Ejemplo de error por equipo inexistente

```json
{
  "message": "El equipo no existe"
}
```

### Ejemplo de error al eliminar un equipo con jugadores asociados

```json
{
  "message": "No se puede eliminar el equipo porque tiene jugadores asociados"
}
```

---

## Respuestas de error más habituales

### `400 Bad Request`

Se usa cuando los datos enviados no son válidos.

Por ejemplo:

- faltan campos obligatorios
- el formato de la fecha es incorrecto
- la URL de imagen no es válida
- el id no tiene el formato esperado
- falta algún parámetro necesario

Ejemplo:

```json
{
  "message": "La imagen debe ser una URL válida"
}
```

---

### `404 Not Found`

Se usa cuando el recurso no existe.

Por ejemplo:

- equipo no encontrado
- jugador no encontrado

Ejemplo:

```json
{
  "message": "Equipo no encontrado"
}
```

---

### `500 Internal Server Error`

Se usa cuando ocurre un error inesperado en el servidor.

No es el caso habitual en una petición normal, pero puede aparecer si ocurre un fallo interno no controlado.

Ejemplo:

```json
{
  "message": "Error interno del servidor"
}
```

---

## Cómo responde la API cuando falla una validación

Cuando una validación falla, la API responde con un código de error y un mensaje sencillo en formato JSON.

Normalmente la estructura es así:

```json
{
  "message": "Texto del error"
}
```

La idea es que el frontend pueda leer fácilmente ese mensaje y mostrarlo al usuario.

---

## Qué pasa en el frontend cuando hay un error

Cuando el usuario usa la aplicación desde el navegador, esos errores se muestran mediante notificaciones visuales.

Según el caso:

- si el error ocurre en la misma página, se muestra directamente
- si la operación redirige a otra pantalla, el mensaje puede guardarse temporalmente para mostrarse después

Esto se hizo especialmente para que los mensajes de crear y modificar se vean correctamente al volver al listado.

---

## Resumen

La aplicación valida la información tanto en frontend como en backend.

El frontend ayuda a detectar errores antes de enviar formularios, y el backend asegura que la API siga controlando los datos de forma correcta.

Además, no solo se validan formatos, sino también reglas de funcionamiento de la propia aplicación, como la relación entre equipos y jugadores.