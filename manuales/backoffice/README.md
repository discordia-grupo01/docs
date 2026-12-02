# Guía de usuario del backoffice de Discordia

El backoffice es el panel web que usa el equipo de Discordia para administrar la plataforma: ver cómo se está usando, buscar cuentas y servidores, investigar reportes, suspender o eliminar lo que incumple los términos, atender pedidos de recuperación de cuenta y avisarles a los usuarios cuando algo no funciona.

Esta guía es para el staff de la plataforma. No hace falta saber nada técnico: alcanza con un navegador.

Las capturas son de una pantalla de escritorio con el tema oscuro. El backoffice se usa solo desde la web; en una pantalla chica funciona igual, pero el menú lateral se esconde detrás del botón ☰.

## Contenido

1. [Quién puede entrar](#1-quién-puede-entrar)
2. [Iniciar y cerrar sesión](#2-iniciar-y-cerrar-sesión)
3. [La pantalla principal](#3-la-pantalla-principal)
4. [Dashboard y métricas de la plataforma](#4-dashboard-y-métricas-de-la-plataforma)
5. [Usuarios](#5-usuarios)
6. [Solicitudes de recuperación de cuenta](#6-solicitudes-de-recuperación-de-cuenta)
7. [Servidores](#7-servidores)
8. [Estado de la plataforma e incidentes](#8-estado-de-la-plataforma-e-incidentes)
9. [Problemas comunes](#9-problemas-comunes)

## 1. Quién puede entrar

Al backoffice solo entra el **staff de la plataforma**. Es un rol aparte de los roles de cada servidor: ser dueño o administrador de un servidor en la app no te da acceso acá.

El rol de staff no se pide desde la app ni desde el backoffice. Lo asigna el equipo técnico a una cuenta de Discordia que ya existe. Si necesitás acceso, pedíselo a quien administra la plataforma y entrá con esa misma cuenta.

## 2. Iniciar y cerrar sesión

### Iniciar sesión

<img src="img/01-login.jpg" width="720" alt="Pantalla de inicio de sesión del backoffice con el correo y la contraseña completos">

1. Abrí la dirección del backoffice en el navegador.
2. En **Correo del equipo**, escribí el correo de tu cuenta de Discordia.
3. En **Contraseña**, escribí tu contraseña. Con el ojito de la derecha podés ver lo que escribiste.
4. Hacé clic en **Ingresar al panel**. Entrás directo al [dashboard](#4-dashboard-y-métricas-de-la-plataforma).

La sesión queda guardada en ese navegador durante 30 días. Mientras no la cierres, la próxima vez entrás sin volver a escribir la contraseña.

<img src="img/02-login-sin-permiso.jpg" width="720" alt="Mensaje de que el correo o la contraseña son incorrectos">

Si la cuenta no tiene el rol de staff, el backoffice responde lo mismo que con una contraseña equivocada: **El correo electrónico o la contraseña son incorrectos.** No dice si la cuenta existe, para no darle pistas a nadie. Si estás seguro de que la contraseña es la correcta, lo más probable es que tu cuenta no sea staff.

Hay otros dos avisos que te pueden aparecer:

- **Correo sin confirmar.** Si nunca confirmaste el correo de la cuenta, primero hacelo desde el mail que te mandó Discordia al registrarte.
- **Verificación en dos pasos.** Las cuentas que tienen activada la verificación en dos pasos todavía no pueden entrar al backoffice. Usá una cuenta de staff sin ese segundo paso.

Si le errás a la contraseña varias veces seguidas, el ingreso se bloquea un rato: el botón se desactiva y debajo aparece cuánto falta para volver a probar.

### Cerrar sesión

Hacé clic en **Cerrar sesión**, abajo de todo en el menú lateral. Volvés a la pantalla de inicio de sesión.

## 3. La pantalla principal

<img src="img/03-dashboard.jpg" width="720" alt="Pantalla principal del backoffice con el menú lateral y el dashboard">

La pantalla tiene tres partes:

- **El menú lateral**, a la izquierda, con las cinco secciones: **Dashboard**, **Usuarios**, **Solicitudes**, **Servidores** y **Estado**. El número rojo al lado de **Solicitudes** es la cantidad de pedidos de recuperación que esperan respuesta; se actualiza solo.
- **La barra de arriba**, con el nombre de la sección en la que estás. A la derecha hay un indicador con el estado de la plataforma, que se ve desde cualquier sección (en verde, **Todos los sistemas operativos**; en amarillo o rojo, si hay un incidente o un servicio caído) y el botón para cambiar de tema.
- **El contenido** de la sección.

### Tema claro u oscuro

<img src="img/07-tema-claro.jpg" width="720" alt="El dashboard con el tema claro">

El botón del sol, arriba a la derecha, pasa al tema claro. En el tema claro el botón es una luna y te devuelve al oscuro. El backoffice se acuerda de tu elección en ese navegador.

### Achicar el menú

<img src="img/08-menu-colapsado.jpg" width="720" alt="El menú lateral reducido a íconos">

El botón ☰, a la izquierda del título, achica el menú lateral para que queden solo los íconos y haya más lugar para el contenido. Si pasás el mouse por un ícono, ves el nombre de la sección. Volvé a hacer clic en ☰ para agrandarlo.

### Tabla o tarjetas

En **Usuarios**, **Solicitudes** y **Servidores**, los dos botones de la derecha de los filtros cambian entre ver el listado como tabla o como tarjetas. La tabla entra más filas en la pantalla; las tarjetas son más cómodas en una pantalla angosta. El backoffice recuerda cuál elegiste.

## 4. Dashboard y métricas de la plataforma

El dashboard muestra cómo se está usando Discordia en total, sumando todos los servidores.

<img src="img/03-dashboard.jpg" width="720" alt="Dashboard con las métricas de los últimos 7 días">

Arriba hay tres números del período elegido:

- **Usuarios activos**: cuántas personas distintas mandaron mensajes o entraron o salieron de un servidor.
- **Servidores creados**: cuántos servidores nuevos se crearon.
- **Mensajes enviados**: cuántos mensajes se mandaron entre todos los servidores.

<img src="img/04-dashboard-graficos.jpg" width="720" alt="Gráficos de usuarios activos, servidores creados y mensajes enviados por día">

Más abajo, los mismos tres datos se ven en gráficos, día por día. Si pasás el mouse por un punto o una barra, ves la fecha exacta y el valor.

### Elegir el período

1. En **Período**, elegí **Hoy**, **7 días**, **30 días** o **90 días**. Arranca en **7 días**.
2. Los números y los gráficos se actualizan solos.

<img src="img/05-dashboard-hoy.jpg" width="720" alt="Dashboard del día de hoy con los gráficos por hora">

Con **Hoy**, los gráficos van hora por hora en vez de día por día, así se ve a qué hora hay más movimiento.

<img src="img/06-dashboard-personalizado.jpg" width="720" alt="Período personalizado del 1 al 30 de noviembre">

Para ver un rango que no está en la lista:

1. Elegí **Personalizado**.
2. Aparecen los campos **Desde** y **Hasta**. Elegí las dos fechas.
3. Los datos se actualizan apenas cambiás una fecha.

Si en el período no hubo nada de actividad, en vez de gráficos vacíos aparece el aviso **Sin actividad en este período**.

Mientras tenés el dashboard abierto, los datos se refrescan solos cada tanto. No hace falta recargar la página.

## 5. Usuarios

En **Usuarios** están todas las cuentas de Discordia, de la más nueva a la más vieja.

<img src="img/09-usuarios.jpg" width="720" alt="Listado de usuarios con nombre, email, fecha de registro y estado">

De cada cuenta ves la foto y el nombre, el email, la fecha de registro y el estado:

- **Activo**: la cuenta funciona normalmente.
- **Pendiente**: la persona se registró pero todavía no confirmó su correo.
- **Suspendido**: el staff suspendió la cuenta y no puede entrar a Discordia.

Si hay muchas cuentas, abajo del listado aparecen los botones para pasar de página.

### Buscar una cuenta

<img src="img/10-usuarios-buscar.jpg" width="720" alt="Búsqueda de usuarios por la palabra sosa">

1. Escribí en el buscador **Nombre o email**. Sirve una parte del nombre o del correo, y no importan las mayúsculas. Los acentos sí cuentan: "Ríos" no encuentra a quien está escrito "Rios".
2. El listado se filtra mientras escribís.

### Filtrar por estado

<img src="img/11-usuarios-suspendidos.jpg" width="720" alt="Listado filtrado por usuarios suspendidos">

1. Elegí **Activos**, **Pendientes** o **Suspendidos** en los botones de la derecha del buscador.
2. Para ver todas las cuentas de nuevo, elegí **Todos** o hacé clic en **Limpiar filtros**.

La búsqueda y el filtro se pueden combinar: por ejemplo, las cuentas suspendidas con "gmail" en el correo.

<img src="img/12-usuarios-tarjetas.jpg" width="720" alt="Listado de usuarios en tarjetas">

Así se ve el mismo listado en tarjetas. Las cuentas suspendidas tienen el borde rojo.

### El expediente de un usuario

El expediente junta en un solo lugar todo lo que hace falta para investigar una cuenta: su estado, en qué servidores está, qué hizo últimamente, qué reportes recibió y qué sanciones tiene.

<img src="img/13-expediente-usuario.jpg" width="720" alt="Expediente de Brian Ledesma con sus datos, servidores y actividad reciente">

1. Buscá la cuenta en **Usuarios**.
2. Hacé clic en **Ver expediente**.

Arriba de todo están el **estado de la cuenta**, la **fecha de registro**, el **email** y la **última actividad**. Después vienen estas secciones:

- **Servidores**: a qué servidores pertenece y desde cuándo.
- **Actividad reciente**: los mensajes que mandó (en qué canal y de qué servidor) y cuándo entró o salió de un servidor. El backoffice muestra dónde escribió, no el texto de los mensajes.

<img src="img/14-expediente-usuario-reportes.jpg" width="720" alt="Reportes recibidos por el usuario, con su motivo y estado">

- **Reportes recibidos**: lo que otros miembros reportaron de esta persona, ya sea un mensaje o el usuario en sí. Cada uno muestra el motivo, en qué servidor fue, la fecha y cómo quedó: **Pendiente**, **Resuelto** o **Descartado**.

<img src="img/15-expediente-usuario-moderacion.jpg" width="720" alt="Acciones de moderación y seguridad de la cuenta, con el botón para suspender">

- **Acciones de moderación**: las sanciones que recibió. Incluye las que pusieron los moderadores de cada servidor (expulsión, baneo, silencio y sus levantamientos) y las del staff (suspensión y reactivación de la cuenta).
- **Seguridad de la cuenta**: las solicitudes de recuperación de cuenta que mandó y cómo se resolvieron. Ver [Solicitudes de recuperación de cuenta](#6-solicitudes-de-recuperación-de-cuenta).

Al final está el botón para [suspender](#suspender-un-usuario) o [reactivar](#reactivar-un-usuario) la cuenta.

### Ver todo el historial de una sección

Cada sección del expediente muestra los últimos cinco elementos. Para ver el resto:

<img src="img/16-expediente-ver-todos.jpg" width="720" alt="Toda la actividad reciente del usuario, en páginas de a diez">

1. Hacé clic en **Ver todos**, a la derecha del título de la sección.
2. Se abre el historial completo, de a diez elementos por página. Abajo están los botones para pasar de página.
3. Para volver al expediente, usá la flecha que está a la izquierda del nombre.

### Saltar de un expediente a otro

Las tarjetas del expediente que tienen una flecha a la derecha se pueden abrir. Si hacés clic en un servidor, en un reporte o en una sanción que se puso dentro de un servidor, pasás al expediente de ese servidor. Desde el expediente de un servidor, un reporte te lleva al de la persona reportada. Con la flecha de arriba a la izquierda volvés al expediente anterior.

El expediente abierto queda en la dirección de la página. Si la copiás y se la mandás a alguien del staff, le abre el mismo expediente.

### Suspender un usuario

Suspender una cuenta es la sanción más fuerte que hay para una persona: vale para toda la plataforma, no solo para un servidor.

<img src="img/17-suspender-usuario.jpg" width="720" alt="Confirmación para suspender a Brian Ledesma">

1. Abrí el expediente de la cuenta.
2. Bajá hasta el final y hacé clic en **Suspender usuario**.
3. Leé el aviso y confirmá con **Sí, suspender**.

Desde ese momento:

- La persona no puede iniciar sesión en Discordia, ni en la app ni en la web.
- Si estaba conectada, se le cierra la sesión.
- Su perfil deja de verse para el resto de los usuarios.

<img src="img/18-usuario-suspendido.jpg" width="720" alt="Expediente con la suspensión recién aplicada en las acciones de moderación">

En el expediente, la suspensión aparece primera en **Acciones de moderación** y el botón cambia a **Reactivar usuario**. En el listado de usuarios, el estado pasa a **Suspendido**.

Suspender no borra nada. Los mensajes, los servidores y el historial de la cuenta quedan como estaban, por si después hace falta reactivarla.

### Reactivar un usuario

<img src="img/19-expediente-suspendido.jpg" width="720" alt="Expediente de una cuenta suspendida, con el aviso de la fecha de suspensión">

El expediente de una cuenta suspendida muestra arriba, en rojo, desde cuándo está suspendida.

<img src="img/20-reactivar-usuario.jpg" width="720" alt="Confirmación para reactivar a Ornella Bustos">

1. Abrí el expediente de la cuenta suspendida.
2. Bajá hasta el final y hacé clic en **Reactivar usuario**.
3. Confirmá con **Sí, reactivar**.

La persona puede volver a iniciar sesión y su perfil vuelve a verse. La reactivación queda registrada en **Acciones de moderación**, junto a la suspensión.

## 6. Solicitudes de recuperación de cuenta

Cuando alguien tiene activada la verificación en dos pasos y pierde el celular con la app autenticadora y también sus códigos de recuperación, no puede entrar más a su cuenta. Desde la pantalla de inicio de sesión de la app puede pedir que el staff le desactive la verificación en dos pasos. Esos pedidos llegan a **Solicitudes**.

### Ver las solicitudes

<img src="img/21-solicitudes.jpg" width="720" alt="Listado de solicitudes pendientes">

Al entrar ves las solicitudes **Pendientes**, de la más nueva a la más vieja. De cada una ves quién la mandó, el email, cuándo la envió y el principio del mensaje que escribió.

Con los botones de arriba podés ver las **Aprobadas**, las **Rechazadas** o **Todas**. El buscador filtra por nombre o email.

<img src="img/25-solicitudes-todas.jpg" width="720" alt="Todas las solicitudes, con sus estados">

### Revisar una solicitud

<img src="img/22-solicitud-detalle.jpg" width="720" alt="Detalle de la solicitud de Josefina Arias">

1. Hacé clic en **Ver solicitud**.
2. Leé el mensaje completo. Ahí la persona cuenta qué le pasó.
3. Mirá los datos de la cuenta: cuándo mandó el pedido, cuándo se creó la cuenta, en qué estado está y cuántas **solicitudes anteriores** mandó (y cuántas de esas se rechazaron).
4. Si necesitás más contexto, hacé clic en **Ver expediente completo** para abrir el [expediente](#el-expediente-de-un-usuario) de la cuenta.

Algunas cosas que conviene mirar antes de decidir: si la cuenta es nueva, si tiene reportes o sanciones, si mandó muchos pedidos seguidos o si ya le rechazaron otros.

### Aprobar o rechazar

<img src="img/23-aprobar-solicitud.jpg" width="720" alt="Confirmación para aprobar la recuperación de Josefina Arias">

1. Desde el detalle de la solicitud, hacé clic en **Aprobar** o en **Rechazar**.
2. Leé el aviso y confirmá con **Sí, aprobar** o **Sí, rechazar**.

Qué pasa en cada caso:

- **Aprobar**: se desactiva la verificación en dos pasos de la cuenta y se invalidan sus códigos de recuperación. La persona puede volver a entrar solo con su correo y su contraseña, y le llega un mail avisándole. Conviene recomendarle que vuelva a activar la verificación en dos pasos con su celular nuevo.
- **Rechazar**: la verificación en dos pasos sigue activa y la persona sigue sin poder entrar. Le llega un mail que le dice que no se pudo validar su pedido.

<img src="img/24-solicitud-aprobada.jpg" width="720" alt="Solicitud aprobada, con quién la aprobó y cuándo">

Aparece la confirmación (**Solicitud aprobada** o **Solicitud rechazada**) y el detalle muestra quién la resolvió y cuándo. El contador del menú lateral baja en uno.

<img src="img/26-solicitud-resuelta.jpg" width="720" alt="Una solicitud que ya fue aprobada, con una solicitud anterior">

Las solicitudes resueltas se pueden seguir abriendo para ver quién las resolvió, pero ya no se pueden cambiar. Si dos personas del staff abren la misma solicitud y una la resuelve primero, la otra ve el aviso **Esta solicitud ya fue resuelta por otro miembro del staff**.

## 7. Servidores

En **Servidores** están todos los servidores de la plataforma, del más nuevo al más viejo.

<img src="img/27-servidores.jpg" width="720" alt="Listado de servidores con dueño, miembros, fecha de creación y estado">

De cada servidor ves el ícono y el nombre, el dueño, cuántos miembros tiene, cuándo se creó y si está **Activo** o **Suspendido**.

### Buscar un servidor

<img src="img/28-servidores-buscar.jpg" width="720" alt="Búsqueda de servidores por la palabra ajedrez">

Escribí una parte del nombre en el buscador **Nombre del servidor**. El listado se filtra mientras escribís.

### El expediente de un servidor

<img src="img/29-expediente-servidor.jpg" width="720" alt="Expediente del servidor Ingeniería Informática 2C 2026">

1. Buscá el servidor.
2. Hacé clic en **Ver expediente**.

Arriba están el **estado**, la **fecha de creación**, la cantidad de **miembros** y el **dueño**. Debajo:

- **Actividad de mensajería reciente**: un gráfico con los mensajes de cada uno de los últimos 7 días. Si no hubo mensajes, lo dice.
- **Reportes recibidos**: lo que los miembros reportaron dentro de ese servidor, con el motivo, a quién se reportó y cómo quedó.
- **Acciones de moderación**: las expulsiones, baneos y silencios que aplicaron los moderadores del servidor, y las suspensiones del staff.

<img src="img/30-expediente-servidor-reportes.jpg" width="720" alt="Reportes y acciones de moderación del servidor, con los botones para suspender y eliminar">

Al final están los botones para [suspender](#suspender-un-servidor) y [eliminar](#eliminar-un-servidor) el servidor.

Igual que en el expediente de un usuario, cada sección muestra los últimos cinco elementos y tiene su **Ver todos**.

<img src="img/31-salto-a-usuario.jpg" width="720" alt="Expediente de Lisandro Peña abierto desde un reporte del servidor">

Si hacés clic en un reporte o en una acción de moderación, pasás al expediente de la persona involucrada. Así, por ejemplo, desde un reporte por pasar resoluciones de parciales llegás a la cuenta de quien lo hizo y ves si tiene otros antecedentes. La flecha de arriba a la izquierda te devuelve al servidor.

### Métricas de actividad de un servidor

<img src="img/32-metricas-servidor.jpg" width="720" alt="Métricas de actividad del servidor en los últimos 7 días">

1. En el expediente del servidor, hacé clic en **Ver métricas de actividad**.
2. Elegí el período: **Hoy**, **7 días**, **30 días**, **90 días** o **Personalizado** (con **Desde** y **Hasta**).

Para el período elegido ves:

- **Miembros activos**: cuántos miembros mandaron mensajes, entraron o salieron del servidor.
- **Mensajes enviados**: cuántos mensajes hubo en todos sus canales.
- **Miembros nuevos**: cuántas personas se unieron.

Si el servidor no tuvo actividad en ese período, aparece **Sin actividad en este período** en vez de números en cero.

### Crecimiento de miembros

<img src="img/33-crecimiento-90-dias.jpg" width="720" alt="Gráfico de la cantidad de miembros del servidor día a día en los últimos 90 días">

Debajo de las métricas está el gráfico **Crecimiento de miembros**: cuántos miembros tenía el servidor al cierre de cada día del período. Las subidas son personas que se unieron y las bajadas, personas que se fueron, las expulsaron o las banearon. Sirve para ver si el servidor está creciendo, si se estancó o si de golpe perdió gente.

El gráfico usa el mismo período que elegiste para las métricas.

### Exportar las métricas a CSV

Para analizar las métricas en una planilla (Excel, Google Sheets o lo que uses):

<img src="img/34-exportar-csv.jpg" width="720" alt="Confirmación para exportar las métricas del servidor">

1. En las métricas del servidor, elegí el período que querés exportar.
2. Hacé clic en **Exportar CSV**, arriba a la derecha.
3. Revisá las fechas en el aviso y confirmá con **Exportar CSV**.
4. El navegador descarga el archivo.

El archivo se llama con el nombre del servidor y las fechas, por ejemplo `metricas-ingenieria-informatica-2c-2026_2026-09-04_2026-12-02.csv`. Tiene una fila con el inicio y el fin del período y los mismos tres totales que ves en pantalla:

```
from,to,active_members,messages_sent,new_members
2026-09-04T03:00:00.000Z,2026-12-02T21:40:00.000Z,23,11032,18
```

Las fechas del archivo están en hora UTC (tres horas más que en Argentina).

### Suspender un servidor

Suspender un servidor lo bloquea mientras se investiga una denuncia, sin borrar nada.

<img src="img/35-expediente-servidor-reportado.jpg" width="720" alt="Expediente del servidor Cuentas premium baratas, con un reporte pendiente">

<img src="img/36-suspender-servidor.jpg" width="720" alt="Confirmación para suspender el servidor">

1. Abrí el expediente del servidor.
2. Bajá hasta el final y hacé clic en **Suspender servidor**.
3. Confirmá con **Suspender servidor**.

Mientras está suspendido, ningún miembro puede entrar al servidor, ni siquiera el dueño. Los canales, los mensajes y los roles se conservan tal cual.

<img src="img/37-servidor-suspendido.jpg" width="720" alt="Expediente del servidor suspendido, con el aviso en rojo y el botón para reactivarlo">

El expediente muestra arriba desde cuándo está suspendido, y la suspensión queda en **Acciones de moderación**.

Para levantar la suspensión, hacé clic en **Reactivar servidor** y confirmá. Los miembros vuelven a entrar como siempre.

### Eliminar un servidor

Eliminar un servidor es para cuando incumple los términos de la plataforma y no tiene sentido conservarlo. **No se puede deshacer.**

<img src="img/38-eliminar-servidor.jpg" width="720" alt="Confirmación para eliminar el servidor, con su nombre escrito">

1. Abrí el expediente del servidor.
2. Bajá hasta el final y hacé clic en **Eliminar servidor**.
3. Para confirmar, escribí el nombre del servidor tal cual aparece, con mayúsculas y espacios.
4. Hacé clic en **Sí, eliminar**. El botón no se habilita hasta que el nombre coincida.

<img src="img/39-servidor-eliminado.jpg" width="720" alt="Aviso de que la eliminación está en curso">

El backoffice avisa que la eliminación está en curso. En unos segundos se borran para siempre los canales, los mensajes y los roles del servidor, y sus miembros pierden el acceso. Después desaparece del listado.

Si solo necesitás frenar el servidor mientras investigás, [suspendelo](#suspender-un-servidor) en lugar de eliminarlo.

## 8. Estado de la plataforma e incidentes

Cuando algo no anda bien en Discordia (los mensajes tardan, la voz se corta) o hay un mantenimiento programado, desde **Estado** publicás un **incidente**. Mientras esté activo, todos los usuarios ven un aviso en la app y en la web. Cuando lo marcás como resuelto, el aviso desaparece.

### La pantalla de estado

<img src="img/40-estado.jpg" width="720" alt="Pantalla de estado con todos los sistemas operativos">

Arriba ves el estado general de la plataforma:

- **Todos los sistemas operativos**: no hay incidentes activos y los usuarios no ven ningún aviso.
- **Servicio degradado**: hay un incidente de degradación activo.
- **En mantenimiento**: hay un mantenimiento activo.

Debajo están los **Incidentes activos**.

<img src="img/41-estado-abajo.jpg" width="720" alt="Salud de los servicios e historial reciente">

Más abajo:

- **Salud de los servicios**: el resultado de los chequeos automáticos de cada parte de Discordia (identidad y autenticación, servidores y canales, mensajería, notificaciones, voz, administración y métricas). Cada uno dice **Saludable**, **No disponible** o **Sin datos**, y hace cuánto se verificó. Se actualiza en vivo, sin recargar.
- **Historial reciente**: los últimos incidentes resueltos, con la fecha, el tipo y cuánto duraron. **Ver historial completo** lleva al [historial](#historial-de-incidentes).

### Cuando un servicio se cae

<img src="img/42-servicio-caido.jpg" width="720" alt="Aviso de que la voz no está disponible y de que los usuarios todavía no ven ningún aviso">

Si un chequeo automático falla y todavía no hay un incidente publicado para ese servicio, el backoffice te avisa:

- Arriba aparece en rojo qué servicio no está disponible, con el botón **Publicar incidente**.
- En **Salud de los servicios**, la tarjeta del servicio se marca en rojo con la leyenda **Incidente no publicado**.
- El indicador de la barra de arriba cambia, por ejemplo a **1 servicio no disponible**, en cualquier sección en la que estés.

Los usuarios no se enteran de nada hasta que publiques el incidente.

### Publicar un incidente

<img src="img/43-publicar-incidente.jpg" width="720" alt="Formulario para publicar un incidente, completo">

1. Hacé clic en **Publicar incidente**.
2. Completá el formulario:
   - **Título**: lo primero que van a leer los usuarios. Corto y claro, por ejemplo "Cortes en los canales de voz". Hasta 160 caracteres.
   - **Descripción**: qué está fallando, qué sigue funcionando y qué está haciendo el equipo. Hasta 5000 caracteres.
   - **Tipo de incidente**: **Degradación** si algo anda mal, o **Mantenimiento** si es un trabajo programado.
   - **Servicios afectados**: marcá al menos uno. Si abriste el formulario desde el aviso de un servicio caído, ese servicio ya viene marcado.
3. Hacé clic en **Publicar**.

<img src="img/44-incidente-publicado.jpg" width="720" alt="Confirmación de que el incidente se publicó">

El aviso es inmediato: apenas lo publicás, los usuarios ya lo ven en la app. Hacé clic en **Entendido** para cerrar la confirmación.

<img src="img/45-incidente-activo.jpg" width="720" alt="Incidente activo en la pantalla de estado y estado general degradado">

El incidente aparece en **Incidentes activos**, con su tipo, los servicios afectados y hace cuánto se publicó. El estado general y el indicador de la barra de arriba cambian a **Servicio degradado** (o **En mantenimiento**).

Si hay más de un incidente activo, todos se ven en la lista. El estado general toma el tipo del más reciente.

### Resolver un incidente

<img src="img/46-resolver-incidente.jpg" width="720" alt="Confirmación para resolver el incidente">

1. Cuando el problema esté solucionado, hacé clic en **Marcar como resuelto** al lado del incidente.
2. Confirmá con **Resolver**.

El aviso deja de mostrarse a todos los usuarios y el incidente pasa al historial. Si no quedan otros incidentes activos, el estado vuelve a **Todos los sistemas operativos**.

Si otra persona del staff lo resolvió antes que vos, no pasa nada: el incidente igual queda resuelto.

### Historial de incidentes

<img src="img/47-historial.jpg" width="720" alt="Historial con todos los incidentes resueltos">

Desde **Ver historial completo** llegás a todos los incidentes que se publicaron y resolvieron. De cada uno ves el título, los servicios afectados, el tipo, cuándo empezó y cuánto duró.

<img src="img/48-historial-filtros.jpg" width="720" alt="Historial filtrado por incidentes de mantenimiento">

Para encontrar uno en particular:

- Buscá por palabras del título o de la descripción.
- Elegí el tipo: **Todos**, **Degradación** o **Mantenimiento**.
- Elegí un servicio en **Todos los servicios**.
- Elegí el período en **Todo el historial**: los últimos 7, 30 o 90 días.

**Limpiar filtros** vuelve a mostrar todo.

<img src="img/49-incidente-detalle.jpg" width="720" alt="Detalle de un incidente con el aviso que vieron los usuarios y la línea de tiempo">

Con **Ver detalle** abrís un incidente. Ahí ves el aviso tal como lo vieron los usuarios, los servicios afectados y la línea de tiempo: cuándo se publicó y quién lo publicó, y cuándo se resolvió, quién lo resolvió y cuánto duró.

Para volver a la pantalla de estado, usá **Volver al estado de la plataforma**, arriba a la izquierda.

## 9. Problemas comunes

**Me dice que el correo o la contraseña son incorrectos, pero estoy seguro de que están bien.** Lo más probable es que tu cuenta no tenga el rol de staff. Pedile acceso a quien administra la plataforma. También puede ser que tenga activada la verificación en dos pasos, que todavía no funciona en el backoffice.

**Aparece "No tenés permisos para ver esta sección".** Te sacaron el rol de staff mientras tenías el backoffice abierto. Si creés que es un error, hablá con quien administra la plataforma.

**Me sacó del backoffice de golpe.** La sesión venció o se cerró desde otro lado. Volvé a iniciar sesión.

<img src="img/50-sin-conexion.jpg" width="720" alt="Pantalla de sin conexión que se reintenta sola">

**Aparece la pantalla "Sin conexión".** El navegador perdió la conexión a internet. No hace falta hacer nada: el backoffice se reintenta solo y vuelve a donde estabas cuando vuelve la conexión.

**Un listado o un expediente no carga.** Aparece un aviso con un botón para reintentar. Si sigue fallando, mirá la pantalla de [Estado](#8-estado-de-la-plataforma-e-incidentes): puede que el servicio de administración o el de métricas no esté disponible.

**Eliminé un servidor por error.** No se puede recuperar. Antes de eliminar, si tenés dudas, suspendé el servidor: se puede reactivar cuando quieras.
