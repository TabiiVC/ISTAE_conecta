# Plan de Implementación Scrum — ISTAE Conecta

**Proyecto:** ISTAE Conecta: Aplicación Móvil Integral de Gestión Académica, Bienestar Estudiantil y Comunidad Universitaria  
**Institución:** Instituto Superior Tecnológico Alberto Enríquez (ISTAE)  
**Carrera / Área:** 3ro Desarrollo de Software  
**Responsable:** Tabiña Yulenia Valencia Cortez  
**Metodología:** Scrum (Sprints de 2 semanas — Horizonte total de 14 semanas)  
**Fecha base de propuesta:** 17 de noviembre de 2026  

---

## 1. Objetivo del Plan

Estructurar la ejecución técnica y ágil de **ISTAE Conecta** bajo la metodología **Scrum**, alineando las **6 fases (14 semanas)** del cronograma tentativo de la guía en **7 Sprints de 2 semanas**, utilizando exactamente el stack tecnológico definido en la propuesta y articulándolo con la base ya inicializada en el proyecto Expo (`ISTAE_conecta`).

---

## 2. Stack Tecnológico Oficial (según la Guía)

| Capa | Tecnología Principal (Guía) | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Frontend Móvil** | React Native con **Expo** (Android e iOS) | Proyecto base ya creado en `ISTAE_conecta` con Expo SDK 58, Expo Router (`src/app/`), React Native y TypeScript. |
| **Backend y API REST** | **Node.js + Express** *(alternativa en guía: PHP / Python FastAPI)* | Servicio REST modular para lógica de negocio, gestión académica, trámites y autenticación. |
| **Base de Datos Estructurada** | **PostgreSQL o MySQL** | Almacenamiento relacional de usuarios, roles, carreras, asignaturas, horarios, tareas, comunicados y guías de trámites. |
| **Base de Datos en Tiempo Real** | **Firebase Firestore** | Sincronización en tiempo real para el Foro / Tablón de Colaboración Estudiantil y mensajería moderada. |
| **Notificaciones y Seguridad** | **Firebase Cloud Messaging (FCM)** + **JWT (JSON Web Tokens)** | Notificaciones push en tiempo real (integrado con `expo-notifications` en el cliente) y sesiones seguras basadas en tokens JWT. |
| **Diseño UX/UI y Versionado** | **Figma** + **Git / GitHub** | Prototipado de pantallas en modo claro/oscuro en Figma y control de versiones con ramas por feature/sprint en GitHub. |
| **Infraestructura y Despliegue** | VPS o servicios en la nube (**Render, Railway o Firebase**) + Expo / EAS | Hosting de API REST y BD en la nube; compilación y distribución piloto en Android e iOS. |

---

## 3. Arquitectura Funcional y Diseño UX/UI Base

De acuerdo con la sección **Diseño de la Interfaz** de la guía, la aplicación seguirá principios de **Material Design** (Android) y **Human Interface Guidelines** (iOS), con soporte nativo para **modo claro y modo oscuro**, alto contraste y navegación principal mediante **Bottom Tab Bar** de **4 secciones**:

1. **Inicio (`src/app/(tabs)/index`)**: Panel Académico (Dashboard) con clases del día, próximas entregas y anuncios destacados.
2. **Horario (`src/app/(tabs)/horario`)**: Horario semanal interactivo (asignaturas, aulas, docentes), calendario académico (fechas de exámenes) y acceso al Gestor de Tareas y Recordatorios.
3. **Trámites/Avisos (`src/app/(tabs)/avisos`)**: Centro de Notificaciones y Comunicados Oficiales (becas, vinculación, prácticas, eventos), Directorio y Soporte Estudiantil (guía paso a paso de trámites) y acceso al Foro/Tablón de Colaboración Estudiantil.
4. **Perfil (`src/app/(tabs)/perfil`)**: Datos del estudiante/docente, credenciales institucionales, preferencias de alertas push y cambio de tema (claro/oscuro).

---

## 4. Estructura y Ceremonias Scrum

- **Duración de cada Sprint:** 2 semanas (10 días hábiles).
- **Roles:**
  - **Product Owner:** Representante de coordinación / bienestar estudiantil y tutor académico (prioriza el Product Backlog).
  - **Scrum Master:** Líder organizativo del equipo (remueve bloqueos y asegura ceremonias).
  - **Development Team:** Estudiantes de Tecnología Superior en Desarrollo de Software (Frontend Expo, Backend Node/Express, BD y QA).
