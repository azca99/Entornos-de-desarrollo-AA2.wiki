# Equipos

En esta página se documentan las rutas de la API relacionadas con equipos.

Este recurso permite hacer un CRUD completo y además incluye operaciones específicas para trabajar con imágenes mediante URL.

---

## Estructura de un equipo

Un equipo tiene esta estructura general:

```json
{
  "id": 1,
  "name": "Real Zaragoza",
  "city": "Zaragoza",
  "sport": "Fútbol",
  "image_url": "https://ejemplo.com/escudo.png"
}
```

### Campos

- `id`: identificador del equipo
- `name`: nombre del equipo
- `city`: ciudad del equipo
- `sport`: deporte que practica
- `image_url`: URL de la imagen o escudo del equipo

---

## GET /teams

Devuelve el listado completo de equipos.

### Ejemplo de petición

```text
GET /teams
```

### Respuesta correcta

```json
[
  {
    "id": 1,
    "name": "Real Zaragoza",
    "city": "Zaragoza",
    "sport": "Fútbol",
    "image_url": "https://ejemplo.com/escudo.png"
  },
  {
    "id": 2,
    "name": "Casademont Zaragoza",
    "city": "Zaragoza",
    "sport": "Baloncesto",
    "image_url": ""
  }
]
```

### Códigos de respuesta

- `200 OK`

---

## GET /teams/:id

Devuelve un equipo concreto a partir de su id.

### Ejemplo de petición

```text
GET /teams/1
```

### Respuesta correcta

```json
{
  "id": 1,
  "name": "Real Zaragoza",
  "city": "Zaragoza",
  "sport": "Fútbol",
  "image_url": "https://ejemplo.com/escudo.png"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si el id no es válido
- `404 Not Found` si el equipo no existe

### Ejemplo de error

```json
{
  "message": "Equipo no encontrado"
}
```

---

## POST /teams

Registra un nuevo equipo.

### Body esperado

```json
{
  "name": "Real Zaragoza",
  "city": "Zaragoza",
  "sport": "Fútbol",
  "image_url": "https://ejemplo.com/escudo.png"
}
```

### Notas

- `image_url` es opcional
- si se envía, debe tener formato de URL válida

### Respuesta correcta

```json
{
  "message": "Equipo registrado correctamente"
}
```

### Posibles respuestas

- `201 Created`
- `400 Bad Request` si falta algún campo obligatorio o la validación falla

### Ejemplo de error

```json
{
  "message": "El nombre es obligatorio"
}
```

---

## PUT /teams/:id

Modifica un equipo ya existente.

### Ejemplo de petición

```text
PUT /teams/1
```

### Body esperado

```json
{
  "name": "Real Zaragoza",
  "city": "Zaragoza",
  "sport": "Fútbol",
  "image_url": "https://ejemplo.com/escudo-actualizado.png"
}
```

### Respuesta correcta

```json
{
  "message": "Equipo modificado correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request`
- `404 Not Found`

### Ejemplo de error

```json
{
  "message": "Equipo no encontrado"
}
```

---

## DELETE /teams/:id

Elimina un equipo.

### Ejemplo de petición

```text
DELETE /teams/1
```

### Respuesta correcta

```json
{
  "message": "Equipo eliminado correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si el equipo tiene jugadores asociados
- `404 Not Found` si el equipo no existe

### Ejemplo de error por relación con jugadores

```json
{
  "message": "No se puede eliminar el equipo porque tiene jugadores asociados"
}
```

---

## PUT /teams/:id/image

Actualiza solo la imagen de un equipo.

Esta ruta se añadió para tener una operación específica de API relacionada con imágenes.

### Ejemplo de petición

```text
PUT /teams/1/image
```

### Body esperado

```json
{
  "image_url": "https://ejemplo.com/nueva-imagen.png"
}
```

### Respuesta correcta

```json
{
  "message": "Imagen del equipo actualizada correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si la URL no es válida
- `404 Not Found` si el equipo no existe

### Ejemplo de error

```json
{
  "message": "La imagen debe ser una URL válida"
}
```

---

## DELETE /teams/:id/image

Elimina solo la imagen de un equipo.

En esta operación no se elimina el equipo completo, solo se borra el valor de `image_url`.

### Ejemplo de petición

```text
DELETE /teams/1/image
```

### Respuesta correcta

```json
{
  "message": "Imagen del equipo eliminada correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si el id no es válido
- `404 Not Found` si el equipo no existe

---

## Resumen rápido de rutas de equipos

```text
GET    /teams
GET    /teams/:id
POST   /teams
PUT    /teams/:id
DELETE /teams/:id
PUT    /teams/:id/image
DELETE /teams/:id/image
```

---

## Imagen recomendada para esta página

Aquí encaja bien una captura del listado principal de equipos donde se vea:

- la tabla
- la columna de imagen o escudo
- los botones de editar y eliminar

También puede encajar una captura del formulario de crear o modificar equipo con el campo `image_url`, para dejar claro cómo se trabaja la parte de imágenes desde el frontend.