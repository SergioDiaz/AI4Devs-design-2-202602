# LTI - User Stories y Backlog inicial

Autor: SG  
Asistente utilizado: ChatGPT / Codex  
Fecha: 2026-04-27

## Contexto del producto

LTI es una plataforma de aprendizaje orientada a gestionar cursos, estudiantes, instructores, contenidos, evaluaciones y seguimiento de progreso. Para este ejercicio se parte de un PRD basico con las siguientes capacidades principales:

- Registro y autenticacion de usuarios.
- Gestion de perfiles por rol: estudiante, instructor y administrador.
- Catalogo de cursos.
- Inscripcion de estudiantes en cursos.
- Publicacion de contenidos por curso.
- Evaluaciones, entregas y calificaciones.
- Seguimiento del progreso del estudiante.
- Notificaciones basicas sobre actividad relevante.

## Plantilla comun de User Story

Cada historia usa la siguiente estructura:

- ID
- Titulo
- Como
- Quiero
- Para
- Prioridad
- Valor de negocio
- Criterios de aceptacion
- Reglas de negocio
- Dependencias
- Datos principales
- Notas tecnicas
- Estimacion

La estimacion de historias se hizo con Fibonacci en puntos de historia.

## User Stories

### US-01 - Registro y autenticacion de usuarios

**Como** usuario nuevo o existente,  
**quiero** registrarme e iniciar sesion de forma segura,  
**para** acceder a las funcionalidades de LTI segun mi rol.

Prioridad: Must Have  
Valor de negocio: Permite el acceso controlado a la plataforma y habilita el resto de funcionalidades.  
Estimacion: 8 puntos

**Criterios de aceptacion**

- Dado un usuario nuevo, cuando introduce nombre, email y contrasena validos, entonces el sistema crea su cuenta.
- Dado un email ya registrado, cuando se intenta crear una cuenta con el mismo email, entonces el sistema muestra un error claro.
- Dado un usuario registrado, cuando introduce credenciales correctas, entonces accede a la plataforma.
- Dado un usuario registrado, cuando introduce credenciales incorrectas, entonces el sistema deniega el acceso.
- Dado un usuario autenticado, cuando accede a una funcionalidad, entonces el sistema valida su rol antes de permitir la accion.

**Reglas de negocio**

- El email debe ser unico.
- Las contrasenas deben almacenarse cifradas, nunca en texto plano.
- Todo usuario debe tener un rol asignado.

**Dependencias**

- Modelo de usuario.
- Servicio de autenticacion.
- Politicas de roles y permisos.

**Datos principales**

- User: id, name, email, password_hash, role, status, created_at.

**Notas tecnicas**

- Usar sesiones o tokens JWT segun la arquitectura elegida.
- Separar validaciones de entrada, autenticacion y autorizacion.

### US-02 - Catalogo de cursos

**Como** estudiante,  
**quiero** consultar un catalogo de cursos disponibles,  
**para** elegir el curso que quiero realizar.

Prioridad: Must Have  
Valor de negocio: Hace visible la oferta academica y conecta a los estudiantes con los cursos.  
Estimacion: 5 puntos

**Criterios de aceptacion**

- Dado un estudiante autenticado, cuando accede al catalogo, entonces ve la lista de cursos publicados.
- Dado un curso publicado, cuando se muestra en el catalogo, entonces incluye titulo, descripcion, instructor, duracion estimada y estado de inscripcion.
- Dado un catalogo con muchos cursos, cuando el estudiante busca por texto, entonces se muestran cursos coincidentes.
- Dado un curso no publicado, cuando el estudiante consulta el catalogo, entonces el curso no aparece.

**Reglas de negocio**

- Solo se muestran cursos con estado published.
- Un curso debe tener instructor asignado para poder publicarse.

**Dependencias**

- Modelo de curso.
- Usuario instructor.

**Datos principales**

- Course: id, title, description, instructor_id, status, estimated_duration, created_at.

**Notas tecnicas**

- Preparar paginacion desde la primera version.
- Exponer endpoint de busqueda por titulo y descripcion.

### US-03 - Inscripcion a un curso

**Como** estudiante,  
**quiero** inscribirme en un curso publicado,  
**para** acceder a sus contenidos y comenzar mi aprendizaje.

Prioridad: Must Have  
Valor de negocio: Convierte interes en participacion activa dentro de la plataforma.  
Estimacion: 8 puntos

**Criterios de aceptacion**

