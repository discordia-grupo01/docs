# Retrospectiva

Lo que nos pareció la materia, el trabajo práctico y el grupo, y cómo estaba cada integrante antes de la materia y cómo se ve ahora.

## La materia

**Lo que nos gustó**

- Un proyecto real, no ejercicios sueltos.
- Entregas semanales con devolución del equipo docente.
- Aprender a decidir y documentar la arquitectura.

**Lo que mejoraríamos**

- Ver antes operación y producción.
- Más ejemplos de cómo se hace en una empresa.

## El trabajo práctico

**Lo que nos gustó**

- Conectar muchos microservicios entre sí.
- Documentar la arquitectura y las APIs.
- Subir a la nube y automatizar procesos.

**Lo que mejoraríamos**

- Alertas, backups y términos legales antes de producción.
- Poder implementar el despliegue con Kubernetes.
- Consigna más clara: generaba confusión o faltaban criterios de aceptación.

## El grupo

**Lo que nos gustó**

- La química y las ganas de todos.
- La buena comunicación.
- La distribución de tareas y el trabajo en equipo.
- Responsables claros por servicio desde el principio.
- Carga de tareas equilibrada durante los tres checkpoints.

**Lo que mejoraríamos**

- Tener ambientes de prueba compartidos (sandbox).

## Cómo estábamos parados y cómo nos vemos ahora

### Alexia Aroa

**Antes de la materia**

- En otras materias armé proyectos con front en React y un back monolítico que exponía una API REST.
- Me sentía cómoda en el desarrollo web con React, pero no conocía cómo se arma un sistema de varios servicios que se comunican por eventos, y nunca había hecho desarrollo mobile.
- Esperaba armar un proyecto potente, que se pareciera a un producto de verdad y no a un trabajo práctico más, sumado a aprender desarrollo mobile.

**Cómo nos vemos ahora**

- Me veo capaz de llevar un mismo producto a web, mobile y escritorio, compartiendo la lógica en una librería común.
- Pasé de trabajar con monolitos a implementar una arquitectura de microservicios, integrando el front con un gateway (Kong), eventos asincrónicos (RabbitMQ) y tiempo real por WebSockets, cuidando desconexiones, reintentos y duplicados. Me siento firme en React Native.
- Quiero profundizar y experimentar más en backend, armar un monorepo con una librería de componentes UI, mejorar el uso de la IA en el desarrollo y aprender Redis.

### Fabricio Batastini

**Antes de la materia**

- Tenía experiencia de otras materias con cierto manejo de API REST y bases de datos SQL, junto con despliegues en la nube. Todo monolítico, solo con división backend/frontend.
- Desconocía cómo implementar comunicaciones asincrónicas y múltiples servicios comunicados, y cómo trabajar con CI/CD.
- Esperaba con la materia poder aprender a hacer un sistema con mayor proyección y alcance que me sirviera como experiencia de un proyecto más «real».

**Cómo nos vemos ahora**

- Me veo capaz de desarrollar e integrar servicios dentro de una arquitectura de microservicios.
- Aprendí y me siento firme trabajando con comunicación asíncrona mediante brokers, integración de servicios con gateway, bases de datos y despliegues en plataformas cloud. Incorporé prácticas de seguridad, gestión de secretos y rate limiting.
- Quiero seguir mejorando en seguridad y profundizar también en el uso de IA generativa y automatizaciones para desarrollar eficientemente.

### Facundo Madotta

**Antes de la materia**

- Solo sabía trabajar con monolitos; poco de nube, monitoreo, WebSockets y patrones de comunicación entre microservicios.
- Sabía lo básico: API REST, códigos de estado, bases de datos (SQL y NoSQL), Docker, pocos patrones de diseño, organización Kanban y Scrum (metodologías ágiles).
- Esperaba hacer un proyecto con impacto real, parecido a uno profesional.

**Cómo nos vemos ahora**

- Aprendí a conectar microservicios con eventos, a organizar arquitecturas de software y nuevos patrones de diseño (Saga, Outbox, Circuit Breaker, etc.).
- Aprendí manejo de eventos (RabbitMQ), nube, gateway, infraestructura, redes, monitoreo, seguridad y CI/CD, del front al back.
- Afiancé API REST, bases de datos, Docker y ambientes distribuidos (mensajes), y mejoré comunicación y organización.
- Quiero seguir aprendiendo, o me faltó aprender: ambientes separados (sandbox) y Kubernetes; automatizaciones (n8n) y agentes de IA para clientes; y usar otras bases de datos de la industria, como Redis, Cassandra y Neo4j.
- Conecté lo que aprendí con otra materia (Sistemas Distribuidos) para ver idempotencia, Saga, exactly-once, etc.

### Juana Galli

**Antes de la materia**

- En materias anteriores hacer una página web eran solo estilos, o era una pantalla mínima para mostrar la funcionalidad que ya estaba hecha en el back.
- Nunca había trabajado en tres clientes distintos (web, mobile y backoffice) sobre un sistema de microservicios de verdad.
- Sabía armar pantallas web, pero nunca había hecho desarrollo mobile.

**Cómo nos vemos ahora**

- Entendí que integrar no es llamar al endpoint: es decidir qué ve el usuario en cada estado y sostener esa decisión en web y en mobile.
- Me veo capaz de desarrollar una app en React Native con Expo, compilarla y distribuirla con EAS Build.
- Quiero que ese nivel de detalle no dependa de probar a mano: falta cubrir los casos borde con tests automatizados en el front.

### Manuel Peñalva

**Antes de la materia**

- Venía de hacer proyectos medianamente grandes para algunos TPs, pero no un sistema de microservicios de este tamaño en equipo.
- Tenía base de programación y APIs; me costaba pensar la comunicación entre servicios y el despliegue.
- Esperaba aprender a trabajar como en un equipo real, de punta a punta, realizando un proyecto diferencial entre los que tenía realizados.

**Cómo nos vemos ahora**

- Me veo capaz de diseñar y llevar una funcionalidad completa que cruza varios servicios.
- Aprendí y me siento firme en eventos con RabbitMQ, outbox, roles y permisos, y contratos de API.
- Quiero seguir mejorando en cloud (despliegue, infraestructura, observabilidad y seguridad) y en usar IA con criterio para desarrollar y automatizar, entendiendo y validando lo que genera.

### Mora Lema

**Antes de la materia**

- Había hecho servicios con API REST, pero siempre dentro de un monolito; nunca había diseñado una arquitectura de microservicios.
- Nunca había desplegado un microservicio ni trabajado con CI/CD, y no conocía cómo se comunican los servicios entre sí ni cómo integrar un medio de pago externo.
- Esperaba aprender a diseñar, documentar y desplegar un sistema distribuido completo, más parecido a un producto real que a un TP.

**Cómo nos vemos ahora**

- Me veo capaz de diseñar e implementar servicios dentro de una arquitectura de microservicios y llevarlos a producción.
- Con este TP pasé de una API REST aislada a un sistema mucho más grande y aprendí despliegue en la nube, pipelines de CI/CD, comunicación entre servicios por eventos, un API Gateway e integración con Mercado Pago (pagos, webhooks y sus estados).
- Quiero aprender cómo se trabaja en el desarrollo profesional real: usar la IA con criterio, seguridad y MCPs, además de observabilidad, Kubernetes y ambientes separados (sandbox).
