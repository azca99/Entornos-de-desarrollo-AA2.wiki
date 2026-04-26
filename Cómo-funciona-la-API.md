# API

En esta página se resume la especificación general de la API desarrollada como backend del proyecto.

La API sigue una estructura REST sencilla y está pensada para gestionar dos recursos principales:

- equipos
- jugadores

Además, incluye operaciones específicas para trabajar con imágenes de equipos mediante una URL.

---

## URL base

```text
http://localhost:3000
```

Todas las rutas de esta wiki parten de esa dirección.

---

## Formato general

La API trabaja con datos en formato JSON.

### Envío de datos

En las peticiones `POST` y `PUT` se envían cuerpos JSON.

Ejemplo:

```json
{
  "name": "Real Zaragoza",
  "city": "Zaragoza",
  "sport": "Fútbol",
  "image_url": "https://ejemplo.com/escudo.png"
}
```

### Respuestas correctas

Cuando una operación sale bien, la API devuelve:

- datos en JSON, si es una consulta
- o un mensaje simple, si es una operación de creación, modificación o borrado

Ejemplo:

```json
{
  "message": "Equipo registrado correctamente"
}
```

---

## Recursos principales

La API está organizada en torno a dos recursos:

### Teams

Rutas relacionadas con equipos:

- `GET /teams`
- `GET /teams/:id`
- `POST /teams`
- `PUT /teams/:id`
- `DELETE /teams/:id`
- `PUT /teams/:id/image`
- `DELETE /teams/:id/image`

### Players

Rutas relacionadas con jugadores:

- `GET /players`
- `GET /players/:id`
- `GET /players/search?name=...`
- `POST /players`
- `PUT /players/:id`
- `DELETE /players/:id`

---

## Operaciones disponibles

### Lectura

Permite consultar:

- todos los equipos
- un equipo concreto
- todos los jugadores
- un jugador concreto
- búsqueda de jugadores por nombre

### Escritura

Permite:

- crear equipos
- modificar equipos
- eliminar equipos
- crear jugadores
- modificar jugadores
- eliminar jugadores

### Operaciones específicas

Además del CRUD normal, la API incluye operaciones específicas para imágenes en equipos:

- actualizar solo la imagen de un equipo
- eliminar solo la imagen de un equipo

---

## Códigos de respuesta habituales

### `200 OK`

Se usa cuando la operación se ha realizado correctamente.

Ejemplos:
- obtener un listado
- obtener un elemento
- modificar correctamente
- eliminar correctamente

### `201 Created`

Se usa cuando se crea un nuevo recurso.

Ejemplo:
- registrar un equipo
- registrar un jugador

### `400 Bad Request`

Se usa cuando los datos enviados no son válidos.

Ejemplos:
- falta un campo obligatorio
- el id no es válido
- la URL de imagen no es correcta
- la fecha de jugador no tiene el formato esperado

### `404 Not Found`

Se usa cuando el recurso no existe.

Ejemplos:
- equipo no encontrado
- jugador no encontrado

### `500 Internal Server Error`

Se usa cuando ocurre un error inesperado en el servidor.

---

## Validación de datos

La API valida la información antes de guardarla.

Para ello se utiliza `express-validator`.

Se comprueban, entre otras cosas:

- campos obligatorios
- ids válidos
- formato de fecha
- URL válida en imágenes
- existencia de parámetros requeridos

Esto permite que el backend responda de forma controlada cuando los datos no son correctos.

---

## Relación entre recursos

Existe una relación entre equipos y jugadores.

Cada jugador pertenece a un equipo mediante el campo `id_team`.

Esto afecta al funcionamiento de la API, porque no se puede eliminar un equipo si tiene jugadores asociados.

En ese caso, la API devuelve un error indicando el motivo.

---

## Estructura de la documentación

La especificación detallada de cada recurso está separada en páginas distintas para que sea más fácil de consultar.

- página **Equipos**: documentación específica de las rutas de equipos
- página **Jugadores**: documentación específica de las rutas de jugadores
- página **Validaciones y errores**: reglas de validación y respuestas de error más habituales

---

## Resumen

La API del proyecto permite gestionar de forma completa equipos y jugadores, aplicando validaciones y manteniendo la relación entre ambas entidades.

Además, se ha añadido una funcionalidad específica para trabajar con imágenes de equipos mediante URL.