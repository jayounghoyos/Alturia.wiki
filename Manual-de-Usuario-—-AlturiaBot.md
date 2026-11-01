# Manual de Usuario — AlturiaBot

AlturiaBot es el asistente de chat de tu sitio web. Este manual tiene dos partes:

| Parte | Para quién | Qué encuentras |
| --- | --- | --- |
| [1. Usar el chat](#parte-1-usar-el-chat) | Personas que visitan tu sitio | Cómo consultar un certificado, agendar un curso, hacer preguntas y hablar con una persona |
| [2. Administrar tu asistente](#parte-2-administrar-tu-asistente) | Tu equipo | Cómo atender los casos, enseñarle al asistente y cambiar su apariencia |

Las imágenes usan datos de demostración. Las funciones de certificados, QR y cursos solo
aparecen si tu cuenta las tiene activas.

---

# Parte 1: Usar el chat

## 1.1 Abrir el chat

En cualquier página del sitio aparece un botón redondo en una esquina. Al hacer clic se abre el
chat con un saludo y el menú principal.

![Sitio con el botón del chat](capturas-manual/01-sitio-con-boton.png)

![Chat abierto con el menú principal](capturas-manual/02-chat-abierto.png)

Puedes elegir una opción del menú o escribir tu pregunta en el cuadro de abajo. Para cerrar el
chat usa la X o la tecla Escape; la conversación se conserva si lo vuelves a abrir.

## 1.2 Consultar un certificado con la cédula

1. Elige **Consultar un certificado**.
2. Escribe el número de cédula del trabajador: solo números, sin puntos ni comas.
3. El chat muestra una tarjeta por cada vigencia del trabajador.

![Resultado de la consulta por cédula](capturas-manual/03-consulta-cedula.png)

Cada trabajador tiene **dos vigencias independientes**: la del curso y la del examen médico
ocupacional. Pueden vencer en fechas distintas.

| Lo que ves | Qué significa |
| --- | --- |
| VIGENTE (verde) | Está al día. La tarjeta dice hasta cuándo y cuántos días faltan. |
| VENCIDO (rojo) | Debe renovarse. Si es el curso, aparece el botón Agendar reentrenamiento. |
| "No encontré ningún certificado" | La cédula no está registrada. Revisa que el número esté bien escrito. |

Por seguridad, el chat solo muestra el estado y la fecha. Nunca muestra datos médicos ni
personales.

## 1.3 Consultar un certificado con el código QR

Elige **Leer código QR del certificado**. Tienes tres formas de leerlo:

| Forma | Cómo |
| --- | --- |
| Con la cámara | Permite el acceso a la cámara y apunta al código QR impreso en el certificado. |
| Pegando una captura | Copia una imagen del QR y presiona Ctrl + V (Cmd + V en Mac) con el chat abierto. |
| Subiendo una imagen | Presiona **Subir imagen** y elige un PNG o JPG del QR. |

![Lector de código QR](capturas-manual/04-lector-qr.png)

Si no puedes usar la cámara, presiona **Usar cédula** para consultar con el número de documento.

> La cámara solo funciona en sitios con dirección https. Si el sitio usa http, pega o sube la
> imagen del QR.

## 1.4 Agendar un curso

1. Elige **Agendar un curso** y luego el curso.

   ![Cursos disponibles](capturas-manual/05-agendar-cursos.png)

2. Elige una de las fechas disponibles. Cada opción dice el día, la hora y la sede.

   ![Fechas disponibles](capturas-manual/06-agendar-fechas.png)

3. Escribe, cuando el chat lo pida, tu cédula, tu nombre completo y tu teléfono.
4. Presiona **Acepto y confirmo la cita** para autorizar el uso de tus datos de contacto
   (Ley 1581 de 2012).
5. El chat muestra el **código de reserva** con el curso, la fecha, la hora y la sede. Guárdalo.

![Cita confirmada con su código](capturas-manual/07-cita-confirmada.png)

Si una fecha se llena mientras agendas, el chat te avisa y te pide elegir otra.

## 1.5 Preguntas frecuentes y preguntas libres

Elige **Preguntas frecuentes** para ver las preguntas más comunes como botones, o escribe tu
propia pregunta en cualquier momento. El asistente responde con la información que el equipo
le cargó.

![Respuesta a una pregunta frecuente](capturas-manual/08-preguntas-frecuentes.png)

El asistente no inventa precios ni fechas. Si no sabe algo, te lo dice y te ofrece hablar con
una persona.

## 1.6 Hablar con una persona

Elige **Hablar con un asesor**, o escribe palabras como "asesor" o "queja". El chat avisa al
equipo y desde ese momento te responde una persona en el mismo chat.

![Solicitud de asesor](capturas-manual/09-asesor-solicitado.png)

La respuesta del asesor aparece en un mensaje resaltado que dice **Asesor**. No necesitas
recargar la página.

![Respuesta del asesor en el chat](capturas-manual/10-respuesta-asesor.png)

## 1.7 En el celular

El chat funciona igual en el celular y se ajusta al ancho de la pantalla.

![Chat en un celular](capturas-manual/11-chat-celular.png)

## 1.8 Problemas comunes

| Problema | Solución |
| --- | --- |
| El botón del chat tarda en aparecer | El servicio puede estar despertando. Espera un minuto y recarga la página. |
| "Ahora mismo no puedo responder esa pregunta" | El asistente no está disponible por un momento. Intenta más tarde o pide un asesor. |
| La cámara no se abre | Revisa el permiso de cámara del navegador, o pega o sube la imagen del QR. |
| "Solo dígitos, sin puntos ni comas" | Escribe la cédula únicamente con números, de 8 a 10 dígitos. |

---

# Parte 2: Administrar tu asistente

El panel está en **https://alturia-dashboard.vercel.app/**. El equipo de AlturiaBot te entrega
el usuario y la contraseña de tu cuenta.

## 2.1 Entrar al panel

Escribe tu correo y tu contraseña y presiona **Entrar**.

![Inicio de sesión](capturas-manual/20-login.png)

Si el panel lleva un rato sin uso, la primera entrada puede tardar cerca de un minuto. A la
izquierda verás tu asistente y tres secciones: Escalamientos, Conocimiento y Apariencia. Si tu
sesión vence, el panel te pide entrar de nuevo.

## 2.2 Atender a quien pidió una persona (Escalamientos)

Aquí llegan las personas que pidieron un asesor en el chat. El número junto a
**Escalamientos** dice cuántas están esperando.

![Bandeja de escalamientos](capturas-manual/21-escalamientos.png)

1. A la izquierda está la lista, de la persona que más lleva esperando a la más reciente. Las
   que dicen **Sin responder** aún no tienen respuesta.
2. Al abrir un caso ves toda la conversación que la persona tuvo con el asistente, y a la
   derecha sus datos de contacto si los compartió.
3. Escribe tu respuesta abajo y presiona **Enviar** (o Enter; Shift + Enter hace un salto de
   línea). La persona la ve en el chat de tu sitio en pocos segundos.
4. Cuando termines, presiona **Marcar como resuelto**. El caso sale de la lista y el panel abre
   el siguiente. Si la persona vuelve a escribir, la atiende otra vez el asistente.

La bandeja y la conversación se actualizan solas; no necesitas recargar.

## 2.3 Enseñarle a tu asistente (Conocimiento)

El asistente responde con lo que subas aquí: horarios, sedes, precios, requisitos, políticas.

![Conocimiento](capturas-manual/22-conocimiento.png)

1. Presiona **Subir documento** y elige un archivo de texto (.md o .txt).
2. El medidor **Espacio que lee el asistente** muestra cuánto de su espacio usan tus documentos.
   Si te pasas del límite, el final del último documento no le llega; resume o elimina algo.
3. A la derecha ves **exactamente el texto que lee el asistente**, en el orden en que lo lee.
4. Para quitar un documento presiona **Eliminar** y confirma.

**Consejos para escribir los documentos:**

- Frases cortas y concretas: "La sede Bogotá abre de lunes a viernes de 7:00 a. m. a 4:00 p. m."
- Un tema por documento (horarios, requisitos, precios) para encontrarlos fácil después.
- Si un dato cambia, elimina el documento viejo y sube el nuevo.

## 2.4 Cambiar la apariencia y el comportamiento (Apariencia)

Aquí decides cómo se ve y cómo habla tu asistente. La **vista previa** de la derecha es el
chat real: cambia mientras editas y puedes probar el menú. Nada se publica hasta que presiones
**Guardar cambios**; **Descartar** deshace lo que no hayas guardado.

![Página Apariencia](capturas-manual/23-apariencia.png)

| Sección | Qué puedes cambiar |
| --- | --- |
| Identidad | El nombre del asistente y el saludo con el que abre la conversación. |
| Logo y color | Un ícono de la lista o tu propio logo (PNG, JPG o WebP), el color de tu marca y la esquina donde aparece el botón. |
| Conversación | Las preguntas rápidas (hasta 6), el mensaje cuando alguien pide una persona y las palabras que activan ese paso. |
| Personalidad | Las instrucciones de quién es el asistente y cómo debe responder. |
| Funciones | Activar o desactivar Preguntas frecuentes y Hablar con una persona. |
| Instalación | La línea para poner el chat en tu sitio y, si quieres, los sitios permitidos. |

Ejemplo: al cambiar el color, la vista previa se actualiza antes de guardar.

![Vista previa con otro color](capturas-manual/24-apariencia-vista-previa.png)

Debajo del color, el panel te dice si el texto se lee bien sobre él. Si dice que el contraste
es bajo, elige un tono más oscuro.

Los cambios guardados llegan al chat de tu sitio en menos de un minuto.

## 2.5 Instalar el chat en tu sitio

En **Apariencia → Instalación** está la línea de tu chat. Presiona **Copiar** y pégala en tu
sitio justo antes de la etiqueta de cierre del cuerpo de la página (body), en todas las páginas
donde quieras el chat. Funciona en cualquier sitio: HTML, WordPress, Angular, React u otros.

![Código de instalación](capturas-manual/25-instalacion.png)

**Sitios permitidos (opcional):** escribe las direcciones de tu sitio, una por línea (por
ejemplo https://misitio.com). Si lo dejas vacío, el chat funciona en cualquier sitio donde
pegues la línea.

## 2.6 Cerrar sesión

Presiona el ícono de salida junto a tu nombre, abajo a la izquierda.

## 2.7 Preguntas frecuentes del panel

| Pregunta | Respuesta |
| --- | --- |
| ¿Puedo tener varios asesores? | Sí. Pide al equipo de AlturiaBot una cuenta para cada uno. |
| ¿Otro cliente puede ver mis casos o mis documentos? | No. Cada cliente solo ve su propia información. |
| ¿Por qué no veo Certificados o Agendamiento en Funciones? | Son funciones que usan datos de tu empresa; las activa el equipo de AlturiaBot. |
| Guardé cambios y no los veo en mi sitio | Espera un minuto y recarga la página de tu sitio. |
| Olvidé mi contraseña | Escribe al equipo de AlturiaBot para restablecerla. |

**Soporte:** [lo llenaremos]
