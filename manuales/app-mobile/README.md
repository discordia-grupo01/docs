# Guía de usuario de la app de Discordia

Esta guía cuenta cómo usar Discordia desde el celular: crear la cuenta, entrar a servidores, chatear, hablar por voz y, si administrás un servidor, cómo configurarlo y moderarlo.

Las capturas son de un Android con el tema oscuro. En iPhone la app se ve igual; lo único que cambia son los permisos del sistema.

## Contenido

1. [Instalar la app](#1-instalar-la-app)
2. [Crear una cuenta e iniciar sesión](#2-crear-una-cuenta-e-iniciar-sesión)
3. [La pantalla principal](#3-la-pantalla-principal)
4. [Servidores](#4-servidores)
5. [Chatear en un canal](#5-chatear-en-un-canal)
6. [Mensajes directos](#6-mensajes-directos)
7. [Canales de voz](#7-canales-de-voz)
8. [Miembros y perfiles](#8-miembros-y-perfiles)
9. [Tu perfil](#9-tu-perfil)
10. [Notificaciones](#10-notificaciones)
11. [Administrar un servidor](#11-administrar-un-servidor)
12. [Configuración de tu cuenta](#12-configuración-de-tu-cuenta)
13. [Premium, puntos y boosts](#13-premium-puntos-y-boosts)
14. [Problemas comunes](#14-problemas-comunes)

## 1. Instalar la app

Hay dos maneras de usar Discordia en el celular: instalar el **APK de Android**, o abrirla adentro de **Expo Go**, una app gratis que se baja de la tienda. Cuál te conviene depende del teléfono que tengas y de lo que quieras hacer:

| Diferencias | APK de Android | Expo Go |
|---|---|---|
| Celulares | Solo Android | Android y iPhone |
| Notificaciones push | Sí | No |
| Compartir pantalla en una llamada | Sí | No |

Todo lo demás funciona igual en las dos.

<details>
<summary><b>Instalar el APK en Android</b></summary>

1. Desde el celular, entrá a la [última versión publicada](https://github.com/discordia-grupo01/app-mobile/releases/latest).
2. Abajo de la descripción, en **Assets**, tocá el archivo que termina en `.apk` para bajarlo.
3. Cuando termina la descarga, tocá **Abrir**. Si cerraste el aviso, el archivo queda en **Descargas**.
4. Android te va a decir que esa app no tiene permiso para instalar aplicaciones desconocidas. Tocá **Configuración**, prendé **Permitir de esta fuente** y volvé atrás.
5. Tocá **Instalar**. Si aparece un aviso de Play Protect, tocá **Instalar de todos modos**.
6. Listo: abrí **Discordia** desde el cajón de aplicaciones.

Para pasar a una versión nueva, repetís los mismos pasos: el APK nuevo se instala encima del anterior y no perdés la sesión.

</details>

<details>
<summary><b>Usar Expo Go, con la app corriendo en tu computadora</b></summary>

Esta opción es para quien tenga el código del proyecto y quiera probar sus propios cambios. El celular y la computadora tienen que estar en la misma red wifi.

1. En la computadora, con [Node.js](https://nodejs.org) instalado, cloná el repositorio y entrá a la carpeta `app-mobile`.
2. Copiá el archivo de variables e instalá las dependencias:

   ```bash
   cp .env.example .env
   npm install
   ```

3. Levantá la app:

   ```bash
   npm start
   ```

4. La terminal muestra un código QR. Escanealo con Expo Go (Android) o con la cámara (iPhone).

Si en vez de Expo Go preferís un build nativo en un emulador, `npm run android` (o `npm run ios`) compila la app en tu máquina, pero necesita el SDK de Android o Xcode. Está explicado en el [README de `app-mobile`](https://github.com/discordia-grupo01/app-mobile#readme).

</details>

## 2. Crear una cuenta e iniciar sesión

### Crear una cuenta

<table>
  <tr>
    <td><img src="img/02-registro.jpg" width="260" alt="Formulario para crear una cuenta, completo"></td>
    <td><img src="img/46-registro-revisa-correo.jpg" width="260" alt="Aviso de que se mandó el mail de confirmación"></td>
  </tr>
</table>

1. Abrí la app y tocá la pestaña **Crear Cuenta**.
2. Completá los tres campos:
   - **Nombre de usuario**: el nombre que van a ver los demás. Lo podés cambiar después.
   - **Correo electrónico**: tiene que ser uno al que tengas acceso, porque te vamos a mandar un mail.
   - **Contraseña**: con el ojito de la derecha podés ver lo que escribiste.
3. Tocá **Crear Cuenta**. La app te avisa que te mandó un mail a la dirección que pusiste.
4. Abrí el mail de Discordia y tocá el enlace para confirmar el correo. Si no lo ves, buscalo en spam o promociones.

<!-- Captura del mail de confirmación (desde prod) -->

5. El enlace abre la app y el correo queda confirmado ahí mismo.
6. Listo: tocá **Volver al inicio de sesión** y entrá con tu correo y tu contraseña.

Hasta que no confirmes el correo, la app no te deja entrar. Si el enlace venció cuando lo abrís, la app te muestra el botón **Reenviar confirmación** para pedir uno nuevo.

Si preferís no crear una contraseña, tocá **Continuar con Google** y elegí tu cuenta de Google. En ese caso el correo ya queda confirmado.

### Iniciar sesión

<img src="img/01-login.jpg" width="260" alt="Pantalla de inicio de sesión completa">

1. En la pestaña **Iniciar Sesión**, escribí tu correo y tu contraseña.
2. Tocá **Iniciar Sesión**.
3. Si tenés activada la [verificación en dos pasos](#verificación-en-dos-pasos), la app te pide el código de seis números de tu app autenticadora. Escribilo y confirmá. Si perdiste el celular con la app autenticadora, podés usar uno de tus códigos de recuperación.

La sesión queda guardada en el celular: la próxima vez que abras la app, entrás directo.

### Recuperar la contraseña

<table>
  <tr>
    <td><img src="img/44-recuperar-contrasena.jpg" width="260" alt="Pedir el enlace para recuperar la contraseña"></td>
    <td><img src="img/45-recuperar-contrasena-enviado.jpg" width="260" alt="Aviso de que se mandó el enlace"></td>
  </tr>
</table>

1. En la pantalla de inicio de sesión, tocá **¿Olvidaste tu contraseña?**.
2. Escribí el correo de tu cuenta y tocá **Enviar enlace**.
3. Te llega un mail con un enlace. Tocalo y se abre la app.
4. Elegí ahí la contraseña nueva y, apenas la guardás, ya entrás con ella.

Por seguridad, la app siempre dice que mandó el mail, aunque el correo no tenga una cuenta. Si no te llega, fijate que lo hayas escrito bien.

### Entrar con PIN

Si [configuraste un PIN](#pin-de-acceso-rápido) en este celular, cuando cerrás sesión la app ya no te pide el correo y la contraseña:

<img src="img/51-entrar-con-pin.jpg" width="260" alt="Pantalla para entrar con el PIN">

1. La app te saluda por tu nombre y te pide el PIN.
2. Escribilo y tocá **Ingresar**.

Si le errás varias veces seguidas, el PIN se bloquea un rato y tenés que entrar con el correo y la contraseña. Para entrar con otra cuenta, tocá **¿No sos vos? Iniciar sesión con otra cuenta**. El PIN solo sirve en el celular donde lo creaste.

### Cerrar sesión

1. Tocá el engranaje de la barra de abajo.
2. Bajá hasta el final y tocá **Cerrar sesión**.
3. Confirmá con **Cerrar sesión**.

<table>
  <tr>
    <td><img src="img/49-configuracion-abajo.jpg" width="260" alt="Final de la configuración con el botón para cerrar sesión"></td>
    <td><img src="img/50-cerrar-sesion.jpg" width="260" alt="Confirmación para cerrar sesión"></td>
  </tr>
</table>

## 3. La pantalla principal

<img src="img/03-inicio-mensajes-directos.jpg" width="260" alt="Pantalla principal con la lista de mensajes directos">

La pantalla tiene tres partes:

- **La barra de la izquierda** muestra tus servidores, cada uno con su ícono. El botón de arriba, el de la casita, te lleva a tus mensajes directos. El **+** de abajo sirve para crear un servidor o sumarte a uno.
- **La parte central** cambia según dónde estés: en la casita ves tus conversaciones privadas, y en un servidor, sus canales.
- **La barra de abajo** es tu panel: tu foto y tu estado, la campanita de notificaciones, los botones para silenciar el micrófono y el audio, y el engranaje de configuración.

Cuando un servidor o un canal tiene mensajes que no leíste, aparece un puntito blanco a su izquierda. Los números rojos son menciones o mensajes directos sin leer.

### Marcar un servidor como leído

<table>
  <tr>
    <td><img src="img/81-marcar-servidor-leido.jpg" width="260" alt="Opción Marcar como leído al mantener apretado un servidor"></td>
    <td><img src="img/82-servidor-leido.jpg" width="260" alt="Los canales del servidor ya sin los puntitos de no leído"></td>
  </tr>
</table>

Si se te juntaron mensajes que no te interesa leer, mantené apretado el ícono del servidor y tocá **Marcar como leído**: se van los puntitos de todos sus canales de una vez.

## 4. Servidores

Un servidor es una comunidad: el grupo de la facultad, el de los amigos, el de una actividad que compartís con otros. Adentro se organiza en categorías y canales.

<table>
  <tr>
    <td><img src="img/04-servidor-canales.jpg" width="260" alt="Canales de un servidor agrupados por categoría"></td>
    <td><img src="img/42-agregar-servidor.jpg" width="260" alt="Opciones para agregar un servidor"></td>
  </tr>
</table>

**Entrar a un servidor.** Tocá su ícono en la barra de la izquierda. Vas a ver los canales agrupados por categoría; las categorías se pliegan y despliegan tocando su nombre.

**Crear un servidor o sumarte a uno.** Tocá el **+** de la barra de la izquierda:

- **Crear servidor**: le ponés un nombre y, si querés, un ícono (PNG, JPEG o WEBP de hasta 5 MB). Vas a ser el dueño y empieza con un canal de texto y uno de voz.
- **Unirme con enlace**: pegás el link o el código de invitación que te pasaron.

<table>
  <tr>
    <td><img src="img/16-menu-servidor.jpg" width="260" alt="Menú de opciones del servidor"></td>
    <td><img src="img/17-invitar.jpg" width="260" alt="Pantalla para invitar miembros"></td>
  </tr>
</table>

**El menú del servidor.** Tocá el nombre del servidor, arriba de todo. Desde ahí podés invitar gente, cambiar las notificaciones del servidor, ver los boosts y los emojis, y, si tenés permisos, entrar a la configuración, crear canales y categorías o [transferir la propiedad](#transferir-la-propiedad). Al final está **Abandonar servidor**.

**Invitar a alguien.** En **Invitar** generás un enlace que dura 7 días. Si querés, le ponés un límite de usos: por ejemplo, 1 si es para una sola persona. Copiás el enlace y se lo pasás por donde quieras. Desde la misma pantalla podés revocar las invitaciones que ya no quieras que funcionen. Cuando el servidor llega al nivel 3 de boosts, tiene además un link propio que no vence.

### Cuando un servidor está suspendido

<img src="img/104-servidor-suspendido.jpg" width="260" alt="Servidor suspendido, con el triángulo de aviso en su ícono">

A veces el equipo de la plataforma suspende un servidor. Mientras dure, su ícono queda con un triángulo de aviso en la barra de la izquierda y, al entrar, en vez de los canales ves el cartel que lo explica. El servidor sigue en tu lista y vas a poder entrar de nuevo cuando levanten la suspensión.

## 5. Chatear en un canal

<table>
  <tr>
    <td><img src="img/05-canal-mensajes.jpg" width="260" alt="Conversación en un canal de texto"></td>
    <td><img src="img/06-mencion-sugerencias.jpg" width="260" alt="Sugerencias al escribir una mención"></td>
  </tr>
</table>

Tocá un canal con **#** para abrirlo. Los mensajes más nuevos quedan abajo; para ver los anteriores, deslizá hacia arriba.

**Escribir.** Usá el cuadro de abajo y tocá la flecha para mandar. Con el clip adjuntás archivos (hasta 10 MB cada uno, o 50 MB si tenés Premium) y con la carita agregás emojis.

Si el archivo pesa más de lo permitido, el mensaje no se manda y la app te avisa debajo del cuadro de texto, con las dos formas de subir el límite: el nivel 2 de boosts lo lleva a 25 MB para todos los miembros de ese servidor, y Premium te da 50 MB en cualquiera.

<img src="img/85-adjunto-pasado-de-tamano.jpg" width="260" alt="Aviso de que el archivo supera el límite, con las opciones para subirlo">

**Darle formato al texto.** Los mensajes aceptan símbolos al estilo Markdown: `**negrita**`, `*cursiva*`, `~~tachado~~`, `||spoiler||`, listas, citas, títulos y bloques de código, entre otros. En la app los símbolos se ven mientras escribís y el formato aparece cuando mandás el mensaje.

<table>
  <tr>
    <td><img src="img/54-formato-titulo-lista.jpg" width="260" alt="Mensaje con título, lista y bloque de código"></td>
    <td><img src="img/53-formato-mensajes.jpg" width="260" alt="Mensajes con cita, link, subrayado y spoiler"></td>
  </tr>
</table>

Todos los formatos, con ejemplos, están en [Formato de mensajes](formato-de-mensajes.md).

**Mencionar a alguien.** Escribí **@** y las primeras letras del nombre: la app te muestra los miembros que coinciden y elegís uno. La persona mencionada recibe un aviso aunque tenga el canal silenciado.

<table>
  <tr>
    <td><img src="img/07-mensaje-enviado.jpg" width="260" alt="Mensaje con mención enviado y su respuesta"></td>
    <td><img src="img/08-acciones-mensaje.jpg" width="260" alt="Acciones sobre un mensaje"></td>
  </tr>
</table>

**Editar, borrar o reaccionar.** Mantené apretado un mensaje para ver sus opciones. En los tuyos podés editarlos o eliminarlos; en los de los demás podés reaccionar o reportarlos. Si sos moderador, también podés borrar mensajes de otros.

<table>
  <tr>
    <td><img src="img/09-selector-emojis.jpg" width="260" alt="Selector de emojis"></td>
    <td><img src="img/10-reacciones.jpg" width="260" alt="Mensajes con reacciones"></td>
  </tr>
</table>

**Reacciones.** Elegí **Agregar reacción** y buscá el emoji, por categoría o escribiendo su nombre. En la pestaña **Del servidor** están los emojis propios de esa comunidad. Las reacciones aparecen debajo del mensaje con la cantidad de personas que las usaron; la tuya se ve resaltada. Si la tocás de nuevo, la sacás.

**Reportar un mensaje.** Si algo no está bien, mantené apretado el mensaje y tocá **Reportar**. Elegí el motivo que mejor describa el problema: spam, acoso o insultos, discurso de odio, contenido violento, datos personales expuestos u otro. Después agregá un detalle si querés y confirmá. El reporte les llega a los moderadores del servidor.

<table>
  <tr>
    <td><img src="img/83-reportar-mensaje.jpg" width="260" alt="Motivos para reportar un mensaje"></td>
    <td><img src="img/84-reporte-enviado.jpg" width="260" alt="Aviso de que el reporte se envió"></td>
  </tr>
</table>

<img src="img/11-busqueda.jpg" width="260" alt="Resultados de búsqueda de mensajes">

**Buscar mensajes.** La lupa de arriba busca en todos los canales del servidor que podés ver. Con **De:** filtrás por autor. Al tocar un resultado, la app te lleva al mensaje dentro del canal.

**Cambiar de tema.** El sol (o la luna) de arriba cambia entre el tema oscuro y el claro en el momento.

## 6. Mensajes directos

<table>
  <tr>
    <td><img src="img/31-mensaje-directo.jpg" width="260" alt="Conversación privada"></td>
    <td><img src="img/32-nuevo-mensaje-directo.jpg" width="260" alt="Elegir con quién empezar una conversación"></td>
  </tr>
</table>

Los mensajes directos son conversaciones de a dos, fuera de cualquier servidor. Las ves tocando la casita de la barra de la izquierda.

**Empezar una conversación.** Tocá el lápiz de arriba a la derecha y elegí a la persona; podés buscarla por nombre. También podés tocar **Enviar mensaje** en el perfil de alguien.

### Llamadas privadas

<table>
  <tr>
    <td><img src="img/67-llamada-entrante.jpg" width="260" alt="Llamada entrante con los botones Rechazar y Aceptar"></td>
    <td><img src="img/68-llamada-privada.jpg" width="260" alt="Llamada privada en curso"></td>
  </tr>
</table>

**Para llamar a alguien:**

1. Abrí la conversación con esa persona.
2. Tocá el teléfono de arriba a la derecha.
3. La app espera a que la otra persona atienda. Si no atiende o rechaza, la llamada se corta sola.

**Cuando te llaman**, aparece una pantalla con la foto y el nombre de quien llama, aunque estés en otra parte de la app:

- **Aceptar** atiende la llamada. La primera vez, el celular te pide permiso para usar el micrófono.
- **Rechazar** corta sin atender.

**Durante la llamada** tenés los mismos botones que en un canal de voz: **Silenciar** el micrófono, **Activar** la cámara y **Finalizar**. Con la flecha de arriba a la derecha minimizás la llamada y seguís usando la app; para volver, tocá el cartel de la llamada.

Si alguien te molesta, podés [bloquearlo](#bloquear-y-desbloquear) desde su perfil.

## 7. Canales de voz

<table>
  <tr>
    <td><img src="img/27-canales-voz.jpg" width="260" alt="Canales de voz en la lista"></td>
    <td><img src="img/28-canal-voz.jpg" width="260" alt="Canal de voz antes de entrar"></td>
    <td><img src="img/29-llamada-voz.jpg" width="260" alt="Llamada en un canal de voz"></td>
  </tr>
</table>

Los canales con el ícono del parlante son de voz: sirven para hablar en vivo, prender la cámara o mostrar tu pantalla.

### Entrar a un canal de voz

1. En la lista de canales del servidor, tocá un canal con el ícono del parlante. Vas a ver quién está adentro, o el aviso de que todavía no hay nadie.
2. Tocá **Unirse al canal**.
3. La primera vez, el celular te pide permiso para usar el micrófono. Aceptalo: sin ese permiso no te escuchan.
4. Cuando arriba dice **conectado**, ya estás en la llamada. Cada persona aparece en un recuadro con su foto, que se ilumina cuando habla.

### Durante la llamada

Los botones de abajo sirven para:

- **Silenciar**: apaga tu micrófono, pero seguís escuchando a los demás. Tocalo de nuevo para volver a hablar.
- **Activar**: prende tu cámara. Tu video reemplaza tu foto en el recuadro.
- **Personas**: abre la lista de quienes están en el canal.
- **Salir**: corta y te saca del canal.

También podés silenciar el micrófono o dejar de escuchar el audio (el botón de los auriculares) desde la barra de abajo de la pantalla principal, sin entrar al canal.

Podés salir de la pantalla del canal con la flecha de arriba y seguir en la llamada mientras chateás en otro lado.

### Compartir pantalla

Esta opción está solo en el APK de Android, no en Expo Go.

<table>
  <tr>
    <td><img src="img/78-compartir-pantalla.jpg" width="260" alt="Canal de voz con el botón Pantalla en la barra de abajo"></td>
    <td><img src="img/79-compartiendo-pantalla.jpg" width="260" alt="Pantalla compartida, en su propio recuadro"></td>
  </tr>
</table>

1. Entrá a un canal de voz.
2. En la barra de abajo, tocá **Pantalla**.
3. Android te pregunta si querés compartir toda la pantalla o una sola app. Elegí y confirmá.
4. El botón pasa a decir **Compartiendo** y tu pantalla aparece como un recuadro aparte, con la etiqueta **Compartiendo**, que ven todos los del canal. Para dejar de compartir, tocá el botón otra vez.

Los demás la ven como un recuadro más del canal, al lado de la tarjeta de cada participante. En la lista de canales queda a la vista quién está compartiendo, cuánto hace que dura la llamada y el botón para desconectarte:

<table width="75%">
  <tr>
    <td><img src="img/80-pantalla-compartida-web.jpg" width="100%" alt="Pantalla compartida vista desde la web, con la duración de la llamada y el botón para desconectarse en la lista de canales"></td>
  </tr>
</table>

## 8. Miembros y perfiles

<table>
  <tr>
    <td><img src="img/12-miembros.jpg" width="260" alt="Lista de miembros del servidor"></td>
    <td><img src="img/20-perfil-publico.jpg" width="260" alt="Perfil de un miembro"></td>
  </tr>
</table>

El ícono de las dos personas, arriba a la derecha en un canal, abre la lista de miembros. Arriba aparece el dueño del servidor y después el resto. El puntito de la foto indica el estado de cada uno: verde si está en línea, amarillo si está ausente, rojo si no quiere que lo molesten y gris si está desconectado.

Tocá a alguien para ver su perfil: su descripción, los servidores que tienen en común y sus roles en este servidor. Desde ahí podés mandarle un mensaje directo. En el menú **⋮** están las opciones para reportarlo o bloquearlo.

### Bloquear y desbloquear

<table>
  <tr>
    <td><img src="img/94-bloquear-usuario.jpg" width="260" alt="Confirmación antes de bloquear a alguien"></td>
    <td><img src="img/95-dm-bloqueado.jpg" width="260" alt="La conversación con una persona bloqueada"></td>
    <td><img src="img/96-desbloquear-usuario.jpg" width="260" alt="Confirmación para desbloquear a alguien"></td>
  </tr>
</table>

Si alguien te molesta, abrí su perfil, tocá **⋮** y elegí **Bloquear**. El bloqueo corta para los dos lados: ninguno de los dos puede mandarle mensajes directos al otro ni empezar una llamada privada. Lo que ya se habían escrito se conserva para ambos.

En la conversación con esa persona vas a ver la palabra **bloqueado** al lado de su nombre y, si intentás escribirle, el aviso de que no podés.

Para desbloquearla, volvé a su perfil y tocá **Desbloquear** en el mismo menú. Desde ese momento vuelven a poder escribirse y llamarse.

## 9. Tu perfil

<table>
  <tr>
    <td><img src="img/33-mi-perfil.jpg" width="260" alt="Tu propio perfil"></td>
    <td><img src="img/34-estado-actividad.jpg" width="260" alt="Elegir estado de actividad"></td>
  </tr>
</table>

Tocá tu foto en la barra de abajo para ver tu perfil. Con los lápices cambiás tu nombre, tu foto, la descripción ("Sobre mí") y el estado personalizado, que es esa frase corta con un emoji que ven los demás debajo de tu nombre ("Rindiendo finales", "De viaje").

En **Estado de actividad** elegís cómo te ven los demás:

- **En línea**: estás disponible.
- **Ausente**: te fuiste un rato. La app lo pone sola si no la usás por un tiempo.
- **No molestar**: no te llegan avisos.
- **Invisible**: usás la app normal, pero los demás te ven desconectado.

## 10. Notificaciones

<table>
  <tr>
    <td><img src="img/35-notificaciones.jpg" width="260" alt="Centro de notificaciones"></td>
    <td><img src="img/26-notificaciones-canal.jpg" width="260" alt="Notificaciones de un canal"></td>
  </tr>
</table>

**La campanita** de la barra de abajo junta todo lo que te perdiste: mensajes directos, menciones y avisos. Las pestañas filtran entre **No leídos**, **Todas**, **Menciones** y **Directos**. Con el botón de arriba marcás todo como leído.

**Ajustar qué te avisa.** Cada servidor y cada canal tiene su propia configuración: desde el menú del servidor (**Notificaciones**) o desde los tres puntos de un canal. Podés elegir que te avise **Todos los mensajes**, **Solo menciones** o **Nada**, o silenciarlo del todo. Si un canal no tiene una configuración propia, usa la del servidor; eso es lo que significa la etiqueta "Heredado del servidor".

### Notificaciones push

<table>
  <tr>
    <td><img src="img/111-notificacion-push.gif" width="260" alt="Aviso de una mención que llega al celular con la app cerrada"></td>
    <td><img src="img/112-notificaciones-celular.jpg" width="260" alt="Un mensaje directo y una mención de Discordia en el panel de notificaciones del celular"></td>
  </tr>
</table>

**Te llegan aunque no tengas la app abierta.** En el APK, los mensajes directos y las menciones aparecen como aviso en el celular. El aviso te dice quién escribió y dónde: en un directo, el nombre de la persona y el mensaje; en un canal, el nombre de quien escribió con el canal, y abajo el servidor y el mensaje, con la mención mostrada por el nombre del rol. Tocá el aviso y la app se abre en esa conversación.

**Mientras no las abras** se van juntando en el panel de notificaciones del celular y el ícono de Discordia queda con el número de pendientes. Cuando entrás a la conversación, el aviso se borra solo.

**Qué te avisa.** Valen las mismas preferencias de más arriba: si silenciaste un servidor o un canal, tampoco te llega el aviso al celular. Para prenderlas o apagarlas del todo, entrá a **Configuración → Notificaciones**.

## 11. Administrar un servidor

Esta parte es para el dueño del servidor y para quienes tengan un rol con los permisos necesarios. Si no ves alguna de estas opciones, es porque tu rol no las tiene.

### Canales y categorías

<table>
  <tr>
    <td><img src="img/24-crear-canal.jpg" width="260" alt="Crear un canal"></td>
    <td><img src="img/25-opciones-canal.jpg" width="260" alt="Opciones de un canal"></td>
  </tr>
</table>

El **+** al lado del nombre de una categoría crea un canal adentro de ella. Elegís si es de texto o de voz, le ponés nombre y listo. Las categorías nuevas se crean desde el menú del servidor.

Los tres puntos al lado de cada canal permiten cambiarle el nombre o el tema, ajustar sus [permisos para cada rol](#permisos-de-un-canal) o eliminarlo. Para cambiar el orden, mantené apretado un canal y arrastralo.

### Permisos de un canal

Un canal puede tener reglas propias, distintas de las del servidor: por ejemplo uno de anuncios donde solo escriben los ayudantes.

<img src="img/93-permisos-canal.jpg" width="260" alt="Permisos de un canal, rol por rol">

1. Tocá los tres puntos del canal y entrá a sus permisos.
2. Vas a ver los roles. **@everyone** arranca sin excepciones, es decir que hereda lo del servidor; los demás muestran cuántos permisos tienen permitidos o denegados acá.
3. Tocá un rol para prender o apagar cada permiso, o **Agregar rol** para sumar uno que todavía no tenga excepciones.
4. Tocá **Guardar cambios**.

Lo que cambies vale solo para ese canal. El dueño y los administradores tienen todos los permisos en todos los canales, sin importar estas excepciones.

### Configuración del servidor

<table>
  <tr>
    <td><img src="img/18-config-servidor.jpg" width="260" alt="Configuración del servidor"></td>
    <td><img src="img/19-config-servidor-moderacion.jpg" width="260" alt="Opciones de moderación del servidor"></td>
  </tr>
</table>

Desde el menú del servidor, en **Configuración del servidor**, están:

- **Perfil del servidor**: nombre, ícono y banner.
- **Boosts del servidor**: el nivel actual y lo que se desbloquea con cada nivel.
- **Emojis personalizados**: subí los emojis propios de tu comunidad.
- **Roles** y **Baneos**: ver más abajo.
- **Palabras prohibidas**: una lista de palabras que no se pueden mandar en el servidor.
- **Reportes**: los mensajes y usuarios que reportaron los miembros, para revisarlos y cerrarlos.
- **Registro de auditoría**: quién hizo cada acción de moderación y cuándo.
- **Eliminar servidor**: lo borra para todos. Te pide escribir el nombre del servidor para confirmar, porque no se puede deshacer.

**Boosts del servidor** y **Emojis personalizados** las ve cualquier miembro: los boosts, para mirar el nivel y boostear, y los emojis, para ver los que tiene la comunidad. El resto aparece solo si tu rol tiene el permiso que hace falta, y el dueño del servidor las ve todas.

### Perfil del servidor

Para cambiar el perfil necesitás el permiso **Gestionar el servidor**.

<table>
  <tr>
    <td><img src="img/69-perfil-servidor.jpg" width="260" alt="Perfil del servidor"></td>
    <td><img src="img/70-perfil-servidor-abajo.jpg" width="260" alt="Opciones que se desbloquean con boosts"></td>
  </tr>
</table>

1. Entrá a **Configuración del servidor → Perfil del servidor**.
2. Arriba ves el nivel del servidor y cuántos boosts le faltan para el siguiente.
3. Cambiá el **nombre** si querés (hasta 100 caracteres).
4. Tocá el ícono para elegir una foto nueva. Puede ser PNG, JPEG, WEBP o GIF de hasta 5 MB.
5. Más abajo están las opciones que dependen del nivel: el **ícono animado** (nivel 1), el **banner** y los **fondos predefinidos** (nivel 2) y la **URL de invitación personalizada** (nivel 3). Las que tienen un candado todavía no están disponibles, y la etiqueta te dice cuántos boosts faltan.
6. Tocá **Guardar cambios**.

### Emojis personalizados

Para subir o borrar emojis necesitás el permiso **Gestionar el servidor**. Cualquier miembro puede usarlos en mensajes y reacciones; los animados (GIF) solo los usa quien tiene Premium.

<table>
  <tr>
    <td><img src="img/71-subir-emoji.jpg" width="260" alt="Subir un emoji"></td>
    <td><img src="img/72-emojis-servidor.jpg" width="260" alt="Emojis del servidor"></td>
  </tr>
</table>

1. Entrá a **Configuración del servidor → Emojis personalizados**. Arriba ves cuántos lugares usaste; el nivel de boosts del servidor suma más.
2. Tocá **Subir emoji**.
3. Tocá **Elegir imagen** y elegí una foto del celular (PNG, WEBP o GIF de hasta 5 MB).
4. Escribí el **nombre** con el que se va a usar, por ejemplo `fiuba`. Puede tener entre 2 y 32 letras, números o guiones bajos. Abajo ves cómo va a quedar en el chat.
5. Tocá **Subir emoji**. Aparece en la lista **Emojis del servidor**.

Para borrar uno, tocá el tacho al lado y confirmá con **Eliminar emoji**. Se libera el lugar, pero en los mensajes donde ya se usó se sigue viendo.

### Palabras prohibidas

Para editar la lista necesitás el permiso **Gestionar mensajes**.

<table>
  <tr>
    <td><img src="img/74-palabras-prohibidas.jpg" width="260" alt="Lista de palabras prohibidas"></td>
    <td><img src="img/75-mensaje-bloqueado.jpg" width="260" alt="Mensaje bloqueado por una palabra prohibida"></td>
  </tr>
</table>

1. Entrá a **Configuración del servidor → Palabras prohibidas**.
2. Escribí una palabra o una frase y tocá **+**. Podés cargar hasta 100.
3. Para sacar una, tocá la cruz que tiene al lado.
4. Tocá **Guardar cambios**. Abajo aparece **Lista guardada**.

Desde ese momento, si alguien intenta mandar un mensaje que contiene alguna de esas palabras, el mensaje no se envía y queda marcado en rojo con el aviso "Tu mensaje contiene una palabra prohibida en este servidor" y la palabra que lo frenó. La regla vale para todos, también para el dueño. Con **Eliminar** se descarta y se puede escribir de nuevo sin esa palabra. Los mensajes que ya se habían mandado antes no cambian.

### Revisar los reportes

Cuando quedan reportes sin resolver, el ícono del servidor muestra una banderita y **Reportes** aparece con la cantidad.

<table>
  <tr>
    <td><img src="img/86-insignia-reportes.jpg" width="260" alt="Banderita en el ícono del servidor cuando hay reportes sin resolver"></td>
    <td><img src="img/87-config-servidor-reportes.jpg" width="260" alt="Reportes, con la cantidad pendiente, en la configuración del servidor"></td>
  </tr>
</table>

1. Entrá a **Configuración del servidor → Reportes**. En **Pendientes** están los que falta resolver; en **Cerrados**, los que ya se resolvieron o se descartaron.
2. Cada tarjeta dice el motivo, quién reportó y cuándo, y muestra el mensaje o el usuario en cuestión. **Ir al mensaje** te lleva al canal donde está.
3. Con **Sancionar** elegís qué hacer con quien lo escribió: eliminar el mensaje, silenciar, expulsar o banear.
4. **Resolver** cierra el reporte y **Descartar** lo cierra sin tomar medidas. En los dos casos pasa a **Cerrados**.

<table>
  <tr>
    <td><img src="img/88-reportes-pendientes.jpg" width="260" alt="Un reporte pendiente, con Sancionar, Descartar y Resolver"></td>
    <td><img src="img/89-sancionar.jpg" width="260" alt="Opciones de sanción sobre un reporte"></td>
    <td><img src="img/90-banear-desde-reporte.jpg" width="260" alt="Banear al autor del mensaje reportado, con el motivo"></td>
  </tr>
</table>

### Roles y permisos

<table>
  <tr>
    <td><img src="img/21-roles.jpg" width="260" alt="Lista de roles"></td>
    <td><img src="img/22-editar-rol.jpg" width="260" alt="Editar un rol"></td>
    <td><img src="img/23-permisos-rol.jpg" width="260" alt="Permisos de un rol"></td>
  </tr>
</table>

Los roles agrupan permisos. En un servidor de la facultad, por ejemplo, podés tener "Ayudante", "Delegada" y "Moderador", cada uno con lo que necesita hacer.

En **Roles** ves la lista con la cantidad de miembros de cada rol. El orden importa: un rol más arriba tiene más jerarquía que los de abajo; para cambiarlo, arrastrá el rol. **@everyone** es el rol que tienen todos y define lo que puede hacer cualquier miembro.

Al tocar un rol podés cambiarle el nombre y el color (el nombre de quienes lo tienen se ve de ese color en el chat), marcarlo como **Rol por defecto** para que se asigne solo a cada miembro nuevo, y prender o apagar cada permiso. No te olvides de tocar **Guardar cambios**. En la pestaña **Miembros** ves quiénes lo tienen.

<img src="img/15-asignar-rol.jpg" width="260" alt="Asignar un rol a un miembro">

Para darle un rol a alguien, abrí su perfil desde la lista de miembros, tocá **Añadir rol** y elegilo. Para sacárselo, tocá la cruz al lado del rol.

### Moderar miembros

<table>
  <tr>
    <td><img src="img/13-moderacion-acciones.jpg" width="260" alt="Acciones de moderación sobre un miembro"></td>
    <td><img src="img/14-silenciar.jpg" width="260" alt="Silenciar a un miembro"></td>
  </tr>
</table>

En el perfil de un miembro, el menú **⋮** muestra las acciones de moderación que tu rol tiene habilitadas:

- **Silenciar**: la persona sigue en el servidor y puede leer, pero no puede escribir ni hablar en los canales de voz durante el tiempo que elijas (desde 1 minuto hasta 1 semana).
- **Expulsar**: la saca del servidor. Puede volver a entrar si consigue otra invitación.
- **Banear**: la saca y no la deja volver. Los baneos se revisan y se levantan desde **Configuración del servidor → Baneos**.

En los tres casos podés escribir un motivo. Todo queda en el registro de auditoría.

### Baneos

<img src="img/91-baneos.jpg" width="260" alt="Lista de usuarios baneados, con la opción de revocar">

En **Configuración del servidor → Baneos** está la lista de quienes no pueden entrar, con el motivo que se anotó. Con **Banear miembro** sumás a alguien sin pasar por su perfil, y el buscador te sirve cuando la lista es larga.

**Revocar** levanta el baneo: la persona puede volver con una invitación válida, pero no recupera la membresía ni los roles que tenía.

### Registro de auditoría

<img src="img/92-registro-auditoria.jpg" width="260" alt="Registro de auditoría con un baneo">

En **Configuración del servidor → Registro de auditoría** queda cada acción de moderación del servidor: quién la hizo, sobre quién y cuándo. Sirve para saber qué pasó sin depender de la memoria de nadie.

### Transferir la propiedad

Pasarle el servidor a otra persona es algo que solo puede hacer el dueño, desde el menú del servidor.

<table>
  <tr>
    <td><img src="img/97-transferir-elegir-miembro.jpg" width="260" alt="Elegir al nuevo propietario entre los miembros"></td>
    <td><img src="img/98-transferir-confirmar.jpg" width="260" alt="Confirmación con el miembro elegido y el aviso de que la propiedad no cambia todavía"></td>
    <td><img src="img/99-transferencia-pendiente.jpg" width="260" alt="Transferencia pendiente, con la opción de cancelarla"></td>
  </tr>
</table>

1. Tocá el nombre del servidor, arriba de todo, y elegí **Transferir propiedad**.
2. Elegí a quién se la querés dar. Si hay muchos miembros, buscalo por nombre. Tocá **Continuar**.
3. La app te recuerda que la propiedad no cambia hasta que la otra persona acepte. Tocá **Enviar solicitud**.
4. Mientras siga pendiente, si volvés a entrar vas a ver a quién se la ofreciste y podés deshacerlo con **Cancelar transferencia**.

<img src="img/100-transferencia-notificacion.jpg" width="260" alt="Aviso de transferencia de propiedad, con Rechazar y Aceptar">

A la otra persona le llega un aviso al centro de notificaciones, con **Aceptar** y **Rechazar**. Hasta que no acepte, el servidor sigue siendo tuyo. Cuando acepta, pasa a ser el dueño y vos quedás como un miembro más, así que conviene estar seguro antes de ofrecerlo.

## 12. Configuración de tu cuenta

<table>
  <tr>
    <td><img src="img/36-configuracion.jpg" width="260" alt="Configuración: Mi cuenta y el principio de Facturación"></td>
    <td><img src="img/49-configuracion-abajo.jpg" width="260" alt="Configuración: el resto de Facturación, Plataforma y cerrar sesión"></td>
  </tr>
</table>

El engranaje de la barra de abajo abre la configuración de tu cuenta. Las opciones vienen en tres grupos:

- **Mi cuenta**: **Apariencia**, el tema de la app; **Notificaciones**, los avisos push; y **Seguridad**, las formas de proteger tu cuenta.
- **Facturación**: **Premium**, **Suscripciones**, **Puntos**, **Boosts de servidor** e **Historial**. Todo eso está en [Premium, puntos y boosts](#13-premium-puntos-y-boosts).
- **Plataforma**: **Estado de la plataforma**, para ver si algún servicio de Discordia está con problemas.

Abajo de todo está **Cerrar sesión**.

### Seguridad

<img src="img/37-seguridad.jpg" width="260" alt="Opciones de seguridad">

En **Configuración → Seguridad** están las tres formas de proteger tu cuenta.

#### Verificación en dos pasos

Con esto, además de la contraseña, para entrar hace falta un código que genera una app en tu celular. Aunque alguien sepa tu contraseña, sin ese código no puede entrar.

<img src="img/47-dos-pasos-qr.jpg" width="260" alt="Código QR para conectar la app autenticadora">

1. Instalá una app autenticadora en tu celular, como Google Authenticator o Authy.
2. En Discordia, entrá a **Configuración → Seguridad → Verificación en dos pasos** y empezá la activación.
3. La app te muestra un código QR. Escanealo con la app autenticadora. Si no podés, tocá **¿No podés escanear?** y copiá la clave a mano.
4. La app autenticadora empieza a mostrar un código de seis números que cambia cada 30 segundos. Escribilo en **Código de tu app** y tocá **Activar**.
5. Discordia te muestra tus **códigos de recuperación**. Guardalos en un lugar seguro, fuera del celular: si lo perdés, son la única forma de entrar.

Desde la misma pantalla podés generar códigos de recuperación nuevos o desactivar la verificación en dos pasos.

#### Cambiar la contraseña

1. Entrá a **Configuración → Seguridad → Cambiar contraseña**.
2. Escribí tu contraseña actual y la nueva dos veces.
3. Guardá los cambios.

Si entraste siempre con Google y nunca tuviste contraseña, desde ahí mismo podés crear una.

#### PIN de acceso rápido

<table>
  <tr>
    <td><img src="img/38-pin.jpg" width="260" alt="Elegir el PIN"></td>
    <td><img src="img/48-pin-listo.jpg" width="260" alt="PIN creado"></td>
  </tr>
</table>

1. Entrá a **Configuración → Seguridad → PIN de acceso rápido**.
2. Elegí un PIN de 6 a 8 números y escribilo dos veces.
3. Tocá **Activar**. Vas a ver el aviso **PIN actualizado**; tocá **Listo**.

Desde ese momento, cuando cierres sesión en este celular, vas a poder [entrar con el PIN](#entrar-con-pin). Para cambiarlo, repetí los pasos con un PIN nuevo.

### Apariencia

<table>
  <tr>
    <td><img src="img/40-apariencia.jpg" width="260" alt="Elegir el tema de la app"></td>
    <td><img src="img/41-modo-claro.jpg" width="260" alt="La app en modo claro"></td>
  </tr>
</table>

Elegís entre el **modo oscuro** y el **modo claro**. El cambio se aplica en toda la app al instante.

### Estado de la plataforma

<table>
  <tr>
    <td><img src="img/106-estado-plataforma-normal.jpg" width="260" alt="Estado de la plataforma sin incidentes"></td>
    <td><img src="img/105-estado-plataforma.jpg" width="260" alt="Estado de la plataforma con un mantenimiento en curso y un incidente activo"></td>
  </tr>
</table>

En **Configuración → Estado de la plataforma** ves cómo anda Discordia en este momento. Cuando está todo bien, el resumen de arriba lo dice y no hay nada más. Cuando hay algo, ese resumen cambia, por ejemplo a un mantenimiento en curso, y abajo aparecen los **incidentes activos**: qué está pasando, a qué parte de la app afecta y desde cuándo.

<img src="img/110-barra-incidente.jpg" width="260" alt="Barra de aviso de un incidente, arriba de todo">

Mientras haya un incidente abierto, la app te avisa con una barra arriba de todo, la veas en la pantalla que la veas. Con **Ver estado** llegás a esta pantalla, y con la cruz la ocultás hasta que abras la app de nuevo.

## 13. Premium, puntos y boosts

Hay dos cosas que se pagan, y conviene no confundirlas:

- **Premium** es una suscripción mensual para tu cuenta. Los beneficios son tuyos y te siguen a cualquier servidor.
- **Los puntos** se compran por paquete y se usan para **boostear** servidores. Los beneficios de un boost son para todos los miembros de ese servidor.

Los pagos se hacen en Mercado Pago. Discordia no guarda los datos de tu tarjeta.

### Suscribirte a Premium

<table>
  <tr>
    <td><img src="img/39-premium.jpg" width="260" alt="Plan Premium antes de suscribirse"></td>
    <td><img src="img/76-suscribirse-checkout.jpg" width="260" alt="Confirmación antes de ir a Mercado Pago"></td>
    <td><img src="img/57-premium-activo.jpg" width="260" alt="Plan Premium activo"></td>
  </tr>
</table>

1. Entrá a **Configuración → Premium**.
2. Tocá **Suscribirse**. La app te muestra qué estás por contratar: Discordia Premium a $ 4.999 por mes, que se renueva solo y podés cancelar cuando quieras.
3. Revisá el **Email del pagador**. Viene con el correo de tu cuenta; cambialo si vas a pagar con otra cuenta de Mercado Pago.
4. Tocá **Continuar a Mercado Pago** y completá el pago ahí.
5. Cuando terminás, Mercado Pago vuelve solo a la app. La app verifica el pago y, cuando se aprueba, el plan pasa a decir **Activo hasta** con la fecha del próximo vencimiento.

### Qué te da Premium

<img src="img/58-premium-beneficios.jpg" width="260" alt="Beneficios de Premium">

- **Adjuntos de hasta 50 MB** por archivo, en canales y en mensajes directos (sin Premium, el límite es 10 MB).
- **Emojis animados**: podés usar emojis GIF en tus mensajes y reacciones.
- **Emojis de todos tus servidores**: en el selector de emojis, la pestaña **Del servidor** te muestra los emojis propios de todos los servidores de los que sos miembro, no solo los del servidor donde estás escribiendo.
- **Insignia Premium**: aparece al lado de tu nombre en tu perfil, para vos y para los demás.

<table>
  <tr>
    <td><img src="img/108-emojis-de-todos-los-servidores.jpg" width="260" alt="La pestaña Del servidor del selector de emojis, con los emojis de varios servidores"></td>
    <td><img src="img/109-reaccion-premium.jpg" width="260" alt="Aviso de que sumarse a una reacción con un emoji animado es de Premium"></td>
  </tr>
</table>

Así se ve la pestaña **Del servidor** del selector de emojis: los de la comunidad donde estás escribiendo y también los de los otros servidores de los que sos miembro, agrupados por servidor. Los que necesitan Premium, como los animados y los de otras comunidades, llevan una insignia chiquita, y abajo queda el acceso para suscribirte.

Con las reacciones pasa lo mismo. Si tocás una que alguien hizo con un emoji animado y no tenés Premium, la app te explica por qué no podés sumarte. Verla, la ves igual que todos.

<img src="img/56-perfil-premium.jpg" width="260" alt="Perfil con la insignia Premium">

### Ver o cancelar la suscripción

<table>
  <tr>
    <td><img src="img/59-suscripciones.jpg" width="260" alt="Suscripción activa, con la fecha de la próxima renovación"></td>
    <td><img src="img/77-suscripcion-cancelada.jpg" width="260" alt="Suscripción cancelada: activa sin renovación"></td>
  </tr>
</table>

En **Configuración → Suscripciones** ves si Premium está activo y cuándo se renueva. Se renueva solo cada mes.

Para cancelar, tocá **Cancelar renovación**. No perdés nada en el momento: la tarjeta pasa a decir **Activo sin renovación** y te avisa hasta qué día conservás los beneficios. Después de esa fecha no se vuelve a cobrar.

### Comprar puntos

<img src="img/60-puntos.jpg" width="260" alt="Saldo de puntos y paquetes">

1. Entrá a **Configuración → Puntos**. Arriba ves tu **saldo actual**.
2. Elegí uno de los paquetes, por ejemplo 100 puntos por $ 1.000 o 550 por $ 5.000.
3. Completá el pago en Mercado Pago. Al terminar volvés solo a la app y, cuando el pago se aprueba, los puntos se suman a tu saldo.

En **Configuración → Historial** quedan todos tus pagos y tus movimientos de puntos, en dos listas. Cada movimiento de boost dice a qué servidor fue, y con **Buscar por servidor** te quedás con los de uno solo; para volver a verlos todos, elegí **Todos los servidores**.

### Boostear un servidor

Cada boost cuesta 100 puntos, no vence y suma una unidad al servidor. Cuando el servidor junta suficientes boosts, sube de nivel y todos sus miembros reciben los beneficios:

<img src="img/61-boosts-niveles.jpg" width="260" alt="Niveles de boosts">

| Nivel | Boosts | Qué desbloquea |
|---|---|---|
| 1 | 5 | más emojis personalizados e ícono animado |
| 2 | 15 | banner del servidor y adjuntos de hasta 25 MB para todos |
| 3 | 30 | link de invitación propio, que no vence, e insignia de Servidor Boosteado |

<img src="img/113-icono-animado-vertical.gif" width="260" alt="Servidor en el nivel máximo: banner, insignia de Servidor Boosteado e ícono animado con su anillo dorado">

Un servidor que llegó al nivel máximo se nota apenas entrás: tiene su banner arriba, la insignia de **Servidor Boosteado** al lado del nombre y el ícono con un anillo dorado en la barra de la izquierda. Si el dueño le puso un GIF de ícono, desde el nivel 1 se mueve, y lo ven todos los miembros.

<table>
  <tr>
    <td><img src="img/62-boostear-servidor.jpg" width="260" alt="Pantalla para boostear un servidor"></td>
    <td><img src="img/63-confirmar-boost.jpg" width="260" alt="Confirmar el boost"></td>
  </tr>
  <tr>
    <td><img src="img/64-boost-aplicado.jpg" width="260" alt="Boost aplicado"></td>
    <td><img src="img/65-nivel-1.jpg" width="260" alt="El servidor sube al nivel 1"></td>
  </tr>
</table>

1. Entrá al servidor, tocá su nombre arriba de todo y elegí **Boosts**.
2. Vas a ver el nivel actual y cuántos boosts faltan para el siguiente.
3. Tocá **Boostear por 100 puntos**.
4. La app te muestra cuánto te queda de saldo después del boost. Si con ese boost el servidor sube de nivel, también te avisa. Tocá **Confirmar boost**.
5. Aparece **Boost aplicado** con el total de boosts del servidor. Tocá **Listo**.

<img src="img/66-servidor-nivel-1.jpg" width="260" alt="Servidor en nivel 1">

Si no te alcanzan los puntos, desde la misma pantalla podés ir a comprar más. En la pestaña **Beneficios** ves todo lo que desbloquea cada nivel.

### Tus boosts

<table>
  <tr>
    <td><img src="img/101-boosts-mis-servidores.jpg" width="260" alt="Los servidores que boosteaste, con su nivel y tus boosts en cada uno"></td>
    <td><img src="img/102-retirar-boost.jpg" width="260" alt="Confirmación para retirar un boost, avisando que el servidor baja de nivel"></td>
  </tr>
</table>

En **Configuración → Boosts de servidor** tenés arriba cómo funcionan los niveles y abajo **Servidores que boosteaste**: cada uno con su nivel, cuántos boosts tiene en total y cuántos pusiste vos. Un servidor queda en esa lista mientras tengas algún boost ahí, activo o retirado, y están ordenados por el último que pusiste.

**Gestionar** te lleva a los boosts de ese servidor. Ahí ves tu saldo, podés poner otro y tenés la lista de los tuyos con la fecha de cada uno.

**Retirar un boost.** Al lado de un boost activo está **Retirar**. Los 100 puntos no se devuelven, y si con eso el servidor baja de nivel, el aviso te dice en rojo qué pierden todos los miembros. El boost retirado queda en la lista, marcado como tal.

## 14. Problemas comunes

**No me llega el mail de confirmación.** Revisá spam y promociones, y fijate que el correo esté bien escrito. Si el enlace te llegó pero ya venció, al abrirlo la app te ofrece **Reenviar confirmación**.

**La app dice que no tengo permisos para algo.** Las acciones de administración dependen de tu rol en ese servidor. Pedile al dueño o a un administrador que te dé el permiso.

**No puedo entrar a un canal de voz.** Fijate que la app tenga permiso para usar el micrófono, en los ajustes del celular. Si dice que la voz no está disponible, esperá unos minutos y probá de nuevo.

**No me llegan notificaciones push.** Solo funcionan en el APK, no en Expo Go. Revisá que estén prendidas en **Configuración → Notificaciones**, que el celular no tenga bloqueadas las notificaciones de la app y que no estés en **No molestar**.

<img src="img/107-sin-conexion.jpg" width="260" alt="Aviso de sin conexión, con el botón Reintentar">

**Aparece el cartel "Sin conexión" en un canal.** La app perdió la conexión con el servidor y no logró recuperarla sola. Tocá **Reintentar** para volver a conectarte, sin cerrar la app.

<!-- fin-captura -->

**Me sacaron de un servidor.** Si te expulsaron, podés volver con una invitación nueva. Si te banearon, no vas a poder entrar hasta que un moderador levante el baneo.