- Dado un estudiante autenticado, cuando selecciona un curso publicado y confirma la inscripcion, entonces el sistema crea la inscripcion.
- Dado un estudiante ya inscrito, cuando intenta inscribirse de nuevo al mismo curso, entonces el sistema evita duplicados.
- Dado un curso no publicado, cuando un estudiante intenta inscribirse, entonces el sistema rechaza la operacion.
- Dado un estudiante inscrito, cuando accede al curso, entonces puede ver sus contenidos disponibles.

**Reglas de negocio**

- Un estudiante solo puede tener una inscripcion activa por curso.
- Solo estudiantes pueden inscribirse en cursos.
- La inscripcion inicia con progreso 0%.

**Dependencias**

- Autenticacion.
- Catalogo de cursos.
- Modelo de inscripcion.

**Datos principales**

- Enrollment: id, user_id, course_id, status, progress_percentage, enrolled_at.

**Notas tecnicas**

- Crear restriccion unica por user_id y course_id.
- Validar permisos en backend, no solo en UI.

### US-04 - Creacion y gestion de cursos por instructor

**Como** instructor,  
**quiero** crear y editar cursos,  
**para** publicar contenidos formativos para los estudiantes.

Prioridad: Should Have  
Valor de negocio: Permite escalar la oferta de cursos sin depender del administrador.  
Estimacion: 13 puntos

**Criterios de aceptacion**

- Dado un instructor autenticado, cuando crea un curso con datos validos, entonces el sistema guarda el curso en estado draft.
- Dado un instructor propietario del curso, cuando edita titulo, descripcion o duracion, entonces el sistema actualiza la informacion.
- Dado un curso draft con datos minimos completos, cuando el instructor lo publica, entonces queda visible en el catalogo.
- Dado un instructor que no es propietario, cuando intenta editar un curso ajeno, entonces el sistema rechaza la accion.

**Reglas de negocio**

- Solo instructores y administradores pueden crear cursos.
- Un curso debe tener titulo, descripcion e instructor.
- Publicar un curso requiere al menos un modulo o contenido asociado.

**Dependencias**

- Roles y permisos.
- Modelo de curso.
- Modelo de contenido.

**Datos principales**

- Course: id, title, description, instructor_id, status, estimated_duration.
- Content: id, course_id, title, type, url, order.

**Notas tecnicas**

- Usar estados draft, published y archived.
- Registrar timestamps de creacion y actualizacion.

### US-05 - Gestion de contenidos del curso

**Como** instructor,  
**quiero** agregar, ordenar y actualizar contenidos dentro de un curso,  
**para** estructurar el aprendizaje de forma clara.

Prioridad: Should Have  
Valor de negocio: Da valor real al curso porque permite entregar material didactico.  
Estimacion: 13 puntos

**Criterios de aceptacion**

- Dado un instructor propietario del curso, cuando agrega un contenido valido, entonces queda asociado al curso.
- Dado un curso con varios contenidos, cuando el instructor cambia el orden, entonces el nuevo orden se mantiene.
- Dado un estudiante inscrito, cuando accede a un curso, entonces ve los contenidos publicados en el orden definido.
- Dado un contenido eliminado o no publicado, cuando el estudiante accede al curso, entonces no lo ve.

**Reglas de negocio**

- Los contenidos pertenecen a un unico curso.
- El orden debe ser unico dentro del curso.
- Los tipos iniciales soportados son video, document y link.

**Dependencias**

- Gestion de cursos.
- Inscripciones.

**Datos principales**

- Content: id, course_id, title, type, url, order, status, created_at.

**Notas tecnicas**

- Validar URLs.
- Considerar almacenamiento externo para archivos en una version posterior.

### US-06 - Seguimiento de progreso

**Como** estudiante,  
**quiero** ver mi progreso dentro de cada curso,  
**para** entender que contenidos he completado y que me falta por terminar.

Prioridad: Should Have  
Valor de negocio: Mejora la continuidad del aprendizaje y reduce abandono.  
Estimacion: 8 puntos

**Criterios de aceptacion**

- Dado un estudiante inscrito, cuando marca un contenido como completado, entonces el sistema actualiza su progreso.
- Dado un curso con contenidos completados parcialmente, cuando el estudiante consulta el curso, entonces ve el porcentaje de avance.
- Dado que todos los contenidos estan completados, cuando se calcula el progreso, entonces aparece 100%.
- Dado un instructor, cuando consulta estudiantes inscritos, entonces puede ver el avance general de cada estudiante.

**Reglas de negocio**

- El progreso se calcula con base en contenidos publicados.
- Solo el estudiante propietario puede modificar su propio progreso.
- El instructor puede consultar progreso, pero no modificarlo manualmente.

**Dependencias**

