# Scena

**Menos tiempo buscando. Más historias que compartir.**

> Estado del proyecto: en fase de planificación.

## 1. Descripción del proyecto

Scena es una aplicación web full-stack mobile-first de descubrimiento, recomendación y seguimiento de películas y series.

Su objetivo es ayudar a los usuarios a encontrar contenido audiovisual adaptado a sus gustos, tanto de forma individual como en pareja.

La aplicación combinará APIs externas, un algoritmo de recomendación propio e inteligencia artificial para analizar las preferencias, el historial y las valoraciones de cada usuario y ofrecer recomendaciones personalizadas.

## 2. Problema que resuelve

- La dificultad para decidir qué película o serie ver.
- Las diferencias de gustos entre dos personas que quieren ver contenido juntas.
- La dificultad para recordar qué películas se han visto o por qué episodio va una serie.
- La dispersión de información entre diferentes plataformas de streaming.
- La dificultad para descubrir contenido adaptado a los gustos personales.

## 3. Público objetivo

Scena está dirigido al público general, independientemente de su edad o conocimientos tecnológicos.

- Aficionados al cine y las series.
- Parejas con gustos audiovisuales diferentes.
- Familias y grupos de amigos.
- Usuarios de diferentes plataformas de streaming.
- Personas que quieren descubrir contenido nuevo.

No será necesario disponer de una cuenta en otros servicios para utilizar la aplicación.

## 4. Funcionalidades principales

### Scena Personal

Espacio individual en el que cada usuario podrá gestionar sus preferencias y recibir recomendaciones personalizadas.

- Cuestionario inicial de preferencias audiovisuales.
- Perfil de gustos independiente para películas y series.
- Selección de géneros, actores y directores favoritos.
- Recomendaciones basadas en preferencias, valoraciones e historial.
- Filtros por duración, plataforma y estado de ánimo.
- Exclusión opcional del contenido ya visto.
- Gestión de plataformas de streaming contratadas.

### Scena Together

Espacio compartido entre dos usuarios que permitirá encontrar películas y series compatibles con los gustos de ambos.

- Vinculación de dos cuentas mediante una invitación.
- Conservación de los gustos e historiales individuales.
- Análisis de compatibilidad audiovisual.
- Identificación de preferencias compartidas.
- Recomendaciones con puntuaciones de afinidad individuales y conjuntas.
- Listas de contenido compartidas.
- Seguimiento de películas y series vistas en pareja.
- Exclusión de contenido que alguno de los usuarios ya haya visto.

Las recomendaciones se clasificarán en diferentes categorías:

| Categoría | Descripción |
| --- | --- |
| Match perfecto | Contenido con una alta afinidad para ambos usuarios. |
| Más para ti | Contenido que encaja especialmente con tus gustos. |
| Más para tu pareja | Contenido que encaja especialmente con los gustos de tu pareja. |
| Punto intermedio | Contenido que combina preferencias de ambos usuarios. |
| Algo diferente | Recomendaciones fuera de los gustos habituales. |
| Volver a disfrutar | Contenido que podría merecer la pena volver a ver. |

### Scena Explore

Apartado destinado al descubrimiento de películas y series.

- Catálogo audiovisual mediante APIs externas.
- Buscador de películas, series, actores y directores.
- Contenido popular y tendencias.
- Próximos estrenos.
- Filtros avanzados.
- Fichas detalladas de películas y series.
- Sinopsis, reparto, imágenes y tráilers.
- Información sobre disponibilidad en plataformas de streaming.

### Scena Library

Biblioteca audiovisual personal y compartida.

- Películas vistas.
- Series vistas.
- Favoritos.
- Listas de contenido pendiente.
- Valoraciones personales.
- Historial de visualización.
- Listas personalizadas.
- Listas compartidas en pareja.

### Scena Tracker

Sistema de seguimiento de series y episodios.

- Seguimiento de temporadas.
- Registro de episodios vistos.
- Porcentaje de progreso.
- Tiempo restante para completar una serie.
- Calendario de próximos episodios.
- Avisos de nuevas temporadas.
- Progreso personal y compartido.