- **Ceremonias por Sprint:**
  - **Sprint Planning** (Día 1): Selección de historias de usuario y desglose en tareas técnicas.
  - **Daily Stand-up** (15 min diarios): Avance, plan del día y bloqueos.
  - **Sprint Review** (Último día): Demostración funcional en dispositivo móvil (Android/iOS) o prototipo con representantes estudiantiles/docentes.
  - **Sprint Retrospective** (Último día): Mejoras técnicas y de flujo de trabajo para el siguiente Sprint.
- **Definition of Done (DoD):**
  - Código versionado en GitHub mediante Pull Request revisado.
  - Sin errores de tipado (`npx tsc --noEmit`) ni lint (`npx expo lint`) en el frontend.
  - Endpoints documentados y probados (códigos HTTP y validación de JWT).
  - Probado en modo claro/oscuro en dispositivos o emuladores Android e iOS.

---

## 5. Mapeo del Cronograma Tentativo (14 Semanas) a Sprints Scrum

| Cronograma de la Guía | Semanas | Sprint Scrum | Enfoque Principal |
| :--- | :---: | :--- | :--- |
| **Fase 1:** Levantamiento de requerimientos y análisis | Semanas 1 – 2 | **Sprint 1** | Investigación, encuestas/entrevistas, Product Backlog y configuración de repositorios. |
| **Fase 2:** Diseño UX/UI en Figma y modelado de BD | Semanas 3 – 4 | **Sprint 2** | Prototipo en Figma (4 tabs + temas) y diseño de BD relacional + Firestore + contratos API. |
| **Fase 3:** Desarrollo Backend, API REST y autenticación | Semanas 5 – 7 | **Sprint 3** (Sem 5–6) + **Sprint 4** (Sem 7) | API Node.js + Express, MySQL/PostgreSQL, autenticación JWT, CRUD base y servicios Firebase/FCM. |
| **Fase 4:** Desarrollo de módulos Frontend e interfaz móvil | Semanas 8 – 11 | **Sprint 4** (Sem 8) + **Sprint 5** (Sem 9–10) + **Sprint 6** (Sem 11) | App React Native (Expo Router), Dashboard, Horario, Tareas, Avisos/Trámites, Foro y Perfil. |
| **Fase 5:** Integración, pruebas de usabilidad y corrección | Semanas 12 – 13 | **Sprint 6** (Sem 12) + **Sprint 7** (Sem 13) | Integración E2E, pruebas funcionales, usabilidad, rendimiento en iOS/Android y bugfixing. |
| **Fase 6:** Despliegue piloto, capacitación y entrega final | Semana 14 | **Sprint 7** (Sem 14) | Despliegue en nube (Render/Railway), piloto con usuarios, capacitación y entrega final. |

---

## 6. Plan Detallado por Sprints

### Sprint 1 (Semanas 1 – 2): Levantamiento de Requerimientos y Preparación Técnica
**Correspondencia con la guía:** Fase 1 — Levantamiento de requerimientos y análisis mediante encuestas y entrevistas.

- **Objetivo del Sprint:** Validar las necesidades reales de estudiantes (presencial, híbrida, nocturna), docentes y bienestar estudiantil, consolidar el Product Backlog y dejar listo el entorno de desarrollo colaborativo.
- **Historias de Usuario / Entregables:**
  - **HU-01:** Como equipo, realizar encuestas y entrevistas a estudiantes y personal administrativo para priorizar dolores (horarios, entregas, becas, trámites).
  - **HU-02:** Documentar requerimientos funcionales, no funcionales y criterios de aceptación de los 7 módulos principales.
  - **HU-03:** Configurar repositorio en GitHub (estrategia de ramas `main`, `develop`, `feature/*`), entorno Expo en `ISTAE_conecta` y proyecto base de Backend Node.js + Express.
- **Tareas Técnicas:**
  - Aplicar formulario de encuesta y entrevistas; tabular hallazgos (línea base para medir la reducción del 60 % de pérdida de información).
  - Crear Product Backlog priorizado en tablero ágil (GitHub Projects / Trello / Jira).
  - Verificar ejecución de `ISTAE_conecta` en Expo Go (Android e iOS) y reglas de estilo (`eslint` / `tsc`).