- Inscripcion.
- Contenidos.

**Datos principales**

- Progress: id, enrollment_id, content_id, completed, completed_at.

**Notas tecnicas**

- Calcular progreso de forma consistente desde registros de contenido completado.
- Evitar guardar porcentajes derivados si no es necesario.

### US-07 - Evaluaciones y calificaciones

**Como** instructor,  
**quiero** crear evaluaciones y calificar entregas,  
**para** medir el aprendizaje de los estudiantes.

Prioridad: Could Have  
Valor de negocio: Permite validar conocimientos y mejorar el seguimiento academico.  
Estimacion: 21 puntos

**Criterios de aceptacion**

- Dado un instructor propietario del curso, cuando crea una evaluacion, entonces queda asociada al curso.
- Dado un estudiante inscrito, cuando envia una entrega, entonces el sistema la registra.
- Dado un instructor, cuando califica una entrega, entonces el estudiante puede ver su calificacion.
- Dado una evaluacion con fecha limite vencida, cuando el estudiante intenta entregar, entonces el sistema aplica la regla configurada.

**Reglas de negocio**

- Solo estudiantes inscritos pueden enviar entregas.
- Solo el instructor propietario o administrador puede calificar.
- Las calificaciones deben estar dentro del rango permitido.

**Dependencias**

- Cursos.
- Inscripciones.
- Contenidos.

**Datos principales**

- Assessment: id, course_id, title, description, due_date, max_score.
- Submission: id, assessment_id, student_id, file_url, submitted_at, score, feedback.

**Notas tecnicas**

- Separar creacion de evaluaciones, entregas y calificaciones.
- Preparar auditoria de cambios de calificacion.

## Backlog de producto priorizado

Metodologia usada: MoSCoW para clasificar valor funcional y RICE como apoyo para ordenar dentro de cada bloque.

| Orden | ID | Historia | MoSCoW | RICE estimado | Motivo |
|---:|---|---|---|---:|---|
| 1 | US-01 | Registro y autenticacion de usuarios | Must | 90 | Es habilitador transversal de toda la plataforma. |
| 2 | US-02 | Catalogo de cursos | Must | 72 | Permite descubrir la oferta academica. |
| 3 | US-03 | Inscripcion a un curso | Must | 70 | Conecta al estudiante con el curso y habilita progreso. |
| 4 | US-04 | Creacion y gestion de cursos | Should | 56 | Permite generar oferta formativa desde el rol instructor. |
| 5 | US-05 | Gestion de contenidos del curso | Should | 52 | Hace que los cursos tengan material util y consumible. |
| 6 | US-06 | Seguimiento de progreso | Should | 45 | Aporta retencion y visibilidad del avance. |
| 7 | US-07 | Evaluaciones y calificaciones | Could | 28 | Es valioso, pero puede llegar despues del flujo basico. |

## Prompts experimentados

Los prompts se redactaron en ingles para obtener respuestas mas estructuradas y comparables.

### Prompt 1 - General backlog generation

```text
Act as a Senior Product Manager and Business Analyst. Based on a basic PRD for an online learning platform called LTI, generate a product backlog with user stories. Include priority, business value, acceptance criteria, dependencies, and an effort estimate using Fibonacci story points.
```

**Resultado obtenido**

Este prompt genero una lista util de historias, pero demasiado generica. Las prioridades eran razonables, aunque faltaba trazabilidad clara con reglas de negocio, datos y dependencias tecnicas.

### Prompt 2 - Structured user story template

```text
Act as a Product Manager and Business Analyst. Using the following PRD summary for LTI: users can register and log in, students can browse courses and enroll, instructors can create courses and content, students can track progress, and instructors can create assessments and grade submissions. Generate user stories using a consistent template with: ID, title, user role, goal, benefit, acceptance criteria in Given/When/Then format, business rules, dependencies, main data entities, technical notes, priority, and Fibonacci estimate.
```

**Resultado obtenido**

Este prompt dio mejores historias porque forzo una plantilla comun, criterios Given/When/Then, reglas de negocio y entidades. Fue el resultado mas facil de revisar y adaptar al documento final.

### Prompt 3 - Prioritized backlog with methodology

```text
Act as a Product Manager preparing an implementation-ready backlog. Based on the LTI user stories, prioritize the backlog using MoSCoW and RICE. Explain the ordering decisions, identify the MVP scope, and separate Must Have, Should Have, Could Have, and Won't Have items. Keep the output concise and suitable for a technical planning session.
```

**Resultado obtenido**

Este prompt fue bueno para ordenar el backlog, pero dependia de tener historias ya bien definidas. Funciono mejor como segundo paso que como prompt inicial.

