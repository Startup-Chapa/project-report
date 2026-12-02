# CAPÍTULO V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

### 5.1.1. Software Development Environment Configuration

| Categoría | Herramienta | Propósito | Enlace |
|---|---|---|---|
| Diseño UX/UI | Figma | Elaboración de wireframes, mockups y prototipos utilizados para definir la interfaz y experiencia de usuario de biciGO. | [https://www.figma.com/design/FIUjx83bu9OhBxZ4EMqyfe/Sin-t%C3%ADtulo?node-id=0-1&t=2NPsUYYjUh7xKI3R-1](https://www.figma.com/design/FIUjx83bu9OhBxZ4EMqyfe/Sin-t%C3%ADtulo?node-id=0-1&t=2NPsUYYjUh7xKI3R-1) |
| Investigación UX | UXPressia | Herramienta utilizada para elaborar los User Personas de los segmentos objetivo de biciGO, permitiendo representar sus características, necesidades, frustraciones y objetivos. | [https://uxpressia.com/](https://uxpressia.com/) |
| Planeamiento del Producto | UXPressia | Herramienta utilizada para desarrollar el Impact Mapping de biciGO, relacionando el objetivo del negocio, actores, impactos esperados y entregables asociados. | [https://uxpressia.com/](https://uxpressia.com/) |
| Modelado de Base de Datos | Draw.io | Elaboración del diagrama de base de datos de biciGO, incluyendo entidades, atributos, claves y relaciones entre las tablas del sistema. | [https://drive.google.com/file/d/1frY_P-cg-4JuKiY2Jh8m85aaZD9V1CCT/view?usp=sharing](https://drive.google.com/file/d/1frY_P-cg-4JuKiY2Jh8m85aaZD9V1CCT/view?usp=sharing) |
| Modelado de Dominio | Canva | Desarrollo del Event Storming utilizado para identificar eventos, procesos y elementos principales del dominio de biciGO. | [https://canva.link/7coo689oj2nx3b7](https://canva.link/7coo689oj2nx3b7) |
| Desarrollo Web | GitHub Pages | Despliegue público de la Landing Page de biciGO. | [https://startup-chapa.github.io/Landing-Page/](https://startup-chapa.github.io/Landing-Page/) |
| Frontend Deployment | Firebase Hosting | Plataforma utilizada para publicar la Frontend Web Application de biciGO y proporcionar acceso mediante una URL pública. | [https://firebase.google.com/](https://firebase.google.com/) |
| Backend Deployment | Railway | Plataforma utilizada para publicar la API de biciGO con MySQL gestionado y exponer los Web Services mediante una URL pública. | [https://backend-bicigo-production.up.railway.app/scalar/v1](https://backend-bicigo-production.up.railway.app/scalar/v1) |
| Framework frontend | Vue 3 | Construcción de las interfaces reactivas y los componentes de la aplicación web. | https://vuejs.org/ |
| Bundler y entorno de desarrollo | Vite | Servidor local y generación de archivos optimizados de producción en `dist`. | https://vite.dev/ |
| Estado y navegación | Pinia y Vue Router | Estado compartido, navegación entre vistas y separación de rutas por módulo. | https://pinia.vuejs.org/ |
| Biblioteca de componentes | PrimeVue | Controles, formularios, tablas y componentes de interfaz usados en la SPA. | https://primevue.org/ |
| Internacionalización | Vue I18n | Recursos de idioma en español e inglés y actualización de textos de interfaz. | https://vue-i18n.intlify.dev/ |
| API simulada | JSON Server | Simulación local de recursos del frontend mientras se implementan los Web Services definitivos. | https://github.com/typicode/json-server |
| Entorno de Desarrollo | WebStorm | Entorno utilizado para editar y organizar los archivos del proyecto, trabajar con Git y desarrollar los componentes web de biciGO. | [https://www.jetbrains.com/webstorm/](https://www.jetbrains.com/webstorm/) |
| Control de Versiones | Git | Sistema utilizado para registrar cambios, trabajar mediante ramas y mantener el historial del proyecto. | [https://git-scm.com/](https://git-scm.com/) |
| Repositorio Remoto | GitHub | Plataforma utilizada para almacenar el proyecto y facilitar el trabajo colaborativo entre los integrantes. | [https://github.com/](https://github.com/) |
| Documentación | Markdown | Formato utilizado para redactar y mantener los capítulos del informe, tablas, enlaces, imágenes y demás documentación del proyecto bajo un enfoque Docs-as-Code. | [https://www.markdownguide.org/](https://www.markdownguide.org/) |
| Gestión Ágil | Trello | Herramienta utilizada para organizar el Sprint Backlog, distribuir tareas y dar seguimiento al avance del equipo durante el Sprint. | [https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1](https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1) |
| Gestión del Producto | Product Backlog | Permite organizar y priorizar las User Stories y Technical Stories que forman parte del desarrollo de biciGO. | [https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1](https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1) |

### 5.1.2. Source Code Management

El equipo de **BiciGO — Startup-Chapa** utiliza Git y GitHub para gestionar el código de la Landing Page, la Frontend Web Application y la documentación del proyecto. Los repositorios asociados son los siguientes:

| Solución | Repositorio | Enlace | Observación |
|---|---|---|---|
| Informe | `project-report` | https://github.com/Startup-Chapa/project-report | Documentación en Markdown y evidencias |
| Landing Page | `Landing-Page` | https://github.com/Startup-Chapa/Landing-Page | Sitio informativo publicado con GitHub Pages |
| Frontend Web Application | `frontend-bicigo` | https://github.com/Startup-Chapa/frontend-bicigo | SPA desarrollada con Vue 3 y Vite |
| Backend / Platform | `backend-bicigo` | https://github.com/Startup-Chapa/backend-bicigo | API REST por Bounded Contexts implementada en el Sprint 3 (.NET 10, EF Core y MySQL) |

El repositorio del frontend tiene `main` como rama principal y utiliza `develop` como rama de integración. El trabajo por funcionalidad se distribuye en ramas tales como `feature/iam`, `feature/trip-management`, `feature/billing-subscriptions`, `feature/fleet-station-management` y `feature/maintenance`. El repositorio también conserva una rama `feature/corrections`. La documentación de integración señala que se consolidaron archivos de los módulos sobre una base compartida; por tanto, no corresponde afirmar que todos los cambios se integraron exclusivamente mediante *merge* o Pull Requests.

El flujo se inspira en prácticas de GitFlow y utiliza, cuando corresponde, ramas de funcionalidad y revisión. Las ramas `release/*` y `hotfix/*` se consideran convenciones para versiones posteriores; **no se declara su uso efectivo en el Sprint 2** sin evidencia. Las confirmaciones de cambios procuran una convención comprensible, por ejemplo `feat(iam): add login view` o `feat: integrate BiciGO frontend modules`. Algunos commits existentes utilizan otra redacción y se conservan tal como figuran en el historial.

La aplicación se organiza por contextos funcionales y comparte en `src` el enrutador, el layout de navegación, Pinia e internacionalización. Para reproducir el entorno de integración local se siguen las instrucciones del [README del frontend](https://github.com/Startup-Chapa/frontend-bicigo/blob/develop/README.md), con una API simulada basada en JSON Server. Esta organización facilita las pruebas tempranas, aunque todavía no equivale a un despliegue integral con backend de producción.

**Evidencias de repositorios:**

![Repositorio del informe](./Resources/chapter-images/chapter-5/report.png)

*Figura: repositorio de documentación del proyecto.*

![Repositorio de la Landing Page](./Resources/chapter-images/chapter-5/landing.png)

*Figura: repositorio de la Landing Page.*

[Consultar repositorio del frontend](https://github.com/Startup-Chapa/frontend-bicigo) — captura pendiente.

[Consultar repositorio del backend](https://github.com/Startup-Chapa/backend-bicigo) — captura pendiente.

### 5.1.3. Source Code Style Guide & Conventions

El equipo usa convenciones de organización y nomenclatura para mantener consistente el código de la aplicación Vue. Estas pautas se relacionan con la guía de estilos del Capítulo IV y con la arquitectura modular documentada en la sección 4.6.

| Aspecto | Convención aplicada o recomendada |
|---|---|
| Organización | Agrupar el código por Bounded Context: IAM, Fleet & Station Management, Trip Management, Billing & Subscriptions y Maintenance. |
| Capas | Separar, según el módulo, `domain`, `application`, `infrastructure` y `presentation`; utilizar servicios y componentes compartidos cuando corresponda. |
| Componentes | Utilizar componentes Vue de responsabilidad específica y mantener separadas vistas, rutas y lógica de estado. |
| Estado | Centralizar el estado compartido en Pinia; evitar duplicar sesiones y datos de usuario entre contextos. |
| Navegación | Declarar rutas en Vue Router y usar guardas de interfaz para la experiencia de demostración. La autorización definitiva deberá verificarse en el backend. |
| HTTP | Emplear el cliente HTTP compartido y una variable de entorno (`VITE_BICIGO_API_URL`) para configurar el origen de la API. |
| Internacionalización | Mantener textos en recursos `vue-i18n` y evitar cadenas duplicadas en las vistas. |
| Diseño | Aplicar la paleta, tipografías, espaciado y estados de interacción definidos en 4.1; considerar mobile y desktop. |
| Commits | Utilizar, de preferencia, mensajes descriptivos con prefijos como `feat`, `fix` y `docs` para registrar las modificaciones. |
| Verificación | Compilar con `npm run build` y ejecutar las pruebas documentadas. No atribuir herramientas de *lint* o pruebas automáticas que aún no estén configuradas. |

Las decisiones de implementación deben preservar la trazabilidad con las User Stories, los escenarios **Given–When–Then** del Capítulo III y las pantallas del Capítulo IV. Para considerar una funcionalidad terminada no basta con tener una vista: deben verificarse sus estados, validaciones, navegación y persistencia según el alcance acordado para el Sprint.

### 5.1.4. Software Deployment Configuration

La arquitectura **diseñada** en el Capítulo IV contempla una SPA, una API, mecanismos de persistencia y servicios externos de geolocalización y pagos. Sin embargo, el **incremento del Sprint 2** se ejecuta principalmente como frontend de demostración. Es necesario distinguir ambos niveles para no presentar componentes proyectados como funcionalidades productivas.

| Componente | Implementación comprobable o documentada para Sprint 2 | Alcance |
|---|---|---|
| Frontend SPA | Vue 3, Vite, PrimeVue, Pinia, Vue Router y `vue-i18n` | Interfaz, navegación y estados de los módulos |
| API de desarrollo | JSON Server, ejecutado con `npm run dev:api` | Datos locales de prueba; no es el backend REST productivo |
| Persistencia de Maintenance | `localStorage` en el modo de demostración | Reportes y cambios simulados que persisten en el navegador |
| Autenticación | Sesión simulada y usuarios de prueba | No constituye autenticación ni autorización de backend |
| Hosting del frontend | Firebase Hosting, según las capturas de despliegue del informe | Publicación de los archivos estáticos de Vite |
| Geolocalización y pagos reales | Servicios previstos en la arquitectura | Integración productiva no acreditada en Sprint 2 |

**Flujo de despliegue y ejecución.** En desarrollo, el navegador accede a Vite en `127.0.0.1:5173` y el frontend consume datos de JSON Server en `127.0.0.1:3000/api/v1`, además de determinados estados locales. En despliegue, Vite genera el directorio `dist`, que es publicado por Firebase Hosting. La publicación de los archivos estáticos no significa por sí sola que la API local quede expuesta en Internet.

```plantuml
@startuml
title BiciGO - Despliegue del incremento frontend (Sprint 2)
actor "Usuario" as User
node "Navegador" {
  artifact "SPA Vue 3 + Vite\n(Vue Router, Pinia, i18n)" as SPA
  database "localStorage\n(demo Maintenance)" as Local
}
cloud "Firebase Hosting\n(archivos estaticos dist/)" as Firebase
node "Entorno de desarrollo" {
  component "JSON Server\nAPI simulada /api/v1" as MockAPI
  database "server/db.json\nDatos de prueba" as MockDB
}
cloud "API + servicios externos\n(previstos para siguiente iteracion)" as Future
User --> SPA : Interfaz web
Firebase --> SPA : Entrega de archivos estaticos
SPA --> MockAPI : HTTP local (desarrollo)
MockAPI --> MockDB
SPA --> Local : Persistencia demo
SPA ..> Future : Integracion futura
@enduml
```

*Figura: vista lógica de la configuración de despliegue del Sprint 2. El nodo de API simulada es local y el nodo de servicios productivos es proyectado, no desplegado.*

**Consideración de seguridad y operación.** La SPA utiliza navegación basada en fragmentos (`createWebHashHistory`), que permite resolver rutas del cliente sin configurar reglas de reescritura en Firebase. Los permisos de vistas o roles simulados no reemplazan controles de autorización en los Web Services definitivos. Los flujos de cobro y de ubicación en tiempo real se dejarán pendientes hasta contar con servicios integrados y pruebas específicas.

## 5.2. Landing Page, Services & Applications Implementation

### 5.2.1. Sprint 1

El Sprint 1 corresponde a la primera entrega del proyecto (AV1 – Sprint Review) y tiene como alcance la implementación y el despliegue de la primera versión del **Landing Page** de BiciGO. El Landing Page presenta el modelo de negocio y el propósito de la plataforma a los visitantes de los segmentos objetivo (ciudadanos urbanos que realizan trayectos cortos e instituciones que desean promover el uso de la bicicleta), y es el punto de entrada hacia las aplicaciones. Los Web Services y las Frontend Web Applications se implementarán en los siguientes Sprints, según el cronograma de entregas del curso.

#### 5.2.1.1. Sprint Planning 1

La planificación del Sprint 1 organiza la primera versión de la Landing Page de biciGO, tomando como insumos el Lean UX Canvas, los segmentos objetivo, las User Personas, el wireframe, el mock-up y la guía de estilos. Se consideran las seis historias de usuario y la historia técnica identificadas en el Sprint Backlog 1.

**Base de planificación:** la fecha y la hora se proponen para completar el registro; los story points y la velocidad planificada son estimaciones de referencia, no mediciones históricas.

**Sprint Planning Background**

| Campo | Sprint 1 |
|---|---|
| Sprint # | Sprint 1 |
| Date | 07/09/2026 (propuesta) |
| Time | 20:00–21:00 (hora de Lima; propuesta) |
| Location | Reunión virtual |
| Prepared By | Aguirre Ramos, Eduardo Manuel |
| Attendees (to planning meeting) | Aguirre Ramos, Eduardo Manuel / Armestar Felipa, Adrian Andres / Ayllon Pauccar, Juan David / Franco del Carpio, José María / Velasquez Velasquez, Rodrigo |
| Sprint 0 Review Summary | No aplica: este es el primer Sprint. Como antecedentes se consideran los artefactos de investigación, requisitos y diseño de los Capítulos I al IV, además de los repositorios del informe y de la Landing Page. |
| Sprint 0 Retrospective Summary | No aplica: no hubo un Sprint anterior. Como acuerdos iniciales de planificación se propone distribuir tareas por sección, registrar avances en Trello y revisar los cambios antes de integrarlos. |

**Sprint Goal & User Stories**

| Campo | Sprint 1 |
|---|---|
| Sprint 1 Goal | *Our focus is on publishing the first deployed version of the BiciGO Landing Page, available in English and Latin American Spanish and responsive on mobile and desktop screens.*<br>*We believe it delivers a clear understanding of the service (mission, vision, benefits and how it works) and a direct way to get in touch with the team to urban citizens who make short trips and to institutions interested in promoting cycling.*<br>*This will be confirmed when the Landing Page is publicly reachable at its GitHub Pages URL, every section can be read on a 390 px and on a 1440 px wide screen without horizontal scrolling, and a visitor can switch the whole interface between English and Spanish.* |
| Selected User Stories | US-LP01: navegación y presentación principal; US-LP02: funcionamiento del servicio; US-LP03: beneficios y métricas; US-LP04: tarifas y planes; US-LP05: preguntas frecuentes; US-LP06: contacto y validación del formulario. |
| Selected Technical Stories | TS-LP01: configuración del repositorio, despliegue en GitHub Pages y revisión responsive. |
| Sprint 1 Velocity | 16 story points por sprint (velocidad planificada inicial, sin historial previo). |
| Sum of Story Points | 16 story points: 13 de historias de usuario y 3 de la historia técnica. |
| Task Estimation | 38 horas, correspondientes a las 16 microtareas del Sprint Backlog 1. |

**Distribución estimada de Story Points**

| Story Id | Story Title | Story Points |
|---|---|---:|
| US-LP01 | Navegación y presentación principal (Navbar & Hero) | 3 |
| US-LP02 | Explicación del funcionamiento del servicio | 2 |
| US-LP03 | Presentación de beneficios y métricas | 2 |
| US-LP04 | Comparación de tarifas y planes | 2 |
| US-LP05 | Consulta de preguntas frecuentes | 2 |
| US-LP06 | Formulario de contacto y validación | 2 |
| TS-LP01 | Despliegue y revisión responsive | 3 |
| **Total** | **6 User Stories y 1 Technical Story** | **16** |

Los puntos se asignan a cada historia una sola vez; sus microtareas conservan las estimaciones en horas del backlog. La velocidad real requiere validar las historias terminadas frente a sus criterios de aceptación. La internacionalización se mantiene como condición transversal del Sprint Goal y requiere reflejar su trabajo en las tareas de las historias correspondientes, ya que el backlog disponible no la desglosa como tarea independiente.

#### 5.2.1.2. Aspect Leaders and Collaborators

Para el Sprint 1 se identificaron seis aspectos dentro del alcance. La Leadership-and-Collaboration Matrix (LACX) indica, para cada aspecto, quién lidera y quiénes colaboran. La organización de líderes y colaboradores guarda relación con la selección de tareas del Sprint Backlog 1.

- **Landing Page Structure & Content (HTML):** estructura semántica de las secciones y redacción de los contenidos.
- **Visual Style & Responsive Design (CSS):** aplicación de la guía de estilos del Capítulo IV y diseño adaptable a móvil y escritorio.
- **Internationalization (i18n):** diccionarios en inglés y español, y selector de idioma.
- **Deployment (GitHub Pages):** publicación del Landing Page en un sitio público.
- **Landing Page UI Design (Figma):** wireframe y mock-up que guían la implementación.
- **Report Documentation:** redacción de las secciones del Capítulo V correspondientes al Sprint.

| Team Member (Last Name, First Name) | GitHub Username | Structure & Content (HTML) | Visual Style & Responsive (CSS) | Internationalization (i18n) | Deployment (GitHub Pages) | UI Design (Figma) | Report Documentation |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | C | C | C | C | C | L |
| Armestar Felipa, Adrian Andres | Adrian5102 | L | L | L | L | L | C |
| Ayllon Pauccar, Juan David | JuanDPAUC | C | C | C | C | C | C |
| Franco del Carpio, José María | VoltTrd [POR CONFIRMAR] | C | C | C | C | C | C |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | C | C | C | C | C | C |

*L = Leader, C = Collaborator.*

La asignación de líderes y colaboradores se definió a partir de la participación de cada integrante en los repositorios `Landing-Page` y `project-report`.

#### 5.2.1.3. Sprint Backlog 1

El objetivo principal del Sprint 1 es publicar la primera versión del Landing Page de BiciGO, en inglés y español y con diseño responsive, para presentar el modelo de negocio a los visitantes. El Sprint Backlog 1 se gestiona en un tablero de Trello con las columnas To-do, In-Process, To-Review y Done.

Las tareas se agrupan bajo seis historias específicas de la Landing Page (US-LP01 a US-LP06) y una historia técnica (TS-LP01), diferenciadas de las historias de la aplicación web. El backlog disponible contiene 16 microtareas de 2 a 3 horas cada una, con una estimación total de **38 horas**. La estimación de referencia de sus historias suma **16 story points**, como se detalla en Sprint Planning 1.

**Trello del AV1**

![imagen trello](./Resources/chapter5/trello.png)

[https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1](https://trello.com/invite/b/6aac96a6ce176e2f9d496d31/ATTI96186798f26dde57c47e51ca96f0fff04FDD51DF/sprint-web-1)

**Sprint #: Sprint 1**

| Epic / Story ID | Task ID | Título de la Microtarea | Descripción y Alcance Técnico | Estimación (Horas) | Asignado a | Estado |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **US-LP01** | T-01.1 | `[US-LP01]` `[UI/UX]` Navbar & Hero Design | Diseñar el componente del Navbar con el isotipo biciGO y la sección Hero en Figma aplicando contraste de marca. | 2 h | Ayllon Pauccar, Juan David | Done |
| **US-LP01** | T-01.2 | `[US-LP01]` `[FRONT]` Navbar responsive layout | Maquetar el menú superior responsive con el logo de biciGO, enlaces de navegación y menú hamburguesa para móviles. | 3 h | Armestar Felipa, Adrian Andres | Done |
| **US-LP01** | T-01.3 | `[US-LP01]` `[FRONT]` Hero section CTA & Overlay | Construir el Hero Section con el título H1, subtítulo, imagen de fondo con overlay oscuro (#263238) y botones principales de acción (CTA). | 3 h | Armestar Felipa, Adrian Andres | Done |
| **US-LP02** | T-02.1 | `[US-LP02]` `[UI/UX]` "How it Works" Icons | Seleccionar y optimizar los 4 íconos SVG representativos del proceso (*Busca, Escanea, Muévete, Devuelve*). | 2 h | Velasquez Velasquez, Rodrigo | Done |
| **US-LP02** | T-02.2 | `[US-LP02]` `[FRONT]` "How it Works" 4-step grid | Maquetar el grid responsive de 4 pasos secuenciales aplicando la escala de espaciado `space-md` (16px) y textos explicativos. | 3 h | Ayllon Pauccar, Juan David | Done |
| **US-LP03** | T-03.1 | `[US-LP03]` `[FRONT]` Benefits cards layout | Maquetar las tarjetas de beneficios (Ahorro, Ecología, Rapidez) con bordes redondeados de 8px y sombras suaves. | 3 h | Velasquez Velasquez, Rodrigo | Done |
| **US-LP03** | T-03.2 | `[US-LP03]` `[FRONT]` Key metrics counter bar | Maquetar la barra de métricas destacadas (100+ estaciones, 500+ bicis, 100% ecofriendly) con números en Verde biciGO (#7BC617). | 2 h | Velasquez Velasquez, Rodrigo | Done |
| **US-LP04** | T-04.1 | `[US-LP04]` `[FRONT]` Pricing cards comparison | Maquetar la comparativa de tarifas (Pago por uso vs. Suscripción Pro) con la tabla de precios transparente. | 3 h | Franco Del Carpio, José María | Done |
| **US-LP04** | T-04.2 | `[US-LP04]` `[FRONT]` Pro plan highlight & CTA | Aplicar el estilo destacado (Fondo #263238, tag 'Recomendado' y botón #7BC617) a la tarjeta de suscripción mensual. | 2 h | Franco Del Carpio, José María | Done |
| **US-LP05** | T-05.1 | `[US-LP05]` `[FRONT]` FAQ accordion HTML/CSS | Maquetar la estructura de acordeón para las preguntas frecuentes sobre zonas de cobertura y métodos de pago. | 2 h | Armestar Felipa, Adrian Andres | Done |
| **US-LP05** | T-05.2 | `[US-LP05]` `[JS]` Accessible accordion logic | Implementar la interacción JavaScript para abrir/cerrar preguntas con soporte de teclado y atributos ARIA de accesibilidad. | 2 h | Armestar Felipa, Adrian Andres | Done |
| **US-LP06** | T-06.1 | `[US-LP06]` `[FRONT]` Contact form UI | Maquetar los campos del formulario (Nombre, Correo, Mensaje) asegurando una altura táctil mínima de 44px. | 2 h | Armestar Felipa, Adrian Andres | Done |
| **US-LP06** | T-06.2 | `[US-LP06]` `[JS]` Form validation & feedback | Implementar la validación básica de campos obligatorios e indicador de confirmación de envío en verde (#2E8B57). | 2 h | Armestar Felipa, Adrian Andres | Done |
| **TS-LP01** | T-07.1 | `[TS-LP01]` `[DEVOPS]` Git repo & GitHub Pages setup | Crear el repositorio en GitHub, configurar la rama `main` y habilitar el despliegue automático en GitHub Pages. | 2 h | Armestar Felipa, Adrian Andres | Done |
| **TS-LP01** | T-07.2 | `[TS-LP01]` `[DEVOPS]` Public URL & Domain check | Verificar el despliegue correcto de la URL pública (`https://startup-chapa.github.io/Landing-Page/`) y ruta de assets. | 2 h | Armestar Felipa, Adrian Andres | Done |
| **TS-LP01** | T-11.1 | `[TS-LP01]` `[QA]` Cross-device responsive test | Probar la adaptabilidad en resoluciones móviles (393x852px), tablets y monitores de escritorio (1200px max-width). | 3 h | Aguirre Ramos, Eduardo Manuel | Done |

#### 5.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 se implementó la primera versión del Landing Page en el repositorio `Startup-Chapa/Landing-Page`: la estructura HTML, los estilos CSS responsive, los diccionarios de traducción en inglés y español y las imágenes de las secciones. En paralelo, en el repositorio `Startup-Chapa/project-report` se documentaron el wireframe y el mock-up del Landing Page (Capítulo IV) y la gestión del código fuente (Capítulo V), que sirvieron de base para la implementación. Los commits siguen la convención Conventional Commits descrita en la sección 5.1.2.

| Commit | Autor | Email | Fecha | Mensaje |
|---|---|---|---|---|
| `ef59cb5` | Adrian5102 | u202410084@upc.edu.pe | 2026-09-14 | feat: add info for BiciGo |
| `615a806` | Adrian5102 | u202410084@upc.edu.pe | 2026-09-14 | feat: add first version of Landing Page |
| `aeca1f3` | Adrian5102 | u202410084@upc.edu.pe | 2026-09-14 | feat: add index & css files |
| `ef218d4` | Eduardo Manuel Aguirre | enginedujob@gmail.com | 2026-08-30 | Initial commit |

![github-landing-commits](./Resources/chapter5/github-commits.png)

*Figura: historial de commits del repositorio Landing-Page en GitHub.*

#### 5.2.1.5. Execution Evidence for Sprint Review

El Landing Page de BiciGO está publicado y accesible en https://startup-chapa.github.io/Landing-Page/. La primera versión incluye las siguientes vistas:

- **Barra de navegación:** logotipo, enlaces a Home, About Us, Benefits, How does it work?, FAQs y Contact, selector de idioma EN/ES y botones Login y Sign Up.
- **Hero:** lema de la marca "MOVE | LIVE | LIMA", mensaje principal y botón de llamado a la acción *Get Started*.
- **Misión y visión:** textos de la propuesta de valor con fotografías de movilidad en Lima.
- **Beneficios:** seis tarjetas con los beneficios del servicio.
- **How does it work?:** explicación del recorrido del usuario, desde encontrar una bicicleta hasta finalizar el viaje.
- **Contacto:** formulario con nombre, teléfono, correo, tipo de usuario (estudiante, trabajador o ciudadano) y mensaje.
- **FAQs:** cinco preguntas frecuentes en formato acordeón, operables con el teclado.
- **Footer:** logotipo, íconos de redes sociales y aviso de derechos.

La interfaz está disponible en inglés (idioma por defecto) y en español latinoamericano, y se adapta a móvil y escritorio. En la verificación realizada, el ancho de la página coincide con el ancho de la pantalla tanto en 390 px como en 1440 px, es decir, sin desplazamiento horizontal.

**Vista de escritorio (1440 px)**

![landing-hero-desktop](./Resources/chapter5/hero-secction.png)

**Página completa en escritorio (1440 px)**

![landing-full-desktop](./Resources/chapter5/captura-completa-web.png)

**Página completa en móvil (390 px)**

![landing-full-mobile](./Resources/chapter5/captura-completa-mobile.png)

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

En el Sprint 1 no se implementaron Web Services. El alcance de este Sprint se limitó al Landing Page, tal como establece la primera entrega del trabajo final, por lo que no existen endpoints documentados con OpenAPI ni commits de documentación de API en este Sprint.

Los endpoints que se implementarán en los siguientes Sprints están especificados como Technical Stories en el Capítulo III (por ejemplo, `GET /api/coverage` para la consulta de zonas de cobertura). Su documentación con OpenAPI (Swagger) se presentará en esta sección a partir del Sprint en que se implementen los Web Services.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

En el Sprint 1 se desplegó el Landing Page en **GitHub Pages**, directamente desde el repositorio `Startup-Chapa/Landing-Page`. Como el Landing Page es un sitio estático (HTML, CSS, JavaScript y archivos JSON), no requiere una etapa de compilación, y la publicación se realiza a partir del contenido de la rama `main`.

Los pasos realizados fueron los siguientes:

1. Se creó el repositorio `Landing-Page` en la organización Startup-Chapa de GitHub.
2. Se subieron a la rama `main` el archivo `index.html`, la hoja de estilos `style.css`, la carpeta `assets/images` y los diccionarios de la carpeta `i18n`.
3. En la configuración del repositorio (*Settings > Pages*) se habilitó GitHub Pages con la publicación desde la rama `main`.
4. GitHub ejecutó el flujo `pages build and deployment`, que finalizó correctamente el 14/09/2026 a las 23:42 (GMT-5), con una duración de 38 segundos, para el commit `ef59cb5`.
5. Se verificó el acceso público al sitio en https://startup-chapa.github.io/Landing-Page/.

| Producto | Plataforma | URL | Estado |
|---|---|---|---|
| Landing Page | GitHub Pages | https://startup-chapa.github.io/Landing-Page/ | Desplegado |
| Web Applications | Por definir (sección 5.1.4) | Sin desplegar en el Sprint 1 | No incluido en el alcance |
| Web Services | Por definir (sección 5.1.4) | Sin desplegar en el Sprint 1 | No incluido en el alcance |

![github-landing-actions](./Resources/chapter5/github-actions.png)

*Figura: ejecución del flujo pages build and deployment en GitHub Actions.*

#### 5.2.1.8. Team Collaboration Insights during Sprint

Las actividades del Sprint 1 se organizaron con el flujo GitFlow descrito en la sección 5.1.2: el trabajo del informe se realizó en ramas `feature/*` creadas a partir de `develop` e integradas mediante Pull Requests. La implementación del Landing Page se realizó en el repositorio `Landing-Page`. La siguiente tabla resume los commits de cada integrante, sin contar los commits de fusión (*merge*), en la rama `develop` al cierre de este informe.

| Integrante | Usuario de GitHub | Commits en Landing-Page | Commits en project-report |
|---|---|:---:|:---:|
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | 1 | 9 |
| Armestar Felipa, Adrian Andres | Adrian5102 | 3 | 18 |
| Ayllon Pauccar, Juan David | JuanDPAUC | 0 | 7 |
| Franco del Carpio, José María | VoltTrd | 0 | 1 |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | 0 | 4 |

### 5.2.2. Sprint 2

El Sprint 2 corresponde al primer incremento integrado de la **Frontend Web Application de BiciGO**. Como referencia se utilizan el Product Backlog y los escenarios de aceptación actualizados del Capítulo III, la guía de estilos, los wireframes y mock-ups del Capítulo IV y las evidencias de código disponibles en el repositorio `Startup-Chapa/frontend-bicigo`.

El alcance real debe documentarse distinguiendo entre **interfaz integrada**, **flujo simulado** y **funcionalidad productiva**. Las pruebas locales con JSON Server o `localStorage` no demuestran por sí mismas una integración con el backend real.

#### 5.2.2.1. Sprint Planning 2

**Sprint Planning Background**

| Campo | Registro de Sprint 2 |
|---|---|
| Sprint # | Sprint 2 |
| Fecha de planificación | 28/09/2026, **fecha propuesta en el registro anterior; pendiente de confirmar** |
| Hora | 20:00–21:00, hora de Lima, **referencia propuesta** |
| Modalidad | Reunión virtual |
| Preparado por | Chapa Technologies / Startup-Chapa |
| Participantes | Aguirre Ramos, Eduardo Manuel; Armestar Felipa, Adrian Andres; Ayllon Pauccar, Juan David; Franco del Carpio, José María; Velasquez Velasquez, Rodrigo |
| Sprint 1 Review Summary | Se elaboró y publicó la primera versión de la Landing Page, con estructura responsive e internacionalización. |
| Sprint 1 Retrospective Summary | Se propuso mantener la asignación por responsables, actualizar el tablero y documentar mejor los commits y las evidencias individuales. Los acuerdos específicos deben validarse con el acta o tablero. |

**Sprint Goal & User Stories**

*Our focus is on integrating the first navigable version of the BiciGO Frontend Web Application using the user flows and interface guidelines defined in Chapters III and IV. We believe it delivers a coherent demonstration of account access, bicycle and station consultation, trip information, subscription plans and incident management to prospective users and operators. This will be confirmed when the integrated SPA can be executed, its main routes and validations can be demonstrated, and the team clearly documents which interactions use mock data or local persistence and which requirements remain pending.*

Las **15 User Stories** consignadas en el backlog anterior se mantienen como **selección originalmente planificada**, hasta que el equipo confirme formalmente si hubo cambios de alcance. La disponibilidad de un módulo integrado no demuestra automáticamente el cumplimiento de todos sus escenarios Given–When–Then.

| Indicador | Valor y criterio |
|---|---|
| Selected User Stories | IAM: US-01, US-02, US-03; Fleet: US-07, US-08, US-09; Trip: US-11, US-13, US-15; Billing: US-16, US-17, US-19; Maintenance: US-26, US-29, US-33. |
| Tareas transversales | T2-16 integración; T2-17 pruebas de interfaces y responsive; T2-18 publicación del frontend. |
| Suma de SP de la selección original con la línea base actualizada | **56 SP**, recalculados según las estimaciones actuales de **3.3 Product Backlog**; reemplazan la suma anterior de 30 SP, sin afirmar que sean velocidad real. |
| Estimación de tareas | **70 h**, correspondientes a 18 tareas; las horas son esfuerzo estimado y no una conversión de SP. |
| Velocidad real | **No determinada**: requiere el resultado de cada historia frente a sus criterios de aceptación y Definition of Done. |
| Alcance técnico | SPA Vue con integración de módulos y servicios de demostración. La API REST de producción permanece en una iteración posterior. |

**Correspondencia de estimaciones con el Capítulo III**

| Bounded Context | Story ID | Historia | SP del Product Backlog |
|---|---|---|---:|
| IAM | US-01 | Registro de usuario | 3 |
| IAM | US-02 | Inicio de sesión | 3 |
| IAM | US-03 | Recuperación de contraseña | 3 |
| Fleet & Station Management | US-07 | Visualización de bicicletas cercanas | 5 |
| Fleet & Station Management | US-08 | Consulta de información de bicicleta | 3 |
| Fleet & Station Management | US-09 | Búsqueda de bicicletas por zona | 3 |
| Trip Management | US-11 | Inicio de alquiler | 5 |
| Trip Management | US-13 | Consulta del viaje activo | 3 |
| Trip Management | US-15 | Finalización de alquiler | 5 |
| Billing & Subscriptions | US-16 | Registro de método de pago | 5 |
| Billing & Subscriptions | US-17 | Consulta de tarifa | 2 |
| Billing & Subscriptions | US-19 | Suscripción a plan mensual | 5 |
| Maintenance | US-26 | Reporte de bicicleta dañada | 3 |
| Maintenance | US-29 | Seguimiento de incidencias | 3 |
| Maintenance | US-33 | Gestión de incidencias de bicicletas | 5 |
| **Total** | **15 US** | **Selección originalmente planificada** | **56** |

**Observación de alcance.** Los módulos implementados también contienen vistas relacionadas con otras historias del Capítulo III, como consulta de perfil (US-21), historial de viajes (US-23), detalle de viaje (US-24) y administración de flota (US-31/US-32). Estas funcionalidades pueden mencionarse como evidencia adicional, **pero no se suman retroactivamente** a la velocidad del Sprint 2 sin una actualización aprobada del Sprint Backlog.

#### 5.2.2.2. Aspect Leaders and Collaborators

Para el Sprint 2 se organizó el desarrollo en cinco Bounded Contexts. Esta división facilita la identificación de responsables de implementación y permite integrar funcionalidades sobre una estructura de navegación compartida. Los Epics del Capítulo III no deben confundirse con los Bounded Contexts: un mismo contexto puede implementar historias pertenecientes a más de un Epic, como sucede con Maintenance (EP-06 y EP-07).

| Team Member | GitHub Username | IAM | Trip Management | Billing & Subscriptions | Fleet & Station Management | Maintenance |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Armestar Felipa, Adrian Andres | Adrian5102 | L | C | C | C | C |
| Franco del Carpio, José María | VoltTrd | C | L | C | C | C |
| Ayllon Pauccar, Juan David | JuanDPAUC | C | C | L | C | C |
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | C | C | C | L | C |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | C | C | C | C | L |

*L = Leader; C = Collaborator. Esta matriz refleja la asignación documentada y no constituye por sí misma un conteo de commits ni una validación del trabajo completado.*

#### 5.2.2.3. Sprint Backlog 2

El backlog organiza las tareas inicialmente asociadas a las 15 historias seleccionadas, más tres actividades transversales. El tablero de seguimiento se encuentra en [Trello — Sprint 2 Web Application](https://trello.com/invite/b/6ac5b1a35529b83a03b51a0b/ATTI93c275e0a7f8461177850a9425f1680415930B03/sprint-2-web-application).

![Tablero Trello de Sprint 2](./Resources/chapter5/trello2.png)

*Figura: captura del tablero de Sprint 2. Sus estados deben contrastarse con la versión actual del tablero.*

La columna **Revisión documental** de la tabla siguiente refleja lo que puede inferirse de la documentación del repositorio. **No reemplaza el estado oficial en Trello** ni equivale a la aceptación formal de cada User Story.

| Story ID | Task ID | Microtarea | Estimación | Responsable | Revisión documental |
|---|---|---|---:|---|---|
| US-01 | T2-01 | Implement Register View | 3 h | Adrian Armestar | Vista de registro documentada; flujo local de demostración |
| US-02 | T2-02 | Implement Login View | 3 h | Adrian Armestar | Vista y sesión simulada documentadas |
| US-03 | T2-03 | Implement Password Recovery | 3 h | Adrian Armestar | Recuperación de prueba; envío real no acreditado |
| US-07 | T2-04 | Implement Bicycle Map | 5 h | Eduardo Aguirre | Falta evidenciar mapa con bicicletas cercanas al usuario |
| US-08 | T2-05 | Implement Bicycle Detail | 3 h | Eduardo Aguirre | Fleet consulta bicicletas; validar detalle y criterios de US-08 |
| US-09 | T2-06 | Implement Zone Search | 3 h | Eduardo Aguirre | Falta evidenciar búsqueda por zona de usuario |
| US-11 | T2-07 | Implement Start Trip | 5 h | José María Franco | No se acredita inicio de alquiler; Trip documenta historial |
| US-13 | T2-08 | Implement Active Trip | 5 h | José María Franco | No se acredita vista o estado de viaje activo |
| US-15 | T2-09 | Implement Finish Trip | 5 h | José María Franco | No se acredita finalización de alquiler |
| US-16 | T2-10 | Implement Payment Method | 3 h | Juan David Ayllon | No se acredita registro de un método de pago real o simulado |
| US-17 | T2-11 | Implement Pricing View | 3 h | Juan David Ayllon | Existen vistas de planes; confirmar tarifa por alquiler |
| US-19 | T2-12 | Implement Subscription View | 5 h | Juan David Ayllon | Selección y compra simulada de plan documentadas |
| US-26 | T2-13 | Implement Damage Report | 3 h | Rodrigo Velasquez | Reporte de Maintenance en modo demo local |
| US-29 | T2-14 | Implement Incident Tracking | 5 h | Rodrigo Velasquez | Consulta de reportes demo; comprobar estados de incidencias |
| US-33 | T2-15 | Implement Incident Management | 5 h | Rodrigo Velasquez | Gestión local para rol de operador/administrador simulado |
| Transversal | T2-16 | Integrate Frontend | 5 h | Equipo completo | Integración modular documentada en `develop` |
| Transversal | T2-17 | Responsive Review | 3 h | Equipo completo | Pruebas de 390, 768 y 1440 px descritas en README de Maintenance; adjuntar resultados de ejecución |
| Transversal | T2-18 | Deploy Frontend | 3 h | Equipo completo | Capturas de publicación Firebase incluidas; comprobar la versión accesible |
| **Total** | **18 tareas** | | **70 h** | | **Pendiente de cierre validado** |

**Criterio para el cierre.** Cada historia solo debe pasar a `Done` cuando el equipo pueda demostrar todos los escenarios comprometidos para ese incremento o haya aprobado formalmente un alcance reducido. Los estados `To-do`, `In-Process`, `To-Review` y `Done` deben actualizarse desde el tablero real; aquí no se asignan estados inventados. Un mockup del Capítulo IV sirve como referencia visual, pero no equivale a una captura de ejecución de la aplicación.

#### 5.2.2.4. Development Evidence for Sprint Review

El desarrollo del Sprint 2 se documenta en el repositorio [Startup-Chapa/frontend-bicigo](https://github.com/Startup-Chapa/frontend-bicigo). La aplicación integrada contiene rutas y componentes de IAM, Trip Management, Billing & Subscriptions, Fleet & Station Management y Maintenance, además de un router, layout, cliente HTTP y estado compartidos.

| Bounded Context | Rama de desarrollo | Evidencia funcional identificada | Limitación relevante |
|---|---|---|---|
| IAM | `feature/iam` | Login, registro, perfil, sesión y recuperación de prueba | Autenticación y recuperación simuladas |
| Trip Management | `feature/trip-management` | Consulta del historial de viajes y acceso al reporte de incidencias desde un viaje | Inicio, viaje activo y cierre de alquiler no acreditados por el README |
| Billing & Subscriptions | `feature/billing-subscriptions` | Planes, selección y compra simulada de suscripción | No existe evidencia de pasarela de pagos productiva |
| Fleet & Station Management | `feature/fleet-station-management` | Gestión y consulta de estaciones y bicicletas mediante API local | No se demuestra por sí sola la geolocalización de bicicletas cercanas |
| Maintenance | `feature/maintenance` | Reportes, gestión administrativa y transiciones de estado de bicicleta en demo | Uso de `localStorage` sin contratos API productivos confirmados |

El archivo `src/router.js` usa `createWebHashHistory` para integrar la navegación y las rutas de los contextos; `src/main.js` registra Pinia, Vue Router, `vue-i18n` y PrimeVue. El README explica que parte de la integración se realizó por selección y combinación de archivos, de modo que las estadísticas de Pull Requests no representan toda la integración efectuada.

**Fuente de verificación técnica:** [README de integración](https://github.com/Startup-Chapa/frontend-bicigo/blob/develop/README.md), [Router de la aplicación](https://github.com/Startup-Chapa/frontend-bicigo/blob/develop/src/router.js), [README de Maintenance](https://github.com/Startup-Chapa/frontend-bicigo/blob/develop/src/maintenance/README.md).

**Historial aportado para la revisión inicial (instantánea de `develop`)**

La tabla conserva los mensajes y fechas registrados previamente en el informe. Las fechas de esta instantánea pertenecen al período **27/09/2026–07/10/2026**; no sustituyen un historial completo ni representan necesariamente el estado del repositorio en la última fecha de edición del informe. Como el extracto proporcionado carece de códigos SHA y cuerpos, estos datos permanecen identificados como no proporcionados, sin rellenarlos arbitrariamente.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on | GitHub User |
|---|---|---|---|---|---|---|
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | fix: modify db.json | No proporcionado | 07/10/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | Merge branch 'develop' of https://github.com/Startup-Chapa/frontend-bicigo into develop | No proporcionado | 07/10/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | Refactor JSON structure in db.json | No proporcionado | 07/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | Change localStorage key from 'bicigo_user' to 'users' | No proporcionado | 07/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | Merge branch 'develop' of https://github.com/Startup-Chapa/frontend-bicigo into develop | No proporcionado | 07/10/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | db.json | No proporcionado | 06/10/2026 | VoltTrd |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat: integrate BiciGO frontend modules | No proporcionado | 06/10/2026 | Rodrigov233 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat:add configuration to the page | No proporcionado | 06/10/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | Merge pull request #2 from Startup-Chapa/feature/iam | No proporcionado | 06/10/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add forgot password view | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add final details for i18n | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): fixed great part of iam | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): trying to fix everything pls maybe hopefully | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): update layout | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | fix iam requirements | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add iam routes | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add authentication section component | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add reset password view | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add forgot password view | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add register view | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add login view | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add pinia start | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add i18n start | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add iam store | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add mock api for iam | No proporcionado | 02/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add user assembler | No proporcionado | 01/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add iam interceptor | No proporcionado | 01/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add iam storage | No proporcionado | 01/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat(iam): add user entity | No proporcionado | 01/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat: add base entity | No proporcionado | 01/10/2026 | Adrian5102 |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat:add shared context to src | No proporcionado | 30/09/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | `develop` | No proporcionado | feat:initial commit | No proporcionado | 27/09/2026 | TheEngineEdu |

El extracto original tiene **32 entradas**, incluidas **3 entradas de fusión**. La confirmación exacta de autoría, SHA y fecha de cada commit requiere consultar el historial completo, filtrando por el rango de Sprint y diferenciando commits propios de merges.

**GitHub Pulse: actividad del 30/09/2026 al 07/10/2026 (captura histórica)**

| Indicador de la captura | Valor |
|---|---:|
| Autores activos | 5 |
| Commits en todas las ramas | 62 |
| Commits en `main` | 2 |
| Pull Requests fusionados | 2 |
| Pull Requests abiertos | 0 |
| Archivos modificados en `main` | 14 |
| Líneas añadidas en `main` | 632 |
| Líneas eliminadas en `main` | 0 |

![GitHub Pulse - actividad de Sprint 2](./Resources/chapter5/pulse.png)

*Figura: GitHub Pulse del período indicado. Incluye los Pull Requests #1 (Trip Management) y #2 (IAM) fusionados, según la captura del informe.*

Estos datos **no deben presentarse como resultado final de todo el Sprint 2** si el equipo continuó trabajando después del 07/10/2026. Es necesario adjuntar, al cierre, una captura con el rango completo acordado para la evaluación.

#### 5.2.2.5. Execution Evidence for Sprint Review

Las evidencias de ejecución deben mostrar pantallas **reales de la SPA** y relacionarse con las User Stories y mockups de los Capítulos III y IV. Se conserva la estructura de archivos de imágenes existente, pero se corrige la asociación de contextos: la pantalla de perfil pertenece a gestión de cuenta y la pantalla de suscripciones no corresponde a Trip Management.

**Identity & Access Management (IAM)**

![Inicio de sesión](./Resources/chapter5/evidencia-bicigo/login-evidencia.png)

*Figura: vista de login (US-02). Comparar las validaciones de credenciales con los escenarios del Capítulo III; la autenticación actual es de demostración.*

![Registro de usuario](./Resources/chapter5/evidencia-bicigo/signup-evidencia.png)

*Figura: vista de registro (US-01); verificar campos obligatorios y prevención de duplicados con datos de prueba.*

![Perfil del usuario](./Resources/chapter5/evidencia-bicigo/profile.png)

*Figura: perfil (US-21, funcionalidad adicional a las 15 historias originalmente seleccionadas).* 

**Fleet & Station Management**

![Dashboard](./Resources/chapter5/evidencia-bicigo/dashboard.png)

*Figura: dashboard integrado; sirve como evidencia de navegación, pero no prueba geolocalización o estados en tiempo real.*

![Consulta de bicicletas](./Resources/chapter5/evidencia-bicigo/bycicles.png)

*Figura: vista de bicicletas. Contrastar sus campos con US-08 y añadir una captura específica si existe un mapa para US-07 o una búsqueda para US-09.*

**Trip Management**

El repositorio documenta una vista de historial y la navegación a reportes desde un viaje. **En el material adjunto no aparece una captura inequívoca** del inicio de alquiler (US-11), del viaje activo (US-13) o de su finalización (US-15). Antes de marcarlas `Done`, se requieren evidencias de esas pantallas o una replanificación documentada. Para el historial, puede añadirse una captura de `/#/app/trips` (US-23), indicando que es trabajo adicional al alcance inicial.

**Billing & Subscriptions**

![Planes y suscripciones](./Resources/chapter5/evidencia-bicigo/suscriptions.png)

*Figura: consulta de planes y suscripción simulada (US-19). No equivale a un pago procesado por pasarela real.*

![Vista de facturación](./Resources/chapter5/evidencia-bicigo/billing.png)

*Figura: vista de Billing. La captura por sí sola no confirma US-16 ni el cálculo de la tarifa de US-17.*

**Maintenance**

![Reporte de incidencia](./Resources/chapter5/evidencia-bicigo/report.png)

*Figura: formulario para reportar una bicicleta (US-26). En la implementación de demostración, los datos de Maintenance se mantienen mediante `localStorage`.*

Para completar las evidencias US-29 y US-33, agregar capturas de la consulta de incidencias y de la vista `/#/maintenance/management` utilizando un usuario operador de prueba. Una captura del cambio de estado `AVAILABLE → MAINTENANCE → AVAILABLE` debe identificarse expresamente como una simulación y no como una actualización de flota productiva.

**Video de ejecución**

Se debe incorporar un video que muestre, de manera continua, el recorrido por IAM, Fleet, Trip, Billing y Maintenance, indicando qué funcionalidades dependen de API simulada, cuáles usan almacenamiento local y cuáles están pendientes de integración. El enlace y el intervalo de tiempo del video **no figuran aún en el material recibido**:

```text
Microsoft Stream: PENDIENTE DE ENLACE
Minutos de demostración por contexto: PENDIENTES
```

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

El Sprint 2 se centra en la Frontend Web Application. El entorno local utiliza JSON Server para ofrecer recursos de prueba mediante rutas bajo `/api/v1` y variables de entorno del frontend. Este mecanismo permite desarrollar y evaluar flujos sin depender del backend final. **No debe presentarse JSON Server como implementación de los Web Services productivos exigidos por las Technical Stories.**

En el Capítulo III se especifican Technical Stories de registro, login, flota, viajes, pagos e incidencias. La implementación y documentación OpenAPI/Swagger de esos endpoints corresponde a la iteración de backend que corresponda. Por ello, no se adjuntan aquí contratos OpenAPI atribuidos a servicios todavía no confirmados.

| Recurso | Estado documentado en Sprint 2 | Próximo paso |
|---|---|---|
| JSON Server / API de desarrollo | Disponible en desarrollo con datos de prueba | Verificar rutas y contratos de cada contexto |
| IAM | Sesión y recuperación de prueba | Conectar autenticación, autorización y recuperación reales |
| Billing | Compra simulada de planes | Integrar reglas de pago y pasarela verificada |
| Maintenance | Modo demo local; endpoints definitivos sin confirmar | Definir contrato y trasladar persistencia al backend |
| Fleet y Trip | Consumos y flujos parciales con API local | Vincular casos de uso y estados de alquiler con API definitiva |

Como evidencia complementaria se pueden enlazar `server/routes.json`, el archivo de datos de desarrollo y el README del proyecto, pero deben etiquetarse como **mock API** y no como Swagger de producción.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

En el informe se documenta la publicación de la versión frontend mediante **Firebase Hosting**. El procedimiento descrito se basa en un build de Vite y la subida de los archivos estáticos del directorio `dist`. El repositorio confirma que `firebase.json` configura `dist` como directorio público; el router implementa `createWebHashHistory`.

**Procedimiento registrado**

1. Preparar dependencias del proyecto y ejecutar `npm run build`.
2. Verificar que Vite genera los archivos de producción dentro de `dist`.
3. Autenticarse en Firebase CLI con `firebase login`.
4. Configurar Hosting para publicar `dist` y conservar el `index.html` generado.
5. Ejecutar `firebase deploy --only hosting`.
6. Validar el acceso por HTTPS y comprobar navegación, recursos estáticos y comportamiento en móvil y escritorio.

```bash
npm install
npm run build
firebase login
firebase deploy --only hosting
```

| Producto | Plataforma | URL o acceso | Estado de evidencia |
|---|---|---|---|
| Landing Page | GitHub Pages | https://startup-chapa.github.io/Landing-Page/ | Publicación documentada en Sprint 1 |
| Frontend Web Application | Firebase Hosting | https://example-pro-d6e84.web.app | URL reportada en captura del informe; **revalidar acceso y versión publicada** |
| API local de desarrollo | JSON Server | `http://127.0.0.1:3000/api/v1` | Solo para desarrollo; no accesible públicamente por estar en localhost |
| RESTful Web Services productivos | Pendiente | No disponible en la evidencia del Sprint 2 | No incluidos en el incremento actual |

**Evidencia del despliegue registrada por el equipo**

![Instalación e inicio de sesión en Firebase CLI](./Resources/chapter5/evidence5.jpeg)

*Figura: instalación y autenticación con Firebase CLI.*

![Inicio de compilación](./Resources/chapter5/evidence4.jpeg)

*Figura: autenticación y comando de compilación del frontend.*

![Inicialización de Firebase Hosting](./Resources/chapter5/evidence3.jpeg)

*Figura: generación del build e inicialización de Firebase Hosting.*

![Configuración de Hosting](./Resources/chapter5/evidence2.jpeg)

*Figura: selección de proyecto Firebase y directorio público `dist`.*

![Publicación del frontend](./Resources/chapter5/evidence1.jpeg)

*Figura: evidencia reportada del resultado de `firebase deploy --only hosting`.*

**Verificaciones pendientes.** La configuración de Hosting en el repositorio no agrega rewrites para rutas de SPA; por eso resulta relevante documentar que el frontend utiliza navegación hash. Además, el despliegue estático por sí solo no publica la API local ni valida compras, ubicación o autorizaciones productivas. Se debe comprobar desde una ventana privada y un dispositivo ajeno al equipo de desarrollo qué vistas funcionan con datos de producción y cuáles únicamente con datos simulados.

#### 5.2.2.8. Team Collaboration Insights during Sprint

La coordinación del equipo se distribuyó por cinco Bounded Contexts y se complementó con actividades compartidas de integración, verificación y documentación. La matriz de responsabilidades de 5.2.2.2 identifica liderazgo funcional; la actividad de GitHub presenta evidencia de contribuciones, pero debe interpretarse en función de la rama y el período observados.

| Integrante | GitHub Username | Contexto liderado | Rama relacionada |
|---|---|---|---|
| Adrian Andres Armestar Felipa | Adrian5102 | IAM | `feature/iam` |
| José María Franco del Carpio | VoltTrd | Trip Management | `feature/trip-management` |
| Juan David Ayllon Pauccar | JuanDPAUC | Billing & Subscriptions | `feature/billing-subscriptions` |
| Eduardo Manuel Aguirre Ramos | TheEngineEdu | Fleet & Station Management | `feature/fleet-station-management` |
| Rodrigo Velasquez Velasquez | Rodrigov233 | Maintenance | `feature/maintenance` |

**GitHub Contributors**

![GitHub Contributors: rama main](./Resources/chapter5/contributors.png)

*Figura: Contributors correspondiente a la rama `main` y al filtro de tres meses de la captura proporcionada, excluyendo commits de fusión.*

| Integrante visible en la captura | Usuario | Commits mostrados en `main` | Líneas añadidas | Líneas eliminadas |
|---|---|---:|---:|---:|
| Eduardo Manuel Aguirre Ramos | TheEngineEdu | 2 | 714 | 0 |
| José María Franco del Carpio | VoltTrd | 1 | 418 | 0 |

El panel de Contributors **no contabiliza necesariamente la actividad de las ramas `feature/*` y `develop`**. No corresponde registrar cero contribuciones para los demás miembros solo porque no aparezcan en esta captura. Del mismo modo, la captura de Pulse (5 autores y 62 commits en todas las ramas entre el 30/09 y el 07/10) no es directamente comparable con Contributors, porque mide otro conjunto de datos.

Para una evaluación completa de la colaboración se recomienda adjuntar una tabla de commits y Pull Requests filtrados por los límites reales del Sprint, con autor, rama de origen, SHA, fecha y referencia al aspecto desarrollado. Las cifras deberán actualizarse al cierre, sin inventar historiales ni atribuir aportes sin evidencia.

### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3

El Sprint 3 corresponde al primer incremento de backend de BiciGO: la implementación de los **RESTful Web Services** en el repositorio [`Startup-Chapa/backend-bicigo`](https://github.com/Startup-Chapa/backend-bicigo), una API REST desarrollada con **ASP.NET Core (.NET 10)**, **Entity Framework Core 10** y **MySQL**, organizada por **Bounded Contexts** (IAM, Trip, Billing, Fleet & Station Management, Maintenance y Shared) con capas Domain, Application, Infrastructure e Interfaces (REST). Los contratos se exponen mediante OpenAPI 3.1.1 con la interfaz **Scalar** en el entorno local `http://localhost:5267`.

**Sprint Planning Background**

| Campo | Registro de Sprint 3 |
|---|---|
| Sprint # | Sprint 3 |
| Date | 09/11/2026 (**propuesta original, por confirmar**) |
| Time | 20:00–21:00, hora de Lima (**propuesta**) |
| Location | Reunión virtual |
| Prepared By | Aguirre Ramos, Eduardo Manuel  |
| Attendees | Aguirre Ramos, Eduardo Manuel; Armestar Felipa, Adrian Andres; Ayllon Pauccar, Juan David; Franco del Carpio, José María; Velasquez Velasquez, Rodrigo |
| Sprint 2 Review Summary | Se integró y publicó la primera versión navegable de la Frontend Web Application con módulos por Bounded Context, API simulada (JSON Server) y Firebase Hosting. Quedaron pendientes de validar evidencias de algunos flujos (inicio, viaje activo y cierre de alquiler; método de pago). |
| Sprint 2 Retrospective Summary | Se acordó trasladar la lógica al backend real organizado por Bounded Contexts, asignar un líder por contexto, versionar la API bajo el prefijo `/api/v1` y documentar los contratos con OpenAPI antes de reintegrar el frontend. |

**Sprint Goal & User Stories**

*Our focus is on implementing and connecting the backend services required by BiciGO's priority user journeys. We believe it will replace key simulated operations with verifiable RESTful endpoints and allow the frontend and backend to work as a consistent application. This will be confirmed when the selected Technical Stories meet their acceptance criteria, API contracts are documented, and end-to-end scenarios can be demonstrated.*

| Campo | Situación |
|---|---|
| Selected Technical Stories | IAM: TS-15 (con cobertura parcial de TS-01). Trip: TS-08, TS-09, TS-10, TS-11. Billing: TS-12, TS-13, TS-14. Fleet: TS-05, TS-06. Maintenance: TS-17, TS-18, TS-19. Transversal: persistencia compartida, seeder y documentación OpenAPI (TS-SH01) y despliegue del backend en Azure App Service (TS-SH02). |
| Cobertura parcial | TS-02, TS-03 y TS-04 (login, recuperación y verificación) no cuentan con endpoints de autenticación dedicados; el registro se expone como `POST /api/v1/users` y el acceso por correo como `GET /api/v1/users?email=`. Su cierre se plantea para una iteración posterior. |
| Historias no incluidas | TS-07 (Search Coverage Zone) y TS-20 (Get Dashboard Metrics) quedan fuera del alcance del Sprint 3. |
| Sum of Story Points | 41 SP de Technical Stories + 8 SP del trabajo transversal (Shared y despliegue en Azure) = **49 SP** (escala 1, 2, 3 y 5). |
| Task Estimation | **67 h**, correspondientes a 21 microtareas. |
| Sprint 3 Velocity | Pendiente de validar contra los criterios de aceptación de cada Technical Story. |

**Distribución estimada de Story Points**

| Story Id | Story Title | Story Points |
|---|---|---:|
| TS-05 | Get Nearby Bikes (Fleet) | 3 |
| TS-06 | Get Bike Detail (Fleet) | 2 |
| TS-08 | Start Rental (Trip) | 5 |
| TS-09 | Unlock Bike (Trip) | 3 |
| TS-10 | Get Active Rental (Trip) | 2 |
| TS-11 | Finish Rental (Trip) | 5 |
| TS-12 | Register Payment Method (Billing) | 3 |
| TS-13 | Process Rental Payment (Billing) | 5 |
| TS-14 | Manage Subscription (Billing) | 3 |
| TS-15 | Get User Profile (IAM) | 2 |
| TS-17 | Create Incident (Maintenance) | 3 |
| TS-18 | Get Incident Status (Maintenance) | 2 |
| TS-19 | Manage Bike Status (Maintenance) | 3 |
| TS-SH01 | Persistencia compartida, seeder y OpenAPI (transversal) | 5 |
| TS-SH02 | Deploy Backend to Azure App Service (transversal) | 3 |
| **Total** | **13 Technical Stories + 2 transversales** | **49** |

#### 5.2.3.2. Aspect Leaders and Collaborators

La organización del Sprint 3 se encuentra basada en los cinco Bounded Contexts definidos durante el diseño de arquitectura.

Cada integrante lidera un contexto y participa como colaborador en los demás. Respecto al Sprint 2, Fleet y Maintenance rotaron **intencionalmente** entre Eduardo Aguirre y Rodrigo Velasquez: Rodrigo asume Fleet & Station Management y Eduardo asume Maintenance. El cambio fue acordado en la planificación para repartir el conocimiento de la capa de datos, ya que Fleet administra los agregados de bicicletas y estaciones, y Maintenance registra reportes e historial de estados sobre esas mismas unidades. El trabajo transversal del contexto Shared (persistencia, seeder y OpenAPI) se distribuyó entre todo el equipo según el backlog.

| Team Member | GitHub Username | IAM | Trip Management | Billing & Subscriptions | Fleet & Station Management | Maintenance |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Armestar Felipa, Adrian Andres | Adrian5102 | L | C | C | C | C |
| Franco del Carpio, José María | VoltTrd | C | L | C | C | C |
| Ayllon Pauccar, Juan David | JuanDPAUC | C | C | L | C | C |
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | C | C | C | C | L |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | C | C | C | L | C |

**L:** Leader  
**C:** Collaborator

La distribución permite implementar cada contexto de forma paralela sobre el repositorio `backend-bicigo` y luego exponer los recursos en una API común bajo el prefijo `/api/v1`.

#### 5.2.3.3. Sprint Backlog 3

El backlog organiza 21 microtareas agrupadas por Bounded Context y actividades transversales, con una estimación total de **67 horas**. Las tareas siguen la convención `T3-XX` y se asocian a las Technical Stories del Capítulo III.

**Trello del Sprint 3**

![Tablero Trello de Sprint 3](./Resources/chapter5/trello3.png)

[Sprint 3 — Trello](https://trello.com/invite/b/6af3d267ba7a4372b40bbdd6/ATTI31ef73f3a471df4c015b5d06485dd09712588AB8/sprint-3)



**Sprint #: Sprint 3**

| Epic / Story ID | Task ID | Título de la Microtarea | Descripción y Alcance Técnico | Estimación (Horas) | Asignado a | Estado |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **TS-SH01** | T3-01 | Solución y estructura por Bounded Contexts | Crear la solución .NET 10 con las carpetas `Iam`, `Trip`, `Billing`, `Fleet`, `Maintenance` y `Shared`, y registrar los servicios de cada contexto en `Program.cs`. | 3 h | Equipo | Done |
| **TS-SH01** | T3-02 | AppDbContext MySQL y repositorios base | Configurar `AppDbContext` con MySQL (`MySql.EntityFrameworkCore`), `UnitOfWork`, `BaseRepository` y `AuditableEntityInterceptor`. | 3 h | Equipo | Done |
| **TS-SH01** | T3-03 | Seeder y tablas normalizadas | Implementar `DatabaseSeeder` y la creación idempotente de `plan_features`, `user_notifications`, `bicycle_assignments`, `trip_users`, `trip_route_points`, `trip_photo_evidences` y `maintenance_status_histories`. | 3 h | Equipo | Done |
| **TS-SH01** | T3-04 | OpenAPI 3.1.1 y Scalar | Habilitar `AddOpenApi`/`MapOpenApi` y `MapScalarApiReference` para documentar y explorar la API en el entorno local. | 2 h | Equipo | Done |
| **TS-15** | T3-05 | Dominio y aplicación de Users | Modelar el agregado `User` con sus comandos y consultas (registro, consulta por correo), su repositorio y los servicios de aplicación. | 3 h | Armestar Felipa, Adrian Andres | Done |
| **TS-15** | T3-06 | Users REST: CRUD y PATCH de perfil | Exponer `POST /api/v1/users` (201/400/409), `GET /api/v1/users?email=`, `GET /{id}`, `PATCH /{id}` (perfil, plan y balance) y `DELETE /{id}` con assemblers. | 3 h | Armestar Felipa, Adrian Andres | Done |
| **TS-15** | T3-07 | UserNotifications REST | Implementar `GET`/`POST /api/v1/user-notifications` y `PATCH /{id}/read` para las notificaciones del usuario. | 3 h | Armestar Felipa, Adrian Andres | Done |
| **TS-08** | T3-08 | Dominio y persistencia de Trips | Modelar el agregado `Trip` con sus estados, comandos y consultas, y su repositorio EFC. | 4 h | Franco del Carpio, José María | Done |
| **TS-08/10/11** | T3-09 | Trips REST: ciclo de alquiler | Exponer `POST /api/v1/trips` (inicio), `GET /{id}` (consulta), `PUT /{id}` (actualización y cierre), `DELETE /{id}` y el listado `GET /api/v1/trips`. | 4 h | Franco del Carpio, José María | Done |
| **TS-10** | T3-10 | TripUsers REST | Implementar `GET`/`POST /api/v1/trip-users` y `GET /{id}` para asociar usuarios al viaje. | 2 h | Franco del Carpio, José María | Done |
| **TS-11** | T3-11 | Route points y evidencias fotográficas | Implementar `api/v1/trip-route-points` y `api/v1/trip-photo-evidences` (consulta y registro). | 2 h | Franco del Carpio, José María | Done |
| **TS-09** | T3-12 | QrValidations REST | Implementar `GET`/`POST /api/v1/qr-validations` y `GET /{id}` para la validación QR del desbloqueo del alquiler vigente. | 3 h | Franco del Carpio, José María | Done |
| **TS-12** | T3-13 | PaymentMethods y Payments REST | Implementar `GET`/`POST /api/v1/payment-methods`, `GET/POST /api/v1/payments` y `GET /payments/{id}`. | 4 h | Ayllon Pauccar, Juan David | Done |
| **TS-14** | T3-14 | Plans, PlanFeatures y Subscriptions | Exponer `GET /api/v1/plans` y `GET /{id}`, `GET`/`POST /api/v1/plan-features` y `GET`/`POST /api/v1/subscriptions` (activación de plan). | 4 h | Ayllon Pauccar, Juan David | Done |
| **TS-05/06** | T3-15 | Bicycles REST y estados | Modelar el agregado `Bicycle` con el value object `BicycleStatus` y exponer `GET`/`POST`/`PUT`/`DELETE /api/v1/bicycles` (disponibilidad y detalle). | 4 h | Velasquez Velasquez, Rodrigo | Done |
| **TS-05** | T3-16 | BikePoints y BicycleAssignments | Implementar `GET`/`POST`/`PUT`/`DELETE /api/v1/bike-points` y `GET`/`POST /api/v1/bicycle-assignments` (ubicación y asignaciones). | 3 h | Velasquez Velasquez, Rodrigo | Done |
| **TS-17/18** | T3-17 | MaintenanceReports REST | Modelar el reporte de mantenimiento e implementar `GET`/`POST /api/v1/maintenance-reports` y `GET /{id}`. | 4 h | Aguirre Ramos, Eduardo Manuel | Done |
| **TS-19** | T3-18 | Cambio de estado e historial | Implementar `POST /api/v1/maintenance-reports/{bikeId}/status` y `GET`/`POST /api/v1/maintenance-status-histories` con el agregado `MaintenanceStatusHistory`. | 3 h | Aguirre Ramos, Eduardo Manuel | Done |
| **Transversal** | T3-19 | Pruebas locales de la API | Ejecutar la API con MySQL y verificar los contratos de cada contexto desde Scalar: al menos una respuesta exitosa y un caso de error por recurso. | 3 h | Equipo | To-Review |
| **Transversal** | T3-20 | Documentación del Sprint 3 en el informe | Redactar las secciones 5.2.3.1 a 5.2.3.8 y actualizar la tabla de repositorios de 5.1.2 con `backend-bicigo`. | 3 h | Aguirre Ramos, Eduardo Manuel | Done |
| **TS-SH02** | T3-21 | Despliegue del backend en Railway | Configurar el servicio `backend-bicigo` y la base MySQL gestionada en Railway (con volumen persistente), publicar la API desde GitHub mediante el Dockerfile del repositorio y registrar la URL pública verificada. | 4 h | Equipo | Done |

**Criterio para el cierre.** Una Technical Story solo pasa a `Done` cuando su recurso responde en el entorno local, el contrato figura en OpenAPI y sus escenarios se pueden reproducir contra la base MySQL con los datos del seeder. La cobertura parcial de autenticación (TS-02 a TS-04) queda fuera del cierre del Sprint 3. El despliegue del backend previsto en TS-SH02 se materializó en la plataforma **Railway**, en lugar del Azure App Service previsto inicialmente, y acreditó la URL pública del servicio (sección 5.2.3.7), por lo que T3-21 pasa a `Done`.

#### 5.2.3.4. Development Evidence for Sprint Review

El desarrollo se documenta en el repositorio [`Startup-Chapa/backend-bicigo`](https://github.com/Startup-Chapa/backend-bicigo). Cada contexto organiza sus capas como `Domain` (agregados, value objects, comandos y consultas), `Application` (servicios de comando y consulta), `Infrastructure` (repositorios EFC) e `Interfaces` (controllers, resources y assemblers REST), sobre el contexto `Shared`, que registra el `DbContext`, el unit of work y el seeder.

| Bounded Context | Carpeta | Recursos REST implementados | Agregados principales |
|---|---|---|---|
| IAM | `Iam/` | `users`, `user-notifications` | `User`, `UserNotification` |
| Trip Management | `Trip/` | `trips`, `trip-users`, `trip-route-points`, `trip-photo-evidences`, `qr-validations` | `Trip`, `TripUser`, `TripRoutePoint`, `TripPhotoEvidence`, `QrValidation` |
| Billing & Subscriptions | `Billing/` | `plans`, `plan-features`, `payments`, `payment-methods`, `subscriptions` | `Plan`, `Payment`, `Subscription` |
| Fleet & Station Management | `Fleet/` | `bicycles`, `bike-points`, `bicycle-assignments` | `Bicycle`, `BikePoint`, `BicycleAssignment` |
| Maintenance | `Maintenance/` | `maintenance-reports`, `maintenance-status-histories` | `MaintenanceReport`, `MaintenanceStatusHistory` |

`Program.cs` registra los servicios de cada contexto, configura MySQL mediante la cadena `DefaultConnection` y, al arrancar, ejecuta `EnsureCreated`, crea las siete tablas normalizadas con `CREATE TABLE IF NOT EXISTS` y aplica el `DatabaseSeeder`.

![Documentación Swagger del backend biciGO](./Resources/chapter5/backend-swagger-sprint3.png)

*Figura: documentación OpenAPI 3.1.1 de `backend-bicigo v1`, abierta en el entorno local `http://localhost:5267`.*

![Estructura del repositorio backend-bicigo](./Resources/chapter5/railway/railway-repo-estructura.jpeg)

*Figura: estructura de la rama `main` del repositorio `backend-bicigo`, con los Bounded Contexts (Billing, Fleet, Iam, Maintenance, Shared y Trip), el `Dockerfile` utilizado por Railway y los archivos de configuración por entorno.*

**Historial de commits del backend — PENDIENTE DE ADJUNTAR.** Esta sección debe completarse con la tabla de commits de la rama `develop` del backend (SHA, mensaje, autor y fecha) filtrada por el rango del Sprint 3 y la captura de GitHub Pulse del repositorio `backend-bicigo`, siguiendo el formato de las secciones 5.2.1.4 y 5.2.2.4.

#### 5.2.3.5. Execution Evidence for Sprint Review

La evidencia de ejecución debe mostrar solicitudes reales contra la API local. Para cerrar esta sección se requieren capturas por contexto que incluyan al menos una respuesta exitosa y un caso de error coherente con los criterios de aceptación del Capítulo III:

| Bounded Context | Solicitudes sugeridas para la evidencia |
|---|---|
| IAM | `POST /api/v1/users` (201), `POST /api/v1/users` con correo duplicado (409), `PATCH /api/v1/users/{id}` |
| Trip | `POST /api/v1/trips`, `GET /api/v1/trips/{id}`, `POST /api/v1/qr-validations` |
| Billing | `GET /api/v1/plans`, `POST /api/v1/payment-methods`, `POST /api/v1/payments` |
| Fleet | `GET /api/v1/bicycles`, `POST /api/v1/bicycle-assignments` |
| Maintenance | `POST /api/v1/maintenance-reports`, `POST /api/v1/maintenance-reports/{bikeId}/status` |

```text
Capturas de ejecución por contexto: PENDIENTES DE ADJUNTAR
Video de ejecución: PENDIENTE DE ENLACE
```

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

La documentación se expone como **OpenAPI 3.1.1** (`backend-bicigo v1`) y se explora con **Scalar** en el servidor local `http://localhost:5267`. La siguiente tabla corresponde a las **60 operaciones implementadas en los 17 controllers** del repositorio, extraídas del código fuente:

| Bounded Context | Recurso | Operación | Método y ruta |
|---|---|---|---|
| IAM | Users | Registro de usuario | `POST /api/v1/users` |
| IAM | Users | Listado y filtro por correo | `GET /api/v1/users?email={email}` |
| IAM | Users | Usuario por identificador | `GET /api/v1/users/{id}` |
| IAM | Users | Actualización parcial (perfil, plan, balance) | `PATCH /api/v1/users/{id}` |
| IAM | Users | Eliminación de usuario | `DELETE /api/v1/users/{id}` |
| IAM | User Notifications | Notificaciones de usuario | `GET /api/v1/user-notifications` |
| IAM | User Notifications | Notificación por identificador | `GET /api/v1/user-notifications/{id}` |
| IAM | User Notifications | Crear notificación | `POST /api/v1/user-notifications` |
| IAM | User Notifications | Marcar como leída | `PATCH /api/v1/user-notifications/{id}/read` |
| Trip | Trips | Listado de viajes | `GET /api/v1/trips` |
| Trip | Trips | Viaje por identificador | `GET /api/v1/trips/{id}` |
| Trip | Trips | Inicio de alquiler | `POST /api/v1/trips` |
| Trip | Trips | Actualización y cierre | `PUT /api/v1/trips/{id}` |
| Trip | Trips | Eliminación de viaje | `DELETE /api/v1/trips/{id}` |
| Trip | Trip Users | Usuarios del viaje | `GET /api/v1/trip-users` · `GET /{id}` · `POST /` |
| Trip | Trip Route Points | Puntos de recorrido | `GET /api/v1/trip-route-points` · `GET /{id}` · `POST /` |
| Trip | Trip Photo Evidences | Evidencias fotográficas | `GET /api/v1/trip-photo-evidences` · `GET /{id}` · `POST /` |
| Trip | QR Validations | Validación QR para desbloqueo | `GET /api/v1/qr-validations` · `GET /{id}` · `POST /` |
| Billing | Plans | Listado y detalle de planes | `GET /api/v1/plans` · `GET /{id}` |
| Billing | Plan Features | Características de plan | `GET /api/v1/plan-features` · `GET /{id}` · `POST /` |
| Billing | Payments | Pagos | `GET /api/v1/payments` · `POST /` · `GET /{id}` |
| Billing | Payment Methods | Métodos de pago | `GET /api/v1/payment-methods` · `POST /` · `GET /{id}` |
| Billing | Subscriptions | Suscripciones | `GET /api/v1/subscriptions` · `GET /{id}` · `POST /` |
| Fleet | Bicycles | Flota de bicicletas | `GET /api/v1/bicycles` · `GET /{id}` · `POST /` · `PUT /{id}` · `DELETE /{id}` |
| Fleet | Bike Points | Estaciones y puntos | `GET /api/v1/bike-points` · `GET /{id}` · `POST /` · `PUT /{id}` · `DELETE /{id}` |
| Fleet | Bicycle Assignments | Asignaciones bicicleta–punto | `GET /api/v1/bicycle-assignments` · `GET /{id}` · `POST /` |
| Maintenance | Maintenance Reports | Reportes de mantenimiento | `GET /api/v1/maintenance-reports` · `GET /{id}` · `POST /` |
| Maintenance | Maintenance Reports | Cambio de estado de bicicleta | `POST /api/v1/maintenance-reports/{bikeId}/status` |
| Maintenance | Status Histories | Historial de estados | `GET /api/v1/maintenance-status-histories` · `GET /{id}` · `POST /` |

**Desalineación de prefijos.** El backend usa el prefijo `/api/v1/...`, mientras que los ejemplos del Capítulo III escriben `/api/...` con rutas como `/api/auth/register`, `/api/bikes/nearby` o `/api/rentals`. Antes del cierre, el equipo debe alinear los contratos de las Technical Stories con las rutas reales o documentar el mapeo entre ambas. La correspondencia funcional principal es: registro (`TS-01`) → `POST /api/v1/users`; detalle de bicicleta (`TS-06`) → `GET /api/v1/bicycles/{id}`; inicio de alquiler (`TS-08`) → `POST /api/v1/trips`; desbloqueo (`TS-09`) → `POST /api/v1/qr-validations`; consulta del viaje activo (`TS-10`) → `GET /api/v1/trips/{id}`; finalización (`TS-11`) → `PUT /api/v1/trips/{id}`; método de pago (`TS-12`) → `POST /api/v1/payment-methods`; pago del alquiler (`TS-13`) → `POST /api/v1/payments`; suscripción (`TS-14`) → `POST /api/v1/subscriptions`; reporte de incidencia (`TS-17`) → `POST /api/v1/maintenance-reports`; cambio de estado administrativo (`TS-19`) → `POST /api/v1/maintenance-reports/{bikeId}/status`.

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

El backend del Sprint 3 se **ejecuta localmente** con MySQL y se encuentra **desplegado en producción en Railway** (tarea T3-21, `Done`). La evidencia comprende tres niveles: la ejecución local con documentación OpenAPI/Scalar en `localhost:5267`, el aprovisionamiento inicial de una base de datos MySQL en Azure como parte del plan de despliegue, y el despliegue productivo del servicio en Railway con su propio MySQL gestionado. No debe confundirse con la publicación del frontend en Firebase Hosting documentada para el Sprint 2.

**Aprovisionamiento inicial de la base de datos MySQL en Azure (12/11/2026)**

Como parte del plan de despliegue, el equipo aprovisionó en Azure una base de datos MySQL para el backend, mediante el servicio **Azure Database for MySQL Flexible Server**. Este aprovisionamiento fue preparatorio: el despliegue productivo finalmente se materializó en Railway con la base MySQL gestionada de esa plataforma (se describe más abajo), por lo que el servidor de Azure se mantuvo detenido para controlar los costos. Los pasos realizados y su evidencia son los siguientes:

1. Se creó el servidor `new-backend-bicigo` en el grupo de recursos `backend-project`, en la región **Chile Central**, con MySQL **8.4**, carga de trabajo *Dev/Test* y configuración *Burstable B1ms* (1 vCore, 2 GiB RAM, 20 GiB de almacenamiento).

![Creación del servidor MySQL Flexible Server en Azure](./Resources/chapter5/azure/azure-mysql-basics.jpeg)

*Figura: configuración básica del servidor `new-backend-bicigo` (región Chile Central, MySQL 8.4, Burstable B1ms).*

2. Se configuró la autenticación exclusiva de **MySQL** con el usuario administrador `backendroot`.

![Configuración de autenticación del servidor MySQL](./Resources/chapter5/azure/azure-mysql-auth.jpeg)

*Figura: método de autenticación "MySQL authentication only" y administrador del servidor.*

3. En la pestaña *Networking* se habilitó el **acceso público** con direcciones IP permitidas, el puerto **3306** y el acceso desde servicios de Azure.

![Configuración de red del servidor MySQL](./Resources/chapter5/azure/azure-mysql-networking.jpeg)

*Figura: conectividad pública del servidor MySQL Flexible Server y puerto 3306.*

4. Se agregó la regla de firewall necesaria para las conexiones del equipo durante la verificación inicial.

![Regla de firewall del servidor MySQL](./Resources/chapter5/azure/azure-mysql-firewall.jpeg)

*Figura: regla de firewall configurada para la verificación de conexiones.*

5. El servidor quedó aprovisionado el **12/11/2026 (16:14 UTC)** con el endpoint `new-backend-bicigo.mysql.database.azure.com`. Tras la verificación inicial, el servidor se detuvo (*Stop*) para controlar los costos del nivel *Dev/Test*; puede reiniciarse o eliminarse si el equipo decide migrar la persistencia productiva a Azure.

![Servidor MySQL creado en Azure](./Resources/chapter5/azure/azure-mysql-overview.jpeg)

*Figura: vista general del servidor `new-backend-bicigo` con su endpoint y la acción de detención.*

**Despliegue productivo del backend en Railway (T3-21 — `Done`)**

La plataforma final de despliegue fue **Railway**, donde la API quedó publicada y accesible públicamente con su documentación en:

[https://backend-bicigo-production.up.railway.app/scalar/v1](https://backend-bicigo-production.up.railway.app/scalar/v1)

El procedimiento realizado fue el siguiente:

1. Se creó el proyecto en Railway con dos servicios: `backend-bicigo` (API .NET 10) y **MySQL gestionado** con volumen persistente (`mysql-volume`).

![Proyecto en Railway con el servicio backend-bicigo y MySQL](./Resources/chapter5/railway/railway-project-mysql-tablas.jpeg)

*Figura: proyecto en Railway (entorno production) con los servicios MySQL y backend-bicigo en estado Online, y las tablas de la base de datos.*

2. Se configuró la red del servicio: dominio público `backend-bicigo-production.up.railway.app` (puerto 8080) y red privada `backend-bicigo.railway.internal`.

![Configuración de red pública del servicio backend-bicigo](./Resources/chapter5/railway/railway-dominio-publico.jpeg)

*Figura: dominio público y networking del servicio backend-bicigo en Railway.*

3. Se conectó el repositorio `backend-bicigo` para el despliegue automático desde GitHub mediante el `Dockerfile` del proyecto. Un primer intento de despliegue falló en los checks de Railway y se corrigió con el commit `fix:add final` sobre la rama `main`.

![Primer intento de despliegue con error de checks](./Resources/chapter5/railway/railway-repo-primer-intento.jpeg)

*Figura: commit `fix:add final` en la rama `main` del repositorio durante el proceso de despliegue, con el resultado fallido del primer intento.*

4. El despliegue finalizó correctamente: el deployment quedó **Active** con el estado *Deployment successful*.

![Despliegue exitoso del backend en Railway](./Resources/chapter5/railway/railway-deployment-exitoso.jpeg)

*Figura: deployment Active del servicio backend-bicigo en Railway tras el commit `fix:add final`.*

5. Al inicializar la API, se crearon las **17 tablas** del modelo de datos (users, user_notifications, trips, trip_users, trip_route_points, trip_photo_evidences, qr_validations, plans, plan_features, payments, payment_methods, subscriptions, bicycles, bike_points, bicycle_assignments, maintenance_reports y maintenance_status_histories) junto con los datos del seeder.

![Base de datos MySQL creada en Railway](./Resources/chapter5/railway/railway-mysql-tablas.jpeg)

*Figura: tablas de la base MySQL gestionada en Railway, creadas por la API al inicializar.*

6. Se verificó el acceso público a la documentación Scalar y a los contratos de cada contexto en la URL registrada.

| Producto | Plataforma | URL o acceso | Estado de evidencia |
|---|---|---|---|
| Backend API (Sprint 3) | Railway (producción) | https://backend-bicigo-production.up.railway.app | Desplegado; deployment Active |
| Documentación OpenAPI (producción) | Scalar en Railway | https://backend-bicigo-production.up.railway.app/scalar/v1 | URL pública verificada |
| Documentación OpenAPI (local) | Scalar (local) | `http://localhost:5267` | Captura incluida en 5.2.3.4 |
| Base de datos MySQL en Railway | MySQL gestionado + volumen en Railway | Red privada `backend-bicigo.railway.internal` | 17 tablas creadas al inicializar la API |
| Base de datos MySQL en Azure | Azure Database for MySQL Flexible Server | `new-backend-bicigo.mysql.database.azure.com` | Aprovisionada el 12/11/2026 como parte del plan; servidor detenido para control de costos |
| Frontend Web Application | Firebase Hosting | https://example-pro-d6e84.web.app | Publicación documentada en Sprint 2 |

**URL pública registrada.** Con el despliegue en Railway, la tarea T3-21 se cierra con la URL pública del backend y su documentación verificadas. El servidor MySQL de Azure permanece detenido como aprovisionamiento preparatorio y puede eliminarse o reiniciarse si el equipo decide migrar la persistencia productiva a Azure.

#### 5.2.3.8. Team Collaboration Insights during Sprint

El trabajo se distribuyó por Bounded Contexts según la matriz de 5.2.3.2, con la rotación intencional de Fleet y Maintenance respecto al Sprint 2. El contexto Shared (persistencia, seeder y documentación OpenAPI) se trabajó de forma transversal.

| Integrante | GitHub Username | Contexto liderado | Technical Stories principales |
|---|---|---|---|
| Armestar Felipa, Adrian Andres | Adrian5102 | IAM | TS-15 (y cobertura parcial de TS-01) |
| Franco del Carpio, José María | VoltTrd | Trip Management | TS-08, TS-09, TS-10, TS-11 |
| Ayllon Pauccar, Juan David | JuanDPAUC | Billing & Subscriptions | TS-12, TS-13, TS-14 |
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | Maintenance | TS-17, TS-18, TS-19 |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | Fleet & Station Management | TS-05, TS-06 |

**Evidencia de contribución — PENDIENTE DE ADJUNTAR.** Al cierre se debe incorporar la captura de GitHub Pulse y la tabla de commits del repositorio `backend-bicigo` (autor, rama, SHA, fecha y Technical Story asociada) filtradas por el rango real del Sprint 3, sin atribuir aportes sin evidencia.

### 5.2.4. Sprint 4

El Sprint 4 tiene como objetivo integrar la Frontend Web Application de BiciGO con los RESTful Web Services implementados en el Sprint 3. El incremento se orienta a sustituir los mecanismos de simulación por operaciones persistentes mediante la API REST, corregir los problemas identificados durante la validación y preparar la publicación de una versión integrada del producto.

#### 5.2.4.1. Sprint Planning 4

**Sprint Planning Background**

| Campo | Registro de Sprint 4 |
|---|---|
| Sprint # | Sprint 4 - TB2 |
| Date | 27/11/2026 (fecha de actualización del informe) |
| Time | Sin registro confirmado de la reunión |
| Location | Modalidad de reunión no acreditada |
| Prepared By | Velasquez Velasquez, Rodrigo |
| Team Members | Aguirre Ramos, Eduardo Manuel; Armestar Felipa, Adrian Andres; Ayllon Pauccar, Juan David; Franco del Carpio, José María; Velasquez Velasquez, Rodrigo |
| Sprint 3 Review Summary | Implementación de los servicios REST mediante ASP.NET Core, persistencia con Entity Framework Core y MySQL, documentación OpenAPI mediante Scalar y despliegue del backend en Railway. |
| Sprint 3 Retrospective Summary | Se identificaron oportunidades de mejora relacionadas con la integración del frontend y backend, la persistencia de información, la gestión de errores, las migraciones de base de datos y la validación de los flujos funcionales. |
| Project Management Tool | [Sprint 4 - Trello](https://trello.com/b/FJ6zVLwa/sprint-4-web-application-bicigo) |

**Sprint Goal & User Stories**

*Our focus is on delivering an integrated version of BiciGO by connecting the Frontend Web Application with the RESTful Web Services deployed on Railway. We believe this increment will deliver a more consistent experience to citizens and operators through persistent account management, bicycle availability, trip management, subscriptions and maintenance reporting. This will be confirmed through functional testing, API response validation, data persistence verification and deployment evidence.*

El objetivo del Sprint 4 consiste en consolidar los incrementos desarrollados durante los sprints anteriores, integrando las interfaces del frontend con los servicios REST del backend y atendiendo las observaciones correspondientes al AV2.

**Previous Sprint Continuity**

| Sprint | Entregable | Incremento desarrollado | Tareas |
|---|---|---|---:|
| Sprint 1 | AV1 | Landing Page, diseño visual y presentación del producto. | 16 |
| Sprint 2 | TB1 | Frontend Web Application mediante Vue 3. | 18 |
| Sprint 3 | AV2 | Backend REST, persistencia y despliegue en Railway. | 21 |
| Sprint 4 | TB2 | Integración, validación, correcciones y documentación final. | 40 |

**Selected User Stories**

| Bounded Context | Selected User Stories | Reference Story Points |
|---|---|---:|
| Identity and Access Management | US-01, US-02, US-03 | 9 |
| Fleet and Station Management | US-07, US-08, US-09 | 11 |
| Trip Management | US-11, US-13, US-15 | 13 |
| Billing and Subscriptions | US-16, US-17, US-19 | 12 |
| Maintenance | US-26, US-29, US-33 | 11 |
| **Total** | **15 User Stories** | **56** |

Los Story Points corresponden a las estimaciones de referencia del Product Backlog utilizadas en el Sprint 2. No representan la velocidad alcanzada ni el esfuerzo residual del Sprint 4.

**Sprint Capacity and Task Estimation**

| Planning Indicator | Value |
|---|---:|
| Team Members | 5 |
| Selected User Stories | 15 |
| Reference Story Points | 56 |
| Main Tasks | 15 |
| Complementary Microtasks | 25 |
| Total Trello Cards | 40 |
| Estimated Effort | 61 hours |
| Average Estimated Effort per Member | 12.2 hours |
| Bounded Contexts | 5 |
| REST Controllers | 17 |
| HTTP Operations | 61 |

Las 40 tarjetas se distribuyen en 15 actividades principales y 25 microtareas de verificación y documentación. Las microtareas complementarias están comprendidas en la estimación de las actividades generales, evitando contabilizar dos veces el esfuerzo.

La distribución individual de horas y la velocidad real del Sprint se determinarán mediante la revisión de las actividades completadas.

**Sprint Scope**

| Aspect | Expected Deliverable |
|---|---|
| Frontend Integration | Consumo de servicios REST desde Vue 3 mediante Axios. |
| Backend Integration | Validación de contratos HTTP y recursos JSON. |
| Database Management | Revisión de migraciones mediante Entity Framework Core. |
| Functional Testing | Ejecución de escenarios funcionales de los cinco Bounded Contexts. |
| User Experience | Corrección de problemas de navegación, responsive e internacionalización. |
| Deployment | Verificación de la comunicación entre Firebase Hosting y Railway. |
| Documentation | Evidencias de desarrollo, ejecución, servicios y despliegue. |
| Product Presentation | Videos About-the-Product y About-the-Team. |

**Sprint Backlog Distribution**

| Task Range | Work Area | Cards |
|---|---|---:|
| T4-01 - T4-15 | Main Sprint Activities | 15 |
| T4-16 - T4-18 | Identity and Access Management | 3 |
| T4-19 - T4-21 | Fleet and Station Management | 3 |
| T4-22 - T4-25 | Trip Management | 4 |
| T4-26 - T4-28 | Billing and Subscriptions | 3 |
| T4-29 - T4-31 | Maintenance | 3 |
| T4-32 - T4-33 | Quality Assurance and UX | 2 |
| T4-34 - T4-36 | Migrations and Deployment | 3 |
| T4-37 - T4-40 | Documentation and Evidence | 4 |
| **Total** | | **40** |

**Technical Scope and Integration Strategy**

| Technical Work Item | Technical Objective | Acceptance Criteria |
|---|---|---|
| TW4-01 | API Configuration | Configuración de la URL base y construcción correcta de rutas HTTP. |
| TW4-02 | API Contracts | Compatibilidad entre los recursos del frontend y backend. |
| TW4-03 | Data Persistence | Disponibilidad de los datos después de recargar la aplicación. |
| TW4-04 | Error Handling | Gestión de respuestas HTTP fallidas sin exponer información sensible. |
| TW4-05 | EF Core Migrations | Administración verificable del esquema de base de datos. |
| TW4-06 | Software Deployment | Comunicación HTTPS entre la aplicación publicada y el backend. |

**Sprint Risks and Mitigation**

| Risk | Impact | Mitigation Strategy |
|---|---|---|
| Incompatibilidad de contratos REST | Alto | Contrastar los recursos del frontend con OpenAPI. |
| Dependencia de datos simulados | Alto | Verificar las peticiones HTTP realizadas desde la aplicación. |
| Inconsistencias en la base de datos | Alto | Revisar las migraciones en un entorno de prueba. |
| Errores de CORS | Alto | Verificar la configuración de orígenes permitidos. |
| Servicios de autenticación incompletos | Alto | Identificar las limitaciones y validar los servicios disponibles. |
| Falta de evidencias | Medio | Registrar resultados, capturas y commits de cada actividad. |
| Dificultades de coordinación | Medio | Actualizar el Sprint Backlog mediante Trello. |

**Definition of Done**

- Código fuente registrado en GitHub.
- Contratos REST contrastados con OpenAPI y Scalar.
- Criterios de aceptación verificados mediante pruebas funcionales.
- Persistencia de los datos comprobada.
- Manejo adecuado de errores y estados vacíos.
- Compilación y despliegue del incremento verificados.
- Evidencias técnicas incorporadas al informe.
- Estados del Sprint Backlog actualizados según resultados comprobables.

**Sprint 4 Architecture**

```mermaid
flowchart TD
    U[Usuario BiciGO] --> F[Vue 3 - Firebase Hosting]
    F --> H[Axios HTTP Client]
    H --> A[ASP.NET Core REST API - Railway]
    A --> I[IAM]
    A --> FL[Fleet and Station Management]
    A --> T[Trip Management]
    A --> B[Billing and Subscriptions]
    A --> M[Maintenance]
    I --> E[Entity Framework Core]
    FL --> E
    T --> E
    B --> E
    M --> E
    E --> DB[(MySQL)]
    A --> S[Scalar / OpenAPI]
```

*Figura: arquitectura objetivo de integración del Sprint 4 de BiciGO.*

La planificación establece los criterios para la revisión final del producto. El cumplimiento efectivo de las funcionalidades se acredita mediante las evidencias de las secciones posteriores.

#### 5.2.4.2. Aspect Leaders and Collaborators

Durante el Sprint 4, el equipo orienta sus esfuerzos hacia la integración de los componentes desarrollados en los incrementos anteriores. La distribución de responsabilidades considera la experiencia técnica de cada integrante, los Bounded Contexts implementados durante los sprints 2 y 3, y las actividades correspondientes al TB2.

**Leadership-and-Collaboration Matrix (LACX)**

| Team Member | GitHub Username | IAM | Fleet & Station Management | Trip Management | Billing & Subscriptions | Maintenance |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Armestar Felipa, Adrian Andres | Adrian5102 | L | C | C | C | C |
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | C | L | C | C | C |
| Franco del Carpio, José María | VoltTrd | C | C | L | C | C |
| Ayllon Pauccar, Juan David | JuanDPAUC | C | C | C | L | C |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | C | C | C | C | L |

*L = Leader; C = Collaborator.*

La matriz establece una propuesta de liderazgo funcional basada en los responsables del frontend durante el Sprint 2. Los responsables del backend colaboran en la integración y validación de los contratos REST.

**Continuity of Responsibilities**

| Bounded Context | Sprint 2 - Frontend | Sprint 3 - Backend | Sprint 4 - Integration |
|---|---|---|---|
| IAM | Adrian Armestar | Adrian Armestar | Adrian Armestar / Eduardo Aguirre |
| Fleet & Station Management | Eduardo Aguirre | Rodrigo Velasquez | Eduardo Aguirre / Rodrigo Velasquez |
| Trip Management | José María Franco | José María Franco | José María Franco / Eduardo Aguirre |
| Billing & Subscriptions | Juan David Ayllon | Juan David Ayllon | Juan David Ayllon / Eduardo Aguirre |
| Maintenance | Rodrigo Velasquez | Eduardo Aguirre | Rodrigo Velasquez / Eduardo Aguirre |

La continuidad de responsabilidades facilita la identificación de incompatibilidades entre los componentes del frontend y los servicios REST implementados en el backend.

En Fleet y Maintenance se establece una coordinación especial entre Eduardo Aguirre y Rodrigo Velasquez, debido al intercambio de responsabilidades entre los incrementos de frontend y backend.

**Cross-cutting Leadership and Collaboration Matrix**

| Team Member | API Integration | EF Core Migrations | Functional Testing | Sprint Documentation | Report Corrections | About-the-Product | About-the-Team |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Eduardo Aguirre | L | C | C | C | C | L | C |
| Adrian Armestar | C | C | C | C | L | C | C |
| Juan David Ayllon | C | L | C | C | C | C | C |
| José María Franco | C | C | C | C | C | C | C |
| Rodrigo Velasquez | C | C | C | L | C | C | L |

Las actividades transversales toman como referencia las responsabilidades registradas en el Student Outcome del TB2. La validación funcional constituye una responsabilidad compartida entre los integrantes del equipo.

**Responsibilities and Expected Deliverables**

| Team Member | Main Responsibility | Expected Deliverable | Related Tasks |
|---|---|---|---|
| Eduardo Aguirre | Liderazgo de integración y coordinación técnica. | Frontend conectado con los servicios REST y video About-the-Product. | T4-01, T4-03, T4-10, T4-13, T4-35, T4-36 |
| Adrian Armestar | Integración de IAM y correcciones documentales. | Validación de usuarios, recomendaciones e incorporación del video en la Landing Page. | T4-02, T4-14, T4-16, T4-17, T4-18 |
| José María Franco | Validación del ciclo de alquiler. | Evidencias de inicio, consulta, finalización de viajes y validación QR. | T4-04, T4-22, T4-23, T4-24, T4-25 |
| Juan David Ayllon | Billing y migraciones de base de datos. | Validación de planes, métodos de pago, suscripciones y migraciones EF Core. | T4-05, T4-12, T4-26, T4-27, T4-28, T4-34 |
| Rodrigo Velasquez | Maintenance, planificación y documentación del Sprint. | Sprint Backlog, evidencias técnicas, documentación REST y video About-the-Team. | T4-06, T4-07, T4-11, T4-15, T4-29, T4-30, T4-31, T4-37, T4-38, T4-39, T4-40 |

Las actividades T4-08, T4-09, T4-32 y T4-33 corresponden a actividades compartidas de calidad, experiencia de usuario y pruebas de integración.

Las tarjetas T4-19, T4-20 y T4-21 requieren la colaboración de Eduardo Aguirre y Rodrigo Velasquez para validar las bicicletas, estaciones y mecanismos de búsqueda.

**Team Coordination Strategy**

El equipo organiza el seguimiento del Sprint 4 mediante Trello, utilizando las columnas To-do, In-Process, To-Review y Done. Cada actividad se relaciona con los objetivos del incremento y debe contar con evidencias suficientes antes de considerarse completada.

| Collaboration Activity | Supporting Tool |
|---|---|
| Distribución y seguimiento de tareas | Trello |
| Control de versiones | Git y GitHub |
| Revisión de cambios | GitHub Pull Requests |
| Documentación de servicios | OpenAPI y Scalar |
| Validación funcional | Web Application y herramientas de desarrollo del navegador |
| Documentación de evidencias | Project Report |
| Verificación de despliegue | Firebase Hosting y Railway |

**Team GitHub Profiles**

| Team Member | GitHub Profile |
|---|---|
| Adrian Armestar | [Adrian5102](https://github.com/Adrian5102) |
| Eduardo Aguirre | [TheEngineEdu](https://github.com/TheEngineEdu) |
| José María Franco | [VoltTrd](https://github.com/VoltTrd) |
| Juan David Ayllon | [JuanDPAUC](https://github.com/JuanDPAUC) |
| Rodrigo Velasquez | [Rodrigov233](https://github.com/Rodrigov233) |

La distribución permite mantener la trazabilidad entre los responsables, las historias de usuario, las actividades técnicas y los entregables del Sprint 4. Las contribuciones efectivamente realizadas se acreditan en las secciones de Development Evidence y Team Collaboration Insights.

#### 5.2.4.3. Sprint Backlog 4

El Sprint Backlog 4 comprende las actividades necesarias para integrar los componentes desarrollados en los sprints anteriores, validar los servicios REST, atender las observaciones del AV2 y consolidar la documentación correspondiente al trabajo final.

Para la gestión de las actividades se utiliza Trello, manteniendo la organización empleada en los sprints anteriores mediante las columnas To-do, In-Process, To-Review y Done.

**Sprint Backlog Management Tool:** Trello.

**Sprint Backlog URL:** [Sprint 4 Web Application - BiciGO](https://trello.com/b/FJ6zVLwa/sprint-4-web-application-bicigo)

**Sprint Backlog 4**

| Epic / Story ID | Task ID | Task Title | Description | Estimation | Assigned To (Reference) | Status |
|---|---|---|---|---:|---|---|
| Transversal | T4-01 | Configure API connection | Configurar la URL base, Axios, manejo de errores y CORS. | 3 h | Eduardo / Equipo | In-Process |
| US-01, US-02, US-03 | T4-02 | Integrate IAM | Integrar los servicios de gestión de usuarios y revisar los mecanismos de autenticación. | 5 h | Adrian / Eduardo | In-Process |
| US-07, US-08, US-09 | T4-03 | Integrate Fleet | Integrar bicicletas, estaciones, filtros y disponibilidad. | 5 h | Eduardo | In-Process |
| US-11, US-13, US-15 | T4-04 | Integrate Trip | Integrar el inicio, consulta y finalización del alquiler. | 6 h | José / Eduardo | To-do |
| US-16, US-17, US-19 | T4-05 | Integrate Billing | Integrar planes, métodos de pago y suscripciones. | 5 h | Juan / Eduardo | To-do |
| US-26 | T4-06 | Integrate Damage Reports | Integrar el formulario de reporte de incidencias con la API. | 4 h | Eduardo | To-do |
| US-29, US-33 | T4-07 | Integrate Incident Management | Integrar el seguimiento de reportes, historial y estados. | 5 h | Eduardo | To-do |
| Transversal | T4-08 | UX and i18n corrections | Atender observaciones de usabilidad, traducciones y navegación. | 4 h | Equipo | To-do |
| Transversal | T4-09 | End-to-end validation | Verificar los flujos funcionales integrados. | 5 h | Equipo | In-Process |
| Transversal | T4-10 | Production deployment | Compilar y verificar el despliegue integrado. | 3 h | Eduardo | In-Process |
| Transversal | T4-11 | Sprint evidence and documentation | Elaborar el informe, registrar commits y recopilar evidencias. | 4 h | Rodrigo | In-Process |
| TS-SH01 | T4-12 | EF Core migrations | Revisar la inicialización de la base de datos y las migraciones. | 3 h | Juan | In-Process |
| Transversal | T4-13 | About-the-Product video | Elaborar la presentación narrada del producto. | 3 h | Eduardo | To-do |
| Transversal | T4-14 | Final report and landing corrections | Corregir el informe, recomendaciones y Landing Page. | 3 h | Adrian | To-do |
| Transversal | T4-15 | About-the-Team video | Elaborar la presentación del equipo. | 3 h | Rodrigo | To-do |
| US-01 | T4-16 | Validate register contract | Contrastar el formulario de registro con CreateUserResource. | T4-02 | Adrian / Eduardo | To-do |
| US-02 | T4-17 | Validate login and session | Verificar credenciales, autenticación y estado de sesión. | T4-02 | Adrian / Eduardo | In-Process |
| US-03 | T4-18 | Review recovery service | Identificar y comprobar el servicio de recuperación de acceso. | T4-02 | Adrian / Eduardo | To-do |
| US-07 | T4-19 | Verify bicycle map | Contrastar las bicicletas y estaciones de la API con el mapa. | T4-03 | Eduardo / Rodrigo | To-do |
| US-08 | T4-20 | Verify bicycle details | Validar identificadores, disponibilidad y detalle de bicicletas. | T4-03 | Eduardo / Rodrigo | To-do |
| US-09 | T4-21 | Verify zone filters | Comprobar los filtros de búsqueda y resultados vacíos. | T4-03 | Eduardo / Rodrigo | To-do |
| US-11 | T4-22 | Verify start trip | Validar la creación de viajes y disponibilidad de bicicletas. | T4-04 | José / Eduardo | To-do |
| US-13 | T4-23 | Verify active trip | Comprobar la recuperación y persistencia del viaje activo. | T4-04 | José / Eduardo | To-do |
| US-15 | T4-24 | Verify trip finish | Validar la finalización del alquiler y transición de estado. | T4-04 | José / Eduardo | To-do |
| TS-09, TS-11 | T4-25 | Verify QR and route points | Contrastar la validación QR y los puntos de ruta. | T4-04 | José / Eduardo | To-do |
| US-16 | T4-26 | Verify payment method | Validar el contrato de métodos de pago con datos de prueba. | T4-05 | Juan / Eduardo | To-do |
| US-17 | T4-27 | Verify plans and pricing | Comparar precios y planes del frontend con la API REST. | T4-05 | Juan / Eduardo | To-do |
| US-19 | T4-28 | Verify subscriptions | Comprobar el registro y consulta de suscripciones. | T4-05 | Juan / Eduardo | To-do |
| US-26 | T4-29 | Validate damage report form | Validar campos obligatorios y errores del formulario de reporte. | T4-06 | Rodrigo / Eduardo | To-do |
| US-29 | T4-30 | Verify report tracking | Comprobar la consulta y persistencia de los reportes. | T4-07 | Rodrigo / Eduardo | To-do |
| US-33 | T4-31 | Verify incident status and permissions | Validar cambios de estado, historial y permisos. | T4-07 | Rodrigo / Eduardo | To-do |
| Transversal | T4-32 | Validate API error handling | Verificar errores HTTP, CORS y estados de carga. | T4-09 | Equipo | To-do |
| Transversal | T4-33 | Verify responsive and bilingual UI | Comprobar resoluciones de 390, 768 y 1440 px e idiomas ES/EN. | T4-08 | Equipo | In-Process |
| TS-SH01 | T4-34 | Verify migration history | Revisar Program.cs y el historial de migraciones EF Core. | T4-12 | Juan | In-Process |
| Transversal | T4-35 | Verify frontend production build | Registrar la compilación de producción y versión publicada. | T4-10 | Eduardo | Done |
| TS-SH02 | T4-36 | Verify deployed API connectivity | Verificar la comunicación HTTPS entre la SPA y Railway. | T4-10 | Eduardo | In-Process |
| Transversal | T4-37 | Document Scalar evidence | Incorporar las seis capturas de Scalar y verificar su visualización. | T4-11 | Rodrigo | Done |
| Transversal | T4-38 | Collect development and collaboration evidence | Registrar commits, ramas, Pull Requests y contribuciones. | T4-11 | Rodrigo | In-Process |
| Transversal | T4-39 | Collect execution and deployment evidence | Registrar pruebas funcionales y evidencias de despliegue. | T4-11 | Rodrigo / Equipo | To-Review |
| Transversal | T4-40 | Reconcile final backlog and report | Sincronizar las 40 tarjetas, estados y evidencias con el informe. | T4-11 | Rodrigo | In-Process |
| **Total** | **40 tareas** | | | **61 h** | | |

Las tareas T4-01 a T4-15 representan las actividades principales del Sprint 4. Las tareas T4-16 a T4-40 corresponden a microtareas complementarias cuya estimación está incluida en la actividad principal indicada en la columna Estimation.

Los responsables corresponden a las referencias registradas en Trello y a la distribución técnica del equipo. No representan necesariamente asignaciones formales dentro de la plataforma.

**Sprint Backlog Summary**

| Indicator | Value |
|---|---:|
| Main Tasks | 15 |
| Complementary Microtasks | 25 |
| Total Tasks | 40 |
| Estimated Effort | 61 h |
| To-do | 24 |
| In-Process | 13 |
| To-Review | 1 |
| Done | 2 |

Los estados corresponden a la revisión del tablero realizada el 28/11/2026. Se conservaron las actividades pendientes y se actualizaron únicamente las tareas con avances o evidencias verificadas.

**Task Distribution by Bounded Context**

| Work Area | Complementary Tasks |
|---|---:|
| Identity and Access Management | 3 |
| Fleet and Station Management | 3 |
| Trip Management | 4 |
| Billing and Subscriptions | 3 |
| Maintenance | 3 |
| Quality Assurance and UX | 2 |
| Migrations and Deployment | 3 |
| Documentation and Evidence | 4 |
| **Total** | **25** |

**Sprint Workflow**

```mermaid
flowchart LR
    A[To-do] --> B[In-Process]
    B --> C[To-Review]
    C --> D[Done]
    C -->|Correcciones| B
```

*Figura: flujo de seguimiento de actividades del Sprint 4.*

| Status | Description |
|---|---|
| To-do | Actividades registradas cuya ejecución todavía no se ha acreditado. |
| In-Process | Actividades con avances en elaboración o implementación. |
| To-Review | Actividades ejecutadas que requieren revisión. |
| Done | Actividades verificadas y aceptadas mediante evidencias. |

**Sprint Backlog Evidence**

El tablero puede consultarse directamente mediante el siguiente enlace:

[SPRINT 4 WEB APPLICATION - BiciGO](https://trello.com/b/FJ6zVLwa/sprint-4-web-application-bicigo)

<!-- S4-TRELLO-IMAGE-START -->

![Sprint Backlog 4 - Trello](./Resources/chapter5/sprint4/trello4.jpeg)

*Figura: Estado inicial del tablero Trello del Sprint 4, conformado por 40 tarjetas.*

**Updated Sprint Backlog Evidence**

![Sprint Backlog 4 - Updated Trello](./Resources/chapter5/sprint4/collaboration-trello-final.jpeg)

*Figura: Estado del tablero al 28/11/2026, con 24 tareas pendientes, 13 en proceso, una en revisión y dos completadas.*

<!-- S4-TRELLO-IMAGE-END -->

El seguimiento mediante Trello permite mantener la trazabilidad entre las historias de usuario, las actividades de integración, las responsabilidades del equipo y las evidencias presentadas durante el Sprint Review.


#### 5.2.4.4. Development Evidence for Sprint Review

La integración parte de los repositorios [frontend-bicigo](https://github.com/Startup-Chapa/frontend-bicigo) y [backend-bicigo](https://github.com/Startup-Chapa/backend-bicigo). El frontend dispone de adaptadores de infraestructura para IAM, Fleet, Trip, Billing y Maintenance, además del cliente compartido `src/shared/infrastructure/base-api.js`. El backend contiene los controladores REST de los contextos correspondientes.

| Repositorio / rama | Commit de referencia | Mensaje | GitHub User | Fecha (Lima) |
|---|---|---|---|---|
| frontend-bicigo / develop | [98658e2](https://github.com/Startup-Chapa/frontend-bicigo/commit/98658e2) | feat: integrate BiciGO frontend modules | Rodrigov233 | 06/10/2026 |
| frontend-bicigo / feature/corrections | [70708ca](https://github.com/Startup-Chapa/frontend-bicigo/commit/70708ca) | fix: Replace wrong data with new ones | TheEngineEdu | 27/10/2026 |
| backend-bicigo / develop | [8405e55](https://github.com/Startup-Chapa/backend-bicigo/commit/8405e55) | fix: add some datails to conecto frontend | TheEngineEdu | 12/11/2026 |
| backend-bicigo / main | [ff39ddd](https://github.com/Startup-Chapa/backend-bicigo/commit/ff39ddd) | fix:add final | TheEngineEdu | 12/11/2026 |

Estos commits son antecedentes comprobados, no contribuciones atribuidas al Sprint 4. La revisión del 02/12/2026 confirma nuevos cambios en feature/corrections del frontend y feature/jwt-iam del backend, integrados en develop y main.

<!-- SPRINT4-COMMITS-START -->

**Sprint 4 Development Evidence**

Durante el Sprint 4, el desarrollo se orienta hacia la integración de los servicios REST con la aplicación frontend, el fortalecimiento de los mecanismos de autenticación y la consolidación del informe final del proyecto.

**Development Repositories**

| Repository | Technology | Purpose |
|---|---|---|
| [frontend-bicigo](https://github.com/Startup-Chapa/frontend-bicigo) | Vue 3, Vite, Axios | Frontend Web Application |
| [backend-bicigo](https://github.com/Startup-Chapa/backend-bicigo) | C#, ASP.NET Core, EF Core | RESTful Web Services |
| [Landing-Page](https://github.com/Startup-Chapa/Landing-Page) | Web Technologies | Product Landing Page |
| [project-report](https://github.com/Startup-Chapa/project-report) | Markdown | Project Documentation |

**Commit History**

Registro actualizado al 02/12/2026 (03:20, Lima), desde el 13/11/2026 (inicio provisional del Sprint 4). Se revisaron todas las ramas existentes de frontend y backend, además de develop/main del informe y main de la Landing Page. Los commits compartidos se contabilizan una sola vez por SHA; las fechas de la tabla corresponden a la autoría registrada por Git en UTC-5. Los merges se distinguen de los cambios individuales en el resumen.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Authored on (Date) | GitHub User |
|---|---|---|---|---|---|---|
| Startup-Chapa/frontend-bicigo | main | [646727b](https://github.com/Startup-Chapa/frontend-bicigo/commit/646727b9d8a1efd38c50c94fe8b3276fe392a2f0) | Merge pull request #4 from Startup-Chapa/develop | Develop | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | main | [de7ce05](https://github.com/Startup-Chapa/backend-bicigo/commit/de7ce055c3d644d6442cf8045ea94be7c50bf3c7) | Merge pull request #11 from Startup-Chapa/develop | Develop | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | develop, main | [6e25df1](https://github.com/Startup-Chapa/backend-bicigo/commit/6e25df1a911a03266f579c3f4c06b1070fb93df4) | Merge pull request #10 from Startup-Chapa/feature/jwt-iam | feat:add post bicycke to this branch | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [a9a480a](https://github.com/Startup-Chapa/backend-bicigo/commit/a9a480a442ee3058c7893047449fd3ce6c7363af) | feat:add post bicycke to this branch | — | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/project-report | develop | [2e5e61b](https://github.com/Startup-Chapa/project-report/commit/2e5e61be883a7f3d003b0546931d2d1a7cffffb2) | docs: update about-the-product and about-the-team videos | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | develop, main | [6ba1b25](https://github.com/Startup-Chapa/frontend-bicigo/commit/6ba1b2557fbdb937c719b42dbe38d43b55fe6e5d) | Merge pull request #3 from Startup-Chapa/feature/corrections | Feature/corrections | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/project-report | develop | [e900ecd](https://github.com/Startup-Chapa/project-report/commit/e900ecd662c257c45d1da0a48187ac51a79c219d) | docs(report): update TB2 conclusions and recommendations | Sin cuerpo adicional | 02/12/2026 | Rodrigov233 |
| Startup-Chapa/Landing-Page | main | [bd12f3c](https://github.com/Startup-Chapa/Landing-Page/commit/bd12f3c15cfb6df96b2353376defdd6c6650a01b) | feat(videos): add about the product video | Sin cuerpo adicional | 02/12/2026 | Adrian5102 |
| Startup-Chapa/project-report | develop | [fb162fc](https://github.com/Startup-Chapa/project-report/commit/fb162fc361b62ff4d543affa944044986f040ff5) | docs: fix interviewee names in validation interviews | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [e2ef0b9](https://github.com/Startup-Chapa/frontend-bicigo/commit/e2ef0b95d5f80145de542e1d84fbfdda2207a1c5) | Merge branch 'feature/corrections' of https://github.com/Startup-Chapa/frontend-bicigo into feature/corrections | — | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [0c86eb9](https://github.com/Startup-Chapa/frontend-bicigo/commit/0c86eb9ddcb5bdca039c3c428ac72f25e3113f5d) | feat: add new trip wizard with station and bicycle selection | — | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/project-report | develop | [15b053f](https://github.com/Startup-Chapa/project-report/commit/15b053f42042a1033f226c857fbf207a33492fc6) | docs: add dario validation interview | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [6c29ac9](https://github.com/Startup-Chapa/project-report/commit/6c29ac92306cbd85a2917cf29995964e0375b0c1) | docs: add franco validation interview | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [76be669](https://github.com/Startup-Chapa/project-report/commit/76be6694d7f13847b2eb3eacefda040d6d619832) | docs: add eduardo validation interview | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [c3856a9](https://github.com/Startup-Chapa/project-report/commit/c3856a97bc55c013567829774c020ca5c122af24) | docs: add luis validation interview | Sin cuerpo adicional | 02/12/2026 | JuanDPAUC |
| Startup-Chapa/Landing-Page | main | [f63e066](https://github.com/Startup-Chapa/Landing-Page/commit/f63e06638bae7a66bb4203feceb77bf40dfd9347) | feat(videos): add about the team video | Sin cuerpo adicional | 02/12/2026 | Adrian5102 |
| Startup-Chapa/backend-bicigo | develop, main | [91c5bb5](https://github.com/Startup-Chapa/backend-bicigo/commit/91c5bb52a29bfcc349dbe6112527e88e9ffc85ae) | feat(IAM): add BCrypt hashing, role validation and JWT authorization | - Hash passwords with BCrypt on registration and verify them on sign-in, transparently re-hashing legacy plain-text rows.; - Add UserRole value object validating USER/OPERATOR/ADMIN; self-registration always creates USER and role changes require ADMIN.; - Add ICurrentUserProvider and protect user endpoints: GET /users is staff-only, detail/update is self-or-staff, delete is self-or-ADMIN.; - Extract JWT authentication setup into JwtAuthenticationExtensions and add GET /users/me. | 01/12/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | develop, main | [85e642b](https://github.com/Startup-Chapa/frontend-bicigo/commit/85e642b0561852a15ab05db26e1aae26e97a4c82) | Merge branch 'feature/corrections' | # Conflicts:; #	src/trip-management/application/trip-management.store.js; #	src/trip-management/domain/model/trip.entity.js; #	src/trip-management/infrastructure/trip-management-api.js; #	src/trip-management/infrastructure/trip.assembler.js; #	src/trip-management/presentation/trip-management-routes.js; #	src/trip-management/presentation/views/trip-list.vue | 29/11/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [a017b79](https://github.com/Startup-Chapa/frontend-bicigo/commit/a017b7900623beb7e54497c42e79ff0ead4485a1) | feat:config jwt steps for iam | — | 29/11/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [516de72](https://github.com/Startup-Chapa/frontend-bicigo/commit/516de72246740a56681573d28ad8bdae514bb09f) | feat:add jwt to iam config | — | 29/11/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [6a31884](https://github.com/Startup-Chapa/frontend-bicigo/commit/6a31884b6f40f913bda06941c45e0b5a4df6d380) | fix: firebase settings update | — | 29/11/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | develop, main | [8872e92](https://github.com/Startup-Chapa/backend-bicigo/commit/8872e92e20b074fd27698ddc953a527cce20bb8a) | Merge pull request #9 from Startup-Chapa/feature/jwt-iam | Feature/jwt iam | 29/11/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [ac2acde](https://github.com/Startup-Chapa/backend-bicigo/commit/ac2acdead5ae4fdfc33745943301d6284eda9360) | fix:add jwt for execution backend | — | 28/11/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [372b3bd](https://github.com/Startup-Chapa/project-report/commit/372b3bd1804b5ba37d3dfc6e9059071778613712) | docs(sprint4): reconcile backlog status and Trello review evidence | Sin cuerpo adicional | 28/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [0875381](https://github.com/Startup-Chapa/project-report/commit/0875381b89b720a9bc839b594560baf3e0199ba2) | docs(sprint4): add team collaboration evidence and contribution analysis | Sin cuerpo adicional | 28/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [bcd1170](https://github.com/Startup-Chapa/project-report/commit/bcd1170625fee1eb950f1a9df1e69e79aaa97f31) | docs(sprint4): add deployment evidence and build verification | Sin cuerpo adicional | 28/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [546b666](https://github.com/Startup-Chapa/project-report/commit/546b6660aeb7c2126275251529cc3ffcd5b5adca) | docs(sprint4): add execution evidence and integration test results | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [ff140da](https://github.com/Startup-Chapa/backend-bicigo/commit/ff140daf423d3ecd89cdefe70c8e0e3178f04c96) | feat(Iam): keep JWT simple without password hashing | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [0067b7f](https://github.com/Startup-Chapa/project-report/commit/0067b7f350c79b615dcf56551a56d6e74b85b5d5) | fix(readme): render class diagrams inline | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [091a849](https://github.com/Startup-Chapa/project-report/commit/091a849601ef6457fbd283470074f60e722cda34) | fix(chapter4): render class diagrams inline and normalize trip path | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [708ba64](https://github.com/Startup-Chapa/backend-bicigo/commit/708ba6475349a985cdfa6763bd40170c7f0e9e8a) | chore(local): use local MySQL connection | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [c4b5a57](https://github.com/Startup-Chapa/backend-bicigo/commit/c4b5a573e297c7890331b1b1edadbe4fc15da51c) | chore(EFC): use migrations only and regenerate initial migration | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/project-report | develop | [8c34033](https://github.com/Startup-Chapa/project-report/commit/8c34033a76dba7bbcb120c58e4fb9585941fadb8) | fix(readme): repair missing image links and chapter navigation | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [e49bff9](https://github.com/Startup-Chapa/project-report/commit/e49bff98962b9b739cadd4d0968d71d174c892c3) | docs(chapter5): synchronize sprint 4 and restore image references | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | develop | [050f91c](https://github.com/Startup-Chapa/project-report/commit/050f91cd74c3f1b6e6d8304308b515f08f0f6271) | merge(sprint4): integrate sprint 4 documentation into develop | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | feature/chapter5-sprint-4, develop | [0f6e382](https://github.com/Startup-Chapa/project-report/commit/0f6e38238cf51a32911d076f247fe79ae4360b9b) | docs(sprint4): update planning, backlog, development and REST service evidence | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/project-report | feature/chapter5-sprint-4, develop | [8a31b3f](https://github.com/Startup-Chapa/project-report/commit/8a31b3f3ffa3cb45439a62afa9f240eff3d8f045) | docs(sprint4): add sprint planning, backlog and implementation evidence | Sin cuerpo adicional | 27/11/2026 | Rodrigov233 |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [591f26c](https://github.com/Startup-Chapa/backend-bicigo/commit/591f26c6939ac5aadb840a36428ebc13607ff27d) | fix(Iam): resolve BCrypt namespace conflict | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | feature/jwt-iam, develop, main | [63311ff](https://github.com/Startup-Chapa/backend-bicigo/commit/63311ff2fa6e3c1ed55d82b25be80f913a61e8f9) | feat(Iam): add JWT authentication | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/frontend-bicigo | feature/corrections, develop, main | [b9e9646](https://github.com/Startup-Chapa/frontend-bicigo/commit/b9e96460d1596bf11b0a8113a1caf32ffad6163a) | feat:Resolving some internal problems | — | 26/11/2026 | TheEngineEdu |
| Startup-Chapa/project-report | main, develop | [d679644](https://github.com/Startup-Chapa/project-report/commit/d6796445feffea4adf304fc6e38902c610e00271) | feat(README): add student outcome feats for TB2 | Sin cuerpo adicional | 26/11/2026 | Adrian5102 |
| Startup-Chapa/project-report | main, develop | [791e8ce](https://github.com/Startup-Chapa/project-report/commit/791e8ce5dc253f79a05231c31da7609819037337) | Correcion de la fecha en la caratula | Sin cuerpo adicional | 26/11/2026 | Adrian5102 |
| Startup-Chapa/project-report | main, develop | [f30e9c1](https://github.com/Startup-Chapa/project-report/commit/f30e9c1f77e6f8f003d722365f2b0a61306b4f16) | fix(conclusions): fixed minor details | Sin cuerpo adicional | 24/11/2026 | Adrian5102 |
| Startup-Chapa/project-report | main, develop | [8d8cac5](https://github.com/Startup-Chapa/project-report/commit/8d8cac5cea25316fd42e2228d7e1c3370179686d) | feat(conclusions): add recomendations | Sin cuerpo adicional | 24/11/2026 | Adrian5102 |

**Backend Development: JWT Authentication**

El commit 63311ff incorpora mecanismos de autenticación mediante JSON Web Tokens en el Bounded Context IAM. Los cambios comprenden servicios de generación de tokens, hashing de contraseñas mediante BCrypt, recursos REST y modificaciones en la configuración de la aplicación.

| Architectural Layer | Component | Development Evidence |
|---|---|---|
| Domain | User | Actualización del agregado de usuarios. |
| Domain | SignInCommand | Incorporación del comando de autenticación. |
| Application | UserCommandService | Actualización de la lógica de gestión de usuarios. |
| Application | IHashingService | Incorporación de la abstracción de hashing. |
| Application | ITokenService | Incorporación de la abstracción de tokens. |
| Infrastructure | HashingService | Implementación del servicio BCrypt. |
| Infrastructure | TokenService | Incorporación del servicio JWT. |
| Infrastructure | TokenSettings | Configuración de parámetros relacionados con tokens. |
| Interfaces | TokensController | Incorporación del controlador REST de tokens. |
| Interfaces | SignInResource | Incorporación del recurso de autenticación. |
| Interfaces | AuthenticatedUserResource | Incorporación del recurso de usuario autenticado. |
| Configuration | Program.cs | Actualización de la configuración del backend. |

**Code Change Statistics**

| Commit | Files Changed | Additions | Deletions |
|---|---:|---:|---:|
| 63311ff | 27 | 391 | 48 |
| 591f26c | 1 | 2 | 2 |

El commit 591f26c corrige un conflicto de namespace relacionado con BCrypt, complementando la implementación inicial de autenticación.

Estos cambios se originaron en feature/jwt-iam y forman parte del historial integrado en develop y main al 02/12/2026. La revisión posterior incorpora autorización JWT y BCrypt; el despliegue en Railway requiere verificación independiente.

**Authentication Architecture**

```mermaid
flowchart TD
    A[Web Application] --> B[REST Authentication Interface]
    B --> C[SignInCommand]
    C --> D[UserCommandService]
    D --> E[User Repository]
    D --> F[BCrypt Hashing Service]
    D --> G[JWT Token Service]
    E --> H[(MySQL)]
    G --> I[Authenticated User Resource]
    I --> A
```

*Figura: representación conceptual de los componentes de autenticación incorporados en la rama feature/jwt-iam.*

**Updated Frontend and Backend Development Evidence (02/12/2026)**

| Component | Verified change | Evidence |
|---|---|---|
| Frontend — Billing / Trip | Correcciones en stores, adaptadores, rutas y vista del mapa de viajes. | [b9e9646](https://github.com/Startup-Chapa/frontend-bicigo/commit/b9e96460d1596bf11b0a8113a1caf32ffad6163a) |
| Frontend — Firebase | Actualización de la configuración de hosting. | [6a31884](https://github.com/Startup-Chapa/frontend-bicigo/commit/6a31884b6f40f913bda06941c45e0b5a4df6d380) |
| Frontend — IAM | Configuración JWT en el cliente API, adaptador IAM y store de autenticación. | [516de72](https://github.com/Startup-Chapa/frontend-bicigo/commit/516de72246740a56681573d28ad8bdae514bb09f), [a017b79](https://github.com/Startup-Chapa/frontend-bicigo/commit/a017b7900623beb7e54497c42e79ff0ead4485a1) |
| Frontend — Fleet / Trip | Nuevo asistente de alquiler, selección de estación y bicicleta, rutas y traducciones ES/EN. | [0c86eb9](https://github.com/Startup-Chapa/frontend-bicigo/commit/0c86eb9ddcb5bdca039c3c428ac72f25e3113f5d) |
| Backend — EF Core | Regeneración de migración inicial; Program.cs en main utiliza Database.Migrate(). | [c4b5a57](https://github.com/Startup-Chapa/backend-bicigo/commit/c4b5a573e297c7890331b1b1edadbe4fc15da51c), [Program.cs](https://github.com/Startup-Chapa/backend-bicigo/blob/de7ce055c3d644d6442cf8045ea94be7c50bf3c7/backend-bicigo/Program.cs) |
| Backend — IAM | Tras una simplificación temporal de JWT, se incorpora BCrypt, validación de roles y autorización JWT en la revisión del 01/12. | [ff140da](https://github.com/Startup-Chapa/backend-bicigo/commit/ff140daf423d3ecd89cdefe70c8e0e3178f04c96), [91c5bb5](https://github.com/Startup-Chapa/backend-bicigo/commit/91c5bb52a29bfcc349dbe6112527e88e9ffc85ae) |
| Backend — Fleet | Incorporación de operación POST en BicyclesController. | [a9a480a](https://github.com/Startup-Chapa/backend-bicigo/commit/a9a480a442ee3058c7893047449fd3ce6c7363af) |

Los enlaces son evidencia directa de desarrollo. Las capturas anteriores se conservan como evidencia histórica; la ejecución de la revisión actual requiere nuevas pruebas y capturas.

**Development Contribution Summary**

| Team Member | GitHub Username | Frontend | Backend | Project Report | Landing Page | Changes (non-merge) | Merges | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Adrian Armestar | Adrian5102 | 0 | 0 | 4 | 2 | 6 | 0 | 6 |
| Eduardo Aguirre | TheEngineEdu | 6 | 4 | 0 | 0 | 4 | 6 | 10 |
| José María Franco | VoltTrd | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Juan David Ayllon | JuanDPAUC | 3 | 7 | 6 | 0 | 15 | 1 | 16 |
| Rodrigo Velasquez | Rodrigov233 | 0 | 0 | 12 | 0 | 11 | 1 | 12 |
| **Total** | | 9 | 11 | 22 | 2 | 36 | 8 | **44** |

Los 20 commits de frontend y backend comprenden 13 cambios individuales y 7 merges. El conteo no mide horas trabajadas, complejidad, pruebas, reuniones ni contribuciones locales no publicadas. Los commits de documentación posteriores a este corte no forman parte del recuento.

**Pull Request Review**

Se verificaron cinco Pull Requests técnicos fusionados durante el periodo en horario de Lima. Los PR del 12/11 en Lima no se incluyen en el Sprint 4.

| Repository | Pull Request | Source → Target | Merged on (Lima) | GitHub User |
|---|---|---|---|---|
| backend-bicigo | [#9](https://github.com/Startup-Chapa/backend-bicigo/pull/9) | feature/jwt-iam → develop | 29/11/2026 | TheEngineEdu |
| backend-bicigo | [#10](https://github.com/Startup-Chapa/backend-bicigo/pull/10) | feature/jwt-iam → develop | 02/12/2026 | TheEngineEdu |
| backend-bicigo | [#11](https://github.com/Startup-Chapa/backend-bicigo/pull/11) | develop → main | 02/12/2026 | TheEngineEdu |
| frontend-bicigo | [#3](https://github.com/Startup-Chapa/frontend-bicigo/pull/3) | feature/corrections → develop | 02/12/2026 | TheEngineEdu |
| frontend-bicigo | [#4](https://github.com/Startup-Chapa/frontend-bicigo/pull/4) | develop → main | 02/12/2026 | TheEngineEdu |

La integración en main se acredita por los PR y el historial de commits; no constituye evidencia de un despliegue exitoso ni de pruebas funcionales aprobadas.

**GitHub Development Evidence**

<!-- S4-DEVELOPMENT-IMAGES-START -->

![github-backend-commits](./Resources/chapter5/sprint4/github-backend-commits.png)

*Figura: Historial de commits de la rama feature/jwt-iam del backend, evidenciando la implementacion de JWT y la correccion de BCrypt.*

![github-jwt-implementation](./Resources/chapter5/sprint4/github-jwt-implementation.png)

*Figura: Implementacion de autenticacion JWT mediante el commit 63311ff, con 27 archivos modificados, 391 lineas agregadas y 48 eliminadas.*

![github-report-commits](./Resources/chapter5/sprint4/github-report-commits.png)

*Figura: Historial de contribuciones del Project Report durante el Sprint 4.*

<!-- S4-DEVELOPMENT-IMAGES-END -->

**Development References**

- [Backend JWT implementation](https://github.com/Startup-Chapa/backend-bicigo/tree/feature/jwt-iam)
- [Backend JWT commit history](https://github.com/Startup-Chapa/backend-bicigo/commits/feature/jwt-iam/)
- [Frontend development history](https://github.com/Startup-Chapa/frontend-bicigo/commits/develop/)
- [Frontend main commit history](https://github.com/Startup-Chapa/frontend-bicigo/commits/main/)
- [Backend main commit history](https://github.com/Startup-Chapa/backend-bicigo/commits/main/)
- [Sprint 4 documentation history](https://github.com/Startup-Chapa/project-report/commits/feature/chapter5-sprint-4/)

El historial permite mantener la trazabilidad de los cambios técnicos y documentales del Sprint 4. La validación de su funcionamiento se desarrolla en Execution Evidence for Sprint Review.


**Evidencias documentales complementarias — develop**

La revisión del 02/12/2026 confirma 8 commits del frontend en develop (SHA `6ba1b25`) y 10 del backend en develop (SHA `6e25df1`): 18 commits, de los cuales 13 son cambios individuales y 5 son merges. Los dos merges exclusivos de main se conservan como evidencia complementaria; por ello el recuento técnico general es de 20 commits únicos.

- [Resumen de commits y Pull Requests](./Resources/chapter5/sprint4/commits/README.md)
- [Evidencia de commits del frontend](./Resources/chapter5/sprint4/commits/frontend-commits.md)
- [Evidencia de commits del backend](./Resources/chapter5/sprint4/commits/backend-commits.md)

<!-- SPRINT4-COMMITS-END -->

<!-- S4-TRACEABILITY-START -->
**Requirements Traceability Matrix**

| Story ID | Funcionalidad | Contexto | Verificacion tecnica |
|---|---|---|---|
| US-01 | Registro de usuario | IAM | Contrato de creacion y validacion de datos. |
| US-02 | Inicio de sesion | IAM | Credenciales validas, invalidas y estado de sesion. |
| US-03 | Recuperacion de contrasena | IAM | Disponibilidad del servicio y respuesta al usuario. |
| US-07 | Bicicletas cercanas | Fleet | Consulta de bicicletas y estaciones disponibles. |
| US-08 | Detalle de bicicleta | Fleet | Identificador, informacion y estado del recurso. |
| US-09 | Busqueda por zona | Fleet | Filtrado y resultados vacios. |
| US-11 | Inicio de alquiler | Trip | Creacion del viaje y disponibilidad de bicicleta. |
| US-13 | Viaje activo | Trip | Recuperacion del estado y datos asociados. |
| US-15 | Finalizacion de alquiler | Trip | Transicion de estado y persistencia. |
| US-16 | Metodo de pago | Billing | Validacion del recurso y datos no sensibles. |
| US-17 | Consulta de tarifa | Billing | Correspondencia de precios y condiciones. |
| US-19 | Suscripcion mensual | Billing | Creacion y consulta de suscripciones. |
| US-26 | Reporte de bicicleta | Maintenance | Registro de incidencia y persistencia. |
| US-29 | Seguimiento | Maintenance | Consulta del reporte y su estado. |
| US-33 | Gestion de incidencias | Maintenance | Transiciones de estado y permisos. |

Esta matriz relaciona los requerimientos seleccionados con los contextos y las verificaciones tecnicas propuestas. No constituye una declaracion de cumplimiento de las historias.
<!-- S4-TRACEABILITY-END -->

#### 5.2.4.5. Execution Evidence for Sprint Review

La revisión de ejecución se orienta a demostrar que las vistas consumen servicios reales y que los cambios persisten tras recargar la aplicación. Se presentan las evidencias obtenidas durante la revisión del incremento, diferenciando las pruebas visuales, las consultas REST verificadas y las funcionalidades cuya integración permanece pendiente.

| Contexto | Escenario a verificar | Evidencia requerida | Resultado |
|---|---|---|---|
| IAM | Registro, acceso válido e inválido, perfil | Capturas de interfaz y respuesta API sin exponer credenciales | Validación visual parcial |
| Fleet | Consulta de bicicletas y estaciones | Listado, detalle y respuesta HTTP | Consultas REST verificadas |
| Trip | Inicio, viaje activo y finalización | Secuencia de pantallas y estados persistidos | Validación visual parcial |
| Billing | Consulta de planes y gestión de suscripción | Respuesta API y estado de suscripción; identificar si el pago es simulado | Validación visual parcial |
| Maintenance | Creación y seguimiento de incidencia | Formulario, reporte creado, historial y verificación tras recarga | Integración pendiente |
| Transversal | Error de red, navegación y traducciones | Capturas de mensajes de error y vistas ES/EN | Validación parcial ES/EN y responsive |

**Video de ejecución:** pendiente de enlace y marcas de tiempo. Las capturas obtenidas se presentan a continuación y se almacenan dentro de `Resources/chapter5/sprint4/`.

<!-- S4-TESTING-START -->
**Functional and Integration Test Cases**

| Test ID | Story ID | Escenario | Resultado esperado | Estado |
|---|---|---|---|---|
| TC4-01 | US-01 | Registro con datos validos | Usuario registrado y respuesta coherente con el contrato. | Pendiente |
| TC4-02 | US-01 | Datos incompletos | Validacion y ausencia de registros invalidos. | Pendiente |
| TC4-03 | US-02 | Inicio de sesion valido | Acceso al flujo autorizado. | Parcial: acceso con perfil demo |
| TC4-04 | US-02 | Credenciales incorrectas | Acceso rechazado y mensaje comprensible. | Pendiente |
| TC4-05 | US-03 | Recuperacion de acceso | Respuesta consistente con el servicio disponible. | Pendiente |
| TC4-06 | US-07 | Consulta de bicicletas | Listado obtenido mediante la API. | Passed: HTTP 200 y listado visible |
| TC4-07 | US-08 | Bicicleta inexistente | Manejo correcto del recurso no encontrado. | Pendiente |
| TC4-08 | US-09 | Zona sin bicicletas | Estado vacio sin errores de interfaz. | Pendiente |
| TC4-09 | US-11 | Inicio de viaje | Registro y estado inicial persistidos. | Pendiente |
| TC4-10 | US-13 | Consulta de viaje activo | Informacion actual del viaje. | Pendiente |
| TC4-11 | US-15 | Finalizacion de viaje | Estado final consistente. | Pendiente |
| TC4-12 | US-16 | Metodo de pago invalido | Validacion sin exponer informacion financiera. | Pendiente |
| TC4-13 | US-17 | Consulta de planes y tarifas | Valores coherentes con la API. | Parcial: planes visibles |
| TC4-14 | US-19 | Registro de suscripcion | Estado de suscripcion verificable. | Pendiente |
| TC4-15 | US-26 | Creacion de reporte | Incidencia registrada en el backend. | Blocked: integración pendiente |
| TC4-16 | US-29 | Consulta posterior a recarga | Reporte persistente y accesible. | Blocked: persistencia no verificada |
| TC4-17 | US-33 | Cambio de estado | Historial coherente y permisos verificados. | Blocked: servicio no conectado |
| TC4-18 | Transversal | API no disponible | Mensaje de error y recuperacion de interfaz. | Pendiente |
| TC4-19 | Transversal | Cambio de idioma | Interfaz consistente en ES y EN. | Parcial: cambio ES/EN verificado en Dashboard |
| TC4-20 | Transversal | Acceso desde Firebase | Comunicacion HTTPS con el backend. | Parcial: conexión verificada para Fleet |

**Integration Evidence Protocol**

Para cada escenario ejecutado se registrara:

1. Identificador del caso de prueba.
2. Version o commit de la aplicacion.
3. Captura de la interfaz.
4. Peticion HTTP y codigo de respuesta.
5. Resultado obtenido y observaciones.
6. Estado Passed, Failed o Blocked.

Las pruebas deberan realizarse con cuentas y datos de prueba autorizados.
<!-- S4-TESTING-END -->

<!-- S4-EXECUTION-IMAGES-START -->

**Web Application Execution Evidence**

Durante el Sprint Review se revisaron las vistas de BiciGO publicadas en Firebase Hosting, utilizando el perfil Operador Demo.

[Frontend Web Application](https://example-pro-d6e84.web.app/)

**Evidence S4-E01: Login**

![Login](./Resources/chapter5/sprint4/execution-login.jpeg)

*Figura: Interfaz de inicio de sesión con campos de correo electrónico y contraseña.*

**Evidence S4-E02: User Registration**

![User Registration](./Resources/chapter5/sprint4/execution-register.jpeg)

*Figura: Formulario de registro de usuarios y campos requeridos.*

**Evidence S4-E03: Dashboard**

![Dashboard](./Resources/chapter5/sprint4/execution-dashboard.jpeg)

*Figura: Acceso al panel principal mediante el perfil Operador Demo.*

**Evidence S4-E04: Station Management**

![Station Management](./Resources/chapter5/sprint4/execution-stations.jpeg)

*Figura: Visualización de estaciones, capacidad y disponibilidad de espacios.*

**Evidence S4-E05: Bicycle Management**

![Bicycle Management](./Resources/chapter5/sprint4/execution-bicycles.jpeg)

*Figura: Listado de bicicletas, códigos QR, estados y estaciones asociadas.*

**Evidence S4-E06: Trip Management**

![Trip Management](./Resources/chapter5/sprint4/execution-trip.jpeg)

*Figura: Visualización del historial de viajes. No se registraron viajes en la captura.*

**Evidence S4-E07: Billing and Subscriptions**

![Billing and Subscriptions](./Resources/chapter5/sprint4/execution-billing.jpeg)

*Figura: Comparación del plan por uso y la suscripción Pro de S/ 30.00 mensuales.*

**Evidence S4-E08: Damage Reports**

![Damage Reports](./Resources/chapter5/sprint4/execution-maintenance.jpeg)

*Figura: Formulario de reporte de averías. La conexión al servicio se encuentra pendiente.*

**Evidence S4-E09: Maintenance Management**

![Maintenance Management](./Resources/chapter5/sprint4/execution-maintenance-management.jpeg)

*Figura: Panel administrativo de incidencias, indicadores y filtros por estado.*

**Evidence S4-E10: REST API Integration**

![REST API Integration](./Resources/chapter5/sprint4/execution-api.jpeg)

*Figura: Solicitudes XHR bike-points y bicycles con respuesta HTTP 200 desde el backend.*

**Evidence S4-E11: Responsive Design**

![Responsive Design](./Resources/chapter5/sprint4/execution-responsive.jpeg)

*Figura: Adaptación del Dashboard a una pantalla estrecha con distribución vertical.*

**Evidence S4-E12: Internationalization**

![Internationalization](./Resources/chapter5/sprint4/execution-english.jpeg)

*Figura: Cambio de idioma de inglés a español en el Dashboard.*

**REST API Integration Results**

| Resource | Request Type | HTTP Status | Response Time | Transferred |
|---|---|---|---|---|
| bike-points | XHR | 200 OK | 2.81 s | 313 B |
| bicycles | XHR | 200 OK | 2.89 s | 366 B |

Las consultas realizadas desde el frontend acreditan la comunicación con el backend desplegado en Railway para los recursos del contexto Fleet & Station Management.

**Test Execution Summary**

| Estado | Cantidad |
|---|---:|
| Passed | 1 |
| Partial | 4 |
| Blocked | 3 |
| Pending | 12 |
| Total | 20 |

**Observaciones y oportunidades de mejora**

- Fleet: las consultas de estaciones y bicicletas respondieron correctamente.
- IAM: el acceso al Dashboard está acreditado visualmente; falta verificar la autenticación REST.
- Trip Management: no se acredita el ciclo completo de alquiler.
- Billing: los planes están disponibles visualmente; falta verificar la contratación y el pago.
- Maintenance: las vistas están implementadas, pero su integración con el backend permanece pendiente.
- Responsive Design: se recomienda optimizar el espacio ocupado por el menú de navegación.
- Internationalization: el cambio de idioma funciona en el Dashboard, aunque existen etiquetas pendientes de traducción en otros módulos.

<!-- S4-EXECUTION-IMAGES-END -->

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

La documentación de servicios parte de OpenAPI y Scalar del backend implementado en Sprint 3. Durante el Sprint 4 se deberá contrastar cada recurso con los métodos, parámetros, recursos JSON, códigos de respuesta y reglas de autorización utilizados desde el frontend.

| Contexto | Recursos REST de referencia (Sprint 3) |
|---|---|
| IAM | `/api/v1/users`, `/api/v1/user-notifications` |
| Fleet | `/api/v1/bicycles`, `/api/v1/bike-points`, `/api/v1/bicycle-assignments` |
| Trip | `/api/v1/trips`, `/api/v1/trip-users`, `/api/v1/trip-route-points`, `/api/v1/trip-photo-evidences`, `/api/v1/qr-validations` |
| Billing | `/api/v1/plans`, `/api/v1/plan-features`, `/api/v1/payments`, `/api/v1/payment-methods`, `/api/v1/subscriptions` |
| Maintenance | `/api/v1/maintenance-reports`, `/api/v1/maintenance-status-histories` |

Documentación publicada según el Sprint 3: [Scalar — BiciGO API](https://backend-bicigo-production.up.railway.app/scalar/v1). El acceso actual y la versión de los contratos requieren revalidación. No se acredita autenticación JWT, recuperación real de contraseña ni pasarela de pago por la mera existencia de los recursos anteriores.

<!-- S4-REST-DOCUMENTATION-START -->

**RESTful Web Services - Technical Documentation**

Los servicios REST de BiciGO se implementan mediante ASP.NET Core y C#, organizados por Bounded Contexts. Cada controlador expone operaciones HTTP que permiten consultar, registrar o actualizar recursos del dominio.

- Framework: ASP.NET Core.
- Lenguaje: C#.
- ORM: Entity Framework Core.
- Base de datos: MySQL.
- API Documentation: OpenAPI y Scalar.
- Backend Hosting: Railway.

**Base URL:** https://backend-bicigo-production.up.railway.app

**API Reference:** [Scalar OpenAPI](https://backend-bicigo-production.up.railway.app/scalar/v1)

### Identity and Access Management

| HTTP Method | Endpoint | Parameters / Resource | Expected HTTP Status |
|---|---|---|---|
| GET | /api/v1/users | email (optional) | 200 |
| GET | /api/v1/users/{id} | User ID | 200, 404 |
| POST | /api/v1/users | CreateUserResource | 201, 400, 409, 500 |
| PATCH | /api/v1/users/{id} | UpdateUserResource | 200, 404 |
| DELETE | /api/v1/users/{id} | User ID | 204, 404 |
| GET | /api/v1/user-notifications | userId (optional) | 200 |
| GET | /api/v1/user-notifications/{id} | Notification ID | 200, 404 |
| POST | /api/v1/user-notifications | CreateUserNotificationResource | 201, 400 |
| PATCH | /api/v1/user-notifications/{id}/read | Notification ID | 200, 404 |

Los controladores permiten gestionar usuarios y notificaciones. La existencia de estos recursos no demuestra por si sola una autenticacion JWT ni un servicio de recuperacion de contrasena.

### Fleet and Station Management

| HTTP Method | Endpoint | Parameters / Resource | Expected HTTP Status |
|---|---|---|---|
| GET | /api/v1/bicycles | None | 200 |
| GET | /api/v1/bicycles/{id} | Bicycle ID | 200, 404 |
| POST | /api/v1/bicycles | CreateBicycleResource | 201, 400, 409 |
| PUT | /api/v1/bicycles/{id} | CreateBicycleResource | 200, 400, 404 |
| DELETE | /api/v1/bicycles/{id} | Bicycle ID | 204, 404 |
| GET | /api/v1/bike-points | None | 200 |
| GET | /api/v1/bike-points/{id} | BikePoint ID | 200, 404 |
| POST | /api/v1/bike-points | CreateBikePointResource | 201, 400 |
| PUT | /api/v1/bike-points/{id} | CreateBikePointResource | 200, 400, 404 |
| DELETE | /api/v1/bike-points/{id} | BikePoint ID | 204, 404, 409 |
| GET | /api/v1/bicycle-assignments | bicycleId, bikePointId | 200 |
| GET | /api/v1/bicycle-assignments/{id} | Assignment ID | 200, 404 |
| POST | /api/v1/bicycle-assignments | CreateBicycleAssignmentResource | 201, 400 |

El contexto Fleet centraliza la gestion de bicicletas, estaciones y asignaciones. Entre sus reglas se identifica la validacion de codigos duplicados y la restriccion de eliminacion de estaciones que conservan bicicletas asignadas.

### Trip Management

| HTTP Method | Endpoint | Parameters / Resource | Expected HTTP Status |
|---|---|---|---|
| GET | /api/v1/trips | userId (optional) | 200 |
| GET | /api/v1/trips/{id} | Trip ID | 200, 404 |
| POST | /api/v1/trips | CreateTripResource | 201, 400, 409 |
| PUT | /api/v1/trips/{id} | TripResource | 200, 400, 404, 409 |
| POST | /api/v1/trips/{id}/finish | FinishTripResource | 200, 400, 404, 409 |
| DELETE | /api/v1/trips/{id} | Trip ID | 204, 404 |
| GET | /api/v1/trip-users | userId (optional) | 200 |
| GET | /api/v1/trip-users/{id} | ID | 200, 404 |
| POST | /api/v1/trip-users | CreateTripUserResource | 201, 400, 409 |
| GET | /api/v1/trip-route-points | tripId (optional) | 200 |
| GET | /api/v1/trip-route-points/{id} | ID | 200, 404 |
| POST | /api/v1/trip-route-points | CreateTripRoutePointResource | 201, 400, 404, 409 |
| GET | /api/v1/trip-photo-evidences | tripId (optional) | 200 |
| GET | /api/v1/trip-photo-evidences/{id} | ID | 200, 404 |
| POST | /api/v1/trip-photo-evidences | CreateTripPhotoEvidenceResource | 201, 400, 404 |
| GET | /api/v1/qr-validations | tripId (optional) | 200 |
| GET | /api/v1/qr-validations/{id} | ID | 200, 404 |
| POST | /api/v1/qr-validations | CreateQrValidationResource | 201, 400, 404, 409 |

El contexto Trip proporciona operaciones para administrar viajes, registrar coordenadas, almacenar referencias de evidencias fotograficas y gestionar validaciones QR.

La finalizacion del viaje requiere una distancia valida. Los puntos de ruta solamente pueden registrarse para viajes en progreso, segun las reglas identificadas en los controladores.

### Billing and Subscriptions

| HTTP Method | Endpoint | Parameters / Resource | Expected HTTP Status |
|---|---|---|---|
| GET | /api/v1/plans | None | 200 |
| GET | /api/v1/plans/{id} | Plan ID | 200, 404 |
| GET | /api/v1/plan-features | planId (optional) | 200 |
| GET | /api/v1/plan-features/{id} | ID | 200, 404 |
| POST | /api/v1/plan-features | CreatePlanFeatureResource | 201, 400 |
| GET | /api/v1/paymentmethods | userId (optional) | 200 |
| GET | /api/v1/paymentmethods/{id} | ID | 200, 404 |
| POST | /api/v1/paymentmethods | CreatePaymentMethodResource | 201, 400 |
| GET | /api/v1/payments | userId, subscriptionId | 200 |
| GET | /api/v1/payments/{id} | Payment ID | 200, 404 |
| POST | /api/v1/payments | CreatePaymentResource | 201, 400 |
| GET | /api/v1/subscriptions | userId (optional) | 200 |
| GET | /api/v1/subscriptions/{id} | Subscription ID | 200, 404 |
| POST | /api/v1/subscriptions | CreateSubscriptionResource | 201, 400 |

El controlador PaymentMethods utiliza el token [controller] en su atributo Route. La ruta indicada debe contrastarse con el documento OpenAPI desplegado, especialmente antes de integrarla con los adaptadores del frontend.

Los registros de pagos y metodos de pago no acreditan por si mismos la existencia de una pasarela financiera productiva.

### Maintenance

| HTTP Method | Endpoint | Parameters / Resource | Expected HTTP Status |
|---|---|---|---|
| GET | /api/v1/maintenance-reports | bikeId, status | 200 |
| GET | /api/v1/maintenance-reports/{id} | Report ID | 200, 404 |
| POST | /api/v1/maintenance-reports | CreateMaintenanceReportResource | 201, 400 |
| POST | /api/v1/maintenance-reports/{bikeId}/status | UpdateBikeStatusResource | 204, 400, 404 |
| GET | /api/v1/maintenance-status-histories | bikeId, maintenanceReportId | 200 |
| GET | /api/v1/maintenance-status-histories/{id} | History ID | 200, 404 |
| POST | /api/v1/maintenance-status-histories | CreateMaintenanceStatusHistoryResource | 201, 400 |

El contexto Maintenance administra los reportes de incidencias y su historial. La operacion de cambio de estado valida los valores AVAILABLE y MAINTENANCE.

**Summary of REST Operations**

| Bounded Context | Controllers | HTTP Operations |
|---|---:|---:|
| IAM | 2 | 9 |
| Fleet | 3 | 13 |
| Trip | 5 | 18 |
| Billing | 5 | 14 |
| Maintenance | 2 | 7 |
| Total | 17 | 61 |

Los metodos, recursos y codigos HTTP se obtuvieron mediante la revision del codigo fuente de los controladores. Los codigos corresponden a respuestas declaradas o identificadas en la implementacion, no a resultados de pruebas ejecutadas.

**HTTP Status Code Interpretation**

| Code | Meaning | Application |
|---|---|---|
| 200 | OK | Consulta o actualizacion exitosa. |
| 201 | Created | Creacion de un recurso. |
| 204 | No Content | Operacion exitosa sin cuerpo de respuesta. |
| 400 | Bad Request | Datos invalidos o incumplimiento de validaciones. |
| 404 | Not Found | Recurso inexistente. |
| 409 | Conflict | Duplicidad o conflicto con reglas del dominio. |
| 500 | Internal Server Error | Error interno del servidor. |

**Source Code References**

- [IAM Controllers](https://github.com/Startup-Chapa/backend-bicigo/tree/main/backend-bicigo/Iam/Interfaces/REST)
- [Fleet Controllers](https://github.com/Startup-Chapa/backend-bicigo/tree/main/backend-bicigo/Fleet/Interfaces/REST)
- [Trip Controllers](https://github.com/Startup-Chapa/backend-bicigo/tree/main/backend-bicigo/Trip/Interfaces/REST)
- [Billing Controllers](https://github.com/Startup-Chapa/backend-bicigo/tree/main/backend-bicigo/Billing/Interfaces/REST)
- [Maintenance Controllers](https://github.com/Startup-Chapa/backend-bicigo/tree/main/backend-bicigo/Maintenance/Interfaces/REST)

**Database Migration Observation**

En la revisión histórica de Program.cs del 27/11/2026 se observó Database.EnsureCreated(). Al 02/12/2026 se verificó en main el uso de Database.Migrate(), relacionado con el commit [c4b5a57](https://github.com/Startup-Chapa/backend-bicigo/commit/c4b5a573e297c7890331b1b1edadbe4fc15da51c). La aplicación efectiva de la migración requiere pruebas.

[Source code - Program.cs](https://github.com/Startup-Chapa/backend-bicigo/blob/main/backend-bicigo/Program.cs)

<!-- S4-REST-DOCUMENTATION-END -->

<!-- S4-SCALAR-EVIDENCE-START -->

**OpenAPI and Scalar Documentation Evidence**

**General API Documentation**

![Scalar Overview](./Resources/chapter5/sprint4/scalar-overview.jpeg)

*Figura: Documentación general de los servicios REST de BiciGO.*

**Identity and Access Management**

![Scalar IAM](./Resources/chapter5/sprint4/scalar-iam.jpeg)

*Figura: Documentación del endpoint POST /api/v1/Users.*

**Fleet and Station Management**

![Scalar Fleet](./Resources/chapter5/sprint4/scalar-fleet.jpeg)

*Figura: Documentación del endpoint GET /api/v1/Bicycles.*

**Trip Management**

![Scalar Trip](./Resources/chapter5/sprint4/scalar-trip.jpeg)

*Figura: Documentación del endpoint POST /api/v1/Trips/{id}/finish.*

**Billing and Subscriptions**

![Scalar Billing](./Resources/chapter5/sprint4/scalar-billing.jpeg)

*Figura: Documentación del endpoint GET /api/v1/Plans.*

**Maintenance**

![Scalar Maintenance](./Resources/chapter5/sprint4/scalar-maintenance.jpeg)

*Figura: Documentación del endpoint POST /api/v1/maintenance-reports.*

<!-- S4-SCALAR-EVIDENCE-END -->


#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4, el equipo realizó la revisión de la infraestructura de despliegue de BiciGO, verificando la disponibilidad de la aplicación web, los servicios REST, la estructura de almacenamiento y la compilación local de los componentes de software.

La arquitectura utiliza Firebase Hosting para la Single Page Application desarrollada con Vue.js, Railway para el backend ASP.NET Core y MySQL como sistema de gestión de base de datos relacional.

**Deployment Architecture**

```mermaid
flowchart LR
    U[Usuario] --> F[Firebase Hosting]
    F --> V[Vue.js Web Application]
    V -->|HTTPS REST API| B[ASP.NET Core - Railway]
    B -->|Entity Framework Core| D[(MySQL)]
    D --> P[Persistent Volume]
    B --> S[Scalar OpenAPI]
```

**Deployed Software Components**

| Producto | Plataforma | URL | Estado |
|---|---|---|---|
| Landing Page | GitHub Pages | https://startup-chapa.github.io/Landing-Page/ | Documentado en Sprint 1 |
| Frontend | Firebase Hosting | https://example-pro-d6e84.web.app/ | Publicado y verificado |
| Backend | Railway | https://backend-bicigo-production.up.railway.app/ | Online |
| REST API Documentation | Scalar | https://backend-bicigo-production.up.railway.app/scalar/v1 | Disponible |
| Database | MySQL en Railway | Acceso interno | Estructura verificada |

**Firebase Hosting Deployment**

| Indicador | Resultado |
|---|---|
| Proyecto | 202620-Example-pro |
| Versión publicada | 9d4c58 |
| Último despliegue visible | 12/11/2026 - 22:50 |
| Dominio principal | example-pro-d6e84.web.app |
| Dominio alternativo | example-pro-d6e84.firebaseapp.com |
| Plan | Spark |
| Historial de versiones | Disponible |

La revisión acredita la disponibilidad del frontend publicado. La versión visible corresponde al 12 de noviembre de 2026, por lo que no se atribuye un nuevo despliegue al Sprint 4.

**Railway Backend Deployment**

| Indicador | Resultado |
|---|---|
| Proyecto | attractive-compassion |
| Servicio | backend-bicigo |
| Entorno | production |
| Estado | Online / Active |
| Deployment | Successful |
| Región | US East |
| Réplicas | 1 |
| Origen del despliegue | GitHub |
| Antigüedad visible | 15 días |

La comunicación entre el frontend publicado y el backend se verificó mediante las solicitudes XHR de los recursos bike-points y bicycles, las cuales devolvieron HTTP 200, según las evidencias del apartado 5.2.4.5.

**MySQL Database Infrastructure**

La infraestructura contiene un servicio MySQL asociado al volumen mysql-volume. Se identificaron 17 tablas distribuidas entre los contextos del dominio.

| Bounded Context | Tablas observadas |
|---|---:|
| Identity and Access Management | 2 |
| Fleet and Station Management | 3 |
| Trip Management | 5 |
| Billing and Subscriptions | 5 |
| Maintenance | 2 |
| Total | 17 |

La revisión confirma la existencia de la estructura de almacenamiento. No se realizaron modificaciones sobre las tablas ni pruebas completas de persistencia mediante operaciones de escritura.

Se observaron dos cambios pendientes en el servicio MySQL de Railway, los cuales no fueron aplicados durante esta revisión.

**Frontend Build Verification**

Repositorio: https://github.com/Startup-Chapa/frontend-bicigo

```bash
git switch develop
npm ci
npm run build
```

| Indicador | Resultado |
|---|---|
| Rama | develop |
| Node.js | 26.0.0 |
| npm | 11.12.1 |
| Vite | 8.3.2 |
| Dependencias instaladas | 239 |
| Módulos transformados | 890 |
| Tiempo de compilación | 352 ms |
| Bundle principal | 1072.76 kB |
| Bundle principal gzip | 250.76 kB |
| Resultado | Passed |

La compilación generó correctamente el directorio dist. Se identificaron nueve vulnerabilidades reportadas por npm, ocho de severidad alta y una moderada, además de advertencias sobre dependencias obsoletas y tamaño del bundle.

Estas observaciones deberán atenderse mediante una revisión de dependencias y estrategias de code splitting.

**Backend Build Verification**

Repositorio: https://github.com/Startup-Chapa/backend-bicigo

```bash
dotnet --version
dotnet restore
dotnet build --configuration Release
```

| Indicador | Resultado |
|---|---|
| Rama | develop |
| Commit inspeccionado | 64d11d8 |
| SDK disponible | 11.0.100 |
| Target Framework | net10.0 |
| Restauración de dependencias | 15.9 s |
| Compilación Release | 3.6 s |
| Artefacto | backend-bicigo.dll |
| Resultado | Passed |

Inicialmente, la compilación presentó el error NETSDK1045 debido al uso de un SDK 7.0.302 incompatible con el framework objetivo. Tras actualizar el entorno de desarrollo, el proyecto compiló correctamente sin modificar su Target Framework.

<!-- S4-MIGRATIONS-START -->

**Entity Framework Core Migration Verification**

Se inspeccionaron los archivos de migración y la configuración de inicialización de la base de datos en el commit 64d11d8 de la rama develop.

| Elemento | Resultado |
|---|---|
| InitialCreate.cs | Encontrado |
| AppDbContextModelSnapshot.cs | Encontrado |
| Database.EnsureCreated() | Presente en Program.cs, línea 82 |
| Database.Migrate() | No encontrado en Program.cs |
| __EFMigrationsHistory | No visible en la captura de MySQL |
| Migraciones aplicadas en producción | No verificadas |
| Estado de la actividad | Pendiente de integración y validación |

La existencia de archivos de migración y el uso actual de Migrate() en main no acreditan su aplicación efectiva en producción. Se requiere respaldo, revisión y validación en un entorno de pruebas.

No se ejecutaron migraciones ni modificaciones sobre la base de datos de producción.

<!-- S4-MIGRATIONS-END -->

**Deployment Evidence**

**Evidence S4-D01: Firebase Hosting**

![Firebase Hosting](./Resources/chapter5/sprint4/deployment-firebase-hosting.jpeg)

*Figura: Consola de Firebase Hosting con la versión publicada, dominios e historial de despliegues.*

**Evidence S4-D02: Railway Service Architecture**

![Railway Service Architecture](./Resources/chapter5/sprint4/deployment-railway-architecture.jpeg)

*Figura: Arquitectura del entorno production con el backend, MySQL y el volumen de almacenamiento.*

**Evidence S4-D03: Railway Backend Deployment**

![Railway Backend Deployment](./Resources/chapter5/sprint4/deployment-railway-backend.jpeg)

*Figura: Servicio backend-bicigo activo, con despliegue exitoso en la región US East.*

**Evidence S4-D04: MySQL Database**

![MySQL Database](./Resources/chapter5/sprint4/deployment-railway-mysql.jpeg)

*Figura: Estructura de almacenamiento MySQL con las 17 tablas correspondientes a los cinco Bounded Contexts.*

**Evidence S4-D05: Frontend Build**

![Frontend Build](./Resources/chapter5/sprint4/deployment-frontend-build.jpeg)

*Figura: Compilación exitosa del frontend mediante Vite y generación de los archivos de producción.*

**Evidence S4-D06: Backend Build**

![Backend Build](./Resources/chapter5/sprint4/deployment-backend-build.jpeg)

*Figura: Compilación exitosa del backend ASP.NET Core en configuración Release y framework net10.0.*

**Evidence S4-D07: Entity Framework Core Migrations**

![Entity Framework Core Migrations](./Resources/chapter5/sprint4/deployment-efcore-migrations.jpeg)

*Figura: Inspección de los archivos de migración y del mecanismo de inicialización de la base de datos.*

**Deployment Verification Summary**

| Verificación | Resultado |
|---|---|
| Frontend publicado | Verified |
| Backend disponible | Verified |
| Infraestructura MySQL | Verified |
| Comunicación REST de Fleet | Passed |
| Frontend Build | Passed |
| Backend Build | Passed |
| Migraciones EF Core en producción | Pending |
| Persistencia funcional completa | Pending |
| Nuevo despliegue durante Sprint 4 | Not verified |

**Observaciones y oportunidades de mejora**

- Mantener sincronizadas las versiones publicadas con las ramas de integración.
- Revisar las vulnerabilidades y dependencias obsoletas del frontend.
- Optimizar el tamaño de los archivos JavaScript mediante code splitting.
- Completar la integración REST del contexto Maintenance.
- Validar la transición de EnsureCreated() a Migrate() en un entorno controlado.
- Verificar la persistencia de datos y los flujos completos de negocio antes de realizar un nuevo despliegue.
- Evitar la exposición de credenciales, tokens y cadenas de conexión en las evidencias del informe.

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, el equipo organizó las actividades de integración, revisión técnica, validación funcional y documentación mediante GitHub y Trello. La colaboración se estructuró considerando las responsabilidades de los cinco integrantes y los Bounded Contexts del producto.

**Team Responsibilities**

| Integrante | GitHub Username | Responsabilidad de referencia |
|---|---|---|
| Aguirre Ramos, Eduardo Manuel | TheEngineEdu | Integración Fleet, coordinación técnica y despliegue |
| Armestar Felipa, Adrian Andres | Adrian5102 | IAM, revisión del informe y recomendaciones |
| Ayllon Pauccar, Juan David | JuanDPAUC | Billing, autenticación JWT y migraciones EF Core |
| Franco del Carpio, José María | VoltTrd | Trip Management |
| Velasquez Velasquez, Rodrigo | Rodrigov233 | Maintenance, Fleet y documentación del Sprint 4 |

Las responsabilidades representan la distribución de trabajo registrada en el informe y el backlog. No implican que todas las actividades asignadas hayan sido completadas.

<!-- S4-COLLABORATION-START -->

**Project Report Activity**

GitHub Pulse muestra la actividad correspondiente al periodo comprendido entre el 27 de octubre y el 27 de noviembre de 2026.

| Indicador | Resultado |
|---|---:|
| Autores activos | 4 |
| Commits en main, excluyendo merges | 13 |
| Commits en todas las ramas, excluyendo merges | 21 |
| Pull Requests integrados | 1 |
| Pull Requests abiertos | 0 |
| Issues activos | 0 |
| Archivos modificados en main | 19 |
| Líneas agregadas en main | 1440 |
| Líneas eliminadas en main | 454 |

Estas métricas corresponden al intervalo mensual mostrado por GitHub Pulse y no exclusivamente al Sprint 4.

**Historical Repository Contributions**

Los gráficos de GitHub Contributors permiten observar la participación histórica en la rama main, excluyendo los commits de integración.

| GitHub Username | Project Report | Frontend | Backend | Landing Page |
|---|---:|---:|---:|---:|
| TheEngineEdu | 1 | 2 | 25 | 1 |
| Adrian5102 | 6 | 0 | 26 | 7 |
| JuanDPAUC | 6 | 0 | 44 | 0 |
| VoltTrd | 0 | 1 | 4 | 0 |
| Rodrigov233 | 1 | 0 | 28 | 0 |
| Total visible | 14 | 3 | 127 | 8 |

Para Project Report se seleccionó el último mes. Para Frontend, Backend y Landing Page se seleccionaron los últimos tres meses, conservando los intervalos visibles en las capturas.

Los valores cero indican que el integrante no aparece en el gráfico seleccionado. No demuestran ausencia de participación en otras ramas, actividades o periodos.

Las métricas de Pulse y Contributors pueden diferir debido a los intervalos temporales y criterios de agregación utilizados por GitHub.

**Backend Contribution Analysis**

| Integrante | Commits | Additions | Deletions |
|---|---:|---:|---:|
| JuanDPAUC | 44 | 1631 | 44 |
| Rodrigov233 | 28 | 2925 | 0 |
| Adrian5102 | 26 | 941 | 13 |
| TheEngineEdu | 25 | 2256 | 2369 |
| VoltTrd | 4 | 1757 | 0 |
| Total | 127 | 9510 | 2426 |

La evidencia histórica del backend muestra la participación de los cinco integrantes. El número de commits y líneas modificadas constituye un indicador de actividad, pero no una medición directa de la calidad del software.

**Sprint 4 Commit Analysis**

El análisis actualizado al 02/12/2026 (03:20, Lima) considera el 13/11/2026 como inicio provisional. Comprende los historiales de frontend y backend, develop/main de Project Report y main de Landing Page. Los SHA se deduplican por repositorio y los merges se contabilizan de forma separada.

| Team Member | GitHub Username | Frontend | Backend | Project Report | Landing Page | Changes (non-merge) | Merges | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Adrian Armestar | Adrian5102 | 0 | 0 | 4 | 2 | 6 | 0 | 6 |
| Eduardo Aguirre | TheEngineEdu | 6 | 4 | 0 | 0 | 4 | 6 | 10 |
| José María Franco | VoltTrd | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Juan David Ayllon | JuanDPAUC | 3 | 7 | 6 | 0 | 15 | 1 | 16 |
| Rodrigo Velasquez | Rodrigov233 | 0 | 0 | 12 | 0 | 11 | 1 | 12 |
| **Total** | | 9 | 11 | 22 | 2 | 36 | 8 | **44** |

Los 20 commits de frontend y backend comprenden 13 cambios individuales y 7 merges. El conteo no mide horas trabajadas, complejidad, pruebas, reuniones ni contribuciones locales no publicadas. Los commits de documentación posteriores a este corte no forman parte del recuento.

**Verified Sprint 4 Commit History**

La tabla completa con los 44 commits, mensajes originales, fechas, autores, ramas y enlaces directos se encuentra en el apartado 5.2.4.4 (Development Evidence for Sprint Review). Como evidencia técnica, se destacan los 20 commits de los repositorios de aplicación:

| Repository | Commit ID | Author | Contribution | Date (Lima) |
|---|---|---|---|---|
| frontend-bicigo | [646727b](https://github.com/Startup-Chapa/frontend-bicigo/commit/646727b9d8a1efd38c50c94fe8b3276fe392a2f0) | TheEngineEdu | Merge pull request #4 from Startup-Chapa/develop | 02/12/2026 |
| backend-bicigo | [de7ce05](https://github.com/Startup-Chapa/backend-bicigo/commit/de7ce055c3d644d6442cf8045ea94be7c50bf3c7) | TheEngineEdu | Merge pull request #11 from Startup-Chapa/develop | 02/12/2026 |
| backend-bicigo | [6e25df1](https://github.com/Startup-Chapa/backend-bicigo/commit/6e25df1a911a03266f579c3f4c06b1070fb93df4) | TheEngineEdu | Merge pull request #10 from Startup-Chapa/feature/jwt-iam | 02/12/2026 |
| backend-bicigo | [a9a480a](https://github.com/Startup-Chapa/backend-bicigo/commit/a9a480a442ee3058c7893047449fd3ce6c7363af) | TheEngineEdu | feat:add post bicycke to this branch | 02/12/2026 |
| frontend-bicigo | [6ba1b25](https://github.com/Startup-Chapa/frontend-bicigo/commit/6ba1b2557fbdb937c719b42dbe38d43b55fe6e5d) | TheEngineEdu | Merge pull request #3 from Startup-Chapa/feature/corrections | 02/12/2026 |
| frontend-bicigo | [e2ef0b9](https://github.com/Startup-Chapa/frontend-bicigo/commit/e2ef0b95d5f80145de542e1d84fbfdda2207a1c5) | TheEngineEdu | Merge branch 'feature/corrections' of https://github.com/Startup-Chapa/frontend-bicigo into feature/corrections | 02/12/2026 |
| frontend-bicigo | [0c86eb9](https://github.com/Startup-Chapa/frontend-bicigo/commit/0c86eb9ddcb5bdca039c3c428ac72f25e3113f5d) | TheEngineEdu | feat: add new trip wizard with station and bicycle selection | 02/12/2026 |
| backend-bicigo | [91c5bb5](https://github.com/Startup-Chapa/backend-bicigo/commit/91c5bb52a29bfcc349dbe6112527e88e9ffc85ae) | JuanDPAUC | feat(IAM): add BCrypt hashing, role validation and JWT authorization | 01/12/2026 |
| frontend-bicigo | [85e642b](https://github.com/Startup-Chapa/frontend-bicigo/commit/85e642b0561852a15ab05db26e1aae26e97a4c82) | JuanDPAUC | Merge branch 'feature/corrections' | 29/11/2026 |
| frontend-bicigo | [a017b79](https://github.com/Startup-Chapa/frontend-bicigo/commit/a017b7900623beb7e54497c42e79ff0ead4485a1) | JuanDPAUC | feat:config jwt steps for iam | 29/11/2026 |
| frontend-bicigo | [516de72](https://github.com/Startup-Chapa/frontend-bicigo/commit/516de72246740a56681573d28ad8bdae514bb09f) | JuanDPAUC | feat:add jwt to iam config | 29/11/2026 |
| frontend-bicigo | [6a31884](https://github.com/Startup-Chapa/frontend-bicigo/commit/6a31884b6f40f913bda06941c45e0b5a4df6d380) | TheEngineEdu | fix: firebase settings update | 29/11/2026 |
| backend-bicigo | [8872e92](https://github.com/Startup-Chapa/backend-bicigo/commit/8872e92e20b074fd27698ddc953a527cce20bb8a) | TheEngineEdu | Merge pull request #9 from Startup-Chapa/feature/jwt-iam | 29/11/2026 |
| backend-bicigo | [ac2acde](https://github.com/Startup-Chapa/backend-bicigo/commit/ac2acdead5ae4fdfc33745943301d6284eda9360) | JuanDPAUC | fix:add jwt for execution backend | 28/11/2026 |
| backend-bicigo | [ff140da](https://github.com/Startup-Chapa/backend-bicigo/commit/ff140daf423d3ecd89cdefe70c8e0e3178f04c96) | JuanDPAUC | feat(Iam): keep JWT simple without password hashing | 27/11/2026 |
| backend-bicigo | [708ba64](https://github.com/Startup-Chapa/backend-bicigo/commit/708ba6475349a985cdfa6763bd40170c7f0e9e8a) | JuanDPAUC | chore(local): use local MySQL connection | 27/11/2026 |
| backend-bicigo | [c4b5a57](https://github.com/Startup-Chapa/backend-bicigo/commit/c4b5a573e297c7890331b1b1edadbe4fc15da51c) | JuanDPAUC | chore(EFC): use migrations only and regenerate initial migration | 27/11/2026 |
| backend-bicigo | [591f26c](https://github.com/Startup-Chapa/backend-bicigo/commit/591f26c6939ac5aadb840a36428ebc13607ff27d) | JuanDPAUC | fix(Iam): resolve BCrypt namespace conflict | 27/11/2026 |
| backend-bicigo | [63311ff](https://github.com/Startup-Chapa/backend-bicigo/commit/63311ff2fa6e3c1ed55d82b25be80f913a61e8f9) | JuanDPAUC | feat(Iam): add JWT authentication | 27/11/2026 |
| frontend-bicigo | [b9e9646](https://github.com/Startup-Chapa/frontend-bicigo/commit/b9e96460d1596bf11b0a8113a1caf32ffad6163a) | TheEngineEdu | feat:Resolving some internal problems | 26/11/2026 |

La autoría indicada corresponde a las cuentas registradas por GitHub. Se utilizaron herramientas de asistencia de IA para apoyar la elaboración y corrección de la documentación. La integración en main de frontend y backend está verificada; el despliegue de esta revisión y las pruebas funcionales siguen pendientes de revalidación.

**Collaboration and Task Management**

El tablero de Trello permite registrar las actividades principales, microtareas, responsables de referencia y estados de ejecución.

| Estado | Tarjetas | Porcentaje |
|---|---:|---:|
| To-do | 24 | 60% |
| In-Process | 13 | 32.5% |
| To-Review | 1 | 2.5% |
| Done | 2 | 5% |
| Total | 40 | 100% |

Las tareas T4-35 y T4-37 se trasladaron a Done al contar con evidencias de compilación del frontend y documentación Scalar.

La tarea T4-39 se trasladó a To-Review tras publicar las evidencias de ejecución y despliegue. Las demás actividades mantienen su estado según el nivel de validación disponible.

El estado del tablero corresponde a la revisión del 28 de noviembre de 2026 y no representa el cierre de todas las funcionalidades del Sprint.

**Collaboration Evidence**

**Evidence S4-C01: Project Report Pulse**

![Project Report Pulse](./Resources/chapter5/sprint4/collaboration-report-pulse.jpeg)

*Figura: Actividad mensual del repositorio del informe.*

**Evidence S4-C02: Project Report Contributors**

![Project Report Contributors](./Resources/chapter5/sprint4/collaboration-report-contributors.jpeg)

*Figura: Contribuciones históricas de los integrantes en main.*

**Evidence S4-C03: Frontend Contributors**

![Frontend Contributors](./Resources/chapter5/sprint4/collaboration-frontend-contributors.jpeg)

*Figura: Actividad histórica del repositorio frontend.*

**Evidence S4-C04: Backend Contributors**

![Backend Contributors](./Resources/chapter5/sprint4/collaboration-backend-contributors.jpeg)

*Figura: Participación de los cinco integrantes en el backend.*

**Evidence S4-C05: Landing Page Contributors**

![Landing Page Contributors](./Resources/chapter5/sprint4/collaboration-landing-contributors.jpeg)

*Figura: Contribuciones históricas al desarrollo de la Landing Page.*

**Evidence S4-C06: Sprint 4 Commit History**

![Sprint 4 Commit History](./Resources/chapter5/sprint4/collaboration-sprint4-commits.jpeg)

*Figura: Historial de documentación y correcciones integradas en develop.*

**Evidence S4-C07: Sprint Backlog Review**

![Sprint Backlog Review](./Resources/chapter5/sprint4/collaboration-trello-final.jpeg)

*Figura: Estado de las 40 tarjetas de Trello al 28 de noviembre de 2026.*

**Repository and Collaboration Links**

- [Project Report Pulse](https://github.com/Startup-Chapa/project-report/pulse)
- [Project Report Contributors](https://github.com/Startup-Chapa/project-report/graphs/contributors)
- [Frontend Contributors](https://github.com/Startup-Chapa/frontend-bicigo/graphs/contributors)
- [Backend Contributors](https://github.com/Startup-Chapa/backend-bicigo/graphs/contributors)
- [Landing Page Contributors](https://github.com/Startup-Chapa/Landing-Page/graphs/contributors)
- [Develop Commit History](https://github.com/Startup-Chapa/project-report/commits/develop/)
- [Sprint 4 Trello Board](https://trello.com/b/FJ6zVLwa/sprint-4-web-application-bicigo)

**Team Collaboration Review**

La colaboración permitió consolidar la documentación de los componentes, revisar la infraestructura y verificar las compilaciones del frontend y backend. Asimismo, se identificaron oportunidades de mejora relacionadas con la integración de Maintenance, autenticación JWT, migraciones EF Core, traducciones y validación de los flujos completos de negocio.

El equipo deberá mantener la trazabilidad entre tareas, commits, evidencias y criterios de aceptación para facilitar la integración final del producto.

<!-- S4-COLLABORATION-END -->

## 5.3. Validation Interviews.
### 5.3.1. Diseño de Entrevistas.

### 5.3.2. Registro de Entrevistas.

#### Entrevista 1

| Campo | Detalle |
|---|---|
| Entrevistado | Fernando Guere (nombre visible en la captura) |
| Segmento | Usuario de movilidad urbana que realiza trayectos cotidianos y recorridos cortos |
| Entrevistador | Juan David Ayllon |
| Video | [Ver entrevista en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a860_upc_edu_pe/IQB7Vo7PzItDQZnS5a6Q6wJbAbt5YZamBytgUuFBTexmkEA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=YgDPsl) |
| Tiempo | 00:00–17:35 (17 min 35 s) |

![Imagen 2. Evidencia de la entrevista de validación de BiciGO](./Resources/chapter5/entrevista-validacion.png)

*Resumen de apreciaciones:* El entrevistado consideró que la propuesta y la aplicación se entienden y valoró positivamente la facilidad para ubicar una unidad, iniciar y seguir un recorrido, así como conocer la tarifa estimada antes de confirmar. Como oportunidad de mejora para la Landing Page, señaló que algunos espacios se perciben desaprovechados y que la separación entre el contenido y las imágenes afecta el atractivo visual. Indicó que usaría el servicio sobre todo para trayectos cortos y destacó como posibles barreras la falta de conexión a Internet, la disponibilidad de unidades y las opciones de pago; además, propuso compartir el viaje en tiempo real y permitir dividir la tarifa. La transcripción también incluye referencias a mototaxis, conductores y placas, por lo que esas opiniones de seguridad no se consideran una validación directa del flujo de alquiler de bicicletas de BiciGO. La edad y el distrito del entrevistado no aparecen en la transcripción disponible.

#### Entrevista 2

| Campo | Detalle |
|---|---|
| Entrevistado | Mauricio |
| Segmento | Usuario de movilidad urbana que realiza trayectos cotidianos y recorridos cortos |
| Entrevistador | Adrian Armestar |
| Video | [Ver entrevista en Youtube](https://www.youtube.com/watch?v=KC9VsKTfLH0) |
| Tiempo | 00:00–06:18 (6 min 18 s) |

![Imagen 2. Evidencia de la entrevista de validación de BiciGO](./Resources/chapter5/entrevista-validacion2.png)

*Resumen de apreciaciones:* El entrevistado consideró que el proceso de ingresar el punto de partida y el destino en la aplicación BiciGO es sencillo y rápido, destacando que no genera distracciones innecesarias. Asimismo, valoro positivamente conocer la tarifa estimada antes de confirmar el viaje, ya que esta brinda transparencia y permite que cada usuario decida según su situación económica. Del mismo modo, señaló que utilizaría el servicio tanto para trasladarse a estudiar como para otros desplazamientos cotidianos, destacando la ventaja de las ciclovías frente al tráfico constante de Lima y el mayor control sobre sus tiempos de traslado en comparación con el transporte público. Como oportunidad de mejora, propuso incorporar puntos de interés en el mapa y durante los recorridos, como restaurantes, parques y tiendas, para enriquecer la experiencia e incentivar nuevos recorridos de manera que fomente el uso frecuente de la aplicación.

### 5.3.3. Evaluaciones según heurísticas.
 
| Campo | Detalle |
|-------|---------|
| CARRERA | Ingenieria de Software |
| CURSO | Aplicaciones Web |
| SECCIÓN | 8168 |
| PROFESORES | Todos |
| AUDITOR | Bicigo |
| CLIENTE(S) |  Aguirre, Eduardo & Armestar, Adrian & Ayllon, Juan David & Franco, José Maria & Velasquez, Rodrigo |
| SITE A EVALUAR | https://github.com/Startup-Chapa/project-report |
 
#### TAREAS A EVALUAR
 
El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
 
1. Navegación general del Landing Page y comportamiento responsive del header
2. Cambio de idioma (EN/ES) en el Landing Page y en la Web Application
3. Lectura del contenido informativo del Landing Page (beneficios y "¿Cómo funciona?")
4. Inicio de sesión (login)
5. Registro de un nuevo usuario (correo, usuario, contraseña y teléfono)
6. Consulta y comparación de planes (Plan Tarifa / Suscripción Pro)
7. Registro de pago con tarjeta para la Suscripción Pro
8. Consulta y gestión de bicicletas (Fleet & Station Management)
9. Gestión de perfil y guardado de cambios
10. Navegación del dashboard y del sidebar
11. Uso del buscador del header
 
#### ESCALA DE SEVERIDAD
 
| Nivel | Descripción |
|-------|-------------|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser corregido a menos que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir con más frecuencia o es algo más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |
 
#### TABLA RESUMEN
 
| # | Problema | Severidad | Heurística / Principio violado | Plan afectado |
|---|----------|-----------|-------------------------------|---------------|
| 1 | En vista móvil, el header del Landing Page no ofrece menú hamburguesa y los enlaces de navegación desaparecen | 3 | Usability: Consistencia y estándares / Flexibilidad y eficiencia de uso | Todos |
| 2 | El selector de idioma EN/ES del Landing Page se ve como botones sin estilo, apilados y sin indicar el idioma activo | 2 | Usability: Visibilidad del estado del sistema / Consistencia y estándares | Todos |
| 3 | La sección "¿Cómo funciona?" es un único bloque de texto sin pasos y omite a los trabajadores | 2 | Usability: Reconocimiento antes que recuerdo / Coincidencia entre el sistema y el mundo real | Todos |
| 4 | Las tarjetas de beneficios son solo texto, sin íconos ni jerarquía visual | 1 | Usability: Diseño estético y minimalista | Todos |
| 5 | En el login, el selector de idioma está dentro de la fila de "Forgot Password?" y "Remember me" | 2 | Usability: Consistencia y estándares / Inclusive Design: Offer choice | Todos |
| 6 | El registro no muestra requisitos de contraseña, no pide confirmarla y el teléfono no indica formato | 2 | Usability: Prevención de errores / Ayuda y documentación | Todos |
| 7 | La comparación de planes no muestra la tarifa del Plan Tarifa ni explica por qué se recomienda la Suscripción Pro | 2 | Usability: Reconocimiento antes que recuerdo / Ayuda y documentación | Todos |
| 8 | El formulario de pago expone el botón "Generar datos aleatorios" | 3 | Usability: Prevención de errores / Coincidencia entre el sistema y el mundo real | Suscripción Pro |
| 9 | El formulario de pago tiene etiquetas inconsistentes y no guía el formato de tarjeta y CVV | 2 | Usability: Consistencia y estándares / Reconocimiento antes que recuerdo | Suscripción Pro |
| 10 | Las acciones de gestión de flota (crear, editar, eliminar bicicletas) aparecen en el mismo menú del usuario sin distinción de rol | 3 | Usability: Prevención de errores / Coincidencia entre el sistema y el mundo real | Todos |
| 11 | La vista de bicicletas muestra textos de relleno ("Bicycles Title" / "Bicycles Subtitle") | 2 | Usability: Coincidencia entre el sistema y el mundo real / Consistencia y estándares | Todos |
| 12 | Las acciones de cada bicicleta son íconos sin etiqueta y la columna "Actions" queda lejos de ellos | 2 | Usability: Reconocimiento antes que recuerdo | Todos |
| 13 | "Current Station" muestra un ID numérico y los códigos de bicicleta no siguen un mismo formato | 2 | Usability: Coincidencia entre el sistema y el mundo real / Consistencia y estándares | Todos |
| 14 | La contraseña se edita en el mismo formulario del perfil, sin un flujo de cambio seguro | 3 | Usability: Prevención de errores | Todos |
| 15 | La locación del perfil parece ser un campo de texto libre en lugar de una lista de opciones | 2 | Usability: Prevención de errores / Consistencia y estándares | Todos |
| 16 | El perfil solo ofrece "Save changes", sin opción de cancelar o restablecer | 1 | Usability: Control y libertad del usuario | Todos |
| 17 | La interfaz mezcla inglés y español aunque el idioma activo es EN | 3 | Usability: Consistencia y estándares / Inclusive Design: Offer choice | Todos |
| 18 | Las tarjetas del dashboard repiten el sidebar y todas usan el mismo botón genérico "Open" | 1 | Usability: Reconocimiento antes que recuerdo / Diseño estético y minimalista | Todos |
| 19 | El buscador del header ("Search...") no comunica qué se puede buscar | 2 | Usability: Reconocimiento antes que recuerdo / Ayuda y documentación | Todos |
 
#### DESCRIPCIÓN DE PROBLEMAS 
##### 1. Landing Page
 
**PROBLEMA #1:** En vista móvil, el header del Landing Page no ofrece menú hamburguesa y los enlaces de navegación desaparecen
 
- **Severidad:** 3
- **Heurística violada:** Usability — Consistencia y estándares / Flexibilidad y eficiencia de uso
- **Plan afectado:** Todos
**Problema:**
En el ancho de 390 px, el header solo muestra el logo, el selector de idioma y los botones "Iniciar sesión" y "Regístrate". Los enlaces de navegación que sí aparecen en escritorio (Inicio, Nosotros, Beneficios, ¿Cómo funciona?, Preguntas frecuentes, Contacto) desaparecen y no existe un menú hamburguesa que los reemplace. El usuario móvil pierde el acceso directo a las secciones y solo puede recorrer la página haciendo scroll.
 
**Recomendación:**
Agregar un menú hamburguesa por debajo de un breakpoint definido (por ejemplo, < 768px) que agrupe los enlaces de navegación, el selector de idioma y los botones de acceso, manteniendo visible solo el logo y el botón de menú en la barra.

**PROBLEMA #2:** El selector de idioma EN/ES del Landing Page se ve como botones sin estilo, apilados y sin indicar el idioma activo
 
- **Severidad:** 2
- **Heurística violada:** Usability — Visibilidad del estado del sistema / Consistencia y estándares
- **Plan afectado:** Todos
**Problema:**
En el header del Landing Page, los botones "EN" y "ES" aparecen uno encima del otro con la apariencia de botones nativos del navegador, sin el estilo del resto de la interfaz. Ambos se ven iguales, por lo que el usuario no sabe cuál es el idioma activo. Dentro de la aplicación, en cambio, el selector es una píldora horizontal que resalta el idioma seleccionado, lo que rompe la coherencia entre ambos sitios.
 
**Recomendación:**
Rediseñar el selector como un control horizontal compacto que resalte el idioma activo y sea idéntico al de la Web Application, de modo que el usuario reconozca el mismo componente en todo el producto.
 
**PROBLEMA #3:** La sección "¿Cómo funciona?" es un único bloque de texto sin pasos y omite a los trabajadores
 
- **Severidad:** 2
- **Heurística violada:** Usability — Reconocimiento antes que recuerdo / Coincidencia entre el sistema y el mundo real
- **Plan afectado:** Todos
**Problema:**
La sección presenta una sola tarjeta titulada "Estudiantes y ciudadanos" con un párrafo que describe todo el recorrido (ubicar la estación, escanear el QR, viajar, estacionar y finalizar desde la app). Al ser un proceso secuencial, el usuario debe leer y recordar el orden en lugar de reconocerlo de un vistazo. Además, el título deja fuera a los trabajadores, aunque el formulario de contacto del mismo sitio sí los considera como tipo de usuario.
 
**Recomendación:**
Presentar el flujo como pasos numerados e iconografiados (1. Ubica una bicicleta, 2. Escanea el QR, 3. Viaja, 4. Estaciona y finaliza) y reemplazar el título por uno que cubra a todos los segmentos (estudiantes, trabajadores y ciudadanos).
 
**PROBLEMA #4:** Las tarjetas de beneficios son solo texto, sin íconos ni jerarquía visual
 
- **Severidad:** 1
- **Heurística violada:** Usability — Diseño estético y minimalista
- **Plan afectado:** Todos
**Problema:**
Los seis beneficios se muestran como tarjetas idénticas con un párrafo corto, sin ícono, título ni énfasis en la idea principal. Esto dificulta el escaneo rápido de la propuesta de valor, ya que ningún beneficio destaca sobre otro.
 
**Recomendación:**
Añadir un ícono y un título breve a cada tarjeta (por ejemplo, "Rápido", "Sostenible", "Tarifas claras") y reducir el párrafo a una línea de apoyo.
 
##### 2. Autenticación (Login y Registro)
 
**PROBLEMA #5:** En el login, el selector de idioma está dentro de la fila de "Forgot Password?" y "Remember me"
 
- **Severidad:** 2
- **Heurística violada:** Usability — Consistencia y estándares / Inclusive Design — Offer choice
- **Plan afectado:** Todos
**Problema:**
El selector EN/ES de la pantalla de login está colocado entre el enlace "Forgot Password?" y la casilla "Remember me", en la misma fila de acciones del formulario. Su ubicación no es la habitual (en el header o en una esquina de la pantalla) y puede confundirse con un control relacionado con la sesión o la contraseña, por lo que el usuario difícilmente lo encuentra a tiempo.
 
**Recomendación:**
Mover el selector a una zona fija y reconocible de la pantalla de autenticación (esquina superior) y mantener la misma posición en login y registro, separado de las acciones del formulario.
 
**PROBLEMA #6:** El registro no muestra requisitos de contraseña, no pide confirmarla y el teléfono no indica formato
 
- **Severidad:** 2
- **Heurística violada:** Usability — Prevención de errores / Ayuda y documentación
- **Plan afectado:** Todos
**Problema:**
El formulario de registro solicita correo, nombre de usuario, contraseña y teléfono, pero no informa los requisitos de la contraseña (longitud, caracteres) ni solicita repetirla para confirmar. El campo de teléfono tampoco indica el formato esperado ni el código de país. Esto facilita errores de tipeo en credenciales y datos de contacto que el usuario solo descubrirá cuando no pueda ingresar o ser contactado.
 
**Recomendación:**
Mostrar los requisitos de contraseña junto al campo con validación en tiempo real, agregar un campo de confirmación, y aplicar al teléfono un formato guiado (prefijo +51, tipo `tel` y máscara) con mensajes de error claros.
 
##### 3. Suscripción y Pago
 
**PROBLEMA #7:** La comparación de planes no muestra la tarifa del Plan Tarifa ni explica por qué se recomienda la Suscripción Pro
 
- **Severidad:** 2
- **Heurística violada:** Usability — Reconocimiento antes que recuerdo / Ayuda y documentación
- **Plan afectado:** Todos
**Problema:**
En la pantalla de planes, la Suscripción Pro muestra su precio (S/ 30.00 al mes) y se marca como "Recomendado", pero el Plan Tarifa solo dice "Pago por uso" sin indicar cuánto cuesta cada viaje o minuto. Sin ese dato el usuario no puede comparar y decidir si le conviene pagar S/ 30.00. Además, el gráfico "Actividad Semanal" no tiene escala ni valores por día, y no se explica que la recomendación se basa en esa actividad.
 
**Recomendación:**
Mostrar la tarifa concreta del Plan Tarifa (por viaje o por minuto), agregar una estimación como "Con tus 28 viajes semanales pagarías S/ X en Plan Tarifa vs. S/ 30.00 en Pro" y añadir valores al gráfico y una leyenda que justifique la etiqueta "Recomendado".
 
**PROBLEMA #8:** El formulario de pago expone el botón "Generar datos aleatorios"
 
- **Severidad:** 3
- **Heurística violada:** Usability — Prevención de errores / Coincidencia entre el sistema y el mundo real
- **Plan afectado:** Suscripción Pro
**Problema:**
En el formulario "Datos de la tarjeta" aparece un botón "Generar datos aleatorios" que parece una herramienta de pruebas del equipo de desarrollo. Para un usuario real no tiene sentido en un pago, genera dudas sobre la seriedad y seguridad del proceso y puede llevar a enviar datos falsos creyendo que son válidos.
 
**Recomendación:**
Retirar el botón de la versión visible al usuario o limitarlo a un entorno de desarrollo mediante una variable de configuración, de modo que el formulario de pago solo contenga los campos reales de la tarjeta.
 
**PROBLEMA #9:** El formulario de pago tiene etiquetas inconsistentes y no guía el formato de tarjeta y CVV
 
- **Severidad:** 2
- **Heurística violada:** Usability — Consistencia y estándares / Reconocimiento antes que recuerdo
- **Plan afectado:** Suscripción Pro
**Problema:**
Solo el campo de vencimiento tiene una etiqueta visible ("Fecha de vencimiento"); número de tarjeta, nombre del titular y CVV dependen únicamente de un placeholder que desaparece al escribir. Tampoco se aprecia ayuda sobre el formato esperado (grupos de dígitos, longitud del CVV), lo que obliga al usuario a recordar qué campo era cuál y aumenta la probabilidad de errores.
 
**Recomendación:**
Usar etiquetas persistentes sobre todos los campos, aplicar máscaras de formato (número en grupos de 4, vencimiento MM/AA, CVV de 3–4 dígitos), mostrar el tipo de tarjeta detectado y validar cada campo con mensajes claros.
 
##### 4. App — Flota y Estaciones (Bicicletas)
 
**PROBLEMA #10:** Las acciones de gestión de flota aparecen en el mismo menú del usuario sin distinción de rol
 
- **Severidad:** 3
- **Heurística violada:** Usability — Prevención de errores / Coincidencia entre el sistema y el mundo real
- **Plan afectado:** Todos
**Problema:**
El sidebar del usuario ("Usuario Demo") incluye la opción "Bicycles", que abre una tabla con el botón "New Bicycle" y acciones de editar y eliminar por cada unidad. Estas son funciones de administración de la flota mezcladas con las de un usuario final (My trips, Subscriptions, Report a problem). Un usuario común podría crear, modificar o eliminar bicicletas por error, y la interfaz no deja claro quién debería usar esa vista.
 
**Recomendación:**
Separar la experiencia por rol: mostrar la gestión de bicicletas solo a administradores o personal de mantenimiento, y ofrecer al usuario final una vista de solo lectura de bicicletas disponibles y estaciones cercanas.
 
**PROBLEMA #11:** La vista de bicicletas muestra textos de relleno ("Bicycles Title" / "Bicycles Subtitle")
 
- **Severidad:** 2
- **Heurística violada:** Usability — Coincidencia entre el sistema y el mundo real / Consistencia y estándares
- **Plan afectado:** Todos
**Problema:**
El encabezado de la tabla de bicicletas muestra literalmente "Bicycles Title" y "Bicycles Subtitle", que son textos provisionales. El usuario no recibe un título ni una descripción útil de lo que está viendo, y la pantalla transmite que el producto está inacabado, a diferencia de las demás vistas, que sí tienen títulos reales (por ejemplo, "Planes para Usuario Demo").
 
**Recomendación:**
Reemplazar los textos provisionales por un título y subtítulo reales (por ejemplo, "Flota de bicicletas" / "Gestiona las unidades registradas") y revisar que no queden otras claves o textos de prueba en la aplicación.
 
**PROBLEMA #12:** Las acciones de cada bicicleta son íconos sin etiqueta y la columna "Actions" queda lejos de ellos
 
- **Severidad:** 2
- **Heurística violada:** Usability — Reconocimiento antes que recuerdo
- **Plan afectado:** Todos
**Problema:**
Cada fila ofrece cinco íconos pequeños (candado, ubicación, actualizar, editar y eliminar) sin texto visible, y el encabezado "Actions" está a la izquierda mientras los íconos están al extremo derecho de la tabla. El usuario debe adivinar qué hace cada ícono, incluyendo el de eliminar, que está junto a acciones inocuas, con riesgo de pulsar el equivocado.
 
**Recomendación:**
Alinear el encabezado "Actions" con los íconos, agregar tooltips o etiquetas a cada acción, separar visualmente la acción destructiva (eliminar) y pedir confirmación antes de ejecutarla.
 
**PROBLEMA #13:** "Current Station" muestra un ID numérico y los códigos de bicicleta no siguen un mismo formato
 
- **Severidad:** 2
- **Heurística violada:** Usability — Coincidencia entre el sistema y el mundo real / Consistencia y estándares
- **Plan afectado:** Todos
**Problema:**
En la columna "Current Station" una bicicleta muestra "1" en lugar del nombre de una estación, mientras otras muestran "Unassigned". Además, los códigos de bicicleta mezclan formatos ("BGO-1042", "BGO-2000" y "B1"). El usuario no puede ubicar la bicicleta con un dato que no corresponde al lenguaje de la ciudad (nombres de estaciones) ni confiar en un código uniforme para identificarla.
 
**Recomendación:**
Mostrar el nombre de la estación (con enlace a su detalle) en lugar del ID, y estandarizar el formato del código de bicicleta con una validación al crearla.
 
##### 5. App — Perfil
 
**PROBLEMA #14:** La contraseña se edita en el mismo formulario del perfil, sin un flujo de cambio seguro
 
- **Severidad:** 3
- **Heurística violada:** Usability — Prevención de errores
- **Plan afectado:** Todos
**Problema:**
La pantalla "My Profile" muestra el campo de contraseña dentro del mismo formulario que correo, usuario, teléfono y locación, y todo se guarda con un único botón. Cambiar una credencial junto con datos generales, sin pedir la contraseña actual ni verificar la identidad, aumenta el riesgo de modificaciones accidentales o no autorizadas y compromete la seguridad de la cuenta.
 
**Recomendación:**
Quitar la contraseña del formulario general y ofrecer una acción separada "Cambiar contraseña" que pida la contraseña actual y la nueva con confirmación; solicitar verificación adicional cuando se cambie el correo.
 
**PROBLEMA #15:** La locación del perfil parece ser un campo de texto libre en lugar de una lista de opciones
 
- **Severidad:** 2
- **Heurística violada:** Usability — Prevención de errores / Consistencia y estándares
- **Plan afectado:** Todos
**Problema:**
El campo "Location" del perfil tiene el aspecto de una caja de texto igual a las demás (con el valor "Lima"), sin señales de selección como una flecha de desplegable. Si es texto libre, se permiten errores de tipeo y distintas formas de escribir un mismo distrito, lo que dificulta filtrar o agrupar por zona de operación (San Isidro, Miraflores, Surco).
 
**Recomendación:**
Reemplazar el campo por un dropdown o autocomplete con los distritos donde opera BiciGo, garantizando valores válidos y consistentes.

**PROBLEMA #16:** El perfil solo ofrece "Save changes", sin opción de cancelar o restablecer
 
- **Severidad:** 1
- **Heurística violada:** Usability — Control y libertad del usuario
- **Plan afectado:** Todos
**Problema:**
La única acción disponible en el formulario del perfil es "Save changes". Si el usuario modifica un dato por error no encuentra un botón para cancelar o restablecer los valores originales, y su única salida es abandonar la pantalla o corregir manualmente.
 
**Recomendación:**
Agregar un botón secundario "Cancelar" o "Restablecer", deshabilitar "Save changes" mientras no haya cambios y mostrar un mensaje de éxito tras guardar.
 
##### 6. App — Navegación General
 
**PROBLEMA #17:** La interfaz mezcla inglés y español aunque el idioma activo es EN

- **Severidad:** 3
- **Heurística violada:** Usability — Consistencia y estándares / Inclusive Design — Offer choice
- **Plan afectado:** Todos
**Problema:**
Con el selector en "EN", el sidebar, el dashboard, el perfil y la tabla de bicicletas están en inglés, mientras que las pantallas "Planes para Usuario Demo" y "Realiza tu pago" están completamente en español. En login y registro, el formulario está en inglés pero el eslogan del panel derecho ("Una nueva forma de llegar a tu destino") está en español, y en la tarjeta del Plan Tarifa se muestran juntos "Plan Actual" y "Current plan". El usuario no puede predecir en qué idioma encontrará cada pantalla y el selector de idioma pierde credibilidad.
 
**Recomendación:**
Centralizar todos los textos en los diccionarios de traducción (sin cadenas escritas directamente en los componentes), revisar cada pantalla en ambos idiomas y garantizar que el idioma elegido se mantenga en todo el flujo, incluidos planes, pagos y paneles de marca.
  
**PROBLEMA #18:** Las tarjetas del dashboard repiten el sidebar y todas usan el mismo botón genérico "Open"
 
- **Severidad:** 1
- **Heurística violada:** Usability — Reconocimiento antes que recuerdo / Diseño estético y minimalista
- **Plan afectado:** Todos
**Problema:**
El dashboard muestra cuatro tarjetas (My trips, Plans and subscriptions, Stations, Report a problem) que duplican las opciones del sidebar y cada una tiene un botón idéntico "Open". El texto del botón no dice qué ocurre al pulsarlo, y la pantalla no destaca información útil como un viaje activo o las bicicletas disponibles cerca. Además, la cuarta tarjeta queda sola en una segunda fila.

**Recomendación:**
Usar botones con acciones concretas ("Ver mis viajes", "Ver planes", "Ver estaciones", "Reportar problema") o hacer clicable la tarjeta completa, y priorizar en el dashboard información accionable (viaje en curso, estaciones cercanas, plan actual).
 
**PROBLEMA #19:** El buscador del header ("Search...") no comunica qué se puede buscar
 
- **Severidad:** 
- **Heurística violada:** Usability — Reconocimiento antes que recuerdo / Ayuda y documentación
- **Plan afectado:** Todos
**Problema:**
El header de la Web Application incluye un buscador con el placeholder genérico "Search...", sin indicar si busca estaciones, bicicletas, viajes u opciones del menú. El usuario debe adivinar su alcance, lo que reduce su utilidad y genera incertidumbre sobre el resultado esperado.
 
**Recomendación:**
Usar un placeholder descriptivo del ámbito de búsqueda (por ejemplo, "Buscar estaciones, bicicletas o viajes...") y mostrar sugerencias o categorías de resultados al escribir.
## 5.4. Video About-the-Product.

El video de presentación del producto biciGO resume la propuesta de valor, los principales flujos de la aplicación web y el estado de la implementación alcanzado durante los Sprints del proyecto.

- **Enlace:** [https://youtu.be/V5GNY8Vs4wA](https://youtu.be/V5GNY8Vs4wA)

![Portada del video About-the-Product de biciGO](./Resources/chapter5/about-the-product.png)

*Figura: portada del video About-the-Product de biciGO.*