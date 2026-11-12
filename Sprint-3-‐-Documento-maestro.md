# Sprint 3 — AlturiaBot · Producto final

> **AlturiaBot** es un asistente de chat que cualquier empresa puede poner en su sitio web con
> una sola línea. En el Sprint 3 el producto pasó de servir a un solo cliente (Asis Altura) a
> ser una plataforma: cada cliente tiene su propio asistente, con su marca, su conocimiento y
> su equipo, y lo configura él mismo desde un panel con vista previa en vivo.

# Video de la demo + reunión con el cliente: [[Link del video (click acá)](https://youtu.be/5CGGdAPX8Io)]

## 0. Datos generales de la entrega

| Recurso | Enlace |
| --- | --- |
| Panel del cliente | https://alturia-dashboard.vercel.app/ |
| Sitio de ejemplo con el chat | https://portafolio-web-nine-lyart.vercel.app/ |
| Script del widget | https://alturia-widget.vercel.app/widget.js |
| API (estado) | https://alturia-api.onrender.com/ |
| Repositorio | https://github.com/jayounghoyos/Alturia |
| Kanban | https://github.com/users/jayounghoyos/projects/8 |
| Manual de usuario | [Manual de Usuario](https://github.com/jayounghoyos/Alturia/wiki/Manual-de-Usuario-%E2%80%94-AlturiaBot) |

**Cuentas de demostración del panel**

| Cliente | Usuario | Contraseña |
| --- | --- | --- |
| Asis Altura | admin@asisaltura.co | 12345@@54321 |
| Café Ladera (cliente de demostración) | admin@cafeladera.co | 12345@@54321 |

> El API corre en el plan gratuito de Render y se duerme tras 15 minutos sin uso. La primera
> consulta del día puede tardar cerca de un minuto; después responde en menos de medio segundo.

### Objetivo del Sprint

Cerrar el producto para entregarlo: convertir el chat de un solo cliente en una plataforma
donde cada empresa configura su propio asistente sin ayuda técnica, terminar la gestión de
casos escalados, documentar el uso y el despliegue, y validar la experiencia con usuarios
reales.

### Alcance comprometido

| Historia | Estado al cierre | Nota |
| --- | --- | --- |
| HU-08 Confirmación de cita agendada | Terminada | Resumen con código de reserva, curso, fecha, hora y sede |
| HU-14 Menú de preguntas frecuentes | Terminada | Preguntas rápidas configurables por cliente; respuesta con su conocimiento |
| HU-16 Gestión de casos escalados | Terminada | Bandeja con conversación, contacto, respuesta y cierre |
| HU-18 Modelo de datos | Terminada | Incluye ahora el modelo de bots por cliente |
| HU-19 API de vigencia y agendamiento | Terminada | La documentación pública de endpoints pasa a HU-25 |
| HU-20 Seguridad y privacidad | Terminada | La disponibilidad de 99,9 % requiere plan pago y pasa a HU-26 |
| HU-21 Asistente configurable por cliente (nueva) | Terminada | Marca, logo, personalidad, preguntas y funciones por cliente |
| HU-22 Aislamiento de datos entre clientes (nueva) | Terminada | Conversaciones, casos, conocimiento y admins separados por bot |
| Bug #30 Tipo de vencimiento omitido | Cerrado | La tarjeta muestra "Certificado de curso" o "Examen médico ocupacional" |

### Deudas o límites conocidos

- **Cuota del modelo de lenguaje.** El plan gratuito de OpenRouter tiene un límite diario. Al
  agotarse, el chat responde con un mensaje amable y ofrece un asesor en lugar de fallar, pero
  las preguntas libres quedan sin respuesta hasta el día siguiente. Producción real necesita
  créditos de pago (costo ya incluido en la sección 3).
- **Alta de clientes y asesores.** Hoy un cliente nuevo y sus asesores se crean desde la base de
  datos. Las invitaciones y los roles quedan para el Sprint 4.
- **Cámara en asistalturas.co.** El sitio del cliente funciona en http y los navegadores solo
  permiten la cámara en https. El lector QR funciona pegando o subiendo la imagen.
- **Datos reales.** Asis Altura no ha entregado su base de certificados; se usan datos simulados
  fieles al dominio.

---

## 1. Producto software — versión final

### 1.1 Arquitectura

```mermaid
flowchart LR
  subgraph Sitios de clientes
    A["asistalturas.co<br/>script widget.js"]
    B["otro cliente<br/>script widget.js data-bot"]
  end
  D["Panel del cliente<br/>Vercel"]
  API["API NestJS<br/>Render"]
  DB[("PostgreSQL + pgvector<br/>Neon")]
  LLM["Modelo de lenguaje<br/>OpenRouter"]

  A -- "bot por defecto" --> API
  B -- "X-Alturia-Bot" --> API
  D -- "sesión del admin" --> API
  API --> DB
  API --> LLM
```

Cada petición se resuelve a un bot. El widget dice qué bot es con el atributo data-bot de su
script (sin él, el bot por defecto, así el embed de Asis Altura no cambió); el panel usa el bot
del administrador que inició sesión. Toda consulta a la base de datos queda filtrada por ese bot.

| Pieza | Responsabilidad |
| --- | --- |
| Widget (React en Shadow DOM) | Un mismo archivo para todos los clientes. Toma marca, menú y textos del bot. Funciona en cualquier sitio sin chocar con sus estilos. |
| Panel (React) | Bandeja de escalamientos, conocimiento y apariencia del asistente, con vista previa en vivo. |
| API (NestJS + Prisma) | Bots, chat con el modelo de lenguaje, escalamientos, conocimiento, certificados, cursos y citas. |
| Base de datos (Neon) | Datos de todos los clientes, separados por bot. El logo del cliente también se guarda aquí. |

### 1.2 Historias de usuario y criterios de aceptación

| Historia | Criterio de aceptación | Cumple | Evidencia |
| --- | --- | :-: | --- |
| HU-08 | El chat pide los datos de contacto | Sí | Flujo de agendamiento: cédula, nombre, teléfono y autorización |
| HU-08 | Muestra un resumen con todos los detalles | Sí | Tarjeta con código, curso, fecha, hora y sede |
| HU-08 | La confirmación coincide con la base de datos | Sí | Prueba e2e de agendamiento |
| HU-14 | Opción de preguntas frecuentes en el menú | Sí | Menú principal del widget |
| HU-14 | El usuario navega entre las preguntas | Sí | Preguntas rápidas como botones |
| HU-14 | Las respuestas resuelven dudas comunes | Sí | El asistente responde con los documentos de Conocimiento |
| HU-14 | Si no está en el FAQ, se ofrece un asesor | Sí | Instrucción en la personalidad y mensaje de respaldo |
| HU-16 | Lista de casos pendientes | Sí | Bandeja de Escalamientos, del más antiguo al más reciente |
| HU-16 | Ver el historial de la conversación | Sí | Conversación completa al abrir el caso |
| HU-16 | Responder y cerrar el caso | Sí | Botones Enviar y Marcar como resuelto |
| HU-16 | Estado actualizado en tiempo real | Sí | La bandeja se refresca cada 20 s y la conversación cada 8 s |
| HU-18 | Entidades Trabajador, Certificado y Cita | Sí | Esquema Prisma y migraciones |
| HU-18 | El esquema soporta vigencia y agendamiento | Sí | Pruebas e2e de certificados y citas |
| HU-19 | Endpoints de vigencia y agendamiento | Sí | API desplegada |
| HU-19 | Respuesta menor a 2 s | Sí | 0,31 a 0,40 s medidos en producción (consulta por cédula) |
| HU-19 | Endpoints documentados | No | Pasa a HU-25 (Sprint 4) |
| HU-20 | Solo estado y fecha en la consulta | Sí | La respuesta no incluye datos médicos ni personales |
| HU-20 | Datos sensibles no expuestos | Sí | Contraseñas con bcrypt; datos de contacto solo con autorización (Ley 1581) |
| HU-20 | Datos cifrados en la base de datos | Sí | Neon cifra el almacenamiento en reposo |
| HU-20 | Acceso a la API con autenticación | Sí | Panel con JWT; endpoints públicos con límite de solicitudes |
| HU-20 | Disponibilidad de 99,9 % | No | El plan gratuito se duerme; pasa a HU-26 (Sprint 4) |
| HU-21 | El cliente cambia nombre, saludo, color, logo y posición | Sí | Página Apariencia |
| HU-21 | Ve el resultado antes de guardar | Sí | Vista previa en vivo con el widget real |
| HU-21 | Configura personalidad, preguntas y mensaje de traspaso | Sí | Página Apariencia |
| HU-22 | Un cliente no ve casos, conocimiento ni conversaciones de otro | Sí | 8 pruebas e2e de aislamiento |

### 1.3 Gestión técnica del desarrollo

- Todo el trabajo del sprint se hizo en la rama refactor/multi-bot-cleanup y entró a main por el
  [PR #35](https://github.com/jayounghoyos/Alturia/pull/35), con 15 commits descriptivos y CI en
  verde. Nada se subió directo a main.
- La integración continua corre en cada PR: formato, lint, typecheck, build, migraciones,
  pruebas unitarias y e2e del API, y pruebas, lint y build del widget y del panel.
- Se activó TypeScript estricto en el API y reglas de lint más exigentes en los frontends.
- pnpm dev levanta todo el sistema local con un comando.

---

## 2. Backlog y trazabilidad

### 2.1 Estado del backlog al cierre del Sprint 3

| Estado | Historias |
| --- | --- |
| Terminadas | HU-01, HU-02, HU-03, HU-05, HU-06, HU-07, HU-08, HU-14, HU-15, HU-16, HU-17, HU-18, HU-19, HU-20, HU-21, HU-22 y el bug #30 |
| Backlog del Sprint 4 | HU-04, HU-09, HU-10, HU-11, HU-12, HU-13, HU-23, HU-24, HU-25 y HU-26 |

<img width="1919" height="889" alt="image" src="https://github.com/user-attachments/assets/e7ea79c5-296f-4292-b343-819bcf2822c3" />

### 2.2 Casos de prueba diseñados y ejecutados

Los casos marcados como automatizados se ejecutan en cada PR; los manuales se ejecutan sobre la
aplicación desplegada.

| ID | Historia | Caso | Tipo | Resultado |
| --- | --- | --- | --- | --- |
| CP-HU08-01 | HU-08 | Dada una sesión con cupos, cuando el usuario completa sus datos y acepta, debe ver la tarjeta con código de reserva | Manual | Pasa: código ALT-Y7RX4Z. La fecha ofrecida (25 de agosto) ya había pasado |
| CP-HU08-02 | HU-08 | Dada una sesión sin cupos, cuando intenta reservar, no debe confirmarse la cita | Automatizado | Pasa |
| CP-HU14-01 | HU-14 | Dado el menú, cuando elige Preguntas frecuentes, debe ver las preguntas rápidas del cliente | Manual | Falló en la sesión: la pregunta libre recibió el mensaje de respaldo. Corregido el mismo día |
| CP-HU14-02 | HU-14 | Dado un documento en Conocimiento, cuando se pregunta por su contenido, el asistente debe recibirlo en su contexto | Automatizado | Pasa |
| CP-HU14-03 | HU-14 | Dado que el modelo no responde, el chat debe mostrar un mensaje amable y ofrecer un asesor | Automatizado | Pasa |
| CP-HU16-01 | HU-16 | Dado un caso escalado, cuando el asesor abre la bandeja, debe verlo con la conversación y el contacto | Manual | Pasa. El caso llegó sin datos de contacto |
| CP-HU16-02 | HU-16 | Cuando el asesor responde, el visitante debe ver la respuesta en el chat | Manual | Pasa |
| CP-HU16-03 | HU-16 | Cuando el asesor marca el caso como resuelto, debe salir de la bandeja | Automatizado | Pasa |
| CP-HU19-01 | HU-19 | La consulta por cédula debe responder en menos de 2 s | Manual | Pasa (0,31 a 0,40 s en producción) |
| CP-HU20-01 | HU-20 | La consulta no debe incluir datos médicos ni personales | Automatizado | Pasa |
| CP-HU20-02 | HU-20 | Sin sesión, los endpoints del panel deben responder 401 | Automatizado | Pasa |
| CP-HU21-01 | HU-21 | Cuando el cliente cambia el color en Apariencia, la vista previa debe cambiar antes de guardar | Manual | Pasa |
| CP-HU21-02 | HU-21 | Cuando guarda, el widget de su sitio debe mostrar el nuevo color y nombre | Manual | Pasa |
| CP-HU21-03 | HU-21 | Un archivo que no es imagen o pesa más de 100 KB debe rechazarse como logo | Automatizado | Pasa |
| CP-HU22-01 | HU-22 | El admin de Café Ladera no debe ver ni responder casos de Asis Altura | Automatizado | Pasa |
| CP-HU22-02 | HU-22 | El asistente de un cliente no debe recibir el conocimiento de otro | Automatizado | Pasa |
| CP-HU22-03 | HU-22 | Un cliente sin agendamiento no debe exponer los cursos de Asis Altura | Automatizado | Pasa |
| CP-BUG30-01 | Bug #30 | Al consultar la cédula 1234567890, la tarjeta debe decir el tipo de vencimiento | Manual | Pasa: muestra "Certificado de curso" y "Examen médico ocupacional" |

Evidencia de la ejecución con el cliente (11 de noviembre de 2026):

**CP-HU21-01 · Cambio de ícono y color en Apariencia**

<img width="1600" height="856" alt="image" src="https://github.com/user-attachments/assets/9f8388f3-caa5-4187-8943-3f534f97e958" />

**CP-HU21-02 y CP-BUG30-01 · Widget con la marca nueva y consulta por cédula**

<img width="1600" height="762" alt="image" src="https://github.com/user-attachments/assets/d388122e-4621-4453-8806-107c7b384deb" />

**CP-HU08-01 · Agendamiento con código de reserva**

<!-- Pegar aquí: WhatsApp Image 2026-11-11 at 9.51.02 PM, 9.51.15 PM y 9.52.11 PM -->
<img width="996" height="788" alt="image" src="https://github.com/user-attachments/assets/6139fdf9-7abd-429d-b3fd-c5671b547727" />
<img width="969" height="774" alt="image" src="https://github.com/user-attachments/assets/92e0b54e-0d8e-4ce8-8671-6c2d3c9d8e00" />
<img width="960" height="733" alt="image" src="https://github.com/user-attachments/assets/0d9ca0b9-3400-47ce-bb35-3c840fd911a8" />

**CP-HU16-01 y CP-HU14-01 · Bandeja de escalamientos y respuesta de respaldo de la IA**

<!-- Pegar aquí: WhatsApp Image 2026-11-11 at 9.52.56 PM -->

<img width="1600" height="767" alt="image" src="https://github.com/user-attachments/assets/bdc18049-5d2f-4e1f-82f4-03d644c0c90c" />

**CP-HU16-02 · Respuesta del asesor en el panel y en el chat**

<!-- Pegar aquí: WhatsApp Image 2026-11-11 at 9.53.25 PM, 9.53.33 PM y 9.54.43 PM -->

<img width="1028" height="755" alt="image" src="https://github.com/user-attachments/assets/a9cf8a14-6620-403a-9391-5544d70afb5f" />
<img width="1176" height="829" alt="image" src="https://github.com/user-attachments/assets/665c0fde-159a-4eb3-a3b7-808785334e22" />
<img width="970" height="850" alt="image" src="https://github.com/user-attachments/assets/fec85216-2fb9-4d44-9028-40779ba31211" />


### 2.3 Trazabilidad

| Historia | Criterios | Casos | Errores encontrados |
| --- | --- | --- | --- |
| HU-08 | 3 | CP-HU08-01, 02 | Ofrece fechas de curso que ya pasaron |
| HU-14 | 4 | CP-HU14-01, 02, 03 | La IA no respondió en la sesión (modelo gratuito saturado); corregido |
| HU-16 | 4 | CP-HU16-01, 02, 03 | Un mismo visitante abrió varios casos, sin datos de contacto |
| HU-19 | 3 | CP-HU19-01 | Documentación pendiente (HU-25) |
| HU-20 | 5 | CP-HU20-01, 02 | Disponibilidad pendiente (HU-26) |
| HU-21 | 3 | CP-HU21-01, 02, 03 | Ninguno |
| HU-22 | 1 | CP-HU22-01, 02, 03 | Ninguno |
| HU-01 | 2 | CP-BUG30-01 | Bug #30, cerrado |

---

## 3. Caso de negocio — versión final

### 3.1 Estado de las secciones

| Sección | Sprint | Estado |
| --- | --- | --- |
| 1. Descripción del negocio | Sprint 1 | Sin cambios: desde el Sprint 1 describe AlturiaBot como SaaS para varias empresas; el Sprint 3 lo hace realidad en el producto |
| 2. Análisis del mercado | Sprint 1 | Sin cambios |
| 3. Producto o servicio | Sprint 1 | Sin cambios en el texto; la configuración por cliente y el panel se describen en la sección 1 de esta página |
| 4. Finanzas | Sprint 2 | Sin cambios en las cifras; se confirma el costo variable con la cuota agotada del modelo |
| 5. Riesgos | Sprint 2 | Se agrega R11 (abajo) |
| 6. Viabilidad del proyecto | Sprint 3 | Nueva (abajo) |

**R11 · Agotamiento de la cuota gratuita del modelo de lenguaje.** Probabilidad: seguro (ya
ocurrió). Impacto: moderado. Responsable: Tech Lead. Mitigación aplicada: el chat responde con
un mensaje amable y ofrece un asesor en lugar de fallar. Mitigación pendiente: créditos de pago
antes de operar con clientes reales.

### 3.2 Sección 6. Viabilidad del proyecto

#### Viabilidad técnica

| Criterio | Evidencia | Valoración |
| --- | --- | --- |
| El producto funciona de punta a punta | Desplegado y accesible desde internet: widget, panel y API | Viable |
| Sirve a varios clientes con un solo despliegue | Un mismo widget y un mismo API atienden a Asis Altura y a Café Ladera, con datos aislados | Viable |
| Rendimiento | Consulta por cédula en 0,3 a 0,4 s, bajo el requisito de 2 s | Viable |
| Calidad | 89 pruebas automáticas en cada PR; 90,5 % de líneas del API cubiertas por e2e | Viable |
| Integración en el sitio del cliente | Una línea de script; probado sobre un sitio externo. El sitio de Asis Altura usa AngularJS y se integra igual | Viable |
| Dependencias externas | Modelo de lenguaje con cuota gratuita limitada; hosting gratuito que se duerme | Viable con plan pago |

El sistema no requiere tecnología que el equipo no domine ni infraestructura propia. Los dos
límites técnicos encontrados (cuota del modelo y servidor que se duerme) se resuelven pagando
planes que ya están presupuestados en la sección 4.

#### Viabilidad operativa

| Actividad | Quién la hace | Cómo | Valoración |
| --- | --- | --- | --- |
| Instalar el chat en el sitio | El cliente | Pega una línea que copia desde Apariencia | Viable |
| Personalizar el asistente | El cliente | Página Apariencia, sin conocimientos técnicos, con vista previa | Viable |
| Mantener la información del asistente | El cliente | Sube documentos en Conocimiento y ve cuánto espacio usa | Viable |
| Atender casos escalados | Asesores del cliente | Bandeja de Escalamientos | Viable |
| Dar de alta clientes y asesores | Equipo de AlturiaBot | Hoy desde la base de datos | Viable con mejora (invitaciones, Sprint 4) |
| Desplegar nuevas versiones | Equipo de AlturiaBot | Automático al aprobar un PR | Viable |
| Capacitar al cliente | Equipo de AlturiaBot | Manual de usuario y sesión de entrega | Viable |

La operación diaria queda en manos del cliente y no depende del equipo técnico. El único paso
manual es crear la cuenta de un cliente nuevo, que se resuelve con las invitaciones del Sprint 4.

#### Viabilidad económica (costo-beneficio)

Según la sección 4 (Sprint 2):

| Indicador | Valor |
| --- | --- |
| Inversión inicial | $32.400.000 |
| Margen operativo del año 1 | 28,4 % |
| Punto de equilibrio operativo | Mes 5 |
| Recuperación de la inversión | Mes 12 |
| ROI del año 1 | 33,3 % |

El Sprint 3 refuerza estas cifras: un solo despliegue atiende a todos los clientes, así que cada
cliente nuevo agrega costo variable (modelo de lenguaje y almacenamiento, estimado en $55.000 al
mes) pero no infraestructura nueva. La cuota agotada del modelo confirma que ese costo variable
es real y debe pagarse desde el primer cliente de producción, tal como estaba presupuestado.

#### Conclusión

El proyecto es **viable técnica, operativa y económicamente, con tres condiciones**:

1. Pasar el modelo de lenguaje y el servidor del API a planes de pago antes de operar con
   clientes reales. El costo ya está en el presupuesto de operación.
2. Completar invitaciones y roles (Sprint 4) para que el alta de asesores no dependa del equipo
   técnico.
3. Recibir de Asis Altura su base real de certificados para reemplazar los datos simulados.

Con esas condiciones, el modelo SaaS se sostiene: el margen del primer año es positivo, la
inversión se recupera en el mes 12 y cada cliente nuevo se suma sin trabajo de desarrollo, solo
con su configuración en el panel.

---

## 4. Resultados de las pruebas de usabilidad

Se aplicó una versión reducida del [protocolo de pruebas de usabilidad del Sprint 2](https://github.com/jayounghoyos/Alturia/wiki/Sprint-2-%E2%80%94-AlturiaBot-%C2%B7-MVP-Versi%C3%B3n-2#5-protocolo-de-pruebas-de-usabilidad)
con un participante, el dueño de Asis Altura, en la reunión del 11 de noviembre de 2026, el día
en que el cliente pudo reunirse con el equipo. Las tareas, hipótesis y preguntas son las del
protocolo; con un solo participante los resultados orientan, pero no son concluyentes.

### 4.1 Proceso

| Dato | Valor |
| --- | --- |
| Fechas de las sesiones | 11 de noviembre de 2026, de 9:45 p. m. a 10:01 p. m. |
| Lugar o medio | Videollamada por Google Meet; el dueño de Asis Altura estuvo junto a Diego Mesa |
| Dispositivo y navegador | Portátil con Windows y navegador de escritorio, con pantalla compartida |
| Versión probada | Producción, sitio de ejemplo https://portafolio-web-nine-lyart.vercel.app/ |
| Moderador | Diego Mesa |
| Observador que registró tiempos | Juan Andrés Young Hoyos (tiempos aproximados por la hora de los pantallazos) |
| Grabaciones | [Video de la reunión](https://youtu.be/5CGGdAPX8Io) |

**Guion aplicado en cada sesión (protocolo, sección 5.5):**

| Paso del protocolo | Se cumplió |
| :-- | :-: |
| Explicar que se evalúa el producto, no a la persona | Sí |
| No revelar el camino esperado | Parcial: el equipo guió la navegación en la pantalla compartida |
| Solicitar consentimiento para la grabación | Sí |
| Usar únicamente datos demo | Sí |

### 4.2 Participantes

| ID | Grupo | Edad | Experiencia con chats | Consentimiento |
| --- | --- | --- | --- | :-: |
| P1 | Dueño de Asis Altura (personal administrativo y empleador) | No se registró | No se registró | Sí |

### 4.3 Resultados por tarea

Éxito: completó la tarea sin ayuda. Tiempo: desde que se lee la tarea hasta ver el resultado.

| Tarea | Éxito (n de 7) | Tiempo promedio | Errores totales | Observación principal |
| --- | :-: | :-: | :-: | --- |
| U-01 Consultar por cédula | 1 de 1 | ≈ 1 min | 0 | Leyó las dos vigencias: curso vencido y examen médico vigente |
| U-02 Leer QR con la cámara | 0 de 1 | — | 2 | La cámara no leyó el código ("No pudimos leer el código QR de la cámara") |
| U-03 Pegar captura del QR | No se aplicó | — | — | — |
| U-04 Subir imagen del QR | 1 de 1 | ≈ 1 min | 0 | Tras fallar la cámara, usó Subir imagen y obtuvo el resultado |
| U-05 QR no registrado | No se aplicó | — | — | — |
| U-06 Certificado vencido | 1 de 1 | ≈ 1 min | 0 | Identificó el vencimiento y usó Agendar reentrenamiento |
| U-07 Sin permiso de cámara | No se aplicó | — | — | — |

Además del protocolo, en la sesión se probó agendar un curso, pedir un asesor y recibir su
respuesta en el chat, y cambiar el ícono y el color del asistente desde Apariencia.

### 4.4 Hipótesis

| Hipótesis | Criterio | Resultado | ¿Se cumple? |
| --- | --- | --- | :-: |
| H1 El usuario encuentra la consulta QR sin ayuda | Tasa de éxito U-02, U-03 y U-04 ≥ 80 % | 1 de 2 métodos probados (50 %): la cámara falló, subir imagen funcionó | No |
| H2 La alternativa por cédula es comprensible | Tasa de éxito U-01 y U-07 ≥ 90 % | U-01: 1 de 1; U-07 no se aplicó | Parcial |
| H3 El resultado de vigencia es entendible | Respuesta correcta a la pregunta posterior ≥ 90 % | Interpretó bien vigente y vencido en las dos consultas | Sí |
| H4 El flujo no genera frustración excesiva | SUS o escala de satisfacción 1–5: promedio ≥ 4 | 4 | Sí |
| H5 La consulta es suficientemente rápida | Tiempo desde inicio hasta resultado; el umbral se fija después del piloto | Cerca de 1 minuto por consulta | Sí |

**Umbral de tiempo fijado tras el piloto (H5):** 60 segundos por consulta, a confirmar con más participantes.

### 4.5 Satisfacción

| Participante | Satisfacción (1 a 5) | Comentario |
| --- | :-: | --- |
| P1 (dueño de Asis Altura) | 4 | — |
| **Promedio** | 4 | |

### 4.6 Respuestas de la entrevista posterior

| Pregunta | Respuestas más repetidas |
| --- | --- |
| ¿Qué esperabas que ocurriera al seleccionar esta opción? | "Que funcionara correctamente" |
| ¿Qué método de consulta te pareció más fácil? | "Las preguntas frecuentes" |
| ¿Entendiste si el certificado estaba vigente o vencido? | "Si, con el verde y rojo  y al ser un resultado muy visible en el chat" |
| ¿Qué hiciste cuando el QR no funcionó? | "probar los otros medios que hay para subirlo" |
| ¿Qué información adicional esperabas ver? | **El cliente nos comentó que esperaba ver una notificacion de mensaje para no tener que estar pendiente de la dashboard todo el tiempo** |
| ¿Qué cambiarías del flujo? | "Que lleguen notificaciones al telefono y de ser posible una app o algo ya que muchas personas no son tant tecnicas y les es dificil estar pendientes del chat" |

### 4.7 Análisis y ajustes

**Conclusión de las pruebas:** el dueño de Asis Altura completó sin ayuda la consulta por cédula,
la consulta por QR subiendo una imagen y el agendamiento, y entendió el estado de cada vigencia.
Se trabó con la cámara, que no leyó el QR, y la IA no respondió la pregunta libre durante la
sesión. Con un solo participante, H3, H4 y H5 se cumplen, H1 no y H2 queda parcial.

| Hallazgo | Severidad | Decisión |
| --- | --- | --- |
| La IA no respondió las preguntas libres (modelo gratuito saturado) | Alta | Aplicado antes de la entrega: modelo nuevo y clave propia del proveedor; responde desde el 11 de noviembre |
| Se ofrecen fechas de curso que ya pasaron (25 de agosto) | Alta | Historia para el Sprint 4: mostrar solo fechas futuras y cargar el calendario real |
| La cámara no leyó el QR; subir la imagen sí funcionó | Media | Historia para el Sprint 4: guía visual de encuadre en el lector |
| Los cursos del demo no coinciden con los reales (reentrenamiento, trabajador autorizado y coordinador) | Media | Historia para el Sprint 4: cargar el catálogo real de Asis Altura |
| Un mismo visitante abrió 4 casos, sin datos de contacto | Media | Historia para el Sprint 4: un caso por visitante (junto a HU-24) y pedir nombre y teléfono al escalar |

Regla usada: los ajustes simples se aplicaron antes de la entrega; los complejos quedan como
historias de un hipotético Sprint 4, junto con estas que ya se identificaron en el desarrollo:

| Historia | Motivo |
| --- | --- |
| HU-23 Invitaciones y roles (dueño y asesor) | Hoy los asesores se crean desde la base de datos y todos tienen los mismos permisos |
| HU-24 Asignación de casos | Dos asesores pueden responder el mismo caso a la vez |
| HU-25 Documentación pública de la API | Criterio pendiente de HU-19 |
| HU-26 Planes de pago para el modelo y el servidor | Cuota gratuita y disponibilidad (HU-20) |

---

## 5. Manual de usuario

El manual está en su propia página para entregarlo al cliente:
**[Manual de Usuario](Manual-de-Usuario)**.

Tiene dos partes, una por cada tipo de usuario:

| Usuario | Qué aprende |
| --- | --- |
| Visitante del sitio | Abrir el chat, consultar un certificado por cédula o QR, agendar un curso, hacer preguntas y pedir un asesor |
| Equipo del cliente | Entrar al panel, atender escalamientos, cargar conocimiento, personalizar el asistente e instalarlo en su sitio |

---

## 6. Despliegue de la aplicación

### 6.1 Dónde corre cada parte

Todo en planes gratuitos de nube pública:

| Servicio | Qué corre | Enlace |
| --- | --- | --- |
| Vercel | Panel del cliente | https://alturia-dashboard.vercel.app/ |
| Vercel | Script del widget | https://alturia-widget.vercel.app/widget.js |
| Render | API NestJS | https://alturia-api.onrender.com/ |
| Neon | PostgreSQL con pgvector | Privado (solo el API se conecta) |
| OpenRouter | Modelo de lenguaje | Externo, por API |

### 6.2 Despliegue automático

```mermaid
flowchart LR
  PR["Pull Request"] --> CI["CI: formato, lint, typecheck,<br/>build y pruebas"]
  CI -->|verde| M["Merge a main"]
  M --> V["Vercel: panel y widget"]
  M --> R["Render: build del API"]
  R --> MIG["Migraciones en Neon"]
  MIG --> SEED["Seed idempotente"]
  SEED --> UP["API nueva en línea"]
```

1. Todo cambio entra por un Pull Request; nada se sube directo a main.
2. La CI de GitHub Actions valida el PR. Si algo falla, no se hace merge.
3. Al hacer merge, Vercel publica el panel y el widget en menos de un minuto.
4. Render construye el API, aplica las migraciones pendientes en Neon, corre el seed y solo
   entonces reemplaza la versión anterior.

### 6.3 Por qué el proceso es mantenible y resistente a errores

| Riesgo | Cómo se controla |
| --- | --- |
| Código roto llega a producción | La CI bloquea el merge |
| Falta una variable de entorno | El API valida todas sus variables al arrancar y el deploy falla con el nombre de la que falta; la versión anterior sigue en línea |
| Una migración falla a mitad de camino | Cada migración corre en una transacción y el build se detiene; la base de datos queda igual |
| La versión anterior se rompe mientras se publica la nueva | Las migraciones son compatibles hacia atrás: las columnas nuevas tienen valor por defecto |
| El seed borra cambios del cliente | El seed solo crea lo que no existe; nunca modifica bots ni admins |
| Escalar a más clientes | No requiere otro despliegue: un cliente nuevo es un registro más en la base de datos |

### 6.4 Montar el sistema desde cero

1. **Neon:** crear un proyecto y copiar la cadena de conexión (termina en sslmode=require).
2. **Render:** New, Blueprint, elegir el repositorio. Render lee render.yaml y pide DATABASE_URL,
   OPENROUTER_API_KEY y SEED_ADMIN_PASSWORD; JWT_SECRET se genera solo.
3. **Vercel, panel:** importar el repositorio con raíz apps/dashboard, activar "Include files
   outside the Root Directory" y definir VITE_API_BASE_URL con la URL de Render.
4. **Vercel, widget:** igual, con raíz apps/widget y la variable VITE_WIDGET_API_BASE_URL.
5. **Sitio del cliente:** pegar antes de cerrar el body la línea que muestra Apariencia en la
   sección Instalación.

El README del repositorio resume lo mismo y enlaza la aplicación desplegada.

---

## 7. Pruebas automáticas de software

### 7.1 Suites

| Suite | Herramienta | Pruebas | Qué cubre |
| --- | --- | :-: | --- |
| API e2e | Jest + Supertest + Testcontainers | 60 | Certificados, QR, citas, chat, escalamientos, conocimiento, bots, aislamiento entre clientes, logo |
| API unitaria | Jest | 1 | Salud del servicio |
| Widget | Vitest + Testing Library | 19 | Contraste del color, lectura del embed, menú por funciones, flujo completo con API simulada |
| Panel | Vitest + Testing Library | 10 | Cliente HTTP, validación de Apariencia, protección de rutas |
| **Total** | | **90** | |

### 7.2 Cobertura

Cobertura del API medida con las pruebas e2e sobre el código de main (sin contar main.ts ni los
archivos de módulos, que solo conectan dependencias):

| Métrica | Sprint 2 | Sprint 3 |
| --- | :-: | :-: |
| Líneas | 85,5 % | 90,5 % |
| Sentencias | 86,2 % | 91,1 % |
| Funciones | 79,5 % | 93,0 % |
| Ramas | 71,6 % | 76,1 % |

### 7.3 Integración continua

La CI corre en cada PR: un trabajo de formato y paquete compartido, uno del API (lint,
typecheck, build, migraciones, unitarias y e2e contra PostgreSQL) y uno por cada frontend (lint,
typecheck, pruebas y build).

## CI 
<img width="1919" height="801" alt="image" src="https://github.com/user-attachments/assets/1e3f935f-4680-43af-96f2-8a0b46408cf1" />

## CD 

(este es el CD de la API pero todos los demás tienen una estructura similar de apenas cambie con el commit a main se despliegue correctamente en produccion"

<img width="1919" height="780" alt="image" src="https://github.com/user-attachments/assets/289100dd-103a-4a85-924d-7d758bfdce34" />


---

## 8. Evidencias de ceremonias

| Ceremonia | Fecha | Asistentes | Evidencia |
| --- | --- | --- | --- |
| Sprint review con el cliente y pruebas de usabilidad | 11 de noviembre de 2026 | Dueño de Asis Altura, Diego Mesa y Juan Andrés Young Hoyos | [Video de la reunión](https://youtu.be/5CGGdAPX8Io) |

Fue el día en que el cliente pudo reunirse con el equipo; en la misma sesión se hicieron la
review del sprint y las pruebas de usabilidad.

---

## 9. Actualización de documentos anteriores

| Documento | Cambio |
| --- | --- |
| Caso de negocio, sección 5 | Nuevo riesgo R11 (sección 3.1) |
| README del repositorio | Reescrito: arquitectura, uso local, datos demo, despliegue y enlaces a la aplicación |
| Kanban | Historias del Sprint 3 en Done, HU-21 y HU-22 creadas y cerradas, HU-23 a HU-26 en el backlog del Sprint 4 |

---

## 10. Sustentación

### Para el cliente (pitch de 5 minutos)

1. **El objetivo:** que Asis Altura atienda a trabajadores y empresas sin estar pendiente del
   teléfono.
2. **Lo que ya tienen:** consulta de certificados por cédula o QR, agendamiento, respuestas
   automáticas y paso a un asesor, en su sitio con una sola línea.
3. **Lo nuevo:** el panel donde ellos mismos cambian la imagen del asistente, le enseñan con
   documentos y atienden los casos.
4. **Lo pendiente:** su base real de certificados, https en su sitio para usar la cámara y el
   plan de pago del modelo para producción.

### Para el profesor

| Área | Qué se muestra | Tiempo |
| --- | --- | :-: |
| Desarrollo de código | Demo: un visitante consulta un certificado y pide un asesor; el asesor responde desde el panel; el cliente cambia su color y lo ve en vivo; un segundo cliente con otra marca | 6 min |
| Despliegue | Abrir los enlaces de producción y recorrer el flujo de despliegue automático | 2 min |
| Caso de negocio | Viabilidad técnica, operativa y económica, y sus tres condiciones | 3 min |
| Pruebas de usabilidad | Resultados por tarea, hipótesis y ajustes | 3 min |
| Manual de usuario | Recorrido por el manual mientras se usa la aplicación | 2 min |


# Evidencias de reuniones del equipo de desarrolladores

<img width="1920" height="364" alt="image" src="https://github.com/user-attachments/assets/99b1ff30-502a-408e-a858-6e85c05d4e64" />

<img width="1407" height="979" alt="image" src="https://github.com/user-attachments/assets/125f199a-d498-4263-b816-bb07c985a759" />



# Evidencias Noviembre 2

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a14f8cb5-771b-43d4-b33b-69ee0d09e2d2" />
# Sprint 3 — AlturiaBot · Producto final

> **AlturiaBot** es un asistente de chat que cualquier empresa puede poner en su sitio web con
> una sola línea. En el Sprint 3 el producto pasó de servir a un solo cliente (Asis Altura) a
> ser una plataforma: cada cliente tiene su propio asistente, con su marca, su conocimiento y
> su equipo, y lo configura él mismo desde un panel con vista previa en vivo.

# Video de la demo + reunión con el cliente: [[Link del video (click acá)](https://youtu.be/5CGGdAPX8Io)]

## 0. Datos generales de la entrega

| Recurso | Enlace |
| --- | --- |
| Panel del cliente | https://alturia-dashboard.vercel.app/ |
| Sitio de ejemplo con el chat | https://portafolio-web-nine-lyart.vercel.app/ |
| Script del widget | https://alturia-widget.vercel.app/widget.js |
| API (estado) | https://alturia-api.onrender.com/ |
| Repositorio | https://github.com/jayounghoyos/Alturia |
| Kanban | https://github.com/users/jayounghoyos/projects/8 |
| Manual de usuario | [Manual de Usuario](https://github.com/jayounghoyos/Alturia/wiki/Manual-de-Usuario-%E2%80%94-AlturiaBot) |

**Cuentas de demostración del panel**

| Cliente | Usuario | Contraseña |
| --- | --- | --- |
| Asis Altura | admin@asisaltura.co | 12345@@54321 |
| Café Ladera (cliente de demostración) | admin@cafeladera.co | 12345@@54321 |

> El API corre en el plan gratuito de Render y se duerme tras 15 minutos sin uso. La primera
> consulta del día puede tardar cerca de un minuto; después responde en menos de medio segundo.

### Objetivo del Sprint

Cerrar el producto para entregarlo: convertir el chat de un solo cliente en una plataforma
donde cada empresa configura su propio asistente sin ayuda técnica, terminar la gestión de
casos escalados, documentar el uso y el despliegue, y validar la experiencia con usuarios
reales.

### Alcance comprometido

| Historia | Estado al cierre | Nota |
| --- | --- | --- |
| HU-08 Confirmación de cita agendada | Terminada | Resumen con código de reserva, curso, fecha, hora y sede |
| HU-14 Menú de preguntas frecuentes | Terminada | Preguntas rápidas configurables por cliente; respuesta con su conocimiento |
| HU-16 Gestión de casos escalados | Terminada | Bandeja con conversación, contacto, respuesta y cierre |
| HU-18 Modelo de datos | Terminada | Incluye ahora el modelo de bots por cliente |
| HU-19 API de vigencia y agendamiento | Terminada | La documentación pública de endpoints pasa a HU-25 |
| HU-20 Seguridad y privacidad | Terminada | La disponibilidad de 99,9 % requiere plan pago y pasa a HU-26 |
| HU-21 Asistente configurable por cliente (nueva) | Terminada | Marca, logo, personalidad, preguntas y funciones por cliente |
| HU-22 Aislamiento de datos entre clientes (nueva) | Terminada | Conversaciones, casos, conocimiento y admins separados por bot |
| Bug #30 Tipo de vencimiento omitido | Cerrado | La tarjeta muestra "Certificado de curso" o "Examen médico ocupacional" |

### Deudas o límites conocidos

- **Cuota del modelo de lenguaje.** El plan gratuito de OpenRouter tiene un límite diario. Al
  agotarse, el chat responde con un mensaje amable y ofrece un asesor en lugar de fallar, pero
  las preguntas libres quedan sin respuesta hasta el día siguiente. Producción real necesita
  créditos de pago (costo ya incluido en la sección 3).
- **Alta de clientes y asesores.** Hoy un cliente nuevo y sus asesores se crean desde la base de
  datos. Las invitaciones y los roles quedan para el Sprint 4.
- **Cámara en asistalturas.co.** El sitio del cliente funciona en http y los navegadores solo
  permiten la cámara en https. El lector QR funciona pegando o subiendo la imagen.
- **Datos reales.** Asis Altura no ha entregado su base de certificados; se usan datos simulados
  fieles al dominio.

---

## 1. Producto software — versión final

### 1.1 Arquitectura

```mermaid
flowchart LR
  subgraph Sitios de clientes
    A["asistalturas.co<br/>script widget.js"]
    B["otro cliente<br/>script widget.js data-bot"]
  end
  D["Panel del cliente<br/>Vercel"]
  API["API NestJS<br/>Render"]
  DB[("PostgreSQL + pgvector<br/>Neon")]
  LLM["Modelo de lenguaje<br/>OpenRouter"]

  A -- "bot por defecto" --> API
  B -- "X-Alturia-Bot" --> API
  D -- "sesión del admin" --> API
  API --> DB
  API --> LLM
```

Cada petición se resuelve a un bot. El widget dice qué bot es con el atributo data-bot de su
script (sin él, el bot por defecto, así el embed de Asis Altura no cambió); el panel usa el bot
del administrador que inició sesión. Toda consulta a la base de datos queda filtrada por ese bot.

| Pieza | Responsabilidad |
| --- | --- |
| Widget (React en Shadow DOM) | Un mismo archivo para todos los clientes. Toma marca, menú y textos del bot. Funciona en cualquier sitio sin chocar con sus estilos. |
| Panel (React) | Bandeja de escalamientos, conocimiento y apariencia del asistente, con vista previa en vivo. |
| API (NestJS + Prisma) | Bots, chat con el modelo de lenguaje, escalamientos, conocimiento, certificados, cursos y citas. |
| Base de datos (Neon) | Datos de todos los clientes, separados por bot. El logo del cliente también se guarda aquí. |

### 1.2 Historias de usuario y criterios de aceptación

| Historia | Criterio de aceptación | Cumple | Evidencia |
| --- | --- | :-: | --- |
| HU-08 | El chat pide los datos de contacto | Sí | Flujo de agendamiento: cédula, nombre, teléfono y autorización |
| HU-08 | Muestra un resumen con todos los detalles | Sí | Tarjeta con código, curso, fecha, hora y sede |
| HU-08 | La confirmación coincide con la base de datos | Sí | Prueba e2e de agendamiento |
| HU-14 | Opción de preguntas frecuentes en el menú | Sí | Menú principal del widget |
| HU-14 | El usuario navega entre las preguntas | Sí | Preguntas rápidas como botones |
| HU-14 | Las respuestas resuelven dudas comunes | Sí | El asistente responde con los documentos de Conocimiento |
| HU-14 | Si no está en el FAQ, se ofrece un asesor | Sí | Instrucción en la personalidad y mensaje de respaldo |
| HU-16 | Lista de casos pendientes | Sí | Bandeja de Escalamientos, del más antiguo al más reciente |
| HU-16 | Ver el historial de la conversación | Sí | Conversación completa al abrir el caso |
| HU-16 | Responder y cerrar el caso | Sí | Botones Enviar y Marcar como resuelto |
| HU-16 | Estado actualizado en tiempo real | Sí | La bandeja se refresca cada 20 s y la conversación cada 8 s |
| HU-18 | Entidades Trabajador, Certificado y Cita | Sí | Esquema Prisma y migraciones |
| HU-18 | El esquema soporta vigencia y agendamiento | Sí | Pruebas e2e de certificados y citas |
| HU-19 | Endpoints de vigencia y agendamiento | Sí | API desplegada |
| HU-19 | Respuesta menor a 2 s | Sí | 0,31 a 0,40 s medidos en producción (consulta por cédula) |
| HU-19 | Endpoints documentados | No | Pasa a HU-25 (Sprint 4) |
| HU-20 | Solo estado y fecha en la consulta | Sí | La respuesta no incluye datos médicos ni personales |
| HU-20 | Datos sensibles no expuestos | Sí | Contraseñas con bcrypt; datos de contacto solo con autorización (Ley 1581) |
| HU-20 | Datos cifrados en la base de datos | Sí | Neon cifra el almacenamiento en reposo |
| HU-20 | Acceso a la API con autenticación | Sí | Panel con JWT; endpoints públicos con límite de solicitudes |
| HU-20 | Disponibilidad de 99,9 % | No | El plan gratuito se duerme; pasa a HU-26 (Sprint 4) |
| HU-21 | El cliente cambia nombre, saludo, color, logo y posición | Sí | Página Apariencia |
| HU-21 | Ve el resultado antes de guardar | Sí | Vista previa en vivo con el widget real |
| HU-21 | Configura personalidad, preguntas y mensaje de traspaso | Sí | Página Apariencia |
| HU-22 | Un cliente no ve casos, conocimiento ni conversaciones de otro | Sí | 8 pruebas e2e de aislamiento |

### 1.3 Gestión técnica del desarrollo

- Todo el trabajo del sprint se hizo en la rama refactor/multi-bot-cleanup y entró a main por el
  [PR #35](https://github.com/jayounghoyos/Alturia/pull/35), con 15 commits descriptivos y CI en
  verde. Nada se subió directo a main.
- La integración continua corre en cada PR: formato, lint, typecheck, build, migraciones,
  pruebas unitarias y e2e del API, y pruebas, lint y build del widget y del panel.
- Se activó TypeScript estricto en el API y reglas de lint más exigentes en los frontends.
- pnpm dev levanta todo el sistema local con un comando.

---

## 2. Backlog y trazabilidad

### 2.1 Estado del backlog al cierre del Sprint 3

| Estado | Historias |
| --- | --- |
| Terminadas | HU-01, HU-02, HU-03, HU-05, HU-06, HU-07, HU-08, HU-14, HU-15, HU-16, HU-17, HU-18, HU-19, HU-20, HU-21, HU-22 y el bug #30 |
| Backlog del Sprint 4 | HU-04, HU-09, HU-10, HU-11, HU-12, HU-13, HU-23, HU-24, HU-25 y HU-26 |

<img width="1919" height="889" alt="image" src="https://github.com/user-attachments/assets/e7ea79c5-296f-4292-b343-819bcf2822c3" />

### 2.2 Casos de prueba diseñados y ejecutados

Los casos marcados como automatizados se ejecutan en cada PR; los manuales se ejecutan sobre la
aplicación desplegada.

| ID | Historia | Caso | Tipo | Resultado |
| --- | --- | --- | --- | --- |
| CP-HU08-01 | HU-08 | Dada una sesión con cupos, cuando el usuario completa sus datos y acepta, debe ver la tarjeta con código de reserva | Manual | Pasa: código ALT-Y7RX4Z. La fecha ofrecida (25 de agosto) ya había pasado |
| CP-HU08-02 | HU-08 | Dada una sesión sin cupos, cuando intenta reservar, no debe confirmarse la cita | Automatizado | Pasa |
| CP-HU14-01 | HU-14 | Dado el menú, cuando elige Preguntas frecuentes, debe ver las preguntas rápidas del cliente | Manual | Falló en la sesión: la pregunta libre recibió el mensaje de respaldo. Corregido el mismo día |
| CP-HU14-02 | HU-14 | Dado un documento en Conocimiento, cuando se pregunta por su contenido, el asistente debe recibirlo en su contexto | Automatizado | Pasa |
| CP-HU14-03 | HU-14 | Dado que el modelo no responde, el chat debe mostrar un mensaje amable y ofrecer un asesor | Automatizado | Pasa |
| CP-HU16-01 | HU-16 | Dado un caso escalado, cuando el asesor abre la bandeja, debe verlo con la conversación y el contacto | Manual | Pasa. El caso llegó sin datos de contacto |
| CP-HU16-02 | HU-16 | Cuando el asesor responde, el visitante debe ver la respuesta en el chat | Manual | Pasa |
| CP-HU16-03 | HU-16 | Cuando el asesor marca el caso como resuelto, debe salir de la bandeja | Automatizado | Pasa |
| CP-HU19-01 | HU-19 | La consulta por cédula debe responder en menos de 2 s | Manual | Pasa (0,31 a 0,40 s en producción) |
| CP-HU20-01 | HU-20 | La consulta no debe incluir datos médicos ni personales | Automatizado | Pasa |
| CP-HU20-02 | HU-20 | Sin sesión, los endpoints del panel deben responder 401 | Automatizado | Pasa |
| CP-HU21-01 | HU-21 | Cuando el cliente cambia el color en Apariencia, la vista previa debe cambiar antes de guardar | Manual | Pasa |
| CP-HU21-02 | HU-21 | Cuando guarda, el widget de su sitio debe mostrar el nuevo color y nombre | Manual | Pasa |
| CP-HU21-03 | HU-21 | Un archivo que no es imagen o pesa más de 100 KB debe rechazarse como logo | Automatizado | Pasa |
| CP-HU22-01 | HU-22 | El admin de Café Ladera no debe ver ni responder casos de Asis Altura | Automatizado | Pasa |
| CP-HU22-02 | HU-22 | El asistente de un cliente no debe recibir el conocimiento de otro | Automatizado | Pasa |
| CP-HU22-03 | HU-22 | Un cliente sin agendamiento no debe exponer los cursos de Asis Altura | Automatizado | Pasa |
| CP-BUG30-01 | Bug #30 | Al consultar la cédula 1234567890, la tarjeta debe decir el tipo de vencimiento | Manual | Pasa: muestra "Certificado de curso" y "Examen médico ocupacional" |

Evidencia de la ejecución con el cliente (11 de noviembre de 2026):

| Caso | Pantallazo |
| --- | --- |
| CP-HU21-01 | Apariencia con el ícono y el color nuevos guardados (9:49 p. m.) |
| CP-HU21-02 y CP-BUG30-01 | Widget del sitio con la marca nueva y la consulta por cédula (9:50 p. m.) |
| CP-HU08-01 | Elección del curso y la fecha (9:51 p. m.) y código de reserva ALT-Y7RX4Z (9:52 p. m.) |
| CP-HU14-01 | Conversación con la respuesta de respaldo a "que precio tiene" (9:52 p. m.) |
| CP-HU16-01 | Bandeja de escalamientos con el caso abierto (9:52 p. m.) |
| CP-HU16-02 | Respuesta del asesor en el panel (9:53 p. m.) y en el chat (9:53 y 9:54 p. m.) |

### 2.3 Trazabilidad

| Historia | Criterios | Casos | Errores encontrados |
| --- | --- | --- | --- |
| HU-08 | 3 | CP-HU08-01, 02 | Ofrece fechas de curso que ya pasaron |
| HU-14 | 4 | CP-HU14-01, 02, 03 | La IA no respondió en la sesión (modelo gratuito saturado); corregido |
| HU-16 | 4 | CP-HU16-01, 02, 03 | Un mismo visitante abrió varios casos, sin datos de contacto |
| HU-19 | 3 | CP-HU19-01 | Documentación pendiente (HU-25) |
| HU-20 | 5 | CP-HU20-01, 02 | Disponibilidad pendiente (HU-26) |
| HU-21 | 3 | CP-HU21-01, 02, 03 | Ninguno |
| HU-22 | 1 | CP-HU22-01, 02, 03 | Ninguno |
| HU-01 | 2 | CP-BUG30-01 | Bug #30, cerrado |

---

## 3. Caso de negocio — versión final

### 3.1 Estado de las secciones

| Sección | Sprint | Estado |
| --- | --- | --- |
| 1. Descripción del negocio | Sprint 1 | Sin cambios: desde el Sprint 1 describe AlturiaBot como SaaS para varias empresas; el Sprint 3 lo hace realidad en el producto |
| 2. Análisis del mercado | Sprint 1 | Sin cambios |
| 3. Producto o servicio | Sprint 1 | Sin cambios en el texto; la configuración por cliente y el panel se describen en la sección 1 de esta página |
| 4. Finanzas | Sprint 2 | Sin cambios en las cifras; se confirma el costo variable con la cuota agotada del modelo |
| 5. Riesgos | Sprint 2 | Se agrega R11 (abajo) |
| 6. Viabilidad del proyecto | Sprint 3 | Nueva (abajo) |

**R11 · Agotamiento de la cuota gratuita del modelo de lenguaje.** Probabilidad: seguro (ya
ocurrió). Impacto: moderado. Responsable: Tech Lead. Mitigación aplicada: el chat responde con
un mensaje amable y ofrece un asesor en lugar de fallar. Mitigación pendiente: créditos de pago
antes de operar con clientes reales.

### 3.2 Sección 6. Viabilidad del proyecto

#### Viabilidad técnica

| Criterio | Evidencia | Valoración |
| --- | --- | --- |
| El producto funciona de punta a punta | Desplegado y accesible desde internet: widget, panel y API | Viable |
| Sirve a varios clientes con un solo despliegue | Un mismo widget y un mismo API atienden a Asis Altura y a Café Ladera, con datos aislados | Viable |
| Rendimiento | Consulta por cédula en 0,3 a 0,4 s, bajo el requisito de 2 s | Viable |
| Calidad | 89 pruebas automáticas en cada PR; 90,5 % de líneas del API cubiertas por e2e | Viable |
| Integración en el sitio del cliente | Una línea de script; probado sobre un sitio externo. El sitio de Asis Altura usa AngularJS y se integra igual | Viable |
| Dependencias externas | Modelo de lenguaje con cuota gratuita limitada; hosting gratuito que se duerme | Viable con plan pago |

El sistema no requiere tecnología que el equipo no domine ni infraestructura propia. Los dos
límites técnicos encontrados (cuota del modelo y servidor que se duerme) se resuelven pagando
planes que ya están presupuestados en la sección 4.

#### Viabilidad operativa

| Actividad | Quién la hace | Cómo | Valoración |
| --- | --- | --- | --- |
| Instalar el chat en el sitio | El cliente | Pega una línea que copia desde Apariencia | Viable |
| Personalizar el asistente | El cliente | Página Apariencia, sin conocimientos técnicos, con vista previa | Viable |
| Mantener la información del asistente | El cliente | Sube documentos en Conocimiento y ve cuánto espacio usa | Viable |
| Atender casos escalados | Asesores del cliente | Bandeja de Escalamientos | Viable |
| Dar de alta clientes y asesores | Equipo de AlturiaBot | Hoy desde la base de datos | Viable con mejora (invitaciones, Sprint 4) |
| Desplegar nuevas versiones | Equipo de AlturiaBot | Automático al aprobar un PR | Viable |
| Capacitar al cliente | Equipo de AlturiaBot | Manual de usuario y sesión de entrega | Viable |

La operación diaria queda en manos del cliente y no depende del equipo técnico. El único paso
manual es crear la cuenta de un cliente nuevo, que se resuelve con las invitaciones del Sprint 4.

#### Viabilidad económica (costo-beneficio)

Según la sección 4 (Sprint 2):

| Indicador | Valor |
| --- | --- |
| Inversión inicial | $32.400.000 |
| Margen operativo del año 1 | 28,4 % |
| Punto de equilibrio operativo | Mes 5 |
| Recuperación de la inversión | Mes 12 |
| ROI del año 1 | 33,3 % |

El Sprint 3 refuerza estas cifras: un solo despliegue atiende a todos los clientes, así que cada
cliente nuevo agrega costo variable (modelo de lenguaje y almacenamiento, estimado en $55.000 al
mes) pero no infraestructura nueva. La cuota agotada del modelo confirma que ese costo variable
es real y debe pagarse desde el primer cliente de producción, tal como estaba presupuestado.

#### Conclusión

El proyecto es **viable técnica, operativa y económicamente, con tres condiciones**:

1. Pasar el modelo de lenguaje y el servidor del API a planes de pago antes de operar con
   clientes reales. El costo ya está en el presupuesto de operación.
2. Completar invitaciones y roles (Sprint 4) para que el alta de asesores no dependa del equipo
   técnico.
3. Recibir de Asis Altura su base real de certificados para reemplazar los datos simulados.

Con esas condiciones, el modelo SaaS se sostiene: el margen del primer año es positivo, la
inversión se recupera en el mes 12 y cada cliente nuevo se suma sin trabajo de desarrollo, solo
con su configuración en el panel.

---

## 4. Resultados de las pruebas de usabilidad

Se aplicó una versión reducida del [protocolo de pruebas de usabilidad del Sprint 2](https://github.com/jayounghoyos/Alturia/wiki/Sprint-2-%E2%80%94-AlturiaBot-%C2%B7-MVP-Versi%C3%B3n-2#5-protocolo-de-pruebas-de-usabilidad)
con un participante, el dueño de Asis Altura, en la reunión del 11 de noviembre de 2026, el día
en que el cliente pudo reunirse con el equipo. Las tareas, hipótesis y preguntas son las del
protocolo; con un solo participante los resultados orientan, pero no son concluyentes.

### 4.1 Proceso

| Dato | Valor |
| --- | --- |
| Fechas de las sesiones | 11 de noviembre de 2026, de 9:45 p. m. a 10:01 p. m. |
| Lugar o medio | Videollamada por Google Meet; el dueño de Asis Altura estuvo junto a Diego Mesa |
| Dispositivo y navegador | Portátil con Windows y navegador de escritorio, con pantalla compartida |
| Versión probada | Producción, sitio de ejemplo https://portafolio-web-nine-lyart.vercel.app/ |
| Moderador | Diego Mesa |
| Observador que registró tiempos | Juan Andrés Young Hoyos (tiempos aproximados por la hora de los pantallazos) |
| Grabaciones | [Video de la reunión](https://youtu.be/5CGGdAPX8Io) |

**Guion aplicado en cada sesión (protocolo, sección 5.5):**

| Paso del protocolo | Se cumplió |
| :-- | :-: |
| Explicar que se evalúa el producto, no a la persona | Sí |
| No revelar el camino esperado | Parcial: el equipo guió la navegación en la pantalla compartida |
| Solicitar consentimiento para la grabación | Sí |
| Usar únicamente datos demo | Sí |

### 4.2 Participantes

| ID | Grupo | Edad | Experiencia con chats | Consentimiento |
| --- | --- | --- | --- | :-: |
| P1 | Dueño de Asis Altura (personal administrativo y empleador) | No se registró | No se registró | Sí |

### 4.3 Resultados por tarea

Éxito: completó la tarea sin ayuda. Tiempo: desde que se lee la tarea hasta ver el resultado.

| Tarea | Éxito (n de 7) | Tiempo promedio | Errores totales | Observación principal |
| --- | :-: | :-: | :-: | --- |
| U-01 Consultar por cédula | 1 de 1 | ≈ 1 min | 0 | Leyó las dos vigencias: curso vencido y examen médico vigente |
| U-02 Leer QR con la cámara | 0 de 1 | — | 2 | La cámara no leyó el código ("No pudimos leer el código QR de la cámara") |
| U-03 Pegar captura del QR | No se aplicó | — | — | — |
| U-04 Subir imagen del QR | 1 de 1 | ≈ 1 min | 0 | Tras fallar la cámara, usó Subir imagen y obtuvo el resultado |
| U-05 QR no registrado | No se aplicó | — | — | — |
| U-06 Certificado vencido | 1 de 1 | ≈ 1 min | 0 | Identificó el vencimiento y usó Agendar reentrenamiento |
| U-07 Sin permiso de cámara | No se aplicó | — | — | — |

Además del protocolo, en la sesión se probó agendar un curso, pedir un asesor y recibir su
respuesta en el chat, y cambiar el ícono y el color del asistente desde Apariencia.

### 4.4 Hipótesis

| Hipótesis | Criterio | Resultado | ¿Se cumple? |
| --- | --- | --- | :-: |
| H1 El usuario encuentra la consulta QR sin ayuda | Tasa de éxito U-02, U-03 y U-04 ≥ 80 % | 1 de 2 métodos probados (50 %): la cámara falló, subir imagen funcionó | No |
| H2 La alternativa por cédula es comprensible | Tasa de éxito U-01 y U-07 ≥ 90 % | U-01: 1 de 1; U-07 no se aplicó | Parcial |
| H3 El resultado de vigencia es entendible | Respuesta correcta a la pregunta posterior ≥ 90 % | Interpretó bien vigente y vencido en las dos consultas | Sí |
| H4 El flujo no genera frustración excesiva | SUS o escala de satisfacción 1–5: promedio ≥ 4 | 4 | Sí |
| H5 La consulta es suficientemente rápida | Tiempo desde inicio hasta resultado; el umbral se fija después del piloto | Cerca de 1 minuto por consulta | Sí |

**Umbral de tiempo fijado tras el piloto (H5):** 60 segundos por consulta, a confirmar con más participantes.

### 4.5 Satisfacción

| Participante | Satisfacción (1 a 5) | Comentario |
| --- | :-: | --- |
| P1 (dueño de Asis Altura) | 4 | — |
| **Promedio** | 4 | |

### 4.6 Respuestas de la entrevista posterior

| Pregunta | Respuestas más repetidas |
| --- | --- |
| ¿Qué esperabas que ocurriera al seleccionar esta opción? | "Que funcionara correctamente" |
| ¿Qué método de consulta te pareció más fácil? | "Las preguntas frecuentes" |
| ¿Entendiste si el certificado estaba vigente o vencido? | "Si, con el verde y rojo  y al ser un resultado muy visible en el chat" |
| ¿Qué hiciste cuando el QR no funcionó? | "probar los otros medios que hay para subirlo" |
| ¿Qué información adicional esperabas ver? | **El cliente nos comentó que esperaba ver una notificacion de mensaje para no tener que estar pendiente de la dashboard todo el tiempo** |
| ¿Qué cambiarías del flujo? | "Que lleguen notificaciones al telefono y de ser posible una app o algo ya que muchas personas no son tant tecnicas y les es dificil estar pendientes del chat" |

### 4.7 Análisis y ajustes

**Conclusión de las pruebas:** el dueño de Asis Altura completó sin ayuda la consulta por cédula,
la consulta por QR subiendo una imagen y el agendamiento, y entendió el estado de cada vigencia.
Se trabó con la cámara, que no leyó el QR, y la IA no respondió la pregunta libre durante la
sesión. Con un solo participante, H3, H4 y H5 se cumplen, H1 no y H2 queda parcial.

| Hallazgo | Severidad | Decisión |
| --- | --- | --- |
| La IA no respondió las preguntas libres (modelo gratuito saturado) | Alta | Aplicado antes de la entrega: modelo nuevo y clave propia del proveedor; responde desde el 11 de noviembre |
| Se ofrecen fechas de curso que ya pasaron (25 de agosto) | Alta | Historia para el Sprint 4: mostrar solo fechas futuras y cargar el calendario real |
| La cámara no leyó el QR; subir la imagen sí funcionó | Media | Historia para el Sprint 4: guía visual de encuadre en el lector |
| Los cursos del demo no coinciden con los reales (reentrenamiento, trabajador autorizado y coordinador) | Media | Historia para el Sprint 4: cargar el catálogo real de Asis Altura |
| Un mismo visitante abrió 4 casos, sin datos de contacto | Media | Historia para el Sprint 4: un caso por visitante (junto a HU-24) y pedir nombre y teléfono al escalar |

Regla usada: los ajustes simples se aplicaron antes de la entrega; los complejos quedan como
historias de un hipotético Sprint 4, junto con estas que ya se identificaron en el desarrollo:

| Historia | Motivo |
| --- | --- |
| HU-23 Invitaciones y roles (dueño y asesor) | Hoy los asesores se crean desde la base de datos y todos tienen los mismos permisos |
| HU-24 Asignación de casos | Dos asesores pueden responder el mismo caso a la vez |
| HU-25 Documentación pública de la API | Criterio pendiente de HU-19 |
| HU-26 Planes de pago para el modelo y el servidor | Cuota gratuita y disponibilidad (HU-20) |

---

## 5. Manual de usuario

El manual está en su propia página para entregarlo al cliente:
**[Manual de Usuario](Manual-de-Usuario)**.

Tiene dos partes, una por cada tipo de usuario:

| Usuario | Qué aprende |
| --- | --- |
| Visitante del sitio | Abrir el chat, consultar un certificado por cédula o QR, agendar un curso, hacer preguntas y pedir un asesor |
| Equipo del cliente | Entrar al panel, atender escalamientos, cargar conocimiento, personalizar el asistente e instalarlo en su sitio |

---

## 6. Despliegue de la aplicación

### 6.1 Dónde corre cada parte

Todo en planes gratuitos de nube pública:

| Servicio | Qué corre | Enlace |
| --- | --- | --- |
| Vercel | Panel del cliente | https://alturia-dashboard.vercel.app/ |
| Vercel | Script del widget | https://alturia-widget.vercel.app/widget.js |
| Render | API NestJS | https://alturia-api.onrender.com/ |
| Neon | PostgreSQL con pgvector | Privado (solo el API se conecta) |
| OpenRouter | Modelo de lenguaje | Externo, por API |

### 6.2 Despliegue automático

```mermaid
flowchart LR
  PR["Pull Request"] --> CI["CI: formato, lint, typecheck,<br/>build y pruebas"]
  CI -->|verde| M["Merge a main"]
  M --> V["Vercel: panel y widget"]
  M --> R["Render: build del API"]
  R --> MIG["Migraciones en Neon"]
  MIG --> SEED["Seed idempotente"]
  SEED --> UP["API nueva en línea"]
```

1. Todo cambio entra por un Pull Request; nada se sube directo a main.
2. La CI de GitHub Actions valida el PR. Si algo falla, no se hace merge.
3. Al hacer merge, Vercel publica el panel y el widget en menos de un minuto.
4. Render construye el API, aplica las migraciones pendientes en Neon, corre el seed y solo
   entonces reemplaza la versión anterior.

### 6.3 Por qué el proceso es mantenible y resistente a errores

| Riesgo | Cómo se controla |
| --- | --- |
| Código roto llega a producción | La CI bloquea el merge |
| Falta una variable de entorno | El API valida todas sus variables al arrancar y el deploy falla con el nombre de la que falta; la versión anterior sigue en línea |
| Una migración falla a mitad de camino | Cada migración corre en una transacción y el build se detiene; la base de datos queda igual |
| La versión anterior se rompe mientras se publica la nueva | Las migraciones son compatibles hacia atrás: las columnas nuevas tienen valor por defecto |
| El seed borra cambios del cliente | El seed solo crea lo que no existe; nunca modifica bots ni admins |
| Escalar a más clientes | No requiere otro despliegue: un cliente nuevo es un registro más en la base de datos |

### 6.4 Montar el sistema desde cero

1. **Neon:** crear un proyecto y copiar la cadena de conexión (termina en sslmode=require).
2. **Render:** New, Blueprint, elegir el repositorio. Render lee render.yaml y pide DATABASE_URL,
   OPENROUTER_API_KEY y SEED_ADMIN_PASSWORD; JWT_SECRET se genera solo.
3. **Vercel, panel:** importar el repositorio con raíz apps/dashboard, activar "Include files
   outside the Root Directory" y definir VITE_API_BASE_URL con la URL de Render.
4. **Vercel, widget:** igual, con raíz apps/widget y la variable VITE_WIDGET_API_BASE_URL.
5. **Sitio del cliente:** pegar antes de cerrar el body la línea que muestra Apariencia en la
   sección Instalación.

El README del repositorio resume lo mismo y enlaza la aplicación desplegada.

---

## 7. Pruebas automáticas de software

### 7.1 Suites

| Suite | Herramienta | Pruebas | Qué cubre |
| --- | --- | :-: | --- |
| API e2e | Jest + Supertest + Testcontainers | 60 | Certificados, QR, citas, chat, escalamientos, conocimiento, bots, aislamiento entre clientes, logo |
| API unitaria | Jest | 1 | Salud del servicio |
| Widget | Vitest + Testing Library | 19 | Contraste del color, lectura del embed, menú por funciones, flujo completo con API simulada |
| Panel | Vitest + Testing Library | 10 | Cliente HTTP, validación de Apariencia, protección de rutas |
| **Total** | | **90** | |

### 7.2 Cobertura

Cobertura del API medida con las pruebas e2e sobre el código de main (sin contar main.ts ni los
archivos de módulos, que solo conectan dependencias):

| Métrica | Sprint 2 | Sprint 3 |
| --- | :-: | :-: |
| Líneas | 85,5 % | 90,5 % |
| Sentencias | 86,2 % | 91,1 % |
| Funciones | 79,5 % | 93,0 % |
| Ramas | 71,6 % | 76,1 % |

### 7.3 Integración continua

La CI corre en cada PR: un trabajo de formato y paquete compartido, uno del API (lint,
typecheck, build, migraciones, unitarias y e2e contra PostgreSQL) y uno por cada frontend (lint,
typecheck, pruebas y build). [Aquí irá la captura de la CI en verde del PR #35]

## CI 
<img width="1919" height="801" alt="image" src="https://github.com/user-attachments/assets/1e3f935f-4680-43af-96f2-8a0b46408cf1" />

## CD 

(este es el CD de la API pero todos los demás tienen una estructura similar de apenas cambie con el commit a main se despliegue correctamente en produccion"

<img width="1919" height="780" alt="image" src="https://github.com/user-attachments/assets/289100dd-103a-4a85-924d-7d758bfdce34" />


---

## 8. Evidencias de ceremonias

| Ceremonia | Fecha | Asistentes | Evidencia |
| --- | --- | --- | --- |
| Sprint review con el cliente y pruebas de usabilidad | 11 de noviembre de 2026 | Dueño de Asis Altura, Diego Mesa y Juan Andrés Young Hoyos | [Video de la reunión](https://youtu.be/5CGGdAPX8Io) |

Fue el día en que el cliente pudo reunirse con el equipo; en la misma sesión se hicieron la
review del sprint y las pruebas de usabilidad.

---

## 9. Actualización de documentos anteriores

| Documento | Cambio |
| --- | --- |
| Caso de negocio, sección 5 | Nuevo riesgo R11 (sección 3.1) |
| README del repositorio | Reescrito: arquitectura, uso local, datos demo, despliegue y enlaces a la aplicación |
| Kanban | Historias del Sprint 3 en Done, HU-21 y HU-22 creadas y cerradas, HU-23 a HU-26 en el backlog del Sprint 4 |

---

## 10. Sustentación

### Para el cliente (pitch de 5 minutos)

1. **El objetivo:** que Asis Altura atienda a trabajadores y empresas sin estar pendiente del
   teléfono.
2. **Lo que ya tienen:** consulta de certificados por cédula o QR, agendamiento, respuestas
   automáticas y paso a un asesor, en su sitio con una sola línea.
3. **Lo nuevo:** el panel donde ellos mismos cambian la imagen del asistente, le enseñan con
   documentos y atienden los casos.
4. **Lo pendiente:** su base real de certificados, https en su sitio para usar la cámara y el
   plan de pago del modelo para producción.

### Para el profesor

| Área | Qué se muestra | Tiempo |
| --- | --- | :-: |
| Desarrollo de código | Demo: un visitante consulta un certificado y pide un asesor; el asesor responde desde el panel; el cliente cambia su color y lo ve en vivo; un segundo cliente con otra marca | 6 min |
| Despliegue | Abrir los enlaces de producción y recorrer el flujo de despliegue automático | 2 min |
| Caso de negocio | Viabilidad técnica, operativa y económica, y sus tres condiciones | 3 min |
| Pruebas de usabilidad | Resultados por tarea, hipótesis y ajustes | 3 min |
| Manual de usuario | Recorrido por el manual mientras se usa la aplicación | 2 min |


# Evidencias de reuniones del equipo de desarrolladores

<img width="1920" height="364" alt="image" src="https://github.com/user-attachments/assets/99b1ff30-502a-408e-a858-6e85c05d4e64" />

<img width="1407" height="979" alt="image" src="https://github.com/user-attachments/assets/125f199a-d498-4263-b816-bb07c985a759" />



# Evidencias Noviembre 2

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a14f8cb5-771b-43d4-b33b-69ee0d09e2d2" />
