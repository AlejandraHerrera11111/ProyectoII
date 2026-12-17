<!--
Sync Impact Report
- Version change: (template sin rellenar) → 1.0.0
- Principios definidos:
  - [PRINCIPLE_1_NAME] → I. Diseño mobile-first y navegación táctil
  - [PRINCIPLE_2_NAME] → II. API REST documentada con OpenAPI
  - [PRINCIPLE_3_NAME] → III. Tests de integración obligatorios (NO NEGOCIABLE)
  - [PRINCIPLE_4_NAME] → IV. Cobertura mínima del 70 %
  - [PRINCIPLE_5_NAME] → V. Cero secretos en el código (NO NEGOCIABLE)
- Secciones añadidas: Stack tecnológico y restricciones; Flujo de desarrollo y puertas de calidad
- Secciones eliminadas: ninguna
- Plantillas revisadas: plan-template.md (la "Constitution Check" lee este archivo en tiempo
  de ejecución; no requiere cambios), spec-template.md, tasks-template.md (sin cambios)
- TODOs diferidos: ninguno
-->

# Huellas en Casa Constitution

## Core Principles

### I. Diseño mobile-first y navegación táctil

La interfaz se diseña primero para pantallas móviles y después se amplía a pantallas mayores.

- El CSS MUST escribirse mobile-first: estilos base para móvil y `@media (min-width: ...)`
  para ampliar; no se parte de un diseño de escritorio que luego se reduce.
- Toda pantalla MUST ser usable sin scroll horizontal a partir de 360 px de ancho e incluir
  `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Los elementos interactivos (botones, enlaces, campos) MUST tener un área táctil mínima
  de 44 × 44 px y separación suficiente para no pulsar el contiguo por error.
- Ninguna función MUST depender exclusivamente de `hover`, doble clic o teclado físico.
- Los formularios MUST usar los tipos de `input` adecuados (`email`, `tel`, `number`...) para
  mostrar el teclado móvil correcto.

**Razón**: los adoptantes consultarán el catálogo y enviarán solicitudes sobre todo desde el
móvil; una interfaz pensada para escritorio excluiría a la mayoría de usuarios.

### II. API REST documentada con OpenAPI

El frontend y el backend se comunican solo a través de una API REST en JSON.

- Los endpoints MUST seguir convenciones REST: recursos en plural, verbos HTTP con su
  semántica (`GET` lee, `POST` crea, `PUT`/`PATCH` modifica, `DELETE` elimina) y códigos de
  estado correctos (`201` al crear, `404` si no existe, `422` en validación...).
- Todo endpoint MUST declarar modelos Pydantic de entrada y salida, `summary` y respuestas de
  error, de modo que el esquema OpenAPI generado por FastAPI (`/docs`, `/openapi.json`) quede
  completo y sea la referencia única del contrato.
- Los errores MUST devolverse en un formato JSON uniforme.
- Un cambio incompatible en un endpoint publicado MUST acordarse con el equipo y reflejarse
  en la especificación antes de implementarse.

**Razón**: un contrato explícito permite trabajar en frontend y backend en paralelo y evita
discrepancias entre lo que la interfaz espera y lo que la API devuelve.

### III. Tests de integración obligatorios (NO NEGOCIABLE)

- Todo endpoint nuevo o modificado MUST tener tests de integración en el mismo pull request.
- Los tests de integración MUST ejercitar la petición HTTP completa (cliente de pruebas de
  FastAPI / `httpx`) contra una base de datos PostgreSQL de pruebas, no contra mocks de la
  base de datos.
- Cada endpoint MUST cubrir como mínimo el caso de éxito y al menos un caso de error
  (validación fallida, recurso inexistente, etc.).
- Los tests MUST ser independientes entre sí y no depender de datos de producción ni del
  orden de ejecución.

**Razón**: los tests de integración verifican el comportamiento real que consume el
frontend, incluida la persistencia, y detectan regresiones que los tests unitarios no ven.

### IV. Cobertura mínima del 70 %

- La cobertura de líneas del backend, medida con `pytest-cov`, MUST ser igual o superior
  al 70 %.
- La comprobación MUST automatizarse (`--cov-fail-under=70`) y un pull request que la deje
  por debajo del umbral no se integra.
- Excluir código del cálculo de cobertura MUST justificarse en el propio pull request.

**Razón**: un umbral medible y automático evita que la calidad de las pruebas se degrade
a medida que crece el proyecto.

### V. Cero secretos en el código (NO NEGOCIABLE)

- Contraseñas, cadenas de conexión, claves de API, tokens y cualquier otra credencial MUST
  NOT aparecer en el código fuente, en los tests, en la documentación ni en el historial de git.
- La configuración sensible MUST leerse de variables de entorno (por ejemplo, con
  `pydantic-settings`).
- El archivo `.env` MUST estar en `.gitignore`; el repositorio MUST incluir un `.env.example`
  con los nombres de las variables y valores ficticios.
- Si un secreto llega a publicarse, MUST rotarse de inmediato; borrarlo del código no basta.

**Razón**: el repositorio es compartido y público en GitHub; un secreto expuesto compromete
la base de datos y los datos personales de los solicitantes de adopción.

## Stack tecnológico y restricciones

- **Backend**: Python con FastAPI; acceso a datos con SQLAlchemy y el controlador psycopg.
- **Base de datos**: PostgreSQL. Los cambios de esquema MUST ser reproducibles mediante
  scripts o migraciones versionadas, nunca aplicados a mano.
- **Frontend**: HTML, CSS y JavaScript sin frameworks pesados; añadir una dependencia de
  frontend MUST justificarse en el pull request.
- **Pruebas**: `pytest`, `pytest-cov` y el cliente de pruebas de FastAPI.
- **Alcance**: las funcionalidades fuera de la propuesta (inicio de sesión, avisos por correo)
  son opcionales y solo se abordan si las dos funcionalidades principales están terminadas.
- **Datos personales**: los datos de los solicitantes de adopción MUST validarse en el
  backend y no exponerse en endpoints públicos del catálogo.

## Flujo de desarrollo y puertas de calidad

- Los mensajes de commit MUST seguir Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`,
  `refactor:`, `chore:`...), con descripción breve en imperativo y `!` o `BREAKING CHANGE:`
  para cambios incompatibles.
