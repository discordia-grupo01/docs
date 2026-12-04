# Bitácora de proyecto — Discordia

**Grupo 01 · Ingeniería del Software II · FIUBA**  
**Equipo:** Alexia Aroa, Fabricio Batastini, Facundo Madotta, Juana Galli, Manuel Peñalva y Mora Lema  
**Actualizada al:** 04/12/2026 (Entrega Final)

## 1. El proyecto

* **Qué es:** una plataforma tipo Discord con servidores, canales, roles y permisos, mensajería en tiempo real, voz y video, moderación, notificaciones push, métricas, backoffice y monetización (Premium, puntos y boosts con Mercado Pago).
* **Arquitectura:** microservicios detrás de Kong (modo DB-less). **Go** (`Gin`) para `servers`, `identify-service`, `admin`, `billing` y `metrics`; **Elixir/Phoenix** para `messaging`, `notifications` y la señalización de voz. Los eventos viajan por **RabbitMQ** (exchange topic `discordia.events`) con outbox transaccional, entrega garantizada y firma HMAC. Persistencia mixta en **PostgreSQL/Supabase** y **MongoDB** (historial de mensajes). Voz y video con **LiveKit**. Observabilidad integral (servicios y gateway) con **OpenTelemetry** hacia **New Relic**[cite: 1].
* **Clientes y artefactos entregados:**
  * **Cliente Web (`web-client`):** Next.js con patrón BFF y cookies de sesión, desplegado en Vercel.
  * **Backoffice Web:** consola administrativa web para moderación global, métricas y gestión de plataforma.
  * **Aplicación Mobile (`app-mobile`):** React Native / Expo, compilado y distribuido como **APK de Android** vía EAS Build.
  * **Aplicación de Escritorio:** cliente desktop construido con **Electron** (`ADR-046`).
* **Backlog:** 81 historias y **333 puntos** completados (104 obligatorios + 229 optativos), alcanzando el **154 %** del mínimo exigido de 216 pts.
* **Decisiones arquitectónicas:** **46 ADRs** documentados (`001` a `046`).
* **Hitos y entregas:** C0 (04/09), C1 (25/09), C2 (23/10), C3 (13/11) y Entrega Final (04/12).

---

## 2. Evolución del backlog

### 2.1 Puntos entregados en cada checkpoint

El proyecto cerró **333 de 333 pts** funcionales al finalizar el Checkpoint 3 (74 en C1, 127 en C2 y 132 en C3), destinando el tramo final posterior a C3 a la estabilización de calidad, endurecimiento de seguridad, monitoreo de gateway, plan de salida a producción, compilación de clientes instalables (Android APK y Electron Desktop) y documentación integral[cite: 1].

| Checkpoint | Fecha | Obligatorias | Optativas | Total | Foco |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **C1** | 25/09 | 18 HU · 50 pts | 8 HU · 24 pts | **74 pts** | Identidad, servidores, canales y roles; incluye `#55` (eliminar rol) |
| **C2** | 23/10 | 12 HU · 50 pts | 18 HU · 77 pts | **127 pts** | Mensajería, voz y moderación; adelantó `#29` a `#32`, `#53` y `#54` de C3 |
| **C3** | 13/11 | 2 HU · 4 pts | 23 HU · 128 pts | **132 pts** | Notificaciones, administración, métricas y monetización |
| **Entrega Final** | 04/12 | — | — | — | Estabilización, seguridad (`ADR-028`–`046`), monitoreo gateway, plan producción, APK + Electron y docs |
| **Total** | | **32 HU · 104 pts** | **49 HU · 229 pts** | **333 pts** | **154 % del mínimo requerido (216 pts)** |

---

### 2.2 Puntos acumulados en cada corte

| Fecha | Corte | Acumulado | Obligatorias | Optativas | Observación |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 25/09 | C1 | 74 pts | 50 | 24 | Identidad, servidores, canales y roles |
| 23/10 | C2 | 201 pts | 100 | 101 | Faltaban 15 pts para el mínimo de 216 (4 obligatorios y 11 optativos) |
| 06/11 | Reunión semanal | 288 pts | 104 | 184 | Además, 40 pts con backend listo y front pendiente, y 5 pts (`#81`) sin empezar |
| 13/11 | C3 | 333 pts | 104 | 229 | 100 % del backlog funcional completado (154 % del mínimo) |
| 04/12 | Entrega Final | 333 pts | 104 | 229 | Cierre de bugs/mejoras, monitoreo gateway, pasos a producción, Web + APK + Electron y docs |

