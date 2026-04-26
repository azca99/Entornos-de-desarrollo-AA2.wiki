# Cómo funciona la aplicación

![Esquema general de funcionamiento](poner-aquí-un-esquema-simple-con-frontend-backend-base-de-datos)

1. Idea general
2. Partes de la aplicación
3. Flujo normal de trabajo
4. Cómo se gestionan los equipos
5. Cómo se gestionan los jugadores
6. Cómo se trabaja con imágenes
7. Cómo funcionan las validaciones
8. Cómo funcionan los mensajes visuales
9. Qué decisiones se han tomado y por qué

## Idea general

La aplicación está pensada para gestionar dos tipos de datos que están relacionados entre sí:

- equipos
- jugadores

Cada equipo tiene su propia información, y cada jugador pertenece a un equipo. A partir de esa idea se construye toda la aplicación.

El proyecto se divide en dos partes bastante claras:

- una parte de frontend, que es lo que ve y usa el usuario
- una parte de backend, que se encarga de la API y de la base de datos

La comunicación entre ambas partes se hace por peticiones HTTP.

## Partes de la aplicación

### Frontend

El frontend está hecho con HTML, JavaScript y Bootstrap.

Su función principal es:

- mostrar la información
- recoger datos desde formularios
- enviar peticiones al backend
- actualizar la vista cuando cambian los datos
- mostrar mensajes de éxito o error

También usa Axios para hacer las peticiones y Toastify para los mensajes visuales.

### Backend

El backend está hecho con Node.js, Express, Knex y SQLite.

Su función es:

- definir los endpoints de la API
- recibir peticiones
- validar los datos
- consultar o modificar la base de datos
- devolver respuestas al frontend

### Base de datos

La base de datos guarda la información de equipos y jugadores.

La relación principal es que un jugador está asociado a un equipo mediante su identificador.

## Flujo normal de trabajo

De forma general, la aplicación funciona así:

1. el usuario entra en una pantalla del frontend
2. el frontend muestra un formulario o un listado
3. si hace falta cargar datos, el frontend hace una petición al backend
4. el backend recibe esa petición y comprueba si los datos son válidos
5. si todo es correcto, consulta o modifica la base de datos
6. el backend devuelve una respuesta en formato JSON
7. el frontend usa esa respuesta para actualizar la pantalla o mostrar un mensaje

## Ejemplo sencillo: cargar el listado de equipos

Cuando se abre la pantalla principal de equipos, el frontend hace una petición 'GET /teams'.

El backend responde con todos los equipos guardados en la base de datos.

Después, el frontend recorre esa lista y construye la tabla mostrando:

- nombre
- ciudad
- deporte
- imagen
- acciones disponibles

## Ejemplo sencillo: registrar un equipo

Cuando el usuario va a la pantalla de nuevo equipo, rellena un formulario con estos campos:

- nombre
- ciudad
- deporte
- URL de imagen opcional

Antes de enviar nada, el frontend hace algunas comprobaciones básicas, por ejemplo si faltan campos o si la URL de la imagen no parece válida.

Si todo está bien, se envía una petición 'POST /teams' al backend.

El backend vuelve a validar los datos. Si son correctos, guarda el equipo en la base de datos y responde con un mensaje de confirmación.

Después de eso, el frontend vuelve al listado y muestra una notificación de éxito.

## Cómo se gestionan los equipos

Los equipos tienen un CRUD completo.

### Crear

Se registra un equipo nuevo con sus datos básicos y, si se quiere, una imagen usando una URL.

### Leer

Se pueden consultar todos los equipos o uno concreto por su id.

### Modificar

Se puede editar la información de un equipo ya existente.

### Eliminar

Se puede borrar un equipo, pero con una restricción importante: si tiene jugadores asociados, no se puede eliminar directamente.

Esto se hace para mantener la coherencia de los datos.

## Cómo se gestionan los jugadores

Los jugadores también tienen su propio CRUD.

Cada jugador guarda:

- nombre
- fecha de nacimiento
- posición
- equipo al que pertenece

Al crear o modificar un jugador, uno de los puntos importantes es comprobar que el equipo indicado existe realmente.

De esta forma no se guardan jugadores asociados a equipos inexistentes.

También existe una búsqueda por nombre para localizar jugadores más fácilmente.

## Cómo se trabaja con imágenes

Para el trabajo con imágenes se ha elegido una solución sencilla: guardar una URL externa en el campo `image_url`.

No se ha implementado subida real de archivos al servidor.

Esta decisión se tomó porque:

- simplifica bastante la aplicación
- reduce cambios en backend y frontend
- permite cumplir la funcionalidad de trabajar con imágenes sin añadir demasiada complejidad

Con este enfoque se puede:

- guardar una imagen al crear un equipo
- modificar la imagen al editar un equipo
- actualizar solo la imagen con un endpoint específico
- eliminar solo la imagen con otro endpoint específico
- mostrar la imagen directamente en el listado principal

## Cómo funcionan las validaciones

Las validaciones se hacen en dos niveles.

### Validación en frontend

Antes de enviar el formulario, se comprueban algunas cosas básicas para mejorar la experiencia del usuario.

Por ejemplo:

- si algún campo obligatorio está vacío
- si la URL de la imagen es válida
- si falta algún dato importante

Esto evita enviar peticiones incorrectas cuando el error se puede detectar antes.

### Validación en backend

Además de lo anterior, el backend vuelve a validar los datos usando 'express-validator'.

Esto se hace para que la API siga siendo segura aunque alguien no use el frontend y mande peticiones directamente.

En el backend se comprueban cosas como:

- campos obligatorios
- ids válidos
- formato de fecha en jugadores
- validez de la URL en imágenes
- presencia de parámetros necesarios

## Cómo funcionan los mensajes visuales

La aplicación muestra mensajes visuales de éxito o error usando Toastify.

Hay dos situaciones distintas.

### Operaciones en la misma pantalla

Por ejemplo, al eliminar un elemento desde un listado, el mensaje se puede mostrar directamente en esa misma página.

### Operaciones con redirección

En operaciones como crear o modificar, después de guardar se vuelve al listado. En esos casos, si el mensaje se mostrase antes de redirigir, apenas se vería.

Para resolver eso, el mensaje se guarda temporalmente y se muestra cuando se carga la página de destino.

Ese cambio fue importante para que el usuario sí llegue a ver correctamente la confirmación.

## Qué decisiones se han tomado y por qué

Durante el desarrollo se han tomado algunas decisiones para mantener la aplicación sencilla y funcional.

### Separar frontend y backend

Esto permite trabajar de forma más clara:

- el frontend se ocupa de la interfaz
- el backend se ocupa de la lógica y los datos

### Usar SQLite

Se eligió porque es ligera, fácil de usar en un proyecto pequeño y suficiente para este tipo de práctica.

### Usar express-validator

Se añadió para mejorar la validación en backend y cumplir el requisito de validar correctamente antes de guardar datos.

### Usar URL para imágenes en lugar de subida de archivos

Se eligió porque era una solución mucho más sencilla y segura para esta aplicación, evitando añadir demasiada complejidad.

### Mantener una estructura simple

En general se ha intentado no complicar la aplicación más de lo necesario, pero sí dejar separadas las partes principales:

- rutas
- controladores
- servicios
- validaciones
- utilidades de frontend


<img width="1774" height="887" alt="wiki_flujo_basic" src="https://github.com/user-attachments/assets/192faa7c-a19b-4d13-8f95-0956edc1b518" />
