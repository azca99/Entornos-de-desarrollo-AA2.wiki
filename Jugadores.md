# Jugadores

En esta página se documentan las rutas de la API relacionadas con jugadores.

Cada jugador pertenece a un equipo, así que este recurso está ligado a la entidad de equipos mediante el campo `id_team`.

---

## Estructura de un jugador

Un jugador tiene esta estructura general:

```json
{
  "id": 1,
  "name": "Jugador 1",
  "birth_date": "10-05-2002",
  "position": "Delantero",
  "id_team": 1
}
```

### Campos

- `id`: identificador del jugador
- `name`: nombre del jugador
- `birth_date`: fecha de nacimiento en formato `dd-mm-yyyy`
- `position`: posición del jugador
- `id_team`: identificador del equipo al que pertenece

---

## GET /players

Devuelve el listado completo de jugadores.

### Ejemplo de petición

```text
GET /players
```

### Respuesta correcta

```json
[
  {
    "id": 1,
    "name": "Jugador 1",
    "birth_date": "10-05-2002",
    "position": "Delantero",
    "id_team": 1
  },
  {
    "id": 2,
    "name": "Jugador 2",
    "birth_date": "15-09-2001",
    "position": "Portero",
    "id_team": 2
  }
]
```

### Códigos de respuesta

- `200 OK`

---

## GET /players/:id

Devuelve un jugador concreto a partir de su id.

### Ejemplo de petición

```text
GET /players/1
```

### Respuesta correcta

```json
{
  "id": 1,
  "name": "Jugador 1",
  "birth_date": "10-05-2002",
  "position": "Delantero",
  "id_team": 1
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si el id no es válido
- `404 Not Found` si el jugador no existe

### Ejemplo de error

```json
{
  "message": "Jugador no encontrado"
}
```

---

## GET /players/search?name=...

Permite buscar jugadores por nombre.

### Ejemplo de petición

```text
GET /players/search?name=juan
```

### Respuesta correcta

```json
[
  {
    "id": 3,
    "name": "Juan Pérez",
    "birth_date": "21-04-2000",
    "position": "Centrocampista",
    "id_team": 1
  }
]
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si no se envía el parámetro `name`

### Ejemplo de error

```json
{
  "message": "El parámetro name es obligatorio"
}
```

---

## POST /players

Registra un nuevo jugador.

### Body esperado

```json
{
  "name": "Jugador 1",
  "birth_date": "10-05-2002",
  "position": "Delantero",
  "id_team": 1
}
```

### Notas

- `birth_date` debe enviarse con formato `dd-mm-yyyy`
- `id_team` debe corresponder a un equipo existente

### Respuesta correcta

```json
{
  "message": "Jugador registrado correctamente"
}
```

### Posibles respuestas

- `201 Created`
- `400 Bad Request` si falta algún dato o la validación falla
- `404 Not Found` si el equipo indicado no existe

### Ejemplo de error

```json
{
  "message": "El equipo no existe"
}
```

---

## PUT /players/:id

Modifica un jugador ya existente.

### Ejemplo de petición

```text
PUT /players/1
```

### Body esperado

```json
{
  "name": "Jugador actualizado",
  "birth_date": "10-05-2002",
  "position": "Centrocampista",
  "id_team": 1
}
```

### Respuesta correcta

```json
{
  "message": "Jugador modificado correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request`
- `404 Not Found`

### Ejemplo de error

```json
{
  "message": "Jugador no encontrado"
}
```

---

## DELETE /players/:id

Elimina un jugador.

### Ejemplo de petición

```text
DELETE /players/1
```

### Respuesta correcta

```json
{
  "message": "Jugador eliminado correctamente"
}
```

### Posibles respuestas

- `200 OK`
- `400 Bad Request` si el id no es válido
- `404 Not Found` si el jugador no existe

---

## Resumen rápido de rutas de jugadores

```text
GET    /players
GET    /players/:id
GET    /players/search?name=...
POST   /players
PUT    /players/:id
DELETE /players/:id
```

---

## Imagen recomendada para esta página

Aquí encaja bien una captura de la pantalla de jugadores donde se vea:

- el listado de jugadores
- el equipo asociado a cada jugador
- los botones de editar y eliminar

También puede quedar bien una captura del formulario de alta o modificación de jugador, para que se vea claramente el campo del equipo.