---

### 2.3 Alcance entregado por ventana de reunión

| Ventana | HU | Pts | Qué se entregó |
| :---: | :---: | :---: | :--- |
| **Hasta 25/09 (C1)** | 26 | 74 | `#1` a `#14`, `#21` a `#24`, `#33` a `#36`, `#38`, `#39`, `#41`, `#55`: núcleo de identidad, perfil, servidores, canales y roles |
| **29/09 al 09/10** | 9 | 35 | `#25`, `#26`, `#40`, `#42` a `#46` y `#56`: baneo y revocación, eliminar servidor, DMs, bloqueo, edición, borrado, menciones y jerarquía de roles |
| **09/10 al 14/10** | 7 | 26 | `#47`, `#48`, `#57` a `#60` y `#63`: adjuntos, reacciones, permisos por canal, miembros por rol, expulsar, silenciar y filtro de palabras |
| **14/10 al 23/10 (C2)** | 14 | 66 | `#15` a `#20`, `#29` a `#32` y `#51` a `#54`: mensajería base e historial, voz, administración adelantada, compartir pantalla y video |
| **24/10 al 30/10** | 4 | 14 | `#27`, `#28`, `#37` y `#49`: no leídas, marcar como leídas, estado de actividad y búsqueda |
| **31/10 al 06/11** | 20 | 113 | `#50`, `#61`, `#62` y `#64` a `#80`: notificaciones, llamada privada, auditoría, reportes, backoffice, métricas y monetización |
| **07/11 al 13/11 (C3)** | 1 | 5 | `#81` (expediente de investigación) y cierre de interfaces pendientes |
| **14/11 al 04/12 (Final)** | — | — | Saneamiento de bugs, cierre de ADRs (`028`–`046`), monitoreo gateway, plan hacia producción, release **APK Android** y **Electron Desktop**, guías y retrospectiva |

---

### 2.4 Bugs, mejoras y responsive

* **Bugs:** 50 reportados en el ciclo de desarrollo. Durante las últimas semanas de estabilización se priorizó el saneamiento de los incidentes que permanecían abiertos tras C3 (sincronización de estados en tiempo real, reconexión de sockets, reintentos de push y validaciones en clientes), dejando los cuatro clientes estables para la entrega final.
* **Mejoras:** 68 registradas a lo largo del cuatrimestre (16 en C1, 24 en C2 y 28 en C3). Se completaron las mejoras críticas de UX, paginación, formato unificado de errores REST (`ADR-029`), monitoreo del gateway y feedback visual previas al empaquetado de las aplicaciones.
* **Responsive:** 4 ajustes de diseño web completados al 100 % para soporte en tablet y resoluciones intermedias.

---

## 3. Bitácora semanal

### Semana 1 · 31/08 – 06/09 · Checkpoint 0 (04/09)
* **Arranque.** El 31/08 se fijó el seguimiento semanal con la cátedra los viernes a las 18:00. Se consultó y aprobó el uso de Elixir y Phoenix para mensajería y voz (01/09) tras evaluar librerías (`mongodb_driver`, `amqp`, `joken`, `pigeon`), soporte y costo-beneficio.
* **Backlog.** Setup inicial: organización en GitHub, protección de `main`, Conventional Commits, branching, linters, CI básico, `docker-compose`, `.env.example`, wireframes en Figma y puertos locales.
* **Decisiones.** `ADR-001` a `ADR-004`, `ADR-006` y `ADR-007`: Go para dominio, Elixir/BEAM para tiempo real, voz con Pion (luego reemplazado), persistencia mixta Postgres + Mongo, Kong como gateway y RabbitMQ como bus.
* **Cátedra.** Acceso a repositorios y Drive (04/09). Cuestionario de 9 preguntas sobre mensajería asíncrona (05/09), respondido en el `ADR-007`.

