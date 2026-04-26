# Home

<img width="450" height="300" alt="logo_home" src="https://github.com/user-attachments/assets/eaef4a79-8eaf-47c9-91d7-737b56bd3bf7" />


1. [¿Qué es este proyecto?](#¿Qué-es-este-proyecto?)
2. [¿Para qué sirve?](#¿Para-qué-sirve)
3. [¿Qué problema intenta resolver?](#¿Qué-problema-intenta-resolver?)
4. [¿Cómo está organizada la aplicación?](#¿Cómo-está-organizada-la-aplicación?)
5. [¿Cómo funciona de forma general?](#¿Cómo-funciona-de-forma-general?)
6. [¿Qué partes se han añadido como ampliación?](#¿Qué-partes-se-han-añadido-como-ampliación?)
7. [Páginas de esta wiki](#Páginas-de-esta-wiki)

## ¿Qué es este proyecto?

<img width="311" height="658" alt="image" src="https://github.com/user-attachments/assets/d3045391-72b9-4eb5-9f67-b9b3cec73a32" />

Este proyecto es una aplicación web sencilla para gestionar equipos deportivos y jugadores.

Tiene dos partes:

- un backend, que expone una API REST
- un frontend, que permite usar esa API desde el navegador

La idea principal es poder trabajar con dos entidades relacionadas entre sí, haciendo operaciones CRUD completas sobre ambas.

## ¿Para qué sirve?

La aplicación sirve para:

- registrar equipos
- consultar equipos
- modificar equipos
- eliminar equipos
- registrar jugadores
- consultar jugadores
- modificar jugadores
- eliminar jugadores
- relacionar jugadores con un equipo concreto

Además de eso, se han añadido algunas mejoras para que la aplicación quede un poco más completa, como validaciones, mensajes visuales y trabajo con imágenes mediante URL.

## ¿Qué problema intenta resolver?

La aplicación parte de una situación bastante habitual: guardar información de varios elementos relacionados entre sí y poder gestionarlos desde una interfaz sencilla.

En este caso:

- un equipo tiene nombre, ciudad, deporte e imagen
- un jugador tiene nombre, fecha de nacimiento, posición y equipo

Esto obliga no solo a guardar datos, sino también a controlar ciertas reglas. Por ejemplo, no tiene sentido eliminar un equipo si todavía tiene jugadores asociados.

## ¿Cómo está organizada la aplicación?

La aplicación está separada en dos bloques.

### Backend

El backend está hecho con Node.js, Express, Knex y SQLite.

Su función es:

- exponer la API REST
- validar los datos
- acceder a la base de datos
- controlar relaciones y errores

### Frontend

El frontend está hecho con HTML, JavaScript, Bootstrap, Axios y Toastify.

Su función es:

- mostrar listados
- recoger datos de formularios
- enviar peticiones al backend
- mostrar mensajes de éxito o error

## ¿Cómo funciona de forma general?

El flujo normal es este:

1. el usuario abre una vista del frontend
2. el frontend hace peticiones HTTP a la API
3. el backend valida los datos
4. si todo es correcto, el backend accede a la base de datos
5. la respuesta vuelve al frontend
6. el frontend actualiza la interfaz y muestra un mensaje si hace falta

### Ejemplo sencillo

Un caso típico sería registrar un equipo:

- el usuario rellena nombre, ciudad, deporte y opcionalmente una URL de imagen
- el frontend comprueba primero si hay errores básicos
- después envía un `POST /teams`
- el backend vuelve a validar
- si todo está bien, guarda el equipo
- el frontend vuelve al listado y muestra el mensaje de confirmación

## ¿Qué partes se han añadido como ampliación?

Además del CRUD básico, en el proyecto se han añadido varias mejoras:

### Validación en backend con express-validator

Se ha incorporado validación usando `express-validator`, separando las reglas de validación del resto de la lógica del controlador.

Esto permite comprobar mejor:

- campos obligatorios
- ids válidos
- formato de fecha en jugadores
- URL válida en imágenes de equipos

### Mensajes visuales en operaciones importantes

Se han corregido los mensajes al crear, modificar y eliminar para que el usuario sí llegue a verlos bien.

En los casos en los que hay redirección, el mensaje se guarda temporalmente y se muestra al cargar la siguiente página.

### Trabajo con imágenes en la API

En vez de hacer subida real de archivos, se ha optado por una solución más sencilla: guardar una URL de imagen en el campo `image_url`.

Esto permite:

- asociar una imagen a cada equipo
- modificar la imagen al editar el equipo
- actualizar solo la imagen desde la API
- eliminar solo la imagen desde la API
- mostrar la imagen en el listado

## Páginas de esta wiki

- [Cómo funciona la app](Cómo-funciona-la-app)
- [Cómo funciona la API](Cómo-funciona-la-API)
- [Equipos](Equipos)
- [Jugadores](Jugadores)
- [Validaciones y errores](Validaciones-y-errores)
