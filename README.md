<div align="center">

**Ingeniero de Sistemas · Desarrollo de software asistido por IA · Futuro analista de datos**<br>
*Systems Engineer · AI-assisted software development · Data analyst in training*

**[Portafolio · Portfolio ↗](https://hernando-mendoza.vercel.app)** · [LinkedIn ↗](https://www.linkedin.com/in/hernando-mendoza-pernett-62b670401/)

[Español](#español) · [English](#english)

<br>

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,astro,tailwind,nodejs,express&perline=8" alt="TypeScript, JavaScript, React, Next.js, Astro, Tailwind, Node.js, Express"><br>
<img src="https://skillicons.dev/icons?i=java,spring,php,laravel,python,fastapi,flask,sklearn&perline=8" alt="Java, Spring, PHP, Laravel, Python, FastAPI, Flask, scikit-learn"><br>
<img src="https://skillicons.dev/icons?i=postgres,supabase,firebase,vitest,githubactions,git,github,vscode&perline=8" alt="PostgreSQL, Supabase, Firebase, Vitest, GitHub Actions, Git, GitHub, VS Code"><br>
<img src="https://skillicons.dev/icons?i=figma,ai,pr,ae&perline=8" alt="Figma, Illustrator, Premiere Pro, After Effects">

<sub>También · Also: React Native, Expo, Playwright, pytest, JPA, Flyway, JWT, Canva</sub>

</div>

---

## Español

Ingeniero de Sistemas (UNAD) enfocado en desarrollo full stack con énfasis en backend. Diseño y construyo sistemas completos: levantamiento de requisitos, modelado de datos relacional, APIs REST, interfaces web, pruebas automatizadas y despliegue continuo. He entregado software en producción para el sector salud, hotelero, manufactura y comercio, y para la oficina de Registro y Control de la UNAD.

**Desarrollo asistido por IA.** Integro agentes de código en todo el ciclo de desarrollo con un *harness* propio:

- **Ingeniería de contexto:** cada repositorio define arquitectura, convenciones y restricciones en archivos de contexto (`CLAUDE.md`, `AGENTS.md`) y memoria persistente entre sesiones.
- **Herramientas:** *skills* propias para flujos repetibles y servidores **MCP** que conectan los agentes con GitHub, Figma, Vercel y Canva; subagentes para tareas en paralelo.
- **Guardrails y *human in the loop*:** *hooks* que validan las acciones del agente, revisión de cada *diff* y permisos restringidos.
- **Verificación:** ningún cambio se integra sin pruebas unitarias y E2E (Vitest, Playwright, pytest) y un *pipeline* de CI en GitHub Actions.

**Profundizando en:** diseño de sistemas distribuidos, patrones de diseño, optimización de bases de datos relacionales (índices, planes de ejecución), contenedores con Docker y servicios de AWS. A partir de 2027, Especialización en Ciencia de Datos y Analítica: Python para análisis, estadística y *machine learning*.

## English

Systems Engineer (UNAD, Colombia) focused on full stack development with a backend emphasis. I design and build complete systems: requirements, relational data modeling, REST APIs, web interfaces, automated testing and continuous deployment. I have shipped production software for healthcare, hospitality, manufacturing and retail clients, and for my university's registrar office.

**AI-assisted development.** I integrate coding agents across the whole development cycle with my own harness:

- **Context engineering:** each repository defines architecture, conventions and constraints in context files (`CLAUDE.md`, `AGENTS.md`), plus persistent memory across sessions.
- **Tooling:** custom skills for repeatable workflows and **MCP** servers connecting agents to GitHub, Figma, Vercel and Canva; subagents for parallel work.
- **Guardrails and human in the loop:** hooks that validate agent actions, review of every diff and scoped permissions.
- **Verification:** no change is merged without unit and E2E tests (Vitest, Playwright, pytest) and a GitHub Actions CI pipeline.

**Deepening:** distributed system design, design patterns, relational database optimization (indexing, query plans), Docker and AWS. Starting 2027, postgraduate program in Data Science and Analytics: Python for analysis, statistics and machine learning. English: B1.

---

## Proyectos · Projects

**[NessaStay PMS](https://nessastay-pms-mu.vercel.app)** · Sistema de gestión hotelera multi-sede / *Multi-property hotel management system*

SPA en React + TypeScript sobre Supabase (PostgreSQL, Auth y políticas RLS por rol). Módulos de reservas, recepción, housekeeping, POS de restaurante, reportes y generación del reporte SIRE para Migración Colombia. 20 suites de pruebas unitarias con Vitest y pruebas E2E con Playwright. Desarrollado en equipo de dos.<br>
*React + TypeScript SPA on Supabase (PostgreSQL, Auth, role-based RLS policies). Bookings, front desk, housekeeping, restaurant POS, reporting and immigration (SIRE) export. 20 Vitest unit suites and Playwright E2E tests. Two-person team.*

<a href="https://nessastay-pms-mu.vercel.app"><img src="assets/nessastay.jpg" width="100%" alt="Panel administrativo de NessaStay"></a>

[Demo](https://nessastay-pms-mu.vercel.app) · [Código / Code](https://github.com/HernandoMendozaIng/nessastay-pms)

**[AlertApp](https://github.com/HernandoMendozaIng/alertapp-valledupar)** · Ruteo seguro con análisis geoespacial / *Safe routing with geospatial analysis*

Proyecto de grado. Monolito modular en Spring Boot (paquetes por dominio: alertas, reportes, rutas, seguridad), Spring Security con JWT, JPA, migraciones con Flyway, PostgreSQL y documentación OpenAPI. Microservicio en FastAPI que aplica clustering **DBSCAN** (scikit-learn, distancia haversine) sobre los reportes ciudadanos para detectar zonas críticas y ponderar el riesgo de cada ruta. Frontend en React con Leaflet. CI con GitHub Actions.<br>
*Capstone project. Modular Spring Boot monolith (domain packages), Spring Security + JWT, JPA, Flyway migrations, PostgreSQL and OpenAPI docs. FastAPI microservice running DBSCAN clustering (scikit-learn, haversine) over citizen reports to detect hotspots and weight route risk. React + Leaflet frontend. GitHub Actions CI.*

<a href="https://github.com/HernandoMendozaIng/alertapp-valledupar"><img src="assets/alertapp.jpg" width="100%" alt="Mapa de Valledupar con una ruta segura a pie"></a>

[Código / Code](https://github.com/HernandoMendozaIng/alertapp-valledupar)

**[Bitácora de archivo](https://github.com/HernandoMendozaIng/bitacora-archivo-unad)** · Digitalización de la revisión documental / *Document review digitization*

Monorepo en TypeScript (`apps/web`, `packages/core`, `packages/reglas`) con la lógica de negocio desacoplada de la interfaz y probada con Vitest. Firestore con reglas de seguridad por rol y caché local para trabajo sin conexión, lectura de cédula por cámara y registro por voz. En uso diario por el equipo de monitores de la UNAD.<br>
*TypeScript monorepo with business logic decoupled from the UI and tested with Vitest. Firestore with role-based security rules and offline cache, ID scanning by camera and voice input. Used daily by the university's records team.*

<a href="https://github.com/HernandoMendozaIng/bitacora-archivo-unad"><img src="assets/bitacora.jpg" width="100%" alt="Tablero de la bitácora con expedientes revisados y actividad por día"></a>

[Demo](https://bitacora-archivo-unad-web-roan.vercel.app) · [Código / Code](https://github.com/HernandoMendozaIng/bitacora-archivo-unad)

**[Hotel Los Veleros](https://web-veleros.vercel.app)** · Sitio corporativo / *Corporate website*

Next.js 16 (App Router) con React 19 y Tailwind, rutas de API para el formulario de contacto, buscador de disponibilidad y despliegue continuo en Vercel.<br>
*Next.js 16 (App Router), React 19 and Tailwind, API routes for the contact form, availability search and continuous deployment on Vercel.*

<a href="https://web-veleros.vercel.app"><img src="assets/veleros.jpg" width="100%" alt="Portada del sitio de Hotel Los Veleros"></a>

[Demo](https://web-veleros.vercel.app) · [Código / Code](https://github.com/HernandoMendozaIng/web-Veleros)

---

**Otros trabajos · Other work:** portal de resultados de laboratorio en Laravel para el Centro Clínico Santiago (código del cliente) · backend en Express con JWT, rate limiting y Helmet para el catálogo de una plastificadora · automatización de procesamiento de datos en Python.<br>
*Lab results portal in Laravel for a medical clinic (client-owned code) · Express backend with JWT, rate limiting and Helmet for a manufacturer's catalog · Python data processing automation.*