### Semana 2 · 07/09 – 13/09
* **Reunión 11/09.** La cátedra solicitó almacenamiento externo para imágenes, no persistir JWT en cliente, usar UUID en lugar de IDs secuenciales, formalizar contratos de eventos, hostear en Oracle y presentar cada reunión con diapositiva introductoria.
* **Cátedra.** El 09/09 llegaron 8 preguntas sobre contratos de eventos, respondidas en el `ADR-008` con JSON Schema versionado y AsyncAPI.
* **Decisiones.** `ADR-009` (12/09): migración de almacenamiento de archivos a buckets de Supabase Storage con políticas RLS.
* **Backlog.** Desarrollo de los servicios de C1 (identidad, perfil, servidores, canales y roles) y migración de Postgres local a Supabase.

### Semana 3 · 14/09 – 20/09
* **Tokens.** Consulta sobre revocación de tokens stateless tras logout (14/09). Resultado: `ADR-011` (access token de 10-15 min y refresh token persistido con rotación y detección de reuso).
* **Código compartido.** Propuesta y aprobación (17-18/09) del repositorio `client-shared` para compartir validaciones, DTOs, constantes, formatters y theme entre clientes.
* **Reunión 18/09 (DevOps).** Separación de infraestructura, CI con deploy y OpenAPI automáticos, validación de email en registro, unificación de OpenAPI/AsyncAPI, gestión de volumen de logs y estandarización de uso de IA (`AGENTS.md` y skills).
* **Calendario.** Revisión de C1 reprogramada del 25/09 al lunes 28/09.

### Semana 4 · 21/09 – 27/09 · Checkpoint 1 (25/09)
* **Entrega C1: 74 pts.** 18 HU obligatorias (50 pts) y 8 optativas (24 pts): núcleo de usuarios, autenticación (incluyendo federado, PIN y 2FA), perfiles, servidores, canales y roles.
* **DevOps y Calidad.** Pipelines CI/CD con gate de cobertura mínima del 70 % y primera prueba de carga con k6 (`ADR-010`: rate limiting en login y Kong).
* **Devolución de la demo.** Actualizar lista de miembros en tiempo real sin refrescar, verificar transferencia de propiedad, entregar app mobile como `.apk` en la entrega final y validar soporte de WebSocket en Kong.

### Semana 5 · 28/09 – 04/10
* **Revisión de C1 (28/09).** Presentación de `client-shared` integrado mediante tags en web y mobile.
* **Seguimiento asincrónico (02/10).** Reporte individual por Discord: réplica de usuarios en `servers` vía eventos y jerarquía de roles (Manu); adopción de LiveKit como SFU en reemplazo de Pion (Fabri); servicio `messaging` con WebSocket y tickets de un solo uso (Facu); fronts de moderación y mensajería (Ale).
* **2FA y Decisiones.** Se incorporó el flujo de recuperación de cuenta ante pérdida de 2FA desde el backoffice. Se aceptaron `ADR-012` (LiveKit), `ADR-013` (unión síncrona a voz) y `ADR-014` (tickets de handshake WS).

### Semana 6 · 05/10 – 11/10
* **Reunión 09/10.** Avances en DMs, bloqueo de usuarios, menciones, edición/borrado de mensajes, cierre reactivo de sockets ante sanciones y gestión avanzada de servidores/roles.
* **Pedidos de la cátedra.** Soporte multi-instancia en `messaging`, eliminación de llamadas HTTP desde `messaging` hacia `servers`/`identify` (pasar a réplica por eventos), outbox transaccional en Postgres y límite de reintentos en cliente.
* **Decisiones.** `ADR-017` (réplica local alimentada por eventos) y `ADR-015` (reintentos acotados e idempotencia por `client_id`).

### Semana 7 · 12/10 – 18/10
* **Reunión 14/10.** Reacciones, adjuntos, expulsiones, silenciamiento temporal, filtro de palabras prohibidas, permisos por canal e integración de voz en web y mobile. Resolución del feedback del 09/10.
* **Decisiones.** `ADR-016` (fanout de RabbitMQ entre instancias de `messaging`) y `ADR-018` (outbox transaccional en Postgres), verificados con 53 pruebas automatizadas sin fallos.
* **Pedidos de la cátedra.** Paginación en listado de miembros y demostración de C2 utilizando la llamada de voz nativa de Discordia.