### Prompt 4 - Technical ticket breakdown

```text
Act as a Technical Product Manager and Engineering Lead. Choose the user story "Student enrollment in a published course" and break it down into implementation tickets. Each ticket must include objective, technical scope, backend/frontend/database tasks, acceptance criteria, dependencies, risks, and estimate using Planning Poker Fibonacci story points and approximate hours.
```

**Resultado obtenido**

Este prompt produjo tickets tecnicos aterrizados, con buena separacion entre backend, frontend, base de datos y pruebas. Requirio ajustes para evitar sobreingenieria y mantener el alcance en una primera version.

## Mejor prompt y conclusiones

El mejor prompt fue el Prompt 2 porque establecio una estructura concreta y obligo al asistente a generar informacion accionable, no solo una lista de deseos. Fue efectivo por tres razones:

- Definio claramente el rol esperado del asistente: Product Manager y Business Analyst.
- Incluyo el resumen del PRD dentro del prompt, evitando respuestas desconectadas del contexto.
- Especifico una plantilla de salida comun, lo que facilito comparar, priorizar y transformar las historias en backlog.

El Prompt 3 fue el mejor complemento para priorizacion, y el Prompt 4 fue el mas util para pasar de historia funcional a tickets tecnicos. La combinacion mas efectiva fue: primero generar historias con el Prompt 2, luego ordenar el backlog con el Prompt 3 y finalmente bajar una historia a tickets con el Prompt 4.

## User Story elegida para planificacion tecnica

Historia seleccionada: US-03 - Inscripcion a un curso

Motivo de seleccion: es una historia central del MVP porque conecta catalogo, usuario autenticado, modelo de curso y acceso a contenidos. Sin inscripcion, la plataforma queda como un catalogo pasivo.

## Tickets de trabajo para US-03

Metodologia de estimacion: Planning Poker con Fibonacci.  
Unidades: puntos de historia y horas aproximadas.  
Supuesto: aplicacion web con backend REST, frontend SPA y base de datos relacional.

### T-01 - Crear modelo y migracion de inscripciones

Objetivo: crear la estructura persistente para registrar inscripciones de estudiantes en cursos.

**Alcance tecnico**

- Crear tabla enrollments.
- Relacionar enrollment con user y course.
- Agregar campos status, progress_percentage y enrolled_at.
- Crear indice unico para evitar duplicados por user_id y course_id.

**Criterios de aceptacion**

- La tabla enrollments existe con claves foraneas validas.
- No se pueden crear dos inscripciones para el mismo estudiante y curso.
- Una nueva inscripcion queda con status active y progress_percentage en 0.

**Dependencias**

- Tabla users.
- Tabla courses.

**Riesgos**

- Inconsistencias si ya existen datos de prueba sin roles o cursos publicados.

**Estimacion**

- 3 puntos
- 4 horas

### T-02 - Implementar endpoint de inscripcion

Objetivo: permitir que un estudiante autenticado se inscriba en un curso publicado.

**Alcance tecnico**

- Crear endpoint POST /courses/{courseId}/enrollments.
- Validar autenticacion.
- Validar que el usuario tenga rol student.
- Validar que el curso exista y este published.
- Validar que no exista una inscripcion previa.
- Crear la inscripcion dentro de una transaccion.

**Criterios de aceptacion**

- Si el curso esta publicado y el usuario es estudiante, se crea la inscripcion.
- Si el curso no existe, se devuelve 404.
- Si el curso no esta publicado, se devuelve 400 o 403 segun convencion del proyecto.
- Si el usuario ya esta inscrito, se devuelve 409.
- Si el usuario no es estudiante, se devuelve 403.

**Dependencias**

- T-01.
- Middleware de autenticacion.

**Riesgos**

- Condiciones de carrera si dos peticiones intentan inscribir al mismo usuario al mismo tiempo.

**Estimacion**

- 5 puntos
- 8 horas

### T-03 - Exponer estado de inscripcion en el catalogo

Objetivo: mostrar en el catalogo si el estudiante ya esta inscrito en cada curso.

**Alcance tecnico**

- Ajustar endpoint GET /courses para incluir enrollment_status del usuario autenticado.
- Mantener respuesta anonima o sin estado si el usuario no esta autenticado, segun definicion del producto.
- Evitar consultas N+1 al cargar cursos e inscripciones.

**Criterios de aceptacion**

- Un estudiante autenticado ve si cada curso esta disponible o ya inscrito.
- Los cursos no publicados siguen sin mostrarse.
- La respuesta mantiene paginacion y busqueda.

