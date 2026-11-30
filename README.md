<div align="center">
 <img src="assets/img/logoUPC.png">

# UNIVERSIDAD PERUANA DE CIENCIAS APLICADAS
**Facultad de Ingeniería**  
***Carrera de Ingeniería de Software***  
*5to ciclo*  
**1ASI0730**  
**Desarrollo de Aplicaciones Open Source**  
NRC: 16712  
Docente: Sanchez Seña, Alberto Wilmer
## **"Informe del Trabajo Final"**
#### *WebRunners*
#### *EdgeWatch*

**Integrantes**

| Código     | Apellidos         | Nombres           |
|------------|-------------------|-------------------| 
| U20241B962 | Navarro Aldoradin | Carolina Celeste  |
| U202315628 | Alvarez Falen     | Esteban Valentino |
| U202425159 | Catacora Tupa     | Jhon Deyner       |


*Noviembre, 2026*

</div>


<div style="page-break-after: always"></div>

# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
|---|---|---|---|
| 0.1.0 | 2026-09-02 | Navarro Aldoradin, Carolina Celeste | Primera versión del informe: carátula, estructura y tabla de contenidos. Capítulo I: descripción, misión y visión de la startup, árbol de problemas, antecedentes y Lean UX Process (problem statement, assumptions e hypothesis statements). |
| 0.2.0 | 2026-09-03 | Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino | Segmentos objetivo, perfiles de integrantes, competidores, análisis competitivo y estrategias y tácticas frente a competidores. |
| 0.3.0 | 2026-09-08 | Catacora Tupa, Jhon Deyner | Needfinding (User Personas, User Task Matrix, User Journey Maps y Empathy Maps), perfiles de integrantes y primera versión de Style Guidelines e Information Architecture. |
| 0.4.0 | 2026-09-09 | Navarro Aldoradin, Carolina Celeste | Student Outcome, Big Picture EventStorming, Ubiquitous Language, diseño de entrevistas, User Stories e Impact Mapping. |
| 0.5.0 | 2026-09-10 | Catacora Tupa, Jhon Deyner / Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino | Wireframe y mock-up del Landing Page, Product Backlog (tabla y Trello) e imágenes de Impact Mapping. |
| 0.6.0 | 2026-09-16 | Catacora Tupa, Jhon Deyner | Software Configuration Management, wireframes y mock-ups de la Web Application. |
| 0.7.0 | 2026-09-17 | Alvarez Falen, Esteban Valentino / Catacora Tupa, Jhon Deyner | Capítulo V: Sprint 1 (Landing Page), registro de entrevistas y revisión de imágenes y traducciones. |
| 1.0.0 | 2026-09-18 | Navarro Aldoradin, Carolina Celeste | Diagramas de clases y de base de datos, registro de entrevistas y actualización del Student Outcome. Versión entregada en AV1 (release 1.0.0). |
| 1.1.0 | 2026-10-05 | Catacora Tupa, Jhon Deyner | Corrección de formato Markdown, Sprint 2 (Web Application) y perfil de integrante. |
| 1.2.0 | 2026-10-05 | Catacora Tupa, Jhon Deyner | Revisión de cumplimiento con el enunciado para TB1: registro de versiones, Student Outcome con la estructura del Anexo A, técnica 5W2H, Lean UX Canvas, análisis SWOT, análisis de entrevistas, introducciones y explicaciones de los artefactos de los Capítulos II y IV, Component Diagram de la Web Application, corrección de la configuración real de los productos en el Capítulo V, Leadership-and-Collaboration Matrix por Sprint, recomendaciones y anexo de videos. |
| 1.3.0 | 2026-11-11 | Catacora Tupa, Jhon Deyner | Sprint 3 (REST API, conexión de la Web Application y Reporting), diseño de entrevistas de validación y estructura de la evaluación heurística. |
| 1.4.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Revisión para AV2: fecha e integrantes, Collaboration Insights con gráfico de aportes, Student Outcome, Hypothesis Statements 10 y 11, imagen del Lean UX Canvas, imágenes del Big Picture EventStorming, Web Applications Prototyping, evidencia de despliegue en Azure, videos About-the-Product y About-the-Team, conclusiones y anexos de videos y enlaces. Versión entregada en AV2 (release 1.4.0). |
| 1.5.0 | 2026-11-29 | Catacora Tupa, Jhon Deyner | Enlaces de los videos About-the-Product y About-the-Team; retiro de los integrantes que dejaron el equipo con reasignación de sus liderazgos y tareas; corrección de inconsistencias: versiones del stack (.NET 10, Scalar, MySql.EntityFrameworkCore, Node 22), despliegue de la Web Application en Azure App Service, alcance real del Sprint 1 (US49 y TS18 vuelven al Product Backlog), inicio de la documentación OpenAPI y conteo de Epics. |
| 1.6.0 | 2026-11-30 | Catacora Tupa, Jhon Deyner | Sprint 4 (5.2.4): aislamiento de datos por organización y sub-recursos anidados en la REST API y la Web Application, con evidencia tomada de la rama `develop` de los repositorios. |

<div style="page-break-after: always"></div>

# Project Report Collaboration Insights

El URL del repositorio para el Project Report en la organización de GitHub es el siguiente:
[https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-report](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-report)

El informe se elabora de forma colaborativa en Markdown, aplicando GitFlow: cada sección se desarrolla en una rama `feature/*` que se integra en `develop` mediante merge o Pull Request, y cada entrega se publica en `main` a través de una rama `release/*` etiquetada con Semantic Versioning. Los mensajes de commit siguen Conventional Commits (`feat(chapter-ii): ...`, `docs(chapter-v): ...`).

**AV1 (release 1.0.0).** El equipo distribuyó los capítulos según la Leadership-and-Collaboration Matrix del Sprint 1. Carolina Navarro elaboró la estructura del informe, el Capítulo I, el Big Picture EventStorming, el Ubiquitous Language, las User Stories, el Impact Mapping, el Product Backlog y los diagramas de clases y de base de datos. Jhon Catacora desarrolló el Needfinding, las Style Guidelines, la Information Architecture, los diseños de UI y la configuración de software. Esteban Alvarez trabajó los perfiles, las imágenes de Impact Mapping y el Sprint 1.

**TB1.** Se corrigió el formato del informe, se agregó el Sprint 2 dedicado a la Web Application y se revisó el cumplimiento de cada sección con el enunciado del trabajo final, integrando los cambios en `develop` mediante los Pull Requests #13, #14 y #15.

**AV2.** El Sprint 3 concentró el trabajo en los repositorios de software: la REST API (`edgewatch-platform`) y la conexión de la Web Application (`edgewatch-webapp`) se desarrollaron en ramas `feature/*` por bounded context integradas mediante Pull Requests, y el informe recibió la sección 5.2.3, las entrevistas de validación y la revisión de cumplimiento para la entrega (PR #17 y rama `feature/av2-review`). La imagen siguiente muestra los aportes por integrante en la rama `develop` de los cuatro repositorios de la organización al corte de la entrega.

<img src="assets/img/collaboration-insights/contributions-av2.png" alt="Aportes por integrante en los repositorios de EdgeWatch" width="100%">

**TB2.** El Sprint 4 se enfocó en aislar los datos de cada organización en la REST API y la Web Application: los listados se resuelven a partir del usuario autenticado y los recursos dependientes se exponen como sub-recursos anidados, desarrollados en ramas `feature/*` e integrados en `develop` mediante los Pull Requests #9 (`edgewatch-platform`) y #21 a #23 (`edgewatch-webapp`). En el informe se agregaron los videos About-the-Product y About-the-Team (PR #19), la sección 5.2.4 con la evidencia del Sprint 4 (rama `feature/spring-04`) y la corrección de inconsistencias entre capítulos. Las tablas siguientes muestran los aportes acumulados por integrante al corte de TB2 (2026-11-30).

Aportes registrados en la rama `develop` del repositorio del informe (commits y merges):

| Integrante | Usuario de GitHub | Commits | Merges | Total |
|---|---|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | 60 | 18 | 78 |
| Catacora Tupa, Jhon Deyner | JhonDCT | 16 | 14 | 30 |
| Alvarez Falen, Esteban Valentino | Valentino10113 | 7 | 3 | 10 |

Aportes en los repositorios de software (rama `develop`, commits sin merges / merges):

| Integrante | edgewatch-website | edgewatch-webapp | edgewatch-platform |
|---|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | 4 / 4 | 75 / 19 | 29 / 9 |
| Catacora Tupa, Jhon Deyner | 56 / 7 | 89 / 19 | 96 / 16 |
| Alvarez Falen, Esteban Valentino | — | 10 / 5 | 46 / 14 |

<div style="page-break-after: always"></div>

# Contenido
- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Contenido](#contenido)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
- [1.1. Startup Profile](#11-startup-profile)
- [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
- [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
- [1.2. Solution Profile](#12-solution-profile)
- [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
- [1.2.2. Lean UX Process.](#122-lean-ux-process)
- [1.2.2.1. Lean UX Problem Statements.](#1221-lean-ux-problem-statements)
- [1.2.2.2. Lean UX Assumptions.](#1222-lean-ux-assumptions)
- [1.2.2.3. Lean UX Hypothesis Statements.](#1223-lean-ux-hypothesis-statements)
- [1.2.2.4. Lean UX Canvas.](#1224-lean-ux-canvas)
- [1.3. Segmentos objetivo.](#13-segmentos-objetivo)

- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
- [2.1. Competidores.](#21-competidores)
- [2.1.1. Análisis competitivo.](#211-análisis-competitivo)
- [2.1.2. Estrategias y tácticas frente a competidores.](#212-estrategias-y-tácticas-frente-a-competidores)
- [2.2. Entrevistas.](#22-entrevistas)
- [2.2.1. Diseño de entrevistas.](#221-diseño-de-entrevistas)
- [2.2.2. Registro de entrevistas.](#222-registro-de-entrevistas)
- [2.2.3. Análisis de entrevistas.](#223-análisis-de-entrevistas)
- [2.3. Needfinding.](#23-needfinding)
- [2.3.1. User Personas.](#231-user-personas)
- [2.3.2. User Task Matrix.](#232-user-task-matrix)
- [2.3.3. User Journey Mapping.](#233-user-journey-mapping)
- [2.3.4. Empathy Mapping.](#234-empathy-mapping)
- [2.4. Big Picture Event Storming.](#24-big-picture-event-storming)
- [2.5. Ubiquitous Language.](#25-ubiquitous-language)
- [2.5.1. Organizaciones y roles](#251-organizaciones-y-roles)
- [2.5.2. Componentes y trazabilidad](#252-componentes-y-trazabilidad)
- [2.5.3. Vida útil y desempeño en campo](#253-vida-útil-y-desempeño-en-campo)
- [2.5.4. Celda HVOF y sus partes](#254-celda-hvof-y-sus-partes)
- [2.5.5. Proceso de rociado y monitoreo](#255-proceso-de-rociado-y-monitoreo)
- [2.5.6. Fallas y diagnóstico](#256-fallas-y-diagnóstico)
- [2.5.7. Alertas y evidencia de calidad](#257-alertas-y-evidencia-de-calidad)
- [2.5.8. Control industrial y red de la celda](#258-control-industrial-y-red-de-la-celda)
- [2.5.9. Tags, umbrales y lógica del PLC](#259-tags-umbrales-y-lógica-del-plc)
- [2.5.10. Proceso HVOF y calidad del recubrimiento](#2510-proceso-hvof-y-calidad-del-recubrimiento)
- [2.5.11. Contexto de los componentes mineros](#2511-contexto-de-los-componentes-mineros)

- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
- [3.1. User Stories.](#31-user-stories)
- [3.2. Impact Mapping.](#32-impact-mapping)
- [3.3. Product Backlog](#33-product-backlog)

- [Capítulo IV: Product Design](#capítulo-iv-product-design)
- [4.1. Style Guidelines.](#41-style-guidelines)
- [4.1.1. General Style Guidelines.](#411-general-style-guidelines)
- [4.1.2. Web Style Guidelines.](#412-web-style-guidelines)
- [4.2. Information Architecture.](#42-information-architecture)
- [4.2.1. Organization Systems.](#421-organization-systems)
- [4.2.2. Labeling Systems.](#422-labeling-systems)
- [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
- [4.2.4. Searching Systems.](#424-searching-systems)
- [4.2.5. Navigation Systems.](#425-navigation-systems)
- [4.3. Landing Page UI Design.](#43-landing-page-ui-design)
- [4.3.1. Landing Page Wireframe.](#431-landing-page-wireframe)
- [4.3.2. Landing Page Mock-up.](#432-landing-page-mock-up)
- [4.4. Web Applications UX/UI Design.](#44-web-applications-uxui-design)
- [4.4.1. Web Applications Wireframes.](#441-web-applications-wireframes)
- [4.4.2. Web Applications Wireflow Diagrams.](#442-web-applications-wireflow-diagrams)
- [4.4.3. Web Applications Mock-ups.](#443-web-applications-mock-ups)
- [4.4.4. Web Applications User Flow Diagrams.](#444-web-applications-user-flow-diagrams)
- [4.5. Web Applications Prototyping.](#45-web-applications-prototyping)
- [4.6. Domain-Driven Software Architecture.](#46-domain-driven-software-architecture)
- [4.6.1. Design-Level Event Storming.](#461-design-level-event-storming)
- [4.6.2. Software Architecture Context Diagram.](#462-software-architecture-context-diagram)
- [4.6.3. Software Architecture Container Diagrams.](#463-software-architecture-container-diagrams)
- [4.6.4. Software Architecture Components Diagrams.](#464-software-architecture-components-diagrams)
- [4.7. Software Object-Oriented Design.](#47-software-object-oriented-design)
- [4.7.1. Class Diagrams.](#471-class-diagrams)
- [4.8. Database Design.](#48-database-design)
- [4.8.1. Database Diagrams.](#481-database-diagrams)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
- [5.1. Software Configuration Management.](#51-software-configuration-management)
- [5.1.1. Software Development Environment Configuration.](#511-software-development-environment-configuration)
- [5.1.2. Source Code Management.](#512-source-code-management)
- [5.1.3. Source Code Style Guide & Conventions.](#513-source-code-style-guide--conventions)
- [5.1.4. Software Deployment Configuration.](#514-software-deployment-configuration)
- [5.2. Landing Page, Services & Applications Implementation.](#52-landing-page-services--applications-implementation)
- [5.2.1. Sprint 1](#521-sprint-1)
- [5.2.1.1. Sprint Planning 1.](#5211-sprint-planning-1)
- [5.2.1.2. Aspect Leaders and Collaborators.](#5212-aspect-leaders-and-collaborators)
- [5.2.1.3. Sprint Backlog 1.](#5213-sprint-backlog-1)
- [5.2.1.4. Development Evidence for Sprint Review.](#5214-development-evidence-for-sprint-review)
- [5.2.1.5. Execution Evidence for Sprint Review.](#5215-execution-evidence-for-sprint-review)
- [5.2.1.6. Services Documentation Evidence for Sprint Review.](#5216-services-documentation-evidence-for-sprint-review)
- [5.2.1.7. Software Deployment Evidence for Sprint Review.](#5217-software-deployment-evidence-for-sprint-review)
- [5.2.1.8. Team Collaboration Insights during Sprint.](#5218-team-collaboration-insights-during-sprint)
- [5.2.2. Sprint 2](#522-sprint-2)
- [5.2.2.1. Sprint Planning 2.](#5221-sprint-planning-2)
- [5.2.2.2. Aspect Leaders and Collaborators.](#5222-aspect-leaders-and-collaborators)
- [5.2.2.3. Sprint Backlog 2.](#5223-sprint-backlog-2)
- [5.2.2.4. Development Evidence for Sprint Review.](#5224-development-evidence-for-sprint-review)
- [5.2.2.5. Execution Evidence for Sprint Review.](#5225-execution-evidence-for-sprint-review)
- [5.2.2.6. Services Documentation Evidence for Sprint Review.](#5226-services-documentation-evidence-for-sprint-review)
- [5.2.2.7. Software Deployment Evidence for Sprint Review.](#5227-software-deployment-evidence-for-sprint-review)
- [5.2.2.8. Team Collaboration Insights during Sprint.](#5228-team-collaboration-insights-during-sprint)
- [5.2.3. Sprint 3](#523-sprint-3)
- [5.2.3.1. Sprint Planning 3.](#5231-sprint-planning-3)
- [5.2.3.2. Aspect Leaders and Collaborators.](#5232-aspect-leaders-and-collaborators)
- [5.2.3.3. Sprint Backlog 3.](#5233-sprint-backlog-3)
- [5.2.3.4. Development Evidence for Sprint Review.](#5234-development-evidence-for-sprint-review)
- [5.2.3.5. Execution Evidence for Sprint Review.](#5235-execution-evidence-for-sprint-review)
- [5.2.3.6. Services Documentation Evidence for Sprint Review.](#5236-services-documentation-evidence-for-sprint-review)
- [5.2.3.7. Software Deployment Evidence for Sprint Review.](#5237-software-deployment-evidence-for-sprint-review)
- [5.2.3.8. Team Collaboration Insights during Sprint.](#5238-team-collaboration-insights-during-sprint)
- [5.2.4. Sprint 4](#524-sprint-4)
- [5.2.4.1. Sprint Planning 4.](#5241-sprint-planning-4)
- [5.2.4.2. Aspect Leaders and Collaborators.](#5242-aspect-leaders-and-collaborators)
- [5.2.4.3. Sprint Backlog 4.](#5243-sprint-backlog-4)
- [5.2.4.4. Development Evidence for Sprint Review.](#5244-development-evidence-for-sprint-review)
- [5.2.4.5. Execution Evidence for Sprint Review.](#5245-execution-evidence-for-sprint-review)
- [5.2.4.6. Services Documentation Evidence for Sprint Review.](#5246-services-documentation-evidence-for-sprint-review)
- [5.2.4.7. Software Deployment Evidence for Sprint Review.](#5247-software-deployment-evidence-for-sprint-review)
- [5.2.4.8. Team Collaboration Insights during Sprint.](#5248-team-collaboration-insights-during-sprint)
- [5.3. Validation Interviews.](#53-validation-interviews)
- [5.3.1. Diseño de Entrevistas.](#531-diseño-de-entrevistas)
- [5.3.2. Registro de Entrevistas.](#532-registro-de-entrevistas)
- [5.3.3. Evaluaciones según heurísticas.](#533-evaluaciones-según-heurísticas)
- [5.4. Video About-the-Product.](#54-video-about-the-product)
- [Conclusiones](#conclusiones)
- [Conclusiones y recomendaciones.](#conclusiones-y-recomendaciones)
- [Video About-the-Team.](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Anexo A. Videos de Exposiciones](#anexo-a-videos-de-exposiciones)
  - [Anexo B. Enlaces importantes](#anexo-b-enlaces-importantes)

<div style="page-break-after: always"></div>

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 5**

**Criterio:** La capacidad de funcionar efectivamente en un equipo cuyos miembros juntos proporcionan liderazgo, crean un entorno de colaboración e inclusivo, establecen objetivos, planifican tareas y cumplen objetivos.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 5.

| Criterio específico | Acciones realizadas | Conclusiones |
|---|---|---|
| Trabaja en equipo para proporcionar liderazgo en forma conjunta | **Navarro Aldoradin, Carolina Celeste**<br>*AV1*<br>- Lideró los aspectos de Product Owner y Scrum Master del Sprint 1: priorización del Product Backlog y conducción de las ceremonias Scrum.<br>- Facilitó la sesión de Big Picture EventStorming y la definición del Ubiquitous Language.<br>*TB1*<br>- Configuró la base de la Web Application (proyecto Vue, Fake API, navegación e internacionalización) sobre la que trabajó el resto del Sprint 2.<br>*AV2*<br>- Lideró la arquitectura de la REST API (Shared Kernel, eventos de dominio, Fault Diagnosis y Reporting), la conexión de la Web Application con la plataforma y el despliegue de ambos productos en Azure.<br>*TB2*<br>- Mantuvo los aspectos de Product Owner y Scrum Master del Sprint 4, definiendo el alcance del aislamiento de datos por organización.<br><br>**Catacora Tupa, Jhon Deyner**<br>*AV1*<br>- Lideró los aspectos de Desarrollo Frontend y DevOps del Sprint 1: implementación y despliegue del Landing Page en GitHub Pages.<br>*TB1*<br>- Lideró la implementación de la Web Application en el Sprint 2 (IAM, Billing, Equipment y Process Monitoring) y la revisión e integración de los Pull Requests en `develop`.<br>*AV2*<br>- Lideró los bounded contexts Traceability, IAM y Process Monitoring de la REST API y documentó el Sprint 3 y las entrevistas de validación en el informe.<br>*TB2*<br>- Lideró los aspectos de Desarrollo Frontend, Base de Datos y DevOps del Sprint 4: adaptación de la Web Application a las consultas por organización, integración de los Pull Requests #9 y #21 a #23 y consolidación del informe para TB2.<br><br>**Alvarez Falen, Esteban Valentino**<br>*AV1*<br>- Lideró los aspectos de Aseguramiento de Calidad y Documentación Técnica del Sprint 1, coordinando la consolidación del informe.<br>*AV2*<br>- Lideró el bounded context Equipment de la REST API y el análisis de sesión de la Web Application, y coordinó la auditoría de dependencias.<br>*TB2*<br>- Lideró el aspecto de Desarrollo Backend del Sprint 4: aislamiento por organización de los listados de Traceability y Process Monitoring y su exposición como sub-recursos anidados. | - El equipo distribuyó el liderazgo por aspectos (Leadership-and-Collaboration Matrix), de modo que cada integrante condujo al menos un frente del proyecto en cada Sprint.<br>- El liderazgo compartido permitió avanzar en paralelo sobre el informe, el Landing Page y la Web Application sin depender de una sola persona.<br>- La rotación de colaboradores entre aspectos facilitó que todos los integrantes conocieran el dominio HVOF y el ubiquitous language del producto. |
| Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos. | **Navarro Aldoradin, Carolina Celeste**<br>*AV1*<br>- Startup Profile, Solution Profile, antecedentes y problemática.<br>- Diseño de entrevistas, User Stories, Impact Mapping y Product Backlog en Trello.<br>- Diagramas de clases y de base de datos.<br>*TB1*<br>- Configuración inicial, navegación e internacionalización de la Web Application.<br>*AV2*<br>- Shared Kernel, Fault Diagnosis y Reporting de la REST API; tema de marca, Quick Start, reportes PDF y releases de la Web Application; despliegue en Azure; secciones About del Landing Page; revisión del informe para AV2.<br><br>**Catacora Tupa, Jhon Deyner**<br>*AV1*<br>- Lean UX Assumptions, segmentos objetivo, registro de entrevistas y User Personas.<br>- Organization, Labeling, Searching y Navigation Systems; wireframes y mock-ups.<br>- Software Configuration Management.<br>*TB1*<br>- Sprint 2 de la Web Application (US01–US09, US19, US21–US24) y su documentación en el informe.<br>- Corrección de formato del informe y revisión de cumplimiento con el enunciado.<br>*AV2*<br>- IAM (JWT), Traceability y Process Monitoring de la REST API; casos de falla y Quick Start en la Web Application; Sprint 3 y diseño de entrevistas de validación en el informe.<br>*TB2*<br>- Endpoints de consulta por organización en la REST API; consumo de usuarios, sistemas HVOF y recetas de la organización en la Web Application.<br>- Sprint 4, enlaces de los videos, actualización de Collaboration Insights y Student Outcome, y corrección de inconsistencias del informe.<br><br>**Alvarez Falen, Esteban Valentino**<br>*AV1*<br>- Descripción de la startup, perfiles, Lean UX Problem Statements y análisis competitivo.<br>- Style Guidelines y SEO Tags and Meta Tags.<br>- Sprint Planning 1.<br>*AV2*<br>- Equipment (sistemas HVOF y recetas) de la REST API; análisis de sesión y actualización de dependencias de la Web Application.<br>*TB2*<br>- Sub-recursos `/customers/{id}/components`, `/customers/{id}/recuperations` y `/recuperations/{id}/spray-sessions` en la REST API, y su consumo en el store de Traceability de la Web Application. | - El equipo estableció metas por Sprint mediante Sprint Goals y las descompuso en tareas con responsables y estimaciones en el Sprint Backlog.<br>- El uso de GitFlow, Pull Requests y Conventional Commits creó un entorno de trabajo transparente, donde cada aporte queda registrado y revisado.<br>- La meta de AV1 (Landing Page implementado y desplegado) se cumplió dentro del plazo, y para TB1 se completó la primera versión de la Web Application definida en el Sprint Goal 2.<br>- En AV2 el equipo cumplió el Sprint Goal 3: REST API con seis bounded contexts desplegada en Azure App Service, Web Application conectada a ella y desplegada, y Landing Page alineado visualmente con la aplicación, además de los videos About-the-Product y About-the-Team.<br>- En TB2 el equipo avanzó el Sprint Goal 4 integrando en `develop` el aislamiento por organización de Traceability y Process Monitoring; quedan pendientes la alineación de los endpoints de IAM y Equipment entre la REST API y la Web Application, la validación de pertenencia en los sub-recursos y la publicación del release, que se documentan en 5.2.4. |

# Capítulo I: Introducción
## 1.1. Startup Profile
### 1.1.1. Descripción de la Startup
**WebRunners** es una startup tecnológica peruana enfocada en resolver problemas de grandes organizaciones, especialmente del sector Minero e Industrial, de manera ágil e innovadora. Nace de la experiencia directa en planta, donde identificamos que procesos críticos de alta especialización siguen operando con información dispersa, registros manuales y diagnósticos que dependen del conocimiento tácito de pocas personas. Combinamos conocimiento de procesos industriales con desarrollo de software moderno para convertir datos que hoy se pierden en decisiones que evitan fallas y paradas no programadas.

*Misión*
Nuestra misión es brindar a las empresas del sector minero e industrial soluciones tecnológicas que transformen los datos de sus procesos productivos en información accionable, permitiéndoles anticipar fallas, garantizar la trazabilidad de sus operaciones y sostener con evidencia la calidad que sus clientes exigen. Buscamos que ninguna organización dependa del conocimiento tácito ni de registros manuales para tomar decisiones críticas sobre sus procesos.

*Visión*
Ser la plataforma de referencia en Latinoamérica para el monitoreo y la trazabilidad de procesos industriales de alta especialización, reconocida por acercar la analítica de datos a operaciones que históricamente han quedado fuera de la transformación digital, y por convertir cada proceso ejecutado en conocimiento que mejora el siguiente.


### 1.1.2. Perfiles de integrantes del equipo

| Foto de participante | Nombres y apellidos | Código de estudiante | Descripción de carrera | Principales conocimiento técnicos y habilidades |
|:---|:---|:---|:---|:---|
| <img src="assets/img/chapter-i/startup-profile/carolina-navarro.jpeg" width="150"> | Carolina Celeste Navarro Aldoradin | U20241B962 | Ingeniería de Software, Universidad Peruana de Ciencias Aplicadas | Cuento con conocimiento del lenguaje Java, C#, C++, Javascript, Python y Ladder. Asimismo, cuento con experiencia en proyectos de integración, monitoreo e IoT en entornos industriales. |
| <img src="assets/img/chapter-i/startup-profile/Esteban-alvarez.png" width="150"> | Esteban Valentino Alvarez Falen | U202315628 | Ingeniería de Software, Universidad Peruana de Ciencias Aplicadas | Soy un estudiante de la carrera de Ingeniería de Software, estoy en la universidad UPC. No cuento con experiencia laboral en programas, sin embargo a lo largo de mi carrera estoy realizando proyectos para mejorar en código, trabajo en equipo y organización de proyectos. Soy una persona que le gusta pensar en soluciones y encontrar motivaciones para innovar e implementar. |
| <img src="assets/img/chapter-i/startup-profile/jhon-catacora.jpeg" width="150"> | Jhon Deyner Catacora Tupa | U202425159 | Ingeniería de Software, Universidad Peruana de Ciencias Aplicadas | Soy estudiante de Ingeniería de Software con interés en el desarrollo web frontend. Cuento con conocimientos en JavaScript, HTML5, CSS3 y Vue 3, y en el uso de Git con Gitflow para el trabajo colaborativo. Me interesa construir interfaces claras y bien organizadas, aplicando buenas prácticas de diseño de software. |

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

La minería constituye el principal motor exportador de la economía peruana. Según el Boletín Estadístico Minero del Ministerio de Energía y Minas, las exportaciones de productos mineros totalizaron US$ 62,848 millones durante 2025, un crecimiento de 27.2 % respecto al año anterior, y representaron alrededor del 67.5 % del valor total exportado por el país. Esta magnitud implica que cualquier interrupción en la cadena de operación minera tiene un impacto directo sobre la economía nacional.

Para sostener esa operación, las mineras dependen de componentes sometidos a desgaste abrasivo severo: ejes de bombas de lodo, rodillos, válvulas e impulsores. Una de las tecnologías más empleadas para extender la vida útil de estas piezas es el recubrimiento por proyección térmica de alta velocidad (HVOF, High Velocity Oxygen Fuel), que deposita capas metálicas de alta densidad y resistencia al desgaste. En el Perú, este servicio no lo ejecuta la minera directamente, sino empresas especializadas que operan como proveedores del sector.

La calidad del recubrimiento depende críticamente de los parámetros de proceso. Khan, Shah y Shamim (2019) establecieron que la calidad del recubrimiento HVOF depende en gran medida de las condiciones operativas seleccionadas durante la aplicación, y estudios posteriores confirman que variables como la tasa de alimentación de polvo, la distancia de proyección, la relación combustible-oxígeno y el flujo total de gases inciden directamente sobre propiedades clave como porosidad, dureza y resistencia al desgaste. Fabricantes de equipos advierten que estas variables deben tratarse como parámetros de proceso con valores y tolerancias formalmente definidos, ya que sin ese control la calidad del recubrimiento puede verse afectada de formas inesperadas y costosas.

Pese a ello, el monitoreo en tiempo real del proceso sigue siendo un desafío técnico. Malamousi, Delibasis y Kamnis (2024) señalan que la proyección térmica es difícil de monitorear en tiempo real debido a las altas velocidades y temperaturas involucradas y al movimiento continuo de la pistola o de la pieza, y que los equipos de monitoreo estáticos existentes no logran seguir la antorcha, lo que dificulta asegurar parámetros óptimos de proceso. En paralelo, la literatura reciente sobre Industria 4.0 aplicada a proyección térmica plantea la necesidad de implementar un control de proceso más inteligente que integre datos de sensores con parámetros de máquina, características del material de aporte y métricas de calidad posteriores a la deposición, para cumplir requisitos de confiabilidad y repetibilidad.

En el contexto peruano, las empresas de servicio de recubrimiento HVOF enfrentan tres problemas concurrentes.

Primero, pérdida de trazabilidad del proceso. Los parámetros de operación se generan en el PLC de la máquina, pero se conservan en registros locales o en formatos no consultables. Cuando el cliente exige evidencia de que un lote fue recubierto dentro de tolerancias, la empresa carece de un respaldo estructurado que vincule la orden de fabricación (OF) y la orden de trabajo (WO) con las condiciones reales de la sesión de rociado. Esta dependencia de registros dispersos es un problema documentado en la industria: los procesos basados en papel introducen riesgos de lectura errónea, registro inconsistente e información fragmentada, que retrasan la detección y resolución de incidencias.

Segundo, diagnóstico de fallas dependiente de conocimiento tácito. Cuando el equipo se detiene por una falla, como bloqueo del alimentador, sobrepresión de tolva, paro por temporizador, la identificación de la causa raíz depende de la experiencia de pocos técnicos y de la revisión manual de registros crudos. No existe un mecanismo que correlacione automáticamente la falla con el componente de máquina responsable, lo que prolonga el tiempo de diagnóstico y dificulta detectar patrones recurrentes.

Tercero, imposibilidad de análisis retrospectivo contra el PCR. Las piezas recubiertas se entregan con una expectativa de vida útil formalizada en el Planned Component Replacement (PCR). Cuando una pieza retorna del campo antes de alcanzar ese objetivo, no es posible reconstruir con qué parámetros fue recubierta ni determinar si la falla prematura tuvo origen en el proceso de recubrimiento, en el material, o en las condiciones de operación en mina.

El costo de esta brecha de información es significativo. El reporte True Cost of Downtime de Siemens estima que las 500 mayores empresas del mundo pierden alrededor del 11 % de sus ingresos por paradas no planificadas, equivalente a USD 1.4 billones anuales, y la falla de componentes críticos representa el 45 % de los casos reportados de downtime. En el sector minero específicamente, estimaciones de la industria sitúan el costo promedio de una parada de equipo en torno a US$ 180,000 por incidente.

En síntesis, existe una desconexión entre los datos que la máquina HVOF ya genera y la capacidad de la organización para convertirlos en trazabilidad verificable, diagnóstico oportuno y aprendizaje sobre el desempeño en campo. EdgeWatch se propone cerrar esa brecha mediante una plataforma que capture la telemetría del proceso, la vincule a la orden de trabajo y a la pieza del cliente, correlacione las fallas con el componente de máquina implicado, y permita contrastar el desempeño real en operación contra el PCR comprometido.

Para delimitar el problema, el equipo aplicó la técnica de las 5W y 2H (What, Who, Where, When, Why, How y How Much):

| Pregunta | Respuesta |
|---|---|
| **What** (¿Qué?) | Los datos que el PLC de la máquina HVOF genera durante cada sesión de rociado no se convierten en trazabilidad verificable, diagnóstico oportuno de fallas ni aprendizaje sobre el desempeño del componente en campo. |
| **Who** (¿Quién?) | Los Ingenieros de Calidad, Supervisores de Mantenimiento y Operadores de las empresas de servicio de recubrimiento HVOF y de las plantas industriales con línea propia; de forma indirecta, los ingenieros de confiabilidad de las empresas mineras que reciben las piezas. |
| **Where** (¿Dónde?) | En los talleres de recubrimiento HVOF del Perú (Lima, Callao y regiones mineras) y en las operaciones mineras donde se instalan los componentes recuperados. |
| **When** (¿Cuándo?) | Durante la sesión de rociado (cuando ocurre una desviación o una parada), al entregar el lote al cliente (cuando se exige evidencia de calidad) y cuando una pieza retorna de campo antes de cumplir su PCR. |
| **Why** (¿Por qué?) | Porque los parámetros quedan en registros locales o en papel, no se vinculan con la OF, la WO ni el cliente, y el diagnóstico de fallas depende del conocimiento tácito de pocos técnicos. |
| **How** (¿Cómo?) | Hoy la evidencia se reconstruye manualmente cruzando archivos del PLC, bitácoras y la memoria del personal; las fallas se diagnostican revisando registros crudos y por prueba y error. |
| **How Much** (¿Cuánto?) | Las paradas no planificadas cuestan a las 500 mayores empresas del mundo alrededor del 11 % de sus ingresos, y en minería el costo promedio de una parada de equipo se estima en US$ 180,000 por incidente. |

Como objetivo, la solución debe permitir que cada sesión de rociado quede vinculada a su orden de trabajo y a la pieza del cliente, que las desviaciones y fallas se detecten y diagnostiquen a tiempo, y que el desempeño en campo pueda contrastarse con el PCR. Como restricciones del alcance, EdgeWatch no modifica el PLC ni el software del fabricante del equipo (la telemetría se recibe a través de un gateway) y no gestiona el mantenimiento correctivo o preventivo de la celda.

A continuación, se muestra un árbol de problemas que ordena visualmente las causas y efectos del problema mencionados anteriormente.

```mermaid
flowchart BT

classDef efectoFinal fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#FFFFFF
classDef efectoDirecto fill:#EF9A9A,stroke:#C62828,stroke-width:1px,color:#000000
classDef central fill:#FFB300,stroke:#E65100,stroke-width:3px,color:#000000
classDef causaDirecta fill:#90CAF9,stroke:#1565C0,stroke-width:1px,color:#000000
classDef causaRaiz fill:#C8E6C9,stroke:#2E7D32,stroke-width:1px,color:#000000

PC["<b>PROBLEMA CENTRAL</b><br/><br/>Las empresas de servicio de recubrimiento HVOF<br/>no logran convertir los datos que genera el proceso<br/>en trazabilidad verificable, diagnostico oportuno<br/>ni aprendizaje sobre el desempeno en campo"]

CR1["La telemetria del PLC se guarda<br/>en archivos locales no consultables"]
CR2["No existe vinculo entre el dato de proceso<br/>y la OF / WO / cliente / modelo"]
CR3["El registro de la sesion de rociado<br/>se lleva de forma manual o en papel"]

CR4["No hay catalogo formal de reglas<br/>causa-efecto para las fallas"]
CR5["La falla no se correlaciona<br/>con el componente de maquina responsable"]
CR6["El diagnostico exige revision manual<br/>de logs crudos del PLC"]

CR7["El PCR comprometido no se registra<br/>de forma digital ni consultable"]
CR8["El retorno de la pieza desde mina<br/>no se vincula a su sesion de rociado"]

CR9["Los umbrales nominales por equipo<br/>no estan parametrizados en el sistema"]
CR10["La desviacion depende de que el operador<br/>la advierta en el tablero de la maquina"]

CD1["<b>C1.</b> Perdida de trazabilidad<br/>del proceso de rociado"]
CD2["<b>C2.</b> Diagnostico de fallas dependiente<br/>del conocimiento tacito de pocas personas"]
CD3["<b>C3.</b> Imposibilidad de analisis retrospectivo<br/>del desempeno en campo contra el PCR"]
CD4["<b>C4.</b> Deteccion tardia de desviaciones<br/>durante la operacion"]

ED1["<b>E1.</b> Imposible emitir evidencia documentada<br/>de calidad al cliente minero"]
ED2["<b>E2.</b> Tiempo de diagnostico prolongado<br/>ante cada parada del equipo"]
ED3["<b>E3.</b> Fallas recurrentes no detectadas<br/>ni atribuidas a un componente"]
ED4["<b>E4.</b> Piezas recubiertas fuera de tolerancia<br/>sin que se advierta a tiempo"]
ED5["<b>E5.</b> No se puede determinar el origen<br/>de una falla prematura en campo"]

EF1["<b>EF1.</b> Paradas no planificadas<br/>y sobrecosto operativo"]
EF2["<b>EF2.</b> Componentes que fallan<br/>antes de alcanzar su PCR"]
EF3["<b>EF3.</b> Perdida de confianza y de contratos<br/>con clientes del sector minero"]
EF4["<b>EF4.</b> El conocimiento del proceso no se acumula:<br/>cada falla se resuelve desde cero"]

CR1 --> CD1
CR2 --> CD1
CR3 --> CD1

CR4 --> CD2
CR5 --> CD2
CR6 --> CD2

CR7 --> CD3
CR8 --> CD3

CR9 --> CD4
CR10 --> CD4

CD1 --> PC
CD2 --> PC
CD3 --> PC
CD4 --> PC

%% Main problem

PC --> ED1
PC --> ED2
PC --> ED3
PC --> ED4
PC --> ED5

ED1 --> EF3
ED2 --> EF1
ED3 --> EF1
ED3 --> EF4
ED4 --> EF2
ED5 --> EF2
ED5 --> EF4
ED4 --> EF3

%% Styles

class PC central
class CD1,CD2,CD3,CD4 causaDirecta
class CR1,CR2,CR3,CR4,CR5,CR6,CR7,CR8,CR9,CR10 causaRaiz
class ED1,ED2,ED3,ED4,ED5 efectoDirecto
class EF1,EF2,EF3,EF4 efectoFinal
```

### 1.2.2. Lean UX Process.

El Lean UX Process permite a WebRunners validar de forma temprana las creencias que sustentan EdgeWatch, evitando construir funcionalidad sobre supuestos no verificados. El proceso parte de un enunciado único del problema para todo el proyecto, del cual se derivan los assumptions organizados en cinco categorías, y de estos, específicamente de los feature assumptions, se formulan los hypothesis statements que el equipo someterá a validación durante los sprints. Se aplica la versión del template Brand new initiative, dado que EdgeWatch no constituye la evolución de un producto existente sino una iniciativa nueva.

#### 1.2.2.1. Lean UX Problem Statements.

***El estado actual del*** *mercado de recubrimiento por proyección térmica industrial (HVOF) se ha centrado principalmente en la entrega del recubrimiento como un servicio físico a clientes de minería e industria pesada, en la experiencia del operador como el mecanismo principal para detectar desviaciones en el proceso, y en flujos de trabajo donde los parámetros de proceso generados por el PLC de la máquina permanecen en registros locales que nunca se vinculan a la orden de trabajo, al componente del cliente ni a su vida útil esperada.*

***Lo que los productos/servicios existentes no logran abordar es*** *la brecha entre la telemetría que el equipo HVOF ya genera y la capacidad de la organización para convertirla en trazabilidad verificable, diagnósticos oportunos de fallas que apunten a una pieza específica de la máquina, y aprendizaje retrospectivo sobre el desempeño real en campo de los componentes recubiertos frente a su objetivo de Reemplazo Planificado de Componentes (PCR).*

***Nuestro producto/servicio abordará esta brecha al*** *proporcionar una plataforma web que ingesta telemetría del proceso de rociado en tiempo real a través de una API RESTful, vincula cada sesión de rociado con su orden de fabricación (OF), orden de trabajo (WO), cliente y modelo de componente, genera alertas cuando los parámetros se encuentran fuera de los rangos nominales del equipo, aplica un catálogo configurable de reglas causa-efecto para identificar la pieza de la máquina sospechosa, y registra la vida útil en campo para contrastar el desempeño real frente al PCR comprometido.*

***Nuestro enfoque inicial estará en*** *proveedores especializados de servicios de recubrimiento HVOF que operan en el Perú, que atienden a clientes de minería y tienen la exigencia de demostrar la calidad del proceso, y de forma secundaria en plantas industriales que operan una línea de proyección térmica propia (in-house).*

***Sabremos que tenemos éxito cuando veamos*** *a los proveedores de servicios de recubrimiento emitir evidencia de calidad generada por la plataforma para al menos el 80% de sus órdenes de trabajo entregadas, una reducción de al menos el 40% en el tiempo necesario para determinar la causa probable de una parada de equipo, y al menos el 60% de los componentes retornados con su vida útil en campo registrada y contrastada contra su objetivo de PCR dentro de la plataforma.*


#### 1.2.2.2. Lean UX Assumptions.

A continuación se enumeran las creencias resultantes de la sesión de discusión del equipo, organizadas según los cinco tipos de assumptions establecidos en Lean UX. Estos enunciados constituyen creencias, no preguntas de discusión.

**Business Assumptions**

1. Creemos que existe en el Perú un número suficiente de empresas de servicio especializado en recubrimiento HVOF y de plantas industriales con línea propia como para sostener un modelo de suscripción B2B.
2. Creemos que la presión por trazabilidad proviene del cliente final (minera) y se transfiere contractualmente al proveedor de recubrimiento, lo que convierte la evidencia de proceso en un requisito comercial y no en una mejora opcional.
3. Creemos que las empresas del segmento están dispuestas a pagar una suscripción mensual por equipo monitoreado, siempre que el costo sea marginal frente al costo de una parada no planificada.
4. Creemos que WebRunners puede construir y operar la plataforma con tecnologías open source (.NET, Vue, MySQL) sin incurrir en costos de licenciamiento que comprometan el margen.
5. Creemos que la integración con el equipo HVOF puede realizarse mediante un gateway que exponga la telemetría vía API REST, sin requerir modificar el PLC ni el software del fabricante del equipo.
6. Creemos que el conocimiento del dominio industrial que posee el equipo constituye una barrera de entrada frente a competidores de software genérico de mantenimiento.

**Business Outcome Assumptions**

1. Creemos que el éxito se evidenciará en la cantidad de órdenes de trabajo cerradas en la plataforma con certificado de calidad emitido.
2. Creemos que el éxito se evidenciará en la reducción del tiempo promedio entre la ocurrencia de una falla y la identificación de su causa probable.
3. Creemos que el éxito se evidenciará en la tasa de renovación de la suscripción al término del primer año.
4. Creemos que el éxito se evidenciará en el número de componentes retornados de campo cuyo desempeño real fue registrado y contrastado contra su PCR.
5. Creemos que el éxito se evidenciará en la cantidad de sesiones de rociado registradas por mes y por equipo, como indicador de adopción sostenida.
6. Creemos que el éxito se evidenciará en la reducción del número de reclamos de clientes por fallas prematuras que no pudieron ser explicadas.

**User Assumptions**

1. Creemos que el usuario principal del segmento de empresas de servicio es el Ingeniero de Calidad o Jefe de Procesos, responsable de que el recubrimiento cumpla las especificaciones acordadas con el cliente.
2. Creemos que el usuario principal del segmento de plantas con línea in-house es el Jefe o Supervisor de Mantenimiento, responsable de la disponibilidad del equipo de recubrimiento.
3. Creemos que el operador de la cabina de rociado es un usuario secundario que interactúa con la plataforma principalmente para iniciar y cerrar sesiones, y para atender alertas.
4. Creemos que ambos perfiles poseen alta competencia en el dominio industrial pero competencia media en herramientas de software, por lo que la curva de aprendizaje debe ser mínima.
5. Creemos que estos usuarios acceden a la plataforma principalmente desde computadores de escritorio en oficina o taller, y de forma secundaria desde dispositivos móviles para consultar alertas.
6. Creemos que el técnico de mantenimiento no requiere que el sistema le indique qué hacer, sino dónde mirar: qué componente de máquina está implicado en la falla.

**User Outcome and Benefit Assumptions**

1. Creemos que el Ingeniero de Calidad busca poder respaldar ante su cliente que un lote fue recubierto dentro de tolerancias, sin depender de reconstruir información desde registros dispersos.
2. Creemos que el Jefe de Mantenimiento busca reducir el tiempo que dedica a determinar por qué se detuvo el equipo.
3. Creemos que ambos perfiles buscan anticipar fallas recurrentes antes de que impacten una ventana de producción comprometida.
4. Creemos que el usuario obtiene valor al poder responder, frente a una falla prematura en campo, si el origen estuvo en el proceso de recubrimiento o fue ajeno a él.
5. Creemos que el usuario valora que el conocimiento sobre fallas quede registrado en el sistema y no dependa de la permanencia de un especialista en la organización.
6. Creemos que el operador obtiene valor al ser advertido de una desviación mientras la sesión está en curso, y no al finalizarla.

**Feature Assumptions**

1. Creemos que un endpoint REST de ingesta de telemetría que registre las lecturas de proceso durante la sesión de rociado permitirá conservar el dato que hoy se pierde.
2. Creemos que vincular cada sesión de rociado con su OF, WO, cliente y modelo de componente permitirá reconstruir la historia completa de cualquier pieza.
3. Creemos que permitir la configuración de rangos nominales por equipo y la detección automática de desviaciones permitirá identificar condiciones fuera de tolerancia sin depender de la vigilancia del operador.
4. Creemos que un módulo de alertas en tiempo real notificará al responsable en el momento en que la desviación ocurre.
5. Creemos que un catálogo configurable de reglas causa-efecto que identifique el componente de máquina sospechoso reducirá el tiempo de diagnóstico.
6. Creemos que la detección de patrones recurrentes de falla por componente permitirá anticipar problemas antes de que provoquen una parada mayor.
7. Creemos que la generación exportable de certificados de calidad por orden de trabajo permitirá entregar evidencia documentada al cliente.
8. Creemos que el registro de vida útil en campo contrastado contra el PCR comprometido permitirá evaluar el desempeño real del recubrimiento a lo largo del tiempo.
9. Creemos que reportes de tasa de falla agrupados por cliente y por modelo de componente revelarán patrones que hoy no son visibles para la organización.
10. Creemos que plantillas de reporte personalizables por la organización (marca, página y secciones de widgets) permitirán que el certificado de calidad y el reporte de sesión se adapten al formato que exige cada cliente minero sin desarrollo adicional.
11. Creemos que una puesta en marcha guiada, que cree en un paso el sistema HVOF, su receta, el cliente y la primera orden, permitirá que una organización nueva registre su primera sesión de rociado el mismo día en que se suscribe.

#### 1.2.2.3. Lean UX Hypothesis Statements.

Se formula un hypothesis statement por cada feature assumption enunciado en la sección anterior, siguiendo el template establecido.  

---
**Hypothesis Statement 01. Ingesta de telemetría de proceso**

**Creemos que lograremos** un incremento en la cantidad de sesiones de rociado con registros completos de proceso almacenados en la plataforma  
**Si** los Ingenieros de Calidad en empresas de servicio de recubrimiento HVOF y los Supervisores de Mantenimiento en plantas de recubrimiento in-house  
**Obtienen** un registro permanente y consultable de las condiciones bajo las cuales se ejecutó cada sesión de rociado  
**Con** un endpoint RESTful de ingesta de telemetría que registre las lecturas de proceso durante toda la sesión de rociado.

---
**Hypothesis Statement 02. Vinculación de la sesión con OF, WO, cliente y modelo**

**Creemos que lograremos** un incremento en el porcentaje de órdenes de trabajo que pueden ser completamente trazadas desde el cliente hasta las condiciones de proceso  
**Si** los Ingenieros de Calidad en empresas de servicio de recubrimiento HVOF  
**Obtienen** la capacidad de reconstruir la historia completa de cualquier componente recubierto a demanda  
**Con** la vinculación de cada sesión de rociado con su orden de fabricación, orden de trabajo, cliente y modelo de componente.  

---
**Hypothesis Statement 03. Rangos nominales y detección de desviaciones**  

**Creemos que lograremos** una reducción en la cantidad de componentes recubiertos fuera de especificación sin ser detectados  
**Si** los Ingenieros de Calidad y los Operadores de cabina de rociado  
**Obtienen** la identificación automática de condiciones fuera de tolerancia sin depender de una supervisión manual continua  
**Con** la configuración de rangos nominales de parámetros por equipo y la detección automática de desviaciones.  

---
**Hypothesis Statement 04. Alertas en tiempo real**  

**Creemos que lograremos** una reducción en el tiempo promedio entre una desviación del proceso y la respuesta del responsable  
**Si** los Operadores de cabina de rociado y los Supervisores de Mantenimiento  
**Obtienen** conocimiento oportuno de una desviación mientras la sesión aún está en curso y no después de que finalice  
**Con** un módulo de alertas en tiempo real que notifique al usuario responsable cuando se detecte una desviación o falla.  

---
**Hypothesis Statement 05. Diagnóstico asistido por reglas causa-efecto**  

**Creemos que lograremos** una reducción de al menos el 40% en el tiempo requerido para determinar la causa probable de una parada de equipo  
**Si** los Supervisores de Mantenimiento y los técnicos de mantenimiento  
**Obtienen** un diagnóstico que señale la pieza específica de la máquina involucrada en lugar de un código de falla sin procesar  
**Con** un catálogo configurable de reglas causa-efecto que correlacione la falla con una pieza de máquina sospechosa.

---
**Hypothesis Statement 06. Detección de patrones recurrentes de falla**  

**Creemos que lograremos** una reducción en las paradas no planificadas durante las ventanas de producción comprometidas  
**Si** los Supervisores de Mantenimiento tanto en empresas de servicio de recubrimiento como en plantas con línea in-house  
**Obtienen** visibilidad temprana de las piezas de máquina que están fallando reiteradamente  
**Con** la detección automática de patrones recurrentes de falla agrupados por pieza de máquina y por equipo.  

---
**Hypothesis Statement 07. Certificados de calidad por orden de trabajo**  

**Creemos que lograremos** evidencia de calidad generada por la plataforma para al menos el 80% de las órdenes de trabajo entregadas  
**Si** los Ingenieros de Calidad en empresas de servicio de recubrimiento HVOF  
**Obtienen** la capacidad de entregar a sus clientes mineros un respaldo documentado de que el lote fue recubierto dentro de las tolerancias  
**Con** la generación exportable de certificados de calidad por orden de trabajo.  

---
**Hypothesis Statement 08. Registro de vida útil contra PCR**  

**Creemos que lograremos** que la vida útil en campo sea registrada y contrastada contra el PCR para al menos el 60% de los componentes retornados  
**Si** los Ingenieros de Calidad y los Supervisores de Mantenimiento  
**Obtienen** la capacidad de determinar si una falla prematura en campo se originó en el proceso de recubrimiento o por una causa externa  
**Con** el registro de vida útil en campo contrastado contra el objetivo de Reemplazo Planificado de Componentes (PCR) comprometido.  

---

**Hypothesis Statement 09. Reportes de tasa de falla por cliente y modelo**  

**Creemos que lograremos** un incremento en la cantidad de decisiones de mejora de procesos respaldadas por evidencia histórica  
**Si** los Ingenieros de Calidad y los Jefes de Planta  
**Obtienen** visibilidad sobre patrones de falla que no son observables a partir de órdenes de trabajo individuales  
**Con** reportes de tasa de fallas agrupados por cliente y por modelo de componente.

---
**Hypothesis Statement 10. Plantillas de reporte personalizables**

**Creemos que lograremos** un incremento en la proporción de certificados y reportes de sesión aceptados por el cliente sin reprocesos de formato
**Si** los Ingenieros de Calidad
**Obtienen** documentos PDF con la marca, la página y las secciones que cada cliente exige
**Con** un constructor de plantillas de reporte con vista previa y plantillas estándar por tipo de documento.

---
**Hypothesis Statement 11. Puesta en marcha guiada**

**Creemos que lograremos** una reducción del tiempo entre la suscripción de una organización y su primera sesión de rociado registrada
**Si** los Administradores y Supervisores de Operaciones
**Obtienen** una lista de verificación de lo que la planta necesita y un aprovisionamiento de ejemplo en un solo paso
**Con** la vista Quick Start, que crea el sistema HVOF, sus subsistemas, la receta activa, el cliente, el componente y la orden, e inicia la sesión.

---

#### 1.2.2.4. Lean UX Canvas.

A continuación se presenta el Lean UX Canvas (versión 2, Jeff Gothelf) elaborado por el equipo, el cual consolida en un solo artefacto el problema de negocio, los resultados esperados, los usuarios, las soluciones propuestas y las hipótesis derivadas de las secciones anteriores. Los cuadros 7 y 8 establecen la prioridad de aprendizaje del equipo para el primer ciclo de validación.

| # | Cuadro | Contenido |
|:---:|---|---|
| 1 | **Business Problem** | Las empresas de servicio de recubrimiento HVOF no logran convertir la telemetría que su equipo ya genera en trazabilidad verificable, diagnóstico oportuno de fallas ni aprendizaje sobre el desempeño en campo frente al PCR. Esto les impide sustentar la calidad ante sus clientes mineros y prolonga las paradas no programadas. |
| 2 | **Business Outcomes** | Órdenes de trabajo cerradas con certificado de calidad emitido (meta: 80 %); reducción del tiempo entre una falla y su causa probable (meta: 40 %); componentes retornados con vida útil contrastada contra el PCR (meta: 60 %); renovación de suscripciones al primer año. |
| 3 | **Users** | Ingeniero de Calidad / Jefe de Procesos (Segmento 1), Jefe o Supervisor de Mantenimiento (Segmento 2), Operador de cabina de rociado e Ingeniero de Confiabilidad de la empresa minera. |
| 4 | **User Outcomes & Benefits** | Respaldar ante el cliente que un lote fue recubierto dentro de tolerancias sin reconstruir información; saber qué parte de la celda revisar ante una parada; anticipar fallas recurrentes; conservar el conocimiento sobre fallas en el sistema. |
| 5 | **Solutions** | Ingesta de telemetría vía API REST, vinculación de cada sesión con OF/WO/cliente/modelo, rangos nominales con detección de desviaciones, alertas en tiempo real, diagnóstico por reglas causa-efecto, detección de patrones recurrentes, certificados de calidad, registro de vida útil contra PCR y reportes de tasa de falla. |
| 6 | **Hypotheses** | Los once Hypothesis Statements de la sección 1.2.2.3, uno por cada feature assumption. |
| 7 | **What's the most important thing we need to learn first?** | Si el cliente minero acepta un certificado generado por la plataforma como evidencia formal de calidad (Hypothesis Statement 07) y si el diagnóstico por reglas reduce de forma visible el tiempo de diagnóstico (Hypothesis Statement 05). |
| 8 | **What's the least amount of work we need to do to learn the next most important thing?** | Mostrar a Ingenieros de Calidad y Supervisores de Mantenimiento entrevistados un prototipo navegable con una sesión de rociado registrada, su certificado y un caso de falla diagnosticado, y recoger su reacción en las entrevistas de validación (5.3). |

<img src="assets/img/chapter-i/lean-ux/lean-ux-canvas.png" alt="Lean UX Canvas de EdgeWatch" width="100%">

## 1.3. Segmentos objetivo

EdgeWatch se dirige a organizaciones que **operan** un proceso de recubrimiento térmico HVOF, no a quienes consumen sus resultados. Esta distinción es determinante: las empresas mineras son las que exigen la garantía de vida útil y las que sufren el costo de una falla prematura, pero no operan equipos HVOF ni serían las usuarias directas de la plataforma. Actúan como la fuente de presión contractual que motiva la adquisición del producto, no como segmento de usuario. En consecuencia, se han definido dos segmentos objetivo diferenciados por el **tipo de operación** que realizan y no por su tamaño, ya que es el tipo de operación—servicio a terceros frente a operación interna, el que genera necesidades y motivaciones de compra distintas.

### Contexto de mercado

La minería constituye el principal motor exportador de la economía peruana. Según el Boletín Estadístico Minero del Ministerio de Energía y Minas, las exportaciones de productos mineros totalizaron **US$ 62,848 millones durante 2025**, un crecimiento de **27.2 %** respecto al año anterior, y representaron alrededor del **67.5 %** del valor total exportado por el país (MINEM, 2026). A octubre de 2025 existían en el Perú **19,151 titulares mineros** con derechos sobre **55,783 concesiones** (CooperAcción, 2025), lo que dimensiona la escala de la actividad que demanda servicios de mantenimiento y recuperación de componentes.

El ecosistema de proveedores que atiende a este sector tiene además una trayectoria de crecimiento proyectada. De acuerdo con estimaciones de la Sociedad Nacional de Industrias, el aporte de los proveedores mineros al PBI nacional se sitúa actualmente entre **3.5 % y 3.8 %**, y podría alcanzar hasta el **12 % para 2030** si se ejecuta la cartera de proyectos mineros estimada en **US$ 52,000 millones** (Energiminas, 2025).

El costo del problema que EdgeWatch atiende también está documentado. El reporte *True Cost of Downtime* de Siemens estima que las 500 mayores empresas del mundo pierden alrededor del **11 % de sus ingresos** por paradas no planificadas, y la falla de componentes críticos representa el **45 %** de los casos reportados de downtime. En el sector minero específicamente, estimaciones de la industria sitúan el costo promedio de una parada de equipo en torno a **US$ 180,000 por incidente** (Innovapptive, 2024).

---

### Segmento 1: Empresas de servicio especializado en recubrimiento HVOF

**Descripción**

Empresas que ofrecen recubrimiento térmico HVOF como servicio a terceros, operando una o más cabinas de rociado y atendiendo simultáneamente a varios clientes industriales, principalmente del sector minero. Su negocio depende de la capacidad de demostrar que el recubrimiento se ejecutó dentro de las especificaciones acordadas, ya que el cliente vincula la vida útil esperada de la pieza (PCR) a la calidad del proceso. En el mercado peruano este segmento es reducido y altamente especializado, lo que lo convierte en un nicho de alta concentración: pocos actores, contratos de alto valor y fuerte dependencia de la reputación técnica.

**Características demográficas y organizacionales**

| Variable | Descripción |
|---|---|
| Tipo de organización | Empresa de servicios industriales / metalmecánica especializada |
| Tamaño | Mediana empresa; entre 50 y 500 colaboradores |
| Ubicación | Lima Metropolitana y Callao (zonas industriales), con presencia comercial en regiones mineras (Arequipa, Cajamarca, Áncash, Junín) |
| Sector económico | Servicios de mantenimiento y recuperación de componentes industriales |
| Clientes principales | Empresas mineras de gran y mediana minería, oil & gas, generación eléctrica |
| Antigüedad | Organizaciones consolidadas, típicamente con más de 10 años de operación |
| Nivel de digitalización | Medio; cuentan con ERP administrativo, pero los datos de proceso permanecen en registros locales o en papel |

**Perfil del usuario dentro de la organización**

| Variable | Descripción |
|---|---|
| Rol principal | Ingeniero de Calidad / Jefe de Procesos |
| Rol secundario | Supervisor de Mantenimiento, Operador de cabina de rociado |
| Edad | 28 a 50 años |
| Formación | Ingeniería Mecánica, Metalúrgica, Industrial o de Materiales |
| Competencia en el dominio | Alta |
| Competencia digital | Media; usuario habitual de hojas de cálculo y ERP, no de herramientas analíticas |
| Dispositivo de preferencia | Computador de escritorio o laptop en oficina y taller; móvil para consulta de alertas |
| Idioma de trabajo | Español, con manejo de terminología técnica en inglés |

**Motivación de compra**

Este segmento adquiere EdgeWatch porque **sin trazabilidad no puede sostener la garantía que sus clientes le exigen**. La presión es comercial antes que operativa: la incapacidad de entregar evidencia documentada del proceso compromete la renovación de contratos con clientes mineros que auditan a sus proveedores.

---

### Segmento 2: Plantas industriales con línea de recubrimiento in-house

**Descripción**

Organizaciones cuyo negocio principal no es el recubrimiento, pero que operan una cabina de thermal spray dentro de sus instalaciones para recuperar sus propios componentes críticos. El recubrimiento es para ellos un proceso de soporte al mantenimiento, no un producto. Su preocupación central es la disponibilidad del equipo: una falla de la cabina durante una ventana de parada programada compromete todo el cronograma de mantenimiento de la planta. En el Perú este segmento es menos frecuente que el primero y se concentra en operaciones de gran escala; su presencia es considerablemente mayor en mercados como Chile, Brasil, Estados Unidos y Europa, lo que lo posiciona como vía natural de expansión regional.

**Características demográficas y organizacionales**

| Variable | Descripción |
|---|---|
| Tipo de organización | Planta industrial de gran escala con taller de mantenimiento propio |
| Tamaño | Gran empresa; más de 500 colaboradores |
| Ubicación | Regiones mineras e industriales del Perú (Áncash, Arequipa, Cajamarca, Moquegua, Ica) y mercados regionales de expansión |
| Sector económico | Minería, oil & gas, generación eléctrica, cemento, siderurgia |
| Cliente del proceso | Interno (áreas de operación y mantenimiento de la propia planta) |
| Nivel de digitalización | Medio-alto; cuentan con CMMS o SAP PM para gestión de mantenimiento, sin integración con datos de proceso del equipo de spray |

**Perfil del usuario dentro de la organización**

| Variable | Descripción |
|---|---|
| Rol principal | Jefe o Supervisor de Mantenimiento |
| Rol secundario | Ingeniero de Confiabilidad, Técnico de mantenimiento, Planner |
| Edad | 30 a 55 años |
| Formación | Ingeniería Mecánica o Industrial; personal técnico con formación en institutos tecnológicos |
| Competencia en el dominio del spray | Media; son especialistas en mantenimiento general, no en thermal spray específicamente |
| Competencia digital | Media-alta; usuarios habituales de CMMS y sistemas de gestión de activos |
| Dispositivo de preferencia | Computador de escritorio en oficina de mantenimiento; móvil o tablet en planta |
| Idioma de trabajo | Español, con manejo de terminología técnica en inglés |

**Motivación de compra**

Este segmento adquiere EdgeWatch porque **no puede permitirse que el equipo de recubrimiento falle durante una ventana crítica**. La presión es operativa: dado que sus técnicos no son especialistas en thermal spray, el diagnóstico asistido compensa la brecha de expertise y reduce la dependencia de asistencia técnica externa del fabricante del equipo.

---

### Síntesis comparativa

| Criterio | Segmento 1: Servicio especializado | Segmento 2: Línea in-house |
|---|---|---|
| Naturaleza del proceso | Negocio principal | Proceso de soporte |
| Quién decide la compra | Gerencia General / Gerencia Comercial | Jefatura de Planta / Gerencia de Mantenimiento |
| Dolor principal | Pérdida de contratos por falta de evidencia de calidad | Parada no programada durante ventana crítica |
| Usuario primario | Ingeniero de Calidad | Jefe de Mantenimiento |
| Prioridad de features | Trazabilidad OF/WO, certificados de calidad, análisis PCR | Alertas en tiempo real, diagnóstico por componente, patrones recurrentes |
| Presencia en Perú | Nicho concentrado, pocos actores | Reducida; mayor en mercados regionales |
| Rol en la estrategia | Segmento de foco inicial | Segmento de expansión |

Ambos segmentos comparten el núcleo funcional de la plataforma: ingesta de telemetría, detección de desviaciones y diagnóstico de fallas, pero difieren en el peso relativo que asignan a cada capacidad. Esta convergencia funcional con divergencia de prioridades permite a WebRunners sostener un único producto atendiendo a dos motivaciones de compra distintas, y justifica el enfoque inicial en el Segmento 1, cuyo dolor es más agudo y cuyo ciclo de venta es más corto en el mercado peruano.

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

El dominio del monitoreo de procesos de recubrimiento térmico presenta una particularidad competitiva relevante: **no existe actualmente un producto de software SaaS que cubra de extremo a extremo la trazabilidad del proceso HVOF vinculada a la orden de trabajo y al desempeño en campo del componente**. La oferta existente se concentra en dos extremos del espectro. Por un lado, fabricantes de sensórica industrial especializada que resuelven la medición del proceso con hardware propietario de alto costo, sin capa de gestión ni trazabilidad documental. Por otro, plataformas genéricas de MES, QMS y CMMS que resuelven la trazabilidad y la gestión de mantenimiento, pero desconocen por completo el dominio del thermal spray y no interpretan sus parámetros ni sus modos de falla.

EdgeWatch se ubica deliberadamente en el espacio intermedio. Por ello, el análisis considera dos competidores directos empresas que ofrecen monitoreo específico de procesos de thermal spray, y un competidor indirecto, plataforma de trazabilidad industrial genérica con oferta parcialmente similar.

| # | Competidor | Tipo | Origen | Naturaleza de la oferta |
|---|---|---|---|---|
| C1 | **Tecnar Automation** (Accuraspray 4.0 / DPV evolution) | Directo | Canadá | Sensórica en línea para monitoreo de pluma y partículas en vuelo |
| C2 | **Oerlikon Metco** (sistemas de control de proceso) | Directo | Suiza | Fabricante de equipos HVOF con software de control y hojas de parámetros |
| C3 | **DELMIAWorks** (Dassault Systèmes) | Indirecto | Francia / EE. UU. | MES/QMS con trazabilidad de manufactura genérica |



### 2.1.1. Análisis competitivo

#### Competitive Analysis Landscape

**¿Por qué llevar a cabo este análisis?**

> Determinar si existe en el mercado una solución que resuelva simultáneamente la trazabilidad del proceso HVOF vinculada a la orden de trabajo, el diagnóstico de fallas orientado al componente de máquina y el contraste del desempeño en campo contra el PCR; e identificar en qué medida las alternativas actuales resultan accesibles para empresas de recubrimiento peruanas de tamaño mediano. El objetivo es validar que existe un espacio no atendido y establecer sobre qué dimensiones EdgeWatch puede sostener una ventaja competitiva defendible.

| | **WebRunners — EdgeWatch**                                                                                                                                                                                         | **C1. Tecnar Automation** | **C2. Oerlikon Metco** | **C3. DELMIAWorks** |
|---|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|---|---|
| **PERFIL** |                                                                                                                                                                                                                              | | | |
| Overview | Startup peruana que ofrece una plataforma web SaaS para monitoreo, trazabilidad y diagnóstico de procesos HVOF, construida sobre tecnologías open source y desplegada en cloud.                                              | Fabricante canadiense de sensores en línea para procesos de proyección térmica. Su producto Accuraspray 4.0 mide temperatura, velocidad, dimensión y estabilidad de la pluma de rociado. | Fabricante suizo líder mundial de equipos y consumibles para thermal spray. Provee pistolas, polvos y sistemas de control de proceso propietarios asociados a sus equipos. | División de Dassault Systèmes que ofrece un MES/ERP con módulos de gestión de calidad y trazabilidad de manufactura para industria discreta. |
| Ventaja competitiva / ¿Qué valor ofrece a los clientes? | Conecta el dato de proceso con la orden de trabajo, el cliente y el desempeño real de la pieza en campo. Conocimiento profundo del dominio HVOF en contexto minero peruano. Costo de entrada bajo, sin hardware propietario. | Precisión metrológica certificada y calibración trazable a NIST. Es el estándar de facto para caracterización de pluma en investigación y desarrollo de parámetros. | Integración nativa con su propio equipo. Respaldo de marca global y soporte técnico especializado en toda la cadena (equipo, consumible, parámetro). | Cobertura funcional muy amplia: trazabilidad de lote, control de calidad, planificación y ejecución de manufactura en una sola plataforma. |
| **PERFIL DE MARKETING** |                                                                                                                                                                                                                              | | | |
| Mercado objetivo | Empresas de servicio especializado en recubrimiento HVOF y plantas industriales con línea in-house, en Perú y Latinoamérica.                                                                                                 | Talleres de thermal spray, centros de investigación y fabricantes aeroespaciales a nivel global. | Compradores de equipos HVOF a nivel global; industria aeroespacial, energía, automotriz y petróleo y gas. | Manufactura discreta de mediano y gran tamaño a nivel global; automotriz, plásticos, dispositivos médicos. |
| Estrategias de marketing | Venta consultiva directa, apoyada en conocimiento de dominio y casos reales de diagnóstico de fallas. Presencia en ferias del sector minero y proveedores mineros. Landing page orientada a cada segmento.                   | Marketing técnico basado en publicaciones científicas, presencia en conferencias internacionales de thermal spray y red de distribuidores por región. | Marketing de ecosistema: el software se posiciona como complemento del equipo. Fuerte inversión en contenido técnico y capacitación. | Marketing de plataforma empresarial: casos de éxito, webinars, red de partners e integradores. |
| **PERFIL DE PRODUCTO** |                                                                                                                                                                                                                              | | | |
| Productos y servicios | Plataforma web SaaS con Landing Page, Web Application y RESTful API. Ingesta de telemetría, alertas, diagnóstico asistido, certificados de calidad y análisis PCR.                                                           | Sensores de hardware (Accuraspray 4.0, DPV evolution, Shotmeter) con software de visualización asociado. | Equipos HVOF, consumibles, hojas de parámetros y sistemas de control de proceso. Servicios de ingeniería. | Suite MES/ERP modular con trazabilidad, QMS y APQP. Se despliega on-premise o en cloud. |
| Precios y costos | Modelo de suscripción mensual por equipo monitoreado. Sin costo de hardware propietario. Orientado a ser marginal frente al costo de una parada.                                                                             | Inversión de capital elevada por sensor, más mantenimiento y calibración periódica. Barrera de entrada alta para empresas medianas. | Costo elevado, generalmente asociado a la compra o actualización del equipo completo. | Licenciamiento empresarial de costo alto, con proyecto de implementación e integración prolongado. |
| Canales de distribución (Web y/o Móvil) | Web responsive (Landing Page + Web Application), accesible desde escritorio y móvil. Distribución 100 % digital.                                                                                                             | Venta directa y distribuidores. El software opera localmente junto al sensor; sin experiencia web multiusuario. | Venta directa y red global de representantes. Software vinculado al equipo, sin acceso web abierto. | Venta directa y partners de implementación. Interfaz web y cliente de escritorio. |

#### Análisis SWOT

A partir del landscape anterior se identifican las fortalezas, debilidades, oportunidades y amenazas de WebRunners y de cada competidor.

**WebRunners — EdgeWatch**

| Fortalezas | Debilidades |
|---|---|
| - Conocimiento del dominio HVOF y del contexto minero peruano.<br>- Vincula el dato de proceso con la OF/WO, el cliente y el desempeño en campo contra el PCR.<br>- Costo de entrada bajo, sin hardware propietario.<br>- Neutralidad frente al fabricante del equipo. | - Startup sin trayectoria ni referencias comerciales.<br>- Equipo reducido para soporte e implementación.<br>- Depende de que el gateway pueda leer los tags del PLC de cada cliente. |
| **Oportunidades** | **Amenazas** |
| - Crecimiento de las exportaciones mineras y de los proveedores mineros en el Perú.<br>- Exigencia creciente de trazabilidad de los clientes mineros hacia sus proveedores.<br>- Ningún competidor cubre el análisis de desempeño en campo contra el PCR.<br>- Expansión regional hacia Chile y Brasil. | - Sensibilidad de las empresas sobre la confidencialidad de sus parámetros de proceso.<br>- Resistencia cultural al registro digital en planta.<br>- Que los fabricantes de equipos incorporen funciones similares en su software. |

**C1. Tecnar Automation**

| Fortalezas | Debilidades |
|---|---|
| - Precisión metrológica certificada.<br>- Estándar de facto en caracterización de pluma. | - Inversión de capital elevada por sensor.<br>- Sin trazabilidad documental ni experiencia web multiusuario. |
| **Oportunidades** | **Amenazas** |
| - Integración de sus sensores con plataformas de gestión de terceros. | - Soluciones de menor costo que aprovechan la telemetría que el PLC ya genera. |

**C2. Oerlikon Metco**

| Fortalezas | Debilidades |
|---|---|
| - Marca global con soporte en toda la cadena (equipo, consumible y parámetro). <br>- Integración nativa con su propio equipo. | - Software vinculado a su parque de equipos.<br>- Costo elevado y sin acceso web abierto. |
| **Oportunidades** | **Amenazas** |
| - Extender su software a servicios de monitoreo por suscripción. | - Talleres con parque mixto de equipos que prefieren soluciones neutrales. |

**C3. DELMIAWorks**

| Fortalezas | Debilidades |
|---|---|
| - Cobertura funcional amplia: trazabilidad de lote, calidad y ejecución de manufactura.<br>- Respaldo de Dassault Systèmes. | - Desconoce el dominio del thermal spray y sus modos de falla.<br>- Licenciamiento e implementación costosos y prolongados. |
| **Oportunidades** | **Amenazas** |
| - Digitalización de la manufactura en mercados emergentes. | - Soluciones especializadas por dominio que se adoptan en menos tiempo. |

### 2.1.2. Estrategias y tácticas frente a competidores.

A partir del análisis anterior, WebRunners establece cuatro estrategias con sus tácticas asociadas, orientadas a aprovechar las debilidades identificadas en los competidores y a mitigar las amenazas sobre la propia posición.

- **Estrategia 1. Especialización de dominio frente a plataformas genéricas**  
  Frente a la amplitud funcional de DELMIAWorks y otras plataformas MES/QMS, EdgeWatch compite por profundidad y no por cobertura. La ventaja no consiste en tener más módulos, sino en que el sistema entiende qué significa un feedrate en cero o una sobrepresión de tolva.  
  **Tácticas**: incorporar en el producto un catálogo de reglas causa-efecto construido a partir de fallas reales documentadas en operación; emplear en toda la interfaz el ubiquitous language del dominio (OF, WO, PCR, sesión de rociado) en lugar de terminología genérica de manufactura; y sustentar la propuesta comercial mostrando un diagnóstico concreto que una plataforma genérica no podría producir.

- **Estrategia 2. Costo de entrada bajo frente a soluciones intensivas en hardware**  
  Frente a Tecnar y Oerlikon Metco, cuyas soluciones exigen inversión de capital significativa, EdgeWatch compite por accesibilidad, aprovechando la telemetría que el PLC del equipo ya genera.  
  **Tácticas**: adoptar un modelo de suscripción mensual por equipo monitoreado, sin inversión inicial en hardware; ofrecer un periodo de prueba operando sobre datos históricos del propio cliente; e integrarse mediante un gateway con API REST que no requiere modificar el PLC ni el software del fabricante del equipo.

- **Estrategia 3. Neutralidad frente al fabricante del equipo**  
  Frente a Oerlikon Metco, cuyo software está vinculado a su propio parque de equipos, EdgeWatch compite por independencia: los talleres de recubrimiento suelen operar equipos de distintas marcas y generaciones.  
  **Tácticas**: diseñar el contrato de ingesta de telemetría de forma agnóstica al fabricante, con mapeo configurable de tags por equipo; permitir la configuración de rangos nominales por equipo en lugar de asumir un modelo único; y posicionar comercialmente la neutralidad como argumento frente a talleres con parque mixto.

- **Estrategia 4. Cierre del ciclo hacia el desempeño en campo**  
  Ningún competidor identificado conecta el proceso de recubrimiento con lo que ocurre después con la pieza. Esta es la dimensión donde EdgeWatch no tiene competencia directa y donde concentra su diferenciación.  
  **Tácticas**: hacer del análisis PCR el eje del discurso comercial y del Landing Page; construir reportes de tasa de falla por cliente y por modelo de componente que ningún otro actor puede ofrecer; y desarrollar casos documentados en los que la plataforma permita explicar el origen de una falla prematura en campo.

**Mitigación de amenazas identificadas**

Ante la falta de trayectoria de la startup, la táctica consiste en apoyarse en evidencia técnica verificable, casos reales de diagnóstico, en lugar de en referencias comerciales inexistentes. Ante la sensibilidad de las empresas respecto de sus parámetros de proceso, se incorporarán desde el inicio términos y condiciones explícitos sobre titularidad y confidencialidad de los datos, expuestos en el footer del Landing Page y de la aplicación. Ante la resistencia cultural al registro digital, el diseño priorizará una curva de aprendizaje mínima y flujos que reduzcan el número de pasos frente al registro manual actual.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas.

#### Objetivos del diseño

El diseño de las entrevistas persigue dos propósitos simultáneos. El primero es recolectar la información objetiva y subjetiva necesaria para construir arquetipos verosímiles de cada segmento: características demográficas, personalidad, habilidades, marcas e influencias, dispositivos y canales digitales de preferencia, objetivos, frustraciones y trayectoria profesional. El segundo es comprender el estado actual del proceso de recuperación de componentes desde la perspectiva de cada segmento, sin condicionar las respuestas con la solución propuesta, a fin de validar o refutar las hipótesis de mayor riesgo identificadas en el Lean UX Canvas.

#### Buenas prácticas aplicadas

| Práctica | Aplicación en el diseño |
|---|---|
| Formato semiestructurado | Se definió un conjunto fijo de preguntas principales para garantizar comparabilidad entre entrevistados, con preguntas complementarias que permiten profundizar en hallazgos no anticipados. |
| Preguntas abiertas y no inductivas | Ninguna pregunta sugiere la respuesta esperada ni menciona la solución. Los términos "software", "plataforma" y "sistema" se evitan hasta el bloque de cierre. |
| Preguntas sobre episodios reales | Se privilegia la fórmula "cuénteme la última vez que…" sobre preguntas hipotéticas del tipo "¿usaría usted…?", dado que las declaraciones sobre conducta futura tienen bajo valor predictivo. |
| Orden de los bloques | El perfil personal se aborda primero, en tono conversacional, para establecer confianza antes de tratar temas operativos que pueden resultar sensibles (fallas, reclamos de clientes, auditorías). |
| Captura del lenguaje del dominio | El entrevistador anota los términos propios que utiliza el entrevistado (nombres de documentos, códigos, siglas, fallas), los cuales alimentan el Ubiquitous Language de la sección 2.5. |
| Consentimiento informado | Al inicio de cada sesión se informa al entrevistado sobre la grabación en video y su uso académico, y se solicita su consentimiento explícito. |
| Duración | Entre 20 y 25 minutos por entrevista, editadas posteriormente a segmentos de 3 a 5 minutos para el video consolidado de evidencia. |

#### Información a recolectar para la construcción de arquetipos

De acuerdo con lo requerido para la elaboración de User Personas, cada entrevista recolecta la siguiente información, común a ambos segmentos:

| Categoría | Información principal | Información complementaria |
|---|---|---|
| Demográfica | Nombre, edad, género, distrito de residencia | Régimen de trabajo (en el caso de personal de mina), modalidad de traslado |
| Familiar | Estado civil, personas con quienes vive | Familia a su cargo, impacto del horario laboral en la vida personal |
| Profesional | Formación, cargo actual, antigüedad, línea de reporte | Trayectoria hasta el puesto, certificaciones posteriores |
| Personalidad y habilidades | Estilo de trabajo (planificación vs. resolución sobre la marcha, individual vs. en equipo) | Fortalezas y dificultades en el desempeño del rol |
| Tecnología | Dispositivos de trabajo, navegador, lugar de acceso (oficina o planta) | Herramientas de software de uso cotidiano, percepción sobre ellas |
| Canales digitales | Medio de comunicación habitual con el equipo | Medio preferido para asuntos urgentes |
| Marcas e influencias | Fuentes de actualización profesional | Marcas, proveedores o referentes del sector que considera confiables |
| Objetivos y frustraciones | Aspectos más satisfactorios del trabajo | Aspectos más frustrantes del trabajo |

#### Estructura de la entrevista

La guía se organiza en tres bloques. El Bloque A es común a ambos segmentos y recolecta el perfil del entrevistado. El Bloque B contiene las preguntas específicas de cada segmento sobre su proceso actual y sus problemas. El Bloque C cierra la entrevista abriendo la conversación hacia necesidades no cubiertas y toma de decisiones.

**Bloque A — Perfil del entrevistado (ambos segmentos, 5 minutos)**

| # | Dato requerido | Pregunta principal | Pregunta complementaria |
|---|---|---|---|
| A1 | Nombre, edad, género | ¿Podría presentarse? | — |
| A2 | Distrito, traslado | ¿Dónde vive y cómo llega al trabajo? | En el caso de personal de mina: ¿qué régimen tiene? |
| A3 | Estado civil, familia | ¿Con quién vive? | ¿Tiene familia a su cargo? |
| A4 | Formación, background | ¿Qué estudió? | ¿Cómo llegó a su puesto actual? |
| A5 | Ocupación, cargo | ¿Cuál es su cargo? | ¿Hace cuánto lo ocupa? ¿A quién reporta? |
| A6 | Personalidad | ¿Es más de planificar o de resolver sobre la marcha? | ¿Trabaja mejor solo o en equipo? |
| A7 | Habilidades | ¿Qué es lo que mejor sabe hacer en su trabajo? | ¿Qué le cuesta más? |
| A8 | Dispositivos, browser | ¿Desde qué dispositivo trabaja? | ¿Qué navegador usa? ¿Desde oficina o planta? |
| A9 | Canales digitales | ¿Por qué medio se comunica con su equipo? | ¿Y en urgencias? |
| A10 | Marcas e influencias | ¿Cómo se mantiene actualizado? | ¿Qué marcas o referentes del sector respeta? |
| A11 | Objetivos, frustraciones | ¿Qué le gusta más de su trabajo? | ¿Qué le frustra? |

**Bloque B1 — Segmento Recuperation Supplier (15 minutos)**

Perfiles entrevistados: operador HVOF, supervisor de operación, supervisor de mantenimiento de máquina, ingeniero de investigación y calidad.

| # | Pregunta principal | Preguntas complementarias | Propósito |
|---|---|---|---|
| B1.1 | Cuénteme qué pasa desde que llega una pieza del cliente hasta que sale recuperada. | ¿Cómo la identifican en el taller? ¿Qué documento la acompaña? | Comprender el journey actual (As-Is) y el sistema de identificación de piezas |
| B1.2 | Durante una corrida de rociado, ¿qué información queda guardada y dónde? | ¿Quién la revisa después? ¿Alguna vez buscó una corrida antigua? | Validar el assumption sobre pérdida de trazabilidad del proceso |
| B1.3 | ¿Qué le pide el cliente cuando le entregan el trabajo? | ¿Certificado, informe? ¿Le han hecho auditoría? | Validar H-07: aceptación de evidencia documentada por el cliente |
| B1.4 | Cuénteme la última vez que un cliente cuestionó la calidad de algo entregado. | ¿Qué tuvo que reunir? ¿Cuánto demoró? ¿Tuvo consecuencias? | Cuantificar el impacto de la falta de evidencia |
| B1.5 | ¿Existe un compromiso sobre cuánto debe durar la pieza recuperada? | ¿Cómo lo llaman? ¿Quién lo define? | Confirmar el término PCR en el lenguaje del entrevistado |
| B1.6 | Cuénteme la última vez que la máquina se detuvo sin esperarlo. | ¿Cómo hallaron la causa? ¿Qué parte falló? ¿Cuánto demoró? | Validar H-05: tiempo de diagnóstico y atribución a parte de máquina |
| B1.7 | ¿Hay fallas que se repiten? | ¿Cómo lo saben? ¿Está anotado en algún lado? | Validar H-06: detección de patrones recurrentes |
| B1.8 | Cuando una pieza suya falla en el cliente, ¿cómo se enteran? | ¿Pueden saber si fue el recubrimiento? ¿Qué les faltaría? | Validar H-08: análisis retrospectivo contra PCR |

**Bloque B2 — Segmento Asset Owner (15 minutos)**

Perfiles entrevistados: ingeniero de confiabilidad, planner de mantenimiento, supervisor de mantenimiento, analista de contratos y compras.

| # | Pregunta principal | Preguntas complementarias | Propósito |
|---|---|---|---|
| B2.1 | Cuénteme cómo funciona la recuperación de componentes en su operación. | ¿Qué piezas? ¿Con cuántos proveedores trabajan? | Comprender el contexto y confirmar el escenario multi-proveedor |
| B2.2 | ¿Manejan una expectativa de cuánto debe durar un componente recuperado? | ¿Cómo lo llaman? ¿Cómo le hacen seguimiento? | Confirmar el término PCR y su seguimiento actual |
| B2.3 | Cuénteme la última vez que un componente recuperado falló antes de lo previsto. | ¿Qué pasó en la operación? ¿Cuánto costó? ¿Supieron por qué? | Cuantificar el impacto de la falla prematura; validar H-08 |
| B2.4 | ¿Qué le entrega el proveedor junto con la pieza? | ¿Quién lo revisa? ¿Dónde se guarda? ¿Le sirvió alguna vez después? | Validar H-07 desde el lado del cliente |
| B2.5 | ¿Cómo evalúan a un proveedor de recuperación? | ¿Con qué datos? ¿Han cambiado de proveedor? ¿Por qué? | Validar H-09: evaluación de proveedores con datos |
| B2.6 | ¿Dónde registran la información de los componentes recuperados? | ¿SAP, CMMS, Excel? ¿Está todo en un solo lugar? | Identificar sistemas actuales y competencia indirecta |
| B2.7 | Si quisiera comparar qué proveedor entrega piezas que duran más, ¿cómo lo haría hoy? | ¿Lo ha intentado? ¿Cuánto le tomó? | Sustentar el valor de la vista consolidada (plan Asset Owner) |
| B2.8 | ¿Auditan a sus proveedores? | ¿Qué revisan? ¿Qué les piden que demuestren? | Identificar los requisitos de evidencia que se trasladan al proveedor |

**Bloque C — Cierre (ambos segmentos, 3 minutos)**

| # | Pregunta principal | Pregunta complementaria | Propósito |
|---|---|---|---|
| C1 | De todo esto, ¿qué es lo que más tiempo o dolor de cabeza le genera? | ¿Por qué eso? | Priorizar pain points para el Empathy Map |
| C2 | ¿Qué información le gustaría tener y hoy no tiene? | ¿Qué haría con ella? | Identificar necesidades no anticipadas |
| C3 | ¿Quién decidiría en su empresa adoptar una nueva herramienta? | ¿Qué tendría que demostrarle? | Identificar al decisor de compra para cada segmento |
| C4 | ¿Algo que no le pregunté y debería saber? | — | Cierre abierto |

### 2.2.2. Registro de entrevistas.

**Segmento Recuperation Supplier**

Entrevistado #1

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Aaron Ramirez |
| **Edad** | 30 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/aaronRamirez.png)  |
| **Link de la entrevista** | [[Enlace entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 00:00 - 7:58 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Aaron Ramirez es especialista de Gestión y Desarrollo, con experiencia en la coordinación y seguimiento de iniciativas enfocadas en optimizar procesos y fortalecer el desempeño de los equipos. Actualmente trabaja en Lima y tiene aproximadamente dos años de experiencia en su posición. Entre sus principales responsabilidades se encuentran gestionar información de distintas áreas, realizar seguimiento a actividades y proyectos, coordinar con equipos multidisciplinarios y detectar oportunidades de mejora dentro de la organización.<br><br>Para desarrollar sus actividades utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp, principalmente para organizar información, hacer seguimiento de tareas y mantener una comunicación constante con diferentes equipos y áreas.<br><br>Durante la entrevista, comentó que uno de los principales retos en su trabajo es encontrar información que se encuentra distribuida entre distintos sistemas, documentos y canales de comunicación. Esta dispersión dificulta reunir antecedentes, hacer seguimiento de manera oportuna y obtener una visión integral de los procesos al momento de tomar decisiones. También indicó que parte de la información necesaria para sus funciones está almacenada en sistemas corporativos, correos electrónicos, carpetas compartidas y registros históricos, lo que implica invertir tiempo adicional en buscar y revisar. |
| **Frustraciones identificadas** | - Información distribuida entre diferentes sistemas, archivos y canales de comunicación.<br>- Dificultad para consolidar información de distintas áreas de manera rápida.<br>- Tiempo elevado buscando antecedentes y registros históricos.<br>- Procesos manuales para recopilar, validar y comparar información.<br>- Elaboración de reportes requiere consultar múltiples fuentes y documentos.<br>- Falta de una vista centralizada que facilite el seguimiento de iniciativas y resultados. |
| **Objetivos identificados** | - Centralizar y organizar la información relevante para la gestión.<br>- Acceder rápidamente a antecedentes y registros históricos.<br>- Facilitar el seguimiento de iniciativas, actividades y resultados.<br>- Mejorar la coordinación y comunicación entre diferentes áreas.<br>- Agilizar el análisis de información para apoyar la toma de decisiones.<br>- Reducir el tiempo destinado a buscar, consolidar y validar información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |

Entrevistado #2

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Christian Rimac |
| **Edad** | 30 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/ChristianRimac.png)  |
| **Link de la entrevista** | [[Enlace entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 7:58 - 20:44 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Christian Rimac es especialista de Gestión y Desarrollo, con experiencia en la coordinación y seguimiento de iniciativas enfocadas en optimizar procesos y mejorar el desempeño de los equipos. Actualmente trabaja en Lima y cuenta con aproximadamente dos años de experiencia en su posición. Entre sus principales funciones se encuentran gestionar información de diferentes áreas, realizar seguimiento a actividades y proyectos, coordinar con equipos multidisciplinarios y apoyar en la identificación de oportunidades de mejora.<br><br>En sus actividades utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp para organizar información, monitorear avances y mantener una comunicación fluida con las distintas áreas de la organización.<br><br>Durante la entrevista, comentó que uno de los principales retos que encuentra en su trabajo es la información distribuida en distintas plataformas, documentos y medios de comunicación. Esta situación hace más complejo consolidar antecedentes, realizar seguimientos oportunos y obtener una visión integral de los procesos para responder rápidamente ante diferentes situaciones. Asimismo, señaló que parte de la información que necesita se encuentra repartida entre sistemas corporativos, correos electrónicos, carpetas compartidas y registros históricos, generando tiempo adicional para localizar, revisar y ordenar los datos.<br><br>Christian manifestó interés en disponer de una solución centralizada que facilite la consulta y organización de información relevante, integrando antecedentes, registros y documentación provenientes de diversas fuentes. Una herramienta de este tipo le permitiría reducir el tiempo empleado en la búsqueda de información, facilitar el seguimiento de iniciativas y contar con una visión más completa para apoyar la gestión y el desarrollo de los equipos y procesos. |
| **Objetivos identificados** | - Centralizar y organizar la información relevante para la gestión.<br>- Acceder rápidamente a antecedentes y registros históricos.<br>- Facilitar el seguimiento de iniciativas, actividades y resultados.<br>- Mejorar la coordinación y comunicación entre diferentes áreas.<br>- Agilizar el análisis de información para apoyar la toma de decisiones.<br>- Reducir el tiempo destinado a buscar, consolidar y validar información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |

Entrevistado #3

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Carlos Velasquez |
| **Edad** | 43 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/CarlosVelasquez.png)  |
| **Link de la entrevista** | [[Enlace entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 20:44 - 37:14 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Carlos Velasquez es especialista de Gestión y Desarrollo, con experiencia en la coordinación y seguimiento de iniciativas enfocadas en optimizar procesos y fortalecer el desempeño de los equipos. Actualmente trabaja en Lima y cuenta con aproximadamente dos años de experiencia en su posición. Entre sus principales responsabilidades se encuentran gestionar información de diferentes áreas, hacer seguimiento a actividades y proyectos, coordinar con equipos multidisciplinarios y participar en la identificación de oportunidades de mejora.<br><br>En su día a día utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp para organizar información, monitorear avances y mantener una comunicación constante con las distintas áreas y equipos de la organización.<br><br>Durante la entrevista, señaló que uno de los principales desafíos que encuentra en su trabajo es la información dispersa entre diversas plataformas, documentos y canales de comunicación. Esta situación dificulta reunir antecedentes de manera rápida, realizar un seguimiento adecuado y obtener una visión general de los procesos cuando se requiere tomar decisiones con agilidad. También mencionó que información importante para sus actividades se encuentra distribuida entre sistemas corporativos, correos electrónicos, carpetas compartidas y registros históricos, lo que demanda tiempo adicional para encontrar, revisar y consolidar los datos.<br><br>Carlos manifestó interés en disponer de una solución centralizada que permita acceder y consultar de manera más eficiente la información relevante, integrando antecedentes, registros y documentación provenientes de diferentes fuentes. Una herramienta de este tipo podría ayudarle a disminuir el tiempo invertido en la búsqueda de información, mejorar el seguimiento de iniciativas y disponer de una visión más completa para contribuir a la gestión y desarrollo de los equipos y procesos. |
| **Frustraciones identificadas** | - Información distribuida entre diferentes sistemas, archivos y canales de comunicación.<br>- Dificultad para consolidar información de distintas áreas de manera rápida.<br>- Tiempo elevado buscando antecedentes y registros históricos.<br>- Procesos manuales para recopilar, validar y comparar información.<br>- Elaboración de reportes requiere consultar múltiples fuentes y documentos.<br>- Falta de una vista centralizada que facilite el seguimiento de iniciativas y resultados. |
| **Objetivos identificados** | - Centralizar y organizar la información relevante para la gestión.<br>- Acceder rápidamente a antecedentes y registros históricos.<br>- Facilitar el seguimiento de iniciativas, actividades y resultados.<br>- Mejorar la coordinación y comunicación entre diferentes áreas.<br>- Agilizar el análisis de información para apoyar la toma de decisiones.<br>- Reducir el tiempo destinado a buscar, consolidar y validar información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |

Entrevistado #4

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | David Morales |
| **Edad** | 24 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/Captura%20de%20pantalla%202026-09-18%20033539.png)  |
| **Link de la entrevista** | [[Enlace a entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20221b734_upc_edu_pe/IQCApSWsPon_RLsgnBkGd3c3AVApScEenb4n1Ws12sFWqSw?e=SgQJDg&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 00:00 - 11:46 |

| Campo | Información |
|-------|--------------|
| **Resumen** | David Morales es supervisor de mantenimiento y cuenta con formación en Ingeniería Industrial. Actualmente trabaja en Lima y tiene aproximadamente dos años desempeñándose en su cargo. Sus principales responsabilidades consisten en coordinar equipos de trabajo, priorizar actividades de mantenimiento y asegurar la continuidad operativa de los equipos. Utiliza herramientas como SAP, Excel, Teams, correo corporativo y WhatsApp para gestionar información y comunicarse con distintas áreas. Durante la entrevista señaló que uno de los mayores problemas en su trabajo es la dispersión de la información en múltiples sistemas y documentos, lo que dificulta la toma rápida de decisiones y el análisis de fallas. También indicó que la recuperación de componentes involucra distintos proveedores, registros históricos y documentación técnica que muchas veces se encuentra distribuida entre SAP, correos electrónicos y carpetas compartidas. Esta situación genera retrasos al momento de investigar fallas, comparar proveedores o elaborar reportes. David manifestó que le gustaría contar con una solución centralizada que le permita acceder de forma rápida al historial de componentes, proveedores, reparaciones y resultados de mantenimiento para mejorar la eficiencia de su trabajo y reducir el tiempo invertido en la búsqueda de información. |
| **Frustraciones identificadas** | - Información dispersa en múltiples sistemas.<br>- Dificultad para tomar decisiones rápidas ante imprevistos.<br>- Tiempo excesivo buscando registros históricos.<br>- Procesos manuales para comparar desempeño de proveedores.<br>- Elaboración de informes requiere recopilar información de diversas fuentes. |
| **Objetivos identificados** | - Mejorar la organización de la información de mantenimiento.<br>- Acceder rápidamente al historial de componentes recuperados.<br>- Facilitar el seguimiento de proveedores y reparaciones.<br>- Optimizar la toma de decisiones en situaciones críticas.<br>- Reducir tiempos de búsqueda y análisis de información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |

**Segmento Asset Owner**

Entrevistado #5

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Belisa Romero |
| **Edad** | 63 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/belisaRomero.png)  |
| **Link de la entrevista** | [[Enlace a entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 37:14 - 54:18 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Belisa Romero es supervisora de mantenimiento y cuenta con formación en Ingeniería Industrial. Actualmente trabaja en Lima y tiene aproximadamente dos años de experiencia desempeñándose en su cargo. Entre sus principales responsabilidades se encuentran coordinar equipos de trabajo, organizar y priorizar actividades de mantenimiento y asegurar la continuidad operativa de los equipos.<br><br>Para desarrollar sus funciones utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp, principalmente para gestionar información, realizar seguimiento a las actividades y mantener comunicación con las diferentes áreas involucradas.<br><br>Durante la entrevista, comentó que uno de los principales inconvenientes que enfrenta es la información distribuida entre diferentes sistemas y documentos, lo que puede dificultar la toma de decisiones oportunas y el análisis de las fallas. Asimismo, señaló que los procesos relacionados con la recuperación de componentes requieren consultar información de distintos proveedores, registros históricos y documentación técnica, la cual suele encontrarse repartida entre SAP, correos electrónicos y carpetas compartidas.<br><br>Esta dispersión de información genera demoras al momento de investigar el origen de una falla, revisar antecedentes de componentes, comparar alternativas de proveedores o preparar reportes. Belisa expresó interés en contar con una solución centralizada que le permita consultar rápidamente el historial de componentes, proveedores, reparaciones y resultados de mantenimiento, con el objetivo de agilizar sus actividades y disminuir el tiempo dedicado a localizar y consolidar información. |
| **Frustraciones identificadas** | - Información dispersa en múltiples sistemas.<br>- Dificultad para tomar decisiones rápidas ante imprevistos.<br>- Tiempo excesivo buscando registros históricos.<br>- Procesos manuales para comparar desempeño de proveedores.<br>- Elaboración de informes requiere recopilar información de diversas fuentes. |
| **Objetivos identificados** | - Mejorar la organización de la información de mantenimiento.<br>- Acceder rápidamente al historial de componentes recuperados.<br>- Facilitar el seguimiento de proveedores y reparaciones.<br>- Optimizar la toma de decisiones en situaciones críticas.<br>- Reducir tiempos de búsqueda y análisis de información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |


Entrevistado #6

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Leonardo Palomino |
| **Edad** | 25 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/Leo.png)  |
| **Link de la entrevista** | [[Enlace a entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 54:18 - 57:06 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Leonardo Palomino es supervisor de mantenimiento y cuenta con formación en Ingeniería Industrial. Actualmente trabaja en Lima y tiene aproximadamente dos años de experiencia en su cargo. Sus principales responsabilidades incluyen coordinar equipos de trabajo, organizar y priorizar las actividades de mantenimiento y velar por la continuidad operativa de los equipos.<br><br>En sus labores utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp para gestionar información, hacer seguimiento a las tareas y comunicarse con las distintas áreas involucradas en las operaciones.<br><br>Durante la entrevista, indicó que uno de los principales retos que enfrenta es la información dispersa entre diversos sistemas, documentos y canales. |
| **Frustraciones identificadas** | - Información dispersa en múltiples sistemas.<br>- Dificultad para tomar decisiones rápidas ante imprevistos.<br>- Tiempo excesivo buscando registros históricos.<br>- Procesos manuales para comparar desempeño de proveedores.<br>- Elaboración de informes requiere recopilar información de diversas fuentes. |
| **Objetivos identificados** | - Mejorar la organización de la información de mantenimiento.<br>- Acceder rápidamente al historial de componentes recuperados.<br>- Facilitar el seguimiento de proveedores y reparaciones.<br>- Optimizar la toma de decisiones en situaciones críticas.<br>- Reducir tiempos de búsqueda y análisis de información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |


Entrevistado #7

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | Felix Zagarra |
| **Edad** | 30 años |
| **Screenshot de la entrevista** | ![image alt](assets/img/chapter-i/intervieews/felixZagarra.png)  |
| **Link de la entrevista** | [[Enlace a entrevista]](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202410376_upc_edu_pe/IQBs-1FmG7h4TKP8ZA-_jbPCAc8dBNia7aRvxhqm3WRkjfE?e=PJEVaj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **Tiempo de inicio y duración** | 57:06 - 68:52 |

| Campo | Información |
|-------|--------------|
| **Resumen** | Feliz Zegarra es supervisor de mantenimiento y cuenta con formación en Ingeniería Industrial. Actualmente trabaja en Lima y tiene aproximadamente dos años de experiencia en el cargo. Entre sus principales responsabilidades se encuentran coordinar equipos de trabajo, definir prioridades dentro de las actividades de mantenimiento y asegurar que los equipos mantengan su continuidad operativa.<br><br>Para realizar sus funciones utiliza herramientas como SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp, que le permiten gestionar información, dar seguimiento a las actividades y mantener comunicación con las diferentes áreas involucradas.<br><br>Durante la entrevista, señaló que uno de los principales inconvenientes en su trabajo es la información distribuida en distintos sistemas y documentos. Esta situación dificulta acceder rápidamente a los antecedentes necesarios, tomar decisiones oportunas y realizar un análisis adecuado de las fallas. Asimismo, mencionó que la recuperación de componentes requiere consultar información de diversos proveedores, registros históricos y documentación técnica, la cual suele encontrarse repartida entre SAP, correos electrónicos y carpetas compartidas.<br><br>Esta dispersión de información puede generar retrasos al investigar fallas, revisar el historial de componentes, comparar proveedores o preparar reportes. Feliz manifestó interés en contar con una solución centralizada que le permita acceder de manera rápida al historial de componentes, proveedores, reparaciones y resultados de mantenimiento. Una herramienta de este tipo le ayudaría a agilizar sus actividades, facilitar el análisis de información y reducir el tiempo empleado en la búsqueda y consolidación de datos. |
| **Frustraciones identificadas** | - Información dispersa en múltiples sistemas.<br>- Dificultad para tomar decisiones rápidas ante imprevistos.<br>- Tiempo excesivo buscando registros históricos.<br>- Procesos manuales para comparar desempeño de proveedores.<br>- Elaboración de informes requiere recopilar información de diversas fuentes. |
| **Objetivos identificados** | - Mejorar la organización de la información de mantenimiento.<br>- Acceder rápidamente al historial de componentes recuperados.<br>- Facilitar el seguimiento de proveedores y reparaciones.<br>- Optimizar la toma de decisiones en situaciones críticas.<br>- Reducir tiempos de búsqueda y análisis de información. |
| **Herramientas utilizadas** | Laptop, teléfono móvil, Google Chrome, SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. |

### 2.2.3. Análisis de entrevistas

El análisis se realizó sobre las siete entrevistas registradas en la sección 2.2.2: cuatro del segmento Recuperation Supplier (entrevistados #1 a #4) y tres del segmento Asset Owner (entrevistados #5 a #7). Los porcentajes se calculan sobre el total de entrevistados de cada segmento.

**Segmento Recuperation Supplier (4 entrevistados)**

| Característica | Resultado | Fuente |
|---|---|---|
| Edad | Rango de 24 a 43 años; promedio de 32 años. El 75 % tiene entre 24 y 30 años. | Entrevistados #1 a #4 |
| Género | 100 % masculino. | Entrevistados #1 a #4 |
| Ubicación de trabajo | 100 % trabaja en Lima. | Resúmenes de entrevista |
| Ocupación | 75 % se desempeña como especialista de Gestión y Desarrollo y 25 % como supervisor de mantenimiento. | Resúmenes de entrevista |
| Antigüedad en el puesto | 100 % tiene alrededor de dos años en su posición actual. | Resúmenes de entrevista |
| Dispositivos y navegador | 100 % trabaja con laptop y teléfono móvil, y usa Google Chrome. | Herramientas utilizadas |
| Herramientas y canales digitales | 100 % usa SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. | Herramientas utilizadas |
| Principal frustración | 100 % menciona la información dispersa entre sistemas, archivos y canales; 100 % de las frustraciones registradas incluyen el tiempo dedicado a buscar registros históricos y los procesos manuales para consolidar información. | Resúmenes y frustraciones |
| Principal objetivo | 100 % busca centralizar la información y acceder rápidamente a antecedentes y registros históricos. | Objetivos identificados |

**Segmento Asset Owner (3 entrevistados)**

| Característica | Resultado | Fuente |
|---|---|---|
| Edad | Rango de 25 a 63 años; promedio de 39 años. El 67 % tiene entre 25 y 30 años. | Entrevistados #5 a #7 |
| Género | 67 % masculino y 33 % femenino. | Entrevistados #5 a #7 |
| Ubicación de trabajo | 100 % trabaja en Lima. | Resúmenes de entrevista |
| Ocupación y formación | 100 % es supervisor de mantenimiento con formación en Ingeniería Industrial. | Resúmenes de entrevista |
| Antigüedad en el puesto | 100 % tiene alrededor de dos años en su cargo. | Resúmenes de entrevista |
| Dispositivos y navegador | 100 % trabaja con laptop y teléfono móvil, y usa Google Chrome. | Herramientas utilizadas |
| Herramientas y canales digitales | 100 % usa SAP, Excel, Microsoft Teams, correo corporativo y WhatsApp. | Herramientas utilizadas |
| Principal frustración | 100 % menciona la información dispersa en múltiples sistemas, la dificultad para tomar decisiones rápidas ante imprevistos y los procesos manuales para comparar el desempeño de proveedores. | Frustraciones identificadas |
| Principal objetivo | 100 % busca acceder rápidamente al historial de componentes recuperados y facilitar el seguimiento de proveedores y reparaciones. | Objetivos identificados |

**Hallazgos comunes.** En ambos segmentos la totalidad de entrevistados señala que la información necesaria para analizar fallas y sustentar decisiones está repartida entre SAP, correos, carpetas compartidas y registros históricos, lo que confirma el assumption central de pérdida de trazabilidad (1.2.2.2). También en ambos segmentos el 100 % trabaja desde laptop con Google Chrome y se comunica por Microsoft Teams y WhatsApp, lo que respalda una Web Application responsive con alertas consultables desde el móvil. La diferencia principal está en el foco: el segmento Recuperation Supplier necesita consolidar información para sustentar su trabajo, mientras que el segmento Asset Owner necesita comparar el desempeño de sus proveedores y de los componentes recuperados. Estas características son la base de los User Personas de la sección 2.3.1.

## 2.3. Needfinding

### 2.3.1. User Personas

#### Ficha de User Persona 1 — Segmento 1: Empresas de servicio especializado en recubrimiento HVOF

<img src="./assets/img/chapter-ii/neefinding/User_Persona-Rosa_Miranda_Alegria.png" alt="Rosa Miranda Alegria" width="80%">

---

#### Ficha de User Persona 2 — Segmento 2: Plantas industriales con línea de recubrimiento in-house

<img src="./assets/img/chapter-ii/neefinding/User_Persona-Jorge_Salinas_Paredes.png" alt="Jorge Salinas Paredes" width="80%">

### 2.3.2. User Task Matrix

| Tarea | Rosa — Frecuencia | Rosa — Importancia | Jorge — Frecuencia | Jorge — Importancia |
|---|---|---|---|---|
| Ejecutar y supervisar una sesión de recubrimiento en la cabina | Baja | Media | Baja | Media |
| Verificar que los parámetros de proceso se mantengan dentro de especificación | Alta | Alta | Media | Alta |
| Registrar a qué pieza, cliente y orden corresponde cada sesión ejecutada | Alta | Alta | Baja | Media |
| Sustentar ante el cliente que un lote fue recubierto dentro de tolerancias | Alta | Alta | N/A | N/A |
| Determinar la causa de una parada o falla del equipo | Baja | Media | Alta | Alta |
| Decidir qué componente de la máquina requiere mantenimiento o repuesto | Baja | Media | Alta | Alta |
| Anticipar fallas recurrentes del equipo | Media | Media | Alta | Alta |
| Verificar el desempeño de una pieza recubierta cuando retorna de campo | Alta | Alta | Media | Media |
| Reportar métricas de calidad o de disponibilidad a la gerencia | Media | Alta | Media | Alta |
| Transferir el conocimiento del proceso entre operadores y técnicos | Media | Media | Media | Alta |

**Tareas con mayor frecuencia e importancia.** Para Rosa, las tareas de mayor peso son sustentar ante el cliente que un lote fue recubierto dentro de tolerancias y registrar la correspondencia entre sesión, pieza, cliente y orden: ambas son diarias y determinan directamente la continuidad del contrato con el cliente minero. Para Jorge, las tareas de mayor peso son determinar la causa de una parada y decidir qué componente atender, dado que de ellas depende la disponibilidad del equipo y el cumplimiento de la ventana de mantenimiento.

**Coincidencias.** Ambos roles comparten como tarea de alta importancia verificar que los parámetros de proceso se mantengan dentro de especificación y reportar métricas a la gerencia, lo que confirma que la trazabilidad del proceso es una necesidad transversal a los dos segmentos, aunque motivada por razones distintas (evidencia comercial en un caso, disponibilidad operativa en el otro).

**Diferencias.** Rosa realiza con alta frecuencia tareas orientadas a documentar y sustentar el proceso ante un tercero externo (el cliente minero), mientras que Jorge realiza con alta frecuencia tareas orientadas a diagnosticar y decidir sobre el propio equipo, sin que un cliente externo participe en esa decisión. Esta diferencia es consistente con la distinción establecida en la sección 1.3 entre el recubrimiento como negocio principal (Segmento 1) y como proceso de soporte al mantenimiento (Segmento 2).

### 2.3.3. User Journey Mapping

Se elaboró un User Journey Map As-Is por cada User Persona, que representa la situación actual sin la solución. El journey de Rosa Miranda recorre desde que el cliente minero solicita evidencia de que un lote fue recubierto dentro de tolerancias hasta que ella entrega el reporte reconstruido manualmente. El journey de Jorge Salinas recorre desde que el operador reporta una parada no programada del equipo HVOF hasta que la falla se resuelve y la solución se documenta de manera informal. En ambos casos se identifican las acciones, pensamientos, emociones y puntos de dolor de cada fase.

#### Journey Map 1 — Rosa Miranda: sustentar ante el cliente minero que un lote fue recubierto dentro de tolerancias

| Fase | Acciones | Pensamientos | Emociones | Puntos de dolor |
|---|---|---|---|---|
| Solicitud del cliente | Recibe el pedido de sustento y ubica la OF/WO | "Espero que esta vez el registro esté completo" | Neutral, con algo de incertidumbre | No sabe de antemano si el dato existe o está completo |
| Búsqueda de evidencia | Revisa archivos del PLC y bitácoras en papel, consulta al supervisor | "¿Dónde quedó el registro de esa fecha exacta?" | Tensión creciente | Información dispersa entre PLC, papel y memoria del personal |
| Reconstrucción manual | Arma el reporte cruzando fuentes manualmente | "Esto me toma horas que no tengo" | Frustración | Alto esfuerzo manual y riesgo de error humano al cruzar datos |
| Entrega | Envía el reporte, a veces fuera de plazo | "Espero que esto no afecte la renovación del contrato" | Ansiedad | Retraso percibido por el cliente como falta de control de proceso |

#### Journey Map 2 — Jorge Salinas: diagnosticar una parada no programada del equipo HVOF 

| Fase | Acciones | Pensamientos | Emociones | Puntos de dolor |
|---|---|---|---|---|
| Detección | El operador reporta la parada; Jorge revisa el código de falla | "¿Es la misma falla del mes pasado?" | Alerta, preocupación | El código de falla del PLC no indica el componente responsable |
| Diagnóstico | Revisa bitácora en papel, llama al técnico senior, escala al fabricante | "Ojalá el técnico que sabe de esto esté disponible" | Impaciencia | El diagnóstico depende del conocimiento tácito de pocas personas |
| Intervención | Interviene el componente señalado y verifica la operación | "Vamos a ver si esto realmente era el problema" | Incertidumbre | Sin correlación automática, la intervención es prueba y error |
| Registro y aprendizaje | Documenta la solución de forma informal | "Espero acordarme la próxima vez que pase esto" | Resignación | El aprendizaje no queda registrado ni es consultable por otros |

### 2.3.4. Empathy Mapping

#### Empathy Map — Rosa Miranda (Segmento 1)

<img src="./assets/img/chapter-ii/neefinding/Empathy_Map-Rosa_Miranda_Alegria.png" alt="Rosa Miranda Alegria" width="80%">

#### Empathy Map — Jorge Salinas (Segmento 2)

<img src="./assets/img/chapter-ii/neefinding/Empathy_Map-Jorge_Salinas_Paredes.png" alt="Jorge Salinas Paredes" width="80%">

## 2.4. Big Picture Event Storming

En esta sección se introduce y resume el proceso realizado por nuestro equipo, presentando las evidencias y explicaciones de las etapas del Big Picture Event Storming. En una sesión colaborativa, nuestro equipo se enfocó en entender el dominio del negocio en general, plasmando los eventos significativos y sus relaciones. Es una primera aproximación visual de alto nivel que explora el landscape del negocio, identificando procesos clave, exponiendo potenciales problemas u oportunidades del procesos de recuperación de componentes mediante recubrimiento HVOF, desde la recepción de la pieza del cliente hasta la evaluación de su desempeño en campo. La sesión siguió la guía paso a paso del Event Storming Journal (Bourgau, 2022) y fue documentada con diagramas Mermaid, alternativa permitida por el enunciado del proyecto para Diagram-as-Code. Se conservó la convención de colores del método: naranja para Domain Events, amarillo para Actors, azul para External Systems y rosado para Problems (hotspots).

La siguiente imagen consolida el tablero resultante de la sesión: la línea de tiempo de Domain Events agrupada por fases (0. Configuración → 5. Reportes) con el carril concurrente de desviaciones y fallas, y, debajo, los actores y sistemas externos que participan en cada fase. Los pasos siguientes describen cómo se construyó.

<img src="assets/img/chapter-ii/event-storming/big-picture-timeline.png" alt="Big Picture Event Storming de EdgeWatch: línea de tiempo de Domain Events" width="100%">

<img src="assets/img/chapter-ii/event-storming/big-picture-actors-systems.png" alt="Big Picture Event Storming de EdgeWatch: actores y sistemas externos" width="100%">

### Paso 1. Preparación del tablero

Dado que la sesión se realizó de forma remota, la "sala" fue un tablero compartido. El equipo preparó con anticipación:

- El espacio de diseño dividido en tres zonas, siguiendo la guía: *Open* (generación libre), *Explore* (ordenamiento y enriquecimiento) y *Close* (resultados).
- La agenda visual con los nueve pasos de la guía.
- La leyenda de colores.
- Un Domain Event inicial preparado por la facilitadora (*SpraySessionStarted*), siguiendo el truco de Alberto Brandolini de "encender" la sesión con un evento ya colocado en el centro del tablero.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef externo fill:#64B5F6,stroke:#1565C0,color:#000
    classDef problema fill:#F48FB1,stroke:#AD1457,color:#000
    classDef zona fill:#FAFAFA,stroke:#BDBDBD,color:#616161

    subgraph L["Leyenda de la sesión"]
        direction LR
        E["Domain Event<br/>(algo que ya ocurrió, en pasado)"]:::evento
        A["Actor<br/>(persona con un rol)"]:::actor
        X["External System<br/>(sistema fuera de nuestro control)"]:::externo
        P["Problem / Hotspot<br/>(duda, conflicto o riesgo)"]:::problema
    end

    subgraph T["Tablero"]
        direction LR
        O["OPEN<br/>Generación de eventos"]:::zona
        EX["EXPLORE<br/>Ordenar · Actores · Externos · Storytelling"]:::zona
        C["CLOSE<br/>Definiciones · Problemas · Siguientes pasos"]:::zona
        S0["SpraySessionStarted"]:::evento
        O --> EX --> C
        S0 -.- EX
    end
```

### Paso 2. Energizante

La sesión inició con una dinámica breve de cinco minutos en la que cada integrante describió, en una frase y sin usar términos técnicos, qué pasa con una pieza minera desde que se desgasta hasta que vuelve a operar. El ejercicio sirvió para nivelar el vocabulario entre los integrantes con experiencia en planta y los que no la tenían, y para dejar claro desde el inicio que el tablero se llenaría con hechos del negocio y no con funciones de software.

### Paso 3. Briefing y agenda

La facilitadora (Carolina) presentó el objetivo, el alcance y los casos de uso de la sesión:

| Elemento | Definición acordada |
|---|---|
| Objetivo | Entender de extremo a extremo cómo un componente pasa por el proceso de recuperación HVOF y cómo se conoce su resultado en campo |
| Alcance | Desde la recepción del componente del cliente hasta el registro de su retorno de campo y la evaluación contra el PCR. Incluye la operación de la celda HVOF y el diagnóstico de sus fallas. Excluye la gestión de mantenimiento correctivo/preventivo de la celda |
| Casos de uso guía | (1) Recuperar un front rod de un cliente minero y entregarlo con evidencia de calidad. (2) Diagnosticar por qué la celda se detuvo durante una corrida. (3) Determinar si una pieza que falló en mina antes de su PCR fue mal recubierta |
| Convenciones | Eventos en inglés, en pasado, en PascalCase. Un evento por post-it. Se permite duplicar; se depura al ordenar |

### Paso 4. Generación de Domain Events

Durante veinticinco minutos cada integrante colocó, de forma individual y sin discutir, todos los eventos que recordaba del dominio. La tasa de generación decayó hacia el minuto veinte, señal de pasar al siguiente paso. Se obtuvieron sesenta y ocho post-its, incluidos duplicados y eventos que después se reformularon. El tablero, tal como quedó antes de ordenar:

```mermaid
flowchart TB
    classDef evento fill:#FFA726,stroke:#E65100,color:#000

    subgraph W["Tablero — zona OPEN (sin orden)"]
        direction TB
        subgraph R1[" "]
            direction LR
            a1["ComponentReceived"]:::evento
            a2["QualityCertificateIssued"]:::evento
            a3["FeederZeroFeedrateAborted"]:::evento
            a4["SpraySessionStarted"]:::evento
            a5["ComponentReturnedFromField"]:::evento
            a6["RoleAssigned"]:::evento
            a7["PlcTagFileImported"]:::evento
            a8["AlertAcknowledged"]:::evento
        end
        subgraph R2[" "]
            direction LR
            b1["HvofCellRegistered"]:::evento
            b2["PrematureFailureDetected"]:::evento
            b3["ParameterOutOfRangeDetected"]:::evento
            b4["RecuperationCreated"]:::evento
            b5["RootCauseConfirmed"]:::evento
            b6["SubscriptionActivated"]:::evento
            b7["HopperOverpressureBlocked"]:::evento
            b8["PcrComplianceReportGenerated"]:::evento
        end
        subgraph R3[" "]
            direction LR
            c1["TelemetryBatchIngested"]:::evento
            c2["OrganizationRegistered"]:::evento
            c3["SuspectPartIdentified"]:::evento
            c4["ComponentDelivered"]:::evento
            c5["NominalRangesConfigured"]:::evento
            c6["CriticalFaultAlertRaised"]:::evento
            c7["ServiceLifeRecorded"]:::evento
            c8["SpraySessionCompleted"]:::evento
        end
        subgraph R4[" "]
            direction LR
            d1["FaultCaseOpened"]:::evento
            d2["CustomerRegistered"]:::evento
            d3["TagMappingConfirmed"]:::evento
            d4["SpindleRotationFaulted"]:::evento
            d5["PcrTargetDefined"]:::evento
            d6["OutOfRangeAlertRaised"]:::evento
            d7["RecuperationClosed"]:::evento
            d8["DiagnosticRulesApplied"]:::evento
        end
        subgraph R5[" "]
            direction LR
            e1["PlanSelected"]:::evento
            e2["RecurringFaultPatternDetected"]:::evento
            e3["ProcessReadingRecorded"]:::evento
            e4["TimedShutdownFaultTriggered"]:::evento
            e5["SessionReportGenerated"]:::evento
            e6["HvofCellPartRegistered"]:::evento
            e7["ProbableCauseSuggested"]:::evento
            e8["UserAuthenticated"]:::evento
        end
        subgraph R6[" "]
            direction LR
            f1["SpraySessionAborted"]:::evento
            f2["TagMappingProposed"]:::evento
            f3["PcrTargetMet"]:::evento
            f4["FaultCaseClosed"]:::evento
            f5["EvidenceExported"]:::evento
            f6["AlertDelivered"]:::evento
            f7["TelemetryStreamInterrupted"]:::evento
            f8["DustHouseOverloaded"]:::evento
        end
        subgraph R7[" "]
            direction LR
            g1["FaultFlagActivated"]:::evento
            g2["PrematureFailureCorrelatedWithSession"]:::evento
            g3["DiagnosticRuleCreated"]:::evento
            g4["HvofCellStatusChanged"]:::evento
            g5["FaultFrequencyReportGenerated"]:::evento
            g6["AlertEscalated"]:::evento
            g7["VisitorSubscribedToNewsletter"]:::evento
            g8["ManualDiagnosisRequired"]:::evento
        end
        subgraph R8[" "]
            direction LR
            h1["SubscriptionExpired"]:::evento
            h2["NotificationPreferenceUpdated"]:::evento
            h3["FaultSymptomsRecorded"]:::evento
            h4["XAxisMotionFaulted"]:::evento
            h5["AccessDenied"]:::evento
            h6["FlameTemperatureOutOfRange"]:::evento
            h7["HourmeterAtDeliveryRecorded"]:::evento
            h8["ComponentMarkedInProcess"]:::evento
        end
        R1 ~~~ R2 ~~~ R3 ~~~ R4 ~~~ R5 ~~~ R6 ~~~ R7 ~~~ R8
    end
```

Durante la depuración se tomaron dos decisiones que quedaron registradas para el paso siguiente:

- Los eventos de falla específicos del PLC (*FeederZeroFeedrateAborted*, *HopperOverpressureBlocked*, *SpindleRotationFaulted*, *XAxisMotionFaulted*, *TimedShutdownFaultTriggered*, *DustHouseOverloaded*) se agruparon bajo un evento genérico *FaultFlagActivated* con el tipo de falla como atributo. Esto evita que el tablero tenga un post-it por cada uno de los más de treinta tags de falla del PLC y refleja cómo lo procesa el sistema: el tag mapeado como indicador de falla se activa, y eso abre el caso.
- *FlameTemperatureOutOfRange* se absorbió en *ParameterOutOfRangeDetected*, por la misma razón.

### Paso 5. Ordenamiento cronológico

Aquí comenzó la discusión. El equipo ordenó los eventos de izquierda a derecha y, al hacerlo, aparecieron dos flujos concurrentes que se representaron como carriles: mientras la sesión de rociado registra lecturas, en paralelo pueden abrirse casos de falla y generarse alertas. También apareció un flujo alternativo: la sesión puede terminar completada o abortada.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef fase fill:#FAFAFA,stroke:#BDBDBD,color:#616161

    subgraph F0["0. Configuración"]
        direction TB
        OrganizationRegistered:::evento --> PlanSelected:::evento --> SubscriptionActivated:::evento --> RoleAssigned:::evento
        HvofCellRegistered:::evento --> HvofCellPartRegistered:::evento --> PlcTagFileImported:::evento --> TagMappingProposed:::evento --> TagMappingConfirmed:::evento --> NominalRangesConfigured:::evento
        CustomerRegistered:::evento --> PcrTargetDefined:::evento
        DiagnosticRuleCreated:::evento
    end

    subgraph F1["1. Recepción"]
        direction TB
        ComponentReceived:::evento --> RecuperationCreated:::evento --> ComponentMarkedInProcess:::evento
    end

    subgraph F2["2. Corrida de rociado"]
        direction TB
        SpraySessionStarted:::evento --> TelemetryBatchIngested:::evento --> ProcessReadingRecorded:::evento
        ProcessReadingRecorded --> SpraySessionCompleted:::evento
        ProcessReadingRecorded --> SpraySessionAborted:::evento
    end

    subgraph F2B["2b. Carril concurrente — Desviaciones y fallas"]
        direction TB
        ParameterOutOfRangeDetected:::evento --> OutOfRangeAlertRaised:::evento --> AlertDelivered:::evento --> AlertAcknowledged:::evento
        FaultFlagActivated:::evento --> FaultCaseOpened:::evento --> FaultSymptomsRecorded:::evento --> DiagnosticRulesApplied:::evento
        DiagnosticRulesApplied --> ProbableCauseSuggested:::evento --> SuspectPartIdentified:::evento --> CriticalFaultAlertRaised:::evento
        DiagnosticRulesApplied --> ManualDiagnosisRequired:::evento
        SuspectPartIdentified --> RootCauseConfirmed:::evento --> FaultCaseClosed:::evento
        ManualDiagnosisRequired --> RootCauseConfirmed
        FaultCaseClosed --> RecurringFaultPatternDetected:::evento
        TelemetryStreamInterrupted:::evento
    end

    subgraph F3["3. Cierre y entrega"]
        direction TB
        RecuperationClosed:::evento --> HourmeterAtDeliveryRecorded:::evento --> QualityCertificateIssued:::evento --> ComponentDelivered:::evento
        SessionReportGenerated:::evento
    end

    subgraph F4["4. Campo y PCR"]
        direction TB
        ComponentReturnedFromField:::evento --> ServiceLifeRecorded:::evento
        ServiceLifeRecorded --> PcrTargetMet:::evento
        ServiceLifeRecorded --> PrematureFailureDetected:::evento --> PrematureFailureCorrelatedWithSession:::evento
    end

    subgraph F5["5. Reportes"]
        direction TB
        EvidenceExported:::evento
        FaultFrequencyReportGenerated:::evento
        PcrComplianceReportGenerated:::evento
    end

    F0 --> F1 --> F2 --> F3 --> F4 --> F5
    ProcessReadingRecorded -. dispara .-> ParameterOutOfRangeDetected
    ProcessReadingRecorded -. dispara .-> FaultFlagActivated
    SpraySessionCompleted --> RecuperationClosed
    SpraySessionAborted -. requiere nueva corrida .-> SpraySessionStarted
```

Al ordenar, el equipo hizo explícitas tres cosas que estaban implícitas:

- *HourmeterAtDeliveryRecorded* no existía en la generación inicial de todos; apareció cuando se preguntó "¿contra qué se compara el horómetro de retorno?". Sin ese dato, *ServiceLifeRecorded* no puede calcular horas logradas.
- *ManualDiagnosisRequired* apareció al preguntar "¿y si ninguna regla coincide?". Es el flujo alternativo de *DiagnosticRulesApplied*.
- *SpraySessionAborted* no cierra la orden: obliga a una nueva corrida. Por eso la flecha punteada regresa a *SpraySessionStarted*.

### Paso 6. Actores y sistemas externos

Con la historia ya ordenada, el equipo identificó quién dispara cada cadena de eventos (post-its amarillos) y qué sistemas fuera de la plataforma participan (post-its azules). Siguiendo la guía, se colocó un actor al inicio de cada cadena y no en cada evento.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef externo fill:#64B5F6,stroke:#1565C0,color:#000

    subgraph AC["Actores"]
        direction TB
        Adm["Administrador de organización"]:::actor
        Op["Operador HVOF"]:::actor
        SupOp["Supervisor de operación"]:::actor
        SupMant["Supervisor de mantenimiento de máquina"]:::actor
        IngCal["Ingeniero de calidad"]:::actor
        IngConf["Ingeniero de confiabilidad"]:::actor
        Compras["Analista de compras"]:::actor
        Vis["Visitante"]:::actor
    end

    subgraph EX["Sistemas externos"]
        direction TB
        Gw["Gateway PLC<br/>(Raspberry Pi + pylogix / simulador)"]:::externo
        Plc["PLC CompactLogix<br/>de la celda HVOF"]:::externo
        Mc["Mailchimp"]:::externo
    end

    subgraph EV["Inicio de cada cadena de eventos"]
        direction TB
        e1["OrganizationRegistered"]:::evento
        e2["PlanSelected"]:::evento
        e3["RoleAssigned"]:::evento
        e4["HvofCellRegistered"]:::evento
        e5["PlcTagFileImported"]:::evento
        e6["TagMappingConfirmed"]:::evento
        e7["NominalRangesConfigured"]:::evento
        e8["DiagnosticRuleCreated"]:::evento
        e9["CustomerRegistered"]:::evento
        e10["PcrTargetDefined"]:::evento
        e11["ComponentReceived"]:::evento
        e12["RecuperationCreated"]:::evento
        e13["SpraySessionStarted"]:::evento
        e14["TelemetryBatchIngested"]:::evento
        e15["FaultFlagActivated"]:::evento
        e16["RootCauseConfirmed"]:::evento
        e17["SpraySessionCompleted / Aborted"]:::evento
        e18["RecuperationClosed"]:::evento
        e19["QualityCertificateIssued"]:::evento
        e20["ComponentReturnedFromField"]:::evento
        e21["PcrComplianceReportGenerated"]:::evento
        e22["AlertDelivered (EMAIL)"]:::evento
        e23["VisitorSubscribedToNewsletter"]:::evento
    end

    Adm --> e1 & e2 & e3
    SupMant --> e4 & e5 & e6 & e16
    IngCal --> e7 & e8 & e10 & e19
    SupOp --> e9 & e12 & e18
    Op --> e11 & e13 & e17
    IngConf --> e20
    Compras --> e21
    Vis --> e23

    Plc --> Gw --> e14
    Plc -. tag de falla .-> e15
    e22 --> Mc
    e23 --> Mc
```

Dos decisiones surgieron en este paso:

- El **PLC** y el **gateway** se modelaron como dos sistemas externos distintos. El PLC es la fuente del dato; el gateway es quien lo lee vía EtherNet/IP y lo envía a la plataforma por REST. Para la demostración del curso, el gateway será un simulador que expone el mismo contrato, de modo que la plataforma no distingue si el origen es hardware real o simulado.
- El **ingeniero de confiabilidad** de la minera (Asset Owner) es quien dispara *ComponentReturnedFromField*, no el proveedor. Es el único que sabe cuántas horas trabajó la pieza en mina. Esta observación fue la que consolidó a la minera como segundo segmento pagante.

### Paso 7. Storytelling

Un integrante narró la historia completa recorriendo el tablero de izquierda a derecha, usando el caso de uso guía del front rod. La audiencia interrumpió cuando algo no cuadraba. Las incoherencias que no se pudieron resolver en la sesión se estacionaron como post-its rosados (hotspots).

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef problema fill:#F48FB1,stroke:#AD1457,color:#000

    TagMappingConfirmed:::evento
    P1["¿Qué pasa con una lectura cuyo tag<br/>aún no tiene mapeo confirmado?<br/>→ Se almacena como pendiente, no se descarta"]:::problema
    TagMappingConfirmed -.- P1

    RecuperationClosed:::evento
    P2["¿Se puede cerrar una orden cuya<br/>única sesión fue abortada?<br/>→ No. Requiere al menos una completada"]:::problema
    RecuperationClosed -.- P2

    QualityCertificateIssued:::evento
    P3["¿Se emite certificado si hubo<br/>lecturas fuera de rango?<br/>→ Sí, con no conformidad y justificación"]:::problema
    QualityCertificateIssued -.- P3

    ServiceLifeRecorded:::evento
    P4["¿PCR se mide en horas de horómetro<br/>o en meses calendario?<br/>→ Horas. Requiere horómetro de entrega"]:::problema
    ServiceLifeRecorded -.- P4

    PrematureFailureCorrelatedWithSession:::evento
    P5["¿La minera ve los parámetros crudos<br/>del proveedor?<br/>→ No. Ve cumplimiento por parámetro, no valores"]:::problema
    PrematureFailureCorrelatedWithSession -.- P5

    RecurringFaultPatternDetected:::evento
    P6["¿Quién define el umbral de recurrencia<br/>y en qué ventana de tiempo?<br/>→ PENDIENTE: validar con Fesa"]:::problema
    RecurringFaultPatternDetected -.- P6

    SuspectPartIdentified:::evento
    P7["¿Y si dos reglas coinciden con<br/>partes distintas?<br/>→ Gana la de mayor prioridad; ambas quedan registradas"]:::problema
    SuspectPartIdentified -.- P7
```

Seis de los siete hotspots se resolvieron en la sesión y sus decisiones se trasladaron directamente a los criterios de aceptación de las User Stories (US11, US18, US35, US40, US41 y US26 respectivamente). El hotspot P6 quedó pendiente de validación con el supervisor de mantenimiento durante las entrevistas de la sección 2.2.

Durante la narración se capturaron también las primeras definiciones del lenguaje ubicuo, que se desarrollan en la sección 2.5:

| Término | Definición capturada en la sesión |
|---|---|
| Component | Pieza del cliente que se recupera (front rod, cylinder block). No confundir con las partes de la celda |
| HVOF Cell Part | Parte de la máquina HVOF (feeder, hopper, spindle, ejes, dust collector) |
| Recuperation | Orden de recuperación identificada por OF y WO; es el trabajo sobre un componente |
| Spray Session | Una corrida de rociado sobre un componente en una celda. Una orden puede tener varias |
| PCR Target | Horas de operación esperadas para el componente recuperado (Planned Component Replacement) |
| Fault Case | Caso abierto cuando un tag de falla se activa; se diagnostica, se confirma y se cierra |
| Suspect Part | Parte de la celda que las reglas señalan como probable responsable de la falla |

### Paso 8. Reverse storytelling

Como fase opcional, el equipo tomó el evento de mayor valor de negocio, *PrematureFailureDetected*, y recorrió la historia hacia atrás preguntando repetidamente "¿qué tuvo que ocurrir antes para que esto pasara?". El ejercicio confirmó la cadena de trazabilidad completa y reveló un evento que faltaba.

```mermaid
flowchart RL
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef nuevo fill:#FFA726,stroke:#AD1457,stroke-width:3px,color:#000

    A["PrematureFailureDetected"]:::evento
    B["ServiceLifeRecorded"]:::evento
    C["ComponentReturnedFromField"]:::evento
    D["ComponentDelivered"]:::evento
    E["HourmeterAtDeliveryRecorded"]:::evento
    F["QualityCertificateIssued"]:::evento
    G["RecuperationClosed"]:::evento
    H["SpraySessionCompleted"]:::evento
    I["ProcessReadingRecorded"]:::evento
    J["SpraySessionStarted"]:::evento
    K["RecuperationCreated"]:::evento
    L["ComponentReceived"]:::evento
    M["PcrTargetDefined"]:::evento
    N["CustomerLinkedToAssetOwnerOrganization"]:::nuevo

    A -->|"¿qué lo disparó?"| B -->|"¿qué lo disparó?"| C
    C -->|"¿qué debió existir?"| D --> E --> F --> G --> H --> I --> J --> K --> L
    B -->|"¿contra qué se comparó?"| M
    C -->|"¿quién pudo registrarlo?"| N
```

El evento descubierto, *CustomerLinkedToAssetOwnerOrganization*, resuelve una pregunta que nadie había hecho: ¿cómo puede un ingeniero de confiabilidad de la minera registrar el retorno de una pieza si la minera fue registrada como *Customer* por Fesa y no tiene cuenta propia? La respuesta es que cuando una organización Asset Owner se suscribe con el mismo RUC que un cliente ya registrado por un proveedor, ambos registros se vinculan. Este evento dio origen al segundo escenario de la US13.

### Paso 9. Cierre

Al terminar la sesión el equipo evaluó los resultados contra los tres criterios que propone la guía:

**Entendimiento compartido del dominio.** Los integrantes sin experiencia en planta pudieron narrar la historia completa del front rod sin ayuda al final de la sesión. La distinción entre *Component* (pieza del cliente) y *HVOF Cell Part* (parte de la máquina), que había generado confusión en reuniones previas, quedó resuelta.

**Problemas identificados.** Siete hotspots, seis resueltos en sesión y uno pendiente de validación externa. Las decisiones tomadas se convirtieron en criterios de aceptación, lo que evitó que las ambigüedades llegaran a la implementación.

**Primeras definiciones del lenguaje ubicuo.** Siete términos capturados, que constituyen el punto de partida del glosario de la sección 2.5.

**Trazabilidad hacia las User Stories.** Los eventos ordenados en el Paso 5 se distribuyen en las épicas del Capítulo III de la siguiente forma:

| Fase del tablero | Eventos | Épica | User Stories |
|---|---|---|---|
| 0. Configuración | OrganizationRegistered, RoleAssigned, PlanSelected, SubscriptionActivated | E01, E02 | US01–US06 |
| 0. Configuración | HvofCellRegistered … NominalRangesConfigured, DiagnosticRuleCreated | E03, E06 | US07–US12, US28 |
| 0. Configuración | CustomerRegistered, PcrTargetDefined | E04 | US13, US16 |
| 1. Recepción | ComponentReceived, RecuperationCreated | E04 | US14, US15 |
| 2. Corrida | SpraySessionStarted … SpraySessionCompleted/Aborted | E05 | US19–US24 |
| 2b. Desviaciones | ParameterOutOfRangeDetected, OutOfRangeAlertRaised, AlertDelivered | E05, E07 | US21, US31–US34 |
| 2b. Fallas | FaultFlagActivated … RecurringFaultPatternDetected | E06 | US25–US30 |
| 3. Cierre y entrega | RecuperationClosed, QualityCertificateIssued, ComponentDelivered | E04, E08 | US17, US18, US35, US36 |
| 4. Campo y PCR | ComponentReturnedFromField … PrematureFailureCorrelatedWithSession | E09 | US39–US43 |
| 5. Reportes | EvidenceExported, FaultFrequencyReportGenerated, PcrComplianceReportGenerated | E08, E09 | US37, US38, US42 |
| Externos | AlertDelivered (EMAIL), VisitorSubscribedToNewsletter | E11, E10 | US49, US51, US52 |



## 2.5. Ubiquitous Language.

El siguiente glosario reúne los términos del dominio de recuperación de componentes mediante recubrimiento HVOF, tal como los utilizan los especialistas de las empresas de servicio y los responsables de mantenimiento y confiabilidad de las mineras. Su propósito es que todos los integrantes del equipo y los stakeholders se refieran a cada concepto con una sola palabra y un solo significado, y que ese mismo vocabulario se refleje en las User Stories, los diagramas y el código. Se excluyen deliberadamente términos de ingeniería de software; solo se incluyen conceptos del negocio.

Los términos se presentan en inglés, con su equivalente en español entre paréntesis cuando difiere, y agrupados por área del dominio. Las primeras definiciones fueron capturadas durante el Big Picture Event Storming (sección 2.4) y refinadas a partir de las entrevistas con los segmentos objetivo.

Las definiciones de proceso y recubrimiento se basan en el glosario de proyección térmica de Gordon England (s.f.), en la guía de parámetros de proceso de Oerlikon Metco (2025) y en la literatura sobre control de calidad HVOF (Khan et al., 2019; Mauer, 2022). Los términos de control industrial y comunicación con el PLC se toman de la documentación de Rockwell Automation (2019, 2025) y de ODVA (2015, 2020). Los conceptos de alarma y gestión de alarmas siguen la norma ANSI/ISA-18.2 (International Society of Automation, 2016). Los términos de reemplazo planificado de componentes se basan en la documentación de gestión de equipos mineros de Caterpillar (2017) y en la literatura de gestión de activos (AMS, 2025). Los términos propios de la operación del proveedor (OF, WO, segmento, operación, nomenclatura de tags) provienen del conocimiento directo de planta del equipo y de las entrevistas de needfinding (sección 2.2).

### 2.5.1. Organizaciones y roles

| Término | Definición |
|---|---|
| **Recuperation Supplier** (Proveedor de recuperación) | Empresa que ofrece el servicio de recuperación de componentes mediante recubrimiento HVOF a terceros. Opera una o más celdas HVOF y atiende a varios clientes. Es el primer segmento objetivo. |
| **Asset Owner** (Propietario de activos) | Empresa, típicamente minera, dueña de los componentes que se envían a recuperar. Recibe la pieza recuperada, la pone en operación y conoce su desempeño real en campo. Es el segundo segmento objetivo. |
| **Organization** (Organización) | Empresa registrada en la plataforma, ya sea como Recuperation Supplier o como Asset Owner. Cada organización tiene sus propios usuarios, celdas, componentes y suscripción. |
| **Customer** (Cliente) | Empresa a la que un Recuperation Supplier le presta el servicio. Un Customer puede existir sin tener cuenta en la plataforma; cuando la misma empresa se registra como Asset Owner, ambos registros se vinculan por RUC. |
| **HVOF Operator** (Operador HVOF) | Técnico que opera la celda HVOF: inicia y finaliza las corridas, monta la pieza y atiende las alertas durante la operación. |
| **Operation Supervisor** (Supervisor de operación) | Responsable del flujo de trabajo del taller: registra clientes y órdenes de recuperación, cierra las órdenes y valida los reportes de sesión. |
| **Machine Maintenance Supervisor** (Supervisor de mantenimiento de máquina) | Responsable de la disponibilidad de la celda HVOF: registra la celda y sus partes, carga y confirma el mapeo de tags del PLC, y confirma la causa raíz de los casos de falla. |
| **Quality Engineer** (Ingeniero de calidad) | Responsable de que el recubrimiento cumpla la especificación: define rangos nominales, PCR objetivo y reglas de diagnóstico, y emite los certificados de calidad. |
| **Reliability Engineer** (Ingeniero de confiabilidad) | Especialista del Asset Owner que da seguimiento a la vida útil de los componentes en operación y registra su retorno de campo. |
| **Procurement Analyst** (Analista de compras) | Responsable del Asset Owner que evalúa el desempeño de los proveedores de recuperación para sustentar decisiones contractuales. |
| **Plan** | Modalidad de suscripción a la plataforma. El plan **Operator** está dirigido a Recuperation Suppliers y se cobra por celda monitoreada; el plan **Asset Owner** está dirigido a propietarios de activos y se cobra por volumen de componentes bajo seguimiento. |
| **Subscription** (Suscripción) | Vínculo vigente entre una organización y un plan, con fecha de inicio y fin. Determina qué capacidades de la plataforma están habilitadas. |

### 2.5.2. Componentes y trazabilidad

| Término | Definición |
|---|---|
| **Component** (Componente / Pieza) | Pieza física del cliente que se somete al proceso de recuperación: front rod, cylinder block, rod assembly, rear cylinder. Se identifica por número de serie y part number. **No debe confundirse con HVOF Cell Part.** |
| **Component Type** (Tipo de componente) | Clasificación funcional del componente según su forma y aplicación (por ejemplo, front rod o cylinder block). Junto con el modelo de máquina, define el PCR objetivo. |
| **Machine Model** (Modelo de máquina) | Modelo del equipo minero al que pertenece el componente (por ejemplo, Caterpillar 797F o 793D). Un mismo tipo de componente tiene distinto PCR según el modelo. |
| **Part Number** | Código del fabricante que identifica el diseño del componente. Dos componentes con el mismo part number son intercambiables. |
| **Serial Number** (Número de serie) | Identificador único de una unidad física de componente. Dos componentes con el mismo part number tienen distinto número de serie. |
| **Recuperation** (Recuperación / Orden de recuperación) | Trabajo de recubrimiento realizado sobre un componente, identificado por su OF y su WO. Registra el horómetro de ingreso, el peso, el lote de polvo y las sesiones de rociado ejecutadas. Una recuperación puede requerir más de una sesión. |
| **Manufacturing Order — OF** (Orden de fabricación) | Identificador que el proveedor asigna al trabajo en su sistema de planta. Es el código con el que la pieza circula por el taller. |
| **Work Order — WO** (Orden de trabajo) | Identificador del servicio acordado con el cliente. Es el código con el que el cliente reconoce el trabajo. Una recuperación tiene exactamente una OF y una WO. |
| **Hourmeter** (Horómetro) | Contador de horas de operación acumuladas de un componente. Se registra al ingreso al taller y al momento de la entrega, y sirve como referencia para calcular la vida útil lograda en campo. |
| **Powder Lot** (Lote de polvo) | Identificación del material de aporte utilizado en el recubrimiento: proveedor, número de lote y composición química. Se vincula a la recuperación para trazabilidad del material. |
| **Delivery** (Entrega) | Momento en que el componente recuperado sale del taller hacia el cliente. Marca el inicio de su periodo de operación en campo. |

### 2.5.3. Vida útil y desempeño en campo

| Término | Definición |
|---|---|
| **PCR — Planned Component Replacement** (Reemplazo planificado de componentes) | Práctica de las mineras de reemplazar componentes críticos en un momento planificado, antes de que fallen, según una vida útil esperada. |
| **PCR Target** (PCR objetivo) | Cantidad de horas de operación que un componente recuperado debería alcanzar antes de su siguiente reemplazo planificado. Se define por tipo de componente y modelo de máquina. Es el estándar contra el cual se evalúa el desempeño real. |
| **Field Return** (Retorno de campo) | Momento en que un componente que estaba en operación en la mina regresa al proveedor, ya sea porque alcanzó su PCR o porque falló antes. Lo registra el Asset Owner, que es quien conoce el horómetro real. |
| **Service Life** (Vida útil lograda) | Horas de operación efectivamente alcanzadas por un componente recuperado, calculadas como la diferencia entre el horómetro al retorno y el horómetro a la entrega. |
| **PCR Met** (PCR alcanzado) | Condición en la que la vida útil lograda es igual o superior al PCR objetivo. Indica que el recubrimiento cumplió su propósito. |
| **Premature Failure** (Falla prematura) | Condición en la que un componente retorna de campo con una vida útil lograda inferior al PCR objetivo. Es el evento de mayor valor analítico del dominio, porque obliga a revisar si el origen estuvo en el proceso de recubrimiento. |
| **PCR Compliance Rate** (Tasa de cumplimiento de PCR) | Proporción de componentes que alcanzaron su PCR sobre el total de componentes retornados en un periodo. Puede calcularse por proveedor, por modelo de máquina o por tipo de componente. |
| **Supplier Performance** (Desempeño de proveedor) | Evaluación que hace el Asset Owner de un Recuperation Supplier en función de la tasa de cumplimiento de PCR de los componentes que este recuperó. |

### 2.5.4. Celda HVOF y sus partes

| Término | Definición |
|---|---|
| **HVOF — High Velocity Oxygen Fuel** | Proceso de proyección térmica en el que un polvo metálico es fundido y proyectado a alta velocidad mediante la combustión de oxígeno y combustible, para depositar una capa protectora sobre la superficie de un componente. |
| **Thermal Spray** (Proyección térmica) | Familia de procesos de recubrimiento a la que pertenece HVOF. En este dominio se usa como sinónimo del proceso de recuperación. |
| **HVOF Cell** (Celda HVOF) | Unidad completa de equipo que ejecuta el proceso: pistola, alimentador, sistema de gases, manipulador de ejes, colector de polvo y PLC de control. Es el activo que el Recuperation Supplier opera y que la plataforma monitorea. |
| **HVOF Cell Part** (Parte de la celda) | Componente físico de la celda HVOF que puede ser origen de una falla: feeder, hopper, spindle, ejes, dust collector, nozzle, unidad de enfriamiento. **No debe confundirse con Component**, que es la pieza del cliente. |
| **Powder Feeder** (Alimentador de polvo) | Parte que dosifica el polvo metálico hacia la pistola a una tasa controlada. Su falla más frecuente es la detención por feedrate cero. |
| **Hopper** (Tolva) | Depósito de polvo que alimenta al feeder. Una sobrepresión en la tolva indica bloqueo aguas abajo. |
| **Spindle** (Husillo) | Eje rotatorio que hace girar el componente durante el rociado para lograr un recubrimiento uniforme. |
| **X Axis / Z Axis** (Ejes X / Z) | Ejes del manipulador que desplazan la pistola a lo largo y en profundidad respecto al componente. |
| **Dust Collector / Dust House** (Colector de polvo) | Sistema de extracción que captura el polvo no adherido. Su sobrecarga afecta la calidad del recubrimiento. |
| **Nozzle** (Boquilla) | Extremo de la pistola por donde sale el chorro de partículas. Es una parte de desgaste. |
| **Equipment Status** (Estado de la celda) | Condición operativa de la celda: activa, en mantenimiento o fuera de servicio. Solo una celda activa puede iniciar sesiones de rociado. |

### 2.5.5. Proceso de rociado y monitoreo

| Término | Definición |
|---|---|
| **Spray Session** (Sesión de rociado / Corrida) | Ejecución continua del proceso de rociado sobre un componente en una celda, con inicio y fin definidos. Pertenece a una recuperación y es operada por un operador HVOF. Termina completada o abortada. |
| **Process Parameter** (Parámetro de proceso) | Magnitud física que caracteriza el proceso y cuyo valor determina la calidad del recubrimiento: presión de oxígeno, presión de combustible, presión de gas portador, temperatura de llama, feedrate, presión de tolva, velocidad del spindle, posición de ejes. |
| **Nominal Range** (Rango nominal) | Intervalo de valores mínimo y máximo dentro del cual un parámetro de proceso se considera correcto para una celda determinada. Lo define el ingeniero de calidad. |
| **Process Reading** (Lectura de proceso) | Valor de un parámetro en un instante determinado durante una sesión de rociado, con su marca de tiempo y su unidad. |
| **Telemetry** (Telemetría) | Flujo de lecturas de proceso que llega automáticamente desde el PLC de la celda a la plataforma durante una sesión. |
| **Deviation** (Desviación) | Lectura de proceso cuyo valor está fuera del rango nominal de su parámetro. Genera una alerta al operador. |
| **PLC — Programmable Logic Controller** (Controlador lógico programable) | Controlador industrial de la celda HVOF que gobierna el proceso y expone en tiempo real los valores de los parámetros y los indicadores de falla. |
| **PLC Tag** | Variable nombrada dentro del PLC que contiene un valor del proceso o un indicador de estado o falla. Cada celda tiene su propio conjunto de tags con nombres definidos por el integrador. |
| **Tag Mapping** (Mapeo de tags) | Asociación entre un tag del PLC y la parte de la celda y el parámetro de proceso que representa. La plataforma lo propone automáticamente a partir del nombre del tag y el supervisor lo confirma. |
| **Fault Flag** (Indicador de falla) | Tag del PLC de tipo booleano que se activa cuando ocurre una condición de falla en una parte de la celda. Su activación abre un caso de falla. |
| **Gateway** | Dispositivo o software que lee los tags del PLC y los envía a la plataforma. En operación real es un equipo conectado a la red industrial; en la demostración, un simulador que expone el mismo contrato. |

### 2.5.6. Fallas y diagnóstico

| Término | Definición |
|---|---|
| **Fault Case** (Caso de falla) | Registro que se abre automáticamente cuando un indicador de falla se activa durante una sesión. Agrupa los síntomas, la causa probable sugerida, la parte sospechosa y la causa raíz confirmada. Pasa por los estados abierto, diagnosticado, confirmado y cerrado. |
| **Fault Type** (Tipo de falla) | Clasificación de la falla según el indicador que la originó: detención del feeder por feedrate cero, sobrepresión de tolva, falla de rotación del spindle, falla de movimiento de eje, paro por temporizador, parada de emergencia, entre otros. |
| **Symptom** (Síntoma) | Valor de un parámetro de proceso registrado en el momento en que ocurrió la falla. El conjunto de síntomas es la evidencia sobre la que se aplican las reglas de diagnóstico. |
| **Diagnostic Rule** (Regla de diagnóstico / Regla causa-efecto) | Relación definida por el ingeniero de calidad entre un tipo de falla, una condición sobre un parámetro, una causa probable y una parte sospechosa. Es conocimiento experto formalizado. |
| **Probable Cause** (Causa probable) | Explicación de la falla sugerida por la regla de diagnóstico que coincidió con los síntomas. No es definitiva hasta que el supervisor la confirme. |
| **Suspect Part** (Parte sospechosa) | Parte de la celda que la regla de diagnóstico señala como probable origen de la falla. Es lo que le indica a mantenimiento qué revisar. |
| **Root Cause** (Causa raíz) | Causa real de la falla, confirmada por el supervisor de mantenimiento tras la revisión física. Puede coincidir o no con la causa probable sugerida. |
| **Corrective Action** (Acción correctiva) | Intervención realizada sobre la celda para resolver la causa raíz. Se registra al confirmar el caso. |
| **Recurring Fault Pattern** (Patrón de falla recurrente) | Condición en la que una misma parte acumula casos de falla del mismo tipo por encima de un umbral dentro de un periodo. Anticipa un problema mayor. |

### 2.5.7. Alertas y evidencia de calidad

| Término | Definición |
|---|---|
| **Alert** (Alerta) | Aviso dirigido a un usuario cuando ocurre una desviación, una falla crítica, un patrón recurrente o una falla prematura. Se entrega en la plataforma y, opcionalmente, por correo electrónico. |
| **Severity** (Severidad) | Nivel de importancia de una alerta: informativa, advertencia o crítica. Determina a quién se dirige y si escala en caso de no atenderse. |
| **Alert Rule** (Regla de alerta) | Configuración que define, para una organización, qué tipos de evento generan alertas, con qué severidad y por qué canal. |
| **Acknowledgement** (Atención de alerta) | Acción de un usuario que marca una alerta como revisada. Una alerta crítica no atendida en el tiempo configurado escala al administrador. |
| **Quality Certificate** (Certificado de calidad) | Documento emitido por el ingeniero de calidad al cerrar una recuperación, que resume el cumplimiento de cada parámetro de proceso respecto a su rango nominal durante las sesiones ejecutadas. Es la evidencia que el proveedor entrega al cliente. |
| **Parameter Compliance** (Cumplimiento por parámetro) | Indicación, dentro del certificado, de si las lecturas de un parámetro se mantuvieron dentro del rango nominal durante toda la recuperación. |
| **Non-conformity** (No conformidad) | Condición del certificado cuando uno o más parámetros presentaron desviaciones. Requiere una justificación del ingeniero de calidad para poder emitirse. |
| **Session Report** (Reporte de sesión) | Resumen de una sesión de rociado: total de lecturas, desviaciones por parámetro y casos de falla ocurridos. |
| **Evidence Export** (Exportación de evidencia) | Conjunto de sesiones y certificados de un periodo, exportado para presentarse en una auditoría del cliente. |

### 2.5.8. Control industrial y red de la celda

| Término | Definición |
|---|---|
| **Allen-Bradley** | Marca de automatización industrial de Rockwell Automation. Es el fabricante del PLC que controla la celda HVOF. |
| **CompactLogix** | Familia de PLCs de Allen-Bradley utilizada en la celda. Expone sus tags en red mediante EtherNet/IP y organiza la lógica en programas y rutinas. |
| **EtherNet/IP** | Protocolo industrial abierto (basado en CIP) sobre Ethernet que permite leer y escribir tags del PLC desde un equipo externo. Es el medio por el que el gateway obtiene la telemetría. |
| **CIP — Common Industrial Protocol** | Protocolo de aplicación sobre el que funciona EtherNet/IP. Define cómo se identifican y consultan los tags. |
| **HMI — Human Machine Interface** (Interfaz hombre-máquina) | Pantalla táctil de la celda desde la que el operador ve valores de proceso, alarmas y arranca o detiene la máquina. Es la única fuente de información del operador cuando no existe la plataforma. |
| **Industrial Network Segment** (Segmento de red industrial) | Red aislada de la celda donde conviven el PLC, la HMI, los variadores y los módulos de comunicación. Tiene su propio rango de direcciones IP y no está expuesta a la red corporativa. |
| **IP Address of the PLC** (Dirección IP del PLC) | Dirección única del PLC dentro del segmento industrial. Es el dato de configuración que necesita el gateway para conectarse. |
| **Slot** | Posición del módulo procesador dentro del chasis del PLC. Junto con la IP, identifica el destino de la conexión. |
| **Communication Module / Anybus** (Módulo de comunicación) | Dispositivo que traduce entre protocolos industriales distintos dentro del segmento (por ejemplo, entre el PLC y un equipo que no habla EtherNet/IP). |
| **VFD — Variable Frequency Drive** (Variador de frecuencia) | Equipo que controla la velocidad de un motor. En la celda gobierna el spindle y los ejes; sus fallas se reportan al PLC como indicadores propios (por ejemplo, falla de velocidad del spindle). |
| **Gateway** (Puerta de enlace) | Equipo conectado al segmento industrial que lee los tags del PLC vía EtherNet/IP y los envía a la plataforma por red corporativa. En Fesa es un Raspberry Pi; en la demostración, un simulador con el mismo contrato. |
| **Polling Interval** (Intervalo de muestreo) | Frecuencia con la que el gateway lee los tags del PLC. En operación real es de 500 milisegundos; define la resolución temporal de la telemetría. |
| **Link Flapping** | Pérdida y recuperación intermitente del enlace de red entre el gateway y el PLC, generalmente por cableado defectuoso. Produce interrupciones en la telemetría. |

### 2.5.9. Tags, umbrales y lógica del PLC

| Término | Definición |
|---|---|
| **Tag** | Variable nombrada del PLC. Un PLC de celda HVOF puede tener más de diez mil tags; la plataforma solo monitorea el subconjunto relevante para el proceso y las fallas (alrededor de doscientos). |
| **Controller Tag / Program Tag** | Ámbito del tag dentro del PLC. Los controller tags son globales; los program tags pertenecen a un programa específico y se identifican con el prefijo del programa. |
| **Tag Path** (Ruta del tag) | Nombre completo con el que se accede a un tag, incluyendo su estructura (por ejemplo, `Mach_FLT.TimedShutdownFlt` o `Spindle.VFD.HSDFlt`). Es lo que la plataforma mapea a una parte y un parámetro. |
| **UDT — User Defined Type** (Tipo definido por el usuario) | Estructura de datos creada por el integrador que agrupa varios tags bajo un mismo nombre (por ejemplo, `Mach_FLT` agrupa todos los indicadores de falla de la máquina). El nombre del UDT suele indicar el subsistema, y por eso sirve para el mapeo automático. |
| **Tag Kind** (Tipo de tag) | Clasificación que hace la plataforma al mapear: lectura analógica (valor continuo de un parámetro), indicador de falla (booleano que abre un caso) o estado (booleano informativo, como *Running* o *Ready*). |
| **Setpoint — SP** (Consigna) | Valor objetivo de un parámetro que el operador o la receta fija en el PLC. |
| **Process Value — PV** (Valor de proceso) | Valor real medido del parámetro. La diferencia entre PV y SP indica qué tan bien controlado está el proceso. |
| **Warning Threshold — HW / LW** (Umbral de advertencia alto / bajo) | Límite del PLC a partir del cual se genera una alarma en la HMI sin detener el proceso. |
| **Shutdown Threshold — HSD / LSD** (Umbral de parada alto / bajo) | Límite del PLC a partir del cual la máquina se detiene automáticamente por seguridad. Un tag como `HSDFlt` indica que el valor superó el umbral alto de parada. |
| **Threshold Bands** (Bandas de umbral) | Relación entre los tres niveles de control: el rango nominal de la plataforma es el más estrecho (calidad), los umbrales de advertencia son intermedios (operación) y los de parada son los más amplios (seguridad). Una lectura puede estar fuera del rango nominal sin que el PLC haya generado alarma alguna. |
| **Alarm** (Alarma) | Aviso generado por el PLC en la HMI cuando un parámetro cruza un umbral de advertencia. No detiene la máquina. **No debe confundirse con Alert**, que es el aviso generado por la plataforma. |
| **Fault** (Falla) | Condición detectada por el PLC que impide continuar la operación. Se representa con un tag booleano de tipo indicador de falla. |
| **Timed Shutdown Fault** (Paro por temporizador) | Falla que el PLC declara cuando una condición anormal persiste más allá de un tiempo límite. Es la clase de falla más frecuente en la celda y suele tener como causa raíz un problema del feeder. |
| **Motion Fault** (Falla de movimiento) | Falla reportada por el control de un eje cuando este no alcanza la posición o velocidad comandada. |
| **Interlock** (Enclavamiento) | Condición de seguridad que debe cumplirse para permitir una acción (por ejemplo, puerta cerrada para permitir ignición). Su incumplimiento bloquea el proceso. |
| **Permissive** (Permisivo) | Conjunto de condiciones que deben ser verdaderas para que el PLC autorice arrancar o continuar el proceso. |
| **E-Stop — Emergency Stop** (Parada de emergencia) | Botón físico que corta la operación de forma inmediata. Su activación se registra como falla de máxima severidad. |
| **Fault Reset** (Reinicio de falla) | Acción del operador en la HMI para borrar una falla una vez resuelta su causa. Marca el fin del episodio de falla en el PLC. |
| **Machine State** (Estado de máquina) | Condición operativa reportada por el PLC: *Idle*, *Ready*, *Running*, *Faulted*. La plataforma la usa para saber si una sesión puede iniciar. |
| **Scan Cycle** (Ciclo de escaneo) | Tiempo que tarda el PLC en ejecutar toda su lógica y actualizar sus tags. Es el límite inferior de resolución de cualquier lectura. |

### 2.5.10. Proceso HVOF y calidad del recubrimiento

| Término | Definición |
|---|---|
| **Metalizado** (término coloquial) | Nombre con el que en el Perú se conoce al recubrimiento por proyección térmica en general. Los clientes suelen pedir "metalizar" una pieza cuando se refieren al servicio HVOF. |
| **Combustion Chamber** (Cámara de combustión) | Parte de la pistola donde se queman oxígeno y combustible para generar el chorro de gases a alta velocidad. |
| **Fuel** (Combustible) | Gas o líquido que se quema con oxígeno en la pistola (según el equipo, queroseno, propano o hidrógeno). Su presión es uno de los parámetros críticos del proceso. |
| **Oxygen** (Oxígeno) | Comburente del proceso. La relación oxígeno-combustible determina la temperatura y velocidad del chorro. |
| **Carrier Gas** (Gas portador) | Gas inerte, normalmente nitrógeno, que transporta el polvo desde el feeder hasta la pistola. Su presión afecta la estabilidad de la alimentación. |
| **Powder** (Polvo) | Material de aporte en forma de partículas finas que se funde y proyecta. En aplicaciones mineras predominan los carburos de tungsteno con cobalto o cromo. **No debe confundirse con Dust**, que es el residuo no adherido. |
| **Feedrate** (Tasa de alimentación) | Cantidad de polvo por unidad de tiempo que el feeder entrega a la pistola. Un feedrate cero durante la corrida indica bloqueo o vaciado del feeder. |
| **Ignition** (Ignición) | Encendido de la llama en la pistola al inicio de la corrida. Su falla impide comenzar el rociado. |
| **Flame** (Llama) | Chorro de gases en combustión que funde y acelera el polvo. Su temperatura es un parámetro de control. |
| **Spray Distance / Standoff** (Distancia de rociado) | Distancia entre la salida de la pistola y la superficie del componente. Afecta la temperatura y velocidad con que las partículas impactan. |
| **Traverse Speed** (Velocidad de traslación) | Velocidad con la que la pistola se desplaza a lo largo del componente durante la corrida. Determina el espesor por pasada. |
| **Rotation Speed / RPM** (Velocidad de rotación) | Velocidad a la que el spindle hace girar el componente. Junto con la traslación, define la uniformidad del recubrimiento. |
| **Pass** (Pasada) | Recorrido completo de la pistola a lo largo del componente. Un recubrimiento se construye con múltiples pasadas. |
| **Coating** (Recubrimiento) | Capa de material depositada sobre el componente. Es el producto final del proceso. |
| **Coating Thickness** (Espesor de recubrimiento) | Grosor de la capa depositada, medido después del rociado. Es la principal característica de aceptación del cliente. |
| **Porosity** (Porosidad) | Proporción de vacíos dentro del recubrimiento. Un recubrimiento HVOF de calidad tiene porosidad muy baja. |
| **Bond Strength** (Adherencia) | Resistencia de la unión entre el recubrimiento y el componente. Depende de la preparación superficial y de los parámetros de proceso. |
| **Surface Preparation / Grit Blasting** (Preparación superficial / Arenado) | Limpieza y rugosidad de la superficie del componente antes del rociado, mediante proyección de partículas abrasivas. Es condición para una buena adherencia. |
| **Masking** (Enmascarado) | Protección de las zonas del componente que no deben recibir recubrimiento. |
| **Finishing / Grinding** (Acabado / Rectificado) | Mecanizado posterior al rociado para llevar el componente a la dimensión final. No forma parte de la sesión de rociado pero sí de la recuperación. |
| **Rework** (Reproceso) | Repetición del rociado sobre un componente cuyo recubrimiento no cumplió la especificación. Requiere una nueva sesión dentro de la misma recuperación. |
| **Dust** (Residuo de polvo) | Partículas de polvo que no se adhirieron al componente y son capturadas por el colector. **No debe confundirse con Powder**. |
| **Deposition Efficiency** (Eficiencia de deposición) | Proporción del polvo alimentado que efectivamente queda adherido al componente. Un valor bajo indica desperdicio de material. |
| **Recipe / Parameter Set** (Receta) | Conjunto de setpoints definidos para un tipo de componente y un tipo de polvo. Es el origen de los rangos nominales que la plataforma monitorea. |

### 2.5.11. Contexto de los componentes mineros

| Término | Definición |
|---|---|
| **Mining Truck** (Camión minero) | Vehículo de acarreo de gran tonelaje (por ejemplo, Caterpillar 797F, 793D o 785C) al que pertenecen la mayoría de componentes recuperados. |
| **Suspension Cylinder / Strut** (Cilindro de suspensión) | Conjunto hidráulico que absorbe la carga del camión. Sus partes internas (front rod, rear cylinder, rod assembly) sufren desgaste abrasivo y son las que se recubren. |
| **Front Rod** (Vástago delantero) | Vástago del cilindro de suspensión delantero. Es el componente que con mayor frecuencia se envía a recuperar. |
| **Cylinder Block** (Bloque de cilindro) | Cuerpo del cilindro de suspensión. Se recubre en su superficie interna. |
| **Wear** (Desgaste) | Pérdida de material de la superficie del componente por fricción o abrasión durante la operación. Es la razón por la que se requiere el recubrimiento. |
| **Segment** (Segmento de negocio) | Línea de negocio del proveedor a la que pertenece el trabajo (por ejemplo, minería o construcción). Se registra en la recuperación. |
| **Operation** (Operación) | Taller o línea de servicio del proveedor que ejecuta el trabajo. Se registra en la recuperación. |
| **Mine Site** (Unidad minera) | Ubicación operativa del Asset Owner donde trabaja el componente. Un mismo cliente puede tener varias unidades con condiciones de desgaste distintas. |
| **Fleet** (Flota) | Conjunto de equipos del mismo modelo que opera una unidad minera. La tasa de falla prematura suele analizarse por flota. |
| **Planned Shutdown** (Parada de planta programada) | Periodo en el que la mina detiene una línea de producción para mantenimiento. Es la ventana en la que se concentran los reemplazos planificados de componentes. |


# Capítulo III: Requirements Specification

En este capítulo se especifican los requisitos de los productos digitales de EdgeWatch a partir del análisis realizado en el Capítulo II. Se presentan las Epics, User Stories y Technical Stories con sus criterios de aceptación, el Impact Map que las vincula con los objetivos de negocio y el Product Backlog estimado y priorizado.

## 3.1. User Stories.

**Total:** 12 Epics, 52 User Stories y 18 Technical Stories.

A continuación se presenta el conjunto de Epics, User Stories y Technical Stories identificados a partir del análisis de entrevistas de Needfinding, el Big Picture Event Storming y los Hypothesis Statements del Lean UX Process, para los segmentos objetivo Recuperation Supplier y Asset Owner de la plataforma EdgeWatch, desarrollada por WebRunners.

Las Epics E01 a E08 corresponden a los ocho bounded contexts del dominio: IAM, Billing, Equipment, Traceability, Process Monitoring, Fault Diagnosis, Notifications y Reporting, apoyados por un Shared Kernel transversal; la Epic E09 agrupa las historias de desempeño en campo y evaluación de proveedores, que combinan Traceability y Reporting. La Epic E10 agrupa las User Stories del sitio web estático (rol visitante); la Epic E11 cubre la integración con servicios de terceros (Mailchimp para correo y newsletter, y el gateway de telemetría del PLC); y la Epic E12 agrupa las Technical Stories del RESTful API (rol developer).

Los Criterios de Aceptación se redactan en formato Gherkin (Given-When-Then), en tiempo presente y tercera persona, sin referencia a detalles de interfaz de usuario. Cada User Story incluye al menos dos escenarios: el flujo principal y un flujo alternativo o de excepción. Las Technical Stories especifican el recurso, el verbo HTTP y la URL en inglés, siguiendo el estilo arquitectónico RESTful con versionado bajo el prefijo `/api/v1` y respuestas basadas en códigos de estado HTTP estándar.

| Epic / Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con (Epic ID) |
|---|---|---|---|---|
| **E01** | **Identidad y acceso (IAM)** | Épica que agrupa las historias de identidad y acceso. | — | — |
| US01 | Registro de organización | Como administrador de una organización, deseo registrar mi organización indicando su tipo (Recuperation Supplier o Asset Owner), para habilitar el acceso de mi equipo a la plataforma. | *Escenario 1:* **Given** que el administrador ingresa razón social, RUC válido y tipo de organización, **When** solicita el registro, **Then** el sistema crea la organización en estado activo y la cuenta de administrador asociada. **And** el sistema registra la fecha de creación.<br><br>*Escenario 2:* **Given** que ya existe una organización registrada con el mismo RUC, **When** solicita el registro, **Then** el sistema rechaza la solicitud e informa que el RUC ya está registrado. | E01 |
| US02 | Inicio de sesión | Como usuario registrado, deseo iniciar sesión con mis credenciales, para acceder a las funciones que corresponden a mi rol. | *Escenario 1:* **Given** que el usuario tiene una cuenta activa, **When** ingresa correo y contraseña correctos, **Then** el sistema autentica al usuario y habilita las funciones de su rol. **And** el sistema registra la fecha y hora del acceso.<br><br>*Escenario 2:* **Given** que el usuario ingresa credenciales incorrectas, **When** intenta iniciar sesión, **Then** el sistema rechaza el acceso sin indicar cuál de los dos datos es incorrecto. | E01 |
| US03 | Asignación de roles | Como administrador de organización, deseo asignar roles a los usuarios de mi organización, para que cada uno acceda solo a las funciones que le corresponden. | *Escenario 1:* **Given** que existe un usuario perteneciente a la organización del administrador, **When** el administrador le asigna un rol, **Then** el sistema actualiza los permisos del usuario según el rol asignado. **And** el sistema conserva el registro de quién realizó la asignación.<br><br>*Escenario 2:* **Given** que el usuario pertenece a otra organización, **When** el administrador intenta asignarle un rol, **Then** el sistema rechaza la operación. | E01 |
| US04 | Restricción de acceso por rol | Como administrador de organización, deseo que las funciones de la plataforma se restrinjan según el rol del usuario, para proteger la información de la organización. | *Escenario 1:* **Given** que un usuario no posee el rol requerido para una función, **When** intenta ejecutarla, **Then** el sistema deniega la operación e informa que no cuenta con permisos.<br><br>*Escenario 2:* **Given** que un usuario pertenece a una organización, **When** consulta información, **Then** el sistema solo retorna datos pertenecientes a su organización o compartidos con ella. | E01 |
| **E02** | **Facturación y suscripciones (Billing)** | Épica que agrupa las historias de facturación y suscripciones. | — | — |
| US05 | Selección de plan | Como administrador de organización, deseo seleccionar el plan correspondiente a mi tipo de organización (Operator o Asset Owner), para activar las capacidades de la plataforma. | *Escenario 1:* **Given** que la organización está registrada y sin suscripción activa, **When** el administrador selecciona un plan compatible con su tipo de organización, **Then** el sistema crea la suscripción en estado activo con su fecha de inicio y fin. **And** el sistema habilita las funciones incluidas en el plan.<br><br>*Escenario 2:* **Given** que el administrador selecciona un plan no compatible con el tipo de su organización, **When** confirma la selección, **Then** el sistema rechaza la operación e indica los planes disponibles para su tipo. | E02 |
| US06 | Consulta y vigencia de suscripción | Como administrador de organización, deseo consultar el estado y la vigencia de mi suscripción, para anticipar su renovación. | *Escenario 1:* **Given** que la organización tiene una suscripción activa, **When** el administrador consulta su suscripción, **Then** el sistema retorna el plan, la fecha de vencimiento y los límites contratados.<br><br>*Escenario 2:* **Given** que la suscripción ha vencido, **When** un usuario intenta registrar nuevas sesiones o componentes, **Then** el sistema restringe las operaciones de escritura y mantiene disponible la consulta de información histórica. | E02 |
| **E03** | **Gestión de celdas HVOF (Equipment)** | Épica que agrupa las historias de gestión de celdas hvof. | — | — |
| US07 | Registro de celda HVOF | Como supervisor de mantenimiento de máquina, deseo registrar una celda HVOF con su código, fabricante y configuración del PLC, para que las sesiones y fallas se asocien a un equipo identificado. | *Escenario 1:* **Given** que el supervisor ingresa código único, fabricante y datos de conexión del PLC, **When** registra la celda, **Then** el sistema crea la celda en estado activo asociada a su organización.<br><br>*Escenario 2:* **Given** que ya existe una celda con el mismo código en la organización, **When** intenta registrarla, **Then** el sistema rechaza la operación e informa el duplicado. | E03 |
| US08 | Registro de partes de la celda | Como supervisor de mantenimiento de máquina, deseo registrar las partes que componen una celda (alimentador de polvo, tolva, spindle, ejes, colector de polvo, entre otras), para que el diagnóstico pueda atribuir fallas a una parte específica. | *Escenario 1:* **Given** que existe una celda registrada, **When** el supervisor agrega una parte indicando tipo, número de serie y fabricante, **Then** el sistema asocia la parte a la celda. **And** el sistema permite consultar las partes de la celda por tipo.<br><br>*Escenario 2:* **Given** que se intenta agregar una parte con un tipo no reconocido, **When** se registra, **Then** el sistema rechaza la operación e indica los tipos válidos. | E03 |
| US09 | Configuración de rangos nominales | Como ingeniero de calidad, deseo configurar los rangos nominales de cada parámetro de proceso por celda, para que el sistema detecte desviaciones automáticamente. | *Escenario 1:* **Given** que existe una celda registrada, **When** el ingeniero define valor mínimo, máximo y unidad para un parámetro, **Then** el sistema almacena el rango como vigente para esa celda. **And** el sistema conserva el historial de rangos anteriores.<br><br>*Escenario 2:* **Given** que el valor mínimo ingresado es mayor o igual al máximo, **When** intenta guardar el rango, **Then** el sistema rechaza la operación e informa la inconsistencia. | E03 |
| US10 | Carga de tags del PLC | Como supervisor de mantenimiento de máquina, deseo cargar el archivo de tags del PLC de una celda (CSV o JSON), para que el sistema proponga a qué parte y parámetro corresponde cada tag. | *Escenario 1:* **Given** que el archivo contiene un tag cuyo nombre incluye una palabra clave reconocida (por ejemplo FDR o FEEDER), **When** se procesa el archivo, **Then** el sistema propone asociar el tag a la parte alimentador de polvo y clasificarlo como lectura analógica.<br><br>*Escenario 2:* **Given** que el archivo contiene un tag cuyo nombre termina en un sufijo de falla (por ejemplo Flt o Fault), **When** se procesa el archivo, **Then** el sistema lo clasifica como indicador de falla y propone la parte según la palabra clave que lo precede.<br><br>*Escenario 3:* **Given** que el archivo no cumple el formato esperado, **When** se intenta cargar, **Then** el sistema rechaza el archivo e indica el motivo. | E03 |
| US11 | Confirmación de mapeo de tags | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir el mapeo propuesto para cada tag, para asegurar que las fallas se atribuyan a la parte correcta. | *Escenario 1:* **Given** que existe una propuesta de mapeo pendiente para un tag, **When** el supervisor la confirma, **Then** el sistema asocia el tag a la parte y parámetro propuestos.<br><br>*Escenario 2:* **Given** que el supervisor modifica la parte o el parámetro propuestos, **When** guarda la corrección, **Then** el sistema almacena el mapeo corregido y descarta la propuesta original. **And** el sistema registra quién realizó la corrección.<br><br>*Escenario 3:* **Given** que un tag no tiene mapeo confirmado, **When** se recibe una lectura de ese tag, **Then** el sistema la almacena sin asociarla a una parte y la marca como pendiente de mapeo. | E03 |
| US12 | Cambio de estado de celda | Como supervisor de mantenimiento de máquina, deseo cambiar el estado de una celda (activa, en mantenimiento, fuera de servicio), para impedir que se inicien sesiones en un equipo no disponible. | *Escenario 1:* **Given** que la celda no tiene una sesión de rociado activa, **When** el supervisor cambia su estado, **Then** el sistema actualiza el estado y registra la fecha del cambio.<br><br>*Escenario 2:* **Given** que la celda tiene una sesión de rociado activa, **When** el supervisor intenta ponerla en mantenimiento o fuera de servicio, **Then** el sistema rechaza el cambio hasta que la sesión finalice. | E03 |
| **E04** | **Trazabilidad de componentes y órdenes de recuperación (Traceability)** | Épica que agrupa las historias de trazabilidad de componentes y órdenes de recuperación. | — | — |
| US13 | Registro de cliente | Como supervisor de operación, deseo registrar los clientes de mi organización con su razón social, RUC y sede, para vincular cada componente a su propietario. | *Escenario 1:* **Given** que el supervisor ingresa razón social, RUC válido y sede, **When** registra el cliente, **Then** el sistema crea el cliente asociado a la organización.<br><br>*Escenario 2:* **Given** que existe una organización Asset Owner registrada con el mismo RUC, **When** se registra el cliente, **Then** el sistema vincula el cliente con dicha organización para habilitar el acceso a su información compartida. | E04 |
| US14 | Registro de componente recibido | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina y cliente, para identificarlo durante todo el proceso. | *Escenario 1:* **Given** que el operador ingresa los datos del componente y selecciona un cliente existente, **When** registra el componente, **Then** el sistema lo crea en estado recibido con la fecha de ingreso.<br><br>*Escenario 2:* **Given** que ya existe un componente con el mismo número de serie para el mismo cliente, **When** intenta registrarlo, **Then** el sistema rechaza la operación e informa el duplicado. | E04 |
| US15 | Registro de orden de recuperación | Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente. | *Escenario 1:* **Given** que existe un componente en estado recibido, **When** el supervisor registra la orden con OF, WO y datos de ingreso, **Then** el sistema crea la orden vinculada al componente y al cliente. **And** el sistema cambia el estado del componente a en proceso.<br><br>*Escenario 2:* **Given** que ya existe una orden con la misma OF o la misma WO, **When** intenta registrarla, **Then** el sistema rechaza la operación e informa cuál identificador está duplicado. | E04 |
| US16 | Definición de PCR objetivo | Como ingeniero de calidad, deseo definir el PCR objetivo en horas por tipo y modelo de componente, para contar con el estándar contra el cual se evaluará el desempeño en campo. | *Escenario 1:* **Given** que existe un tipo y modelo de componente, **When** el ingeniero define el PCR objetivo, **Then** el sistema almacena el valor como vigente para ese tipo y modelo.<br><br>*Escenario 2:* **Given** que ya existe un PCR vigente, **When** el ingeniero lo modifica, **Then** el sistema conserva el valor anterior con su fecha de vigencia y aplica el nuevo solo a componentes registrados a partir de ese momento. | E04 |
| US17 | Consulta de historial de componente | Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente. | *Escenario 1:* **Given** que el componente tiene órdenes y sesiones registradas, **When** el ingeniero lo consulta por cualquiera de sus identificadores, **Then** el sistema retorna las órdenes, sesiones, casos de falla y certificados asociados en orden cronológico.<br><br>*Escenario 2:* **Given** que el identificador consultado no existe, **When** se realiza la consulta, **Then** el sistema informa que no se encontró el componente. | E04 |
| US18 | Cierre y entrega de orden | Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo. | *Escenario 1:* **Given** que la orden tiene al menos una sesión completada y ninguna activa, **When** el supervisor cierra la orden, **Then** el sistema cambia el estado de la orden a cerrada y el del componente a entregado. **And** el sistema registra la fecha de entrega y el horómetro de salida.<br><br>*Escenario 2:* **Given** que la orden tiene una sesión de rociado activa, **When** intenta cerrarla, **Then** el sistema rechaza el cierre hasta que la sesión finalice. | E04 |
| **E05** | **Monitoreo de proceso en tiempo real (Process Monitoring)** | Épica que agrupa las historias de monitoreo de proceso en tiempo real. | — | — |
| US19 | Inicio de sesión de rociado | Como operador HVOF, deseo iniciar una sesión de rociado seleccionando la celda y la orden de recuperación, para que las lecturas del proceso se asocien al componente correcto. | *Escenario 1:* **Given** que la celda está activa y la orden está en proceso, **When** el operador inicia la sesión, **Then** el sistema crea la sesión en estado iniciada con fecha y hora, vinculada a la celda, la orden y el operador.<br><br>*Escenario 2:* **Given** que la celda está en mantenimiento o fuera de servicio, **When** el operador intenta iniciar una sesión, **Then** el sistema rechaza la operación e informa el estado de la celda.<br><br>*Escenario 3:* **Given** que la celda ya tiene una sesión activa, **When** el operador intenta iniciar otra, **Then** el sistema rechaza la operación. | E05 |
| US20 | Ingesta automática de lecturas | Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el gateway del PLC durante la sesión, para no depender de registros manuales. | *Escenario 1:* **Given** que existe una sesión activa, **When** el gateway envía un lote de lecturas con timestamp, tag y valor, **Then** el sistema almacena cada lectura asociada a la sesión y al parámetro mapeado del tag.<br><br>*Escenario 2:* **Given** que la sesión indicada no está activa, **When** el gateway envía un lote, **Then** el sistema rechaza el lote e informa el estado de la sesión.<br><br>*Escenario 3:* **Given** que no se reciben lecturas durante un intervalo mayor al configurado, **When** transcurre dicho intervalo, **Then** el sistema marca la telemetría como interrumpida. | E05 |
| US21 | Detección de parámetro fuera de rango | Como ingeniero de calidad, deseo que el sistema marque automáticamente cada lectura que salga del rango nominal de la celda, para identificar desviaciones sin supervisión manual. | *Escenario 1:* **Given** que la celda tiene rangos nominales configurados, **When** se registra una lectura con valor fuera del rango de su parámetro, **Then** el sistema marca la lectura como fuera de rango y registra el evento de desviación.<br><br>*Escenario 2:* **Given** que el parámetro de la lectura no tiene rango configurado, **When** se registra la lectura, **Then** el sistema la almacena sin evaluar y la señala como parámetro sin rango definido. | E05 |
| US22 | Visualización de lecturas en vivo | Como operador HVOF, deseo ver los valores actuales de los parámetros durante la sesión, para reaccionar ante una desviación mientras la corrida está en curso. | *Escenario 1:* **Given** que existe una sesión activa con lecturas recibidas, **When** el operador consulta la sesión, **Then** el sistema retorna el último valor de cada parámetro y su condición respecto al rango nominal.<br><br>*Escenario 2:* **Given** que un parámetro se encuentra fuera de rango, **When** el operador consulta la sesión, **Then** el sistema distingue dicho parámetro de los que están dentro de rango. | E05 |
| US23 | Finalización o aborto de sesión | Como operador HVOF, deseo completar o abortar una sesión indicando el motivo, para dejar constancia del resultado de la corrida. | *Escenario 1:* **Given** que existe una sesión activa, **When** el operador la completa, **Then** el sistema cambia el estado a completada y registra la hora de fin.<br><br>*Escenario 2:* **Given** que existe una sesión activa, **When** el operador la aborta indicando un motivo, **Then** el sistema cambia el estado a abortada, registra el motivo y notifica al supervisor de operación. | E05 |
| US24 | Historial de sesiones por celda | Como supervisor de operación, deseo consultar el historial de sesiones de una celda filtrando por fecha y orden de recuperación, para revisar corridas pasadas. | *Escenario 1:* **Given** que existen sesiones registradas para la celda, **When** el supervisor consulta con un rango de fechas, **Then** el sistema retorna las sesiones del periodo con su estado, orden asociada y cantidad de desviaciones.<br><br>*Escenario 2:* **Given** que no existen sesiones en el periodo consultado, **When** se realiza la consulta, **Then** el sistema retorna una colección vacía. | E05 |
| **E06** | **Diagnóstico de fallas (Fault Diagnosis)** | Épica que agrupa las historias de diagnóstico de fallas. | — | — |
| US25 | Apertura automática de caso de falla | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte. | *Escenario 1:* **Given** que un tag mapeado como indicador de falla cambia a activo durante una sesión, **When** se recibe la lectura, **Then** el sistema abre un caso de falla vinculado a la sesión, la celda y la parte asociada al tag. **And** el sistema registra los valores de los parámetros en el momento de la falla como síntomas.<br><br>*Escenario 2:* **Given** que ya existe un caso abierto para la misma falla en la misma sesión, **When** el tag vuelve a activarse, **Then** el sistema agrega la ocurrencia al caso existente sin abrir uno nuevo. | E06 |
| US26 | Diagnóstico asistido por reglas causa-efecto | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y la parte sospechosa. | *Escenario 1:* **Given** que existe un caso abierto y al menos una regla coincide con sus síntomas, **When** el sistema aplica el catálogo, **Then** el caso queda en estado diagnosticado con la causa probable y la parte sospechosa de la regla de mayor prioridad.<br><br>*Escenario 2:* **Given** que ninguna regla coincide con los síntomas, **When** el sistema aplica el catálogo, **Then** el caso permanece abierto sin sugerencia y se informa que requiere diagnóstico manual. | E06 |
| US27 | Confirmación de causa raíz | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema. | *Escenario 1:* **Given** que existe un caso diagnosticado, **When** el supervisor confirma la causa sugerida y registra la acción correctiva, **Then** el sistema cambia el caso a confirmado y registra al usuario responsable.<br><br>*Escenario 2:* **Given** que el supervisor determina una causa distinta a la sugerida, **When** registra la causa raíz real, **Then** el sistema almacena ambas, la sugerida y la confirmada, para retroalimentar el catálogo de reglas.<br><br>*Escenario 3:* **Given** que el caso está confirmado, **When** el supervisor lo cierra, **Then** el sistema cambia el estado a cerrado y registra la fecha de cierre. | E06 |
| US28 | Gestión del catálogo de reglas | Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto indicando parámetro disparador, condición, causa probable y parte sospechosa, para adaptar el diagnóstico a cada celda. | *Escenario 1:* **Given** que el ingeniero define una regla con todos sus campos, **When** la guarda, **Then** el sistema la almacena activa y la considera en los siguientes diagnósticos.<br><br>*Escenario 2:* **Given** que una regla está en uso en casos históricos, **When** el ingeniero la desactiva, **Then** el sistema deja de aplicarla a nuevos casos sin alterar los casos ya diagnosticados. | E06 |
| US29 | Detección de patrón recurrente | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor. | *Escenario 1:* **Given** que una parte acumula un número de casos del mismo tipo igual o superior al umbral configurado dentro del periodo, **When** se abre el caso que alcanza el umbral, **Then** el sistema marca el patrón como recurrente y registra el evento.<br><br>*Escenario 2:* **Given** que la parte fue reemplazada, **When** se registra el reemplazo, **Then** el sistema reinicia el conteo de ocurrencias para esa parte. | E06 |
| US30 | Consulta de casos de falla | Como supervisor de mantenimiento de máquina, deseo consultar los casos de falla filtrando por celda, parte, tipo y estado, para dar seguimiento a los pendientes. | *Escenario 1:* **Given** que existen casos registrados, **When** el supervisor consulta con uno o más filtros, **Then** el sistema retorna los casos que cumplen los criterios ordenados por fecha de detección.<br><br>*Escenario 2:* **Given** que el supervisor consulta un caso específico, **When** accede al detalle, **Then** el sistema retorna sus síntomas, la causa sugerida, la confirmada y la sesión de origen. | E06 |
| **E07** | **Alertas y notificaciones (Notifications)** | Épica que agrupa las historias de alertas y notificaciones. | — | — |
| US31 | Alerta por parámetro fuera de rango | Como operador HVOF, deseo recibir una alerta en la plataforma cuando un parámetro salga de su rango nominal, para actuar mientras la corrida está en curso. | *Escenario 1:* **Given** que se registra una desviación en una sesión activa, **When** el sistema procesa el evento, **Then** el sistema genera una alerta de severidad advertencia dirigida al operador de la sesión.<br><br>*Escenario 2:* **Given** que el mismo parámetro continúa fuera de rango, **When** se registran nuevas lecturas, **Then** el sistema no genera alertas adicionales hasta que el parámetro regrese a rango. | E07 |
| US32 | Alerta por falla crítica o patrón recurrente | Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente. | *Escenario 1:* **Given** que se abre un caso de falla de tipo crítico, **When** el sistema procesa el evento, **Then** el sistema genera una alerta de severidad crítica dirigida a los usuarios con rol de supervisor de mantenimiento de la organización.<br><br>*Escenario 2:* **Given** que se detecta un patrón recurrente, **When** el sistema procesa el evento, **Then** la alerta incluye la parte afectada y el número de ocurrencias en el periodo. | E07 |
| US33 | Preferencias de notificación | Como usuario de la plataforma, deseo configurar qué tipos de alerta recibo y por qué canal, para recibir únicamente lo relevante para mi rol. | *Escenario 1:* **Given** que el usuario habilita un tipo de alerta y un canal, **When** se genera una alerta de ese tipo, **Then** el sistema la entrega por el canal habilitado.<br><br>*Escenario 2:* **Given** que el usuario deshabilita un tipo de alerta, **When** se genera una alerta de ese tipo, **Then** el sistema la registra pero no la entrega a ese usuario. | E07 |
| US34 | Atención de alertas | Como usuario de la plataforma, deseo marcar una alerta como atendida, para distinguir las pendientes de las ya revisadas. | *Escenario 1:* **Given** que existe una alerta en estado generada, **When** el usuario la marca como atendida, **Then** el sistema registra el usuario y la hora de atención.<br><br>*Escenario 2:* **Given** que una alerta crítica no ha sido atendida en el tiempo configurado, **When** vence dicho tiempo, **Then** el sistema la escala a los usuarios con rol de administrador. | E07 |
| **E08** | **Evidencia de calidad y reportes (Reporting)** | Épica que agrupa las historias de evidencia de calidad y reportes. | — | — |
| US35 | Emisión de certificado de calidad | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas, para entregar evidencia documentada al cliente. | *Escenario 1:* **Given** que la orden está cerrada y sus sesiones no presentan desviaciones, **When** el ingeniero emite el certificado, **Then** el sistema genera el documento con los datos del componente, la OF, la WO y el resumen de cumplimiento por parámetro, en estado emitido.<br><br>*Escenario 2:* **Given** que alguna sesión presenta lecturas fuera de rango, **When** el ingeniero emite el certificado, **Then** el documento señala los parámetros con desviación y el ingeniero debe registrar una justificación antes de emitirlo.<br><br>*Escenario 3:* **Given** que la orden no tiene sesiones completadas, **When** se intenta emitir el certificado, **Then** el sistema rechaza la operación e informa el motivo. | E08 |
| US36 | Reporte de sesión | Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas, desviaciones y fallas, para revisar el resultado de la corrida. | *Escenario 1:* **Given** que la sesión está completada o abortada, **When** el supervisor genera el reporte, **Then** el sistema retorna el total de lecturas, las fuera de rango por parámetro y los casos de falla abiertos durante la sesión.<br><br>*Escenario 2:* **Given** que la sesión está activa, **When** se intenta generar el reporte, **Then** el sistema informa que el reporte solo está disponible para sesiones finalizadas. | E08 |
| US37 | Exportación de evidencia para auditoría | Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente. | *Escenario 1:* **Given** que existen sesiones y certificados en el periodo, **When** el ingeniero solicita la exportación, **Then** el sistema genera el archivo con los identificadores de componente, OF, WO y el resumen de cada sesión.<br><br>*Escenario 2:* **Given** que el periodo no contiene registros, **When** se solicita la exportación, **Then** el sistema informa que no hay información para exportar. | E08 |
| US38 | Reporte de frecuencia de fallas | Como supervisor de mantenimiento de máquina, deseo consultar la frecuencia de fallas por celda y por parte en un periodo, para priorizar las intervenciones. | *Escenario 1:* **Given** que existen casos de falla en el periodo, **When** el supervisor consulta el reporte, **Then** el sistema retorna el número de casos por tipo y por parte, ordenados de mayor a menor.<br><br>*Escenario 2:* **Given** que el supervisor selecciona una parte del reporte, **When** accede al detalle, **Then** el sistema retorna los casos que la involucran. | E08 |
| **E09** | **Desempeño en campo y evaluación de proveedores (Traceability / Reporting)** | Épica que agrupa las historias de desempeño en campo y evaluación de proveedores. | — | — |
| US39 | Vista consolidada de componentes recuperados | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información. | *Escenario 1:* **Given** que existen componentes entregados por uno o más proveedores, **When** el analista consulta el listado, **Then** el sistema retorna cada componente con su proveedor, modelo, fecha de entrega y estado en campo.<br><br>*Escenario 2:* **Given** que el analista aplica filtros por proveedor, tipo o modelo, **When** ejecuta la consulta, **Then** el sistema retorna únicamente los componentes que cumplen los criterios. | E09 |
| US40 | Registro de retorno de campo | Como ingeniero de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR. | *Escenario 1:* **Given** que el componente está en estado entregado y tiene PCR objetivo definido, **When** el ingeniero registra el retorno con horómetro y motivo, **Then** el sistema calcula las horas logradas y determina si el PCR fue alcanzado.<br><br>*Escenario 2:* **Given** que las horas logradas son menores al PCR objetivo, **When** se registra el retorno, **Then** el sistema marca el componente como falla prematura y notifica al proveedor que lo recuperó.<br><br>*Escenario 3:* **Given** que el componente no tiene PCR objetivo definido, **When** se registra el retorno, **Then** el sistema almacena las horas logradas y señala que no es posible evaluar el cumplimiento. | E09 |
| US41 | Consulta de certificado por el cliente | Como ingeniero de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia. | *Escenario 1:* **Given** que el componente pertenece a la organización del ingeniero y tiene certificado emitido, **When** el ingeniero lo consulta, **Then** el sistema retorna el certificado con el resumen de cumplimiento por parámetro, sin exponer los valores crudos de telemetría del proveedor.<br><br>*Escenario 2:* **Given** que el componente aún no tiene certificado emitido, **When** se realiza la consulta, **Then** el sistema informa que el certificado está pendiente de emisión. | E09 |
| US42 | Cumplimiento de PCR por proveedor | Como ingeniero de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos. | *Escenario 1:* **Given** que existen componentes retornados de dos o más proveedores en el periodo, **When** el ingeniero consulta el reporte agrupado por proveedor, **Then** el sistema retorna, por proveedor, el total de componentes, los que alcanzaron el PCR y la tasa de cumplimiento, ordenados de mayor a menor.<br><br>*Escenario 2:* **Given** que el ingeniero cambia la agrupación a modelo o tipo, **When** ejecuta la consulta, **Then** el sistema recalcula los indicadores según la agrupación seleccionada. | E09 |
| US43 | Correlación de falla prematura con sesión de origen | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento. | *Escenario 1:* **Given** que un cliente registra una falla prematura de un componente recuperado por mi organización, **When** el sistema procesa el evento, **Then** el sistema notifica al ingeniero de calidad y vincula la falla con la orden y las sesiones de origen.<br><br>*Escenario 2:* **Given** que el ingeniero accede a la falla, **When** consulta el detalle, **Then** el sistema retorna las lecturas fuera de rango y los casos de falla ocurridos durante las sesiones de ese componente. | E09 |
| **E10** | **Landing Page (visitante)** | Épica que agrupa las historias de landing page. | — | — |
| US44 | Conocer la propuesta de valor | Como visitante, deseo conocer el problema que resuelve EdgeWatch y sus beneficios desde la página principal, para decidir si la solución es relevante para mi organización. | *Escenario 1:* **Given** que el visitante accede al Landing Page, **When** visualiza la sección principal, **Then** el sistema presenta la propuesta de valor, los segmentos atendidos y un medio de contacto.<br><br>*Escenario 2:* **Given** que el visitante avanza por la página, **When** llega a la sección de producto, **Then** el sistema presenta el video About the Product incrustado. | E10 |
| US45 | Información para Recuperation Supplier | Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades. | *Escenario 1:* **Given** que el visitante navega el Landing Page, **When** accede a la sección dirigida a proveedores de recuperación, **Then** el sistema presenta los beneficios de trazabilidad, diagnóstico y certificación para ese segmento.<br><br>*Escenario 2:* **Given** que el visitante lee la sección, **When** llega al final, **Then** el sistema presenta un call-to-action propio del segmento. | E10 |
| US46 | Información para Asset Owner | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades. | *Escenario 1:* **Given** que el visitante navega el Landing Page, **When** accede a la sección dirigida a propietarios de activos, **Then** el sistema presenta los beneficios de vista consolidada, cumplimiento PCR y evaluación de proveedores.<br><br>*Escenario 2:* **Given** que el visitante lee la sección, **When** llega al final, **Then** el sistema presenta un call-to-action propio del segmento. | E10 |
| US47 | Registro desde call-to-action segmentado | Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application. | *Escenario 1:* **Given** que el visitante selecciona el call-to-action de Recuperation Supplier, **When** confirma la acción, **Then** el sistema lo redirige a la vista de registro de la Web Application con el tipo de organización preseleccionado.<br><br>*Escenario 2:* **Given** que el visitante selecciona el call-to-action de Asset Owner, **When** confirma la acción, **Then** el sistema lo redirige a la vista de registro de la Web Application con el tipo Asset Owner preseleccionado. | E10 |
| US48 | Cambio de idioma | Como visitante, deseo cambiar el idioma del Landing Page entre inglés y español, para leer el contenido en el idioma de mi preferencia. | *Escenario 1:* **Given** que el visitante accede al Landing Page, **When** no ha seleccionado idioma, **Then** el sistema presenta el contenido en inglés.<br><br>*Escenario 2:* **Given** que el visitante selecciona español, **When** cambia el idioma, **Then** el sistema presenta todo el contenido en español y conserva la selección durante la navegación. | E10 |
| US49 | Suscripción al newsletter | Como visitante, deseo suscribirme al newsletter de WebRunners con mi correo electrónico, para recibir novedades sobre EdgeWatch y el sector. | *Escenario 1:* **Given** que el visitante ingresa un correo electrónico válido en el formulario de suscripción, **When** confirma la suscripción, **Then** el sistema registra el correo en la audiencia de Mailchimp y confirma la suscripción.<br><br>*Escenario 2:* **Given** que el correo ya está suscrito, **When** confirma la suscripción, **Then** el sistema informa que el correo ya se encuentra registrado sin duplicarlo. | E10 |
| US50 | Acceso a Términos y Condiciones | Como visitante, deseo acceder a los Términos y Condiciones del servicio desde el pie de página, para conocer las reglas de uso y el tratamiento de la información antes de registrarme. | *Escenario 1:* **Given** que el visitante se encuentra en cualquier sección del Landing Page, **When** selecciona el enlace de Términos y Condiciones del pie de página, **Then** el sistema presenta el documento completo en el idioma seleccionado.<br><br>*Escenario 2:* **Given** que el usuario se encuentra en la Web Application, **When** selecciona el enlace del pie de página, **Then** el sistema presenta el mismo documento. | E10 |
| **E11** | **Integración con servicios externos (Mailchimp / gateway PLC)** | Épica que agrupa las historias de integración con servicios externos. | — | — |
| US51 | Entrega de alertas por correo electrónico | Como supervisor de mantenimiento de máquina, deseo recibir por correo electrónico las alertas críticas mediante el servicio externo Mailchimp, para enterarme sin estar frente a la plataforma. | *Escenario 1:* **Given** que el usuario tiene habilitado el canal de correo para alertas críticas, **When** se genera una alerta crítica, **Then** el sistema envía el correo a través de Mailchimp con la celda, la parte y la hora de la falla.<br><br>*Escenario 2:* **Given** que el servicio de Mailchimp no está disponible, **When** se intenta el envío, **Then** el sistema registra el intento fallido y conserva la alerta disponible en la plataforma. | E11 |
| US52 | Recepción de telemetría desde gateway del PLC | Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un gateway externo conectado al PLC de la celda, para que el registro del proceso no dependa de intervención humana. | *Escenario 1:* **Given** que el gateway está autenticado con las credenciales de la organización, **When** envía lotes de lecturas a intervalos regulares, **Then** el sistema los acepta y los asocia a la sesión activa de la celda.<br><br>*Escenario 2:* **Given** que el gateway envía lecturas de un tag sin mapeo confirmado, **When** se recibe el lote, **Then** el sistema las almacena como pendientes de mapeo y no las descarta. | E11 |
| **E12** | **Technical Stories — RESTful API (rol Developer)** | Épica que agrupa las historias técnicas de los Web Services consumidos por la Web Application y el gateway. | — | — |
| TS01 | Registro de organización y administrador | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-up, para registrar una organización y su usuario administrador desde la Web Application. | *Escenario 1:* **Given** un cuerpo de petición con razón social, RUC, tipo de organización, correo y contraseña válidos, **When** se envía una petición POST a /api/v1/authentication/sign-up, **Then** el servicio responde con estado 201, el recurso de la organización creada y el header Location. **And** el cuerpo de la respuesta no incluye la contraseña ni su hash.<br><br>*Escenario 2:* **Given** un RUC o correo ya registrado, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el campo en conflicto.<br><br>*Escenario 3:* **Given** un cuerpo con campos inválidos o faltantes, **When** se envía la petición, **Then** el servicio responde con estado 400 y el detalle de los campos inválidos. | E12 |
| TS02 | Autenticación de usuario | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-in, para obtener el token de acceso que autoriza las demás peticiones. | *Escenario 1:* **Given** credenciales válidas en el cuerpo de la petición, **When** se envía una petición POST a /api/v1/authentication/sign-in, **Then** el servicio responde con estado 200, el token JWT, su vigencia y los roles del usuario.<br><br>*Escenario 2:* **Given** credenciales inválidas, **When** se envía la petición, **Then** el servicio responde con estado 401 sin indicar cuál dato es incorrecto.<br><br>*Escenario 3:* **Given** una petición a cualquier endpoint protegido sin header Authorization válido, **When** se envía la petición, **Then** el servicio responde con estado 401. | E12 |
| TS03 | Registro de celda HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-cells, para registrar una celda con su configuración de PLC. | *Escenario 1:* **Given** un cuerpo con código, fabricante y configuración de PLC válidos, **When** se envía una petición POST a /api/v1/hvof-cells, **Then** el servicio responde con estado 201, el recurso creado y el header Location con /api/v1/hvof-cells/{cellId}.<br><br>*Escenario 2:* **Given** un código de celda ya existente en la organización, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS04 | Configuración de rangos nominales | Como developer, deseo consumir el endpoint PUT /api/v1/hvof-cells/{cellId}/nominal-ranges, para establecer los rangos nominales por parámetro de una celda. | *Escenario 1:* **Given** un cellId existente y una colección de rangos con parámetro, mínimo, máximo y unidad, **When** se envía una petición PUT a /api/v1/hvof-cells/{cellId}/nominal-ranges, **Then** el servicio responde con estado 200 y la colección de rangos vigentes.<br><br>*Escenario 2:* **Given** un rango con mínimo mayor o igual al máximo, **When** se envía la petición, **Then** el servicio responde con estado 400 e identifica el parámetro inválido.<br><br>*Escenario 3:* **Given** un cellId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404. | E12 |
| TS05 | Importación de tags del PLC | Como developer, deseo consumir el endpoint POST /api/v1/hvof-cells/{cellId}/tag-imports, para cargar el archivo de tags y obtener las propuestas de mapeo. | *Escenario 1:* **Given** un cellId existente y un archivo CSV o JSON válido enviado como multipart/form-data, **When** se envía una petición POST a /api/v1/hvof-cells/{cellId}/tag-imports, **Then** el servicio responde con estado 201 y la colección de propuestas con tag, parte sugerida, parámetro sugerido, tipo de tag y regla aplicada.<br><br>*Escenario 2:* **Given** un archivo con formato no soportado, **When** se envía la petición, **Then** el servicio responde con estado 415.<br><br>*Escenario 3:* **Given** un archivo sin tags reconocibles, **When** se envía la petición, **Then** el servicio responde con estado 201 y una colección de propuestas sin sugerencia, marcadas como pendientes. | E12 |
| TS06 | Confirmación de mapeo de tag | Como developer, deseo consumir el endpoint PUT /api/v1/hvof-cells/{cellId}/tag-mappings/{tagId}, para confirmar o corregir el mapeo de un tag. | *Escenario 1:* **Given** un tagId con propuesta pendiente y un cuerpo con parte, parámetro y tipo de tag, **When** se envía una petición PUT a /api/v1/hvof-cells/{cellId}/tag-mappings/{tagId}, **Then** el servicio responde con estado 200 y el mapeo confirmado.<br><br>*Escenario 2:* **Given** un tipo de parte o parámetro fuera de los valores permitidos, **When** se envía la petición, **Then** el servicio responde con estado 400 y los valores válidos. | E12 |
| TS07 | Registro de componente | Como developer, deseo consumir el endpoint POST /api/v1/components, para registrar un componente recibido del cliente. | *Escenario 1:* **Given** un cuerpo con número de serie, part number, tipo, modelo y customerId válidos, **When** se envía una petición POST a /api/v1/components, **Then** el servicio responde con estado 201, el recurso creado y el header Location con /api/v1/components/{componentId}.<br><br>*Escenario 2:* **Given** un customerId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404 e indica que el cliente no existe. | E12 |
| TS08 | Registro de orden de recuperación | Como developer, deseo consumir el endpoint POST /api/v1/recuperations, para crear la orden de recuperación con su OF y WO vinculada a un componente. | *Escenario 1:* **Given** un cuerpo con componentId, OF, WO, horómetro de ingreso, peso y lote de polvo válidos, **When** se envía una petición POST a /api/v1/recuperations, **Then** el servicio responde con estado 201 y el recurso creado.<br><br>*Escenario 2:* **Given** una OF o WO ya registrada, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el identificador duplicado. | E12 |
| TS09 | Inicio de sesión de rociado | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions, para iniciar una sesión vinculada a una celda y una orden de recuperación. | *Escenario 1:* **Given** un cuerpo con cellId, recuperationId y operatorId válidos, la celda activa y sin sesión en curso, **When** se envía una petición POST a /api/v1/spray-sessions, **Then** el servicio responde con estado 201 y el recurso de la sesión en estado STARTED.<br><br>*Escenario 2:* **Given** una celda en estado distinto de ACTIVE o con sesión en curso, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el motivo. | E12 |
| TS10 | Ingesta de lecturas de telemetría | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions/{sessionId}/readings, para enviar lotes de lecturas del PLC a una sesión activa. | *Escenario 1:* **Given** un sessionId con sesión activa y un cuerpo con una colección de lecturas con timestamp, tagPath y value, **When** se envía una petición POST a /api/v1/spray-sessions/{sessionId}/readings, **Then** el servicio responde con estado 202 y el número de lecturas aceptadas, marcadas como fuera de rango y pendientes de mapeo.<br><br>*Escenario 2:* **Given** un sessionId cuya sesión no está activa, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el estado actual de la sesión.<br><br>*Escenario 3:* **Given** un lote con más lecturas que el máximo configurado, **When** se envía la petición, **Then** el servicio responde con estado 413. | E12 |
| TS11 | Consulta de lecturas de una sesión | Como developer, deseo consumir el endpoint GET /api/v1/spray-sessions/{sessionId}/readings, para obtener las lecturas de una sesión y mostrarlas en la vista de monitoreo. | *Escenario 1:* **Given** un sessionId existente, **When** se envía una petición GET a /api/v1/spray-sessions/{sessionId}/readings?parameter={parameter}&from={from}&to={to}, **Then** el servicio responde con estado 200 y la colección de lecturas ordenadas por timestamp, indicando en cada una si está fuera de rango.<br><br>*Escenario 2:* **Given** un sessionId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404. | E12 |
| TS12 | Consulta de casos de falla | Como developer, deseo consumir el endpoint GET /api/v1/fault-cases, para listar los casos de falla con filtros de celda, parte, tipo y estado. | *Escenario 1:* **Given** parámetros de consulta opcionales cellId, partId, faultType y status, **When** se envía una petición GET a /api/v1/fault-cases, **Then** el servicio responde con estado 200 y la colección de casos que cumplen los filtros, con causa sugerida y parte sospechosa.<br><br>*Escenario 2:* **Given** un valor de status fuera de los permitidos, **When** se envía la petición, **Then** el servicio responde con estado 400. | E12 |
| TS13 | Confirmación de causa raíz | Como developer, deseo consumir el endpoint PATCH /api/v1/fault-cases/{faultCaseId}/root-cause, para registrar la causa raíz confirmada y la acción correctiva. | *Escenario 1:* **Given** un faultCaseId en estado DIAGNOSED u OPEN y un cuerpo con causa raíz y acción correctiva, **When** se envía una petición PATCH a /api/v1/fault-cases/{faultCaseId}/root-cause, **Then** el servicio responde con estado 200 y el caso en estado CONFIRMED.<br><br>*Escenario 2:* **Given** un faultCaseId en estado CLOSED, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS14 | Emisión de certificado de calidad | Como developer, deseo consumir el endpoint POST /api/v1/recuperations/{recuperationId}/quality-certificate, para emitir el certificado de una orden cerrada. | *Escenario 1:* **Given** un recuperationId con orden cerrada y sesiones completadas, **When** se envía una petición POST a /api/v1/recuperations/{recuperationId}/quality-certificate, **Then** el servicio responde con estado 201 y el recurso del certificado con su resumen de cumplimiento por parámetro.<br><br>*Escenario 2:* **Given** una orden sin sesiones completadas, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el motivo.<br><br>*Escenario 3:* **Given** una petición GET al mismo recurso con header Accept application/pdf, **When** se envía la petición, **Then** el servicio responde con estado 200 y el certificado en formato PDF. | E12 |
| TS15 | Registro de retorno de campo | Como developer, deseo consumir el endpoint POST /api/v1/components/{componentId}/field-returns, para registrar el retorno de un componente y su evaluación contra el PCR. | *Escenario 1:* **Given** un componentId en estado DELIVERED y un cuerpo con horómetro de retorno y motivo, **When** se envía una petición POST a /api/v1/components/{componentId}/field-returns, **Then** el servicio responde con estado 201 e incluye las horas logradas, el PCR objetivo y el indicador de cumplimiento.<br><br>*Escenario 2:* **Given** un componentId en estado distinto de DELIVERED, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS16 | Reporte de cumplimiento PCR | Como developer, deseo consumir el endpoint GET /api/v1/reports/pcr-compliance, para obtener la tasa de cumplimiento agrupada por proveedor, modelo o tipo de componente. | *Escenario 1:* **Given** los parámetros de consulta groupBy, from y to, **When** se envía una petición GET a /api/v1/reports/pcr-compliance?groupBy={groupBy}&from={from}&to={to}, **Then** el servicio responde con estado 200 y, por cada grupo, el total de componentes, los que alcanzaron el PCR, las fallas prematuras y la tasa de cumplimiento.<br><br>*Escenario 2:* **Given** un valor de groupBy no permitido o un rango de fechas inválido, **When** se envía la petición, **Then** el servicio responde con estado 400. | E12 |
| TS17 | Consulta de alertas del usuario | Como developer, deseo consumir el endpoint GET /api/v1/alerts, para obtener las alertas dirigidas al usuario autenticado y su estado. | *Escenario 1:* **Given** un token válido y el parámetro opcional status, **When** se envía una petición GET a /api/v1/alerts, **Then** el servicio responde con estado 200 y la colección de alertas del usuario ordenadas por fecha, con tipo, severidad y estado.<br><br>*Escenario 2:* **Given** una petición PATCH a /api/v1/alerts/{alertId}/acknowledge, **When** se envía la petición, **Then** el servicio responde con estado 200 y la alerta en estado ACKNOWLEDGED con la hora de atención. | E12 |
| TS18 | Suscripción al newsletter vía Mailchimp | Como developer, deseo consumir el endpoint POST /api/v1/newsletter/subscriptions, para registrar un correo en la audiencia de Mailchimp desde el Landing Page. | *Escenario 1:* **Given** un cuerpo con un correo electrónico válido, **When** se envía una petición POST a /api/v1/newsletter/subscriptions, **Then** el servicio registra el correo en Mailchimp y responde con estado 201.<br><br>*Escenario 2:* **Given** un correo con formato inválido, **When** se envía la petición, **Then** el servicio responde con estado 400.<br><br>*Escenario 3:* **Given** que Mailchimp no está disponible, **When** se envía la petición, **Then** el servicio responde con estado 503 e indica que la suscripción no pudo completarse. | E12 |


## 3.2. Impact Mapping.


El Impact Map de EdgeWatch conecta los objetivos de negocio de WebRunners con los User Personas identificados en la sección 2.3.1, los cambios de comportamiento que se espera provocar en ellos (impacts), los entregables del producto que provocan esos cambios (deliverables) y las User Stories que los materializan. El artefacto se elaboró en UXPressia a partir de las fichas de User Persona previamente creadas en la misma herramienta; a continuación se presenta su contenido y una representación en Mermaid para su lectura dentro del informe.

Los Business Goals cumplen los criterios SMART: son específicos, medibles, alcanzables, relevantes para el modelo de negocio de suscripción de dos segmentos y acotados en el tiempo. Los Actors corresponden a los dos User Personas principales, uno por segmento: **Rosa Miranda**, Ingeniera de Calidad de una empresa de servicio de recubrimiento HVOF (Recuperation Supplier), y **Jorge Salinas**, Jefe de Mantenimiento de una planta industrial con línea in-house. Cuando un goal requiere un rol secundario del mismo segmento, se indica explícitamente.


### Business Goal 1 — Adopción del segmento Recuperation Supplier

> **Lograr que cinco empresas de servicio de recubrimiento HVOF en el Perú suscriban el plan Operator dentro de los doce meses posteriores al lanzamiento de EdgeWatch.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Jorge Salinas | Deja de reconstruir la historia de una pieza desde registros dispersos y consulta su trazabilidad completa en un solo lugar | Registro de componentes y órdenes de recuperación vinculadas a OF/WO, cliente y modelo | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina y cliente, para identificarlo durante todo el proceso (US14). Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente (US15). Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente (US17). |
| Jorge Salinas | Confía en que los parámetros de cada corrida quedan registrados sin intervención humana | Ingesta automática de telemetría desde el gateway del PLC | Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el gateway del PLC durante la sesión, para no depender de registros manuales (US20). Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un gateway externo conectado al PLC de la celda, para que el registro del proceso no dependa de intervención humana (US52). |
| Jorge Salinas | Detecta desviaciones de proceso que hoy pasan inadvertidas porque el PLC no las alarma | Configuración de rangos nominales y detección automática de desviaciones | Como ingeniero de calidad, deseo configurar los rangos nominales de cada parámetro de proceso por celda, para que el sistema detecte desviaciones automáticamente (US09). Como ingeniero de calidad, deseo que el sistema marque automáticamente cada lectura que salga del rango nominal de la celda, para identificar desviaciones sin supervisión manual (US21). |
| Rosa Miranda | Reconoce en el Landing Page que la plataforma resuelve su problema de trazabilidad y solicita el registro | Landing Page con sección y call-to-action específicos para el segmento | Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades (US45). Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application (US47). |

<img src="assets/img/chapter-iii/impact-map-1.png" alt="Impact Mapping 1" width="80%">

### Business Goal 2 — Evidencia de calidad aceptada por el cliente

> **Lograr que el 80 % de las órdenes de recuperación entregadas por los clientes activos cuenten con un certificado de calidad emitido desde EdgeWatch dentro de los seis meses posteriores a su incorporación a la plataforma.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Jorge Salinas  | Emite la evidencia de calidad en minutos, a partir de los datos ya registrados, en lugar de armarla a mano | Emisión de certificado de calidad por orden de recuperación | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas, para entregar evidencia documentada al cliente (US35). Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo (US18). |
| Jorge Salinas  | Responde a una auditoría del cliente con evidencia exportable en lugar de con registros en papel | Exportación de historial de sesiones y certificados por periodo | Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente (US37). Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas, desviaciones y fallas, para revisar el resultado de la corrida (US36). |
| Rosa Miranda | Acepta el certificado de EdgeWatch como respaldo formal del trabajo del proveedor | Portal de consulta de certificados para el cliente, con cumplimiento por parámetro y sin exposición de valores crudos | Como ingeniera de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia (US41). |

<img src="assets/img/chapter-iii/impact-map-2.png" alt="Impact Mapping 2" width="80%">

### Business Goal 3 — Reducción del tiempo de diagnóstico de fallas

> **Reducir en al menos 40 % el tiempo promedio entre la detención de una celda HVOF y la identificación de la causa probable de la falla, en los clientes del plan Operator, dentro de los nueve meses posteriores a su incorporación.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Jorge Salinas | Recibe el caso de falla ya abierto con sus síntomas, en lugar de reconstruirlo desde los registros del PLC | Apertura automática de casos de falla a partir de indicadores del PLC | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte (US25). |
| Jorge Salinas | Sabe qué parte de la celda revisar antes de ir a la máquina | Diagnóstico asistido por reglas causa-efecto con identificación de parte sospechosa | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y la parte sospechosa (US26). Como supervisor de mantenimiento de máquina, deseo cargar el archivo de tags del PLC de una celda, para que el sistema proponga a qué parte y parámetro corresponde cada tag (US10). |
| Jorge Salinas | Registra la causa raíz confirmada para que el conocimiento no se pierda cuando cambie el personal | Confirmación de causa raíz y catálogo de reglas editable | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema (US27). Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto, para adaptar el diagnóstico a cada celda (US28). |
| Jorge Salinas | Interviene una parte antes de que provoque una parada mayor | Detección de patrones recurrentes y alertas críticas | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor (US29). Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente (US32). |

<img src="assets/img/chapter-iii/impact-map-3.png" alt="Impact Mapping 3" width="80%">

### Business Goal 4 — Adopción del segmento Asset Owner

> **Lograr que tres empresas mineras suscriban el plan Asset Owner y registren el retorno de campo de al menos el 60 % de sus componentes recuperados dentro de los dieciocho meses posteriores al lanzamiento.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Rosa Miranda | Registra el retorno de cada componente en la plataforma en lugar de en una hoja de cálculo propia | Registro de retorno de campo con evaluación automática contra el PCR | Como ingeniera de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR (US40). |
| Rosa Miranda | Ve en una sola vista todos los componentes recuperados de la mina, sin importar qué proveedor los trabajó | Vista consolidada multi-proveedor de componentes recuperados | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información (US39). |
| Rosa Miranda | Sustenta la renovación o el cambio de un proveedor con datos de cumplimiento de PCR en lugar de con percepción | Reporte de cumplimiento de PCR agrupado por proveedor, modelo y tipo | Como ingeniera de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos (US42). |
| Jorge Salinas | Analiza la sesión de origen de cada falla prematura reportada por la mina, en lugar de enterarse por un reclamo sin datos | Correlación automática de falla prematura con la sesión de rociado original | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento (US43). |
| Jorge Salinas | Reconoce en el Landing Page el valor de la vista consolidada y solicita el registro | Landing Page con sección y call-to-action para Asset Owner | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades (US46). |

<img src="assets/img/chapter-iii/impact-map-4.png" alt="Impact Mapping 4" width="80%">

### Síntesis

Los cuatro Business Goals se refuerzan entre sí. BG1 y BG4 miden la adopción de cada segmento; BG2 y BG3 miden el valor que cada segmento obtiene una vez adoptada la plataforma, y son a la vez los mecanismos que sostienen la renovación de las suscripciones. Las User Stories referenciadas en los cuatro mapas constituyen el núcleo del Product Backlog de la sección 3.3 y explican por qué encabezan su priorización.


## 3.3. Product Backlog

El Product Backlog reúne las 52 User Stories y 18 Technical Stories de la sección 3.1, estimadas y priorizadas. La estimación se realizó en Story Points mediante Planning Poker con la escala 1 / 2 / 3 / 5 / 8, tomando como referencia la historia US23 (finalización o aborto de sesión, 2 puntos) como unidad de comparación. La priorización responde al valor para el negocio y a los compromisos de entrega del curso, según los siguientes criterios:

1. **Landing Page primero.** Las historias del sitio web estático (E10) y su servicio externo asociado (TS18) encabezan el backlog porque constituyen el canal de captación de ambos segmentos y su primera versión debe estar desplegada en la entrega AV1.
2. **Cadena de valor core.** A continuación se ordenan las historias que permiten demostrar el flujo principal del negocio de extremo a extremo: registrar un componente y su orden de recuperación, configurar la celda, iniciar una sesión, recibir telemetría y detectar desviaciones. Sin esta cadena, ninguna otra funcionalidad tiene sentido para el usuario.
3. **Diferenciadores.** Siguen el mapeo automático de tags, el diagnóstico de fallas asistido, el certificado de calidad y el análisis de cumplimiento PCR para el Asset Owner, que sustentan las hipótesis H-05, H-07 y H-08 y el modelo de suscripción de ambos segmentos.
4. **Soporte.** Las alertas, la gestión de identidad y la facturación se ubican al final: son necesarias para operar la plataforma, pero no generan valor por sí mismas. Colocar autenticación o suscripciones al inicio del backlog sería un error de priorización, dado que el usuario no paga por iniciar sesión sino por trazar su proceso.

**Total estimado:** 271 Story Points.

Herramienta: Trello.  
URL pública del board: <https://trello.com/invite/b/6aa234c58be8ea8121c19b01/ATTIe3d8df7c2304b434249a2328489667aeE6F8F69E/edgewatch-product-backlog>

<img src="assets/img/chapter-iii/product-backlog.jpeg" alt="Tablero de Product Backlog en Trello" width="80%">

<img src="assets/img/chapter-iii/product-backlog-epics.png" alt="Épicas del Product Backlog en Trello" width="80%">

| # Orden | User Story Id | Título | Descripción | Story Points (1 / 2 / 3 / 5 / 8) |
|---|---|---|---|---|
| 1 | US44 | Conocer la propuesta de valor | Como visitante, deseo conocer el problema que resuelve EdgeWatch y sus beneficios desde la página principal, para decidir si la solución es relevante para mi organización. | 3 |
| 2 | US45 | Información para Recuperation Supplier | Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades. | 2 |
| 3 | US46 | Información para Asset Owner | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades. | 2 |
| 4 | US47 | Registro desde call-to-action segmentado | Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application. | 2 |
| 5 | US48 | Cambio de idioma | Como visitante, deseo cambiar el idioma del Landing Page entre inglés y español, para leer el contenido en el idioma de mi preferencia. | 3 |
| 6 | US50 | Acceso a Términos y Condiciones | Como visitante, deseo acceder a los Términos y Condiciones del servicio desde el pie de página, para conocer las reglas de uso y el tratamiento de la información antes de registrarme. | 1 |
| 7 | US49 | Suscripción al newsletter | Como visitante, deseo suscribirme al newsletter de WebRunners con mi correo electrónico, para recibir novedades sobre EdgeWatch y el sector. | 3 |
| 8 | TS18 | Suscripción al newsletter vía Mailchimp | Como developer, deseo consumir el endpoint POST /api/v1/newsletter/subscriptions, para registrar un correo en la audiencia de Mailchimp desde el Landing Page. | 3 |
| 9 | US13 | Registro de cliente | Como supervisor de operación, deseo registrar los clientes de mi organización con su razón social, RUC y sede, para vincular cada componente a su propietario. | 2 |
| 10 | US14 | Registro de componente recibido | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina y cliente, para identificarlo durante todo el proceso. | 3 |
| 11 | US15 | Registro de orden de recuperación | Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente. | 5 |
| 12 | US16 | Definición de PCR objetivo | Como ingeniero de calidad, deseo definir el PCR objetivo en horas por tipo y modelo de componente, para contar con el estándar contra el cual se evaluará el desempeño en campo. | 3 |
| 13 | TS07 | Registro de componente | Como developer, deseo consumir el endpoint POST /api/v1/components, para registrar un componente recibido del cliente. | 3 |
| 14 | TS08 | Registro de orden de recuperación | Como developer, deseo consumir el endpoint POST /api/v1/recuperations, para crear la orden de recuperación con su OF y WO vinculada a un componente. | 3 |
| 15 | US07 | Registro de celda HVOF | Como supervisor de mantenimiento de máquina, deseo registrar una celda HVOF con su código, fabricante y configuración del PLC, para que las sesiones y fallas se asocien a un equipo identificado. | 3 |
| 16 | US08 | Registro de partes de la celda | Como supervisor de mantenimiento de máquina, deseo registrar las partes que componen una celda (alimentador de polvo, tolva, spindle, ejes, colector de polvo, entre otras), para que el diagnóstico pueda atribuir fallas a una parte específica. | 3 |
| 17 | US09 | Configuración de rangos nominales | Como ingeniero de calidad, deseo configurar los rangos nominales de cada parámetro de proceso por celda, para que el sistema detecte desviaciones automáticamente. | 3 |
| 18 | TS03 | Registro de celda HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-cells, para registrar una celda con su configuración de PLC. | 3 |
| 19 | TS04 | Configuración de rangos nominales | Como developer, deseo consumir el endpoint PUT /api/v1/hvof-cells/{cellId}/nominal-ranges, para establecer los rangos nominales por parámetro de una celda. | 3 |
| 20 | US19 | Inicio de sesión de rociado | Como operador HVOF, deseo iniciar una sesión de rociado seleccionando la celda y la orden de recuperación, para que las lecturas del proceso se asocien al componente correcto. | 3 |
| 21 | US20 | Ingesta automática de lecturas | Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el gateway del PLC durante la sesión, para no depender de registros manuales. | 8 |
| 22 | US21 | Detección de parámetro fuera de rango | Como ingeniero de calidad, deseo que el sistema marque automáticamente cada lectura que salga del rango nominal de la celda, para identificar desviaciones sin supervisión manual. | 5 |
| 23 | US22 | Visualización de lecturas en vivo | Como operador HVOF, deseo ver los valores actuales de los parámetros durante la sesión, para reaccionar ante una desviación mientras la corrida está en curso. | 5 |
| 24 | US23 | Finalización o aborto de sesión | Como operador HVOF, deseo completar o abortar una sesión indicando el motivo, para dejar constancia del resultado de la corrida. | 2 |
| 25 | US24 | Historial de sesiones por celda | Como supervisor de operación, deseo consultar el historial de sesiones de una celda filtrando por fecha y orden de recuperación, para revisar corridas pasadas. | 3 |
| 26 | TS09 | Inicio de sesión de rociado | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions, para iniciar una sesión vinculada a una celda y una orden de recuperación. | 3 |
| 27 | TS10 | Ingesta de lecturas de telemetría | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions/{sessionId}/readings, para enviar lotes de lecturas del PLC a una sesión activa. | 8 |
| 28 | TS11 | Consulta de lecturas de una sesión | Como developer, deseo consumir el endpoint GET /api/v1/spray-sessions/{sessionId}/readings, para obtener las lecturas de una sesión y mostrarlas en la vista de monitoreo. | 3 |
| 29 | US52 | Recepción de telemetría desde gateway del PLC | Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un gateway externo conectado al PLC de la celda, para que el registro del proceso no dependa de intervención humana. | 5 |
| 30 | US10 | Carga de tags del PLC | Como supervisor de mantenimiento de máquina, deseo cargar el archivo de tags del PLC de una celda (CSV o JSON), para que el sistema proponga a qué parte y parámetro corresponde cada tag. | 8 |
| 31 | US11 | Confirmación de mapeo de tags | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir el mapeo propuesto para cada tag, para asegurar que las fallas se atribuyan a la parte correcta. | 5 |
| 32 | US12 | Cambio de estado de celda | Como supervisor de mantenimiento de máquina, deseo cambiar el estado de una celda (activa, en mantenimiento, fuera de servicio), para impedir que se inicien sesiones en un equipo no disponible. | 2 |
| 33 | TS05 | Importación de tags del PLC | Como developer, deseo consumir el endpoint POST /api/v1/hvof-cells/{cellId}/tag-imports, para cargar el archivo de tags y obtener las propuestas de mapeo. | 8 |
| 34 | TS06 | Confirmación de mapeo de tag | Como developer, deseo consumir el endpoint PUT /api/v1/hvof-cells/{cellId}/tag-mappings/{tagId}, para confirmar o corregir el mapeo de un tag. | 3 |
| 35 | US25 | Apertura automática de caso de falla | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte. | 8 |
| 36 | US26 | Diagnóstico asistido por reglas causa-efecto | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y la parte sospechosa. | 8 |
| 37 | US28 | Gestión del catálogo de reglas | Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto indicando parámetro disparador, condición, causa probable y parte sospechosa, para adaptar el diagnóstico a cada celda. | 5 |
| 38 | US27 | Confirmación de causa raíz | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema. | 3 |
| 39 | US30 | Consulta de casos de falla | Como supervisor de mantenimiento de máquina, deseo consultar los casos de falla filtrando por celda, parte, tipo y estado, para dar seguimiento a los pendientes. | 3 |
| 40 | US29 | Detección de patrón recurrente | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor. | 5 |
| 41 | TS12 | Consulta de casos de falla | Como developer, deseo consumir el endpoint GET /api/v1/fault-cases, para listar los casos de falla con filtros de celda, parte, tipo y estado. | 3 |
| 42 | TS13 | Confirmación de causa raíz | Como developer, deseo consumir el endpoint PATCH /api/v1/fault-cases/{faultCaseId}/root-cause, para registrar la causa raíz confirmada y la acción correctiva. | 2 |
| 43 | US18 | Cierre y entrega de orden | Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo. | 3 |
| 44 | US35 | Emisión de certificado de calidad | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas, para entregar evidencia documentada al cliente. | 8 |
| 45 | US36 | Reporte de sesión | Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas, desviaciones y fallas, para revisar el resultado de la corrida. | 3 |
| 46 | US17 | Consulta de historial de componente | Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente. | 5 |
| 47 | US37 | Exportación de evidencia para auditoría | Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente. | 5 |
| 48 | US38 | Reporte de frecuencia de fallas | Como supervisor de mantenimiento de máquina, deseo consultar la frecuencia de fallas por celda y por parte en un periodo, para priorizar las intervenciones. | 3 |
| 49 | TS14 | Emisión de certificado de calidad | Como developer, deseo consumir el endpoint POST /api/v1/recuperations/{recuperationId}/quality-certificate, para emitir el certificado de una orden cerrada. | 5 |
| 50 | US39 | Vista consolidada de componentes recuperados | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información. | 5 |
| 51 | US40 | Registro de retorno de campo | Como ingeniero de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR. | 5 |
| 52 | US41 | Consulta de certificado por el cliente | Como ingeniero de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia. | 3 |
| 53 | US42 | Cumplimiento de PCR por proveedor | Como ingeniero de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos. | 8 |
| 54 | US43 | Correlación de falla prematura con sesión de origen | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento. | 5 |
| 55 | TS15 | Registro de retorno de campo | Como developer, deseo consumir el endpoint POST /api/v1/components/{componentId}/field-returns, para registrar el retorno de un componente y su evaluación contra el PCR. | 3 |
| 56 | TS16 | Reporte de cumplimiento PCR | Como developer, deseo consumir el endpoint GET /api/v1/reports/pcr-compliance, para obtener la tasa de cumplimiento agrupada por proveedor, modelo o tipo de componente. | 5 |
| 57 | US31 | Alerta por parámetro fuera de rango | Como operador HVOF, deseo recibir una alerta en la plataforma cuando un parámetro salga de su rango nominal, para actuar mientras la corrida está en curso. | 5 |
| 58 | US32 | Alerta por falla crítica o patrón recurrente | Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente. | 3 |
| 59 | US33 | Preferencias de notificación | Como usuario de la plataforma, deseo configurar qué tipos de alerta recibo y por qué canal, para recibir únicamente lo relevante para mi rol. | 3 |
| 60 | US34 | Atención de alertas | Como usuario de la plataforma, deseo marcar una alerta como atendida, para distinguir las pendientes de las ya revisadas. | 2 |
| 61 | US51 | Entrega de alertas por correo electrónico | Como supervisor de mantenimiento de máquina, deseo recibir por correo electrónico las alertas críticas mediante el servicio externo Mailchimp, para enterarme sin estar frente a la plataforma. | 5 |
| 62 | TS17 | Consulta de alertas del usuario | Como developer, deseo consumir el endpoint GET /api/v1/alerts, para obtener las alertas dirigidas al usuario autenticado y su estado. | 3 |
| 63 | US01 | Registro de organización | Como administrador de una organización, deseo registrar mi organización indicando su tipo (Recuperation Supplier o Asset Owner), para habilitar el acceso de mi equipo a la plataforma. | 3 |
| 64 | US02 | Inicio de sesión | Como usuario registrado, deseo iniciar sesión con mis credenciales, para acceder a las funciones que corresponden a mi rol. | 3 |
| 65 | US03 | Asignación de roles | Como administrador de organización, deseo asignar roles a los usuarios de mi organización, para que cada uno acceda solo a las funciones que le corresponden. | 3 |
| 66 | US04 | Restricción de acceso por rol | Como administrador de organización, deseo que las funciones de la plataforma se restrinjan según el rol del usuario, para proteger la información de la organización. | 3 |
| 67 | TS01 | Registro de organización y administrador | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-up, para registrar una organización y su usuario administrador desde la Web Application. | 3 |
| 68 | TS02 | Autenticación de usuario | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-in, para obtener el token de acceso que autoriza las demás peticiones. | 3 |
| 69 | US05 | Selección de plan | Como administrador de organización, deseo seleccionar el plan correspondiente a mi tipo de organización (Operator o Asset Owner), para activar las capacidades de la plataforma. | 3 |
| 70 | US06 | Consulta y vigencia de suscripción | Como administrador de organización, deseo consultar el estado y la vigencia de mi suscripción, para anticipar su renovación. | 2 |


# Capítulo IV: Product Design

En este capítulo se plantea el diseño de la solución a partir de las User Stories y el Impact Map del Capítulo III: las guías de estilo, la arquitectura de información, el diseño UX/UI del Landing Page y de la Web Application, la arquitectura de software orientada al dominio con C4 Model, el diseño orientado a objetos y el diseño de la base de datos.

## 4.1. Style Guidelines.

### 4.1.1. General Style Guidelines.

**Identidad de marca**

| Atributo | Definición |
|---|---|
| Nombre de producto | EdgeWatch |
| Nombre de la startup | WebRunners |
| Tagline | *"El dato de su proceso, convertido en trazabilidad y diagnóstico."* |
| Personalidad de marca | Confiable · Preciso · Claro · Técnico sin ser frío |
| Territorio visual | Industrial-tecnológico: se apoya en la estética de sala de control y tablero de proceso, no en la estética "startup SaaS" genérica |

**Logotipo**

El logotipo combina un isotipo (aguja de medición/gauge que traza un arco, en referencia a la lectura continua de parámetros de proceso) con el logotype "EdgeWatch" en tipografía de marca. Reglas de uso:

| Regla | Especificación |
|---|---|
| Área de resguardo | Espacio libre mínimo alrededor del isotipo equivalente a la altura de la "E" del logotype |
| Tamaño mínimo digital | 24 px de alto |
| Versiones | Positiva (isotipo + texto en Navy `#0B2545` sobre fondo claro), negativa (blanco sobre fondo Navy o fotografía oscura), monocromática (para impresión de certificados en blanco y negro) |
| Usos no permitidos | No rotar, no aplicar degradados ajenos a la paleta, no distorsionar la proporción, no ubicar sobre fondos con contraste insuficiente (ver tabla de contraste en 4.1.2) |

**Paleta de colores**

La paleta reutiliza deliberadamente los colores ya empleados en el árbol de problemas del Capítulo I (sección 1.2.1) para los estados de causa/efecto, de modo que el mismo código cromático que se usó para diagnosticar el problema se convierte en el sistema de estados del producto que lo resuelve.

| Rol | Hex | Uso |
|---|---|---|
| Primario — Industrial Navy | `#0B2545` | Header, navegación, fondos de secciones destacadas, texto de marca |
| Primario oscuro | `#071A33` | Footer, secciones de máximo contraste |
| Secundario — Thermal Amber | `#FF7A00` | Botón primario / CTA, acentos, hover de enlaces |
| Acento — Data Teal | `#00B4D8` | Enlaces en cuerpo de texto, series de datos en gráficos de telemetría |
| Éxito / Nominal | `#2E7D32` (tinte `#C8E6C9`) | Parámetro dentro de rango, sesión sin desviaciones |
| Advertencia / Alerta | `#FFB300` (tinte `#FFECB3`) | Desviación detectada, estado "En revisión" |
| Crítico / Falla | `#C62828` (tinte `#EF9A9A`) | Parada de equipo, parámetro fuera de tolerancia, falla prematura en campo |
| Información / En proceso | `#1565C0` (tinte `#90CAF9`) | Sesión en curso, estado neutro informativo |
| Neutro 900 (texto) | `#1B1F27` | Texto principal |
| Neutro 600 (texto secundario) | `#5B6472` | Metadatos, etiquetas, texto de apoyo |
| Neutro 200 (bordes) | `#E2E6EB` | Bordes de tarjetas, separadores, tablas |
| Neutro 50 (fondo) | `#F5F7FA` | Fondo de página, fondo de tabla alternado |

**Tipografía**

| Uso | Familia | Justificación |
|---|---|---|
| Titulares (H1–H3) | Poppins (SemiBold/Bold) | Geométrica, técnica y confiada; funciona bien en tamaños grandes del Landing Page |
| Cuerpo e interfaz | Inter (Regular/Medium) | Alta legibilidad en tamaños pequeños, óptima para tablas densas de la Web Application |
| Valores numéricos y de proceso | JetBrains Mono | Alinea dígitos en columnas de telemetría y códigos (OF, WO, tags de parámetro) |

Escala tipográfica (tamaño/interlineado en px): H1 40/48 · H2 32/40 · H3 24/32 · H4 20/28 · Body Large 18/28 · Body 16/24 · Small 14/20 · Micro 12/16.

**Iconografía**

Set de íconos de línea, grilla de 24×24 px, trazo de 2 px con puntas redondeadas (estilo consistente con bibliotecas como Phosphor Icons, peso *regular*). Variante rellena reservada exclusivamente para indicar estado activo/seleccionado, nunca para decoración.

**Fotografía e imágenes**

Fotografía real de planta, cabina HVOF y componentes recubiertos (no stock genérico de oficinas). Tratamiento dúotono Navy `#0B2545` / Amber `#FF7A00` en imágenes de héroe, y overlay Navy al 60 % sobre fotografía de planta cuando lleva texto superpuesto, para garantizar contraste legible.

**Voz y tono**

Directa, técnica-accesible y basada en evidencia: el copy prioriza métricas concretas (tiempo de diagnóstico, % de OF con certificado emitido) frente a adjetivos vacíos ("innovador", "revolucionario"). Se conserva el ubiquitous language del dominio (OF, WO, PCR, sesión de rociado) en lugar de traducirlo o genericarlo, tanto en el Landing Page como en la Web Application, para que el vocabulario de venta sea el mismo que el vocabulario de uso.

El tono se define según las cuatro dimensiones de tono de voz de Nielsen Norman Group:

| Dimensión | Posición de EdgeWatch | Sustento |
|---|---|---|
| Divertido / Serio | Serio | El producto acompaña decisiones de calidad y paradas de equipo con impacto económico alto. |
| Formal / Casual | Formal, sin rigidez | Los usuarios son profesionales técnicos que se comunican con clientes mineros y auditores. |
| Respetuoso / Irreverente | Respetuoso | El producto respalda el trabajo del especialista; no lo cuestiona ni lo ridiculiza. |
| Entusiasta / Sereno | Sereno | Las alertas y diagnósticos deben transmitir control y claridad, no urgencia exagerada. |

### 4.1.2. Web Style Guidelines.

**Sistema de grid y espaciado**

| Propiedad | Valor |
|---|---|
| Columnas | 12 |
| Gutter | 24 px |
| Margen lateral | 24 px (mobile) / 64 px (desktop) |
| Ancho máximo de contenido | 1280 px |
| Unidad base de espaciado | 8 px (escala: 4·8·16·24·32·48·64·96) |

**Breakpoints**

| Nombre | Ancho | Uso principal |
|---|---|---|
| sm | 375 px | Consulta móvil de alertas (Operador, Jefe de Mantenimiento en planta) |
| md | 768 px | Tablet en taller |
| lg | 1024 px | Web Application en escritorio |
| xl | 1280 px | Landing Page y dashboards |
| xxl | 1440 px+ | Monitores de sala de control |

**Componentes**

| Componente | Especificación |
|---|---|
| Botón primario | Fondo `#FF7A00`, texto blanco, radio 6 px; hover oscurece 10 %; disabled en Neutro 200/600; estado *loading* con spinner y bloqueo de doble envío |
| Botón secundario | Borde `#0B2545` 1.5 px, fondo transparente, texto `#0B2545` |
| Badge de estado | Píldora con ícono + etiqueta, nunca solo color: **Nominal** (verde), **Alerta** (ámbar), **Crítico** (rojo), **En sesión** (azul info), **Cerrado** (gris) |
| Tarjeta (Session Card, Alert Card, KPI Card) | Radio 8 px, borde `#E2E6EB` 1 px, sombra sutil en hover, encabezado con el badge de estado |
| Formularios | Etiqueta encima del campo, texto de 16 px (evita zoom automático en iOS), validación inline en rojo crítico bajo el campo, asterisco para campos obligatorios |
| Tablas de datos | Encabezado *sticky*, filas alternadas sobre Neutro 50, columnas numéricas en JetBrains Mono alineadas a la derecha |
| Navegación | Top nav *sticky* con fondo transparente que pasa a sólido al hacer scroll (Landing Page); sidebar colapsable agrupado por módulo (Web Application) |
| Gráficos de telemetría | Línea/área con banda sombreada representando el rango nominal configurado; el trazo cambia de color (verde→ámbar→rojo) al cruzar el umbral |

**Accesibilidad**

Cumplimiento WCAG 2.1 nivel AA: contraste mínimo 4.5:1 en texto de cuerpo y 3:1 en texto grande/íconos; área táctil mínima de 44×44 px; foco de teclado visible con contorno ámbar de 2 px; **el estado de un parámetro o alerta nunca se comunica solo por color**, siempre se acompaña de ícono y etiqueta textual, dado que parte de la audiencia opera en condiciones de iluminación de planta industrial y puede incluir usuarios con daltonismo.

**Motion**

Transiciones de 150–200 ms *ease-out* para hover, menús y acordeones. Las alertas críticas se muestran de forma **instantánea, sin animación de entrada**, dado que retrasar la percepción de una desviación de proceso por una transición decorativa contradice el propósito del producto. Se respeta `prefers-reduced-motion`.

## 4.2. Information Architecture.

### 4.2.1. Organization Systems.

EdgeWatch adopta un esquema **híbrido**, distinto para cada superficie porque atienden objetivos distintos:

| Superficie | Esquema de organización | Justificación |
|---|---|---|
| Landing Page | Por tema (topic-based), estructura tipo hub-and-spoke de una sola página con anclas | El visitante no conoce aún el producto; necesita recorrer Problema → Solución → Cómo funciona → Segmento propio → Contacto en un flujo lineal de persuasión |
| Web Application | Por tarea (task-based), agrupado por módulo funcional (Sesiones, Alertas, Diagnóstico, Certificados, PCR) | El usuario ya conoce el dominio y llega con una tarea concreta (ver 2.3.2 User Task Matrix); necesita llegar directo al módulo, no explorar |
| Historial de sesiones y telemetría | Cronológico, con filtro por OF/WO/cliente/equipo | Las lecturas de proceso son intrínsecamente temporales y se auditan por fecha de ejecución |
| Catálogo de reglas causa-efecto y componentes de máquina | Jerárquico (Equipo → Componente → Regla) | Refleja la estructura física real del equipo HVOF, consistente con el Ubiquitous Language |

**Organización visual del contenido**

| Tipo de organización | Dónde se aplica | Justificación |
|---|---|---|
| Jerárquica (visual hierarchy) | Secciones del Landing Page y vistas de la Web Application (título, indicadores KPI, tabla de detalle) | Guía la lectura de lo más importante (propuesta de valor, estado actual) a lo más detallado |
| Secuencial (step-by-step) | Registro de organización por pasos, inicio de una sesión de rociado y sección "Cómo funciona" del Landing Page | Son tareas con un orden obligatorio que el usuario debe completar paso a paso |
| Matricial | Tablas de sesiones, alertas, certificados y comparativo de planes | Permiten comparar varios registros según varios atributos a la vez (estado, equipo, fecha) |

**Esquemas de categorización**

| Esquema | Dónde se aplica |
|---|---|
| Por tópicos | Secciones del Landing Page (Problema, Solución, Segmentos, Planes, FAQ) y módulos de la Web Application |
| Según audiencia | Secciones del Landing Page para Recuperation Supplier y Asset Owner, y opciones de menú según el tipo de organización y el rol del usuario |
| Cronológico | Historial de sesiones, lecturas de telemetría, alertas y reportes |
| Alfabético | Listados de clientes, equipos y usuarios |

**Mapa del sitio**

```mermaid
graph TD
LP["Landing Page"] --> LP1["#problema"]
LP --> LP2["#solucion"]
LP --> LP3["#como-funciona"]
LP --> LP4["#segmentos"]
LP --> LP5["#nosotros"]
LP --> LP6["Formulario de contacto / Solicitar demo"]

LP6 --> AUTH["Login / Registro"]
AUTH --> DASH["Dashboard"]

DASH --> SES["Sesiones de Rociado"]
DASH --> ALE["Alertas"]
DASH --> DIA["Diagnóstico"]
DASH --> CERT["Certificados de Calidad"]
DASH --> PCR["Desempeño en Campo / PCR"]
DASH --> REP["Reportes de Tasa de Falla"]
DASH --> ADM["Configuración: Equipos y Rangos Nominales"]

SES --> SESDET["Detalle de Sesión"]
SESDET --> ALEDET["Alertas de la Sesión"]
ALEDET --> DIADET["Diagnóstico Asistido"]
SESDET --> CERTGEN["Emitir Certificado"]
PCR --> PCRDET["Comparativo Real vs. PCR"]
```

### 4.2.2. Labeling Systems.

| Etiqueta en interfaz | Término de dominio | Justificación |
|---|---|---|
| Sesiones | Sesión de rociado | Término usado por Rosa y Jorge en las entrevistas; "proceso" o "trabajo" sería ambiguo |
| OF | Orden de Fabricación | Se mantiene el acrónimo tal como lo usa la organización cliente, no se expande en la interfaz cotidiana |
| WO | Work Order / Orden de Trabajo | Idem; convive con OF porque ambos códigos son consultados en simultáneo |
| Alertas | Desviación de parámetro / Falla de equipo | "Notificaciones" se descarta por ser un término genérico de producto SaaS, no del dominio |
| Diagnóstico | Componente de máquina sospechoso | Se prioriza el resultado ("qué componente mirar") sobre el mecanismo ("regla causa-efecto") en la etiqueta visible al usuario |
| Certificado de Calidad | Evidencia documentada de proceso dentro de tolerancia | Coincide textualmente con lo que Rosa debe "sustentar ante el cliente" (Journey Map 1) |
| PCR | Planned Component Replacement | Se mantiene en inglés/acrónimo porque así lo usa la industria minera peruana en los contratos |
| Rangos Nominales | Umbral por parámetro y equipo | Evita el término genérico "configuración" |

### 4.2.3. SEO Tags and Meta Tags

Las siguientes etiquetas se asignan en las páginas principales de cada producto. Ambos incluyen como mínimo Title y los Meta Tags Description, Keywords y Author.

**Landing Page**

```html
<title>EdgeWatch | Trazabilidad y diagnóstico de procesos HVOF en tiempo real</title>
<meta name="description" content="Plataforma que convierte la telemetría de su cabina HVOF en trazabilidad OF/WO, alertas en tiempo real, diagnóstico por componente y evidencia de calidad para sus clientes mineros.">
<meta name="keywords" content="monitoreo HVOF, trazabilidad recubrimiento térmico, software mantenimiento minero, PCR componentes, diagnóstico de fallas industrial, certificado de calidad recubrimiento">
<meta name="author" content="WebRunners">
<link rel="canonical" href="https://edgewatch.pe/">

<meta property="og:type" content="website">
<meta property="og:site_name" content="EdgeWatch">
<meta property="og:title" content="EdgeWatch | Trazabilidad y diagnóstico de procesos HVOF en tiempo real">
<meta property="og:description" content="De la telemetría del PLC a la evidencia de calidad: trazabilidad, alertas y diagnóstico para servicios de recubrimiento HVOF.">
<meta property="og:image" content="https://edgewatch.pe/assets/og/edgewatch-cover.jpg">
<meta property="og:locale" content="es_PE">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="EdgeWatch | Trazabilidad y diagnóstico HVOF">
<meta name="twitter:description" content="Convierta la telemetría de su cabina HVOF en trazabilidad, alertas y diagnóstico accionable.">

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "EdgeWatch",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "offers": {
    "@type": "Offer",
    "priceCurrency": "PEN",
    "price": "Consultar"
  },
  "provider": {
    "@type": "Organization",
    "name": "WebRunners"
  }
}
</script>
```

Cada ancla de sección (`#problema`, `#solucion`, `#segmentos`) se refleja como *heading* semántico (`h2`) para reforzar la indexación temática, y las imágenes del héroe y de segmentos incluyen atributo `alt` descriptivo (p. ej. `alt="Cabina de recubrimiento HVOF con sensores conectados a EdgeWatch"`) en lugar de texto vacío.

**Web Application**

La Web Application es de acceso autenticado, por lo que sus páginas no se indexan; el título de la pestaña se actualiza en cada vista con el formato `EdgeWatch - <vista>` (por ejemplo, `EdgeWatch - Spray Sessions`).

```html
<title>EdgeWatch</title>
<meta name="description" content="EdgeWatch Web Application: monitoreo de sesiones de rociado HVOF, rangos nominales por receta, alertas y trazabilidad de órdenes de recuperación.">
<meta name="keywords" content="EdgeWatch, HVOF, sesión de rociado, telemetría, trazabilidad, rangos nominales, recubrimiento térmico">
<meta name="author" content="WebRunners">
<meta name="robots" content="noindex, nofollow">
```

### 4.2.4. Searching Systems.

| Superficie | Sistema de búsqueda | Detalle |
|---|---|---|
| Landing Page | No aplica | Sitio de una sola página con navegación por anclas; el volumen de contenido no justifica un buscador interno |
| Web Application — Sesiones/OF/WO | Búsqueda con autocompletado | Campo único que resuelve por código de OF, código de WO, cliente o tag de equipo, con sugerencias mientras se escribe |
| Web Application — Historial | Filtros facetados combinables | Estado (Nominal / Alerta / Crítico / Cerrado), rango de fechas, cliente, modelo de componente, equipo |
| Web Application — Catálogo de fallas | Filtro jerárquico | Por equipo → componente de máquina → código de falla |
| General | Filtros guardados | El usuario recurrente (Rosa, Jorge) puede guardar una combinación de filtros usada con frecuencia (p. ej. "Mis OF abiertas") |

### 4.2.5. Navigation Systems.

| Tipo | Ubicación | Contenido |
|---|---|---|
| Global | Top nav del Landing Page | Producto · Cómo funciona · Segmentos · Nosotros · **Solicitar demo** (CTA destacado) |
| Global | Sidebar de la Web Application | Dashboard · Sesiones · Alertas · Diagnóstico · Certificados · PCR · Reportes · Configuración, agrupados por frecuencia de uso según la User Task Matrix (2.3.2) |
| Local / contextual | Breadcrumb dentro de un módulo | `Cliente > OF > WO > Sesión`, permite retroceder sin perder el contexto del caso que se está resolviendo |
| Contextual | Panel de alerta activa | Enlace directo "Ver diagnóstico sugerido" que salta del módulo de Alertas al de Diagnóstico sin pasar por el dashboard |
| Suplementaria | Footer del Landing Page | Mapa de enlaces, política de privacidad y confidencialidad de datos de proceso (mitigación de amenaza descrita en 2.1.2), datos de contacto, enlaces a redes |
| De cortesía | Ambas superficies | Botón "volver arriba" en el Landing Page; acceso a ayuda contextual (?) junto a campos técnicos poco frecuentes en la Web Application |

## 4.3. Landing Page UI Design.

El diseño del Landing Page traduce las decisiones de la arquitectura de información (4.2) en una página única organizada por tópicos, que guía al visitante en un recorrido de persuasión: problema, solución, segmento propio, funcionamiento, prueba social, planes y preguntas frecuentes. Cada segmento objetivo cuenta con una sección propia y un call-to-action que lo dirige a la Web Application.

### 4.3.1. Landing Page Wireframe.

<img src="assets/img/chapter-iv/Wireframes.png" alt="Wireframe de EdgeWatch" width="80%">

El wireframe define la estructura del Landing Page para Desktop Web Browser:

- **Header** con el logotipo, navegación por anclas (Producto, Cómo funciona, Planes, Nosotros) y el call-to-action "Solicitar demo" destacado a la derecha.
- **Hero** con el titular "Deje de perseguir el dato que su propio equipo ya genera", un subtítulo y dos acciones jerarquizadas: una primaria ("Solicitar demo") y una secundaria ("Ver cómo funciona").
- **Problema** ("El costo del diagnóstico a ciegas") y **Solución** ("De datos aislados a decisiones predictivas"), presentados como bloques de indicadores para lectura rápida.
- **Secciones por segmento**: "Trazabilidad y diagnóstico para su servicio de recubrimiento" (Recuperation Supplier) y "Vista consolidada del desempeño de sus proveedores" (Asset Owner), cada una con su propio botón de acción.
- **Cómo funciona**, **testimonios de clientes**, **alertas críticas**, **planes** por segmento, **preguntas frecuentes** en acordeón y **footer** con enlaces agrupados en columnas.

La alternancia entre imagen y texto, el espacio en blanco entre secciones y la repetición del call-to-action aplican los principios de jerarquía visual, ritmo y proximidad. La navegación por anclas y la sección propia de cada segmento responden al sistema de organización por tópicos y según audiencia definido en 4.2.1.

### 4.3.2. Landing Page Mock-up.

<img src="assets/img/chapter-iv/Landing.png" alt="Mock-up del Landing Page de EdgeWatch" width="80%">

El mock-up aplica el Design System de 4.1 sobre la estructura del wireframe:

- **Color.** El azul navy de marca se usa en el hero, en "Cómo funciona" y en "Planes" para separar los bloques de contenido; el ámbar se reserva para los indicadores del problema y las acciones.
- **Tipografía.** Los titulares usan una tipografía geométrica de alto peso y el cuerpo, una tipografía de alta legibilidad.
- **Iconografía.** Íconos de línea consistentes identifican cada capacidad de la solución (trazabilidad, alertas, diagnóstico, certificados, desempeño en campo y reportes).
- **Planes.** Las tarjetas diferencian Recuperation Supplier y Asset Owner, cada una con su call-to-action hacia el registro en la Web Application.

En diseño inclusivo, el contraste entre texto y fondo cumple con WCAG 2.1 AA, los íconos acompañan siempre a una etiqueta de texto y el idioma puede cambiarse entre inglés y español.

## 4.4. Web Applications UX/UI Design.

En esta sección se presenta la propuesta visual y de interacción de la Web Application de EdgeWatch, desde los wireframes de baja fidelidad hasta los mock-ups, junto con los Wireflows y User Flows de los principales User goals de cada User Persona.

### 4.4.1. Web Applications Wireframes.

Los wireframes definen una estructura común para todas las vistas de la Web Application:

- **Sidebar** a la izquierda con los módulos agrupados por tarea: Dashboard, Sesiones, Alertas, Diagnósticos, Certificaciones, PCR, Reportes y Configuración.
- **Barra superior** con un buscador global (equipo, orden de trabajo o certificado), notificaciones y el perfil del usuario.
- **Área de contenido** con breadcrumb, título de la vista y acción principal (por ejemplo, "Nueva sesión" o "Generar reporte").

Cada vista sigue una jerarquía visual constante: primero tarjetas con indicadores clave (sesiones activas, alertas críticas, certificados por vencer) y luego una tabla de detalle con su estado en forma de etiqueta. Las vistas presentadas son Sesiones, Alertas (con pestañas por severidad), Diagnósticos, Certificaciones, Reportes (con filtros por tipo y periodo), PCR y Configuración (con pestañas de Perfil, Notificaciones, Usuarios e Integraciones). Esta estructura aplica el sistema de organización por tarea y el sistema de navegación global y contextual definidos en 4.2.

<img src="assets/img/chapter-iv/wireframe-1.png" alt="Wireframe 1 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-2.png" alt="Wireframe 2 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-3.png" alt="Wireframe 3 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-4.png" alt="Wireframe 4 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-5.png" alt="Wireframe 5 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-6.png" alt="Wireframe 6 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/wireframe-7.png" alt="Wireframe 7 de la Web Application" width="80%">

### 4.4.2. Web Applications Wireflow Diagrams.

Se elaboró un Wireflow por cada User goal principal de los User Personas, cubriendo el acceso a la plataforma, la operación de la celda, la emisión de evidencia y el seguimiento del desempeño en campo. Cada paso representa una vista de la Web Application y cada flecha, la interacción que lleva a la siguiente.

**A. Onboarding y acceso**

*User goal:* como administrador de una organización, quiero registrarme desde el Landing Page y acceder a la Web Application para empezar a usar EdgeWatch.

```mermaid
flowchart LR
classDef pantalla fill:#90CAF9,stroke:#1565C0,color:#000000
classDef accion fill:#FFECB3,stroke:#FF7A00,color:#000000

LP["Landing Page\n#segmentos"]:::pantalla -->|"click CTA segmentado (US47)"| REG["Auth / Registro\n(datos + tipo de org.)"]:::pantalla
REG -->|"submit (US01)"| PLAN["Selección de plan\n(US05)"]:::pantalla
PLAN -->|"confirmar plan"| LOGIN["Auth / Login\n(US02)"]:::pantalla
LOGIN -->|"credenciales válidas"| DASH["Dashboard"]:::pantalla
LOGIN -.->|"credenciales inválidas"| LOGIN
```

El visitante parte de la sección de su segmento en el Landing Page y, mediante el call-to-action segmentado, llega al registro con el tipo de organización ya identificado. Tras registrar la organización elige el plan que corresponde a su tipo y luego inicia sesión. Si las credenciales son válidas llega al Dashboard; si no lo son, permanece en el inicio de sesión con el mensaje de error.

**B. Cadena de valor core: de la celda a la sesión de rociado**

*User goal:* como operador HVOF, quiero ejecutar una sesión de rociado sobre una celda configurada y reaccionar ante una desviación para que el recubrimiento quede dentro de especificación.

```mermaid
flowchart LR
classDef pantalla fill:#90CAF9,stroke:#1565C0,color:#000000

CONF["Configuración\nCelda + Rangos (US07-US09)"]:::pantalla -->|"celda activa"| SESLIST["Sesiones\nListado"]:::pantalla
SESLIST -->|"+ Iniciar sesión (US19)"| SESMON["Sesión\nMonitoreo en vivo (US22)"]:::pantalla
SESMON -->|"lectura fuera de rango (US21)"| ALERTA["Alertas\n(US31)"]:::pantalla
ALERTA -->|"Ver diagnóstico"| DIAG["Diagnóstico\nCaso de falla (US25-US26)"]:::pantalla
DIAG -->|"Confirmar causa raíz (US27)"| SESMON
SESMON -->|"Finalizar / Abortar (US23)"| SESLIST
```

Con la celda y sus rangos nominales configurados, el operador inicia una sesión desde el listado de sesiones y pasa al monitoreo en vivo. Si una lectura sale de rango, se genera una alerta desde la cual se abre el diagnóstico del caso de falla; al confirmar la causa raíz, el operador vuelve al monitoreo. Al terminar la corrida finaliza o aborta la sesión y regresa al listado.

**C. Evidencia y trazabilidad**

*User goal:* como Ingeniero de Calidad, quiero emitir y entregar la evidencia de calidad de una orden de recuperación para sustentar el trabajo ante el cliente minero.

```mermaid
flowchart LR
classDef pantalla fill:#90CAF9,stroke:#1565C0,color:#000000

SESLIST2["Sesiones\nListado"]:::pantalla -->|"Cerrar orden (US18)"| HIST["Historial de Componente\nLínea de tiempo"]:::pantalla
HIST -->|"Emitir certificado (US35)"| CERT["Certificado de Calidad\nemitido"]:::pantalla
CERT -->|"Exportar (US37)"| EXP["Descarga CSV/PDF"]:::pantalla
CERT -->|"Consulta del cliente (US41)"| PORTAL["Portal de Certificados\n(vista Asset Owner)"]:::pantalla
```

Desde el listado de sesiones, el Ingeniero de Calidad cierra la orden y consulta la línea de tiempo del componente. Desde ella emite el certificado de calidad, que puede exportar en CSV o PDF o dejar disponible para que el cliente lo consulte en el portal de certificados.

**D. Desempeño en campo (Asset Owner)**

*User goal:* como Ingeniero de Confiabilidad de la empresa minera, quiero registrar el retorno de un componente y compararlo con su PCR para evaluar el desempeño del proveedor.

```mermaid
flowchart LR
classDef pantalla fill:#90CAF9,stroke:#1565C0,color:#000000

CONSOL["Vista Consolidada\nComponentes (US39)"]:::pantalla -->|"+ Registrar retorno (US40)"| RETORNO["Registro de Retorno\nde Campo"]:::pantalla
RETORNO -->|"horómetro < PCR"| ORIGEN["Sesión de Origen\n(US43)"]:::pantalla
RETORNO -->|"horómetro >= PCR"| PCRCOMP["Comparativo\nReal vs. PCR (US42)"]:::pantalla
ORIGEN --> PCRCOMP
```

Desde la vista consolidada de componentes, el usuario registra el retorno de campo con el horómetro alcanzado. Si el horómetro es menor al PCR objetivo, revisa la sesión de rociado de origen para identificar la causa; en ambos casos llega al comparativo entre el desempeño real y el PCR.

### 4.4.3. Web Applications Mock-ups.

Los mock-ups aplican el Design System de 4.1 sobre la estructura de los wireframes. El sidebar usa el azul navy de marca con el módulo activo resaltado. La acción principal de cada vista usa el color primario. Los estados se muestran como etiquetas de color semántico, siempre acompañadas de texto: verde para "Completada" o "Resuelta", azul para "En curso" o "Nueva", ámbar para "Reconocida" y rojo para "Crítica". Las variaciones de los indicadores usan flechas y color para indicar mejora o deterioro. En diseño inclusivo, el estado nunca depende solo del color, los íconos del sidebar acompañan a una etiqueta de texto y el contraste cumple con WCAG 2.1 AA.

<img src="assets/img/chapter-iv/mockup-1.png" alt="Mock-up 1 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-2.png" alt="Mock-up 2 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-3.png" alt="Mock-up 3 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-4.png" alt="Mock-up 4 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-5.png" alt="Mock-up 5 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-6.png" alt="Mock-up 6 de la Web Application" width="80%">

<img src="assets/img/chapter-iv/mockup-7.png" alt="Mock-up 7 de la Web Application" width="80%">

### 4.4.4. Web Applications User Flow Diagrams.

Los User Flows se derivan de los Wireflows y de los User Journey Maps, e incluyen la ruta esperada (happy path) y las rutas alternativas (unhappy paths) de cada User goal.

**Flujo 1 — Rosa Miranda (Ingeniero de Calidad): sustentar ante el cliente minero que un lote fue recubierto dentro de tolerancias** *(Journey Map 1, 2.3.3)*

*User goal:* sustentar ante el cliente minero que un lote fue recubierto dentro de tolerancias.

```mermaid
flowchart TD
Start(["Cliente minero cuestiona\nla calidad de un lote"]) --> Buscar["Buscar componente\npor N° de serie / OF / WO"]
Buscar --> Existe{"¿Componente\nregistrado en\nEdgeWatch?"}
Existe -- "No" --> Manual["Reconstruir evidencia\nmanualmente (proceso actual)"]
Existe -- "Sí" --> Timeline["Abrir línea de tiempo\ndel componente"]
Timeline --> Dentro{"¿Sesión dentro\nde rango nominal?"}
Dentro -- "Sí" --> Certificado["Emitir / recuperar\ncertificado de calidad"]
Dentro -- "No" --> Revisar["Revisar desviaciones\nregistradas en la sesión"]
Certificado --> Entregar(["Entregar evidencia\nal cliente minero"])
Revisar --> Entregar
```

**Happy path:** Rosa busca el componente por número de serie, OF o WO, abre su línea de tiempo, comprueba que la sesión estuvo dentro del rango nominal y emite o recupera el certificado de calidad para entregarlo al cliente. **Unhappy paths:** si el componente no está registrado en EdgeWatch, debe reconstruir la evidencia manualmente; si la sesión tuvo lecturas fuera de rango, revisa las desviaciones registradas antes de entregar la evidencia con su justificación.

**Flujo 2 — Jorge Salinas (Jefe de Mantenimiento): diagnosticar una parada no programada** *(Journey Map 2, 2.3.3)*

*User goal:* diagnosticar la causa de una parada no programada del equipo HVOF.

```mermaid
flowchart TD
Start(["Operador reporta\nparada del equipo"]) --> Alerta["Abrir Alertas /\nCaso de falla abierto"]
Alerta --> Recurrente{"¿Patrón\nrecurrente\ndetectado?"}
Recurrente -- "Sí" --> Priorizar["Priorizar intervención\nde la parte señalada"]
Recurrente -- "No" --> Ver["Ver causa probable\ny parte sospechosa sugerida"]
Ver --> Correcta{"¿Causa\nsugerida es\ncorrecta?"}
Correcta -- "Sí" --> Confirmar["Confirmar causa raíz\ny acción correctiva"]
Correcta -- "No" --> Corregir["Corregir causa raíz\nmanualmente"]
Priorizar --> Confirmar
Confirmar --> Fin(["Equipo reparado,\nconocimiento documentado"])
Corregir --> Fin
```

**Happy path:** ante el reporte de parada, Jorge abre el caso de falla, revisa la causa probable y la parte sospechosa sugerida y, si es correcta, confirma la causa raíz y la acción correctiva. **Unhappy paths:** si existe un patrón recurrente, prioriza la intervención de la parte señalada; si la causa sugerida no es correcta, la corrige manualmente. En todos los casos el conocimiento queda documentado.

**Flujo 3 — Operador HVOF: iniciar y monitorear una sesión de rociado**

*User goal:* ejecutar una corrida de rociado manteniendo los parámetros dentro del rango nominal.

```mermaid
flowchart TD
Start(["Inicia turno\nen cabina de rociado"]) --> Seleccion["Seleccionar celda\ny orden de recuperación"]
Seleccion --> Iniciar["Iniciar sesión (US19)"]
Iniciar --> Monitorear["Observar parámetros\nen vivo (US22)"]
Monitorear --> Desviacion{"¿Parámetro\nfuera de rango?"}
Desviacion -- "Sí" --> Alertado["Recibir alerta\ninstantánea (US31)"]
Alertado --> Ajustar["Ajustar proceso\no reportar a mantenimiento"]
Ajustar --> Monitorear
Desviacion -- "No" --> Continuar["Continuar corrida"]
Continuar --> Termino{"¿Corrida\ncompleta?"}
Termino -- "No" --> Monitorear
Termino -- "Sí" --> Finalizar["Finalizar sesión (US23)"]
Finalizar --> Fin(["Sesión registrada"])
```

**Happy path:** el operador selecciona la celda y la orden de recuperación, inicia la sesión, observa los parámetros en vivo y, al completar la corrida sin desviaciones, finaliza la sesión. **Unhappy path:** si un parámetro sale de rango recibe una alerta, ajusta el proceso o reporta a mantenimiento y vuelve al monitoreo hasta completar la corrida.

**Flujo 4 — Ingeniero de Confiabilidad (Asset Owner): evaluar cumplimiento de PCR de un proveedor**

*User goal:* evaluar si los componentes recuperados por un proveedor cumplen su PCR.

```mermaid
flowchart TD
Start(["Componente retorna\ndesde mina"]) --> Registrar["Registrar retorno de campo\ncon horómetro alcanzado (US40)"]
Registrar --> Cumple{"¿Horómetro >=\nPCR objetivo?"}
Cumple -- "Sí" --> OK["Marcar como\ndesempeño conforme"]
Cumple -- "No" --> Prematura["Falla prematura:\nver sesión de origen (US43)"]
Prematura --> Origen{"¿Origen en el\nproceso de recubrimiento?"}
Origen -- "Sí" --> Reclamo["Sustentar reclamo\nal proveedor con evidencia"]
Origen -- "No" --> Descartar["Descartar responsabilidad\ndel proveedor"]
OK --> Reporte["Consultar tasa de\ncumplimiento por proveedor (US42)"]
Reclamo --> Reporte
Descartar --> Reporte
Reporte --> Fin(["Decisión de renovación\no cambio de contrato"])
```

**Happy path:** el ingeniero registra el retorno del componente con el horómetro alcanzado; si cumple el PCR, lo marca como conforme y consulta la tasa de cumplimiento del proveedor. **Unhappy paths:** si el componente falló antes del PCR, revisa la sesión de origen; si el origen está en el recubrimiento, sustenta el reclamo con evidencia y, si no, descarta la responsabilidad del proveedor. Todos los caminos terminan en la decisión de renovación o cambio de contrato.

## 4.5. Web Applications Prototyping.

El prototipo de la Web Application se construyó directamente sobre la implementación en Vue 3 conectada a la REST API, de modo que cada flujo mostrado corresponde a una vista funcional y no a una maqueta estática. El recorrido parte de los mock-ups de 4.4.3 y sigue los User Flow Diagrams de 4.4.4: registro e inicio de sesión de la organización, dashboard de operaciones, puesta en marcha (Quick Start) que aprovisiona la planta demo e inicia una sesión de rociado, monitoreo en vivo con lecturas clasificadas por banda y gráficos de tendencia, análisis de sesión, casos de falla con causa probable y acción recomendada, y constructor de plantillas con generación del certificado de calidad en PDF.

El recorrido narrado del prototipo, para ambos segmentos objetivo, se encuentra en el video About-the-Product (5.4):

| Campo | Información |
|---|---|
| **Video del prototipo** | <https://youtu.be/1fi9g1XMNAI> |
| **Aplicación desplegada** | <https://edgewatch-webapp-gmbcexdpe0e8a2gv.eastus-01.azurewebsites.net> |
| **Flujos cubiertos** | Sign up / Sign in · Dashboard · Quick Start · Equipos y recetas · Clientes, componentes y órdenes · Sesión en vivo y análisis · Casos y reglas de falla · Plantillas y reportes PDF · Usuarios y roles |

## 4.6. Domain-Driven Software Architecture.

En esta sección el equipo parte de los resultados del Big Picture EventStorming (2.4) y los profundiza desde la perspectiva de Domain-Driven Design para identificar bounded contexts, aggregates, events, commands y policies. A continuación se representa la arquitectura de la solución con C4 Model en sus niveles de Context, Container y Component.

### 4.6.1. Design-Level Event Storming.

En la sesión de Design-Level EventStorming el equipo tomó los eventos ordenados en el Big Picture EventStorming y, para cada flujo principal, identificó el command que dispara cada event, el aggregate que lo procesa, las policies que encadenan unos events con otros, los sistemas externos y los read models que consumen los usuarios. Los elementos se agruparon en cinco bounded contexts del core del negocio: Gestión de Sesión y Telemetría, Alertas y Desviaciones, Diagnóstico de Fallas, Certificación de Calidad y Desempeño en Campo (PCR). Se conservó la convención de colores del método: azul para commands, naranja para events, amarillo para aggregates, morado para policies, rosado para sistemas externos y verde para read models.

```mermaid
flowchart LR
classDef comando fill:#64B5F6,stroke:#1565C0,color:#000000
classDef evento fill:#FFB74D,stroke:#E65100,color:#000000
classDef agregado fill:#FFF59D,stroke:#F9A825,stroke-width:2px,color:#000000
classDef politica fill:#CE93D8,stroke:#6A1B9A,color:#000000
classDef externo fill:#F48FB1,stroke:#AD1457,color:#000000
classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000000

EXT1[["Gateway PLC HVOF"]]:::externo
EXT2[["Servicio de Notificaciones"]]:::externo

subgraph BC1["Gestión de Sesión y Telemetría"]
  CMD1(("Iniciar Sesión")):::comando
  CMD2(("Registrar Lectura de Telemetría")):::comando
  AGG1["SesiónDeRociado"]:::agregado
  AGG2["Equipo / Rango Nominal"]:::agregado
  EV1["SesiónIniciada"]:::evento
  EV2["LecturaRegistrada"]:::evento
  CMD4(("Cerrar Sesión")):::comando
  EV5["SesiónCerrada"]:::evento
end

subgraph BC2["Alertas y Desviaciones"]
  EV3["DesviaciónDetectada"]:::evento
  POL1{{"Si hay desviación,\nemitir alerta"}}:::politica
  EV4["AlertaEmitida"]:::evento
end

subgraph BC3["Diagnóstico de Fallas"]
  CMD5(("Reportar Falla")):::comando
  EV6["FallaReportada"]:::evento
  POL3{{"Si se reporta falla,\nejecutar diagnóstico"}}:::politica
  CMD6(("Ejecutar Diagnóstico")):::comando
  AGG3["CatálogoDeReglasCausaEfecto"]:::agregado
  EV7["ComponenteSospechosoIdentificado"]:::evento
end

subgraph BC4["Certificación de Calidad"]
  POL2{{"Si sesión cierra sin\ndesviaciones, habilitar certificado"}}:::politica
  CMD7(("Emitir Certificado")):::comando
  AGG4["OrdenDeTrabajo (OF/WO)"]:::agregado
  AGG5["CertificadoDeCalidad"]:::agregado
  EV8["CertificadoEmitido"]:::evento
end

subgraph BC5["Desempeño en Campo (PCR)"]
  CMD8(("Registrar Retorno de Campo")):::comando
  AGG6["ComponenteDeCampo"]:::agregado
  EV9["PiezaRetornada"]:::evento
  EV10["DesempeñoComparadoContraPCR"]:::evento
end

RM1["Read Model: Panel de Sesión en Curso"]:::readmodel
RM2["Read Model: Historial OF/WO"]:::readmodel
RM3["Read Model: Reporte de Tasa de Falla"]:::readmodel

EXT1 --> CMD2
CMD1 --> AGG1 --> EV1
CMD2 --> AGG1 --> EV2
EV2 --> AGG2 --> EV3
EV3 --> POL1 --> EV4 --> EXT2
EV1 --> RM1
EV2 --> RM1
EV3 --> RM1
EV4 --> RM1

CMD4 --> AGG1 --> EV5 --> POL2 --> CMD7
EV5 --> AGG4
CMD7 --> AGG5 --> EV8
EV5 --> RM2
EV8 --> RM2

CMD5 --> AGG1 --> EV6 --> POL3 --> CMD6
CMD6 --> AGG3 --> EV7
EV7 --> RM1

CMD8 --> AGG6 --> EV9 --> EV10 --> RM3
AGG4 --> AGG6
```

El flujo central inicia cuando el gateway del PLC registra lecturas en la sesión de rociado (*LecturaRegistrada*). Cada lectura se evalúa contra el rango nominal del equipo y, si se desvía, la policy correspondiente emite una alerta hacia el servicio de notificaciones. Al cerrar la sesión, otra policy habilita la emisión del certificado de calidad de la orden de trabajo; al reportarse una falla, se ejecuta el diagnóstico contra el catálogo de reglas causa-efecto para identificar el componente sospechoso. Finalmente, el retorno de una pieza desde campo permite comparar su desempeño contra el PCR. Estos bounded contexts del core se complementan con los de soporte de la plataforma SaaS: IAM (identidad y acceso), Billing (suscripciones), Equipment (gestión de celdas y recetas), Traceability, Notifications y Reporting, que se detallan en los diagramas de clases (4.7.1).

### 4.6.2. Software Architecture Context Diagram.

El Context Diagram muestra a EdgeWatch como un único sistema en el centro, rodeado por sus usuarios y por los sistemas externos con los que interactúa.

```mermaid
flowchart TB
classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF
classDef systemFocus fill:#FF7A00,stroke:#B35400,color:#FFFFFF,stroke-width:3px
classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

Rosa["Ingeniero de Calidad\n(Segmento 1)"]:::person
Jorge["Jefe de Mantenimiento\n(Segmento 2)"]:::person
Operador["Operador de Cabina"]:::person

EdgeWatch["EdgeWatch\nPlataforma de trazabilidad y\ndiagnóstico de procesos HVOF"]:::systemFocus

PLC["Gateway / PLC del equipo HVOF\n(sistema externo)"]:::external
ERP["ERP / CMMS del cliente\n(sistema externo, integración futura)"]:::external
Notif["Proveedor de Email / SMS\n(sistema externo)"]:::external

Rosa -->|"consulta trazabilidad,\nemite certificados"| EdgeWatch
Jorge -->|"consulta alertas,\ndiagnostica fallas"| EdgeWatch
Operador -->|"inicia/cierra sesión,\natiende alertas"| EdgeWatch

PLC -->|"telemetría de proceso\nvía API REST"| EdgeWatch
EdgeWatch -->|"notificaciones de alerta"| Notif
EdgeWatch -.->|"exporta OF/WO\n(integración futura)"| ERP
```

Los tres tipos de usuario interactúan con EdgeWatch: el Ingeniero de Calidad consulta la trazabilidad y emite certificados, el Jefe de Mantenimiento consulta alertas y diagnostica fallas, y el Operador de cabina inicia y cierra las sesiones de rociado. El gateway del PLC del equipo HVOF envía la telemetría del proceso a la plataforma mediante la API REST; EdgeWatch, a su vez, envía las notificaciones de alerta a través de un proveedor externo de correo electrónico y SMS. La integración con el ERP o CMMS del cliente se representa con línea punteada porque está prevista para una versión futura.

### 4.6.3. Software Architecture Container Diagrams.

El Container Diagram muestra las unidades de despliegue independientes de EdgeWatch, sus tecnologías y la forma en que se comunican.

```mermaid
flowchart TB
classDef container fill:#438DD5,stroke:#2E6295,color:#FFFFFF
classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF
classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF

Usuario["Ingeniero de Calidad /\nJefe de Mantenimiento"]:::person

subgraph EW["EdgeWatch"]
  LP["Landing Page\n[HTML5, CSS3, JavaScript]"]:::container
  SPA["Web Application\n[Vue 3, Vite, PrimeVue]"]:::container
  API["REST API\n[.NET 10 / ASP.NET Core]"]:::container
  DB[("Base de Datos\n[MySQL]")]:::container
  FILES[("Almacenamiento de Certificados\n[Object Storage]")]:::container
end

PLC["Gateway PLC HVOF"]:::external
EMAILSMS["Proveedor Email / SMS"]:::external

Usuario -->|"HTTPS"| LP
Usuario -->|"HTTPS"| SPA
SPA -->|"JSON / HTTPS"| API
LP -->|"envía formulario de demo"| API
API -->|"SQL"| DB
API -->|"lee / escribe certificados"| FILES
PLC -->|"telemetría JSON / HTTPS"| API
API -->|"solicita envío de alerta"| EMAILSMS
```

Los usuarios acceden por HTTPS al Landing Page, un sitio estático en HTML5, CSS3 y JavaScript, y a la Web Application, una SPA en Vue 3 que consume la REST API en JSON sobre HTTPS. La REST API en ASP.NET Core concentra la lógica de negocio, persiste la información en MySQL, guarda los certificados en un almacenamiento de objetos, recibe la telemetría del gateway del PLC y solicita el envío de alertas al proveedor de correo electrónico y SMS. El formulario de demo del Landing Page también se envía a la REST API.

El sistema se implementa como una única REST API modular en lugar de microservicios separados: la ingesta de telemetría y el envío de notificaciones son módulos internos de ese mismo contenedor (ver componentes en 4.6.4), no servicios desplegables aparte, lo que simplifica la operación al reducir el despliegue a un solo backend.

### 4.6.4. Software Architecture Components Diagrams.

A continuación se presentan los Component Diagrams de los contenedores con lógica propia: la REST API y la Web Application. El Landing Page es un sitio estático de una sola página, por lo que no se descompone en componentes.

**REST API**

Detalle de componentes internos del contenedor **REST API**, responsable de la lógica de negocio central.

```mermaid
flowchart TB
classDef component fill:#85BBF0,stroke:#5D82A8,color:#000000
classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

subgraph API["REST API [.NET 10 / ASP.NET Core]"]
  SessionCtrl["SessionController"]:::component
  AlertCtrl["AlertController"]:::component
  DiagCtrl["DiagnosticController"]:::component
  CertCtrl["CertificateController"]:::component
  PCRCtrl["PCRController"]:::component

  SessionApp["SessionApplicationService"]:::component
  DiagApp["DiagnosticApplicationService"]:::component
  CertApp["CertificateApplicationService"]:::component
  PCRApp["PCRApplicationService"]:::component

  RuleEngine["Rule Engine\n(evaluación causa-efecto)"]:::component
  DeviationDetector["Deviation Detector"]:::component

  SessionRepo["SpraySessionRepository"]:::component
  AlertRepo["AlertRepository"]:::component
  CertRepo["CertificateRepository"]:::component
  PCRRepo["FieldServiceRepository"]:::component

  NotifPublisher["NotificationPublisher"]:::component
end

DB[("MySQL")]:::external
NOTIF["Servicio de Notificaciones"]:::external

SessionCtrl --> SessionApp --> SessionRepo --> DB
SessionApp --> DeviationDetector --> AlertRepo --> DB
DeviationDetector --> NotifPublisher --> NOTIF
AlertCtrl --> AlertRepo
DiagCtrl --> DiagApp --> RuleEngine
RuleEngine --> SessionRepo
CertCtrl --> CertApp --> CertRepo --> DB
PCRCtrl --> PCRApp --> PCRRepo --> DB
```

Cada controller recibe las peticiones HTTP de su recurso y delega en un application service, que aplica las reglas de negocio y usa los repositories para persistir en MySQL. Durante la sesión de rociado, el Deviation Detector compara cada lectura con el rango nominal y, si detecta una desviación, registra la alerta y la publica al servicio de notificaciones. El Rule Engine evalúa el catálogo de reglas causa-efecto para el diagnóstico de fallas.

**Web Application**

La Web Application se organiza por bounded context. Cada uno separa sus capas en `domain` (entidades), `application` (store de Pinia), `infrastructure` (cliente de API y assemblers) y `presentation` (vistas y rutas).

```mermaid
flowchart TB
classDef component fill:#85BBF0,stroke:#5D82A8,color:#000000
classDef external fill:#999999,stroke:#6B6B6B,color:#FFFFFF

subgraph SPA["Web Application [Vue 3, Vite, PrimeVue]"]
  Router["Router + authenticationGuard\n(Vue Router)"]:::component
  Layout["Layout, LanguageSwitcher\n(shared, Vue I18n)"]:::component
  IamViews["IAM Views\n(sign-in, sign-up, users, roles)"]:::component
  BillingViews["Billing Views\n(plans, subscription)"]:::component
  EquipmentViews["Equipment Views\n(HVOF systems, subsystems, recipes)"]:::component
  MonitoringViews["Process Monitoring Views\n(sessions, live readings)"]:::component
  IamStore["iamStore (Pinia)"]:::component
  BillingStore["billingStore (Pinia)"]:::component
  EquipmentStore["equipmentStore (Pinia)"]:::component
  MonitoringStore["processMonitoringStore (Pinia)"]:::component
  IamApi["IamApi + assemblers"]:::component
  BillingApi["BillingApi + assemblers"]:::component
  EquipmentApi["EquipmentApi + assemblers"]:::component
  MonitoringApi["ProcessMonitoringApi + assemblers"]:::component
  BaseApi["BaseApi (Axios) + iamInterceptor"]:::component
end

API["REST API\n[ASP.NET Core / Fake API en desarrollo]"]:::external

Router --> IamViews & BillingViews & EquipmentViews & MonitoringViews
Router --> IamStore
IamViews --> IamStore --> IamApi
BillingViews --> BillingStore --> BillingApi
EquipmentViews --> EquipmentStore --> EquipmentApi
MonitoringViews --> MonitoringStore --> MonitoringApi
IamApi & BillingApi & EquipmentApi & MonitoringApi --> BaseApi
BaseApi -->|"JSON / HTTPS"| API
```

El router aplica el `authenticationGuard`, que consulta el `iamStore` para validar la sesión, el tipo de organización y el rol antes de cada navegación. Las vistas de cada bounded context leen y modifican el estado a través de su store, que obtiene los datos mediante su cliente de API. Los assemblers convierten las respuestas en entidades de dominio. Todos los clientes de API heredan de `BaseApi`, que configura Axios con la URL base del entorno y adjunta el token de sesión mediante el `iamInterceptor`. El `Layout` compartido integra la navegación, el cambio de idioma y el footer.

## 4.7. Software Object-Oriented Design.

### 4.7.1. Class Diagrams.

El diagrama de clases traduce los agregados del Event Storming (4.6.1) al modelo de objetos que sustentará la implementación en el Capítulo V.
Debido a la complejidad del sistema, a la cantidad de Bounded Contexts definidos y a la cantidad de clases por capa de Domain-Driven Design, se muestra el diagrama de clases subdividido para una mejor visualización.

Cada bounded context se presenta en cuatro diagramas, uno por capa: Domain (aggregates, entidades, value objects, enumeraciones, domain events e interfaces de repositorio), Application (implementaciones de los command services y query services), Interfaces (controllers REST y resources) e Infrastructure (implementaciones de persistencia y servicios externos). La responsabilidad de cada bounded context es la siguiente:

| Bounded Context | Responsabilidad |
|---|---|
| Equipment | Celdas HVOF, sus subsistemas, partes, controladores PLC, mapeo de tags y recetas con rangos nominales por parámetro. |
| Fault Diagnosis | Casos de falla, catálogo de reglas causa-efecto, identificación de la parte sospechosa y patrones de falla recurrentes. |
| Process Monitoring | Sesiones de rociado, lecturas de telemetría y su clasificación frente a la receta. |
| Traceability | Clientes, componentes, órdenes de recuperación (OF/WO) y registros de vida útil en campo. |
| Reporting | Certificados de calidad, reportes de cumplimiento de PCR, plantillas de reporte y reportes generados. |
| Notifications | Alertas, preferencias de notificación y suscripciones al newsletter. |
| Billing | Planes y suscripciones de las organizaciones. |
| IAM | Organizaciones, usuarios, roles y autenticación. |
| Shared | Elementos comunes a todos los bounded contexts: el aggregate root auditable, value objects compartidos (Money, Ruc, Hourmeter, Unit, TimeWindow), la publicación de integration events y la configuración transversal (CORS, seguridad, OpenAPI y manejo global de errores). |

#### Equipment

<img src="assets/img/chapter-iv/class-diagrams/equipment/EdgeWatch_Equipment_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/equipment/EdgeWatch_Equipment_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/equipment/EdgeWatch_Equipment_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/equipment/EdgeWatch_Equipment_Infrastructure.png">

#### FaultDiagnosis
<img src="assets/img/chapter-iv/class-diagrams/fault-diagnosis/EdgeWatch_FaultDiagnosis_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/fault-diagnosis/EdgeWatch_FaultDiagnosis_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/fault-diagnosis/EdgeWatch_FaultDiagnosis_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/fault-diagnosis/EdgeWatch_FaultDiagnosis_Infrastructure.png">

#### ProcessMonitoring
<img src="assets/img/chapter-iv/class-diagrams/process-monitoring/EdgeWatch_ProcessMonitoring_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/process-monitoring/EdgeWatch_ProcessMonitoring_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/process-monitoring/EdgeWatch_ProcessMonitoring_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/process-monitoring/EdgeWatch_ProcessMonitoring_Infrastructure.png">

#### Traceability
<img src="assets/img/chapter-iv/class-diagrams/traceability/EdgeWatch_Traceability_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/traceability/EdgeWatch_Traceability_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/traceability/EdgeWatch_Traceability_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/traceability/EdgeWatch_Traceability_Infrastructure.png">

#### Reporting
<img src="assets/img/chapter-iv/class-diagrams/reporting/EdgeWatch_Reporting_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/reporting/EdgeWatch_Reporting_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/reporting/EdgeWatch_Reporting_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/reporting/EdgeWatch_Reporting_Infrastructure.png">

#### Notifications
<img src="assets/img/chapter-iv/class-diagrams/notifications/EdgeWatch_Notifications_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/notifications/EdgeWatch_Notifications_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/notifications/EdgeWatch_Notifications_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/notifications/EdgeWatch_Notifications_Infrastructure.png">

#### Billing
<img src="assets/img/chapter-iv/class-diagrams/billing/EdgeWatch_Billing_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/billing/EdgeWatch_Billing_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/billing/EdgeWatch_Billing_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/billing/EdgeWatch_Billing_Infrastructure.png">

#### IAM
<img src="assets/img/chapter-iv/class-diagrams/iam/EdgeWatch_IAM_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/iam/EdgeWatch_IAM_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/iam/EdgeWatch_IAM_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/iam/EdgeWatch_IAM_Infrastructure.png">

#### Shared
<img src="assets/img/chapter-iv/class-diagrams/shared-kernel/EdgeWatch_SharedKernel_Domain.png">
<img src="assets/img/chapter-iv/class-diagrams/shared-kernel/EdgeWatch_SharedKernel_Application.png">
<img src="assets/img/chapter-iv/class-diagrams/shared-kernel/EdgeWatch_SharedKernel_Interfaces.png">
<img src="assets/img/chapter-iv/class-diagrams/shared-kernel/EdgeWatch_SharedKernel_Infrastructure.png">


## 4.8. Database Design.

### 4.8.1. Database Diagrams.

El modelo relacional se despliega sobre MySQL y refleja de forma directa el diagrama de clases de 4.7.1, con tablas puente derivadas de las relaciones muchos-a-muchos implícitas en el dominio.

<img src="assets/img/chapter-iv/db-diagrams/DatabaseDiagram.png">

Para una mejor visualización, remitirse a los archivos individuales.

# Capítulo V: Product Implementation, Validation & Deployment

En este capítulo se explica y evidencia el proceso de implementación, validación y despliegue de los productos de EdgeWatch: el Landing Page, la Web Application y los RESTful Web Services. Incluye las decisiones de Software Configuration Management y el avance logrado en cada Sprint.

## 5.1. Software Configuration Management.

La configuración de EdgeWatch se organiza alrededor de los contenedores definidos en el diagrama de arquitectura (4.6.3): Landing Page estático en HTML5, CSS3 y JavaScript publicado en GitHub Pages, Web Application en Vue 3 publicada en Azure App Service (en Firebase Hosting durante el Sprint 2), y una única REST API en C# / ASP.NET Core que concentra la ingesta de telemetría y el envío de notificaciones como módulos internos, respaldada por una base de datos MySQL.  Esta sección documenta el entorno de desarrollo, el control de versiones, las convenciones de código y el esquema de despliegue que sostienen la implementación descrita en 5.2.

### 5.1.1. Software Development Environment Configuration.

**Herramientas por tipo de actividad**

| Actividad | Producto | Propósito en el proyecto | Ruta de referencia o descarga |
|---|---|---|---|
| Project Management | Trello | Product Backlog y tablero de cada Sprint | <https://trello.com> |
| Project Management | Google Meet | Ceremonias Scrum y reuniones del equipo | <https://meet.google.com> |
| Requirements Management | UXPressia | User Personas, Empathy Maps, Journey Maps e Impact Maps | <https://uxpressia.com> |
| Product UX/UI Design | Figma | Wireframes, mock-ups y prototipos del Landing Page y la Web Application | <https://www.figma.com> |
| Product UX/UI Design | Mermaid | Diagram-as-Code de EventStorming, Wireflows, User Flows y diagramas C4 en el informe | <https://mermaid.js.org> |
| Product UX/UI Design | PlantUML | Diagram-as-Code de los diagramas de clases y de base de datos | <https://plantuml.com> |
| Software Development | Visual Studio Code | Editor del Landing Page, la Web Application y el informe en Markdown | <https://code.visualstudio.com/download> |
| Software Development | JetBrains WebStorm | IDE alternativo para el frontend | <https://www.jetbrains.com/webstorm/download> |
| Software Development | JetBrains Rider / Visual Studio 2022 | IDE del backend en C# | <https://www.jetbrains.com/rider/download> / <https://visualstudio.microsoft.com/downloads> |
| Software Development | Node.js 20 LTS y npm | Ejecución de Vite y de la Fake API (json-server) de la Web Application | <https://nodejs.org/en/download> |
| Software Development | .NET 10 SDK | Compilación y ejecución de la REST API | <https://dotnet.microsoft.com/download/dotnet/10.0> |
| Software Development | MySQL Server 8.0 y MySQL Workbench | Base de datos relacional y su administración | <https://dev.mysql.com/downloads> |
| Software Development | Postman | Pruebas manuales de los endpoints de la API | <https://www.postman.com/downloads> |
| Software Development | Git y GitHub | Control de versiones con GitFlow y colaboración mediante Pull Requests | <https://git-scm.com/downloads> / <https://github.com> |
| Software Deployment | GitHub Pages | Publicación del Landing Page | <https://pages.github.com> |
| Software Deployment | Firebase Hosting | Publicación de la Web Application durante el Sprint 2 (desde el Sprint 3 se publica en Azure App Service) | <https://firebase.google.com/products/hosting> |
| Software Deployment | Microsoft Azure | App Service y Azure Database for MySQL para la REST API | <https://azure.microsoft.com> |
| Software Documentation | Markdown en GitHub | Elaboración colaborativa del Project Report | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-report> |
| Software Documentation | OpenAPI + Scalar | Documentación de los endpoints de la REST API | <https://scalar.com> |

**Herramientas y versiones**

| Componente | Herramienta | Versión |
|---|---|---|
| Backend (REST API) | .NET SDK | 10.0 LTS |
| Backend | ASP.NET Core | 10.0 |
| Backend | Entity Framework Core + MySql.EntityFrameworkCore | 10.0.x |
| Backend | Scalar.AspNetCore (documentación OpenAPI) | 2.x |
| Landing Page | HTML5, CSS3 y JavaScript | — |
| Web Application | Node.js | 22 LTS |
| Web Application | Vue | 3.5.x (Single File Components compilados con Vite) |
| Web Application | Vite | 8.x |
| Web Application | PrimeVue, PrimeFlex y PrimeIcons | 5.x / 4.x / 8.x |
| Web Application | Pinia, Vue Router y Vue I18n | 4.x / 5.x / 11.x |
| Web Application | Axios | 1.x |
| Web Application | json-server (Fake API de desarrollo) | 0.17.x |
| Web Application | Firebase CLI (solo Sprint 2) | 13.x |
| Base de datos | MySQL Server (Community) | 8.0.x |
| IDE backend | Visual Studio 2022 / JetBrains Rider | — |
| IDE frontend | Visual Studio Code + extensión ESLint / JetBrains WebStorm | — |
| Cliente de API | Postman | — |
| Cliente de base de datos | MySQL Workbench | — |

**Orquestación local**

Cada integrante instala MySQL Server de forma nativa en su máquina (o usa una instancia de desarrollo en Azure Database for MySQL, ver 5.1.4) y ejecuta el backend directamente con `dotnet watch run`. La Web Application se ejecuta con el servidor de desarrollo de Vite (`npm run dev`) y, mientras la REST API no está disponible, consume la Fake API que se levanta con `npm run api` (json-server en el puerto 3000). El Landing Page es un sitio estático que se abre directamente en el navegador.

```mermaid
flowchart LR
classDef svc fill:#438DD5,stroke:#2E6295,color:#FFFFFF
classDef db fill:#2E7D32,stroke:#1B5E20,color:#FFFFFF

DEV["Máquina del desarrollador"] --> RUN["dotnet watch run\n(perfil Development)"]
RUN --> API["REST API\n:8080"]:::svc
API --> MYSQL[("MySQL Server\n:3306, instalación nativa")]:::db
FE["npm run dev (Vite)\nWeb Application\n:5173"] -->|"Axios /api/v1"| API
```

**Gestión de configuración y secretos**

| Mecanismo | Uso |
|---|---|
| `appsettings.json` + `appsettings.{Environment}.json` (`Development`, `Staging`, `Production`) | Configuración por entorno del backend (cadena de conexión a MySQL, niveles de log, credenciales de Mailchimp/proveedor de email) |
| `dotnet user-secrets` | Secretos del backend en desarrollo local (cadena de conexión real, API key de Mailchimp), fuera del control de versiones y sin depender de un archivo `.env` |
| `.env.development` y `.env.production` de Vite | Definen la URL base de la API (`VITE_EDGEWATCH_API_URL`) y la ruta de cada endpoint (`VITE_*_ENDPOINT_PATH`) para cada entorno de la Web Application. No contienen secretos, ya que Vite incorpora estas variables en el código que se entrega al navegador |
| `firebase.json` / `.firebaserc` (versionados, usados en el Sprint 2) | Configuración de *hosting* de Firebase: directorio público, *rewrites* de SPA para la Web Application, proyecto por entorno (`edgewatch-staging`, `edgewatch-prod`) |
| Application Settings de Azure App Service | Variables de entorno de producción (cadena de conexión, credenciales), inyectadas por el pipeline sin quedar escritas en `appsettings.Production.json` |
| GitHub Actions Secrets | Credenciales inyectadas en CI/CD (ver 5.1.4): cadena de conexión de producción, credenciales de publicación de Azure (identidad administrada) |

Ningún valor de credencial se incluye en un commit: los `appsettings.{Environment}.json` con datos reales quedan excluidos vía `.gitignore`, los secretos locales del backend viven en el almacén de `dotnet user-secrets` (fuera del repositorio) y las claves de servicio externo se inyectan solo en tiempo de ejecución, siguiendo la mitigación de exposición de datos descrita en el análisis de amenazas (2.1.2).

### 5.1.2. Source Code Management.

**Repositorios**

El proyecto se distribuye en repositorios independientes dentro de la organización de GitHub `upc-pre-202620-1asi0730-16712-wrunners`, uno por contenedor de despliegue, de modo que cada superficie pueda desplegarse y versionarse de forma autónoma:

| Repositorio | Contenido | Corresponde a |
|---|---|---|
| [`edgewatch-report`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-report) | Este informe | — |
| [`edgewatch-website`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website) | Sitio estático en HTML5, CSS3 y JavaScript (4.3) | Landing Page |
| [`edgewatch-webapp`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp) | SPA en Vue 3 de la Web Application (4.4) | Web Application |
| [`edgewatch-platform`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform) | Solución .NET (`WebRunners.EdgeWatch.sln`) con un único proyecto Web API (`WebRunners.EdgeWatch.Api`), organizado internamente por feature folders (5.1.3), que concentra la ingesta de telemetría y las notificaciones como módulos junto al resto del dominio de 4.7.1 | REST API (incluye ingesta y notificaciones) |

**Estrategia de ramas**

Se adopta Gitflow simplificado, la misma convención ya usada en `edgewatch-report` (ramas `feature/*` fusionadas a `develop`, y `develop` a `main`), replicada en los repositorios de código:

```mermaid
flowchart LR
classDef rama fill:#90CAF9,stroke:#1565C0,color:#000000
classDef prod fill:#C62828,stroke:#8E0000,color:#FFFFFF

MAIN["main\n(producción, taggeado por versión)"]:::prod
DEVELOP["develop\n(integración continua)"]:::rama
FEATURE["feature/US19-inicio-sesion-rociado"]:::rama
RELEASE["release/1.2.0"]:::rama
HOTFIX["hotfix/fix-calculo-pcr"]:::rama

FEATURE -->|"Pull Request + review"| DEVELOP
DEVELOP -->|"fin de sprint"| RELEASE
RELEASE -->|"QA aprobado"| MAIN
MAIN -->|"bug crítico en producción"| HOTFIX
HOTFIX --> MAIN
HOTFIX --> DEVELOP
```

| Rama | Propósito | Regla |
|---|---|---|
| `main` | Código en producción | Solo recibe merges desde `release/*` o `hotfix/*`; cada merge se etiqueta con SemVer (`vMAJOR.MINOR.PATCH`) |
| `develop` | Integración de features del sprint en curso | Rama por defecto para nuevas `feature/*`; debe mantenerse siempre desplegable a *staging* |
| `feature/<slug>` | Una funcionalidad asociada a una o más User Stories o Technical Stories del Product Backlog (3.3) | Nace de `develop` y se nombra en inglés y kebab-case según la funcionalidad (p. ej. `feature/start-spray-session`); el título del Pull Request indica los ids de las historias (p. ej. `feat: start spray session (US19)`) |
| `release/<version>` | Estabilización previa a producción | Solo admite correcciones menores, no nuevas features |
| `hotfix/<slug>` | Corrección urgente sobre `main` | Se fusiona a `main` y a `develop` simultáneamente |

**Convención de commits y Pull Requests**

Se usa Conventional Commits, ya aplicado en el historial de este informe (`feat(chapter-iii): ...`, `docs: ...`): `<tipo>(<alcance>): <descripción>`, con tipos `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Toda Pull Request hacia `develop` referencia en su título el id de la User Story o Technical Story que implementa y se revisa antes de fusionarse. El merge se realiza con merge commit para conservar en `develop` la historia de cada rama feature.

### 5.1.3. Source Code Style Guide & Conventions.

**Backend (C# / ASP.NET Core)**

| Aspecto | Convención |
|---|---|
| Guía base | Microsoft C# Coding Conventions, forzadas con `.editorconfig` compartido entre proyectos y verificadas en el build con `dotnet format --verify-no-changes` |
| Organización de namespaces | *Feature folders* alineados a los bounded contexts del Event Storming (4.6.1): `WebRunners.EdgeWatch.Sessions`, `.Alerts`, `.Diagnostics`, `.Certificates`, `.Pcr` |
| Arquitectura por módulo | Capas `Api` (controllers, DTOs) → `Application` (application services, casos de uso) → `Domain` (entidades, value objects, reglas) → `Infrastructure` (repositorios EF Core, clientes externos), reflejando el diagrama de componentes de 4.6.4 |
| Nomenclatura de clases | PascalCase, coincide con el Ubiquitous Language (2.5) y el diagrama de clases (4.7.1): `SpraySession`, `FaultCase`, `NominalRange`, `QualityCertificate`, nunca sinónimos genéricos como `Record` o `Item` |
| Acceso a datos | Entity Framework Core con proveedor MySql.EntityFrameworkCore; migraciones versionadas con `dotnet ef migrations` |
| Inyección de dependencias | Contenedor de DI nativo de ASP.NET Core (`builder.Services.AddScoped<...>()`), sin contenedores de terceros |
| Pruebas | xUnit + Moq para unitarias; para integración de repositorios se usa una base de datos MySQL de pruebas dedicada (esquema `edgewatch_test`, referenciada por una cadena de conexión propia en CI). |
| Documentación de API | Microsoft.AspNetCore.OpenApi genera el documento OpenAPI y Scalar lo publica en `/scalar`; cada endpoint del Product Backlog (p. ej. `POST /api/v1/spray-sessions`) queda documentado ahí |

**Landing Page (HTML5, CSS3 y JavaScript)**

| Aspecto | Convención |
|---|---|
| Guía base | HTML Style Guide and Coding Conventions (W3Schools) y Google HTML/CSS Style Guide: elementos y atributos en minúsculas, comillas dobles en atributos e indentación de dos espacios |
| HTML | Elementos semánticos (`header`, `nav`, `main`, `section`, `footer`), atributo `alt` en todas las imágenes y atributos ARIA en los componentes interactivos |
| CSS | Clases en kebab-case en inglés y variables CSS en `:root` generadas a partir de los tokens de 4.1.1 y 4.1.2 |
| JavaScript | Google JavaScript Style Guide y MDN JavaScript guidelines: `const` y `let` en lugar de `var`, camelCase para variables y funciones, punto y coma al final de cada sentencia |
| Internacionalización | Textos en diccionarios por idioma (inglés y español) aplicados mediante atributos `data-i18n` |

**Web Application (Vue 3, Vite y PrimeVue)**

La Web Application se construye con Vite y Single File Components de Vue 3. La interfaz usa PrimeVue con el tema Material, de acuerdo con el lenguaje de diseño Material Design indicado para el proyecto.

| Aspecto | Convención |
|---|---|
| Guía base | Vue Style Guide oficial y Google JavaScript Style Guide; toda la nomenclatura de código en inglés |
| Organización de archivos | Una carpeta por bounded context (`iam`, `billing`, `equipment`, `process-monitoring`, `traceability`, `shared`), cada una con las capas `domain/model`, `application`, `infrastructure` y `presentation` (`views` y `components`) |
| Nombres de archivo | kebab-case con sufijo según su rol: `*.entity.js`, `*.assembler.js`, `*-api.js`, `*.store.js`, `*-routes.js` y vistas `.vue` (por ejemplo, `spray-session-detail.vue`) |
| Componentes | Single File Components con `<script setup>` y Composition API (`ref`, `computed`, `onMounted`); los componentes de PrimeVue se registran con el prefijo `pv-` (por ejemplo, `pv-data-table`) |
| Estado | Un store de Pinia por bounded context, definido con la sintaxis de setup store |
| Acceso a la API | Clientes de API por bounded context que extienden `BaseApi` (Axios); los assemblers convierten las respuestas en entidades de dominio y el `iamInterceptor` adjunta el token de sesión |
| Rutas | Rutas en kebab-case agrupadas por bounded context, con metadatos de título y roles que valida el `authenticationGuard` |
| Internacionalización | Vue I18n con diccionarios `en.json` y `es.json`; ningún texto visible se escribe directamente en las plantillas |
| Pruebas | En el Sprint 2 aún no se incluyen pruebas automatizadas; se incorporarán pruebas unitarias de entidades, assemblers y stores en los siguientes Sprints |

**Base de datos y API**

Tablas y columnas en `snake_case`, nombradas de forma idéntica al diagrama entidad-relación (4.8.1); recursos REST en sustantivos plurales y versión de ruta explícita (`/api/v1/...`), consistentes con los endpoints ya definidos en el Product Backlog (3.3).

### 5.1.4. Software Deployment Configuration.

**Entornos**

| Entorno | Propósito | Se actualiza |
|---|---|---|
| Local | Desarrollo individual (5.1.1) | En cada máquina, bajo demanda |
| Staging | QA y demo interna al final de cada sprint | Automáticamente al hacer merge a `develop` |
| Producción | Entorno visible para clientes / sustentación | Automáticamente al hacer merge a `main` (tras `release/*`) |

**Infraestructura por contenedor lógico**

| Contenedor | Plataforma de despliegue | Empaquetado |
|---|---|---|
| Landing Page (HTML5, CSS3 y JavaScript) | GitHub Pages del repositorio `edgewatch-website` | Sin build: GitHub Pages publica directamente los archivos estáticos (`index.html`, `js/`, `styles/`, `sections/`, `assets/`) de la rama `main` |
| Web Application (Vue 3, Vite) | Azure App Service (Node 22 + pm2); en el Sprint 2 se usó Firebase Hosting | `npm run build` genera la carpeta `dist` con Vite y GitHub Actions la sube con `azure/webapps-deploy@v3`; pm2 sirve la SPA con *fallback* a `index.html` para las rutas de Vue Router |
| REST API (ASP.NET Core, incluye ingesta y notificaciones) | Azure App Service (Linux, plan Basic/B1) | Despliegue nativo de código, **sin contenedor**: `dotnet publish` genera el artefacto y GitHub Actions lo sube con `azure/webapps-deploy@v3` |
| MySQL | Azure Database for MySQL – Flexible Server | Instancia gestionada con backups automáticos diarios |
| Almacenamiento de certificados | Azure Blob Storage | Acceso vía SDK `Azure.Storage.Blobs` desde `CertificateApplicationService` (4.6.4) |

El servidor de desarrollo de Vite y la Fake API descritos en 5.1.1 se usan solo en desarrollo local: en producción, Azure App Service sirve con pm2 los archivos generados por `npm run build`. El backend tampoco corre en contenedor en ningún entorno: Azure App Service ejecuta el artefacto de `dotnet publish` de forma nativa. Esta combinación consolida el backend en un solo proveedor cloud (Azure), coherente con el Business Assumption de operar sin costos de licenciamiento que comprometan el margen (1.2.2.2).

**Pipeline de CI/CD (GitHub Actions)**

```mermaid
flowchart LR
classDef stage fill:#90CAF9,stroke:#1565C0,color:#000000
classDef gate fill:#FFB300,stroke:#E65100,color:#000000
classDef deploy fill:#2E7D32,stroke:#1B5E20,color:#FFFFFF

PUSH["Push / PR a develop o main"] --> LINT["Lint\n(ESLint / dotnet format)"]:::stage
LINT --> BUILD["Instalar / compilar\n(npm run build / dotnet build)"]:::stage
BUILD --> TEST["Tests\n(Jest-Cypress / xUnit contra MySQL de pruebas)"]:::stage
TEST --> GATE{"¿Todo en verde?"}:::gate
GATE -- "No" --> FAIL["PR bloqueada"]
GATE -- "Sí, PR a develop" --> STAGING["Deploy automático\na Staging"]:::deploy
GATE -- "Sí, merge a main (frontend)" --> DEPLOYFE["azure/webapps-deploy\na Azure App Service"]:::deploy
GATE -- "Sí, merge a main (backend)" --> PUBLISH["dotnet publish"]:::stage
PUBLISH --> PROD["azure/webapps-deploy\na Azure App Service"]:::deploy
```

Cada repositorio de servicio incluye su propio workflow (`.github/workflows/main_edgewatch-webapp.yml` y `.github/workflows/main_edgewatch-platform.yml`), y las credenciales de despliegue (identidad administrada de Azure y cadena de conexión de MySQL) se gestionan como GitHub Actions Secrets a nivel de repositorio, nunca en archivos versionados, conforme a lo indicado en 5.1.1.

## 5.2. Landing Page, Services & Applications Implementation.
### 5.2.1. Sprint 1

En este Sprint el equipo se enfocó en construir y desplegar la primera versión del Landing Page de EdgeWatch, cumpliendo con lo exigido para la entrega AV1. El alcance del Sprint corresponde a las historias que encabezan el Product Backlog (3.3): las historias de usuario del sitio web estático (E10), dado que constituyen el canal de captación de los segmentos Recuperation Supplier y Asset Owner y deben estar disponibles antes que cualquier otra funcionalidad de la plataforma. Las historias de suscripción al newsletter (US49 y TS18) dependen de la REST API, por lo que quedan en el Product Backlog para un Sprint posterior.

#### 5.2.1.1. Sprint Planning 1.

Resumen de la reunión de Sprint Planning realizada por el equipo al inicio del ciclo de vida del proyecto.

| Sprint # | Sprint 1 |
|---|---|
| **Sprint Planning Background** | |
| Fecha | 2026-09-13 |
| Hora | 8:00 PM |
| Lugar | Reunión virtual vía Google Meet |
| Preparado por | Navarro Aldoradin, Carolina Celeste |
| Asistentes (a la reunión de planning) | Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino / Catacora Tupa, Jhon Deyner |
| **Resumen del Sprint n-1 Review** | No aplica. Es el primer Sprint. |
| **Resumen de la Retrospectiva del Sprint n-1** | No aplica. Al ser el primer Sprint, el equipo no cuenta con una retrospectiva previa. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Nuestro enfoque está en ofrecer a los visitantes de ambos segmentos objetivo (Recuperation Supplier y Asset Owner) un primer punto de contacto claro con la propuesta de valor de EdgeWatch. Creemos que esto entrega confianza inicial y facilidad para decidir si la solución es relevante, a los visitantes del Landing Page. Esto se confirmará cuando un visitante pueda conocer la propuesta de valor, acceder a la información de su segmento, consultar los Términos y Condiciones y llegar desde el call-to-action correspondiente hasta la vista de registro de la Web Application. |
| Sprint 1 Velocity | 13 Story Points |
| Suma de Story Points | 13 Story Points |

**Historias de usuario incluidas en el Sprint 1**

| # Orden | User Story Id | Título | Story Points |
|---|---|---|---|
| 1 | US44 | Conocer la propuesta de valor | 3 |
| 2 | US45 | Información para Recuperation Supplier | 2 |
| 3 | US46 | Información para Asset Owner | 2 |
| 4 | US47 | Registro desde call-to-action segmentado | 2 |
| 5 | US48 | Cambio de idioma | 3 |
| 6 | US50 | Acceso a Términos y Condiciones | 1 |

#### 5.2.1.2. Aspect Leaders and Collaborators.

Para garantizar una ejecución estructurada y promover el liderazgo compartido en concordancia con el **ABET Student Outcome 5**, el equipo WebRunners definió una distribución matricial de roles y áreas de responsabilidad (aspects) para el proyecto y el Sprint 1. Bajo este enfoque, cada aspecto técnico, metodológico y de aseguramiento de calidad cuenta con un **Líder (Aspect Leader)** responsable de coordinar las actividades, velar por las buenas prácticas y asegurar el cumplimiento de los objetivos planteados, junto con **Colaboradores (Collaborators)** que participan activamente en la implementación, revisión por pares y validación cruzada.

A continuación, se detalla la asignación de roles, responsabilidades, líderes y colaboradores:

| Aspecto / Rol | Descripción de Responsabilidades | Líder (Aspect Leader) | Colaboradores (Collaborators) |
|---|---|---|---|
| **Product Owner & Gestión de Requisitos** | Definición y refinamiento del Product Backlog y Sprint Backlog, especificación de historias de usuario con criterios de aceptación Gherkin y priorización del alcance de cara a los segmentos Recuperation Supplier y Asset Owner. | Navarro Aldoradin, Carolina Celeste | Alvarez Falen, Esteban Valentino<br>Catacora Tupa, Jhon Deyner |
| **Scrum Master & Gestión Ágil** | Facilitación y conducción de las ceremonias Scrum (Planning, Daily Stand-ups, Review y Retrospectiva), remoción de impedimentos operativos y monitoreo de la velocidad del equipo (13 Story Points planificados para el Sprint 1). | Navarro Aldoradin, Carolina Celeste | — |
| **Desarrollo Frontend & UI/UX** | Diseño e implementación de la interfaz del Landing Page (HTML5 semántico, CSS3 y JavaScript), estructuración de layout responsivo multidispositivo, interactividad de componentes y sistema de internacionalización (i18n inglés/español). | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **Desarrollo Backend & Servicios API** | Sin implementación en este Sprint: definición preliminar de la arquitectura de la REST API en ASP.NET Core y de sus contratos, que se implementa en el Sprint 3. | Navarro Aldoradin, Carolina Celeste | — |
| **Gestión de Base de Datos y Persistencia** | Sin implementación en este Sprint: modelado lógico de la base de datos relacional en MySQL (4.8), cuya persistencia con Entity Framework Core se implementa en el Sprint 3. | Navarro Aldoradin, Carolina Celeste | — |
| **DevOps, SCM & Despliegue Continuo** | Administración del repositorio central y flujos de trabajo en Gitflow, definición de políticas de ramas y revisión de Pull Requests, orquestación de pipelines de CI/CD con GitHub Actions y gestión de despliegues en Firebase Hosting y Azure. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **Aseguramiento de Calidad (QA) & Accesibilidad** | Planificación de casos de prueba funcional, verificación cross-browser y responsive, y aseguramiento de estándares de accesibilidad digital WCAG 2.1 nivel AA (roles ARIA, contraste cromático, etiquetado descriptivo y navegación por teclado). | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |
| **Documentación Técnica & Trazabilidad** | Redacción y mantenimiento del Project Report según los estándares académicos de la UPC, trazabilidad de evidencias de sprint, diagramación arquitectónica en Mermaid y consolidación bibliográfica bajo normas APA. | Alvarez Falen, Esteban Valentino | Navarro Aldoradin, Carolina Celeste |

**Leadership-and-Collaboration Matrix (LACX) del Sprint 1** (L: Leader, C: Collaborator)

| Team Member (Last Name, First Name) | GitHub Username | Product Owner & Requisitos | Scrum Master | Frontend & UI/UX | Backend & API | Base de Datos | DevOps & SCM | QA & Accesibilidad | Documentación |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | L | — | L | L | — | — | C |
| Alvarez Falen, Esteban Valentino | Valentino10113 | C | — | C | — | — | C | L | L |
| Catacora Tupa, Jhon Deyner | JhonDCT | C | — | L | — | — | L | C | — |

#### 5.2.1.3. Sprint Backlog 1.

El Sprint Backlog 1 desglosa las historias de usuario priorizadas en tareas técnicas específicas de desarrollo frontend, maquetación responsiva, interactividad, internacionalización, accesibilidad y despliegue para la implementación completa del Landing Page de EdgeWatch (`edgewatch-website`). Todas las tareas fueron ejecutadas de forma íntegra y desplegadas exitosamente a producción mediante flujos automatizados de GitHub Actions hacia GitHub Pages.

| UserStoryId | UserStoryTitle | Work-Item/TaskId | Work-Item/Task Title | Description | Estimation (Hours) | AssignedTo | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|:---:|---|:---:|
| US44 | Conocer la propuesta de valor | TSK-LP-01 | Maquetación HTML de Hero, Problem y Solution | Estructuración semántica HTML5 del header, banner principal, tarjetas del problema y propuesta de valor de EdgeWatch. | 4h | Jhon Deyner Catacora Tupa | Done |
| US44 | Conocer la propuesta de valor | TSK-LP-02 | Estilos CSS responsivos para Hero y Propuesta | Implementación de estilos CSS modulares, variables cromáticas, tipografía y adaptabilidad para desktop, tablet y mobile. | 3h | Jhon Deyner Catacora Tupa | Done |
| US44 | Conocer la propuesta de valor | TSK-LP-03 | Integración de assets multimedia y video de producto | Incorporación y optimización de imágenes SVG, infografías del proceso y contenedor responsivo para el video About the Product. | 2h | Jhon Deyner Catacora Tupa | Done |
| US45 | Información para Recuperation Supplier | TSK-LP-04 | Maquetación HTML de sección Recuperation Supplier | Construcción del bloque informativo enfocado en empresas de recubrimiento HVOF, destacando trazabilidad, certificación y diagnóstico. | 3h | Jhon Deyner Catacora Tupa | Done |
| US45 | Información para Recuperation Supplier | TSK-LP-05 | Estilos y layout visual para Recuperation Supplier | Diseño de tarjetas de impacto, iconografía técnica y estilos visuales adaptables para el segmento proveedor. | 2h | Jhon Deyner Catacora Tupa | Done |
| US46 | Información para Asset Owner | TSK-LP-06 | Maquetación HTML de sección Asset Owner | Estructuración del contenido dirigido a plantas industriales mineras, enfocado en el cumplimiento de PCR y mitigación de downtime. | 3h | Jhon Deyner Catacora Tupa | Done |
| US46 | Información para Asset Owner | TSK-LP-07 | Estilos CSS y diseño responsivo para Asset Owner | Aplicación de reglas CSS, diseño en rejilla (grid) y disposición adaptable de métricas de confiabilidad para clientes mineros. | 2h | Jhon Deyner Catacora Tupa | Done |
| US47 | Registro desde call-to-action segmentado | TSK-LP-08 | Implementación de botones Call-to-Action segmentados | Creación de botones de acción en navbar, hero y secciones de segmento con redirección parametrizada para registro. | 2h | Jhon Deyner Catacora Tupa | Done |
| US47 | Registro desde call-to-action segmentado | TSK-LP-09 | Componente modal interactivo de solicitud de demo | Desarrollo del modal emergente en JavaScript para capturar datos de contacto, validación de inputs y cierre accesible. | 4h | Jhon Deyner Catacora Tupa | Done |
| US48 | Cambio de idioma | TSK-LP-10 | Creación de diccionarios de traducción (ES / EN) | Elaboración de diccionarios estructurados con todos los textos, títulos y etiquetas del Landing Page en español e inglés. | 4h | Jhon Deyner Catacora Tupa | Done |
| US48 | Cambio de idioma | TSK-LP-11 | Motor de internacionalización (i18n engine) | Implementación del script en JavaScript plano para conmutación dinámica del DOM según `data-i18n` y persistencia en LocalStorage. | 4h | Jhon Deyner Catacora Tupa | Done |
| US48 | Cambio de idioma | TSK-LP-12 | Conmutador visual de idioma (Language Switcher) | Integración de botones interactivos de selección EN/ES en el header de escritorio y menú drawer móvil con estados activos. | 2h | Jhon Deyner Catacora Tupa | Done |
| US50 | Acceso a Términos y Condiciones | TSK-LP-15 | Pie de página con enlaces legales | Pie de página con enlaces a Términos y Condiciones y Política de Privacidad, redes sociales y aviso legal, traducido en ES / EN. | 1h | Jhon Deyner Catacora Tupa | Done |

#### 5.2.1.4. Development Evidence for Sprint Review.

A continuación, se presenta el registro consolidado de la evidencia de desarrollo durante el Sprint 1 correspondiente a la implementación completa del Landing Page en el repositorio [`edgewatch-website`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website). La tabla detalla cada commit realizado bajo el estándar Conventional Commits, la rama de origen según el modelo Gitflow simplificado, el identificador hash, el mensaje de commit, el resumen de las modificaciones implementadas y la fecha de registro:

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/scafolding-setup | 218d95e | chore: first commit | Inicialización del repositorio y estructura básica de directorios. | 2026-09-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/scaffolding-setup | 0f7b5fa | chore: initial scaffolding | Configuración base del proyecto web con index.html y directorios de soporte. | 2026-09-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | bef49c4 | chore: add landing page image assets | Carga y optimización de recursos gráficos, imágenes del producto y logos. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 6559637 | style: add landing page stylesheet | Hoja de estilos CSS3 global con variables de diseño, layout y tipografía. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | fa2b508 | feat: update page metadata for landing page | Configuración de metaetiquetas SEO, Open Graph y viewport adaptable. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | fa92fb5 | feat: add site header and navigation | Construcción de navbar adaptable con menú hamburguesa para dispositivos móviles. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | b033e01 | feat: add hero section | Maquetación del banner principal con propuesta de valor y botones CTA primarios. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 9fcfbef | feat: add problem section | Bloque estructurado con las tarjetas del costo y problemática de diagnóstico. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 4a5d2c6 | feat: add HVOF provider section | Sección dedicada al segmento Recuperation Supplier y trazabilidad de lotes. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 67e0d0b | feat: add solution section | Presentación interactiva de las capacidades centrales de la plataforma EdgeWatch. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 86e0552 | feat: add plant/asset owner section | Sección enfocada en el segmento Asset Owner, confiabilidad y cumplimiento PCR. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 91f71db | feat: add how-it-works section | Sección paso a paso del flujo de captura de telemetría y diagnóstico. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 77b5656 | feat: add testimonials section | Carrusel de testimonios y validación social con clientes de la industria. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 1e51489 | feat: add real-time alerts section | Bloque explicativo del sistema de alertas en tiempo real y componentes críticos. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 69e3e3b | feat: add plans section | Tabla comparativa de planes de suscripción mensual según volumen de celdas. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | fff6dda | feat: add FAQ section | Componente interactivo tipo acordeón con preguntas y respuestas frecuentes. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 6204245 | feat: add site footer | Pie de página con enlaces a Términos y Condiciones, redes sociales y aviso legal. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | d1374ba | feat: add demo request modal | Modal emergente con formulario de contacto y solicitud de demostración. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/landing-page | 5138ba5 | feat: wire up landing page interactivity | Scripts JavaScript nativos para animaciones, control de modales y toggles. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | develop | 3f5b837 | Merge pull request #1 from feature/landing-page | Fusión formal de la rama de maquetación e interactividad en la rama develop. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | 3aee66f | feat: add i18n translation dictionaries for en/es | Definición de diccionarios de internacionalización estructurados (inglés/español). | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | 32055b1 | feat: add i18n engine to apply language and persist preference | Motor de traducción en JavaScript y guardado de idioma en LocalStorage. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | 8cef94b | style: add language switcher UI styles | Reglas de estilo visual y animación para botones de selección de idioma. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | d900b26 | feat: internationalize landing page markup | Integración de atributos data-i18n en todas las etiquetas del documento HTML. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | 9ea9f47 | feat: internationalize plans section markup | Internacionalización de términos específicos de precios y planes comerciales. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/internatiolization | a32a08d | feat: localize demo modal submit feedback | Respuestas dinámicas traducibles para el envío de solicitud de demostración. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | develop | 4090337 | Merge pull request #2 from feature/internatiolization | Integración de soporte bilingüe en develop tras aprobación de pull request. | 2026-09-12 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | 22a0929 | fix: translate missing Spanish "About the Product" footer link | Corrección de traducción faltante en enlace del producto en el footer. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | fd76769 | feat: add global accessibility CSS utilities | Utilidades CSS para visibilidad de foco de teclado y cumplimiento WCAG. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | aed7e66 | feat: add skip link and landmark roles/headings for screen readers | Enlaces directos al contenido principal e hitos semánticos ARIA en layout. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | 09b1dc4 | feat: make primary/mobile navigation and language switcher accessible | Soporte de navegación por teclado y etiquetas accesibles en menú principal. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | 8961e83 | feat: make FAQ accordion screen-reader and keyboard accessible | Control de teclado (Enter/Espacio) y aria-expanded en acordeón de FAQs. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | 91c1017 | feat: make testimonials carousel screen-reader accessible | Roles de carrusel accesible y compatibilidad completa con lectores de pantalla. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | 421c082 | feat: make demo request modal accessible | Atributos role="dialog", aria-modal="true" y gestión de foco en modal de demo. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/accessibility | cf5d263 | feat: hide remaining decorative icons and glyphs from assistive tech | Aplicación de aria-hidden="true" en iconos ornamentales para evitar ruido auditivo. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | develop | 7cade60 | Merge pull request #3 from feature/accessibility | Fusión de mejoras de accesibilidad digital WCAG 2.1 nivel AA en develop. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | main | 4dbdc9e | Release v1.0.0 | Etiquetado y publicación de la primera versión estable de producción. | 2026-09-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | develop | c67a1a1 | Merge branch 'main' into develop | Sincronización de develop con el tag de producción v1.0.0. | 2026-09-13 |

#### 5.2.1.5. Execution Evidence for Sprint Review.

A continuación, se documenta la evidencia de ejecución del Landing Page implementado y desplegado para el Sprint 1, validando el cumplimiento de cada una de las historias de usuario mediante las funcionalidades e interfaces visibles en producción:

| ID | User Story | Evidencia en Landing Page |
|:---:|---|---|
| **US44** | Conocer la propuesta de valor | Visualización de la **Hero Section** con el titular de impacto (*"Stop chasing the data that your own team already generates"*), subtítulo explicativo enfocado en procesos térmicos HVOF, botones de llamada a la acción (*Request demo* y *See how it works*), visual del producto y despliegue de las secciones **The Problem** y **The Solution** con tarjetas explicativas de valor. |
| **US45** | Información para Recuperation Supplier | Despliegue de la sección dedicada al segmento Recuperation Supplier (titulada **Recuperation Providers** en el Landing Page), detallando los dolores operativos resueltos: trazabilidad de parámetros de rociado vinculados a órdenes de trabajo (OF/WO), detección de desvíos en cabina y emisión de respaldo documental para clientes mineros. |
| **US46** | Información para Asset Owner | Presentación de la sección orientada a **Mining & Industrial Plants**, resaltando la mitigación del costo de paradas no programadas, visibilidad consolidada de componentes recubiertos y monitoreo del cumplimiento de vida útil en campo contra el PCR (*Planned Component Replacement*). |
| **US47** | Registro desde call-to-action segmentado | Integración de botones **Call-to-Action (CTA)** en la barra de navegación, hero banner y tabla de planes. Al interactuar, se despliega el **Modal de Solicitud de Demostración** con formulario accesible de contacto para derivar al usuario al registro según su perfil de organización. |
| **US48** | Cambio de idioma | Funcionamiento del componente interactivo **Language Switcher** en navbar superior y menú móvil (EN/ES). La activación conmuta de forma instantánea todo el DOM mediante el motor i18n sin refrescar la ventana y persiste la preferencia de idioma del visitante en `localStorage`. |
| **US50** | Acceso a Términos y Condiciones | El **pie de página** muestra los enlaces *Terms & Conditions* y *Privacy Policy*, traducidos por el motor i18n, que dirigen a la página de términos de la Web Application. |

#### 5.2.1.6. Services Documentation Evidence for Sprint Review.

Durante el Sprint 1 no se trabajaron endpoints documentados, ya que el alcance se centró exclusivamente en el desarrollo del Landing Page. La documentación OpenAPI comienza en el Sprint 3, junto con la implementación de la REST API.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review.

Durante el Sprint 1, se realizó el despliegue de la landing page del proyecto utilizando **GitHub Pages**.

- **Repositorio**: edgewatch-website
- **URL de producción**: <https://upc-pre-202620-1asi0730-16712-wrunners.github.io/edgewatch-website/>
- **Rama desplegada**: main

#### 5.2.1.8. Team Collaboration Insights during Sprint.

![Collaboration Insights](assets/img/chapter-v/collaboration-insights.png)

### 5.2.2. Sprint 2

En este Sprint el equipo se enfocó en construir la primera versión de la Web Application de EdgeWatch (`edgewatch-webapp`). El alcance se limitó deliberadamente a los bounded contexts que habilitan el flujo mínimo de operación de una celda HVOF desde el frontend: **IAM** (registro de organización, inicio de sesión y roles), **Billing** (selección de plan y suscripción), **Equipment** (sistemas HVOF, subsistemas, partes y recetas con rangos nominales), **Traceability** (clientes, componentes recibidos y órdenes de recuperación) y **Process Monitoring** (inicio, monitoreo, finalización e historial de sesiones de rociado). Los bounded contexts de Fault Diagnosis, Notifications y Reporting quedan fuera del Sprint. El Sprint cerró con la publicación de la versión v1.0.0 de la Web Application.

La Web Application se desarrolló con Vue 3, Vite, PrimeVue, Pinia, Vue Router y Vue I18n, organizada por bounded context en capas `domain`, `application`, `infrastructure` y `presentation`. Como el backend aún no está disponible, la aplicación consume una Fake API construida con json-server, que expone los mismos recursos bajo el prefijo `/api/v1` definidos para la REST API.

#### 5.2.2.1. Sprint Planning 2.

Resumen de la reunión de Sprint Planning realizada por el equipo al inicio del Sprint 2.

| Sprint # | Sprint 2 |
|---|---|
| **Sprint Planning Background** | |
| Fecha | 2026-09-30 |
| Hora | 8:00 PM |
| Lugar | Reunión virtual vía Google Meet |
| Preparado por | Navarro Aldoradin, Carolina Celeste |
| Asistentes (a la reunión de planning) | Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino / Catacora Tupa, Jhon Deyner |
| **Resumen del Sprint n-1 Review** | En el Sprint 1 se implementó y desplegó en GitHub Pages la primera versión del Landing Page (`edgewatch-website`), con las secciones de propuesta de valor, información por segmento, call-to-action segmentado, cambio de idioma y acceso a Términos y Condiciones (US44 a US48 y US50), integradas en develop mediante tres Pull Requests y publicadas como versión v1.0.0. |
| **Resumen de la Retrospectiva del Sprint n-1** | El equipo acordó mantener el modelo Gitflow, los Pull Requests por funcionalidad y el estándar Conventional Commits, que facilitaron la revisión y la trazabilidad de los cambios. Como punto de mejora, se decidió nombrar cada rama feature según la User Story que implementa y referenciar el ID de la historia en el título del Pull Request. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Nuestro enfoque está en ofrecer a las organizaciones del segmento Recuperation Supplier una Web Application en la que puedan registrarse, gestionar el acceso de su equipo, configurar sus celdas HVOF con sus rangos nominales, registrar los clientes, componentes y órdenes de recuperación que atienden, y ejecutar sesiones de rociado monitoreando sus parámetros en vivo. Creemos que esto entrega control y visibilidad del proceso de recubrimiento a los Ingenieros de Calidad, Supervisores y Operadores HVOF. Esto se confirmará cuando un administrador pueda registrar su organización, elegir un plan y asignar roles, y un operador pueda registrar un componente con su orden de recuperación, iniciar una sesión sobre una celda configurada, ver la clasificación de cada parámetro frente a su receta, finalizar o abortar la sesión y consultarla en el historial. |
| Sprint 2 Velocity | 54 Story Points |
| Suma de Story Points | 54 Story Points |

**Historias de usuario incluidas en el Sprint 2**

| # Orden | User Story Id | Título | Story Points |
|---|---|---|---|
| 1 | US07 | Registro de celda HVOF | 3 |
| 2 | US08 | Registro de partes de la celda | 3 |
| 3 | US09 | Configuración de rangos nominales | 3 |
| 4 | US19 | Inicio de sesión de rociado | 3 |
| 5 | US21 | Detección de parámetro fuera de rango | 5 |
| 6 | US22 | Visualización de lecturas en vivo | 5 |
| 7 | US23 | Finalización o aborto de sesión | 2 |
| 8 | US24 | Historial de sesiones por celda | 3 |
| 9 | US01 | Registro de organización | 3 |
| 10 | US02 | Inicio de sesión | 3 |
| 11 | US03 | Asignación de roles | 3 |
| 12 | US04 | Restricción de acceso por rol | 3 |
| 13 | US05 | Selección de plan | 3 |
| 14 | US06 | Consulta y vigencia de suscripción | 2 |
| 15 | US13 | Registro de cliente | 2 |
| 16 | US14 | Registro de componente recibido | 3 |
| 17 | US15 | Registro de orden de recuperación | 5 |

#### 5.2.2.2. Aspect Leaders and Collaborators.

Para el Sprint 2 el equipo WebRunners mantuvo la distribución matricial de roles definida en el Sprint 1, en concordancia con el **ABET Student Outcome 5**, ajustando las responsabilidades de cada aspecto al desarrollo de la Web Application. Cada aspecto cuenta con un **Líder (Aspect Leader)** responsable de coordinar las actividades y asegurar el cumplimiento de los objetivos, junto con **Colaboradores (Collaborators)** que participan en la implementación, la revisión por pares y la validación cruzada.

| Aspecto / Rol | Descripción de Responsabilidades | Líder (Aspect Leader) | Colaboradores (Collaborators) |
|---|---|---|---|
| **Product Owner & Gestión de Requisitos** | Selección de las User Stories del Sprint 2 según el orden del Product Backlog, refinamiento de criterios de aceptación de los bounded contexts IAM, Billing, Equipment, Traceability y Process Monitoring, y delimitación del alcance frente a los contextos que se abordarán en Sprints posteriores. | Navarro Aldoradin, Carolina Celeste | Alvarez Falen, Esteban Valentino<br>Catacora Tupa, Jhon Deyner |
| **Scrum Master & Gestión Ágil** | Facilitación de las ceremonias Scrum del Sprint 2, seguimiento del avance de las ramas feature y remoción de impedimentos, con monitoreo de la velocidad del equipo (54 Story Points planificados). | Navarro Aldoradin, Carolina Celeste | — |
| **Desarrollo Frontend & UI/UX** | Implementación de la Web Application en Vue 3 + Vite con PrimeVue y PrimeFlex, estructura por bounded context y capas DDD, stores de Pinia, enrutamiento con guards por rol e internacionalización inglés/español con Vue I18n. | Catacora Tupa, Jhon Deyner | Navarro Aldoradin, Carolina Celeste<br>Alvarez Falen, Esteban Valentino |
| **Desarrollo Backend & Servicios API** | Definición de los recursos y rutas `/api/v1` que consume la Web Application, mantenimiento de la Fake API en json-server como contrato provisional y alineamiento de sus recursos con la futura REST API en ASP.NET Core. | Catacora Tupa, Jhon Deyner | — |
| **Gestión de Base de Datos y Persistencia** | Elaboración de los datos de prueba de la Fake API (organizaciones, usuarios, roles, planes, sistemas HVOF, recetas, sesiones y lecturas) consistentes con el modelo relacional de 4.8.1. | Navarro Aldoradin, Carolina Celeste | — |
| **DevOps, SCM & Despliegue Continuo** | Administración del repositorio `edgewatch-webapp` con Gitflow, una rama feature por User Story, revisión y fusión de Pull Requests hacia develop y configuración de variables de entorno por ambiente. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **Aseguramiento de Calidad (QA) & Accesibilidad** | Verificación funcional de los flujos de registro, inicio de sesión, configuración de celdas y sesiones de rociado, pruebas de acceso por rol y revisión de contraste y legibilidad de la interfaz. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |
| **Documentación Técnica & Trazabilidad** | Actualización del Project Report con la evidencia del Sprint 2, trazabilidad entre User Stories, ramas, commits y Pull Requests, y registro de los endpoints consumidos por la Web Application. | Alvarez Falen, Esteban Valentino | Navarro Aldoradin, Carolina Celeste |

**Leadership-and-Collaboration Matrix (LACX) del Sprint 2** (L: Leader, C: Collaborator)

| Team Member (Last Name, First Name) | GitHub Username | Product Owner & Requisitos | Scrum Master | Frontend & UI/UX | Backend & API | Base de Datos | DevOps & SCM | QA & Accesibilidad | Documentación |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | L | C | — | L | — | — | C |
| Alvarez Falen, Esteban Valentino | Valentino10113 | C | — | C | — | — | C | L | L |
| Catacora Tupa, Jhon Deyner | JhonDCT | C | — | L | L | — | L | C | — |

#### 5.2.2.3. Sprint Backlog 2.

El Sprint Backlog 2 desglosa las User Stories priorizadas en tareas técnicas de la Web Application: configuración base del proyecto, entidades de dominio, assemblers y clientes de API, stores de Pinia, vistas y rutas de cada bounded context. Cada grupo de tareas se desarrolló en una rama feature del repositorio `edgewatch-webapp` y se integró en develop mediante un Pull Request.

| UserStoryId | UserStoryTitle | Work-Item/TaskId | Work-Item/Task Title | Description | Estimation (Hours) | AssignedTo | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|:---:|---|:---:|
| — | Base de la Web Application | TSK-WA-01 | Configuración del proyecto Vue 3 + Vite | Creación del proyecto, dependencias (PrimeVue, Pinia, Vue Router, Vue I18n, Axios), alias `@` y variables de entorno por ambiente. | 2h | Carolina Celeste Navarro Aldoradin | Done |
| — | Base de la Web Application | TSK-WA-02 | Fake API con json-server | Datos de prueba de todos los recursos y reescritura de rutas para exponerlos bajo `/api/v1`. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| — | Base de la Web Application | TSK-WA-03 | Layout, router y vistas base | Shell de la aplicación con toolbar, router con títulos por ruta, vistas de inicio, acerca de y 404, y vistas base de cada bounded context. | 4h | Carolina Celeste Navarro Aldoradin | Done |
| — | Base de la Web Application | TSK-WA-04 | Internacionalización de la Web Application | Diccionarios en inglés y español, LanguageSwitcher y FooterContent en el layout, y traducción de todas las vistas. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US07 | Registro de celda HVOF | TSK-WA-05 | Capa de infraestructura compartida | BaseApi con cliente Axios y BaseEndpoint con operaciones CRUD reutilizables por todos los bounded contexts. | 2h | Jhon Deyner Catacora Tupa | Done |
| US07 | Registro de celda HVOF | TSK-WA-06 | Dominio e infraestructura de sistemas HVOF | Entidades HvofSystem y Controller, assemblers y EquipmentApi para sistemas y controladores. | 3h | Jhon Deyner Catacora Tupa | Done |
| US07 | Registro de celda HVOF | TSK-WA-07 | Store y vistas de sistemas HVOF | Store de Equipment, listado de sistemas, formulario de creación/edición, detalle con pestaña de controladores y formulario de controlador. | 5h | Jhon Deyner Catacora Tupa | Done |
| US08 | Registro de partes de la celda | TSK-WA-08 | Dominio e infraestructura de subsistemas y partes | Entidades HvofSubsystem y HvofPart, assemblers y métodos de la API. | 2h | Jhon Deyner Catacora Tupa | Done |
| US08 | Registro de partes de la celda | TSK-WA-09 | Vistas de subsistemas y partes | Formularios de subsistema y parte, pestaña de subsistemas en el detalle del sistema HVOF y rutas por rol. | 4h | Jhon Deyner Catacora Tupa | Done |
| US09 | Configuración de rangos nominales | TSK-WA-10 | Entidad Recipe con validación de umbrales | Receta con aplicabilidades por tipo de componente y modelo de máquina, y validación del orden de los umbrales de parada, advertencia y rango nominal. | 3h | Jhon Deyner Catacora Tupa | Done |
| US09 | Configuración de rangos nominales | TSK-WA-11 | Formulario y pestaña de recetas | Formulario de receta con edición de bandas por parámetro, pestaña de recetas en el detalle del sistema y rutas restringidas. | 5h | Jhon Deyner Catacora Tupa | Done |
| US19 | Inicio de sesión de rociado | TSK-WA-12 | Dominio, API y store de sesiones | Entidad SpraySession, assembler, ProcessMonitoringApi y store de Process Monitoring. | 3h | Jhon Deyner Catacora Tupa | Done |
| US19 | Inicio de sesión de rociado | TSK-WA-13 | Vista de inicio de sesión de rociado | Selección del sistema HVOF, la orden de recuperación y la receta, y listado de sesiones con su estado. | 4h | Jhon Deyner Catacora Tupa | Done |
| US21 | Detección de parámetro fuera de rango | TSK-WA-14 | Clasificador de bandas de lectura | Entidad ProcessReading y clasificación de cada valor en nominal, fuera de nominal, advertencia o parada según la receta. | 3h | Jhon Deyner Catacora Tupa | Done |
| US22 | Visualización de lecturas en vivo | TSK-WA-15 | Consulta periódica de lecturas | Métodos de la API por sesión y banda, y consulta automática de lecturas cada 5 segundos con conteo por banda en el store. | 3h | Jhon Deyner Catacora Tupa | Done |
| US22 | Visualización de lecturas en vivo | TSK-WA-16 | Detalle de sesión con tarjetas de parámetros | Componente ParameterCard y vista de detalle de sesión con el valor actual, la unidad y la banda de cada parámetro. | 4h | Jhon Deyner Catacora Tupa | Done |
| US23 | Finalización o aborto de sesión | TSK-WA-17 | Completar y abortar sesión | Acciones del store, diálogo de aborto con motivo y botones de completar/abortar en el detalle de la sesión. | 3h | Jhon Deyner Catacora Tupa | Done |
| US24 | Historial de sesiones por celda | TSK-WA-18 | Filtros e indicador de desviaciones | Conteo de desviaciones por sesión y filtros por sistema HVOF, orden de recuperación y rango de fechas en el listado de sesiones. | 3h | Jhon Deyner Catacora Tupa | Done |
| US01 | Registro de organización | TSK-WA-19 | Dominio e infraestructura de registro | Entidades Organization, User y Role, SignUpCommand, assembler e IamApi. | 3h | Jhon Deyner Catacora Tupa | Done |
| US01 | Registro de organización | TSK-WA-20 | Formulario de registro | Store de IAM, formulario de registro de organización y administrador, y rutas de IAM. | 3h | Jhon Deyner Catacora Tupa | Done |
| US02 | Inicio de sesión | TSK-WA-21 | Autenticación y estado de sesión | Comando y assembler de inicio de sesión, estado de sesión con signIn/signOut en el store y formulario de inicio de sesión. | 3h | Jhon Deyner Catacora Tupa | Done |
| US02 | Inicio de sesión | TSK-WA-22 | Guard e interceptor de autenticación | Guard que protege las rutas privadas, interceptor que adjunta el token a cada petición y sección de sesión en el toolbar. | 3h | Jhon Deyner Catacora Tupa | Done |
| US03 | Asignación de roles | TSK-WA-23 | Gestión de usuarios y roles | Usuarios y roles en IamApi y en el store, listado de usuarios y formulario de asignación de roles. | 4h | Jhon Deyner Catacora Tupa | Done |
| US04 | Restricción de acceso por rol | TSK-WA-24 | Restricción de rutas por rol | Metadatos de roles en las rutas de usuarios, equipos y sesiones, y validación en el guard de autenticación. | 2h | Jhon Deyner Catacora Tupa | Done |
| US05 | Selección de plan | TSK-WA-25 | Dominio, API y store de Billing | Entidades Plan y Subscription, BillingApi, assemblers y store de Billing. | 2h | Jhon Deyner Catacora Tupa | Done |
| US05 | Selección de plan | TSK-WA-26 | Vista de selección de plan | Selección del plan Operator o Asset Owner según el tipo de organización y creación de la suscripción. | 2h | Jhon Deyner Catacora Tupa | Done |
| US06 | Consulta y vigencia de suscripción | TSK-WA-27 | Vista de detalle de suscripción | Consulta del plan, el estado y la vigencia de la suscripción, con acceso desde el toolbar. | 2h | Jhon Deyner Catacora Tupa | Done |
| — | Mejora visual | TSK-WA-28 | Ajustes de layout y contraste | Layout de ancho completo y paleta de mayor contraste en modo claro y oscuro. | 1h | Jhon Deyner Catacora Tupa | Done |
| — | Base de la Web Application | TSK-WA-29 | Datos de prueba para las funcionalidades restantes | Datos de prueba de la Fake API para los bounded contexts restantes y ejecución local de json-server con sus rutas. | 2h | Jhon Deyner Catacora Tupa | Done |
| US13 | Registro de cliente | TSK-WA-30 | Dominio, API y store de clientes | BaseApi y BaseEndpoint completos, entidad Customer, CustomerAssembler, clientes en TraceabilityApi y en el store de Traceability. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US13 | Registro de cliente | TSK-WA-31 | Vistas de clientes | Listado de clientes con acciones de edición y eliminación, formulario de creación/edición y rutas. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US14 | Registro de componente recibido | TSK-WA-32 | Dominio, API y store de componentes | Entidad Component con tipos, estados y máquina, ComponentAssembler, componentes en TraceabilityApi y en el store. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US14 | Registro de componente recibido | TSK-WA-33 | Vistas de componentes | Listado de componentes, formulario de creación/edición y rutas. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US15 | Registro de orden de recuperación | TSK-WA-34 | Dominio, API y store de órdenes de recuperación | Entidad Recuperation, RecuperationAssembler, órdenes en TraceabilityApi y en el store. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| US15 | Registro de orden de recuperación | TSK-WA-35 | Vistas de órdenes de recuperación | Listado de órdenes, formulario de creación/edición y rutas. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| — | Términos e idioma por defecto | TSK-WA-36 | Términos y Condiciones, SEO e idioma por defecto | Inglés como idioma por defecto, meta tags de SEO, etiqueta del LanguageSwitcher sincronizada con el idioma del documento y vista pública de Términos y Condiciones enlazada desde el footer. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| — | Release | TSK-WA-37 | README y release v1.0.0 | README del proyecto en reemplazo de la plantilla de Vite, CHANGELOG y versión 1.0.0. | 1h | Carolina Celeste Navarro Aldoradin | Done |

#### 5.2.2.4. Development Evidence for Sprint Review.

A continuación, se presenta el registro de la evidencia de desarrollo del Sprint 2 en el repositorio [`edgewatch-webapp`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp). La tabla detalla los commits de la rama develop bajo el estándar Conventional Commits, la rama de origen según el modelo Gitflow, el identificador hash, el mensaje de commit, el resumen de las modificaciones y la fecha de registro. Cada rama feature se integró en develop mediante un Pull Request (#1 a #15) o mediante merge directo en develop, y el Sprint cerró con la rama `release/1.0.0` que publicó la versión v1.0.0.

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | main | 5a6df8a | chore: initial commit | Inicialización del repositorio de la Web Application con la plantilla de Vue 3 + Vite. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 8d4634c | chore: update project metadata. | Actualización del nombre, descripción, autor y licencia del proyecto en package.json. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 4140a15 | chore: add dependencies. | Incorporación de PrimeVue, PrimeFlex, Pinia, Vue Router, Vue I18n, Axios y json-server. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 04ed754 | chore: add development and production environment variable files. | Archivos de variables de entorno con la URL base de la API y las rutas de cada endpoint. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | aca78d2 | chore: configure i18n, pinia, router and PrimeVue. | Configuración inicial de i18n, Pinia, Vue Router y PrimeVue en main.js. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 24fc620 | chore: add fake API data, routes and launcher. | Fake API con json-server: base de datos de prueba, reescritura de rutas /api/v1 y script de arranque. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | 91fb8fe | feat(shared): add Home, About and PageNotFound views. | Vistas compartidas de inicio, acerca de y página no encontrada. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | 77cc074 | feat(traceability): add CustomerList, ComponentList and RecuperationList views. | Vistas de listado de clientes, componentes y órdenes de recuperación (estructura base). | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | d7d4fc4 | feat(equipment): add HvofSystemList view. | Vista base del listado de sistemas HVOF. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | b46a231 | feat(process-monitoring): add SpraySessionList view. | Vista base del listado de sesiones de rociado. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | 043f2d1 | feat: add traceability, equipment and process-monitoring routes. | Rutas de los bounded contexts Traceability, Equipment y Process Monitoring. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | e39bed1 | feat(shared): add application router. | Router de la aplicación con título dinámico por ruta y página 404. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | ac43dfc | feat(shared): add Layout component and wire it into the app shell. | Componente Layout con toolbar de navegación integrado al shell de la aplicación. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | db64422 | chore: add @ path alias for src. | Alias @ hacia src en Vite y jsconfig para importaciones absolutas. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/navigate-the-application | 2106297 | feat(traceability): add recuperation list file. | Archivo de la vista de listado de órdenes de recuperación. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 0dddff3 | Merge pull request #1 from feature/navigate-the-application | Fusión de la navegación base de la Web Application en develop. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/switch-application-language | aa0500d | feat(i18n): add English ad Spanish dictionaries. | Diccionarios de traducción en inglés y español para la Web Application. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/switch-application-language | d9e040b | feat(shared): add FooterContent component. | Componente de pie de página compartido. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/switch-application-language | cd32b46 | feat(shared): translate the Layout and wire LanguageSwitcher and FooterContent. | Traducción del Layout e integración del LanguageSwitcher y el FooterContent. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/switch-application-language | 1cd21d3 | feat: translate shared and bounded-context views. | Traducción de las vistas compartidas y de los bounded contexts. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 3a6685f | Merge pull request #2 from feature/switch-application-language | Fusión del soporte bilingüe (EN/ES) de la Web Application en develop. | 2026-10-01 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | f0b4667 | chore(shared): add placeholder BaseApi and BaseEndpoint pending F3–F5. | Clases BaseApi (cliente Axios) y BaseEndpoint (operaciones CRUD genéricas). | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | cfba54f | feat(equipment): add HvofSystem and Controller entities. | Entidades de dominio HvofSystem y Controller. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | 1356f2f | feat(equipment): add HvofSystemAssembler and ControllerAssembler. | Assemblers que convierten respuestas de la API en entidades HvofSystem y Controller. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | 10f2370 | feat(equipment): add EquipmentApi, systems and controllers. | EquipmentApi con los endpoints de sistemas HVOF y controladores. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | dc367eb | feat(equipment): add HVOF system and controller translations. | Traducciones de sistemas HVOF y controladores. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | bc99396 | chore(i18n): add placeholder common and errors keys pending F3–F5. | Claves de traducción comunes y de errores reutilizadas por los formularios. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | a9a42df | feat(equipment): add equipment store, systems and controllers. | Store de Pinia de Equipment con carga, creación y edición de sistemas y controladores. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | 0bb2aa0 | feat(equipment): fill in the HvofSystemList view. | Listado de sistemas HVOF de la organización con acceso al detalle y a la creación. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | 494072a | feat(equipment): add HvofSystemForm view with create and edit modes. | Formulario de sistema HVOF con modos de creación y edición. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | a87427a | feat(equipment): add ControllerForm view. | Formulario de registro y edición de controladores PLC del sistema. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | 2182b43 | feat(equipment): add HvofSystemDetail view with the controllers tab. | Vista de detalle del sistema HVOF con la pestaña de controladores. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-systems | ce28e5d | feat(equipment): add HVOF system and controller routes. | Rutas de sistemas HVOF y controladores restringidas por rol. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | d4fb866 | Merge pull request #3 from feature/manage-hvof-systems | Fusión de la gestión de sistemas HVOF (US07) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | 155dd42 | feat(equipment): add HvofSubsystem and HvofPart entities. | Entidades de dominio HvofSubsystem y HvofPart. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | 52a9104 | feat(equipment): add subsystem and part assemblers and API methods. | Assemblers y métodos de la API para subsistemas y partes. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | 889192d | feat(equipment): add subsystem and part translations. | Traducciones de subsistemas y partes. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | e9d57b8 | chore(i18n): add placeholder customers.delete-header key pending F3. | Clave de traducción para el diálogo de eliminación reutilizado en partes. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | 91a1d03 | feat(equipment): add subsystems and parts to the equipment store. | Subsistemas y partes en el store de Equipment (carga, creación, edición y eliminación). | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | ee38b3f | feat(equipment): add HvofSubsystemForm view. | Formulario de registro y edición de subsistemas de la celda. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | c815ea6 | feat(equipment): add HvofPartForm view. | Formulario de registro de partes dentro de un subsistema. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | 6f326e5 | feat(equipment): add the subsystems tab to HvofSystemDetail. | Pestaña de subsistemas y partes en el detalle del sistema HVOF. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-hvof-subsystems | a8421ce | feat(equipment): add subsystem and part routes. | Rutas de subsistemas y partes restringidas por rol. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | f28f558 | Merge pull request #4 from feature/manage-hvof-subsystems | Fusión de la gestión de subsistemas y partes (US08) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | 8a263bc | chore(traceability): add placeholder Component entity and type translations pending F3–F5. | Entidad Component y traducciones de tipos de componente usadas por las recetas. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | c7349da | feat(equipment): add Recipe entity with threshold validator. | Entidad Recipe con validación del orden de umbrales de cada parámetro. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | 770213b | feat(equipment): add recipes assembler, API methods and store functions. | Assembler, métodos de la API y funciones del store para recetas. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | 503108d | feat(equipment): add recipe translations. | Traducciones de recetas y parámetros de proceso. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | e401a79 | feat(equipment): add RecipeForm view with applicabilities and parameter bands. | Formulario de receta con aplicabilidades por componente y bandas de parámetros. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | 90fe0d5 | feat(equipment): add the recipes tab to HvofSystemDetail. | Pestaña de recetas en el detalle del sistema HVOF. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recipes | 7b3f8d1 | feat(equipment): add recipe routes. | Rutas de recetas restringidas a los roles autorizados. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 4bc74ae | Merge pull request #5 from feature/manage-recipes | Fusión de la gestión de recetas y rangos nominales (US09) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | 8d4bf63 | chore(traceability): add placeholder TraceabilityApi and traceability store pending F3–F5. | TraceabilityApi y store de Traceability para consultar órdenes de recuperación. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | ecc8033 | feat(process-monitoring): add SpraySession entity. | Entidad de dominio SpraySession. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | 88ffe95 | feat(process-monitoring): add SpraySessionAssembler and ProcessMonitoringApi. | SpraySessionAssembler y ProcessMonitoringApi con los endpoints de sesiones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | ea643d4 | feat(process-monitoring): add spray session translations. | Traducciones de sesiones de rociado. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | b32505f | feat(process-monitoring): add process monitoring store, sessions only. | Store de Process Monitoring con la gestión de sesiones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | 36c660f | feat(process-monitoring): fill in the SpraySessionList view. | Listado de sesiones de rociado con estado, sistema y orden de recuperación. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | b7d7d9f | feat(process-monitoring): add SpraySessionStart view. | Vista para iniciar una sesión seleccionando sistema HVOF, orden y receta. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/start-spray-session | 7207a39 | feat(process-monitoring): add spray session routes. | Rutas de sesiones de rociado restringidas por rol. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 18a9a81 | Merge pull request #6 from feature/start-spray-session | Fusión del inicio de sesión de rociado (US19) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | 44d402a | feat(process-monitoring): add ProcessReading entity and band classifier. | Entidad ProcessReading y clasificador de bandas (nominal, fuera de nominal, advertencia, parada). | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | 0abc567 | feat(process-monitoring): add ProcessReadingAssembler and readings API methods. | Assembler de lecturas y métodos de la API para consultarlas por sesión y banda. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | e7b5a29 | feat(process-monitoring): add session detail translations. | Traducciones del detalle de sesión. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | d5edea6 | feat(process-monitoring): add readings, polling and band counts to the store. | Lecturas, consulta periódica cada 5 segundos y conteo por banda en el store. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | 37c6c4d | feat(process-monitoring): add ParameterCard component. | Componente ParameterCard con el último valor, la unidad y la banda del parámetro. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | 5342e73 | feat(process-monitoring): add SpraySessionDetail view with live parameter cards. | Vista de detalle de sesión con tarjetas de parámetros en vivo. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/monitor-live-readings | 23d2f27 | feat(process-monitoring): add the session detail route. | Ruta del detalle de sesión. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | f13240d | Merge pull request #7 from feature/monitor-live-readings | Fusión del monitoreo de lecturas en vivo (US21, US22) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/finish-spray-session | 08ab9b7 | feat(process-monitoring): add finish session translations. | Traducciones para finalizar y abortar sesiones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/finish-spray-session | ce61d18 | feat(process-monitoring): add completeSession and abortSession to the store. | Funciones completeSession y abortSession en el store. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/finish-spray-session | 4b3db07 | feat(process-monitoring): add AbortSessionDialog component. | Diálogo de confirmación para abortar una sesión con motivo. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/finish-spray-session | 038fc39 | feat(process-monitoring): add complete and abort actions to SpraySessionDetail. | Acciones de completar y abortar en el detalle de la sesión. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 2bdc5ad | Merge pull request #8 from feature/finish-spray-session | Fusión de la finalización de sesiones (US23) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-session-history | e821456 | feat(process-monitoring): add per-session deviation count. | Cálculo del número de desviaciones por sesión. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-session-history | feacd60 | feat(process-monitoring): add filters and deviation count to SpraySessionList. | Filtros por sistema, orden de recuperación y rango de fechas, y conteo de desviaciones en el listado de sesiones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | dc2e802 | Merge pull request #9 from feature/browse-session-history | Fusión del historial de sesiones (US24) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | b6e9b62 | feat(iam): add Organization, User, Role entities and SignUpCommand. | Entidades Organization, User y Role, y comando SignUpCommand. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | d60d9bc | feat(iam): add sign-up resource, assembler and IamApi. | Recurso, assembler de registro e IamApi. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | d3c7d95 | feat(iam): add IAM translations. | Traducciones de IAM. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | 0007489 | feat(iam): add iam store, sign-up only. | Store de IAM con el registro de organizaciones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | 80b1268 | feat(iam): add SignUpForm view. | Formulario de registro de organización y usuario administrador. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/register-a-new-organization | d698c4f | feat(iam): add IAM routes and mount them in the router. | Rutas de IAM montadas en el router de la aplicación. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | e57fbfa | Merge pull request #10 from feature/register-a-new-organization | Fusión del registro de organizaciones (US01) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | d066fd7 | feat(iam): add sign-in command, resource, assembler and API method. | Comando, recurso, assembler y método de la API para el inicio de sesión. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | d6ef8f3 | feat(iam): add session state, signIn and signOut to the iam store. | Estado de sesión, signIn y signOut en el store de IAM. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | 0700798 | feat(iam): add SignInForm view and route. | Formulario de inicio de sesión y su ruta. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | e61e31f | feat(iam): add authenticationGuard and protect the routes. | Guard de autenticación que protege las rutas privadas. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | 77dd307 | feat(iam): add iamInterceptor to BaseApi. | Interceptor que adjunta el token de sesión a cada petición de BaseApi. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | 5774e05 | feat(shared): add AuthenticationSection and filter the toolbar by session and organization type. | Sección de autenticación en el toolbar y menú filtrado por sesión y tipo de organización. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-in-and-manage-the-session | 9c7a555 | refactor: take organization and operator from the iam store. | La organización y el operador se obtienen del store de IAM en lugar de valores fijos. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | d1879ce | Merge pull request #11 from feature/sign-in-and-manage-the-session | Fusión del inicio de sesión y gestión de sesión (US02) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-user-roles | 14ad676 | chore: add missing roles to the fake API. | Roles faltantes agregados a la Fake API. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-user-roles | 1ea9da9 | feat(iam): add users and roles to IamApi and the iam store. | Usuarios y roles en IamApi y en el store de IAM. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-user-roles | edf43e2 | feat(iam): add user and role translations. | Traducciones de usuarios y roles. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-user-roles | 801e34f | feat(iam): add UserList and UserRoleForm views. | Listado de usuarios y formulario de asignación de roles. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-user-roles | 15eda2d | feat(iam): add user routes guarded by role and role-based access to equipment and sessions. | Rutas de usuarios protegidas por rol y acceso por rol a equipos y sesiones. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 0208d78 | Merge pull request #12 from feature/manage-user-roles | Fusión de la gestión de roles y restricción de acceso (US03, US04) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/select-subscription-plan | b116fee | feat(billing): add Plan and Subscription entities. | Entidades de dominio Plan y Subscription. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/select-subscription-plan | 23fe0e4 | feat(billing): add billing infrastructure and store. | BillingApi, assemblers y store de Billing. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/select-subscription-plan | 5cf7729 | feat(billing): add billing translations. | Traducciones de Billing. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/select-subscription-plan | 877cf40 | feat(billing): add PlanSelection and SubscriptionDetail views. | Vistas de selección de plan y detalle de suscripción. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/select-subscription-plan | 086b8c7 | feat(billing): add billing routes and the subscription toolbar option. | Rutas de Billing y opción de suscripción en el toolbar. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | be565ab | Merge pull request #13 from feature/select-subscription-plan | Fusión de la selección de plan y consulta de suscripción (US05, US06) en develop. | 2026-10-04 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/improve-layout-styles | e6b84fd | style: use full-width layout, higher-contrast palette and black toolbar text | Layout de ancho completo, paleta de mayor contraste y texto negro en el toolbar. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 4926616 | Merge pull request #14 from feature/improve-layout-styles | Fusión de las mejoras de estilos del layout en develop. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-mock-data | d618a3e | chore: add mock data for features F6-F16 and run the local json-server with routes. | Datos de prueba de la Fake API para las funcionalidades restantes y ejecución local de json-server con sus rutas. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 8135559 | Merge pull request #15 from feature/add-mock-data | Fusión de los datos de prueba de la Fake API en develop. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | 8fde758 | refactor(shared): complete BaseApi and BaseEndpoint. | Implementación completa de BaseApi y BaseEndpoint. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | 3a831ac | feat(traceability): add Customer entity. | Entidad de dominio Customer. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | ddec0a2 | feat(traceability): add CustomerAssembler. | Assembler de clientes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | 6ed45c3 | feat(traceability): add customers to TraceabilityApi. | Endpoints de clientes en TraceabilityApi. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | efbd4a3 | feat(traceability): add customer translations. | Traducciones de clientes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | 759f6e0 | feat(traceability): add customers to the traceability store. | Clientes en el store de Traceability. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | c5f9190 | feat(traceability): fill in the CustomerList view with edit and delete actions. | Listado de clientes con acciones de edición y eliminación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | 520b8a9 | feat(traceability): add CustomerForm view with create and edit modes. | Formulario de cliente con modos de creación y edición. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-customers | e59dc22 | feat(traceability): add the create and edit customer routes. | Rutas de creación y edición de clientes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | fc8d2bf | feat(traceability): complete the Component entity with types, statuses and machine. | Entidad Component con tipos, estados y datos de la máquina. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | d5df9c4 | feat(traceability): add ComponentAssembler. | Assembler de componentes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | 9a01c4e | feat(traceability): add components to TraceabilityApi. | Endpoints de componentes en TraceabilityApi. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | bbe8889 | feat(traceability): add component translations. | Traducciones de componentes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | b5db518 | feat(traceability): add components to the traceability store. | Componentes en el store de Traceability. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | 64d8914 | feat(traceability): fill in the ComponentList view. | Listado de componentes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | 20eae28 | feat(traceability): add ComponentForm view with create and edit modes. | Formulario de componente con modos de creación y edición. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-components | cbe0583 | feat(traceability): add the create and edit component routes. | Rutas de creación y edición de componentes. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | dea3490 | feat(traceability): add Recuperation entity. | Entidad de dominio Recuperation. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | be7bff6 | feat(traceability): add RecuperationAssembler. | Assembler de órdenes de recuperación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | fd7b166 | feat(traceability): add recuperations to TraceabilityApi. | Endpoints de órdenes de recuperación en TraceabilityApi. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | 81d9a28 | feat(traceability): add recuperation translations. | Traducciones de órdenes de recuperación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | 6fda7d5 | feat(traceability): add recuperations to the traceability store. | Órdenes de recuperación en el store de Traceability. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | b1c867e | feat(traceability): fill in the RecuperationList view. | Listado de órdenes de recuperación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | 5ff5e16 | feat(traceability): add RecuperationForm view with create and edit modes. | Formulario de orden de recuperación con modos de creación y edición. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/manage-recuperations | 95db887 | feat(traceability): add the create and edit recuperation routes. | Rutas de creación y edición de órdenes de recuperación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | e553910 | fix(i18n): use English as the default language. | Inglés como idioma por defecto de la aplicación. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | 1d569fc | feat(shared): add SEO meta tags and set English as the document language. | Meta tags de SEO e idioma del documento en inglés. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | 4fa6282 | feat(shared): add language switcher label and terms and conditions translations. | Traducciones de la etiqueta del LanguageSwitcher y de los Términos y Condiciones. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | b034e6c | feat(shared): label the LanguageSwitcher and sync the document language. | Etiqueta accesible del LanguageSwitcher y sincronización del idioma del documento. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | 12c1850 | feat(shared): add TermsAndConditions view. | Vista de Términos y Condiciones. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | fc8fc26 | feat(shared): add the public terms route and the footer link. | Ruta pública de Términos y Condiciones y enlace desde el footer. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/terms-and-default-language | c8614b5 | docs: replace the Vite template README with the project README. | README del proyecto en reemplazo de la plantilla de Vite. | 2026-10-05 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | release/1.0.0 | 1f70a90 | chore(release): 1.0.0. | Versión 1.0.0 de la Web Application y su CHANGELOG. | 2026-10-05 |

#### 5.2.2.5. Execution Evidence for Sprint Review.

A continuación, se documenta la evidencia de ejecución de la Web Application para el Sprint 2, validando cada User Story mediante las funcionalidades e interfaces disponibles en la aplicación ejecutada localmente contra la Fake API:

| ID | User Story | Evidencia en Web Application |
|:---:|---|---|
| **US07** | Registro de celda HVOF | En **Equipment > HVOF Systems** (`/equipment/hvof-systems`) se listan los sistemas HVOF de la organización. Los roles autorizados registran y editan un sistema y, desde su detalle, registran sus **controladores PLC** en la pestaña correspondiente. |
| **US08** | Registro de partes de la celda | En la pestaña **Subsystems** del detalle del sistema HVOF se registran los subsistemas de la celda (por ejemplo, alimentador de polvo o sistema de enfriamiento) y, dentro de cada uno, sus **partes**, que pueden agregarse o eliminarse. |
| **US09** | Configuración de rangos nominales | En la pestaña **Recipes** se crea o edita una receta con su especificación de polvo, las combinaciones de tipo de componente y modelo de máquina a las que aplica, y por cada parámetro el setpoint, el rango nominal y los umbrales de advertencia y parada. El formulario impide guardar umbrales desordenados. |
| **US19** | Inicio de sesión de rociado | En **Spray Sessions > Start session** (`/process-monitoring/spray-sessions/new`) el operador selecciona el sistema HVOF, la orden de recuperación y la receta, e inicia la sesión, que queda registrada en estado en curso. |
| **US21** | Detección de parámetro fuera de rango | Cada lectura se clasifica frente a la receta en **nominal**, **fuera de nominal**, **advertencia** o **parada**. La banda se muestra con color y etiqueta en cada tarjeta de parámetro y se resume en el conteo por banda de la sesión. |
| **US22** | Visualización de lecturas en vivo | El detalle de sesión (`/process-monitoring/spray-sessions/:id`) presenta una **ParameterCard** por parámetro con su último valor y unidad, y actualiza las lecturas automáticamente cada 5 segundos mientras la sesión está en curso. |
| **US23** | Finalización o aborto de sesión | Desde el detalle de una sesión en curso, el operador la **completa** o la **aborta**; el aborto solicita confirmación y motivo en un diálogo. La consulta periódica de lecturas se detiene al cerrar la sesión. |
| **US24** | Historial de sesiones por celda | El listado de sesiones muestra estado, sistema, orden de recuperación y **número de desviaciones** de cada sesión, con filtros por sistema HVOF, orden de recuperación y rango de fechas. |
| **US01** | Registro de organización | El formulario **Sign Up** (`/iam/sign-up`) registra, en un formulario por pasos, la organización con su nombre, RUC (validado en 11 dígitos) y tipo (Recuperation Supplier o Asset Owner) junto con su usuario administrador. |
| **US02** | Inicio de sesión | El formulario **Sign In** (`/iam/sign-in`) autentica al usuario y guarda la sesión. Las rutas privadas redirigen al inicio de sesión cuando no hay sesión activa, y el toolbar muestra el usuario y la opción de cerrar sesión. |
| **US03** | Asignación de roles | En **Users** (`/iam/users`), el administrador de la organización consulta los usuarios y asigna sus roles (administrador, ingeniero de calidad, supervisor de mantenimiento, operador HVOF, supervisor de operación, entre otros). |
| **US04** | Restricción de acceso por rol | El guard de autenticación valida el rol y el tipo de organización antes de cada navegación: el menú se adapta a la sesión y al tipo de organización, y las rutas restringidas (por ejemplo, crear sistemas o recetas) redirigen al inicio si el usuario no tiene el rol requerido. |
| **US05** | Selección de plan | En **Plans** (`/billing/plans`) el administrador elige el plan **Operator** o **Asset Owner** con su precio mensual y sus límites, y se crea la suscripción de la organización. |
| **US06** | Consulta y vigencia de suscripción | En **Subscription** (`/billing/subscription`), accesible desde el toolbar, se consulta el plan contratado, el estado y las fechas de vigencia de la suscripción. |
| **US13** | Registro de cliente | En **Customers** (`/traceability/customers`) se listan los clientes de la organización y se registran o editan con su razón social, RUC y sede; el listado incluye acciones de edición y eliminación. |
| **US14** | Registro de componente recibido | En **Components** (`/traceability/components`) se registra un componente con su cliente, número de serie, part number, tipo, estado y máquina de origen, y se edita desde el listado. |
| **US15** | Registro de orden de recuperación | En **Recuperations** (`/traceability/recuperations`) se registra la orden de recuperación con su OF y WO vinculada a un componente y su cliente; las órdenes registradas quedan disponibles al iniciar una sesión de rociado. |

#### 5.2.2.6. Services Documentation Evidence for Sprint Review.

Durante el Sprint 2 no se documentaron endpoints en OpenAPI, ya que la REST API en ASP.NET Core aún no se ha implementado. La Web Application consume una Fake API en json-server que expone los recursos bajo el prefijo `/api/v1`, con la misma estructura de rutas prevista para la REST API. Las rutas se configuran mediante variables de entorno, de modo que al disponer del backend solo cambia la URL base. A continuación se listan los endpoints consumidos en este Sprint:

| Bounded Context | Endpoint | Métodos | Uso en la Web Application | User Stories |
|---|---|---|---|---|
| IAM | `/api/v1/organizations` | GET, POST | Registro y consulta de la organización del usuario | US01, US02 |
| IAM | `/api/v1/users` | GET, POST, PATCH | Registro del administrador, inicio de sesión (Fake API) y asignación de roles | US01, US02, US03 |
| IAM | `/api/v1/roles` | GET | Catálogo de roles para asignar a los usuarios | US03, US04 |
| Billing | `/api/v1/plans` | GET | Planes disponibles con precio y límites | US05 |
| Billing | `/api/v1/subscriptions` | GET, POST | Creación y consulta de la suscripción de la organización | US05, US06 |
| Equipment | `/api/v1/hvofSystems` | GET, POST, PUT | Registro, edición y consulta de sistemas HVOF | US07 |
| Equipment | `/api/v1/controllers` | GET, POST, PUT | Registro y edición de controladores PLC del sistema | US07 |
| Equipment | `/api/v1/hvofSubsystems` | GET, POST, PUT | Registro y edición de subsistemas | US08 |
| Equipment | `/api/v1/hvofParts` | GET, POST, DELETE | Registro y eliminación de partes de un subsistema | US08 |
| Equipment | `/api/v1/recipes` | GET, POST, PUT, PATCH | Recetas con aplicabilidades y rangos por parámetro | US09 |
| Traceability | `/api/v1/customers` | GET, POST, PUT, DELETE | Registro, edición, eliminación y consulta de clientes | US13 |
| Traceability | `/api/v1/components` | GET, POST, PUT | Registro, edición y consulta de componentes recibidos | US14 |
| Traceability | `/api/v1/recuperations` | GET, POST, PUT | Registro y edición de órdenes de recuperación y consulta al iniciar una sesión | US15, US19 |
| Process Monitoring | `/api/v1/spraySessions` | GET, POST, PATCH | Inicio, listado, finalización y aborto de sesiones | US19, US23, US24 |
| Process Monitoring | `/api/v1/processReadings` | GET | Lecturas de una sesión, ordenadas por tiempo y filtradas por banda | US21, US22, US24 |

En producción, los endpoints `/api/v1/authentication/sign-in` y `/api/v1/authentication/sign-up` reemplazarán la autenticación simulada sobre `/users` y `/organizations`, que solo se usa en desarrollo.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review.

Al cierre del Sprint 2 la versión v1.0.0 de la Web Application se desplegó en **Firebase Hosting**, según el esquema descrito en 5.1.4. Como la REST API aún no estaba disponible, la versión publicada consume la Fake API desplegada en Vercel, que expone los mismos recursos bajo `/api/v1`.

- **Repositorio**: edgewatch-webapp
- **Rama integrada**: develop (Pull Requests #1 a #15)
- **Versión publicada**: v1.0.0 (rama `release/1.0.0`, 2026-10-05)
- **URL de producción**: <https://edgewatch-webapp-10050010.web.app/>
- **Fake API en producción**: <https://edgewatch-mock-api.vercel.app/api/v1>
- **Fecha de publicación en Firebase Hosting**: 2026-10-06
- **Ejecución local de la Fake API**: `npm run api` (json-server en el puerto 3000)
- **Ejecución local de la Web Application**: `npm run dev` (servidor de desarrollo de Vite)

#### 5.2.2.8. Team Collaboration Insights during Sprint.

La siguiente tabla resume la actividad registrada en la rama develop del repositorio `edgewatch-webapp` durante el Sprint 2:

| Integrante | Ramas feature trabajadas | Commits | Pull Requests fusionados |
|---|---|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | feature/navigate-the-application, feature/switch-application-language, feature/manage-customers, feature/manage-components, feature/manage-recuperations, feature/terms-and-default-language, release/1.0.0 (y configuración inicial en develop) | 52 | 2 |
| Catacora Tupa, Jhon Deyner | feature/add-mock-data, feature/manage-hvof-systems, feature/manage-hvof-subsystems, feature/manage-recipes, feature/start-spray-session, feature/monitor-live-readings, feature/finish-spray-session, feature/browse-session-history, feature/register-a-new-organization, feature/sign-in-and-manage-the-session, feature/manage-user-roles, feature/select-subscription-plan, feature/improve-layout-styles | 74 | 13 |

### 5.2.3. Sprint 3

En este Sprint el equipo construyó la REST API de EdgeWatch (`edgewatch-platform`) y conectó a ella la Web Application (`edgewatch-webapp`), que hasta el Sprint 2 consumía una Fake API. La REST API cubre los bounded contexts **IAM**, **Equipment**, **Traceability**, **Process Monitoring**, **Fault Diagnosis** y **Reporting**, sobre un **Shared Kernel** con eventos de dominio. La Web Application incorporó las vistas de Fault Diagnosis y Reporting, gráficos de tendencia, análisis de sesiones, un dashboard de operaciones y un flujo de Quick Start, además del tema visual de la marca. En el Landing Page (`edgewatch-website`) se agregó el acceso al inicio de sesión de la Web Application. Billing se mantiene sobre la Fake API y los bounded contexts de Notifications quedan para un Sprint posterior.

La REST API se desarrolló en C# con ASP.NET Core 10, Entity Framework Core 10 y MySQL, organizada por bounded context en las capas `Domain`, `Application`, `Infrastructure` e `Interfaces`. Los command services devuelven `Result<T>` con un `Error` de dominio, que `ProblemDetailsFactory` convierte en respuestas RFC 9457 localizadas en inglés y español. Los aggregates registran eventos de dominio que se publican con Cortex.Mediator al guardar la unidad de trabajo; así, Fault Diagnosis abre casos de falla al recibir el evento `OutOfBandReadingDetectedEvent` de Process Monitoring. La autenticación usa JWT con contraseñas cifradas con BCrypt, y la documentación se genera con OpenAPI y Scalar. El Sprint cerró con las versiones v1.0.1 de la REST API, v2.0.1 de la Web Application y v1.1.0 del Landing Page.

#### 5.2.3.1. Sprint Planning 3.

Resumen de la reunión de Sprint Planning realizada por el equipo al inicio del Sprint 3.

| Sprint # | Sprint 3 |
|---|---|
| **Sprint Planning Background** | |
| Fecha | 2026-10-06 |
| Hora | 8:00 PM |
| Lugar | Reunión virtual vía Google Meet |
| Preparado por | Navarro Aldoradin, Carolina Celeste |
| Asistentes (a la reunión de planning) | Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino / Catacora Tupa, Jhon Deyner |
| **Resumen del Sprint n-1 Review** | En el Sprint 2 se implementó la versión v1.0.0 de la Web Application (`edgewatch-webapp`) en Vue 3, con los bounded contexts IAM, Billing, Equipment, Traceability y Process Monitoring (54 Story Points), integrados en develop mediante quince Pull Requests y desplegados en Firebase Hosting contra una Fake API publicada en Vercel. |
| **Resumen de la Retrospectiva del Sprint n-1** | El equipo valoró la organización por bounded context y capas DDD, que facilitó dividir el trabajo por User Story, y la Fake API como contrato provisional del backend. Como puntos de mejora, se acordó distribuir las ramas feature entre todos los integrantes, implementar la REST API para dejar de depender de datos simulados y documentar cada endpoint con OpenAPI desde su primera versión. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Nuestro enfoque está en ofrecer a las organizaciones del segmento Recuperation Supplier una plataforma conectada a una REST API real, en la que sus sesiones de rociado queden persistidas, las lecturas fuera de banda abran casos de falla con su causa probable y cada sesión u orden de recuperación pueda documentarse en un reporte PDF. Creemos que esto entrega trazabilidad persistente y evidencia de calidad a los Ingenieros de Calidad, Supervisores de Mantenimiento y Operadores HVOF. Esto se confirmará cuando un usuario autenticado con JWT pueda configurar una celda con su receta publicada, registrar una orden de recuperación, ejecutar una sesión cuyas lecturas fuera de banda generen casos de falla, atender y resolver esos casos, y generar el reporte PDF de la sesión y el certificado de calidad de la orden. |
| Sprint 3 Velocity | 78 Story Points |
| Suma de Story Points | 78 Story Points |

**Historias de usuario incluidas en el Sprint 3**

| # Orden | User Story Id | Título | Story Points |
|---|---|---|---|
| 1 | TS07 | Registro de componente | 3 |
| 2 | TS08 | Registro de orden de recuperación | 3 |
| 3 | TS03 | Registro de celda HVOF | 3 |
| 4 | TS04 | Configuración de rangos nominales | 3 |
| 5 | TS09 | Inicio de sesión de rociado | 3 |
| 6 | TS10 | Ingesta de lecturas de telemetría | 8 |
| 7 | TS11 | Consulta de lecturas de una sesión | 3 |
| 8 | US25 | Apertura automática de caso de falla | 8 |
| 9 | US26 | Diagnóstico asistido por reglas causa-efecto | 8 |
| 10 | US28 | Gestión del catálogo de reglas | 5 |
| 11 | US27 | Confirmación de causa raíz | 3 |
| 12 | US30 | Consulta de casos de falla | 3 |
| 13 | TS12 | Consulta de casos de falla | 3 |
| 14 | TS13 | Confirmación de causa raíz | 2 |
| 15 | US18 | Cierre y entrega de orden | 3 |
| 16 | US35 | Emisión de certificado de calidad | 8 |
| 17 | US36 | Reporte de sesión | 3 |
| 18 | TS01 | Registro de organización y administrador | 3 |
| 19 | TS02 | Autenticación de usuario | 3 |

#### 5.2.3.2. Aspect Leaders and Collaborators.

Para el Sprint 3 el equipo WebRunners mantuvo la distribución matricial de roles definida en los Sprints anteriores, en concordancia con el **ABET Student Outcome 5**, ajustando las responsabilidades de cada aspecto al desarrollo de la REST API y a la integración de la Web Application con ella. Cada aspecto cuenta con un **Líder (Aspect Leader)** responsable de coordinar las actividades y asegurar el cumplimiento de los objetivos, junto con **Colaboradores (Collaborators)** que participan en la implementación, la revisión por pares y la validación cruzada.

| Aspecto / Rol | Descripción de Responsabilidades | Líder (Aspect Leader) | Colaboradores (Collaborators) |
|---|---|---|---|
| **Product Owner & Gestión de Requisitos** | Selección de las User Stories y Technical Stories del Sprint 3 según el orden del Product Backlog, refinamiento de los criterios de aceptación de Fault Diagnosis y Reporting, y definición de las transiciones válidas de órdenes, recetas, sesiones y casos de falla. | Navarro Aldoradin, Carolina Celeste | Alvarez Falen, Esteban Valentino<br>Catacora Tupa, Jhon Deyner |
| **Scrum Master & Gestión Ágil** | Facilitación de las ceremonias Scrum del Sprint 3, seguimiento de las ramas feature de los tres repositorios y remoción de impedimentos, con monitoreo de la velocidad del equipo (78 Story Points planificados). | Navarro Aldoradin, Carolina Celeste | — |
| **Desarrollo Frontend & UI/UX** | Conexión de la Web Application con la REST API (JWT, Problem Details localizados y sub-recursos anidados), vistas de Fault Diagnosis y Reporting, gráficos de tendencia, análisis de sesiones, dashboard de operaciones, Quick Start y tema visual de la marca EdgeWatch. | Catacora Tupa, Jhon Deyner | Navarro Aldoradin, Carolina Celeste<br>Alvarez Falen, Esteban Valentino |
| **Desarrollo Backend & Servicios API** | Implementación de la REST API en ASP.NET Core: Shared Kernel con eventos de dominio, aggregates, command y query services, facades entre bounded contexts, controladores REST con Problem Details localizados y documentación OpenAPI. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner<br>Navarro Aldoradin, Carolina Celeste |
| **Gestión de Base de Datos y Persistencia** | Configuración de Entity Framework Core con MySQL, convención snake_case, auditoría de entidades, identificadores fuertemente tipados y migraciones de cada bounded context, aplicadas automáticamente al iniciar la API. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **DevOps, SCM & Despliegue Continuo** | Administración de los repositorios con Gitflow, una rama por funcionalidad, ramas `release/*` etiquetadas con Semantic Versioning y CHANGELOG, Dockerfile de la REST API, variables de entorno por ambiente y publicación del Landing Page. | Catacora Tupa, Jhon Deyner | Navarro Aldoradin, Carolina Celeste<br>Alvarez Falen, Esteban Valentino |
| **Aseguramiento de Calidad (QA) & Accesibilidad** | Verificación de los endpoints desde Scalar y de los flujos de la Web Application contra la REST API, corrección de errores de navegación y del Quick Start, y actualización de dependencias con vulnerabilidades conocidas. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |
| **Documentación Técnica & Trazabilidad** | README de la REST API y de la Web Application, actualización del Project Report con la evidencia del Sprint 3 y trazabilidad entre User Stories, ramas, commits y versiones publicadas. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |

**Leadership-and-Collaboration Matrix (LACX) del Sprint 3** (L: Leader, C: Collaborator)

| Team Member (Last Name, First Name) | GitHub Username | Product Owner & Requisitos | Scrum Master | Frontend & UI/UX | Backend & API | Base de Datos | DevOps & SCM | QA & Accesibilidad | Documentación |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | L | C | C | — | C | — | — |
| Alvarez Falen, Esteban Valentino | Valentino10113 | C | — | C | L | C | C | L | L |
| Catacora Tupa, Jhon Deyner | JhonDCT | C | — | L | C | L | L | C | C |

#### 5.2.3.3. Sprint Backlog 3.

El Sprint Backlog 3 desglosa las User Stories y Technical Stories priorizadas en tareas técnicas de la REST API, de la Web Application y del Landing Page. Cada grupo de tareas se desarrolló en una rama de su repositorio y se integró en develop mediante Pull Request o merge.

| UserStoryId | UserStoryTitle | Work-Item/TaskId | Work-Item/Task Title | Description | Estimation (Hours) | AssignedTo | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|:---:|---|:---:|
| — | Base de la REST API | TSK-API-01 | Configuración del proyecto y Shared Kernel inicial | Solución ASP.NET Core, paquetes, configuración por ambiente, AppDbContext, BaseRepository, UnitOfWork, auditoría, Problem Details localizados, rutas kebab-case, CORS, OpenAPI y Scalar. | 6h | Esteban Valentino Alvarez Falen | Done |
| — | Base de la REST API | TSK-API-02 | Conversión y validación de enumeraciones | Conversión de enumeraciones a UPPER_SNAKE_CASE en persistencia y atributo `EnumValue` para validar recursos. | 2h | Jhon Deyner Catacora Tupa | Done |
| — | Base de la REST API | TSK-API-03 | Actualización del Shared Kernel | AggregateRoot con eventos de dominio y Cortex.Mediator, Result y Error, identificadores fuertemente tipados, behaviors de comandos, manejador global de excepciones, esquema Bearer en OpenAPI y Dockerfile. | 6h | Esteban Valentino Alvarez Falen | Done |
| TS03 | Registro de celda HVOF | TSK-API-04 | Registro y consulta de sistemas HVOF | Aggregate HvofSystem, persistencia, migración `AddHvofSystems` y endpoints de registro y consulta. | 4h | Esteban Valentino Alvarez Falen | Done |
| TS03 | Registro de celda HVOF | TSK-API-05 | Subsistemas, partes y controladores | Entidades y sub-recursos `/hvof-systems/{id}/subsystems`, `/parts` y `/controllers` con su persistencia y mensajes localizados. | 5h | Carolina Celeste Navarro Aldoradin | Done |
| TS03 | Registro de celda HVOF | TSK-API-06 | Edición de equipos | Comandos y endpoints de actualización de sistemas, subsistemas, controladores, partes y recetas, y eliminación de partes. | 4h | Esteban Valentino Alvarez Falen | Done |
| TS04 | Configuración de rangos nominales | TSK-API-07 | Recetas con bandas de umbral | Aggregate Recipe con parámetros, aplicabilidades, bandas de umbral y ciclo DRAFT → ACTIVE → RETIRED, y facade de Equipment con snapshots de bandas. | 6h | Esteban Valentino Alvarez Falen | Done |
| TS07 | Registro de componente | TSK-API-08 | Clientes y componentes recibidos | Aggregates Customer (con RUC) y RecoveredComponent, servicios, migraciones `AddCustomers` y `AddComponents`, y sus endpoints. | 6h | Jhon Deyner Catacora Tupa | Done |
| TS08 | Registro de orden de recuperación | TSK-API-09 | Órdenes de recuperación | Aggregate Recuperation con sesiones vinculadas, validación de cliente y componente, migración `AddRecuperations` y endpoints. | 5h | Jhon Deyner Catacora Tupa | Done |
| US18 | Cierre y entrega de orden | TSK-API-10 | Transiciones de estado de la orden | `PATCH /api/v1/recuperations/{id}` con las transiciones RECEIVED → IN_PROGRESS → COMPLETED → DELIVERED / REWORK; la entrega devuelve el componente a IN_SERVICE. | 2h | Jhon Deyner Catacora Tupa | Done |
| — | Corrección de persistencia | TSK-API-11 | Columnas de fecha de las órdenes | Conversión explícita de las columnas DateOnly para el proveedor de MySQL y migración `FixRecuperationDateColumns`. | 1h | Esteban Valentino Alvarez Falen | Done |
| TS01 | Registro de organización y administrador | TSK-API-12 | Dominio y servicios de IAM | Aggregates Organization y User, entidad Role, comandos de sign-up, sign-in y asignación de roles, siembra de roles y facade de IAM. | 5h | Jhon Deyner Catacora Tupa | Done |
| TS02 | Autenticación de usuario | TSK-API-13 | Tokens JWT y autorización | Hashing con BCrypt, servicio de tokens JWT, middleware de autorización, atributos `Authorize` / `AllowAnonymous` y migración `AddIam`. | 5h | Jhon Deyner Catacora Tupa | Done |
| TS01 / TS02 | Registro y autenticación | TSK-API-14 | Endpoints de IAM | Controladores de usuarios, tokens, roles y organizaciones, y exigencia de usuario autenticado en Equipment y Traceability. | 3h | Jhon Deyner Catacora Tupa | Done |
| TS09 | Inicio de sesión de rociado | TSK-API-15 | Aggregate SpraySession | Sesión con bandas congeladas de la receta, comandos de inicio, finalización y aborto, y servicios externos hacia Equipment y Traceability. | 5h | Jhon Deyner Catacora Tupa | Done |
| TS10 | Ingesta de lecturas de telemetría | TSK-API-16 | Ingesta y clasificación de lecturas | `POST /api/v1/spray-sessions/{id}/readings` con clasificación de cada lectura por banda y evento de lectura fuera de banda. | 5h | Jhon Deyner Catacora Tupa | Done |
| TS11 | Consulta de lecturas de una sesión | TSK-API-17 | Lecturas y desviaciones | Endpoints de lecturas en orden temporal con filtro por banda y de conteo de desviaciones de la sesión. | 2h | Jhon Deyner Catacora Tupa | Done |
| US25 / US26 | Apertura automática y diagnóstico de fallas | TSK-API-18 | Casos de falla por reglas causa-efecto | Aggregates FaultRule y FaultCase, reglas por defecto por organización y apertura de casos desde el evento de lectura fuera de banda, con coincidencia de reglas y periodo de enfriamiento. | 6h | Carolina Celeste Navarro Aldoradin | Done |
| US28 / US27 / TS12 / TS13 | Reglas y casos de falla | TSK-API-19 | Endpoints de Fault Diagnosis | Controladores de reglas (solo administradores) y de casos de falla con atención y resolución registrando al usuario. | 4h | Carolina Celeste Navarro Aldoradin | Done |
| — | Migración de contextos | TSK-API-20 | Migración de Equipment, Process Monitoring y Fault Diagnosis | Migración `AddEquipmentProcessMonitoringAndFaultDiagnosis`. | 1h | Carolina Celeste Navarro Aldoradin | Done |
| US35 / US36 | Certificado y reporte de sesión | TSK-API-21 | Bounded context Reporting | Aggregates ReportTemplate y GeneratedReport, plantillas estándar sembradas por organización, endpoints y migración `AddReporting`. | 6h | Carolina Celeste Navarro Aldoradin | Done |
| — | Documentación y release | TSK-API-22 | README y releases de la REST API | README con bounded contexts, endpoints y configuración, CHANGELOG, normalización de finales de línea y versiones v1.0.0 y v1.0.1. | 2h | Jhon Deyner Catacora Tupa / Carolina Celeste Navarro Aldoradin | Done |
| TS01 / TS02 / TS09 | Integración con la REST API | TSK-WA-38 | Conexión de la Web Application con la plataforma | Variables de entorno hacia la REST API, header Accept-Language, sub-recursos anidados, sesión con JWT, registro, asignación de roles, equipos y sesiones a través de la plataforma; Billing permanece en la Fake API. | 6h | Carolina Celeste Navarro Aldoradin | Done |
| TS11 | Consulta de lecturas de una sesión | TSK-WA-39 | Gráficos de tendencia | Chart.js, tema con colores de banda, gráficos de tendencia por parámetro y de distribución por banda, y pestañas de tarjetas en vivo y tendencias. | 5h | Jhon Deyner Catacora Tupa | Done |
| TS11 | Consulta de lecturas de una sesión | TSK-WA-40 | Análisis de sesión | Vista de análisis con estadísticas, desviación normalizada frente a los umbrales y exportación CSV. | 5h | Esteban Valentino Alvarez Falen | Done |
| US30 / US27 / US28 | Casos y reglas de falla | TSK-WA-41 | Vistas de Fault Diagnosis | Entidades, FaultDiagnosisApi, store, listado de casos con atención y resolución y listado de reglas con diálogo de creación y edición. | 5h | Jhon Deyner Catacora Tupa | Done |
| — | Dashboard de operaciones | TSK-WA-42 | Dashboard para proveedores | KpiCard y gráficos de sesiones por día y de casos de falla por parámetro en la vista de inicio. | 4h | Jhon Deyner Catacora Tupa | Done |
| — | Tema de marca | TSK-WA-43 | Tema visual EdgeWatch | Preset de PrimeVue con la marca y barra lateral con navegación agrupada. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| — | Quick Start | TSK-WA-44 | Aprovisionamiento de planta demo | Servicio que crea sistema HVOF, subsistemas, receta, cliente, componente y orden, con checklist de la sesión y estado vacío del dashboard. | 4h | Jhon Deyner Catacora Tupa | Done |
| — | Quick Start | TSK-WA-45 | Correcciones del Quick Start y la navegación | Navegación de la barra lateral, errores de la plataforma visibles, reutilización de órdenes abiertas y reintento del número de orden. | 3h | Esteban Valentino Alvarez Falen | Done |
| US35 / US36 | Certificado y reporte de sesión | TSK-WA-46 | Reportes PDF | API y store de Reporting, constructor de plantillas con vista previa, generación de PDF con jsPDF desde la sesión y registro de reportes generados. | 6h | Carolina Celeste Navarro Aldoradin / Jhon Deyner Catacora Tupa | Done |
| — | Seguridad y release | TSK-WA-47 | Dependencias, documentación y releases | Actualización de jsPDF y dependencias auditadas, README, licencia de PrimeUI y versiones v2.0.0 y v2.0.1. | 3h | Esteban Valentino Alvarez Falen / Carolina Celeste Navarro Aldoradin | Done |
| — | Landing Page | TSK-LP-13 | Enlace de inicio de sesión | Botón de inicio de sesión en la navegación de escritorio y móvil que dirige a la Web Application, y versión v1.1.0. | 1h | Jhon Deyner Catacora Tupa | Done |
| — | Despliegue | TSK-API-23 | Despliegue de la REST API en Azure | App Service (.NET 10) y Azure Database for MySQL, variables de entorno de producción, workflow de GitHub Actions desde `main` y CORS hacia la Web Application. | 4h | Carolina Celeste Navarro Aldoradin | Done |
| — | Despliegue | TSK-WA-48 | Despliegue de la Web Application en Azure | `.env.production` hacia la REST API en Azure, App Service (Node 22 + pm2), workflow de GitHub Actions y versiones v2.0.2 y v2.0.3. | 3h | Carolina Celeste Navarro Aldoradin | Done |
| — | Landing Page | TSK-LP-14 | Identidad visual compartida con la Web Application | Paleta navy/naranja, tipografía y mockup del dashboard en el hero. | 2h | Carolina Celeste Navarro Aldoradin | Done |
| — | Landing Page | TSK-LP-15 | Secciones About, contacto y CTAs por segmento | Secciones About the Product y About the Team con los videos, contacto y redes en el footer, CTAs hacia el registro del segmento en la Web Application, y versión v1.2.0. | 3h | Carolina Celeste Navarro Aldoradin | Done |

#### 5.2.3.4. Development Evidence for Sprint Review.

A continuación, se presenta el registro de la evidencia de desarrollo del Sprint 3 en los repositorios [`edgewatch-platform`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform), [`edgewatch-webapp`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp) y [`edgewatch-website`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website). La tabla detalla los commits integrados en develop bajo el estándar Conventional Commits, la rama de origen según el modelo Gitflow, el identificador hash, el mensaje de commit, el resumen de las modificaciones y la fecha de registro. En `edgewatch-platform`, las ramas de Traceability se rebasaron unas sobre otras, por lo que el historial de develop contiene copias de sus commits; la tabla registra solo los que introducen trabajo nuevo en cada rama.

**REST API (`edgewatch-platform`)**

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | main | 7d07cad | chore: initial commit. | Inicialización del repositorio y de la solución de la REST API en ASP.NET Core. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 809f357 | chore: configure packages, database connection and environments. | Paquetes de EF Core, MySQL, OpenAPI y Scalar, cadena de conexión y archivos de configuración por ambiente. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-shared-kernel | bff761d | feat(shared): add shared kernel persistence, problem details and localization. | AppDbContext, BaseRepository, UnitOfWork, interceptor de auditoría, Problem Details localizados y recursos en inglés y español. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-shared-kernel | 89ce8aa | feat(shared): add application startup configuration with localization, CORS and OpenAPI. | Configuración de arranque con rutas kebab-case, localización, CORS, OpenAPI y Scalar. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 55ed65f | Merge pull request #1 from feature/add-shared-kernel | Fusión del Shared Kernel inicial en develop. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-hvof-system | 319110b | chore: stop tracking build output. | Exclusión de las carpetas de compilación del control de versiones. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-hvof-system | 2f427b5 | feat(equipment): add HvofSystem aggregate, value objects, command and repository contract. | Aggregate HvofSystem, value objects HvofSystemCode, FuelType y HvofSystemStatus, comando de registro y contrato de repositorio. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-hvof-system | e4a5931 | feat(equipment): add HvofSystem persistence configuration, repository and migration. | Configuración del modelo, repositorio y migración `AddHvofSystems`. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-hvof-system | f16b4f3 | feat(equipment): add register HVOF system endpoint with localized problem details. | Endpoint `POST /api/v1/hvof-systems` con errores localizados para código inválido o duplicado. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 41bdd5d | Merge pull request #2 from feature/register-hvof-system | Fusión del registro de sistemas HVOF (TS03) en develop. | 2026-11-02 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/retrieve-hvof-systems | e657e6e | feat(equipment): add HVOF system queries and retrieval endpoints. | Queries por id y por organización y endpoints de consulta de sistemas HVOF. | 2026-11-03 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | c0fffdc | Merge pull request #3 from feature/retrieve-hvof-systems | Fusión de la consulta de sistemas HVOF en develop. | 2026-11-03 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | chore/untrack-build-files | e18bee4 | chore: stop build output. | Retiro de los artefactos de compilación ya versionados. | 2026-11-03 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | e646cef | Merge pull request #4 from chore/untrack-build-files | Fusión de la limpieza de artefactos de compilación en develop. | 2026-11-03 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | refactor/shared-enum-helpers | 700a939 | refactor(shared): add reusable UPPER_SNAKE enum conversion and enum value validation. | Conversión reutilizable de enumeraciones a UPPER_SNAKE_CASE y atributo `EnumValue` para validar recursos. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | refactor/shared-enum-helpers | 13825ba | chore: fix gitignore | Ajuste del `.gitignore` del repositorio. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | a9e6e7d | Merge pull request #5 from refactor/shared-enum-helpers | Fusión de los helpers de enumeraciones del Shared Kernel en develop. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-customers | ef5a82a | feat(traceability): add Customer aggregate, Ruc value object, commands, queries and repository contract. | Aggregate Customer, value object Ruc, comandos, queries y contrato de repositorio. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-customers | 4ff3023 | feat(traceability): add customer command and query services. | Command y query services de clientes. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-customers | b5e9389 | feat(traceability): add customer persistence configuration, repository and AddCustomers migration. | Configuración del modelo, repositorio y migración `AddCustomers`. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-customers | 1c9dca4 | feat(traceability): add customers endpoints with localized problem details. | Endpoints de registro, consulta y actualización de clientes con errores localizados. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | c74101d | Merge pull request #6 from feature/manage-customers | Fusión de la gestión de clientes en develop. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-components | 8074124 | feat(traceability): add RecoveredComponent aggregate with type and status enums. | Aggregate RecoveredComponent con las enumeraciones ComponentType y ComponentStatus. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-components | a3220e7 | feat(traceability): add component command and query services. | Command y query services de componentes. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-components | d34d5dc | feat(traceability): add component persistence configuration, repository and AddComponents migration. | Configuración del modelo, repositorio y migración `AddComponents`. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-components | 934a5fc | feat(traceability): add components endpoints with localized problem details. | Endpoints de registro, consulta (con filtro por cliente) y actualización de componentes. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 44a11f4 | Merge pull request #7 from feature/manage-components | Fusión de la gestión de componentes recibidos (TS07) en develop. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recuperations | 31639d2 | feat(traceability): add Recuperation aggregate with status transitions and linked sessions. | Aggregate Recuperation con transiciones de estado y sesiones de rociado vinculadas. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recuperations | 8144536 | feat(traceability): add recuperation command and query services with component status effects. | Command y query services de órdenes con actualización del estado del componente. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recuperations | 87fa908 | feat(traceability): add recuperation persistence with owned linked sessions and AddRecuperations migration. | Persistencia de órdenes con sesiones vinculadas como owned entities y migración `AddRecuperations`. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recuperations | 8d7c45d | feat(traceability): add recuperations endpoints with status transition. | Endpoints de apertura, consulta, actualización y cambio de estado de órdenes de recuperación. | 2026-11-07 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 54e396e | chore: add mediator, bcrypt and jwt packages. | Paquetes de Cortex.Mediator, BCrypt y JWT. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 7e6f2b7 | feat(shared): add domain event, aggregate root and entity id contracts. | Contratos de evento de dominio, aggregate root e identificador de entidad. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 2322067 | feat(shared): add domain error model and application result. | Modelo de error de dominio y Result de aplicación. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 9a74af5 | feat(shared): add event handler contract and domain events dispatch interceptor. | Contrato de event handler e interceptor que despacha los eventos de dominio al guardar. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 3a06b18 | feat(shared): add strongly typed id value converter. | Conversor de valores para identificadores fuertemente tipados. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 07537e4 | feat(shared): add logging, exception handling and transaction command behaviors. | Behaviors de logging, manejo de excepciones y transacción para los comandos. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | ace07d5 | feat(shared): add common and error message resources. | Recursos de mensajes comunes y de error. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 27097cb | feat(shared): add problem details factory and global exception handler. | ProblemDetailsFactory y manejador global de excepciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | d5497bc | feat(shared): add bearer security scheme transformer for open api. | Transformer de OpenAPI con el esquema de seguridad Bearer. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | b0eaa70 | refactor(equipment): turn hvof system into an aggregate root raising a registered event. | HvofSystem como aggregate root que emite el evento de registro. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | ba4b392 | refactor(equipment): add equipment errors and migrate the hvof system command service to the shared result. | Errores de Equipment y command service de sistemas HVOF migrado al Result compartido. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 1e41e8e | refactor(equipment): map results to problem details with the equipment action result assembler. | Conversión de resultados a Problem Details con el assembler de Equipment. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | 423f53d | chore: register mediator, interceptors, localizers and problem details factory. | Registro de mediator, interceptores, localizadores y ProblemDetailsFactory. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/upgrade-shared-kernel | e3a2435 | chore: add dockerfile. | Dockerfile multietapa para compilar y publicar la API. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 0efc5cc | Merge branch 'feature/upgrade-shared-kernel' into develop | Fusión de la actualización del Shared Kernel en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | e47c396 | feat(iam): add value objects, role entity and user roles. | Value objects, entidad Role y roles de usuario. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 0d97600 | feat(iam): add organization and user aggregates with registered events. | Aggregates Organization y User con eventos de registro. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | b6d66f0 | feat(iam): add sign-up, sign-in, assign roles and seed roles commands. | Comandos de sign-up, sign-in, asignación de roles y siembra de roles. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | b7dcb79 | feat(iam): add user, role and organization queries. | Queries de usuarios, roles y organizaciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 633879d | feat(iam): add iam errors and repository contracts. | Errores de IAM y contratos de repositorio. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | b38062d | feat(iam): add hashing and token outbound service contracts. | Contratos de los servicios de hashing y de tokens. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 177b7a1 | feat(iam): add command and query service contracts. | Contratos de los command y query services. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | c4faa83 | feat(iam): add user and role command services. | Command services de usuarios y roles. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 9d4dfe8 | feat(iam): add user, role and organization query services. | Query services de usuarios, roles y organizaciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 69c7e94 | feat(iam): add user registered event handler. | Event handler del registro de usuario. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 577fd06 | feat(iam): add iam context facade. | Facade del contexto IAM para los demás bounded contexts. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 7e77db4 | feat(iam): add bcrypt hashing service. | Servicio de hashing de contraseñas con BCrypt. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 327718c | feat(iam): add jwt token settings and service. | Configuración y servicio de tokens JWT. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 9060905 | feat(iam): add request authorization middleware and authorize attributes. | Middleware de autorización de peticiones y atributos Authorize y AllowAnonymous. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 72a2804 | feat(iam): add entity framework configuration and repositories. | Configuración de Entity Framework Core y repositorios de IAM. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 7b223a0 | feat(iam): add sign-up, sign-in, user, role and organization resources. | Recursos de sign-up, sign-in, usuarios, roles y organizaciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 28a48c3 | feat(iam): add command and resource assemblers and the iam action result assembler. | Assemblers de comandos y recursos y assembler de resultados de IAM. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 9d5e3fa | feat(iam): add users, tokens, roles and organizations controllers. | Controladores de usuarios, tokens, roles y organizaciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 78410f2 | feat(iam): add iam error and validation messages in english and spanish. | Mensajes de error y validación de IAM en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | 40dd81e | feat(iam): require a signed-in user on equipment and traceability endpoints. | Exigencia de usuario autenticado en los endpoints de Equipment y Traceability. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-iam-bounded-context | e2c2653 | chore: register iam services, token settings, authorization middleware and role seeding. | Registro de servicios de IAM, configuración de tokens, middleware de autorización y siembra de roles. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 41bc5a7 | Merge branch 'feature/add-iam-bounded-context' into develop | Fusión del bounded context IAM (TS01, TS02) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 024d9eb | feat(equipment): add subsystem, part, device and protocol value objects. | Value objects de subsistemas, partes, dispositivos y protocolos. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 355318b | feat(equipment): add hvof subsystem, hvof part and controller entities. | Entidades HvofSubsystem, HvofPart y Controller. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | fd92306 | feat(equipment): compose the hvof system aggregate with subsystems and controllers. | Aggregate HvofSystem compuesto por subsistemas y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 386e60e | feat(equipment): add subsystem, part and controller commands and queries. | Comandos y queries de subsistemas, partes y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 64ca65b | feat(equipment): add subsystem and controller errors and repository composition loading. | Errores de subsistemas y controladores y carga de la composición en el repositorio. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 9e23d95 | feat(equipment): handle subsystem, part and controller commands and queries. | Manejo de los comandos y queries de subsistemas, partes y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 642c23e | feat(equipment): configure subsystems, parts and controllers persistence. | Persistencia de subsistemas, partes y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 102b315 | feat(equipment): add subsystem, part and controller resources and assemblers. | Recursos y assemblers de subsistemas, partes y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 66967e5 | feat(equipment): add subsystem and controller sub-resource controllers. | Controladores REST de los sub-recursos de subsistemas y controladores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/register-subsystems-and-controllers | 58baaa0 | feat(equipment): add subsystem and controller messages in english and spanish. | Mensajes de subsistemas y controladores en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 60669be | Merge branch 'feature/register-subsystems-and-controllers' into develop | Fusión del registro de subsistemas, partes y controladores en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | d22a64a | feat(equipment): add recipe status, unit category, reading band and threshold bands value objects. | Value objects de estado de receta, categoría de unidad, banda de lectura y bandas de umbral. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 386749e | feat(equipment): add recipe parameter entity. | Entidad RecipeParameter. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 222eef2 | feat(equipment): add recipe aggregate with publication lifecycle and published event. | Aggregate Recipe con ciclo de publicación y evento de publicación. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 8e216eb | feat(equipment): add create, publish and retire recipe commands and recipe queries. | Comandos de creación, publicación y retiro de recetas y queries de recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 4d20bc9 | feat(equipment): add recipe errors and repository contract. | Errores de recetas y contrato de repositorio. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 60143cc | feat(equipment): add recipe command and query services. | Command y query services de recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 0808c24 | feat(equipment): add equipment context facade with recipe band snapshots. | Facade del contexto Equipment con snapshots de las bandas de la receta. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 6a68fae | feat(equipment): configure recipe persistence and repository. | Persistencia y repositorio de recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | ad7596c | feat(equipment): add recipe resources and assemblers. | Recursos y assemblers de recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | a6544d9 | feat(equipment): add recipes controller. | Controlador REST de recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | d4532fc | feat(equipment): add recipe messages in english and spanish. | Mensajes de recetas en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/manage-recipes | 690e9e8 | chore: register recipe services and equipment context facade. | Registro de los servicios de recetas y de la facade de Equipment. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 409b66a | Merge branch 'feature/manage-recipes' into develop | Fusión de la gestión de recetas (TS04) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | e1fadfc | feat(traceability): add traceability context facade. | Facade del contexto Traceability. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | d4cc137 | feat(process-monitoring): add session status, abort reason, band and recipe band snapshot value objects. | Value objects de estado de sesión, motivo de aborto, banda y snapshot de bandas de la receta. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 1f66f3a | feat(process-monitoring): add process reading entity. | Entidad ProcessReading. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | b3d4139 | feat(process-monitoring): add spray session aggregate with frozen recipe bands and deviation events. | Aggregate SpraySession con bandas congeladas de la receta y eventos de desviación. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 329cfac | feat(process-monitoring): add start, complete, abort and ingest readings commands and queries. | Comandos de inicio, finalización, aborto e ingesta de lecturas, y queries de sesiones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | b5d4ae4 | feat(process-monitoring): add process monitoring errors and repository contracts. | Errores de Process Monitoring y contratos de repositorio. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 370c87d | feat(process-monitoring): add external equipment and traceability services. | Servicios externos hacia Equipment y Traceability (anti-corruption layer). | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | b23a1c7 | feat(process-monitoring): add spray session command and query services. | Command y query services de sesiones de rociado. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | c565769 | feat(process-monitoring): add spray session started event handler. | Event handler del inicio de sesión que vincula la sesión a la orden de recuperación. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 27c1f2d | feat(process-monitoring): configure spray session and process reading persistence. | Persistencia de sesiones de rociado y lecturas de proceso. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 9c8e284 | feat(process-monitoring): add session and reading resources and assemblers. | Recursos y assemblers de sesiones y lecturas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 5ed1b85 | feat(process-monitoring): add spray sessions controller with readings and deviations. | Controlador de sesiones de rociado con lecturas y desviaciones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 0b7482c | feat(process-monitoring): add messages in english and spanish. | Mensajes de Process Monitoring en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/monitor-spray-sessions | 0b78758 | chore: register process monitoring services and traceability context facade. | Registro de servicios de Process Monitoring y de la facade de Traceability. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 01e736e | Merge branch 'feature/monitor-spray-sessions' into develop | Fusión del monitoreo de sesiones de rociado (TS09, TS10, TS11) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 37fcebc | fix(process-monitoring): make the abort reason conversion explicit for nullable enums. | Conversión explícita del motivo de aborto para enumeraciones nulables. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 284cb85 | feat(fault-diagnosis): add fault band and fault case status value objects. | Value objects de banda de falla y estado del caso de falla. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | b65147b | feat(fault-diagnosis): add fault rule and fault case aggregates with opened event. | Aggregates FaultRule y FaultCase con evento de apertura. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 5de85db | feat(fault-diagnosis): add rule, seed, open, acknowledge and resolve commands and queries. | Comandos y queries de reglas, siembra, apertura, atención y resolución de casos. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 7fab059 | feat(fault-diagnosis): add fault diagnosis errors and repository contracts. | Errores de Fault Diagnosis y contratos de repositorio. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 77b7aa3 | feat(fault-diagnosis): add fault rule command service with the default rules. | Command service de reglas con las reglas por defecto. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | e7c4cb0 | feat(fault-diagnosis): add fault case command service with rule matching and cooldown. | Command service de casos de falla con coincidencia de reglas y periodo de enfriamiento. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | bf7a56b | feat(fault-diagnosis): add fault rule and fault case query services. | Query services de reglas y casos de falla. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 81752c2 | feat(fault-diagnosis): open fault cases from out of band reading events. | Apertura de casos de falla a partir de los eventos de lecturas fuera de banda. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | c865c90 | feat(fault-diagnosis): configure fault rule and fault case persistence. | Persistencia de reglas y casos de falla. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 8d13936 | feat(fault-diagnosis): add resources and assemblers. | Recursos y assemblers de Fault Diagnosis. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | 9229652 | feat(fault-diagnosis): add fault rules and fault cases controllers. | Controladores de reglas y casos de falla. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | be043e6 | feat(fault-diagnosis): add messages in english and spanish. | Mensajes de Fault Diagnosis en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/diagnose-faults | ff288c5 | chore: register fault diagnosis services. | Registro de los servicios de Fault Diagnosis. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | f446c21 | Merge branch 'feature/diagnose-faults' into develop | Fusión del diagnóstico de fallas (US25, US26, US28, TS12, TS13) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | ce2ae4f | feat(iam): add iam migration. | Migración `AddIam`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/update-equipment | b9748d5 | fix(shared): remove the duplicated machine model validation message. | Eliminación del mensaje de validación duplicado del modelo de máquina. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/update-equipment | 85ea447 | feat(equipment): add update and remove part commands and the editable behavior of systems, subsystems, controllers and recipes. | Comandos de actualización y de eliminación de partes y comportamiento editable de sistemas, subsistemas, controladores y recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/update-equipment | 06cd3da | feat(equipment): handle update and remove part commands. | Manejo de los comandos de actualización y de eliminación de partes. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/update-equipment | e4803c8 | feat(equipment): add update endpoints for systems, subsystems, controllers, parts and recipes. | Endpoints de actualización de sistemas, subsistemas, controladores, partes y recetas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/update-equipment | 046d568 | feat(equipment): add update messages in english and spanish. | Mensajes de actualización en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | df836f3 | Merge branch 'feature/update-equipment' into develop | Fusión de la edición de equipos en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 9eba0fb | feat(equipment): add equipment, process monitoring and fault diagnosis migration. | Migración `AddEquipmentProcessMonitoringAndFaultDiagnosis`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/document-platform | 368cdc1 | docs: add the platform readme with bounded contexts, endpoints and setup. | README de la plataforma con los bounded contexts, endpoints y configuración. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | e9a15ff | Merge branch 'feature/document-platform' into develop | Fusión de la documentación de la plataforma en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | fix/recuperation-date-columns | 98c3862 | fix(traceability): convert the recuperation DateOnly columns explicitly for the MySQL provider. | Conversión explícita de las columnas DateOnly de las órdenes de recuperación para el proveedor de MySQL. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 2f8c5c3 | Merge branch 'fix/recuperation-date-columns' into develop | Fusión de la corrección de columnas de fecha en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | fix/recuperation-date-columns | 7a94c42 | chore(traceability): add the FixRecuperationDateColumns migration. | Migración `FixRecuperationDateColumns`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | aacd154 | Merge branch 'fix/recuperation-date-columns' into develop | Fusión de la migración de corrección de fechas en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-reporting-bounded-context | deac2a5 | feat(reporting): add the report template and generated report aggregates with their commands, queries and errors. | Aggregates ReportTemplate y GeneratedReport con sus comandos, queries y errores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-reporting-bounded-context | 45efe3e | feat(reporting): add the command and query services with the standard templates seeded per organization. | Command y query services con las plantillas estándar sembradas por organización. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-reporting-bounded-context | a30cc4a | feat(reporting): persist templates, sections, widgets and generated reports and register the context. | Persistencia de plantillas, secciones, widgets y reportes generados, y registro del contexto. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-reporting-bounded-context | e0e5431 | feat(reporting): expose the report templates and generated reports endpoints with localized problem details. | Endpoints de plantillas de reporte y reportes generados con Problem Details localizados. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 0249f94 | Merge branch 'feature/add-reporting-bounded-context' into develop | Fusión del bounded context Reporting en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/add-reporting-bounded-context | b2d6931 | chore(reporting): add the AddReporting migration. | Migración `AddReporting`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | b61fd0d | Merge branch 'feature/add-reporting-bounded-context' into develop | Fusión de la migración de Reporting en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | release/1.0.0 | 417daa3 | chore(release): bump version to 1.0.0 and add the changelog. | Versión 1.0.0 de la REST API y su CHANGELOG. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | b6a4677 | Merge branch 'release/1.0.0' into develop | Fusión de la release 1.0.0 en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/normalize-line-endings | 91a3ab9 | chore: normalize line endings to LF with .gitattributes. | Normalización de finales de línea a LF con `.gitattributes`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 6556d7d | Merge branch 'feature/normalize-line-endings' into develop | Fusión de la normalización de finales de línea en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | ed81c49 | Merge remote-tracking branch 'origin/develop' into develop | Sincronización de develop con el remoto. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | release/1.0.1 | 03ee0be | chore(release): bump version to 1.0.1 and update the changelog. | Versión 1.0.1 y actualización del CHANGELOG. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 274e2fd | Merge branch 'release/1.0.1' into develop | Fusión de la release 1.0.1 en develop. | 2026-11-11 |


| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | main | 5f51b93 | Add or update the Azure App Service build and deployment workflow config | Workflow de GitHub Actions generado por Azure para compilar y desplegar la REST API en App Service. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | 07a9609 | Merge branch 'hotfix/trim-deploy-workflow' into develop | Ajuste del workflow de despliegue integrado en develop. | 2026-11-11 |

**Web Application (`edgewatch-webapp`)**

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 12b1ba5 | Merge branch 'release/1.0.0' into develop | Fusión de la release 1.0.0 en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | 9fdafed | chore: point the environments to the EdgeWatch Platform and the fake API only for billing. | Variables de entorno apuntando a la EdgeWatch Platform, con la Fake API solo para Billing. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | 65ae5d9 | feat(shared): add Accept-Language, nested sub-resources and problem details messages to the HTTP layer. | Header Accept-Language, sub-recursos anidados y mensajes de Problem Details en la capa HTTP. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | 45d9976 | feat(iam): sign in with tokens, sign up with users and assign roles through the platform. | Inicio de sesión con tokens, registro con usuarios y asignación de roles a través de la plataforma. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | 84183c0 | feat(equipment): load subsystems, parts, controllers and recipes from the platform sub-resources. | Carga de subsistemas, partes, controladores y recetas desde los sub-recursos de la plataforma. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | 8f18e03 | feat(process-monitoring): start, end and feed spray sessions through the platform. | Inicio, finalización y envío de lecturas de sesiones de rociado a través de la plataforma. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | c449be0 | feat(billing): keep billing on the fake API. | Billing se mantiene sobre la Fake API. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/connect-to-platform | bd69c4b | chore: point the environments to the EdgeWatch Platform and describe the connection in the readme. | Variables de entorno de la plataforma y descripción de la conexión en el README. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 12a2d6e | Merge branch 'feature/connect-to-platform' into develop | Fusión de la conexión con la REST API en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 9d55b74 | chore: add chart.js and register the PrimeVue chart component. | Chart.js y registro del componente Chart de PrimeVue. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 930decb | feat(shared): add the chart theme with band colors and themed defaults. | Tema de gráficos con los colores de las bandas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 9f67210 | feat(process-monitoring): add reading series helpers for grouping, statistics and compliance. | Funciones de series de lecturas para agrupación, estadísticas y cumplimiento. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 1230756 | feat(process-monitoring): add parameter trend and band distribution charts. | Gráficos de tendencia por parámetro y de distribución por banda. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 362436a | feat(process-monitoring): show live cards and trends tabs in the session detail. | Pestañas de tarjetas en vivo y tendencias en el detalle de la sesión. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-parameter-trend-charts | 400dfa1 | feat(i18n): add chart translations in english and spanish. | Traducciones de los gráficos en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | b50e62f | Merge branch 'feature/add-parameter-trend-charts' into develop | Fusión de los gráficos de tendencia en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/analyze-spray-session | 2561174 | feat(shared): add csv exporter with BOM and excel friendly separator. | Exportador CSV con BOM y separador compatible con Excel. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/analyze-spray-session | 6a61a79 | feat(process-monitoring): add normalized deviation chart against the recipe thresholds. | Gráfico de desviación normalizada frente a los umbrales de la receta. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/analyze-spray-session | 5047bba | feat(process-monitoring): add the spray session analysis view with statistics, deviations and csv export. | Vista de análisis de la sesión con estadísticas, desviaciones y exportación CSV. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/analyze-spray-session | 88c3c39 | feat(process-monitoring): register the analysis route and link it from the session list and detail. | Ruta del análisis y enlaces desde el listado y el detalle de sesiones. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/analyze-spray-session | 4a0453b | feat(i18n): add session analysis translations in english and spanish. | Traducciones del análisis de sesión en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 090ba39 | Merge branch 'feature/analyze-spray-session' into develop | Fusión del análisis de sesiones en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 5576acb | feat(fault-diagnosis): add fault case and fault rule entities. | Entidades FaultCase y FaultRule. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | f4ddb2b | feat(fault-diagnosis): add assemblers and the fault diagnosis api. | Assemblers y FaultDiagnosisApi. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 5bac236 | feat(fault-diagnosis): add the fault diagnosis store. | Store de Fault Diagnosis. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 1019599 | feat(fault-diagnosis): add the fault case list with acknowledge and resolve actions. | Listado de casos de falla con acciones de atender y resolver. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 9ac55ba | feat(fault-diagnosis): add the fault rule list with create and edit dialog. | Listado de reglas de falla con diálogo de creación y edición. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 5d60724 | feat(fault-diagnosis): register the routes, the navigation option and the link from the session detail. | Rutas, opción de navegación y enlace desde el detalle de la sesión. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/browse-fault-cases | 0e6f140 | feat(i18n): add fault diagnosis translations in english and spanish. | Traducciones de Fault Diagnosis en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | eabd823 | Merge branch 'feature/browse-fault-cases' into develop | Fusión de la consulta de casos de falla (US27, US28, US30) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-operations-dashboard | 43b0c8c | feat(shared): add kpi card component. | Componente KpiCard. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-operations-dashboard | 1b2ff61 | feat(shared): add sessions per day and fault cases by parameter charts. | Gráficos de sesiones por día y de casos de falla por parámetro. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-operations-dashboard | e8a5b81 | feat(shared): turn the home into the operations dashboard for suppliers. | Inicio convertido en el dashboard de operaciones para proveedores. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-operations-dashboard | d18d566 | feat(i18n): add dashboard translations in english and spanish. | Traducciones del dashboard en inglés y español. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | e011d16 | Merge branch 'feature/add-operations-dashboard' into develop | Fusión del dashboard de operaciones en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/document-webapp | 6a5ce56 | docs: describe the fault diagnosis, charts, analysis and dashboard features. | Documentación de diagnóstico de fallas, gráficos, análisis y dashboard en el README. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 228b4f1 | Merge branch 'feature/document-webapp' into develop | Fusión de la documentación de la Web Application en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/apply-edgewatch-brand-theme | e6290fd | feat(shared): define the EdgeWatch brand preset and global styles. | Preset de marca EdgeWatch y estilos globales. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/apply-edgewatch-brand-theme | 0a107ff | feat(shared): replace the toolbar with a navy sidebar layout with grouped navigation. | Barra lateral azul marino con navegación agrupada en reemplazo del toolbar. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/apply-edgewatch-brand-theme | b3b3d26 | style(shared): align KPI cards and chart series with the brand colors. | KPI cards y series de gráficos alineadas con los colores de la marca. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | fbef34c | Merge branch 'feature/apply-edgewatch-brand-theme' into develop | Fusión del tema de marca EdgeWatch en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-quick-start | a526071 | refactor(traceability): return promises from the fetch functions of the store. | Las funciones de carga del store de Traceability devuelven promesas. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-quick-start | 8b55af9 | feat(shared): add the demo plant and the quick start service that provisions it across contexts. | Planta demo y servicio de Quick Start que la aprovisiona en todos los bounded contexts. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-quick-start | c4a2baa | feat(shared): add the quick start view with the session checklist and the dashboard empty state. | Vista Quick Start con checklist de la sesión y estado vacío del dashboard. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 37564a0 | Merge branch 'feature/add-quick-start' into develop | Fusión del Quick Start en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/sidebar-navigation-and-quick-start-errors | 9e76a74 | fix(shared): let the sidebar links navigate (the prevented click blocked the router). | Los enlaces de la barra lateral vuelven a navegar. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/sidebar-navigation-and-quick-start-errors | e9488b2 | fix(shared): show the platform error when a quick start step or the session start fails. | El Quick Start muestra el error de la plataforma cuando falla un paso o el inicio de la sesión. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | f764516 | Merge branch 'fix/sidebar-navigation-and-quick-start-errors' into develop | Fusión de las correcciones de navegación y del Quick Start en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/quick-start-recuperation-reuse | e385c8d | fix(traceability): resolve to null instead of the error count when a request fails. | El store de Traceability devuelve null cuando una petición falla. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/quick-start-recuperation-reuse | 49077a1 | fix(shared): reuse any open order of the demo component and take a free work order number when needed. | Reutilización de la orden abierta del componente demo y número de orden libre. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 5861ece | Merge branch 'fix/quick-start-recuperation-reuse' into develop | Fusión de la reutilización de órdenes del Quick Start en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/quick-start-work-order-conflicts | 6505f8b | fix(shared): retry the demo work order number with a suffix when it is taken platform-wide. | Reintento del número de orden demo con sufijo cuando ya existe en la plataforma. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | f83bb54 | Merge branch 'fix/quick-start-work-order-conflicts' into develop | Fusión de la corrección de conflictos de número de orden en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/generate-pdf-reports | 83d0b30 | feat(reporting): add the report template and generated report entities, API gateway and store. | Entidades de plantilla y reporte generado, API y store de Reporting. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/generate-pdf-reports | 8cb197f | feat(reporting): gather the session data across contexts and render templates to PDF with jsPDF. | Recolección de los datos de la sesión entre contextos y generación del PDF con jsPDF. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/generate-pdf-reports | 4151ea2 | feat(reporting): add the template builder with live preview, the templates and generated reports views. | Constructor de plantillas con vista previa en vivo y vistas de plantillas y reportes generados. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/generate-pdf-reports | a8da141 | feat(process-monitoring): generate PDF reports from the session detail and analysis views. | Generación de reportes PDF desde el detalle y el análisis de la sesión. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 4c66cb1 | Merge branch 'feature/generate-pdf-reports' into develop | Fusión de la generación de reportes PDF (US35, US36) en develop. | 2026-11-10 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | fix/upgrade-vulnerable-dependencies | 9f370fd | chore: upgrade jsPDF to 4.x and patch the audited dependencies. | jsPDF 4.x y parches de las dependencias auditadas. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | b40f821 | Merge branch 'fix/upgrade-vulnerable-dependencies' into develop | Fusión de la actualización de dependencias vulnerables en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | release/2.0.0 | 8a7914f | chore(release): bump version to 2.0.0 and update the changelog. | Versión 2.0.0 y actualización del CHANGELOG. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 62c4e23 | Merge branch 'release/2.0.0' into develop | Fusión de la release 2.0.0 en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-primeui-license-key | 14a5875 | chore: normalize line endings to LF with .gitattributes. | Normalización de finales de línea a LF con `.gitattributes`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/add-primeui-license-key | 7a89de3 | chore: configure the PrimeUI community license key for development. | Licencia comunitaria de PrimeUI para desarrollo. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | e1ac4ca | Merge branch 'feature/add-primeui-license-key' into develop | Fusión de la licencia de PrimeUI en develop. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 2ffab63 | Merge remote-tracking branch 'origin/develop' into develop | Sincronización de develop con el remoto. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | release/2.0.1 | 9209f91 | chore(release): bump version to 2.0.1 and update the changelog. | Versión 2.0.1 y actualización del CHANGELOG. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 6e9ad36 | Merge branch 'release/2.0.1' into develop | Fusión de la release 2.0.1 en develop. | 2026-11-11 |


| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 45ba133 | chore: point the production API URL to the Azure App Service domain. | `.env.production` apunta a la REST API desplegada en Azure. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | release/2.0.2 | 59071ce | chore(release): bump version to 2.0.2 and update the changelog. | Versión 2.0.2 con la configuración de producción. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | main | c5e2d90 | Add or update the Azure App Service build and deployment workflow config | Workflow de GitHub Actions para desplegar la Web Application en App Service. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | hotfix/trim-deploy-workflow | 48888b9 | ci: build with npm ci and deploy only the dist folder to App Service. | El workflow compila con `npm ci` y publica solo `dist`, servido con `pm2 serve --spa`. | 2026-11-11 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/sign-up-segment-preselect | 852d6ef | feat(iam): preselect the organization type requested by the landing page on sign-up | El registro preselecciona el segmento indicado por los CTAs del Landing Page. | 2026-11-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | release/2.0.3 | 98fbea3 | chore(release): 2.0.3 | Versión 2.0.3 y CHANGELOG. | 2026-11-13 |

**Landing Page (`edgewatch-website`)**

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/intranet-sign-in | c6ad7c0 | feat: add sign-in link to EdgeWatch intranet | Enlace de inicio de sesión hacia la Web Application en el Landing Page. | 2026-10-06 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | develop | d45ae15 | Merge branch 'feature/intranet-sign-in' into develop | Fusión del enlace de inicio de sesión en develop. | 2026-10-06 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | main | a4e0128 | Release v1.1.0 | Publicación de la versión v1.1.0 del Landing Page. | 2026-10-06 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/brand-alignment | 833b638 | style: align landing palette and typography with the EdgeWatch web application | Paleta navy/naranja y tipografía compartidas con la Web Application. | 2026-11-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/about-sections | 3ec9db6 | feat: add About the Product and About the Team sections with the published videos | Secciones About con los videos embebidos y mockup del dashboard en el hero. | 2026-11-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/about-sections | d080407 | feat: add contact details, social links and segment call-to-actions pointing to the web application | Contacto, redes sociales y CTAs por segmento hacia el registro de la Web Application. | 2026-11-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | feature/about-sections | a7f63db | docs: describe the landing page, its sections and deployment | README del Landing Page. | 2026-11-13 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website | main | ded902c | Release v1.2.0 | Publicación de la versión v1.2.0 del Landing Page en GitHub Pages. | 2026-11-13 |


#### 5.2.3.5. Execution Evidence for Sprint Review.

A continuación, se documenta la evidencia de ejecución del Sprint 3, validando cada User Story y Technical Story con la REST API ejecutada localmente contra MySQL y la Web Application conectada a ella:

| ID | User Story | Evidencia en REST API y Web Application |
|:---:|---|---|
| **TS01** | Registro de organización y administrador | `POST /api/v1/users` registra la organización y su usuario administrador (ROLE_ORG_ADMIN) y responde 201; un RUC o correo ya registrado responde 409. El formulario **Sign Up** de la Web Application usa este endpoint. |
| **TS02** | Autenticación de usuario | `POST /api/v1/tokens` valida las credenciales y emite un token JWT; las credenciales inválidas responden 401. La Web Application guarda el token y lo envía en el header `Authorization: Bearer` de cada petición; sin él, los endpoints protegidos responden 401. |
| **TS03** | Registro de celda HVOF | `POST /api/v1/hvof-systems` registra la celda y responde 409 ante un código duplicado; los sub-recursos `/subsystems`, `/parts` y `/controllers` registran su composición. En la Web Application, el detalle del sistema HVOF carga subsistemas, partes y controladores desde la plataforma. |
| **TS04** | Configuración de rangos nominales | `POST /api/v1/recipes` crea una receta en estado DRAFT con sus bandas por parámetro, y `PATCH /api/v1/recipes/{id}/status` la publica (ACTIVE, retirando la anterior) o la retira; un orden de umbrales inválido responde 422. |
| **TS07** | Registro de componente | `POST /api/v1/components` registra el componente en estado RECEIVED; un cliente inexistente responde 404 y un número de serie duplicado responde 409. |
| **TS08** | Registro de orden de recuperación | `POST /api/v1/recuperations` abre la orden en estado RECEIVED y marca el componente como IN_RECUPERATION; un número de orden duplicado responde 409. |
| **US18** | Cierre y entrega de orden | `PATCH /api/v1/recuperations/{id}` avanza la orden hasta DELIVERED, lo que devuelve el componente a IN_SERVICE; una transición inválida responde 409. |
| **TS09** | Inicio de sesión de rociado | `POST /api/v1/spray-sessions` inicia la sesión sobre un sistema HVOF y una orden de recuperación con la receta activa, cuyas bandas quedan congeladas en la sesión; el operador es el usuario autenticado. La sesión queda vinculada a la orden. |
| **TS10** | Ingesta de lecturas de telemetría | `POST /api/v1/spray-sessions/{id}/readings` almacena un lote de lecturas y clasifica cada una en nominal, fuera de nominal, advertencia o parada frente a las bandas congeladas. La Web Application envía las lecturas a la plataforma durante la sesión. |
| **TS11** | Consulta de lecturas de una sesión | `GET /api/v1/spray-sessions/{id}/readings` devuelve las lecturas en orden temporal con filtro por banda y `GET /deviations` cuenta las de advertencia y parada. En la Web Application, la pestaña **Trends** del detalle muestra la tendencia por parámetro con las bandas de la receta, y la vista **Analysis** (`/process-monitoring/spray-sessions/:id/analysis`) presenta estadísticas, desviaciones normalizadas y exportación CSV. |
| **US25** | Apertura automática de caso de falla | Cuando una lectura cae en advertencia o parada, Process Monitoring emite `OutOfBandReadingDetectedEvent` y Fault Diagnosis abre un caso de falla para la sesión, respetando el periodo de enfriamiento de la regla. |
| **US26** | Diagnóstico asistido por reglas causa-efecto | El caso de falla se abre con la causa probable y la acción recomendada de la regla que coincide con el parámetro y la banda; las reglas por defecto se siembran por organización la primera vez. |
| **US28** | Gestión del catálogo de reglas | En **Fault Rules** (`/fault-diagnosis/fault-rules`), los administradores crean y editan reglas con parámetro, banda, causa probable, acción recomendada y periodo de enfriamiento (`POST` y `PUT /api/v1/fault-rules`); otros roles reciben 403. |
| **US27 / TS13** | Confirmación de causa raíz | En **Fault Cases** (`/fault-diagnosis/fault-cases`) se atiende o resuelve un caso con notas de resolución (`PATCH /api/v1/fault-cases/{id}`); la plataforma registra al usuario y la fecha de cada acción. |
| **US30 / TS12** | Consulta de casos de falla | `GET /api/v1/fault-cases` lista los casos de la organización con filtros por sesión y estado (abierto, atendido, resuelto). La Web Application los muestra en el listado de casos y enlaza los de cada sesión desde su detalle. |
| **US36** | Reporte de sesión | Desde el detalle o el análisis de la sesión se genera el reporte PDF con jsPDF a partir de una plantilla, y se registra en `POST /api/v1/generated-reports`. En **Report Templates** (`/reporting/templates`) se personalizan las plantillas con vista previa en vivo. |
| **US35** | Emisión de certificado de calidad | Con la plantilla de certificado de calidad se genera el PDF de la orden de recuperación a partir de sus sesiones, y queda registrado en **Generated Reports** (`/reporting/generated`) con el sujeto RECUPERATION. |

Además, la Web Application incorpora el **dashboard de operaciones** en la vista de inicio (KPIs, sesiones por día y casos de falla por parámetro), el **Quick Start** (`/quick-start`), que aprovisiona una planta demo e inicia la primera sesión, y la barra lateral con el tema de la marca. En el Landing Page, el botón **Sign in** de la navegación dirige al inicio de sesión de la Web Application.

#### 5.2.3.6. Services Documentation Evidence for Sprint Review.

Durante el Sprint 3 se documentaron los endpoints de la REST API con OpenAPI, generado en `/openapi/v1.json` y presentado con Scalar en `/scalar`, con el esquema de seguridad Bearer. Cada acción del controlador declara sus códigos de respuesta con `ProducesResponseType`, de modo que la documentación incluye los esquemas de petición, respuesta y error. Todas las rutas se exponen bajo `/api/v1` en kebab-case y, salvo `POST /users`, `POST /tokens` y `GET /roles`, requieren el header `Authorization: Bearer <token>`.

| Bounded Context | Endpoint | Método | Acción | Respuestas | User Stories |
|---|---|:---:|---|---|---|
| IAM | `/api/v1/users` | POST | Registrar una organización y su administrador | 201, 400, 409 | TS01 |
| IAM | `/api/v1/tokens` | POST | Iniciar sesión y obtener el token JWT | 200, 400, 401 | TS02 |
| IAM | `/api/v1/users/me` | GET | Obtener el usuario autenticado | 200, 401 | TS02 |
| IAM | `/api/v1/users` | GET | Listar los usuarios de la organización | 200, 403 | US03 |
| IAM | `/api/v1/users/{id}` | GET | Obtener un usuario | 200, 404 | US03 |
| IAM | `/api/v1/users/{id}/roles` | PUT | Reemplazar los roles de un usuario | 200, 400, 403, 404 | US03, US04 |
| IAM | `/api/v1/roles` | GET | Listar el catálogo de roles | 200 | US03 |
| IAM | `/api/v1/organizations/{id}` | GET | Obtener una organización | 200, 404 | TS01 |
| Equipment | `/api/v1/hvof-systems` | POST | Registrar un sistema HVOF | 201, 400, 409 | TS03 |
| Equipment | `/api/v1/hvof-systems` | GET | Listar los sistemas HVOF de una organización | 200, 400 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}` | GET | Obtener un sistema HVOF | 200, 404 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}` | PUT | Actualizar un sistema HVOF | 200, 400, 404 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/subsystems` | GET | Listar los subsistemas con sus parámetros y partes | 200, 404 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/subsystems` | POST | Agregar un subsistema | 201, 400, 404, 409 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/subsystems/{subsystemId}` | PUT | Actualizar un subsistema | 200, 400, 404, 409 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/subsystems/{subsystemId}/parts` | POST | Agregar una parte a un subsistema | 201, 400, 404, 409 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/subsystems/{subsystemId}/parts/{partId}` | DELETE | Retirar una parte de un subsistema | 204, 404 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/controllers` | GET | Listar los controladores del sistema | 200, 404 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/controllers` | POST | Agregar un controlador | 201, 400, 404, 409 | TS03 |
| Equipment | `/api/v1/hvof-systems/{id}/controllers/{controllerId}` | PUT | Actualizar un controlador | 200, 400, 404 | TS03 |
| Equipment | `/api/v1/recipes` | POST | Crear una receta en estado DRAFT | 201, 400, 404, 409, 422 | TS04 |
| Equipment | `/api/v1/recipes` | GET | Listar las recetas de un sistema HVOF | 200, 400 | TS04 |
| Equipment | `/api/v1/recipes/{id}` | GET | Obtener una receta con sus parámetros | 200, 404 | TS04 |
| Equipment | `/api/v1/recipes/{id}` | PUT | Reemplazar los datos de una receta DRAFT | 200, 400, 404, 422 | TS04 |
| Equipment | `/api/v1/recipes/{id}/status` | PATCH | Publicar (ACTIVE) o retirar (RETIRED) una receta | 200, 400, 404, 422 | TS04 |
| Traceability | `/api/v1/customers` | POST | Registrar un cliente | 201, 400, 409 | US13 |
| Traceability | `/api/v1/customers` | GET | Listar clientes | 200, 400 | US13 |
| Traceability | `/api/v1/customers/{id}` | GET | Obtener un cliente | 200, 404 | US13 |
| Traceability | `/api/v1/customers/{id}` | PUT | Actualizar un cliente (el RUC no es editable) | 200, 400, 404 | US13 |
| Traceability | `/api/v1/components` | POST | Registrar un componente recibido | 201, 400, 404, 409 | TS07 |
| Traceability | `/api/v1/components` | GET | Listar componentes, con filtro por cliente | 200, 400 | TS07 |
| Traceability | `/api/v1/components/{id}` | GET | Obtener un componente | 200, 404 | TS07 |
| Traceability | `/api/v1/components/{id}` | PUT | Actualizar los datos y el estado de un componente | 200, 400, 404 | TS07 |
| Traceability | `/api/v1/recuperations` | POST | Abrir una orden de recuperación | 201, 400, 404, 409, 422 | TS08 |
| Traceability | `/api/v1/recuperations` | GET | Listar órdenes, con filtros por organización y cliente | 200, 400 | TS08 |
| Traceability | `/api/v1/recuperations/{id}` | GET | Obtener una orden con sus sesiones vinculadas | 200, 404 | TS08 |
| Traceability | `/api/v1/recuperations/{id}` | PUT | Actualizar los datos editables de una orden | 200, 400, 404 | TS08 |
| Traceability | `/api/v1/recuperations/{id}` | PATCH | Cambiar el estado de una orden | 200, 400, 404, 409 | US18 |
| Process Monitoring | `/api/v1/spray-sessions` | POST | Iniciar una sesión de rociado | 201, 400, 404, 422 | TS09 |
| Process Monitoring | `/api/v1/spray-sessions` | GET | Listar las sesiones, con filtro por orden de recuperación | 200 | TS09 |
| Process Monitoring | `/api/v1/spray-sessions/{id}` | GET | Obtener una sesión | 200, 404 | TS09 |
| Process Monitoring | `/api/v1/spray-sessions/{id}` | PATCH | Completar o abortar una sesión | 200, 400, 404, 422 | TS09 |
| Process Monitoring | `/api/v1/spray-sessions/{id}/readings` | POST | Registrar un lote de lecturas clasificadas por banda | 201, 400, 404, 422 | TS10 |
| Process Monitoring | `/api/v1/spray-sessions/{id}/readings` | GET | Listar las lecturas, con filtro por banda | 200, 404 | TS11 |
| Process Monitoring | `/api/v1/spray-sessions/{id}/deviations` | GET | Contar las lecturas de advertencia y parada | 200, 404 | TS11 |
| Fault Diagnosis | `/api/v1/fault-rules` | GET | Listar las reglas de la organización | 200 | US26, US28 |
| Fault Diagnosis | `/api/v1/fault-rules` | POST | Crear una regla (administradores) | 201, 400, 403, 409 | US28 |
| Fault Diagnosis | `/api/v1/fault-rules/{id}` | PUT | Actualizar causa, acción y enfriamiento (administradores) | 200, 400, 403, 404 | US28 |
| Fault Diagnosis | `/api/v1/fault-cases` | GET | Listar casos, con filtros por sesión y estado | 200 | US30, TS12 |
| Fault Diagnosis | `/api/v1/fault-cases/{id}` | GET | Obtener un caso de falla | 200, 404 | US30 |
| Fault Diagnosis | `/api/v1/fault-cases/{id}` | PATCH | Atender o resolver un caso | 200, 400, 404, 422 | US27, TS13 |
| Reporting | `/api/v1/report-templates` | GET | Listar las plantillas, con filtro por tipo | 200 | US35, US36 |
| Reporting | `/api/v1/report-templates/{id}` | GET | Obtener una plantilla con sus secciones | 200, 404 | US35, US36 |
| Reporting | `/api/v1/report-templates` | POST | Crear una plantilla | 201, 400, 403, 409 | US35, US36 |
| Reporting | `/api/v1/report-templates/{id}` | PUT | Reemplazar el diseño de una plantilla | 200, 400, 403, 404, 422 | US35, US36 |
| Reporting | `/api/v1/report-templates/{id}/status` | PATCH | Archivar o reactivar una plantilla | 200, 400, 403, 404, 422 | US35, US36 |
| Reporting | `/api/v1/generated-reports` | GET | Listar reportes generados, con filtro por sujeto | 200 | US35, US36 |
| Reporting | `/api/v1/generated-reports/{id}` | GET | Obtener un reporte generado | 200, 404 | US35, US36 |
| Reporting | `/api/v1/generated-reports` | POST | Registrar un reporte generado para una sesión u orden | 201, 400, 404, 422 | US35, US36 |

La documentación publicada puede consultarse en <https://edgewatch-platform-hdebf3fhabbze2ep.eastus-01.azurewebsites.net/scalar> (OpenAPI en `https://edgewatch-platform-hdebf3fhabbze2ep.eastus-01.azurewebsites.net/openapi/v1.json`).

<!-- Captura sugerida: assets/img/chapter-v/sprint-3/scalar-azure.png -->

#### 5.2.3.7. Software Deployment Evidence for Sprint Review.

Durante el Sprint 3 se desplegaron los tres productos. La REST API corre en **Azure App Service** (Linux, .NET 10) con una base de datos **Azure Database for MySQL Flexible Server**; las migraciones de EF Core se aplican al iniciar y la configuración de producción se lee de variables de entorno (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `EDGEWATCH_JWT_SECRET`, `CORS_ALLOWED_ORIGIN`, `WEBSITES_PORT`). La Web Application se compila con Vite (`.env.production` apunta a la REST API en Azure) y se sirve desde un segundo App Service (Node 22) con `pm2 serve --spa`. Ambos despliegues se ejecutan automáticamente con **GitHub Actions** en cada push a `main` (workflows `main_edgewatch-platform.yml` y `main_edgewatch-webapp.yml`). El Landing Page se publica en **GitHub Pages** desde la rama `gh-pages`, que refleja cada release de `main`.

| Producto | Repositorio | Versión | Plataforma | URL |
|---|---|:---:|---|---|
| Landing Page | edgewatch-website | v1.2.0 | GitHub Pages (rama `gh-pages`) | <https://upc-pre-202620-1asi0730-16712-wrunners.github.io/edgewatch-website/> |
| Web Application | edgewatch-webapp | v2.0.3 | Azure App Service (Node 22 + pm2), GitHub Actions desde `main` | <https://edgewatch-webapp-gmbcexdpe0e8a2gv.eastus-01.azurewebsites.net> |
| REST API | edgewatch-platform | v1.0.1 | Azure App Service (.NET 10) + Azure Database for MySQL, GitHub Actions desde `main` | <https://edgewatch-platform-hdebf3fhabbze2ep.eastus-01.azurewebsites.net> (documentación en `/scalar`) |

**Evidencias de despliegue**

| Evidencia | Descripción |
|---|---|
| Workflow de la REST API | `.github/workflows/main_edgewatch-platform.yml`: `dotnet publish` en Ubuntu con .NET 10 y despliegue con identidad administrada de Azure. |
| Workflow de la Web Application | `.github/workflows/main_edgewatch-webapp.yml`: `npm ci && npm run build` y despliegue de la carpeta `dist` con el comando de inicio `pm2 serve /home/site/wwwroot/dist --no-daemon --spa`. |
| Base de datos | Servidor `edgewatch-mysql` (MySQL 8.0, Burstable B1ms) con la base `edgewatch-wa`; acceso desde Azure habilitado y TLS obligatorio (`SslMode=Required`). |
| CORS | `CORS_ALLOWED_ORIGIN` de la REST API fijado al origen de la Web Application en Azure. |
| Releases | Platform v1.0.0 → v1.0.1, Webapp v2.0.0 → v2.0.3 y Website v1.0.0 → v1.2.0 etiquetados en GitHub con su CHANGELOG. |

<!-- Capturas sugeridas: assets/img/chapter-v/sprint-3/azure-app-services.png, github-actions-platform.png, github-actions-webapp.png, scalar-azure.png -->

- **Ejecución local de la REST API**: `dotnet run` en `EdgeWatchPlatform.API` (las migraciones se aplican al iniciar); documentación local en `http://localhost:5262/scalar`.
- **Ejecución local de la Web Application**: `npm run dev` (`.env.development` apunta a la REST API local).
- **Ejecución local del Landing Page**: abrir `index.html` o `npx serve .`.

#### 5.2.3.8. Team Collaboration Insights during Sprint.

La siguiente tabla resume la actividad registrada en la rama develop de los tres repositorios durante el Sprint 3, según los commits listados en 5.2.3.4:

| Integrante | Repositorio | Ramas trabajadas | Commits | Merges |
|---|---|---|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | edgewatch-platform | feature/register-subsystems-and-controllers, feature/diagnose-faults, feature/normalize-line-endings, release/1.0.0, release/1.0.1 | 28 | 6 |
| Navarro Aldoradin, Carolina Celeste | edgewatch-webapp | feature/connect-to-platform, feature/apply-edgewatch-brand-theme, feature/generate-pdf-reports, feature/add-primeui-license-key, release/2.0.0, release/2.0.1 | 16 | 7 |
| Alvarez Falen, Esteban Valentino | edgewatch-platform | feature/add-shared-kernel, feature/register-hvof-system, feature/retrieve-hvof-systems, chore/untrack-build-files, feature/upgrade-shared-kernel, feature/manage-recipes, fix/recuperation-date-columns | 38 | 8 |
| Alvarez Falen, Esteban Valentino | edgewatch-webapp | feature/analyze-spray-session, feature/document-webapp, fix/sidebar-navigation-and-quick-start-errors, fix/upgrade-vulnerable-dependencies | 9 | 4 |
| Catacora Tupa, Jhon Deyner | edgewatch-platform | refactor/shared-enum-helpers, feature/manage-customers, feature/manage-components, feature/manage-recuperations, feature/add-iam-bounded-context, feature/monitor-spray-sessions, feature/document-platform | 51 | 6 |
| Catacora Tupa, Jhon Deyner | edgewatch-webapp | feature/browse-fault-cases, feature/add-quick-start, feature/generate-pdf-reports | 12 | 3 |
| Catacora Tupa, Jhon Deyner | edgewatch-website | feature/intranet-sign-in, main | 2 | 1 |

El gráfico de aportes por integrante y repositorio al cierre del Sprint se presenta en la sección Project Report Collaboration Insights.

<img src="assets/img/collaboration-insights/contributions-av2.png" alt="Aportes por integrante durante el Sprint 3" width="100%">

### 5.2.4. Sprint 4

En este Sprint el equipo reforzó el aislamiento de datos entre organizaciones (*multi-tenancy*) en la REST API (`edgewatch-platform`) y en la Web Application (`edgewatch-webapp`). Hasta el Sprint 3, los listados de clientes, órdenes de recuperación, componentes, sesiones de rociado, sistemas HVOF, recetas y usuarios recibían el identificador de la organización o del recurso padre como parámetro de consulta (`?supplierOrganizationId=`, `?customerId=`, `?recuperationId=`, `?organizationId=`). En el Sprint 4 los listados de clientes, órdenes de recuperación y sesiones de rociado de la REST API resuelven la organización a partir del usuario autenticado en el token JWT, y los listados que dependen de un recurso padre se exponen como sub-recursos anidados (`/customers/{id}/components`, `/customers/{id}/recuperations`, `/recuperations/{id}/spray-sessions`). La Web Application se adaptó para consumir estos endpoints sin enviar el identificador de la organización.

El trabajo se desarrolló en ramas `feature/*` integradas en `develop` el 2026-11-28. Al cierre de esta evidencia los cambios no se han publicado en `main`, por lo que las versiones desplegadas siguen siendo v1.0.1 de la REST API y v2.0.3 de la Web Application. El Landing Page (`edgewatch-website`) no tuvo cambios en este Sprint.

#### 5.2.4.1. Sprint Planning 4.

Resumen de la reunión de Sprint Planning realizada por el equipo al inicio del Sprint 4.

| Sprint # | Sprint 4 |
|---|---|
| **Sprint Planning Background** | |
| Fecha | <!-- TODO: fecha de la reunión --> |
| Hora | <!-- TODO --> |
| Lugar | Reunión virtual vía Google Meet |
| Preparado por | Navarro Aldoradin, Carolina Celeste |
| Asistentes (a la reunión de planning) | Navarro Aldoradin, Carolina Celeste / Alvarez Falen, Esteban Valentino / Catacora Tupa, Jhon Deyner |
| **Resumen del Sprint n-1 Review** | En el Sprint 3 se implementó la REST API (`edgewatch-platform`) con los bounded contexts IAM, Equipment, Traceability, Process Monitoring, Fault Diagnosis y Reporting (78 Story Points), se conectó a ella la Web Application y se desplegaron los tres productos: la REST API (v1.0.1) y la Web Application (v2.0.3) en Azure App Service, y el Landing Page (v1.2.0) en GitHub Pages. |
| **Resumen de la Retrospectiva del Sprint n-1** | <!-- TODO: acuerdos de la retrospectiva del Sprint 3 --> |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | Nuestro enfoque está en asegurar que cada organización del segmento Recuperation Supplier consulte únicamente sus propios clientes, componentes, órdenes de recuperación, sesiones de rociado, sistemas HVOF, recetas y usuarios. Creemos que esto entrega confidencialidad y confianza en la plataforma a los Ingenieros de Calidad y Supervisores que comparten una misma instancia de EdgeWatch. Esto se confirmará cuando los listados de la REST API devuelvan solo los recursos de la organización del token y un recurso padre de otra organización responda 404. |
| Sprint 4 Velocity | <!-- TODO --> |
| Suma de Story Points | <!-- TODO --> |

**Historias de usuario refinadas en el Sprint 4**

Las historias del Sprint 4 ya se implementaron en el Sprint 3; en este Sprint se refinan sus endpoints de consulta para que dependan de la organización del usuario autenticado.

| # Orden | User Story Id | Título | Cambio en el Sprint 4 |
|---|---|---|---|
| 1 | TS07 | Registro de componente | Componentes de un cliente como sub-recurso `/customers/{id}/components` |
| 2 | TS08 | Registro de orden de recuperación | Órdenes de la organización del token y sub-recurso `/customers/{id}/recuperations` |
| 3 | TS09 | Inicio de sesión de rociado | Sesiones de la organización del token y sub-recurso `/recuperations/{id}/spray-sessions` |
| 4 | TS03 | Registro de celda HVOF | Consulta de sistemas HVOF de la organización |
| 5 | TS04 | Configuración de rangos nominales | Consulta de recetas de un sistema HVOF |
| 6 | US03 | Asignación de roles | Consulta de usuarios de la organización |

#### 5.2.4.2. Aspect Leaders and Collaborators.

Para el Sprint 4 el equipo mantuvo la distribución de liderazgo del Sprint 3, enfocando las responsabilidades de cada aspecto en el refinamiento de los endpoints de consulta y su consumo desde la Web Application.

| Aspecto / Rol | Descripción de Responsabilidades | Líder (Aspect Leader) | Colaboradores (Collaborators) |
|---|---|---|---|
| **Product Owner & Gestión de Requisitos** | Definición del alcance del Sprint 4 sobre el aislamiento de datos por organización y de los recursos anidados de Traceability y Process Monitoring. | Navarro Aldoradin, Carolina Celeste | Alvarez Falen, Esteban Valentino<br>Catacora Tupa, Jhon Deyner |
| **Scrum Master & Gestión Ágil** | Facilitación de las ceremonias del Sprint 4 y seguimiento de las ramas feature de la REST API y la Web Application. | Navarro Aldoradin, Carolina Celeste | — |
| **Desarrollo Frontend & UI/UX** | Adaptación de los clientes de API y stores de IAM, Equipment y Traceability para consumir los listados de la organización y los sub-recursos anidados. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **Desarrollo Backend & Servicios API** | Resolución de la organización desde el usuario autenticado en los listados, controladores de sub-recursos anidados y endpoints de consulta por organización. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |
| **Gestión de Base de Datos y Persistencia** | Reutilización de las consultas por organización y por recurso padre existentes, sin cambios en el esquema ni nuevas migraciones. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **DevOps, SCM & Despliegue Continuo** | Ramas `feature/*` por cambio, integración en `develop` mediante Pull Requests y merges, y preparación del siguiente release. | Catacora Tupa, Jhon Deyner | Alvarez Falen, Esteban Valentino |
| **Aseguramiento de Calidad (QA) & Accesibilidad** | Verificación de la compatibilidad entre los endpoints de la REST API y las llamadas de la Web Application en `develop`. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |
| **Documentación Técnica & Trazabilidad** | Actualización del README de la REST API y del Project Report con la evidencia del Sprint 4. | Alvarez Falen, Esteban Valentino | Catacora Tupa, Jhon Deyner |

**Leadership-and-Collaboration Matrix (LACX) del Sprint 4** (L: Leader, C: Collaborator)

| Team Member (Last Name, First Name) | GitHub Username | Product Owner & Requisitos | Scrum Master | Frontend & UI/UX | Backend & API | Base de Datos | DevOps & SCM | QA & Accesibilidad | Documentación |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | L | — | — | — | — | — | — |
| Alvarez Falen, Esteban Valentino | Valentino10113 | C | — | C | L | C | C | L | L |
| Catacora Tupa, Jhon Deyner | JhonDCT | C | — | L | C | L | L | C | C |

#### 5.2.4.3. Sprint Backlog 4.

El Sprint Backlog 4 desglosa el refinamiento de los endpoints de consulta en tareas de la REST API y de la Web Application. Cada tarea se desarrolló en una rama de su repositorio y se integró en `develop`.

| UserStoryId | UserStoryTitle | Work-Item/TaskId | Work-Item/Task Title | Description | Estimation (Hours) | AssignedTo | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|:---:|---|:---:|
| TS03 / TS04 / TS08 / US03 | Consultas por organización | TSK-API-24 | Endpoints de consulta por organización | Endpoints `POST /hvof-systems/by-organization`, `POST /recipes/by-hvof-system` y `POST /users/by-organization` con sus recursos de entrada (los de clientes y órdenes se reemplazaron en TSK-API-25). | 3h | Jhon Deyner Catacora Tupa | Done |
| TS07 / TS08 | Registro de componente y de orden | TSK-API-25 | Colecciones de Traceability por organización | `GET /customers` y `GET /recuperations` resuelven la organización desde el token; nuevos sub-recursos `/customers/{id}/components` y `/customers/{id}/recuperations`. | 3h | Esteban Valentino Alvarez Falen | Done |
| TS09 | Inicio de sesión de rociado | TSK-API-26 | Sesiones de rociado por organización | `GET /spray-sessions` lista solo las sesiones de la organización y el sub-recurso `/recuperations/{id}/spray-sessions` valida que la orden pertenezca a ella. | 2h | Esteban Valentino Alvarez Falen | Done |
| TS08 | Registro de orden de recuperación | TSK-WA-48 | Órdenes de recuperación por organización | Clientes de API de IAM, Equipment y Traceability preparados para las consultas por organización. | 2h | Jhon Deyner Catacora Tupa | Done |
| US03 | Gestión de roles de usuarios | TSK-WA-49 | Usuarios de la organización | La vista de usuarios llama a `GET /users` sin el parámetro `organizationId`. | 1h | Jhon Deyner Catacora Tupa | In-Process |
| TS03 / TS04 | Registro de celda y rangos nominales | TSK-WA-50 | Sistemas HVOF y recetas anidadas | La vista de equipos llama a `GET /hvof-systems` sin `organizationId` y obtiene las recetas desde `GET /hvof-systems/{id}/recipes`. | 1h | Jhon Deyner Catacora Tupa | In-Process |
| TS07 / TS08 | Registro de componente y de orden | TSK-WA-51 | Colecciones de Traceability anidadas | Clientes y órdenes de la organización del token, y componentes y órdenes de un cliente desde los sub-recursos anidados. | 1h | Esteban Valentino Alvarez Falen | Done |

Las tareas TSK-WA-49 y TSK-WA-50 están integradas en `develop`, pero quedan en proceso porque la REST API aún no ofrece los endpoints que consumen (ver 5.2.4.5).

#### 5.2.4.4. Development Evidence for Sprint Review.

A continuación, se presenta el registro de la evidencia de desarrollo del Sprint 4 en los repositorios [`edgewatch-platform`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform) y [`edgewatch-webapp`](https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp), según la rama `develop` de cada uno.

**REST API (`edgewatch-platform`)**

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/recuperations-by-organization | bf5ada0 | feat: create endpoint for handler query params | Endpoints `POST` de consulta por organización para sistemas HVOF, usuarios, clientes y órdenes de recuperación, y de recetas por sistema HVOF, con sus recursos de entrada. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | afaedd2 | Merge pull request #9 from upc-pre-202620-1asi0730-16712-wrunners/feature/recuperations-by-organization | Integración de los endpoints de consulta por organización en develop. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/nest-traceability-collections | 9a85739 | refactor(traceability): list customers and recuperations of the signed-in organization and nest components and recuperations under customers. | `GET /customers` y `GET /recuperations` usan la organización del token; nuevos controladores `CustomerComponentsController` y `CustomerRecuperationsController`. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | a5d985e | Merge branch 'feature/nest-traceability-collections' into develop | Integración de las colecciones anidadas de Traceability en develop. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | feature/nest-spray-sessions-under-recuperations | 4ff2cb9 | refactor(process-monitoring): list spray sessions of the signed-in organization and expose them as a nested resource of recuperations. | `GET /spray-sessions` sin el parámetro `recuperationId` y nuevo `RecuperationSpraySessionsController` con verificación de la organización proveedora. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform | develop | b51a17a | Merge branch 'feature/nest-spray-sessions-under-recuperations' into develop | Integración de las sesiones de rociado anidadas en develop. | 2026-11-28 |

**Web Application (`edgewatch-webapp`)**

| Repository | Branch | CommitId | Commit Message | Commit MessageBody (resumen) | Committed on |
|---|---|---|---|---|:---:|
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/recuperations-by-organization | c6914ed | feat: recuperations by organization | Ajuste de los clientes de API de Equipment, IAM y Traceability para las consultas por organización. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | e1b1430 | Merge pull request #21 from upc-pre-202620-1asi0730-16712-wrunners/feature/recuperations-by-organization | Integración de las consultas por organización en develop. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/retrieve-users-of-signed-in-organization | 0a9f086 | refactor(iam): list the users of the signed-in organization without the organizationId query parameter. | El store de IAM obtiene los usuarios con `GET /users` sin enviar `organizationId`. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | ce9af75 | Merge pull request #22 from upc-pre-202620-1asi0730-16712-wrunners/feature/retrieve-users-of-signed-in-organization | Integración del listado de usuarios de la organización en develop. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/nest-recipes-under-hvof-systems | 127feae | refactor(equipment): list HVOF systems of the signed-in organization and read recipes from the nested resource. | El store de Equipment obtiene los sistemas HVOF con `GET /hvof-systems` y las recetas con `GET /hvof-systems/{id}/recipes`. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | e78dfe0 | Merge pull request #23 from upc-pre-202620-1asi0730-16712-wrunners/feature/nest-recipes-under-hvof-systems | Integración de los sistemas HVOF y recetas anidadas en develop. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | feature/nest-traceability-collections | ba99f19 | refactor(traceability): list customers and recuperations of the signed-in organization and read customer components and recuperations from the nested resources. | El store de Traceability consume `GET /customers`, `GET /recuperations` y los sub-recursos `/customers/{id}/components` y `/customers/{id}/recuperations`. | 2026-11-28 |
| upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp | develop | 647e24d | Merge branch 'feature/nest-traceability-collections' into develop | Integración de las colecciones anidadas de Traceability en develop. | 2026-11-28 |

La rama `feature/recuperations-by-organization` de la Web Application conserva un commit posterior al Pull Request #21 (`cbebd7c refactor: handler query params`) que no se ha integrado en `develop`.

#### 5.2.4.5. Execution Evidence for Sprint Review.

A continuación, se documenta la evidencia de ejecución del Sprint 4, validada con la REST API de la rama `develop` ejecutada localmente contra MySQL y la Web Application conectada a ella:

| ID | User Story | Evidencia en REST API y Web Application |
|:---:|---|---|
| **TS07** | Registro de componente | `GET /api/v1/customers/{customerId}/components` lista los componentes de un cliente y responde 404 si el cliente no existe. La Web Application carga los componentes del cliente desde este sub-recurso. |
| **TS08** | Registro de orden de recuperación | `GET /api/v1/recuperations` y `GET /api/v1/customers` devuelven solo los recursos de la organización del token, sin parámetros de consulta; `GET /api/v1/customers/{customerId}/recuperations` lista las órdenes de un cliente y responde 404 si el cliente no existe. |
| **TS09** | Inicio de sesión de rociado | `GET /api/v1/spray-sessions` devuelve las sesiones de la organización del token y `GET /api/v1/recuperations/{recuperationId}/spray-sessions` las de una orden; si la orden pertenece a otra organización responde 404. |
| **TS03 / TS04 / US03** | Sistemas HVOF, recetas y usuarios | **Pendiente.** La Web Application llama a `GET /api/v1/hvof-systems` y `GET /api/v1/users` sin `organizationId`, pero en la REST API estos endpoints todavía exigen ese parámetro (responden 400 `InvalidOrganizationId`), y el sub-recurso `GET /api/v1/hvof-systems/{id}/recipes` aún no existe. La REST API ofrece en su lugar `POST /hvof-systems/by-organization`, `POST /recipes/by-hvof-system` y `POST /users/by-organization`. Ambos repositorios deben alinearse antes del release. |
| **Pendiente** | Aislamiento completo por organización | Los sub-recursos `/customers/{id}/components` y `/customers/{id}/recuperations` solo validan que el cliente exista, no que pertenezca a la organización del token; `GET /api/v1/components` lista los componentes de todas las organizaciones, y `POST /hvof-systems/by-organization` y `POST /recipes/by-hvof-system` no comparan la organización indicada con la del token (solo `POST /users/by-organization` lo hace y responde 403). Estos casos deben corregirse para cumplir el objetivo del Sprint. |

<!-- Capturas sugeridas: assets/img/chapter-v/sprint-4/... -->

#### 5.2.4.6. Services Documentation Evidence for Sprint Review.

Los endpoints nuevos y modificados del Sprint 4 se documentan con OpenAPI y Scalar, igual que en el Sprint 3. Como los cambios aún no se publican en `main`, la documentación se consulta en la ejecución local de la rama `develop` (`http://localhost:5262/scalar`).

| Bounded Context | Endpoint | Método | Acción | Respuestas | User Stories |
|---|---|:---:|---|---|---|
| Traceability | `/api/v1/customers` | GET | Listar los clientes de la organización del token (sin `supplierOrganizationId`) | 200, 401 | TS07 |
| Traceability | `/api/v1/customers/{customerId}/components` | GET | Listar los componentes de un cliente | 200, 401, 404 | TS07 |
| Traceability | `/api/v1/customers/{customerId}/recuperations` | GET | Listar las órdenes de recuperación de un cliente | 200, 401, 404 | TS08 |
| Traceability | `/api/v1/recuperations` | GET | Listar las órdenes de la organización del token (sin `supplierOrganizationId` ni `customerId`) | 200, 401 | TS08 |
| Traceability | `/api/v1/components` | GET | Listar los componentes (sin el filtro `customerId`) | 200, 401 | TS07 |
| Process Monitoring | `/api/v1/spray-sessions` | GET | Listar las sesiones de la organización del token (sin `recuperationId`) | 200, 401 | TS09 |
| Process Monitoring | `/api/v1/recuperations/{recuperationId}/spray-sessions` | GET | Listar las sesiones de una orden de la organización | 200, 401, 404 | TS09 |
| Equipment | `/api/v1/hvof-systems/by-organization` | POST | Listar los sistemas HVOF de una organización indicada en el cuerpo | 200, 400 | TS03 |
| Equipment | `/api/v1/recipes/by-hvof-system` | POST | Listar las recetas de un sistema HVOF indicado en el cuerpo | 200, 400 | TS04 |
| IAM | `/api/v1/users/by-organization` | POST | Listar los usuarios de la organización indicada en el cuerpo (debe coincidir con la del token) | 200, 400, 403 | US03 |

Los endpoints `POST .../by-organization` y `POST /recipes/by-hvof-system` son consultas que no modifican datos; en una revisión posterior conviene reemplazarlos por `GET` sobre la organización del token o por sub-recursos anidados, como se hizo en Traceability y Process Monitoring, y validar en todos los casos que la organización consultada sea la del token.

#### 5.2.4.7. Software Deployment Evidence for Sprint Review.

Durante el Sprint 4 no se publicó una nueva versión: los cambios están integrados en la rama `develop` de la REST API y de la Web Application, pero aún no pasan por una rama `release/*` hacia `main`, que es la que despliegan los workflows de GitHub Actions en Azure App Service. Los productos en producción siguen siendo los del Sprint 3:

| Producto | Repositorio | Versión en producción | Estado del Sprint 4 | URL |
|---|---|:---:|---|---|
| Landing Page | edgewatch-website | v1.2.0 | Sin cambios | <https://upc-pre-202620-1asi0730-16712-wrunners.github.io/edgewatch-website/> |
| Web Application | edgewatch-webapp | v2.0.3 | Cambios en `develop`, pendientes de release | <https://edgewatch-webapp-gmbcexdpe0e8a2gv.eastus-01.azurewebsites.net> |
| REST API | edgewatch-platform | v1.0.1 | Cambios en `develop`, pendientes de release | <https://edgewatch-platform-hdebf3fhabbze2ep.eastus-01.azurewebsites.net> |

<!-- TODO: completar con la versión, fecha y capturas del despliegue cuando se publique el release del Sprint 4. -->

#### 5.2.4.8. Team Collaboration Insights during Sprint.

La siguiente tabla resume la actividad registrada en la rama `develop` de los repositorios durante el Sprint 4, según los commits listados en 5.2.4.4:

| Integrante | Repositorio | Ramas trabajadas | Commits | Merges |
|---|---|---|:---:|:---:|
| Alvarez Falen, Esteban Valentino | edgewatch-platform | feature/nest-traceability-collections, feature/nest-spray-sessions-under-recuperations | 2 | 2 |
| Alvarez Falen, Esteban Valentino | edgewatch-webapp | feature/nest-traceability-collections | 1 | 1 |
| Catacora Tupa, Jhon Deyner | edgewatch-platform | feature/recuperations-by-organization | 1 | 1 |
| Catacora Tupa, Jhon Deyner | edgewatch-webapp | feature/recuperations-by-organization, feature/retrieve-users-of-signed-in-organization, feature/nest-recipes-under-hvof-systems | 3 | 3 |

Navarro Aldoradin, Carolina Celeste no registra commits en los repositorios de software durante el Sprint 4.


## 5.3. Validation Interviews.

Esta sección presenta las entrevistas de validación realizadas con representantes de los segmentos Recuperation Supplier y Asset Owner sobre los productos implementados hasta el Sprint 3: el Landing Page y la Web Application. A diferencia de las entrevistas de Needfinding (2.2), estas entrevistas muestran la solución al entrevistado y le piden completar tareas concretas, con el fin de validar la usabilidad de los flujos implementados y contrastar los hypothesis statements del Lean UX Process (1.2.2) con su reacción ante el producto.

### 5.3.1. Diseño de Entrevistas.

#### Objetivos

- Verificar que el entrevistado comprende la propuesta de valor del Landing Page y encuentra la información de su segmento.
- Medir si el entrevistado completa sin asistencia las tareas principales de la Web Application de su segmento.
- Identificar problemas de usabilidad, términos poco claros y pasos innecesarios en los flujos implementados.
- Recoger la percepción del entrevistado sobre la utilidad de la trazabilidad y el monitoreo de sesiones para su trabajo diario.

#### Buenas prácticas aplicadas

| Práctica | Aplicación en el diseño |
|---|---|
| Tareas basadas en escenarios | Cada tarea se plantea como una situación de trabajo real ("acaba de llegar un vástago hidráulico de un cliente…") y no como una instrucción de interfaz ("haga clic en…"). |
| Protocolo think-aloud | Se pide al entrevistado que exprese en voz alta lo que piensa y busca mientras completa cada tarea. |
| No intervención | El entrevistador no guía ni corrige al entrevistado durante la tarea; solo interviene si este se bloquea por más de dos minutos, y se registra la tarea como completada con ayuda. |
| Mismas tareas por segmento | Todos los entrevistados de un segmento reciben las mismas tareas en el mismo orden, para comparar resultados. |
| Consentimiento informado | Al inicio de cada sesión se informa sobre la grabación de la pantalla y del audio y su uso académico, y se solicita consentimiento explícito. |
| Duración | Entre 20 y 30 minutos por entrevista, vía Google Meet con pantalla compartida. |

#### Perfiles a entrevistar

| Segmento | Perfiles | Productos evaluados |
|---|---|---|
| Recuperation Supplier | Operador HVOF, supervisor de operación, supervisor de mantenimiento de máquina, ingeniero de calidad | Landing Page y Web Application (Equipment, Traceability, Process Monitoring, IAM y Billing) |
| Asset Owner | Ingeniero de confiabilidad, planner de mantenimiento, analista de contratos y compras | Landing Page y Web Application (registro, selección de plan y consulta de órdenes de recuperación) |

#### Estructura de la entrevista

**Bloque A — Introducción y perfil (3 minutos)**

| ID | Pregunta |
|---|---|
| A1 | ¿Cuál es su nombre, edad y cargo actual? |
| A2 | ¿Hace cuánto tiempo trabaja con procesos de recubrimiento HVOF o con componentes recuperados? |
| A3 | ¿Qué herramientas utiliza actualmente para registrar o consultar esta información? |

**Bloque B — Landing Page (5 minutos)**

| ID | Tarea / Pregunta | Qué se busca validar | User Stories |
|---|---|---|---|
| B1 | Observe la página durante 30 segundos. ¿Qué cree que ofrece EdgeWatch y para quién es? | Comprensión de la propuesta de valor | US44 |
| B2 | Busque la información que corresponde a una empresa como la suya. | Navegación hacia la sección de su segmento | US45, US46 |
| B3 | Suponga que quiere probar la plataforma. ¿Cómo lo haría? | Hallazgo del call-to-action segmentado | US47 |
| B4 | Cambie el idioma de la página. | Hallazgo del Language Switcher | US48 |

**Bloque C — Web Application, segmento Recuperation Supplier (15 minutos)**

| ID | Tarea | Qué se busca validar | User Stories |
|---|---|---|---|
| C1 | Registre su organización e inicie sesión con su usuario administrador. | Flujo de registro e inicio de sesión | US01, US02 |
| C2 | Elija el plan que corresponde a su empresa y consulte la vigencia de su suscripción. | Selección de plan y suscripción | US05, US06 |
| C3 | Registre la celda HVOF con la que trabaja, sus partes principales y una receta con sus rangos nominales. | Configuración de equipos y rangos | US07, US08, US09 |
| C4 | Acaba de llegar un componente de un cliente: registre al cliente, el componente y abra la orden de recuperación. | Flujo de trazabilidad | US13, US14, US15 |
| C5 | Inicie una sesión de rociado para esa orden e identifique qué parámetro está fuera de rango. | Monitoreo en vivo y detección de desviaciones | US19, US21, US22 |
| C6 | Finalice la sesión, busque la sesión en el historial y marque la orden como entregada. | Cierre de sesión, historial y entrega | US23, US24, US18 |
| C7 | Asigne el rol de operador HVOF a un nuevo usuario de su equipo. | Gestión de roles | US03, US04 |
| C8 | La sesión registró una lectura fuera de rango: revise el caso de falla abierto, resuélvalo indicando la causa y genere el reporte PDF de la sesión. | Diagnóstico de fallas y reportes | US25, US26, US27, US30, US36 |

**Bloque C' — Web Application, segmento Asset Owner (10 minutos)**

| ID | Tarea | Qué se busca validar | User Stories |
|---|---|---|---|
| C'1 | Registre su organización como Asset Owner e inicie sesión. | Flujo de registro e inicio de sesión | US01, US02 |
| C'2 | Elija el plan que corresponde a su empresa y consulte la vigencia de su suscripción. | Selección de plan y suscripción | US05, US06 |
| C'3 | Ubique un componente enviado a recuperación y consulte el estado de su orden. | Visibilidad de componentes recuperados | US15, US18 |

**Bloque D — Cierre (5 minutos)**

| ID | Pregunta |
|---|---|
| D1 | ¿Qué fue lo más fácil y lo más difícil de lo que acaba de hacer? |
| D2 | ¿Hubo algún término o pantalla que no le quedó claro? |
| D3 | ¿En qué parte de su trabajo diario usaría esta plataforma y qué reemplazaría de lo que usa hoy? |
| D4 | Del 1 al 5, ¿qué tan probable es que recomiende EdgeWatch a un colega de su área? ¿Por qué? |

#### Métricas registradas por tarea

| Métrica | Descripción |
|---|---|
| Tasa de éxito | Completada sin ayuda / completada con ayuda / no completada. |
| Tiempo en tarea | Tiempo desde que se lee la tarea hasta que el entrevistado indica que la terminó. |
| Errores | Número de acciones que no conducen al objetivo (clics en opciones equivocadas, regresos). |
| Satisfacción | Calificación del 1 al 5 que el entrevistado asigna a la tarea al terminarla. |

### 5.3.2. Registro de Entrevistas.

<!-- TODO: completar una ficha por entrevistado con los datos reales de las entrevistas de validación. -->

**Segmento Recuperation Supplier**

Entrevistado #1

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | <!-- TODO --> |
| **Edad** | <!-- TODO --> |
| **Cargo** | <!-- TODO --> |
| **Screenshot de la entrevista** | <!-- TODO: assets/img/chapter-v/validation-interviews/... --> |
| **Link de la entrevista** | <!-- TODO --> |
| **Tiempo de inicio y duración** | <!-- TODO --> |

| Tarea | Resultado (sin ayuda / con ayuda / no completada) | Tiempo | Errores | Satisfacción (1-5) | Observaciones |
|---|---|:---:|:---:|:---:|---|
| B1 – B4 | | | | | |
| C1 | | | | | |
| C2 | | | | | |
| C3 | | | | | |
| C4 | | | | | |
| C5 | | | | | |
| C6 | | | | | |
| C7 | | | | | |
| C8 | | | | | |

| Campo | Información |
|-------|--------------|
| **Resumen** | <!-- TODO --> |
| **Aspectos positivos** | <!-- TODO --> |
| **Problemas de usabilidad identificados** | <!-- TODO --> |
| **Sugerencias del entrevistado** | <!-- TODO --> |

**Segmento Asset Owner**

Entrevistado #N

| Campo | Información |
|-------|--------------|
| **Nombre del entrevistado** | <!-- TODO --> |
| **Edad** | <!-- TODO --> |
| **Cargo** | <!-- TODO --> |
| **Screenshot de la entrevista** | <!-- TODO --> |
| **Link de la entrevista** | <!-- TODO --> |
| **Tiempo de inicio y duración** | <!-- TODO --> |

| Tarea | Resultado (sin ayuda / con ayuda / no completada) | Tiempo | Errores | Satisfacción (1-5) | Observaciones |
|---|---|:---:|:---:|:---:|---|
| B1 – B4 | | | | | |
| C'1 | | | | | |
| C'2 | | | | | |
| C'3 | | | | | |

| Campo | Información |
|-------|--------------|
| **Resumen** | <!-- TODO --> |
| **Aspectos positivos** | <!-- TODO --> |
| **Problemas de usabilidad identificados** | <!-- TODO --> |
| **Sugerencias del entrevistado** | <!-- TODO --> |

### 5.3.3. Evaluaciones según heurísticas.

La evaluación heurística se realiza sobre el Landing Page y la Web Application aplicando los diez principios de usabilidad de Nielsen. Cada problema encontrado se registra con la heurística que incumple, su severidad y una recomendación de mejora.

**Datos de la evaluación**

| Campo | Información |
|---|---|
| **Carrera** | Ingeniería de Software |
| **Curso** | Desarrollo de Aplicaciones Open Source |
| **Sección** | 16712 |
| **Profesor** | Sanchez Seña, Alberto Wilmer |
| **Auditor** | <!-- TODO: integrante o equipo que realiza la evaluación --> |
| **Cliente(s)** | WebRunners |
| **Sitio o App evaluada** | EdgeWatch — Landing Page y Web Application |

**Tareas evaluadas**

| # | Tarea | Producto |
|:---:|---|---|
| 1 | Conocer la propuesta de valor e ingresar a la sección del segmento | Landing Page |
| 2 | Solicitar una demo desde el call-to-action y cambiar el idioma | Landing Page |
| 3 | Registrar la organización, iniciar sesión y elegir un plan | Web Application |
| 4 | Registrar un sistema HVOF con sus subsistemas, partes y recetas | Web Application |
| 5 | Registrar un cliente, un componente y su orden de recuperación | Web Application |
| 6 | Iniciar, monitorear y finalizar una sesión de rociado | Web Application |
| 7 | Consultar el historial de sesiones | Web Application |
| 8 | Asignar roles a los usuarios de la organización | Web Application |

**Escala de severidad**

| Nivel | Descripción |
|:---:|---|
| 1 | Problema superficial: puede corregirse fácilmente o el usuario lo resuelve sin dificultad. Su corrección tiene baja prioridad. |
| 2 | Problema menor: ocurre con poca frecuencia o el usuario lo supera fácilmente. Su corrección tiene prioridad baja para el siguiente release. |
| 3 | Problema mayor: ocurre con frecuencia o el usuario no sabe cómo resolverlo. Su corrección tiene prioridad alta. |
| 4 | Problema muy grave: impide que el usuario continúe con la tarea. Debe corregirse antes del lanzamiento. |

**Tabla resumen**

| # | Problema | Escala de severidad | Heurística / Principio violado |
|:---:|---|:---:|---|
| 1 | <!-- TODO --> | | |

**Descripción de problemas**

Problema #1: <!-- TODO -->

- **Severidad**: <!-- TODO -->
- **Heurística violada**: <!-- TODO -->
- **Problema**: <!-- TODO -->
- **Evidencia**: <!-- TODO: captura en assets/img/chapter-v/heuristics/... -->
- **Recomendación**: <!-- TODO -->

## 5.4. Video About-the-Product.

El video About-the-Product presenta EdgeWatch a los segmentos Recuperation Supplier y Asset Owner: el problema de trazabilidad de los procesos de recubrimiento HVOF, la propuesta de valor del Landing Page y un recorrido por la Web Application conectada a la REST API desplegada en Azure: registro e inicio de sesión, dashboard, puesta en marcha de la planta demo, sesión de rociado en vivo con lecturas clasificadas por banda, análisis de sesión, casos de falla con diagnóstico y generación del certificado de calidad en PDF.

| Campo | Información |
|---|---|
| **Título** | upc-pre-202620-1asi0730-16712-WebRunners-about-the-product |
| **Link del video** | <https://youtu.be/1fi9g1XMNAI> |
| **Plataforma** | YouTube (video no listado); el archivo .mp4 se incluye en el .zip de la entrega |
| **Contenido** | Problema y segmentos · Landing Page · Dashboard y Quick Start · Sesión en vivo, análisis y casos de falla · Plantillas y certificado PDF |

# Conclusiones

## Conclusiones y recomendaciones.

1. EdgeWatch responde a una problemática real del sector industrial: la falta de trazabilidad, monitoreo y análisis oportuno de los procesos de recubrimiento HVOF.

2. La investigación realizada permitió identificar que la información del proceso se encuentra dispersa entre registros manuales, archivos locales y diferentes sistemas, lo que dificulta el seguimiento de las órdenes de trabajo y la generación de evidencias de calidad.

3. El análisis de usuarios permitió reconocer las necesidades principales de los Ingenieros de Calidad, Supervisores de Mantenimiento y Operadores. Mientras unos requieren respaldar la calidad del servicio, otros necesitan detectar desviaciones y diagnosticar fallas con mayor rapidez.

4. La aplicación de Lean UX, entrevistas, User Personas, Journey Mapping, Event Storming e Impact Mapping permitió transformar las necesidades identificadas en requisitos y funcionalidades concretas para la solución.

5. La propuesta integra funcionalidades importantes como la ingesta de telemetría, el monitoreo de parámetros, las alertas en tiempo real, el diagnóstico asistido, la generación de certificados y el seguimiento del desempeño de los componentes frente al PCR.

6. Los diagramas de arquitectura, clases y base de datos contribuyeron a representar de manera ordenada la estructura y el funcionamiento esperado del sistema, sirviendo como base para la implementación realizada en los Sprints 2 y 3.

7. El uso de GitHub, ramas, commits y pull requests facilitó la organización del trabajo colaborativo, la integración de los aportes individuales y el control de versiones del informe.

8. EdgeWatch tiene el potencial de reducir los tiempos de diagnóstico, mejorar la toma de decisiones y fortalecer la relación entre los proveedores de recubrimiento y sus clientes mediante información confiable y consultable.

9. La REST API construida en el Sprint 3 con DDD, CQRS y eventos de dominio demostró que las reglas del negocio (bandas de receta congeladas por sesión, apertura automática de casos de falla, plantillas por organización) pueden expresarse en el modelo sin acoplar los bounded contexts, y que la Web Application puede consumirla sin cambios en su presentación gracias a la separación por capas.

10. El despliegue de la REST API y la Web Application en Azure App Service con integración continua desde `main`, junto con el Landing Page en GitHub Pages, convierte a EdgeWatch en un producto accesible públicamente sobre el que ya pueden ejecutarse las entrevistas de validación con usuarios reales de ambos segmentos.

11. Las entrevistas de validación y la evaluación heurística permitirán contrastar los Hypothesis Statements 01 a 11 con el comportamiento observado y priorizar el roadmap hacia la entrega final.

12. En conclusión, el proyecto establece una base sólida para una plataforma especializada en la trazabilidad y monitoreo de procesos HVOF, alineando las necesidades del negocio, los usuarios y la solución tecnológica desplegada.

**Resultados frente al Lean UX Process**

| Elemento | Resultado a la fecha |
|---|---|
| Problem Statement | Las entrevistas confirmaron que la información necesaria para sustentar la calidad y analizar fallas está dispersa entre SAP, correos, carpetas compartidas y registros históricos en el 100 % de los entrevistados de ambos segmentos (2.2.3). |
| Assumptions | Se confirmaron los User Assumptions sobre el uso de laptop y móvil y la competencia digital media de los usuarios. Queda por validar el Business Assumption de disposición a pagar una suscripción mensual por equipo monitoreado. |
| Hypothesis Statements | Las funcionalidades que sustentan los Hypothesis Statements 01 a 04 (registro de sesiones, rangos nominales, clasificación de lecturas y finalización de sesiones) se implementaron en la Web Application (Sprint 2) y, desde el Sprint 3, persisten en la REST API desplegada en Azure. Su validación con usuarios se realizará en las entrevistas de validación (5.3). |
| Criterios de éxito | Las métricas definidas en el Problem Statement (80 % de órdenes con evidencia de calidad, 40 % menos de tiempo de diagnóstico y 60 % de componentes contrastados con el PCR) se medirán cuando la plataforma opere con datos reales. |

**Recomendaciones (roadmap)**

1. Completar las entrevistas de validación con usuarios de ambos segmentos sobre la Web Application desplegada y registrar los hallazgos de la evaluación heurística (5.3).
2. Implementar el bounded context Notifications (alertas por correo y en la aplicación) y conectar Billing a la REST API, retirando la Fake API restante.
3. Incorporar la ingesta automática de telemetría desde el gateway del PLC (Modbus TCP / EtherNet/IP) en reemplazo de la simulación de lecturas.
4. Desarrollar las vistas del segmento Asset Owner (componentes retornados, certificados recibidos y cumplimiento del PCR) y los reportes de tasa de falla por cliente y modelo.
5. Agregar pruebas automatizadas (unitarias en la REST API y end-to-end en la Web Application) al flujo de GitHub Actions antes de la entrega final.

## Video About-the-Team.

En el video About-the-Team cada integrante de WebRunners se presenta, describe su rol en el proyecto y comparte su testimonio sobre el trabajo en equipo durante el ciclo: cómo se distribuyó el liderazgo por aspectos, cómo se integraron los aportes con GitFlow y Pull Requests, y qué aprendió del dominio HVOF y de la construcción de la plataforma.

| Campo | Información |
|---|---|
| **Título** | upc-pre-202620-1asi0730-16712-WebRunners-about-the-team |
| **Link del video** | <https://youtu.be/4XBkfPlF6Lo> |
| **Plataforma** | YouTube (video no listado); el archivo .mp4 se incluye en el .zip de la entrega |
| **Participantes** | Navarro Aldoradin, Carolina Celeste · Alvarez Falen, Esteban Valentino · Catacora Tupa, Jhon Deyner |

# Bibliografía

- AMS. (2025, 21 de marzo). *Planned Component Replacements (PCR) by AMS*. https://amseam.com/pcr/

- Automation World. (2025). *How to solve the hidden risks of paper manufacturing on the factory floor*. https://www.automationworld.com/control/article/55378030/how-to-solve-the-hidden-risks-of-paper-manufacturing-on-the-factory-floor

- Bourgau, P. (2022, March 29). *Step by Step Guide to run your Big Picture Event Storming*. Event Storming Journal. https://www.eventstormingjournal.com/big%20picture/step-by-step-guide-to-run-your-big-picture-event-storming/

- Caterpillar. (2017). *The benefits of following a robust demand planning process for parts* [Documento corporativo]. https://s7d2.scene7.com/is/content/Caterpillar/CM20171106-41515-36760

- CooperAcción. (2025). *Minería en cifras: Concesiones y titulares mineros en el Perú*. CooperAcción. https://cooperaccion.org.pe/

- Dmroeder. (s.f.). *pylogix: Read/write data from Allen Bradley Compact/Control Logix PLCs* [Repositorio de software]. GitHub. https://github.com/dmroeder/pylogix

- Energiminas. (2025). *Aporte y proyección de los proveedores mineros al PBI nacional hacia 2030*. Revista Energiminas. https://energiminas.com/

- Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

- Fowler, M. (2006). *Ubiquitous language*. https://martinfowler.com/bliki/UbiquitousLanguage.html

- Gordon England. (s.f.). *Glossary of thermal spray and surface engineering terms*. https://www.gordonengland.co.uk/glossary.htm

- Innovapptive. (2024, 26 de febrero). *Overcoming equipment maintenance challenges in mining industry*. https://www.innovapptive.com/blog/overcoming-equipment-maintenance-challenges-in-mining-industry

- International Society of Automation. (2016). *ANSI/ISA-18.2-2016: Management of alarm systems for the process industries*. ISA.

- Khan, M. N., Shah, S., & Shamim, T. (2019). *Investigation of operating parameters on high-velocity oxyfuel thermal spray coating quality for aerospace applications*. The International Journal of Advanced Manufacturing Technology, 103, 2677–2690. https://doi.org/10.1007/s00170-019-03696-0

- Malamousi, K., Delibasis, K., & Kamnis, S. (2024). *Real-time thermal spray process monitoring using convolution neural network deep learning architectures*. Journal of Thermal Spray Technology, 33(1), 17–32. https://doi.org/10.1007/s11666-024-01713-7

- Mauer, G. (2022). *Process diagnostics and control in thermal spray*. Journal of Thermal Spray Technology, 31(4), 818–828.

- Ministerio de Energía y Minas. (2026). *Boletín Estadístico Minero: Balance anual 2025*. [Citado en Revista Tecnología Minera]. https://tecnologiaminera.com/noticia/minem-peru-alcanza-us-62848-millones-en-exportaciones-en-2025-1774388279

- ODVA. (2015). *The Common Industrial Protocol (CIP) and the family of CIP networks* (PUB00123R1). https://www.odva.org/wp-content/uploads/2020/06/PUB00123R1_Common-Industrial_Protocol_and_Family_of_CIP_Networks.pdf

- ODVA. (2020). *EtherNet/IP quick start for vendors handbook* (PUB00213R0). https://www.odva.org/wp-content/uploads/2020/05/PUB00213R0_EtherNetIP_Developers_Guide.pdf

- Oerlikon Metco. (2025). *Thermal spray process parameters*. https://www.oerlikon.com/metco/en/solutions-technologies/what-is-thermal-spray/thermal-spray-process-parameters/

- Rockwell Automation. (2019). *Logix 5000 controllers data access: Programming manual* (Publicación 1756-PM020F-EN-P). https://literature.rockwellautomation.com/idc/groups/literature/documents/pm/1756-pm020_-en-p.pdf

- Rockwell Automation. (2025). *Logix 5000 controllers design considerations: Reference manual* (Publicación 1756-RM094N-EN-P). https://literature.rockwellautomation.com/idc/groups/literature/documents/rm/1756-rm094_-en-p.pdf

- Siemens. (2022). *The true cost of downtime 2022*. https://assets.new.siemens.com/siemens/assets/api/uuid:3d606495-dbe0-43e4-80b1-d04e27ada920/dics-b10153-00-7600truecostofdowntime2022-144.pdf

- Springer Nature. (2025). *Outlook of Industry 4.0 integrated technologies in thermal spray processes and applications*. Journal of Thermal Spray Technology. https://doi.org/10.1007/s11666-025-02096-z

- Yokogawa. (s.f.). *Implementing alarm management per the ANSI/ISA-18.2 standard*. https://www.yokogawa.com/us/library/resources/media-publications/implementing-alarm-management-per-the-ansi-isa-182-standard-control-engineering/

<div style="page-break-after: always"></div>

# Anexos

## Anexo A. Videos de Exposiciones

Relación de los videos de exposición de cada entrega del proyecto, publicados en Microsoft Stream.

| Entrega | Título del video | Enlace |
|---|---|---|
| AV1 | upc-pre-202620-1asi0730-16712-WebRunners-expo-av1 | *(Agregar enlace de Microsoft Stream)* |
| TB1 | upc-pre-202620-1asi0730-16712-WebRunners-expo-tb1 | *(Agregar enlace de Microsoft Stream)* |
| AV2 | upc-pre-202620-1asi0730-16712-WebRunners-expo-av2 | *(Agregar enlace de Microsoft Stream)* |

## Anexo B. Enlaces importantes

| Recurso | Enlace |
|---|---|
| Organización en GitHub | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners> |
| Repositorio del informe | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-report> |
| Repositorio del Landing Page | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-website> |
| Repositorio de la Web Application | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-webapp> |
| Repositorio de la REST API | <https://github.com/upc-pre-202620-1asi0730-16712-wrunners/edgewatch-platform> |
| Landing Page desplegado | <https://upc-pre-202620-1asi0730-16712-wrunners.github.io/edgewatch-website/> |
| Web Application desplegada | <https://edgewatch-webapp-gmbcexdpe0e8a2gv.eastus-01.azurewebsites.net> |
| REST API desplegada (documentación) | <https://edgewatch-platform-hdebf3fhabbze2ep.eastus-01.azurewebsites.net/scalar> |
| Video About-the-Product | <https://youtu.be/1fi9g1XMNAI> |
| Video About-the-Team | <https://youtu.be/4XBkfPlF6Lo> |