### Semana 8 · 19/10 – 25/10 · Checkpoint 2 (23/10)
* **Entrega C2: 127 pts (201 acumulados).** 12 HU obligatorias (50 pts) y 18 optativas (77 pts): mensajería completa, voz, video y compartir pantalla (adelantados de C3), moderación y administración adelantada (`#29` a `#32`).
* **Calidad y Performance.** Cobertura superior al umbral en todos los servicios (`messaging` 92 %, `servers` 85 %, `identify` 79 %, `voice` 74 %). Prueba de estrés con k6 a 300 usuarios concurrentes y ajuste de pool de conexiones a MongoDB (`ADR-025`).
* **Decisiones.** `ADR-019` (arquitectura multi-instancia de `messaging`) y `ADR-020` (indicadores de no leídos derivados de eventos).

### Semana 9 · 26/10 – 01/11
* **Reunión 30/10 y revisión de C2.** Entrega de notificaciones no leídas y lectura (`#27`, `#28`), estado de actividad (`#37`) y backend de búsqueda de mensajes (`#49`).
* **Devoluciones e incidentes.** Corrección inmediata de error 401 al recargar historial de chat reportado en vivo; extensión de indicadores de lectura a DMs; aclaración sobre carácter opcional de K8s/Terraform. Inicio de ajustes responsive en web (26/10).

### Semana 10 · 02/11 – 08/11
* **Reunión 06/11 (288 pts acumulados).** Gran avance de cierre funcional (20 HU / 113 pts): notificaciones push web y Android (`ADR-021`), llamadas privadas (`#50`), auditoría y reportes en `servers` (`ADR-022`), backoffice administrativo, métricas y monetización con Mercado Pago (`ADR-038`, `ADR-039`).
* **Observabilidad.** Instrumentación completa con OpenTelemetry hacia New Relic propagando `traceparent` a través del gateway, outbox y RabbitMQ (`ADR-023`).

### Semana 11 · 09/11 – 15/11 · Checkpoint 3 (13/11)
* **Entrega C3: 132 pts (333 acumulados — 100 % del backlog).** Cierre de todas las historias obligatorias (104/104 pts) y optativas (229/229 pts), incluyendo el expediente de investigación en `admin` (`#81`, `ADR-024`) y los frontends pendientes.
* **Testing de mutación e infraestructura.** Ejecución de mutation testing sobre los servicios en Go con `gremlins` (`ADR-026`), formalización de límites WebRTC/STUN/TURN (`ADR-027`) y réplica de autorización en voz (`ADR-028`).

### Semana 12 · 16/11 – 22/11 · Consolidación Arquitectónica, Seguridad y Lanzamiento de Clientes
* **Reunión 20/11.** Revisión del estado post-C3; la cátedra marcó como pendiente incorporar monitoreo explícito sobre el API Gateway (`Kong`) para medir volumen de tráfico y tasa de errores[cite: 1].
* **Endurecimiento técnico y cierre de ADRs (`ADR-029` a `ADR-045`).**
  * **Seguridad y sesiones:** sesión web en cookies HTTP-only mediante patrón BFF (`ADR-044`), login unificado con 2FA, PIN y Google (`ADR-040`), PIN atado al dispositivo (`ADR-043`), cierre automático de sesiones al cambiar contraseña (`ADR-042`) y firma HMAC en eventos (`ADR-041`).
  * **Resiliencia y contratos:** formato de error REST unificado (`ADR-029`), garantías de entrega, prefetch y reintentos en eventos y push (`ADR-030`, `ADR-021`), generación automática de contratos de eventos (`ADR-031`), avisos de cambio en tiempo real (`ADR-032`), circuit breaker (`ADR-037`) y aviso al dueño ante servidor eliminado (`ADR-045`).
  * **DevSecOps:** protección de repositorios y análisis SAST (`ADR-033`), topología definitiva de despliegue (`ADR-034`), logs y health checks (`ADR-035`) y flujo de ramas CI/CD (`ADR-036`). Además se reescribieron los ADRs previos en lenguaje claro completando sus alternativas descartadas.
