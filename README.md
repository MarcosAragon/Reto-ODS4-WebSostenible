# Reto-ODS4-WebSostenible

# Proyecto Web: ClikeRadar - ODS 4
Este proyecto es una propuesta tecnológica para mejorar la calidad educativa
(ODS 4) desde la perspectiva del Desarrollo de Aplicaciones Web (DAW).

## 2. Arquitectura de la Solución Web
*(Alumno B)*

### Funcionalidades Principales

Nuestra plataforma web permitirá:

> **Valoración de los docentes:** 
> Esta funcionalidad permite que los alumnos que hayan recibido clase por parte de un profesor podrán redactar valoraciones y poner una puntuación según el sistema de 5 estrellas usado comúnmente en otras aplicaciones.

> **Quejas anónimas:**
> Esta funcionalidad implementa un sistema de quejas(en principio, anónimas, para evitar que los profesores pueda tomar medidas con el alumno). Para facilitar las consecuencias contra profesores que tengan malas prácticas.

>**Peticiones/averías de los centros:**
> Esta funcionalidad se usará para que los alumnos de los distintos centros docentes públicos puedan reportar averías o sugerencias sobre el centro. Asi los centros se mantendran mejor y tendran un mejor aspecto.

### Entidades de Datos Básicas

Para que esta web funcione necesitaremos guardar la siguiente información:

- `Usuarios`
  Guarda la información de alumnos, profesores y administradores (email, contraseña y rol).

- `Reportes`
  Guarda las quejas o incidencias enviadas por los alumnos (tipo de problema, fecha, descripción).

- `Clases`
  Guarda las asignaturas o clases donde ocurren los reportes.