- **Criterio de Aceptación / Review:** Documento de requisitos aprobado por tutor académico y repositorio base corriendo localmente en ambos sistemas operativos.

---

### Sprint 2 (Semanas 3 – 4): Diseño UX/UI en Figma y Arquitectura de Base de Datos
**Correspondencia con la guía:** Fase 2 — Diseño UX/UI en Figma y modelado de la arquitectura de base de datos.

- **Objetivo del Sprint:** Diseñar el prototipo navegable completo en Figma y definir el modelo de datos híbrido (relacional + tiempo real) y los contratos de la API REST.
- **Historias de Usuario / Entregables:**
  - **HU-04:** Diseñar en Figma el sistema de diseño institucional (paleta cromática de alto contraste, tipografía, iconografía, modo claro y modo oscuro).
  - **HU-05:** Prototipar las pantallas de Login y las 4 pestañas de la Bottom Tab Bar (`Inicio`, `Horario`, `Trámites/Avisos`, `Perfil`), más las vistas de Tareas, Directorio y Foro.
  - **HU-06:** Modelar el diagrama Entidad-Relación en MySQL/PostgreSQL (`usuarios`, `roles`, `carreras`, `asignaturas`, `horarios`, `examenes`, `tareas`, `comunicados`, `tramites`, `directorio`, `dispositivos_fcm`) y la estructura de colecciones en Firebase Firestore (`foro_publicaciones`, `foro_comentarios`, `mensajes_moderacion`).
- **Tareas Técnicas:**
  - Definir especificación de endpoints REST (OpenAPI/Swagger o colección Postman/Bruno).
  - Validar prototipo de Figma con al menos 5 estudiantes de distintas modalidades para ajustar usabilidad antes de programar.
  - Crear scripts SQL de migración inicial y datos semilla (horarios y trámites de ejemplo del ISTAE).
- **Criterio de Aceptación / Review:** Prototipo interactivo en Figma aprobado y esquema de base de datos ejecutándose en entorno local/contenedor.

---

### Sprint 3 (Semanas 5 – 6): Backend Core, Base de Datos y Autenticación Segura (JWT)
**Correspondencia con la guía:** Fase 3 (Parte 1) — Desarrollo del Backend, API REST y mecanismos de autenticación segura.

- **Objetivo del Sprint:** Construir el servidor Node.js + Express conectado a MySQL/PostgreSQL con autenticación institucional segura mediante JWT y control de roles.
- **Historias de Usuario / Entregables:**
  - **HU-07 (Autenticación Institucional):** Como estudiante o docente, quiero iniciar sesión con mi correo/credenciales institucionales para acceder de forma segura a mi información académica.
  - **HU-08:** Como sistema, quiero gestionar roles (`estudiante`, `docente`, `bienestar`, `admin`) mediante middlewares JWT para restringir la publicación de comunicados oficiales y moderación.
  - **HU-09:** Como usuario, quiero consultar y actualizar mi perfil básico y preferencias de notificaciones.
- **Tareas Técnicas:**
  - Inicializar API en Node.js + Express (estructura `routes/`, `controllers/`, `services/`, `middlewares/`, `config/`).
  - Implementar hash de contraseñas (`bcrypt`), emisión/validación de JWT y renovación de sesión.
  - Configurar conexión a MySQL/PostgreSQL (usando `prisma`, `sequelize` o `knex`/`pg`/`mysql2`).
  - Implementar endpoints `/api/auth/login`, `/api/auth/me`, `/api/perfil` y pruebas de API.
- **Criterio de Aceptación / Review:** Flujo completo de autenticación y autorización por rol verificado con pruebas automatizadas/Postman.

---

### Sprint 4 (Semanas 7 – 8): Cierre de API REST, Firebase/FCM y Base del Frontend Expo
**Correspondencia con la guía:** Fase 3 (Semana 7: cierre Backend/API) + Fase 4 (Semana 8: inicio Frontend móvil).