* **Lanzamiento de clientes instalables (junto con la versión Web en Vercel):**
  * **App Mobile (Android APK):** compilación y validación del instalador `.apk` productivo mediante Expo / EAS Build conectado a Oracle Cloud, verificando notificaciones push, audio/video en LiveKit y reconexión de sockets.
  * **Aplicación de Escritorio (Electron):** diseño, empaquetado y lanzamiento del cliente desktop basado en **Electron** (`ADR-046`), ofreciendo una experiencia nativa de escritorio en paralelo al cliente web.

### Semana 13 · 23/11 – 29/11 · Monitoreo de Gateway, Pasos a Producción y Documentación
* **Reunión Semanal 27/11 (avances del 21/11 al 27/11).** Se presentó el cierre operativo hacia producción junto con una demostración en vivo de `web-client` y `app-mobile`[cite: 1]:
  * **Monitoreo del API Gateway:** cumplimiento del pedido de la reunión del 20/11 exportando trazas y métricas de `Kong` hacia New Relic (`ADR-023`) para visualizar volumen de tráfico y tasa de errores en tiempo real[cite: 1].
  * **Pasos hacia producción — Seguridad y Legal:** rotación de credenciales y claves, validación de control de acceso horizontal (evitar acceso a datos de terceros cambiando IDs), autenticación en dos pasos (2FA) en la nube y GitHub, y pruebas de restauración de backups[cite: 1]. En el plano legal y regulatorio: términos y condiciones, cumplimiento de ley del consumidor (compra de puntos y cancelación simple de Premium), política de privacidad y derecho al borrado de cuenta, gestión de denuncias/moderación y formalización fiscal/comercial para cobros (CUIT, facturación y cuenta comercial en Mercado Pago)[cite: 1].
  * **Pasos hacia producción — Operación y Negocio:** configuración de alertas ante caída de servicios o fallos en flujos críticos (login, pagos) dirigidas a responsables concretos, y tableros de análisis para el Departamento (usuarios activos y retención, costos de infraestructura cloud totales y por usuario, y estado/tamaño de las bases de datos)[cite: 1].
* **Consolidación de entregables documentales.** En paralelo a las pruebas end-to-end sobre Web, Electron Desktop, Mobile APK y Backoffice, el equipo elaboró el paquete completo de documentación del proyecto:
  * **Guía de Usuario:** manual completo de funcionalidades para usuarios finales (registro, 2FA, servidores, canales, roles, mensajería, voz/video y suscripciones/boosts) cubriendo Web, Desktop y Mobile.
  * **Guía de Backoffice:** manual operativo para administradores de plataforma (gestión de usuarios, suspensiones, revisión de reportes, expedientes de investigación, recuperación de 2FA y métricas).
  * **Documentación de Arquitectura y Contratos:** consolidación de los **46 ADRs**, especificaciones OpenAPI (REST) y AsyncAPI / JSON Schemas (eventos RabbitMQ) en un portal unificado, junto con los lineamientos de uso de IA (`AGENTS.md` y skills).
  * **Retrospectiva del equipo:** análisis del proceso de desarrollo a lo largo del cuatrimestre, métricas de velocidad, aciertos técnicos (Go + Elixir, `client-shared`, outbox transaccional, BFF/Electron), dificultades superadas y lecciones aprendidas.

### Semana 14 · 30/11 – 04/12 · Entrega Final (04/12)
* **Verificación final y congelamiento.** Última ronda de pruebas de regresión sobre todos los entornos productivos (Kong con monitoreo activo, microservicios en Oracle Cloud, Supabase, MongoDB Atlas, LiveKit Cloud, Mercado Pago y New Relic), verificación de los cuatro clientes (**Web, Backoffice Web, Android APK y Electron Desktop**), revisión final de los 46 ADRs, guías y checklist de producción, y actualización definitiva de esta bitácora para la entrega del **04/12**.

---

## 4. Registro completo de decisiones arquitectónicas (ADR-001 a ADR-046)