**Dependencias**

- T-01.
- Catalogo de cursos.

**Riesgos**

- Degradacion de rendimiento si se consulta una inscripcion por curso.

**Estimacion**

- 3 puntos
- 5 horas

### T-04 - Crear accion de inscripcion en frontend

Objetivo: permitir que el estudiante se inscriba desde la interfaz del catalogo.

**Alcance tecnico**

- Agregar boton de inscripcion en tarjeta o detalle de curso.
- Deshabilitar boton si el estudiante ya esta inscrito.
- Mostrar estados loading, success y error.
- Actualizar el estado local del curso tras inscripcion exitosa.

**Criterios de aceptacion**

- El estudiante puede iniciar la inscripcion desde un curso publicado.
- La UI evita doble clic durante la peticion.
- Si la inscripcion es exitosa, el curso aparece como inscrito.
- Si ocurre un error, se muestra un mensaje comprensible.

**Dependencias**

- T-02.
- T-03.

**Riesgos**

- Inconsistencia temporal entre UI y backend si falla la peticion.

**Estimacion**

- 5 puntos
- 8 horas

### T-05 - Proteger acceso a contenidos por inscripcion

Objetivo: asegurar que solo estudiantes inscritos puedan acceder a contenidos del curso.

**Alcance tecnico**

- Validar inscripcion activa en endpoint GET /courses/{courseId}/contents.
- Permitir acceso a instructores propietarios y administradores.
- Devolver error adecuado si el estudiante no esta inscrito.

**Criterios de aceptacion**

- Un estudiante inscrito puede ver contenidos del curso.
- Un estudiante no inscrito no puede ver contenidos restringidos.
- Un instructor propietario puede ver contenidos de su curso.
- Un administrador puede acceder segun permisos definidos.

**Dependencias**

- T-01.
- Modelo de contenidos.

**Riesgos**

- Reglas de permisos incompletas si no estan bien definidos los roles.

**Estimacion**

- 3 puntos
- 5 horas

### T-06 - Pruebas de inscripcion

Objetivo: cubrir los flujos principales y errores de la inscripcion.

**Alcance tecnico**

- Tests unitarios de validaciones de dominio.
- Tests de integracion del endpoint de inscripcion.
- Tests de UI para boton de inscripcion y estados principales.
- Casos de error: curso no publicado, duplicado, usuario sin permiso.

**Criterios de aceptacion**

- Los tests cubren inscripcion exitosa.
- Los tests cubren intento duplicado.
- Los tests cubren curso no publicado.
- Los tests cubren usuario sin rol student.
- La suite relevante pasa en local.

**Dependencias**

- T-02.
- T-04.

**Riesgos**

- Falta de fixtures consistentes para usuarios, cursos e inscripciones.

**Estimacion**

- 5 puntos
- 8 horas

## Estimacion total de US-03

| Ticket | Puntos | Horas |
|---|---:|---:|
| T-01 | 3 | 4 |
| T-02 | 5 | 8 |
| T-03 | 3 | 5 |
| T-04 | 5 | 8 |
| T-05 | 3 | 5 |
| T-06 | 5 | 8 |
| Total | 24 | 38 |

## MVP recomendado

Para una primera version implementable de LTI, el MVP deberia incluir:

- US-01 Registro y autenticacion.
- US-02 Catalogo de cursos.
- US-03 Inscripcion a cursos.
- Una version reducida de US-04 y US-05 para permitir que existan cursos y contenidos publicados.

El seguimiento de progreso y las evaluaciones pueden incorporarse despues de validar que el flujo base usuario-catalogo-inscripcion-contenido funciona correctamente.

## Explicacion de lo realizado

Primero revise el repositorio y confirme que estaba limpio y que solo contenia el archivo de instrucciones. Como no existian en el workspace los documentos previos del PRD ni la carpeta del modulo anterior, cree una base coherente de producto para LTI a partir de las funcionalidades mencionadas en el enunciado: usuarios, cursos, inscripciones, contenidos, progreso y evaluaciones.

Despues genere una plantilla comun para todas las User Stories, porque esto hace que la informacion sea comparable y util para planificacion. Con esa plantilla redacte siete historias, priorice el backlog usando MoSCoW y RICE, documente los prompts usados en ingles, seleccione el prompt mas efectivo y explique por que.

Finalmente elegi la historia de inscripcion a curso porque es clave para el MVP y la baje a tickets tecnicos de implementacion. Los tickets incluyen alcance, criterios de aceptacion, dependencias, riesgos y estimacion con Planning Poker/Fibonacci mas horas aproximadas.