- **Objetivo del Sprint:** Completar los endpoints académicos y de bienestar en Node.js/Express (incluyendo integración con Firebase FCM), y levantar la arquitectura base de navegación y autenticación en la app Expo (`ISTAE_conecta`).
- **Historias de Usuario / Entregables:**
  - **HU-10 (Backend):** Exponer endpoints REST para horarios semanales, calendario de exámenes, tareas personales, comunicados oficiales, directorio y guías de trámites.
  - **HU-11 (Push FCM):** Registrar tokens FCM de dispositivos y crear servicio de envío de notificaciones push desde el backend (`firebase-admin`) para avisos urgentes y fechas límite.
  - **HU-12 (Frontend Base):** Implementar en `ISTAE_conecta` el tema claro/oscuro, cliente HTTP con interceptor JWT, almacenamiento seguro de sesión (`expo-secure-store`), pantalla de Login y estructura de **Bottom Tab Bar** con las 4 rutas (`Inicio`, `Horario`, `Trámites/Avisos`, `Perfil`).
- **Tareas Técnicas:**
  - Configurar proyecto en Firebase Console (Firestore + Cloud Messaging) y credenciales en el backend.
  - Organizar `ISTAE_conecta/src/` con capas claras: `services/api/`, `contexts/` o store de sesión, `constants/theme.ts` con la paleta institucional y `src/app/(tabs)/`.
  - Conectar pantalla de Login de la app móvil contra `/api/auth/login`.
- **Criterio de Aceptación / Review:** Un usuario inicia sesión desde la app Expo en Android/iOS y navega por las 4 pestañas en modo claro y oscuro.

---

### Sprint 5 (Semanas 9 – 10): Módulos Académicos en Frontend (Dashboard, Horario, Tareas)
**Correspondencia con la guía:** Fase 4 (Continuación) — Desarrollo de módulos Frontend e interfaz gráfica de la app móvil.

- **Objetivo del Sprint:** Implementar y conectar de extremo a extremo los módulos de gestión académica diaria del estudiante.
- **Historias de Usuario / Entregables:**
  - **HU-13 (Panel Académico / Dashboard - Tab `Inicio`):** Como estudiante, quiero ver un resumen rápido de mis clases del día, próximas entregas y anuncios destacados al abrir la app.
  - **HU-14 (Horario Interactivo y Calendario Académico - Tab `Horario`):** Como estudiante, quiero consultar mi horario semanal con asignatura, aula y docente, además de ver fechas de exámenes en un calendario académico.
  - **HU-15 (Gestor de Tareas y Recordatorios):** Como estudiante, quiero crear, editar y marcar como completadas mis tareas con alertas configurables para no olvidar entregas.
- **Tareas Técnicas:**
  - Construir tarjetas y vistas responsivas del Dashboard consumiendo endpoints reales y manejo de estados (carga, vacío, error, pull-to-refresh).
  - Implementar selector por días/semana para el horario y vista de calendario de exámenes.
  - Implementar CRUD de tareas conectado a la API + programación de recordatorios locales/push con `expo-notifications`.
- **Criterio de Aceptación / Review:** El estudiante visualiza sus clases reales del día, consulta exámenes y crea una tarea que dispara una alerta de recordatorio.

---

### Sprint 6 (Semanas 11 – 12): Comunicados, Directorio/Trámites, Foro en Tiempo Real e Integración E2E
**Correspondencia con la guía:** Fase 4 (Semana 11: cierre Frontend) + Fase 5 (Semana 12: inicio integración de módulos).

- **Objetivo del Sprint:** Completar los módulos de bienestar estudiantil y comunidad universitaria, habilitar notificaciones push reales (FCM) e iniciar la integración integral de toda la plataforma.
- **Historias de Usuario / Entregables:**
  - **HU-16 (Centro de Notificaciones y Comunicados Oficiales - Tab `Trámites/Avisos`):** Como estudiante, quiero recibir alertas push en tiempo real y leer avisos oficiales sobre becas, vinculación con la sociedad, prácticas preprofesionales y eventos.
  - **HU-17 (Directorio y Soporte Estudiantil):** Como estudiante, quiero buscar contactos de coordinación de carrera y bienestar estudiantil, y seguir guías paso a paso para trámites frecuentes.
  - **HU-18 (Foro / Tablón de Colaboración Estudiantil):** Como estudiante, quiero publicar y comentar en un espacio moderado para intercambiar apuntes, tutorías entre pares y proyectos colaborativos en tiempo real mediante Firebase Firestore.
  - **HU-19 (Perfil - Tab `Perfil`):** Como estudiante, quiero gestionar mis preferencias de notificaciones y alternar entre modo claro y oscuro.