| ADR | Archivo | Decisión / Tema | Estado |
| :---: | :--- | :--- | :---: |
| **001** | `001-go-para-servicios-de-dominio.md` | Selección de Go (`Gin`) para microservicios transaccionales de dominio | Aceptado |
| **002** | `002-elixir-y-beam.md` | Adopción de Elixir y BEAM (`Phoenix`) para mensajería, notificaciones y señalización | Aceptado |
| **003** | `003-voz-en-tiempo-real.md` | Arquitectura inicial de voz con Pion WebRTC en Go + Elixir | Reemplazado (`012`/`013`) |
| **004** | `004-persistencia-mixta.md` | Persistencia mixta: PostgreSQL/Supabase (relacional) + MongoDB (historial de chat) | Aceptado |
| **005** | `005-autenticacion-sincrona.md` | Autenticación mediante request-response síncrono vía Kong | Aceptado |
| **006** | `006-api-gateway.md` | Kong como API Gateway único en modo declarativo DB-less | Aceptado |
| **007** | `007-mensajeria-pub-sub.md` | RabbitMQ como bus de eventos asíncrono (`discordia.events`) | Aceptado |
| **008** | `008-contratos-de-mensajeria.md` | Contratos de eventos versionados con JSON Schema y AsyncAPI | Aceptado |
| **009** | `009-almacenamiento-de-archivos.md` | Aislamiento de datos y almacenamiento de archivos en Supabase Storage | Aceptado |
| **010** | `010-load-testing-login.md` | Pruebas de carga y rate limiting en `/v1/login` y Kong | Aceptado |
| **011** | `011-access-y-refresh-token.md` | Access Token de vida corta + Refresh Token con rotación y detección de reuso | Aceptado |
| **012** | `012-livekit-para-voice-sfu.md` | Adopción de LiveKit como SFU de voz y video | Aceptado |
| **013** | `013-union-sincrona-a-voz.md` | Comunicación síncrona para autorización y unión al canal de voz | Aceptado |
| **014** | `014-tickets-de-websocket.md` | Autenticación del WebSocket de `messaging` mediante tickets de un solo uso | Aceptado |
| **015** | `015-mensajes-no-enviados.md` | Manejo de mensajes no enviados en cliente con reintentos acotados e idempotencia | Aceptado |
| **016** | `016-propagacion-entre-instancias.md` | Propagación en tiempo real entre instancias de `messaging` con fanout en RabbitMQ | Aceptado |
| **017** | `017-replica-local-de-permisos.md` | `messaging` resuelve permisos, menciones y usuarios con réplica local por eventos | Aceptado |
| **018** | `018-outbox-en-postgres.md` | Outbox transaccional de `messaging` en Postgres con persistencia de chat en Mongo | Aceptado |
| **019** | `019-messaging-multiples-instancias.md` | Soporte multi-instancia en `messaging` (estado compartido y una instancia en prod) | Aceptado |
| **020** | `020-no-leidos-por-eventos.md` | `notifications`: indicadores de no leído derivados de eventos sin llamadas HTTP | Aceptado |
| **021** | `021-push-web-y-celular.md` | `notifications`: push a web y celular con confirmaciones, prefetch y reintentos | Aceptado |
| **022** | `022-reportes-de-moderacion.md` | `servers`: reportes de mensajes y usuarios revisados por moderadores | Aceptado |
| **023** | `023-observabilidad-opentelemetry.md` | Trazas, métricas y logs con OpenTelemetry hacia New Relic (incluyendo gateway) | Aceptado |
| **024** | `024-expediente-de-admin.md` | `admin` arma el expediente de investigación con réplica alimentada por eventos | Aceptado |
| **025** | `025-pruebas-de-carga-k6.md` | Pruebas de carga y estrés del chat en tiempo real con k6 | Aceptado |
| **026** | `026-mutation-testing.md` | Mutation testing de los servicios en Go con `gremlins` | Aceptado |
| **027** | `027-stun-turn-livekit-cloud.md` | Uso de infraestructura STUN/TURN administrada por LiveKit Cloud | Aceptado |
| **028** | `028-voice-replica-de-autorizacion.md` | Réplica local de autorización en el servicio de voz | Aceptado |
| **029** | `029-formato-de-error-rest-unificado.md` | Formato de respuesta de error REST unificado entre microservicios | Aceptado |
| **030** | `030-entrega-de-eventos.md` | Garantías de entrega, confirmaciones, prefetch y reintentos de eventos | Aceptado |
| **031** | `031-contrato-de-eventos-generado.md` | Generación automatizada de contratos de eventos | Aceptado |
| **032** | `032-avisos-de-cambio-en-tiempo-real.md` | Propagación de avisos de cambio de estado en tiempo real hacia los clientes | Aceptado |
| **033** | `033-proteccion-de-repositorios-y-sast.md` | Reglas de protección de repositorios y análisis estático de seguridad (SAST) | Aceptado |
| **034** | `034-donde-corre-cada-servicio.md` | Topología de despliegue y asignación de infraestructura por servicio | Aceptado |
| **035** | `035-logs-y-health-checks.md` | Estandarización de logs estructurados y endpoints de health check | Aceptado |
| **036** | `036-flujo-de-ramas-y-ci-cd.md` | Estrategia de ramas (Git Flow / trunk) y pipelines de CI/CD | Aceptado |
| **037** | `037-circuit-breaker.md` | Patrón Circuit Breaker para resiliencia en llamadas entre componentes | Aceptado |
| **038** | `038-monetizacion-con-mercado-pago.md` | Arquitectura de monetización, suscripciones y pagos con Mercado Pago | Aceptado |
| **039** | `039-saga-de-boosts.md` | Orquestación distribuida (Saga) para compra y activación de server boosts | Aceptado |
| **040** | `040-login-con-2fa-pin-y-google.md` | Flujos unificados de autenticación con 2FA, PIN y OAuth2 con Google | Aceptado |
| **041** | `041-eventos-firmados-con-hmac.md` | Integridad y autenticidad de eventos mediante firma HMAC | Aceptado |
| **042** | `042-cierre-de-sesiones-al-cambiar-la-contrasena.md` | Invalidación y cierre global de sesiones activas al cambiar la contraseña | Aceptado |
| **043** | `043-pin-atado-al-dispositivo.md` | Vinculación criptográfica/lógica del PIN de acceso rápido al dispositivo | Aceptado |
| **044** | `044-sesion-web-en-cookies-y-bff.md` | Gestión de sesión web mediante cookies seguras y patrón BFF | Aceptado |
| **045** | `045-aviso-al-dueno-de-servidor-eliminado.md` | Evento de notificación al propietario ante eliminación administrativa de servidor | Aceptado |
| **046** | `046-cliente-de-escritorio-con-electron.md` | Empaquetado y arquitectura del cliente de escritorio con Electron | Aceptado |