Las series podrán clasificarse según su estado:

- Pendiente.
- En progreso.
- Completada.
- Pausada.
- Abandonada.

### Scena AI

Sistema de inteligencia artificial destinado a complementar el algoritmo de recomendación.

- Análisis de preferencias audiovisuales.
- Interpretación del historial de visualización.
- Identificación de patrones de consumo.
- Explicación de recomendaciones.
- Análisis de compatibilidad entre usuarios.
- Recomendaciones según el estado de ánimo.
- Búsqueda mediante lenguaje natural.

Ejemplo de búsqueda:

> Quiero una serie de investigación policial con algo de romance, personajes interesantes y varias temporadas.

Ejemplo de recomendación compartida:

> Esta serie puede gustaros a ambos porque combina investigación criminal, misterio y comedia, tres elementos presentes en vuestras preferencias.

El algoritmo de recomendación será desarrollado en JavaScript y funcionará independientemente de la inteligencia artificial.

La IA complementará los resultados y proporcionará explicaciones, pero no sustituirá la lógica de negocio de la aplicación.

Las puntuaciones de afinidad serán estimaciones calculadas a partir de las preferencias del usuario.

### Scena DNA

Sistema de análisis del perfil audiovisual de cada usuario.

- Géneros favoritos.
- Temáticas habituales.
- Actores y directores preferidos.
- Preferencias narrativas.
- Hábitos de visualización.
- Comparación entre gustos de películas y series.
- Representación gráfica de preferencias.
- Comparación del perfil audiovisual con otros usuarios.
- Generación de un arquetipo audiovisual personalizado.

### Scena Connect

Apartado destinado a la integración con servicios externos.

#### Letterboxd

- Importación del historial de películas.
- Importación de valoraciones.
- Importación de listas pendientes.
- Detección de películas ya vistas.
- Enriquecimiento de datos mediante TMDB.

La importación se realizará inicialmente mediante archivos CSV o ZIP exportados por el usuario, respetando las condiciones de uso del servicio.

No se presupone acceso a la API restringida de Letterboxd.

#### Trakt

- Posible vinculación de cuentas mediante autenticación autorizada.
- Importación del historial de películas y series.
- Sincronización de temporadas y episodios.
- Importación de valoraciones y listas.

## 5. Funcionalidades futuras

### Scena Night

Creación de sesiones compartidas para decidir qué ver en pareja, con amigos o en familia.

Cada participante podrá indicar:

- Tiempo disponible.
- Géneros preferidos.
- Estado de ánimo.
- Plataformas disponibles.
- Contenido que no desea ver.

La aplicación analizará las preferencias y ofrecerá recomendaciones compatibles con el grupo.

### Scena Swipe

Sistema de selección de películas y series mediante tarjetas.

- Deslizar hacia la derecha para indicar interés.
- Deslizar hacia la izquierda para descartar contenido.
- Comparación de elecciones entre usuarios.
- Detección de coincidencias en tiempo real.

### Scena Wrapped

Resumen audiovisual mensual o anual.

- Películas vistas.
- Series completadas.
- Episodios vistos.
- Horas de visualización.
- Géneros favoritos.
- Actores y directores más vistos.
- Contenido mejor valorado.
- Estadísticas compartidas en pareja.
- Generación de imágenes para compartir en redes sociales.

### Scena Platforms

Gestión de plataformas de streaming.

- Registro de suscripciones.
- Coste mensual introducido por el usuario.
- Estadísticas de utilización.
- Cálculo del coste por hora de visualización registrada.
- Recomendaciones basadas en las plataformas contratadas.

### Otras funcionalidades

- Ruleta de películas y series.
- Modo antiespóiler.
- Calendario de estrenos.
- Planificación de maratones.
- Orden de visualización de sagas.
- Comparador de películas y series.
- Perfiles familiares.
- Diario audiovisual.
- Sistema de amigos.
- Retos cinematográficos.
- Notificaciones personalizadas.
- Sistema de turnos para elegir contenido en pareja.
- Instalación como aplicación mediante PWA.