- **Tareas Técnicas:**
  - Integrar SDK/configuración de notificaciones push FCM (`expo-notifications` + Development Build si requiere módulos nativos fuera de Expo Go).
  - Conectar Firestore en tiempo real (`onSnapshot`) para publicaciones/respuestas del foro y controles básicos de reporte/moderación.
  - Realizar pruebas de integración entre todos los módulos (Frontend ↔ Express ↔ MySQL/PostgreSQL ↔ Firestore/FCM).
- **Criterio de Aceptación / Review:** Flujo completo de publicación de un comunicado oficial desde rol bienestar/docente que llega como notificación push al celular del estudiante, y chat/foro sincronizado en tiempo real.

---

### Sprint 7 (Semanas 13 – 14): QA, Pruebas de Usabilidad, Despliegue Piloto y Entrega Final
**Correspondencia con la guía:** Fase 5 (Semana 13: pruebas y corrección de errores) + Fase 6 (Semana 14: despliegue piloto, capacitación y entrega final).

- **Objetivo del Sprint:** Asegurar la calidad, estabilidad y rendimiento de **ISTAE Conecta**, desplegar los servicios en la nube y ejecutar el piloto oficial con usuarios del ISTAE.
- **Historias de Usuario / Entregables:**
  - **HU-20 (Pruebas Funcionales, Usabilidad y Rendimiento):** Ejecutar batería de pruebas en smartphones físicos Android e iOS (modalidades presencial/nocturna, conectividad variable) y corregir defectos críticos.
  - **HU-21 (Despliegue en la Nube):** Desplegar Backend Node.js + Express y base de datos PostgreSQL/MySQL en Render/Railway/VPS con variables de entorno seguras y HTTPS; generar build piloto Android (APK/AAB con EAS Build) y distribución de prueba iOS (TestFlight / Expo Development Build).
  - **HU-22 (Piloto, Capacitación y Entrega Final):** Realizar sesión de inducción/capacitación a representantes estudiantiles, docentes y personal de bienestar, recopilar retroalimentación del piloto y entregar documentación final.
- **Tareas Técnicas:**
  - Ejecutar `npx expo lint`, `npx tsc --noEmit` y `npx expo-doctor` sin errores.
  - Aplicar pruebas de usabilidad (tareas cronometradas: encontrar aula, revisar trámite de beca, crear recordatorio) y medir tiempos de respuesta de la API.
  - Redactar manual de usuario, manual técnico/instalación y acta de entrega final.
- **Criterio de Aceptación / Review:** Aplicación desplegada y operativa en piloto institucional, sin bugs bloqueantes, validada frente a los resultados esperados de la guía.

---

## 7. Gestión de Riesgos Técnicos y Mitigación

| Riesgo | Impacto | Mitigación |
| :--- | :---: | :--- |
| Limitaciones de Expo Go con notificaciones push remotas (FCM) en SDK recientes | Alto | Generar **Expo Development Build** (`eas build --profile development`) desde el Sprint 4/6 para probar FCM real en Android e iOS sin bloqueos. |
| Desalineación entre datos académicos reales del ISTAE y el modelo | Medio | Usar datos semilla validados con coordinación en el Sprint 2 y carga administrativa mediante endpoints/CSV en el Sprint 4. |
| Latencia o límites en planes gratuitos de nube (Render/Railway) | Medio | Optimizar consultas SQL con índices, paginar comunicados/tareas y configurar caché ligero o wake-up en pruebas piloto. |
| Baja adopción inicial por parte de docentes o estudiantes | Alto | Involucrar a representantes estudiantiles y bienestar en las *Sprint Reviews* desde el Sprint 2 y capacitar en Semana 14. |

---

## 8. Indicadores de Éxito (Resultados Esperados de la Guía)

1. **Prototipo / App Funcional Multiplataforma:** Aplicación operativa para Android e iOS lista para implementación en el Instituto Superior Tecnológico Alberto Enríquez.
2. **Reducción de Pérdida de Información ($\ge 60\%$):** Comparar mediante encuesta post-piloto la reducción de olvidos en entregas académicas, fechas de exámenes, becas y trámites frente al diagnóstico del Sprint 1.
3. **Participación Estudiantil:** Incremento medible en vistas de comunicados de vinculación, becas y actividad en el tablón colaborativo.
4. **Impacto Institucional:** Solución tecnológica diseñada y construida por estudiantes de Desarrollo de Software del ISTAE para su propia comunidad educativa.