- El trabajo se hace en ramas y se integra en `main` mediante pull request; no se hace push
  directo a `main`.
- Todo pull request MUST ser revisado y aprobado por el revisor del equipo (Ricardo) o, en su
  ausencia, por otro miembro distinto del autor.
- Antes de aprobar, el revisor MUST comprobar:
  1. Tests de integración presentes para cada endpoint nuevo o modificado.
  2. Suite de tests en verde y cobertura ≥ 70 %.
  3. Endpoints visibles y completos en `/docs` (OpenAPI).
  4. Pantallas nuevas verificadas en un viewport móvil (360 px) con interacción táctil.
  5. Ausencia de secretos en el diff.
  6. Mensajes de commit conformes a Conventional Commits.

## Governance

- Esta constitución prevalece sobre cualquier otra práctica o convención del proyecto. Las
  especificaciones, planes y tareas generados con Spec Kit MUST pasar la "Constitution Check"
  y cualquier excepción MUST justificarse en la sección de complejidad del plan.
- Las enmiendas se proponen mediante pull request que modifique este archivo, explicando el
  motivo, y requieren la aprobación de la mayoría del equipo.
- Versionado semántico de la constitución:
  - **MAJOR**: eliminación o redefinición incompatible de un principio.
  - **MINOR**: nuevo principio o sección, o ampliación sustancial de una existente.
  - **PATCH**: aclaraciones, redacción o erratas sin cambio de significado.
- El cumplimiento se verifica en cada revisión de pull request con la lista de la sección
  anterior; el `README.md` y `docs/propuesta.md` sirven como guía de contexto del proyecto.

**Version**: 1.0.0 | **Ratified**: 2026-12-10 | **Last Amended**: 2026-12-10