## 6. Tecnologías previstas

Las tecnologías podrán modificarse durante el desarrollo según las necesidades del proyecto.

### Frontend

- HTML5.
- CSS3.
- JavaScript ES6+.
- Vite.
- Fetch API.
- LocalStorage.

### Backend

- Node.js.
- Express.
- API REST.
- Autenticación y gestión de sesiones.
- Middleware.
- Validación de datos.
- Gestión de errores.

### Base de datos

- MySQL.
- SQL.
- Modelo relacional.

### Diseño

- Figma.
- Wireframes.
- Mockups.
- Prototipos interactivos.
- Design System.
- Tokens de diseño.
- Diseño responsive.
- Accesibilidad.

### Despliegue

- Docker.
- Docker Compose.
- Nginx.
- HTTPS.
- GitHub Actions.
- CI/CD.
- Variables de entorno.

### Control de versiones

- Git.
- GitHub.
- GitHub Issues.
- GitHub Projects.
- Conventional Commits.

## 7. APIs externas

| API | Finalidad |
| --- | --- |
| [TMDB](https://developer.themoviedb.org/docs) | Catálogo de películas y series, imágenes, reparto y plataformas de streaming. |
| [TVMaze](https://www.tvmaze.com/api) | Información complementaria de temporadas, episodios y estrenos. |
| [Trakt](https://trakt.docs.apiary.io/) | Posible integración y sincronización del historial audiovisual. |
| [Gemini](https://ai.google.dev/) | Posible integración de inteligencia artificial. |
| [Letterboxd](https://letterboxd.com/) | Importación de datos mediante archivos exportados por el usuario. |

TMDB será la fuente principal de información audiovisual.

La utilización de cada servicio estará condicionada a sus requisitos de acceso, cuotas y condiciones de uso.

Las claves privadas de las APIs se gestionarán desde el backend mediante variables de entorno.

## 8. Arquitectura general

```mermaid
flowchart TD
    A[Usuario] --> B[Frontend]
    B -->|HTTP / JSON| C[Backend - API REST]

    C --> D[(Base de datos MySQL)]
    C --> E[TMDB API]
    C --> F[TVMaze API]
    C --> G[Integraciones externas]
    C --> H[Algoritmo de recomendación]

    H --> I[API de inteligencia artificial]

    I --> H
    H --> C
    C --> B
```

### Frontend

Se encargará de:

- Mostrar la interfaz de usuario.
- Gestionar las interacciones.
- Validar formularios.
- Consumir la API REST.
- Representar los datos.
- Gestionar los estados de la aplicación.

### Backend

Se encargará de:

- Gestionar usuarios y autenticación.
- Validar peticiones.
- Controlar permisos.
- Consultar y modificar la base de datos.
- Consumir APIs externas.
- Ejecutar el algoritmo de recomendación.
- Gestionar la inteligencia artificial.
- Proteger las claves privadas.
- Gestionar errores.

## 9. Diseño y experiencia de usuario

Scena seguirá una filosofía de diseño mobile-first, priorizando la experiencia en dispositivos móviles.

La interfaz tendrá una identidad visual propia inspirada en el mundo audiovisual.

### Principios de diseño

- Simplicidad.
- Accesibilidad.
- Consistencia visual.
- Facilidad de uso.
- Diseño intuitivo.
- Reutilización de componentes.
- Adaptabilidad.
- Retroalimentación visual.

### Elementos de diseño

- Modo claro y oscuro.
- Navegación inferior.
- Tarjetas cinematográficas.
- Sistema de iconografía.
- Microinteracciones.
- Animaciones.
- Skeleton loaders.
- Estados de error y carga.
- Gráficas de estadísticas.
- Componentes reutilizables.

Se realizarán pruebas de usabilidad con personas de diferentes edades y niveles de conocimientos tecnológicos.

## 10. Roadmap

### Fase 0 - Planificación

- [ ] Crear el repositorio.
- [ ] Documentar la idea del proyecto.
- [ ] Definir requisitos funcionales.
- [ ] Definir requisitos no funcionales.
- [ ] Crear historias de usuario.
- [ ] Organizar el backlog.
- [ ] Configurar GitHub Projects.

### Fase 1 - Investigación UX

- [ ] Analizar aplicaciones similares.
- [ ] Definir el público objetivo.
- [ ] Crear perfiles de usuario.
- [ ] Identificar necesidades.
- [ ] Definir la arquitectura de información.
- [ ] Crear flujos de navegación.

### Fase 2 - Diseño UI

- [ ] Diseñar la identidad visual.
- [ ] Crear el logotipo.
- [ ] Definir la paleta de colores.
- [ ] Seleccionar tipografías.
- [ ] Crear tokens de diseño.
- [ ] Diseñar componentes.
- [ ] Crear wireframes.
- [ ] Crear mockups.
- [ ] Diseñar el prototipo interactivo.
- [ ] Realizar pruebas de accesibilidad y usabilidad.

### Fase 3 - Fundamentos de backend

- [ ] Aprender los fundamentos de Node.js.
- [ ] Comprender el funcionamiento de HTTP.
- [ ] Crear un servidor con Express.
- [ ] Implementar las primeras rutas.
- [ ] Comprender los métodos HTTP.
- [ ] Crear una API REST básica.
- [ ] Gestionar peticiones y respuestas.
- [ ] Implementar la gestión de errores.

### Fase 4 - Desarrollo frontend

- [ ] Configurar el entorno de desarrollo.
- [ ] Crear la estructura inicial.
- [ ] Implementar el sistema de diseño.
- [ ] Maquetar las pantallas.
- [ ] Implementar componentes reutilizables.
- [ ] Implementar la navegación.
- [ ] Gestionar eventos.
- [ ] Validar formularios.
- [ ] Conectar el frontend con el backend.

### Fase 5 - Base de datos

- [ ] Diseñar el modelo entidad-relación.
- [ ] Definir las tablas.
- [ ] Establecer relaciones.
- [ ] Crear la base de datos MySQL.
- [ ] Conectar el backend con la base de datos.
- [ ] Implementar operaciones CRUD.
- [ ] Implementar consultas parametrizadas.

### Fase 6 - Autenticación

- [ ] Registro de usuarios.
- [ ] Inicio de sesión.
- [ ] Hash seguro de contraseñas.
- [ ] Gestión de sesiones.
- [ ] Cierre de sesión.
- [ ] Protección de rutas.
- [ ] Gestión de permisos.
- [ ] Edición del perfil.

### Fase 7 - Integración de APIs

- [ ] Configurar TMDB.
- [ ] Obtener películas.
- [ ] Obtener series.
- [ ] Implementar el buscador.
- [ ] Implementar filtros.
- [ ] Obtener fichas detalladas.
- [ ] Consultar plataformas disponibles.
- [ ] Gestionar errores y límites de peticiones.

### Fase 8 - Sistema de recomendaciones

- [ ] Crear el cuestionario de preferencias.
- [ ] Almacenar gustos audiovisuales.
- [ ] Desarrollar el algoritmo de afinidad.
- [ ] Implementar Scena Personal.
- [ ] Implementar la vinculación de parejas.
- [ ] Implementar Scena Together.
- [ ] Calcular puntuaciones individuales.
- [ ] Calcular puntuaciones conjuntas.
- [ ] Gestionar favoritos e historial.

### Fase 9 - Inteligencia artificial

- [ ] Investigar APIs de inteligencia artificial.
- [ ] Seleccionar el proveedor.
- [ ] Integrar la API desde el backend.
- [ ] Analizar preferencias.
- [ ] Generar explicaciones personalizadas.
- [ ] Gestionar errores y cuotas.
- [ ] Implementar alternativas sin inteligencia artificial.

### Fase 10 - Pruebas y despliegue

- [ ] Realizar pruebas funcionales.
- [ ] Realizar pruebas del backend.
- [ ] Revisar la seguridad.
- [ ] Revisar la accesibilidad.
- [ ] Optimizar el rendimiento.
- [ ] Crear los Dockerfiles.
- [ ] Configurar Docker Compose.
- [ ] Configurar Nginx.
- [ ] Configurar HTTPS.
- [ ] Configurar GitHub Actions.
- [ ] Desplegar la aplicación.
- [ ] Documentar el proceso.

### Fase 11 - Ampliaciones

- [ ] Scena Tracker.
- [ ] Scena Connect.
- [ ] Scena DNA.
- [ ] Scena Night.
- [ ] Scena Swipe.
- [ ] Scena Platforms.
- [ ] Scena Wrapped.
- [ ] PWA.
- [ ] Notificaciones.
- [ ] Funcionalidades sociales.

El objetivo inicial es disponer de un MVP funcional en enero de 2027. Las funcionalidades avanzadas se desarrollarán progresivamente durante el resto del curso.

## 11. Objetivos académicos

Scena nace como un proyecto personal de aprendizaje de segundo de Desarrollo de Aplicaciones Web.

### Desarrollo Web en Entorno Cliente

- JavaScript.
- Manipulación del DOM.
- Gestión de eventos.
- Programación asíncrona.
- Promesas.
- Fetch API.
- Consumo de APIs REST.
- Validación de formularios.
- Persistencia de datos.
- Algoritmos.
- Programación modular.
- Gestión de errores.

### Diseño de Interfaces Web

- Investigación UX.
- Diseño UI.
- Figma.
- Wireframes.
- Mockups.
- Design System.
- Tokens de diseño.
- Componentes reutilizables.
- Diseño mobile-first.
- Diseño responsive.
- Accesibilidad.
- Usabilidad.

### Despliegue de Aplicaciones Web

- Docker.
- Docker Compose.
- Nginx.
- Configuración de servidores.
- HTTPS.
- Git y GitHub.
- Integración continua.
- Despliegue continuo.
- Variables de entorno.
- Documentación técnica.

### Desarrollo Web en Entorno Servidor

- Fundamentos de backend.
- Arquitectura cliente-servidor.
- Protocolo HTTP.
- Node.js.
- Express.
- API REST.
- Rutas y controladores.
- Modelos y servicios.
- Middleware.
- Bases de datos.
- Autenticación.
- Gestión de sesiones.
- Seguridad.
- Lógica de negocio.

## 12. Metodología de desarrollo

El proyecto se desarrollará de manera incremental, dividiendo las funcionalidades en tareas pequeñas y organizadas.

Cada funcionalidad seguirá el siguiente proceso:

1. Definición del problema.
2. Investigación.
3. Diseño de la solución.
4. Implementación.
5. Pruebas.
6. Corrección de errores.
7. Documentación.
8. Commit.

El objetivo principal es comprender cada tecnología y cada decisión tomada durante el desarrollo.

La inteligencia artificial se utilizará como herramienta de apoyo, orientación y aprendizaje, no como sustituto del desarrollo propio.

## 13. Documentación

La documentación técnica se ampliará conforme avance el proyecto.

Incluirá:

- Requisitos funcionales y no funcionales.
- Historias de usuario.
- Arquitectura del proyecto.
- Sistema de diseño.
- Modelo de datos.
- Documentación de la API REST.
- Instrucciones de instalación.
- Configuración del entorno.
- Pruebas.
- Procedimiento de despliegue.
- Registro de cambios.

Actualmente no existe una versión funcional ni instrucciones de instalación verificadas.

## 14. Autoría

**África Galindo**

Estudiante de segundo de Desarrollo de Aplicaciones Web.

[GitHub - afriiProgramacion](https://github.com/afriiProgramacion)

---

**Scena — Every story connects us.**

Proyecto personal y educativo en desarrollo.