---

## 5. Devoluciones de la cátedra y su estado

| Fecha | Pedido | Estado | Evidencia |
| :---: | :--- | :---: | :--- |
| 31/08 | Usar Elixir y Phoenix, evaluando librerías y soporte | **Aprobado** | Discord 01/09; `ADR-002` |
| 05/09 | Preguntas sobre comunicación asíncrona entre servicios | **Resuelto** | `ADR-007`, `ADR-030` |
| 09/09 | Preguntas sobre contratos y versionado de eventos | **Resuelto** | `ADR-008`, `ADR-031` |
| 11/09 | Imágenes en storage externo (no en disco de VM) | **Resuelto** | `ADR-009` (Supabase Storage) |
| 11/09 | No persistir JWT; usar UUID en lugar de IDs secuenciales | **Resuelto** | `ADR-011`, `ADR-017`, `ADR-044` |
| 11/09 | Comunicación por eventos y despliegue en Oracle Cloud | **Resuelto** | `ADR-007`, `ADR-008`, `ADR-034` |
| 15/09 | Revocación de sesión/logout con tokens stateless | **Resuelto** | `ADR-011`, `ADR-042` |
| 18/09 | Topología de despliegue de servicios, bases y RabbitMQ | **Resuelto** | `ADR-034`; minuta |
| 18/09 | CI con deploy y documentación OpenAPI automáticos | **Resuelto** | `ADR-036`; workflows GitHub Actions |
| 18/09 | Validar el email en el registro | **Resuelto** | Flujo de verificación implementado |
| 18/09 | Reunir OpenAPI y AsyncAPI en un solo lugar | **Resuelto** | Portal unificado de documentación |
| 18/09 | Manejo de alto volumen de logs concurrentes | **Resuelto** | `ADR-023`, `ADR-035` |
| 18/09 | Estandarizar el uso de IA en el equipo | **Resuelto** | Documentación de IA (`AGENTS.md`, skills) |
| 18/09 | Repo compartido entre clientes | **Resuelto** | Repositorio `client-shared` |
| 25/09 | Ver entrar a un miembro al servidor sin refrescar | **Resuelto** | `ADR-032` (eventos en tiempo real vía WS) |
| 25/09 | Bug de transferir propiedad con un rol asignado | **Desestimado** | No volvió a reproducirse en pruebas |
| 25/09 | Entregable mobile como `.apk` | **Resuelto** | **APK Android generado vía EAS Build (Sem. 12)** |
| 25/09 | Compatibilidad de Kong con WebSocket | **Resuelto** | Configuración de rutas WS en `kong.yml` |
| 02/10 | Ticket de un solo uso en lugar del JWT en URL de WebSocket | **Resuelto** | `ADR-014`, `ADR-017` |
| 02/10 | Recuperación ante pérdida de authenticator y códigos 2FA | **Resuelto** | Flujo de solicitud y aprobación en Backoffice |
| 09/10 | `messaging` multi-instancia (manteniendo una en prod) | **Resuelto** | `ADR-016`, `ADR-019` |
| 09/10 | Eliminar consultas HTTP de `messaging` a `servers` e `identity` | **Resuelto** | `ADR-017` (réplica local por eventos) |
| 09/10 | Outbox transaccional en Postgres | **Resuelto** | `ADR-018` |
| 09/10 | Límite en los reintentos de conexión del cliente | **Resuelto** | `ADR-015` |
| 09/10 | Documentar límites de usuarios y concurrencia de LiveKit | **Resuelto** | `ADR-027` |
| 09/10 | Mostrar el motivo de bloqueo y baneo | **Resuelto** | Implementado en UI y persistencia |
| 14/10 | Listado de miembros paginado | **Resuelto** | Paginación en API y clientes |
| 14/10 | Demo de C2 usando el canal de voz de la propia app | **Resuelto** | Demo en vivo 23/10 y 30/10 |
| 30/10 | Corregir 401 al recargar mensajes y errores de WebSocket | **Resuelto** | Fix en refresco de token y reconexión WS |
| 30/10 | Notificaciones no leídas en DMs | **Resuelto** | `#66` y `#67` |
| 30/10 | Kubernetes y Terraform | **No aplica** | Marcado como opcional por la cátedra |
| 30/10 | Dashboard de cobertura por repo | **No aplica** | Opcional; cubierto con gate del 70 % en CI |
| 20/11 | Monitoreo explícito del API Gateway (`Kong`: tráfico y errores) | **Resuelto** | `ADR-023`; presentado en Weekly 27/11[cite: 1] |

---

## 6. Resumen de artefactos y entregables finales (04/12)

1. **Infraestructura y Backend Productivo:**
   * Microservicios (`identify`, `servers`, `messaging`, `voice`, `notifications`, `admin`, `metrics`, `billing`) y API Gateway (`Kong` con export de trazas/logs) desplegados en Oracle Cloud (`ADR-034`), integrados con Supabase, MongoDB Atlas, LiveKit Cloud, Mercado Pago y New Relic[cite: 1].
2. **Ecosistema Multi-cliente (Web + Instalables):**
   * **Cliente Web (`web-client`):** aplicación web productiva con BFF y cookies (`ADR-044`).
   * **Backoffice Web:** plataforma web administrativa para moderación y soporte.
   * **Cliente Mobile Android:** instalador `.apk` generado con Expo / EAS Build.
   * **Cliente de Escritorio:** aplicación instalable desarrollada con **Electron** (`ADR-046`).
3. **Documentación Integral y Preparación Operativa:**
   * Bitácora de proyecto actualizada al cierre (este documento).
   * Guía de Usuario (Web, Desktop y Mobile).
   * Guía de Backoffice.
   * Retrospectiva del equipo.
   * Checklist y definiciones de salida a producción (seguridad, términos/privacidad/ley del consumidor, alertas operativas y métricas de costos/usuarios para el Departamento)[cite: 1].
   * Índice y detalle de los **46 ADRs (`ADR-001` a `ADR-046`)**, contratos OpenAPI / AsyncAPI (`ADR-031`) y estándares de ingeniería asistida por IA.