<p align="center"><img src="https://skillicons.dev/icons?i=ts,nestjs,react,vite,tailwind,postgres,prisma,pnpm,vercel,githubactions&perline=10" alt="Stack tecnológico" /></p>

<p align="center">
<img src="https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white" alt="NestJS" />
<img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React" />
<img src="https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white" alt="Prisma" />
<img src="https://img.shields.io/badge/Neon-Postgres-00E599?logo=neon&logoColor=black" alt="Neon" />
<img src="https://img.shields.io/badge/Render-API-46E3B7?logo=render&logoColor=black" alt="Render" />
<img src="https://img.shields.io/badge/Vercel-Widget%20%2B%20Dashboard-000000?logo=vercel&logoColor=white" alt="Vercel" />
<img src="https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

> Esta página reúne la entrega del Sprint 2: el avance del producto, el caso
> de negocio actualizado (finanzas y riesgos), la estrategia de pruebas
> automáticas, el protocolo de usabilidad y las evidencias del equipo.

# Video de la demo + REUNION CON CLIENTE: https://youtu.be/T0MJV0kqQTo

## 0. Datos generales de la entrega

| Campo | Información |
| --- | --- |
| Proyecto | AlturiaBot |
| Cliente piloto | Asis Altura |
| Sprint | 2 |
| Fecha de corte | 20/10/2026 |
| Repositorio | [jayounghoyos/Alturia](https://github.com/jayounghoyos/Alturia) |
| Tablero | [Kanban del proyecto](https://github.com/users/jayounghoyos/projects/8) |

### Objetivo del Sprint

Entregar una segunda versión funcional del MVP que permita consultar
certificados por cédula y por código QR, incluyendo lectura desde cámara,
carga de imágenes y pegado de capturas, con una validación centralizada en el
backend y un cálculo confiable de vigencia a partir de `expiresAt`.

### Alcance comprometido

- Consulta pública de certificados por número de cédula.
- Consulta pública de certificados por QR.
- Lectura de QR desde la cámara del navegador.
- Lectura de QR desde PNG, JPG/JPEG o WebP.
- Lectura de un QR pegando una captura con `Ctrl + V`.
- Certificados demo con tokens QR reproducibles.
- Cálculo de `VALID`/`EXPIRED` en tiempo real.
- Pruebas automáticas y validaciones de calidad para el código entregado.
- Protocolo de usabilidad planeado para ejecución en Sprint 3.

### Deudas o límites conocidos

- Los certificados y trabajadores siguen siendo datos simulados; Asis Altura
  todavía no ha entregado su estructura real de certificados o QR.
- El formato real del QR no está confirmado. El MVP usa un token opaco
  (`publicToken`) y deja un parser aislado para adaptarlo después.
- La descarga del PDF del certificado no está incluida en este Sprint.
- La consulta masiva por cédula se deja fuera del alcance de este Sprint, tal
  como se acordó para la iteración actual.
- La ejecución con usuarios finales del protocolo de usabilidad queda para el
  Sprint 3.

---

## Cómo probar la aplicación (demo y evidencias)

> **Antes de empezar:** el API corre en el plan gratuito de Render, que se
> suspende tras 15 minutos sin uso. Abre primero
> [alturia-api.onrender.com](https://alturia-api.onrender.com/) y espera a ver
> `{"status":"ok"}` (puede tardar hasta un minuto); así el chat responde de
> inmediato.

| Componente | Enlace | Quién lo usa |
| --- | --- | --- |
| Chat (widget) insertado en una página de ejemplo | [portafolio-web-nine-lyart.vercel.app](https://portafolio-web-nine-lyart.vercel.app/) | Trabajadores, empleadores y contratistas |
| Panel de administración | [alturia-dashboard.vercel.app](https://alturia-dashboard.vercel.app/) | Asesores de Asis Altura |
| API | [alturia-api.onrender.com](https://alturia-api.onrender.com/) | Widget y panel |

### 1. Abrir el chat en cualquier página

AlturiaBot es un producto **SaaS**: el chat se agrega a cualquier sitio web con
una sola línea, sin tocar el resto de la página. Para la demo lo insertamos en
un portafolio personal, que hace el papel de la página de Asis Altura:

```html
<script src="https://alturia-widget.vercel.app/widget.js" defer></script>
```

El botón del chat aparece en la esquina inferior derecha.

<img width="1267" height="758" alt="Chat insertado en una página de ejemplo" src="https://github.com/user-attachments/assets/71a1c978-1666-474f-ba57-a29576292a26" />

### 2. Consultar certificados y usar el chat

Desde el menú se puede consultar un certificado por cédula o por QR, agendar un
curso y hacer preguntas frecuentes. Datos de prueba:

| Qué probar | Dato | Resultado esperado |
| --- | --- | --- |
| Consulta por cédula, todo vigente | `1036482117` | Curso y examen médico **VIGENTES** |
| Consulta por cédula, curso vencido | `1234567890` | Curso **VENCIDO** (con opción de agendar reentrenamiento) y examen médico vigente |
| Consulta por QR | QR que contenga el texto `demo-worker1-course` | Curso **VIGENTE** |
| QR de un certificado vencido | QR que contenga el texto `demo-worker2-course` | Curso **VENCIDO** |
| QR no registrado | QR con cualquier otro texto | Mensaje: el código no corresponde a un certificado registrado |

El QR se puede leer con la cámara, subiendo una imagen PNG/JPG/WebP o pegando
una captura con `Ctrl + V`. Debe ser un QR **estático de texto**: los QR
"dinámicos" de algunos generadores guardan un enlace de redirección y no el
código del certificado.

<table>
  <tr>
    <th>Menú principal</th>
    <th>Funciones del chat</th>
  </tr>
  <tr>
    <td><img width="330" alt="Menú principal del widget" src="https://github.com/user-attachments/assets/c2d93a9d-2ddd-4c2c-bc11-59bb50c6a67e" /></td>
    <td><img width="330" alt="Funciones del chat" src="https://github.com/user-attachments/assets/9b96a653-cc4e-45e1-b611-ed30aa3b320c" /></td>
  </tr>
</table>

**Evidencias del lector QR**

<table>
  <thead>
    <tr>
      <th width="33%">Desde la cámara</th>
      <th width="33%">Pegando una captura (Ctrl + V)</th>
      <th width="33%">Subiendo una imagen</th>
    </tr>
  </thead>
  <tbody>
    <tr valign="top">
      <td>
        <img width="280" alt="Cámara 1" src="https://github.com/user-attachments/assets/5afb3d69-aac5-4a27-b788-c068e8d4bc1f" style="max-width: 100%; height: auto; margin-bottom: 8px;" />
        <br />
        <img width="280" alt="Cámara 2" src="https://github.com/user-attachments/assets/33bd80d7-8e0d-452c-beca-94b64d428962" style="max-width: 100%; height: auto; margin-bottom: 8px;" />
        <p><small>El mensaje de que no se pudo leer es porque inmediatamente se abre la cámara, este empieza a buscar el QR, pero me demoré unos segundos en ponerlo. Para una futura feature, haremos que ese mensaje no salga inmediatamente sino después de unos segundos de búsqueda de QR.</small></p>
      </td>
      <td>
        <img width="280" alt="Ctrl + V" src="https://github.com/user-attachments/assets/9ae43381-c55a-474e-988d-bbddd7e2fe6d" style="max-width: 100%; height: auto; margin-bottom: 8px;" />
        <p><small>La captura del QR no se muestra dentro del recuadro, podríamos añadir que quede pegada también dentro del widget.</small></p>
      </td>
      <td>
        <img width="280" alt="Subir imagen 1" src="https://github.com/user-attachments/assets/cd772e7f-aee5-4475-a95d-24c1f1c20625" style="max-width: 100%; height: auto; margin-bottom: 8px;" />
        <br />
        <img width="280" alt="Subir imagen 2" src="https://github.com/user-attachments/assets/b50673be-4543-42fd-915d-b7bb747e1aa1" style="max-width: 100%; height: auto; margin-bottom: 8px;" />
        <p><small>Igual que en la captura anterior, sería bueno que la imagen que se sube desde el computador se muestre dentro del recuadro.</small></p>
      </td>
    </tr>
    <tr>
      <th>Certificado vencido (<code>demo-worker2-course</code>)</th>
      <th>QR no registrado</th>
      <th></th>
    </tr>
    <tr valign="top">
      <td>
        <img width="280" alt="Certificado vencido" src="https://github.com/user-attachments/assets/e2485950-2513-447d-88a7-b539188c8f9f" style="max-width: 100%; height: auto;" />
      </td>
      <td>
        <img width="280" alt="QR no registrado" src="https://github.com/user-attachments/assets/759930b6-a9f3-4e26-bbed-b27b4e2af2ad" style="max-width: 100%; height: auto;" />
      </td>
      <td></td>
    </tr>
  </tbody>
</table>

<details>
<summary><b>Evidencia del API en producción</b> (respuestas reales del 24/10/2026)</summary>

```bash
# QR de un certificado vencido
$ curl -X POST https://alturia-api.onrender.com/api/certificates/qr \
    -H 'Content-Type: application/json' -d '{"payload":"demo-worker2-course"}'
{"certificates":[{"expirationType":"COURSE","status":"EXPIRED","expiresAt":"2026-07-17T02:59:04.012Z"}]}

# QR no registrado
$ curl -X POST https://alturia-api.onrender.com/api/certificates/qr \
    -H 'Content-Type: application/json' -d '{"payload":"token-no-registrado"}'
{"message":"No certificate found for this QR code","error":"Not Found","statusCode":404}

# Consulta por cédula: curso vencido y examen médico vigente
$ curl https://alturia-api.onrender.com/api/certificates/1234567890
{"certificates":[{"expirationType":"COURSE","status":"EXPIRED","expiresAt":"2026-07-17T02:59:04.012Z"},{"expirationType":"MEDICAL_EXAM","status":"VALID","expiresAt":"2027-05-13T02:59:04.480Z"}]}
```

La respuesta solo contiene tipo, estado y fecha de vencimiento; nunca el nombre
ni el teléfono del trabajador.
</details>

### 3. Pedir un asesor humano

Si el chat no puede resolver la pregunta, el usuario toca **"Hablar con un
asesor"** o lo escribe (por ejemplo, *"quiero hablar con un asesor"*). Desde ese
momento el bot deja de responder y el caso llega al panel de administración.

### 4. Responder como asesor desde el panel

El asesor entra a [alturia-dashboard.vercel.app](https://alturia-dashboard.vercel.app/)
con la cuenta de administración de la demo, abre el caso en la bandeja de
escalamientos, responde y, al terminar, lo marca como resuelto.

> Las credenciales de la cuenta de demostración las entregamos acá por esta wiki [usuario admin@asisaltura.co y clave 12345@@54321]
> Para efectos prácticos de facilitar la revisión del profe. Obviamente despues de la entrega se elimninan y renuevan las credenciales por buenas prácticas.

<table>
  <tr>
    <th>Inicio de sesión</th>
    <th>Bandeja de escalamientos</th>
  </tr>
  <tr>
    <td><img width="480" alt="Inicio de sesión del panel" src="https://github.com/user-attachments/assets/1f549d21-99a8-49b3-aa63-c8645d1b9d2a" /></td>
    <td><img width="480" alt="Bandeja de escalamientos" src="https://github.com/user-attachments/assets/aa77f342-597d-4f2a-b272-9e458eda1215" /></td>
  </tr>
</table>

<img width="1322" height="924" alt="Conversación del caso escalado" src="https://github.com/user-attachments/assets/4d75c7f6-7048-4771-85cb-93c3cc541e16" />

### 5. Ver la respuesta en el chat

La respuesta del asesor aparece en el chat del usuario a los pocos segundos,
sin recargar la página.

<img width="401" height="302" alt="Respuesta del asesor en el chat" src="https://github.com/user-attachments/assets/755452bf-47b0-4bc5-ada9-c28eb583e845" />

---


## 1. Producto software — MVP Versión 2

### 1.1 Arquitectura implementada

| Capa | Implementación |
| --- | --- |
| Widget | React 19 + Vite, empaquetado como un solo `widget.js` embebible (Shadow DOM) |
| Panel de administración | React 19 + Vite + Tailwind |
| Lector QR | `@zxing/browser`, se ejecuta en el navegador |
| API | NestJS 11 |
| Persistencia | PostgreSQL 16 en Neon mediante Prisma |
| Contratos | Esquemas Zod compartidos en `packages/shared` (API, widget y panel) |
| Hosting | API en Render · widget y panel en Vercel |
| IA conversacional (solo FAQ) | Ollama en desarrollo, OpenRouter en producción |

La lectura del QR **no usa IA**: el navegador decodifica la imagen y el backend
valida el token contra la base de datos. Así funciona la consulta por QR:

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant W as Widget (navegador)
    participant A as API NestJS
    participant D as PostgreSQL (Neon)
    U->>W: Cámara, imagen o captura pegada
    W->>W: @zxing/browser decodifica el QR
    W->>A: POST /api/certificates/qr con el texto del QR
    A->>A: Extrae el token (texto, alturia:// o URL)
    A->>D: Busca el certificado por publicToken
    D-->>A: Certificado (o ninguno)
    A->>A: Calcula VIGENTE/VENCIDO desde expiresAt
    A-->>W: Tipo, estado y fecha (o 404)
    W-->>U: Tarjeta del certificado o mensaje amigable
```

### 1.2 Cambios del Sprint 2 en el repositorio

| Cambio | Dónde | Estado |
| --- | --- | --- |
| Lector QR (cámara, captura pegada e imagen), endpoint `POST /api/certificates/qr`, campo `publicToken` y cálculo de vigencia desde `expiresAt` | [Commit 93eb138](https://github.com/jayounghoyos/Alturia/commit/93eb13847bacf13f810e8fb90b5ad75eb31f4096) | En `main` |
| Migraciones y seed aplicados automáticamente a Neon en cada despliegue | [PR #32](https://github.com/jayounghoyos/Alturia/pull/32) | En `main` |
| Base de datos aislada para las pruebas e2e y 30 pruebas automáticas | [PR #33](https://github.com/jayounghoyos/Alturia/pull/33) | En `main`|

Archivos principales:

- [`QrScannerCard.tsx`](https://github.com/jayounghoyos/Alturia/blob/main/apps/widget/src/components/QrScannerCard.tsx): cámara, pegado de capturas y carga de imágenes.
- [`ChatWidget.tsx`](https://github.com/jayounghoyos/Alturia/blob/main/apps/widget/src/ChatWidget.tsx): integración del lector con el flujo del chat.
- [`api.ts`](https://github.com/jayounghoyos/Alturia/blob/main/apps/widget/src/api.ts): llamada al endpoint de consulta por QR.
- [`certificates.controller.ts`](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/src/certificates/certificates.controller.ts): endpoint público `POST /api/certificates/qr`.
- [`certificates.service.ts`](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/src/certificates/certificates.service.ts): extracción del token, búsqueda y cálculo de vigencia.
- [`schema.prisma`](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/prisma/schema.prisma) y [migración](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/prisma/migrations/20261020100000_add_certificate_public_token/migration.sql): campo único `Certificate.publicToken`.
- [`seed.ts`](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/prisma/seed.ts): tokens de los certificados demo.
- [`certificate.schema.ts`](https://github.com/jayounghoyos/Alturia/blob/main/packages/shared/src/schemas/certificate.schema.ts): contrato del payload del QR.

### 1.3 Historias de usuario y criterios de aceptación

> Los identificadores de las HU son los números de los issues del
> [Kanban](https://github.com/users/jayounghoyos/projects/8). En la wiki del Sprint 1 el QR aparecía como HU-02;
> en el tablero es la **HU-03**.

#### [HU-03](https://github.com/jayounghoyos/Alturia/issues/3) — Leer y validar un certificado por QR

**Como** trabajador, empleador o contratista,
**quiero** leer el QR de un certificado con la cámara, una captura pegada o
una imagen del computador,
**para** saber si el certificado registrado está vigente.

| ID | Criterio de aceptación | Estado | Verificación |
| --- | --- | --- | --- |
| CA-03-01 | El widget ofrece la opción de leer un código QR. | Implementado | Manual |
| CA-03-02 | El lector pide la cámara y detecta un QR legible. | Implementado | Manual |
| CA-03-03 | El usuario puede pegar una captura dentro del lector. | Implementado | Manual |
| CA-03-04 | El usuario puede subir PNG, JPG/JPEG o WebP. | Implementado | Manual |
| CA-03-05 | Un token registrado devuelve tipo, estado y fecha de vencimiento. | Implementado | Automática (e2e) |
| CA-03-06 | Un token no registrado muestra un mensaje amigable. | Implementado | Automática (e2e) |
| CA-03-07 | Si no hay permiso de cámara, se ofrece consultar por cédula. | Implementado | Manual |
| CA-03-08 | La cámara se apaga al cerrar el lector o después de leer el código. | Implementado | Manual |
| CA-03-09 | El estado se calcula con `expiresAt`, no con un valor guardado desactualizado. | Implementado | Automática (e2e) |
| CA-03-10 | El QR no contiene datos personales: solo un token opaco. | Implementado | Automática (e2e) |

#### [HU-01](https://github.com/jayounghoyos/Alturia/issues/1), [HU-02](https://github.com/jayounghoyos/Alturia/issues/2) y [HU-05](https://github.com/jayounghoyos/Alturia/issues/5) — Consulta de vigencia por cédula

Se implementaron en el Sprint 1 y se vuelven a verificar en este sprint.

| ID | Criterio de aceptación | Estado | Verificación |
| --- | --- | --- | --- |
| CA-01-01 | Se puede consultar con una cédula válida. | Implementado | Automática (e2e) |
| CA-02-01 | Curso y examen médico se muestran por separado, cada uno con su vigencia. | Implementado | Automática (e2e) |
| CA-05-01 | Una cédula inexistente muestra un mensaje amigable y permite reintentar. | Implementado | Automática (e2e) |
| CA-01-02 | La vigencia se calcula desde `expiresAt`. | Implementado en el Sprint 2 | Automática (e2e) |

---

## 2. Backlog y trazabilidad

El backlog vive en el [Kanban del proyecto](https://github.com/users/jayounghoyos/projects/8). Cada tarjeta es un issue del
repositorio: cuando una tarjeta pasa a *Done*, su issue se cierra
automáticamente, así que el tablero y los issues siempre coinciden.

### 2.1 Estado del backlog al cierre del Sprint 2

| Columna | Historias | Comentario |
| --- | --- | --- |
| **Done** | [HU-01](https://github.com/jayounghoyos/Alturia/issues/1), [HU-02](https://github.com/jayounghoyos/Alturia/issues/2), [HU-03](https://github.com/jayounghoyos/Alturia/issues/3), [HU-05](https://github.com/jayounghoyos/Alturia/issues/5), [HU-06](https://github.com/jayounghoyos/Alturia/issues/6), [HU-07](https://github.com/jayounghoyos/Alturia/issues/7), [HU-15](https://github.com/jayounghoyos/Alturia/issues/15), [HU-17](https://github.com/jayounghoyos/Alturia/issues/17) | Implementadas, desplegadas y con sus criterios de aceptación cumplidos |
| **In review** | [HU-18](https://github.com/jayounghoyos/Alturia/issues/18), [Bug #30](https://github.com/jayounghoyos/Alturia/issues/30) | HU-18 en revisión del equipo. El bug #30 no se pudo reproducir: la tarjeta del certificado sí muestra el tipo de vencimiento; falta confirmarlo y cerrarlo |
| **In progress** | [HU-08](https://github.com/jayounghoyos/Alturia/issues/8), [HU-14](https://github.com/jayounghoyos/Alturia/issues/14), [HU-16](https://github.com/jayounghoyos/Alturia/issues/16) | Parciales: la confirmación de cita no muestra los datos de contacto, el FAQ solo escala por palabras clave y el panel no se actualiza en tiempo real |
| **Ready** | [HU-19](https://github.com/jayounghoyos/Alturia/issues/19), [HU-20](https://github.com/jayounghoyos/Alturia/issues/20) | Casi completas: falta documentar los endpoints y completar los puntos de cifrado y auditoría |
| **Backlog** | [HU-04](https://github.com/jayounghoyos/Alturia/issues/4), [HU-09](https://github.com/jayounghoyos/Alturia/issues/9), [HU-10](https://github.com/jayounghoyos/Alturia/issues/10), [HU-11](https://github.com/jayounghoyos/Alturia/issues/11), [HU-12](https://github.com/jayounghoyos/Alturia/issues/12), [HU-13](https://github.com/jayounghoyos/Alturia/issues/13) | Sin iniciar. HU-04 (PDF) está bloqueada hasta que Asis Altura entregue la plantilla del certificado |

### 2.2 Tareas técnicas del Sprint 2

| ID | Trabajo | HU | Estado | Evidencia |
| --- | --- | --- | --- | --- |
| S2-01 | Agregar la librería y el lector QR | HU-03 | Hecho | [`QrScannerCard.tsx`](https://github.com/jayounghoyos/Alturia/blob/main/apps/widget/src/components/QrScannerCard.tsx) |
| S2-02 | Leer el QR con la cámara | HU-03 | Hecho | [Commit 93eb138](https://github.com/jayounghoyos/Alturia/commit/93eb13847bacf13f810e8fb90b5ad75eb31f4096) |
| S2-03 | Leer el QR pegando una captura | HU-03 | Hecho | [Commit 93eb138](https://github.com/jayounghoyos/Alturia/commit/93eb13847bacf13f810e8fb90b5ad75eb31f4096) |
| S2-04 | Leer el QR desde un PNG/JPG/WebP | HU-03 | Hecho | [Commit 93eb138](https://github.com/jayounghoyos/Alturia/commit/93eb13847bacf13f810e8fb90b5ad75eb31f4096) |
| S2-05 | Crear `publicToken` y su migración | HU-03 | Hecho | [Migración](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/prisma/migrations/20261020100000_add_certificate_public_token/migration.sql) |
| S2-06 | Crear el endpoint `POST /api/certificates/qr` | HU-03 | Hecho | Funcionando en producción (ver [Cómo probar la aplicación](#cómo-probar-la-aplicación-demo-y-evidencias)) |
| S2-07 | Calcular la vigencia desde `expiresAt` | HU-02, HU-03 | Hecho | [`certificates.service.ts`](https://github.com/jayounghoyos/Alturia/blob/main/apps/api/src/certificates/certificates.service.ts) |
| S2-08 | Sembrar los tokens demo en Neon | HU-03 | Hecho | Se aplica en cada despliegue ([PR #32](https://github.com/jayounghoyos/Alturia/pull/32)) |
| S2-09 | Aplicar migraciones y seed a Neon automáticamente | — | Hecho | [PR #32](https://github.com/jayounghoyos/Alturia/pull/32) |
| S2-10 | Base de datos aislada y pruebas e2e (26 pruebas) | HU-01, 02, 03, 05, 06, 07, 14, 15, 16, 17 | Hecho | [PR #33](https://github.com/jayounghoyos/Alturia/pull/33) |
| S2-11 | Protocolo de usabilidad | — | Planeado | Sección 5; se ejecuta en el Sprint 3 |
| S2-12 | Evidencias de ceremonias | — | Hecho | Sección 7 |

### 2.3 Trazabilidad HU → CA → CP → Error

Cada historia del Kanban tiene sus criterios de aceptación (CA) en el issue.
Cada criterio se verifica con un caso de prueba (CP) manual o con una prueba
automática (sección 6). Cuando un caso falla, se abre un issue de tipo bug con
el ID del caso en el título y se enlaza a su historia. Por ejemplo,
[Bug #30 — CP-HU01-02](https://github.com/jayounghoyos/Alturia/issues/30) está enlazado a la HU-01.

---

### 2.4 Casos de prueba diseñados y ejecutados

Esta sección relaciona las historias HU-01, HU-02, HU-03 y HU-05 con sus criterios de aceptación, procedimientos, resultados esperados y evidencias disponibles. Se distingue entre verificaciones automáticas reportadas y evidencias manuales de la demostración; no se atribuyen ejecuciones nuevas.

| ID | HU / CA | Procedimiento y datos | Resultado esperado | Resultado documentado | Evidencia |
| --- | --- | --- | --- | --- | --- |
| CP-HU01-01 | HU-01 / CA-01-01 | Consultar la cédula demo `1036482117`. | Recuperar los certificados asociados. | La wiki reporta la consulta válida cubierta por pruebas automáticas. | `AT-CED-01`, secciones 6.2 y 6.4; datos demo de «Cómo probar la aplicación». |
| CP-HU02-01 | HU-02 / CA-02-01 | Consultar `1234567890`. | Mostrar curso vencido y examen médico vigente por separado. | Respuesta del API en producción registrada el 24/10/2026 con estados `EXPIRED` y `VALID`. | «Cómo probar la aplicación» → «Evidencia del API en producción». |
| CP-HU05-01 | HU-05 / CA-05-01 | Consultar una cédula inexistente. | Informar que no hay certificados y permitir un nuevo intento. | La wiki reporta prueba automática de respuesta no encontrada; no aporta aquí una captura individual del reintento. | `AT-CED-02`, secciones 6.2 y 6.4. |
| CP-HU03-01 | HU-03 / CA-03-05 | Consultar el QR `demo-worker1-course`. | Devolver certificado vigente con tipo, estado y vencimiento. | Caso automático reportado como implementado y ejecutado. | `AT-QR-01`, secciones 6.2 y 6.4. |
| CP-HU03-02 | HU-03 / CA-03-06 | Consultar el QR `token-no-registrado`. | Indicar que el código no está registrado. | El API respondió HTTP 404 en la evidencia del 24/10/2026; la wiki también presenta captura del widget. | «Evidencia del API en producción» y «Evidencias del lector QR»; `AT-QR-02`. |
| CP-HU03-03 | HU-03 / CA-03-02 | Abrir lector, permitir cámara y enfocar un QR legible. | Detectar el QR y consultar el certificado. | Hay capturas manuales de la función; se documenta un mensaje prematuro de lectura fallida como mejora pendiente. | «Evidencias del lector QR» → «Desde la cámara». |
| CP-HU03-04 | HU-03 / CA-03-03 | Pegar captura de QR con `Ctrl + V`. | Leer el código y mostrar la consulta. | Hay captura manual; se señala que la imagen pegada no se visualiza en el recuadro. | «Evidencias del lector QR» → «Pegando una captura». |
| CP-HU03-05 | HU-03 / CA-03-04 | Subir imagen con QR desde el equipo. | Leer el código contenido en el archivo. | Hay capturas manuales; se señala que la imagen cargada no se visualiza en el recuadro. | «Evidencias del lector QR» → «Subiendo una imagen». |
| CP-HU03-06 | HU-03 / CA-03-09 | Validar fechas futuras y pasadas con estado almacenado contradictorio. | Calcular `VALID` o `EXPIRED` desde `expiresAt`. | Casos automáticos reportados como implementados y ejecutados. | `AT-QR-06` y `AT-QR-07`, secciones 6.2 y 6.4. |
| CP-HU03-07 | HU-03 / CA-03-05 | Consultar el QR `demo-worker2-course`. | Mostrar curso vencido. | Respuesta del API en producción del 24/10/2026 con estado `EXPIRED`; captura del widget disponible. | «Evidencia del API en producción» y «Evidencias del lector QR». |

**Resumen y observaciones:**

- La sección 6.4 registra **5 suites y 30 pruebas E2E aprobadas**, además de validaciones de compilación, lint y formato.
- Las evidencias manuales del lector QR corresponden a cámara, captura pegada y carga de imagen; no equivalen a una prueba formal de usabilidad con participantes.
- Se identificaron mejoras de interfaz: retrasar el mensaje inicial de QR no leído y mostrar dentro del recuadro la imagen pegada o subida.
- La ejecución del protocolo de usabilidad con usuarios finales está prevista para el Sprint 3.
- La sección 6 concentra la estrategia, los identificadores de pruebas automáticas, el resultado de CI y los porcentajes de cobertura.

---

## 3. Caso de negocio — Sección 4: Finanzas

> **Cifras en pesos colombianos (COP).** Esta proyección representa el caso de
> negocio de AlturiaBot como un SaaS B2B y no constituye una factura ni una
> cotización contractual. Cuando se usa trabajo del equipo, se registra su
> valor económico aunque no exista un desembolso de caja. Los servicios con
> plan gratuito se presentan como costo de caja `$0` para el MVP, pero deben
> revisarse antes de pasar a producción.

### 3.1 Presupuesto de pre-operación

| Rubro | Unidad | Costo unitario (COP) | Cantidad | Subtotal (COP) | Fuente/observación |
| --- | --- | ---: | ---: | ---: | --- |
| Personal de desarrollo | paquete MVP | 14.000.000 | 1 | 14.000.000 | Equivalente económico de arquitectura, API, frontend, BD e integración |
| Personal de pruebas y documentación | paquete MVP | 6.000.000 | 1 | 6.000.000 | Pruebas, evidencias, documentación y preparación de entrega |
| Equipos de cómputo | equipo | 4.500.000 | 2 | 9.000.000 | Portátiles de desarrollo; costo de compra inicial |
| Infraestructura y herramientas de preparación | paquete | 1.400.000 | 1 | 1.400.000 | Servidores, BD, almacenamiento y créditos de IA previstos |
| Marketing y prospección inicial | paquete | 2.000.000 | 1 | 2.000.000 | Identidad visual, landing comercial y prospección B2B |
| Librería `@zxing/browser` | licencia | 0 | 1 | 0 | Dependencia open source |
| **TOTAL INVERSIÓN INICIAL** |  |  |  | **32.400.000** |  |

### 3.2 Presupuesto de operación — costos fijos

| Rubro | Valor mensual (COP) | Observación |
| --- | ---: | --- |
| Personal de soporte y mantenimiento | 5.000.000 | Atención de incidencias, ajustes y actualización de conocimiento |
| Administración y gestión comercial | 2.000.000 | Seguimiento de clientes, facturación y prospección |
| Operación mínima de plataforma | 1.200.000 | Reserva para pasar de planes demo a planes productivos |
| **TOTAL FIJO BASE** | **8.200.000** | Presupuesto mensual de referencia |

La operación mínima puede costar menos durante el piloto porque Neon,
Render y Vercel tienen servicios en plan demo. Se conserva una reserva de
`$1.200.000` mensuales para no confundir el costo promocional actual con el
costo sostenible del producto. El dominio, si se compra, se incluye dentro de
la operación mínima; no se duplica como un rubro adicional.

El valor variable es un promedio de referencia: la proyección mensual también
contempla costos de activación, soporte y crecimiento que no aumentan de forma
perfectamente lineal con el número de clientes.

### 3.3 Presupuesto de operación — costos variables

| Rubro | Valor por unidad/cliente (COP) | Observación |
| --- | ---: | --- |
| Consumo incremental de plataforma, LLM y almacenamiento | 55.000 | Promedio redondeado por cliente activo/mes; depende de consultas y documentos |
| Soporte incremental | Incluido en la reserva | Se activa cuando el volumen exige horas adicionales |
| Mensajería/WhatsApp | No incluido | Canal futuro; se cotiza cuando salga del alcance del MVP |
| **TOTAL VARIABLE DE REFERENCIA** | **55.000** | Valor usado para validar la proyección; no reemplaza la factura del proveedor |

### 3.4 Proyección financiera del primer año

La proyección usa un precio mensual promedio decreciente por cliente a medida
que aumenta el número de clientes y se ofrecen planes B2B. El ingreso no se
interpreta como una tarifa única obligatoria: es una meta comercial agregada.

| Periodo | Clientes B2B al cierre | Ingresos (COP) | Egresos (COP) | Resultado operativo (COP) |
| --- | ---: | ---: | ---: | ---: |
| Meses 1–3 | 4 | 9.500.000 | 25.600.000 | -16.100.000 |
| Meses 4–6 | 12 | 25.500.000 | 26.100.000 | -600.000 |
| Meses 7–9 | 23 | 45.000.000 | 27.300.000 | 17.700.000 |
| Meses 10–12 | 38 | 72.000.000 | 29.800.000 | 42.200.000 |
| **TOTAL AÑO 1** | **38** | **152.000.000** | **108.800.000** | **43.200.000** |

> Los subtotales por trimestre se calculan sumando los doce valores mensuales
> del documento fuente; por eso el resultado anual coincide con la proyección
> original.

### 3.5 Indicadores de viabilidad

| Indicador | Resultado | Interpretación |
| --- | ---: | --- |
| Margen operativo del año 1 | 28,4% | `$43.200.000 / $152.000.000`; margen antes de impuestos |
| Recuperación de la inversión inicial | Mes 12 | El acumulado operativo supera los `$32.400.000` al cierre del primer año |
| Resultado después de recuperar la inversión | 10.800.000 | `$43.200.000 - $32.400.000` |
| ROI sobre la inversión inicial | 33,3% | `$10.800.000 / $32.400.000` |
| Punto de equilibrio operativo | Mes 5 | Desde el mes 5 los ingresos mensuales superan los egresos |

### 3.6 Supuestos, sensibilidad y decisión

- La inversión inicial se realiza antes del lanzamiento y se deprecia o
  amortiza internamente para efectos de análisis; no se incluyen impuestos,
  comisiones de pasarela, cartera ni costos legales no presupuestados.
- Los egresos mensuales usados son `$8.500.000`, `$8.500.000`,
  `$8.600.000`, `$8.600.000`, `$8.700.000`, `$8.800.000`, `$8.900.000`,
  `$9.100.000`, `$9.300.000`, `$9.600.000`, `$9.900.000` y `$10.300.000`,
  tal como aparecen en la proyección fuente.
- En un escenario conservador con ingresos 20% menores, el año cerraría con
  aproximadamente `$12.800.000` de resultado operativo y no recuperaría toda
  la inversión inicial. Por tanto, la prioridad comercial es alcanzar al menos
  el ritmo de adquisición previsto y controlar el costo de soporte.
- En un escenario favorable con ingresos 20% mayores, el resultado operativo
  sería aproximadamente `$73.600.000`, antes de impuestos y sin modificar los
  egresos proyectados.

**Decisión:** el proyecto es financieramente viable como piloto SaaS si se
mantiene el costo inicial cercano a `$32.400.000`, se alcanza el objetivo de
38 clientes B2B al cierre del primer año y se reemplazan gradualmente los
planes gratuitos por infraestructura productiva incluida en el precio. Antes
de una comercialización formal se deben cotizar los servicios reales y
reemplazar esta proyección por datos de facturación y consumo.

---
## 4. Caso de negocio — Sección 5: Riesgos

### 4.1 Inventario de riesgos

| Código | Riesgo | Probabilidad | Impacto | Nivel | Responsable | Mitigación |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Asis Altura no entrega el formato real del QR o los datos reales. | Muy probable | Crítico | Moderado | Tech Lead | Mantener token opaco demo y parser aislado; solicitar muestra anonimizada. |
| R2 | Neon o Render entra en suspensión y genera demora en la primera consulta. | Muy probable | Moderado | Moderado | Tech Lead | Hacer warm-up antes de la demo y documentar cold start. |
| R3 | El navegador bloquea la cámara o el usuario no concede permisos. | Posible | Moderado | Moderado | Tech Lead | Permitir pegar captura, subir imagen y consultar por cédula. |
| R4 | La imagen está borrosa o no contiene un QR legible. | Posible | Moderado | Moderado | Tech Lead | Mostrar error claro y ofrecer alternativas. |
| R5 | `expiresAt` y el estado histórico se contradicen. | Posible | Crítico | Moderado | Tech Lead | Calcular siempre el estado en backend desde `expiresAt`. |
| R6 | Datos demo se mezclan con datos reales en Neon. | Poco probable | Crítico | Moderado | Product Owner | El seed solo crea o actualiza registros demo con identificadores fijos y nunca borra datos; antes de cargar datos reales se desactiva el seed demo en producción. |
| R7 | Se exponen datos personales en una respuesta pública. | Poco probable | Crítico | Moderado | Tech Lead | Devolver únicamente tipo, estado y fecha; revisar contratos. |
| R8 | El proveedor LLM gratuito cambia o deja de estar disponible. | Muy probable | Moderado | Moderado | Tech Lead | Mantener proveedores intercambiables y configurar modelo por variable de entorno. |
| R9 | La cobertura automática no cubre errores del QR. | Posible | Moderado | Moderado | Tech Lead | Happy path y flujo alternativo por funcionalidad (26 pruebas e2e, [PR #33](https://github.com/jayounghoyos/Alturia/pull/33)), ejecutadas en cada Pull Request. |
| R10 | Falta evidencia de ceremonias o pruebas para la rúbrica. | Posible | Crítico | Moderado | Scrum Master | Guardar actas, fotos, grabaciones y links en la carpeta de evidencias. |

### 4.2 Matriz de probabilidad e impacto

Cada riesgo del inventario está ubicado en su celda; los niveles son los de la
matriz del documento maestro.

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
| --- | :-: | :-: | :-: | :-: | :-: |
| **Seguro** | $\color{#7CB342}\textbf{Bajo}$ | $\color{#B8860B}\textbf{Moderado}$ | $\color{#E67E22}\textbf{Alto}$ | $\color{#D32F2F}\textbf{Extremo}$ | $\color{#D32F2F}\textbf{Extremo}$ |
| **Muy probable** | $\color{#2E7D32}\textbf{Mínimo}$ | $\color{#7CB342}\textbf{Bajo}$ | $\color{#B8860B}\textbf{Moderado}$<br>R2 · R8 | $\color{#B8860B}\textbf{Moderado}$<br>R1 | $\color{#D32F2F}\textbf{Extremo}$ |
| **Posible** | $\color{#2E7D32}\textbf{Mínimo}$ | $\color{#7CB342}\textbf{Bajo}$ | $\color{#B8860B}\textbf{Moderado}$<br>R3 · R4 · R9 | $\color{#B8860B}\textbf{Moderado}$<br>R5 · R10 | $\color{#E67E22}\textbf{Alto}$ |
| **Poco probable** | $\color{#2E7D32}\textbf{Mínimo}$ | $\color{#7CB342}\textbf{Bajo}$ | $\color{#7CB342}\textbf{Bajo}$ | $\color{#B8860B}\textbf{Moderado}$<br>R6 · R7 | $\color{#E67E22}\textbf{Alto}$ |
| **Raro** | $\color{#2E7D32}\textbf{Mínimo}$ | $\color{#2E7D32}\textbf{Mínimo}$ | $\color{#7CB342}\textbf{Bajo}$ | $\color{#B8860B}\textbf{Moderado}$ | $\color{#E67E22}\textbf{Alto}$ |

### 4.3 Matriz RACI

| Actividad de gestión de riesgos | Sebastian Andres Medina Cabezas<br>Backend developer | Juan Andrés Young Hoyos<br>Full-Stack Developer | Daniel Urbano Viana Polo<br>Tester | Diego Mesa<br>Front-end/software architect |
| --- | --- | --- | --- | --- |
| Identificar riesgos | C | C | R | A |
| Priorizar riesgos | C | R | C | A |
| Decidir alcance del MVP | C | A | I | R |
| Implementar mitigaciones técnicas | R | R | C | A |
| Validar información real del QR | R | A | C | C |
| Ejecutar pruebas automáticas | C | C | A/R | C |
| Ejecutar pruebas de usabilidad | I | A | R | C |
| Aprobar resultado de la demo | I | A | C | R |

**Convenciones:** R = Responsible (responsable de ejecutar), A = Accountable
(responsable final), C = Consulted (consultado), I = Informed (informado).

---

## 5. Protocolo de pruebas de usabilidad

### 5.1 Objetivo

Evaluar si un trabajador o empleador puede verificar un certificado de forma
autónoma, usando cédula, cámara, captura pegada o imagen cargada, entendiendo
correctamente el resultado de vigencia y sabiendo qué hacer cuando la consulta
falla.

### 5.2 Participantes

| Grupo | Cantidad objetivo | Perfil |
| --- | ---: | --- |
| Trabajadores | 3 | Personas que consultarían su propia certificación |
| Empleadores/contratistas | 3 | Personas que verificarían un trabajador |
| Personal administrativo | 1–2 | Personas que conocen el proceso actual |

### 5.3 Tareas

| ID | Tarea para el participante | Éxito esperado |
| --- | --- | --- |
| U-01 | Consultar un certificado usando una cédula demo válida. | Encuentra el menú, escribe la cédula e interpreta estado y fecha. |
| U-02 | Leer un QR válido desde la cámara. | Concede permiso, enfoca el QR y llega al resultado. |
| U-03 | Pegar una captura de QR con `Ctrl + V`. | Pega la imagen y obtiene el resultado sin usar cámara. |
| U-04 | Subir un archivo PNG/JPG con QR. | Selecciona la imagen correcta y obtiene el resultado. |
| U-05 | Consultar un QR no registrado. | Comprende que no está registrado y no interpreta el error como certificado válido. |
| U-06 | Consultar un certificado vencido. | Identifica que está vencido y reconoce la acción de renovación. |
| U-07 | Continuar sin conceder permiso de cámara. | Encuentra y usa la alternativa de cédula. |

### 5.4 Hipótesis y métricas

| Hipótesis | Métrica | Criterio objetivo |
| --- | --- | --- |
| H1: El usuario encuentra la consulta QR sin ayuda. | Tasa de éxito U-02/U-03/U-04 | ≥ 80% |
| H2: La alternativa por cédula es comprensible. | Tasa de éxito U-01/U-07 | ≥ 90% |
| H3: El resultado de vigencia es entendible. | Respuesta correcta a pregunta posterior | ≥ 90% |
| H4: El flujo no genera frustración excesiva. | SUS o escala de satisfacción 1–5 | Promedio ≥ 4 |
| H5: La consulta es suficientemente rápida. | Tiempo desde inicio hasta resultado | Medir; fijar umbral después del piloto |

### 5.5 Guion y preguntas

Antes de la prueba:

- Explicar que se evalúa el producto, no a la persona.
- No revelar el camino esperado.
- Solicitar consentimiento para grabación, si aplica.
- Usar únicamente datos demo.

Preguntas posteriores:

1. ¿Qué esperabas que ocurriera al seleccionar esta opción?
2. ¿Qué método de consulta te pareció más fácil?
3. ¿Entendiste si el certificado estaba vigente o vencido?
4. ¿Qué hiciste cuando el QR no funcionó?
5. ¿Qué información adicional esperabas ver?
6. ¿Qué cambiarías del flujo?

---

## 6. Pruebas automáticas de software

### 6.1 Estrategia

Las pruebas automáticas deben cubrir como mínimo un camino exitoso y uno
alternativo por cada funcionalidad entregada. Las pruebas manuales y de
usabilidad complementan estas pruebas, especialmente para cámara, pegado y
comprensión de la interfaz.

| Funcionalidad | Tipo | Pruebas requeridas | Justificación |
| --- | --- | --- | --- |
| Consulta por cédula | Unit/integración | Cédula válida; trabajador inexistente | Verifica contrato público y regresión de HU-01. |
| Consulta por QR | Unit/integración | Token válido; token inexistente/formato inválido | Verifica parser, búsqueda y respuesta segura. |
| Vigencia | Unit | `expiresAt` futuro; `expiresAt` pasado | Evita confiar en `status` desactualizado. |
| Parser QR | Unit | Token plano; URL/`alturia://`; payload inválido | Permite adaptar formatos futuros sin cambiar la UI. |
| Lector de imagen | Manual/E2E | PNG válido; imagen sin QR | Requiere APIs de navegador y evidencia visual. |
| Fallback de cámara | Manual/E2E | Permiso concedido; permiso denegado | Comprueba alternativa por cédula. |
| CI y compilación | Integración | API build; widget build; lint | Evita fusionar cambios que rompan el monorepo. |

### 6.2 Casos automáticos mínimos para completar

| ID | Caso | Tipo | Estado |
| --- | --- | --- | --- |
| AT-QR-01 | Devuelve un certificado válido para `demo-worker1-course`. | Unit/integración | Implementado |
| AT-QR-02 | Devuelve `null` para `token-no-registrado`. | Unit/integración | Implementado |
| AT-QR-03 | Acepta `alturia://certificate/demo-worker1-course`. | Unit | Implementado |
| AT-QR-04 | Acepta URL con `/certificates/` o `?token=`. | Unit | Implementado |
| AT-QR-05 | Rechaza payload vacío o inválido. | Unit | Implementado  |
| AT-QR-06 | Marca como `VALID` una fecha futura aunque `status` almacenado sea `EXPIRED`. | Unit | Implementado |
| AT-QR-07 | Marca como `EXPIRED` una fecha pasada aunque `status` almacenado sea `VALID`. | Unit | Implementado |
| AT-CED-01 | Conserva consulta válida por cédula. | Unit/integración | Implementado |
| AT-CED-02 | Conserva respuesta no encontrada por cédula. | Unit/integración | Implementado |

### 6.3 Comandos de validación

```bash
pnpm --filter api run test:e2e
pnpm --filter api lint
pnpm --filter api run format:check
pnpm --filter api build
pnpm --filter api exec jest --runInBand
pnpm --filter widget lint
pnpm --filter widget build
pnpm --filter api exec prisma migrate deploy
```

### 6.4 Resultados conocidos al corte

| Validación | Resultado |
| --- | --- |
| Build API | Aprobado |
| Build widget | Aprobado |
| Lint API | Aprobado |
| Lint widget | Aprobado |
| Format check API | Aprobado |
| Jest API existente | 1 suite aprobada, 1 prueba aprobada |
| Pruebas E2E API | 5 suites aprobadas, 30 pruebas aprobadas |
| Pruebas automáticas de QR | 9 casos mínimos implementados y ejecutados |
| Pruebas automáticas de cédula | AT-CED-01 y AT-CED-02 implementados y ejecutados |
| Validación del esquema Prisma | Aprobada |
| Cobertura de pruebas unitarias | 3.74% statements, 1.61% branches, 4.34% functions, 3.17% lines |
| CI del commit de entrega | Aprobado — [ver ejecución del workflow](https://github.com/jayounghoyos/Alturia/actions/runs/40156128012) |

**Captura de CI:**

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9847309f-614e-4911-8f12-e886cba67e63" />

**Enlace de ejecución CI:**

[URL exacta de GitHub Actions](https://github.com/jayounghoyos/Alturia/actions/runs/40156128012)


### 6.5 Análisis de resultados, cobertura y calidad del código

**Resultados de las pruebas automáticas**

Al corte documentado del Sprint 2, se reportan 5 suites y 30 pruebas E2E aprobadas para el API, además de 1 suite y 1 prueba aprobada mediante Jest. Estos resultados evidencian que los escenarios incluidos en dichas ejecuciones finalizaron satisfactoriamente, pero no permiten afirmar que todas las funcionalidades y caminos posibles estén cubiertos.

Los casos identificados en la sección 6.2 permiten relacionar las verificaciones con las consultas por cédula, el procesamiento de tokens QR y la determinación de vigencia. La tabla enumera 7 casos de QR y 2 de cédula. Aunque la sección 6.4 reporta 9 casos mínimos de QR, no se dispone en esta documentación del desglose de los 2 casos adicionales; por tanto, queda pendiente conciliar ambos registros.

**Análisis de cobertura**

La cobertura unitaria registrada presenta los siguientes resultados:

| Indicador | Cobertura |
| --- | ---: |
| Sentencias (statements) | 3,74 % |
| Ramas (branches) | 1,61 % |
| Funciones (functions) | 4,34 % |
| Líneas (lines) | 3,17 % |

Estos porcentajes muestran que la cobertura medida por las pruebas unitarias es baja. Las 30 pruebas E2E aprobadas constituyen evidencia adicional de funcionamiento, pero no deben interpretarse como un porcentaje equivalente de cobertura del código. Se recomienda ampliar las pruebas unitarias de la lógica de negocio, especialmente para el parser QR, los estados de vigencia y las respuestas alternativas.

**Análisis estático y validaciones técnicas**

Las validaciones de lint del API y del widget figuran como aprobadas, lo que indica que las ejecuciones reportadas no encontraron incumplimientos bloqueantes de las reglas configuradas. La comprobación de formato del API también fue aprobada. Estas herramientas contribuyen a mantener consistencia y detectar determinados problemas de código, aunque no sustituyen las pruebas funcionales ni garantizan la ausencia de defectos.

Asimismo, los procesos de compilación del API y del widget aparecen aprobados. La sección 6.4 registra una ejecución satisfactoria del flujo de integración continua (CI), con enlace y captura de evidencia. Esto respalda que las verificaciones configuradas para esa ejecución finalizaron correctamente, sin implicar que se hayan evaluado todos los escenarios posibles.

**Conclusiones y acciones de mejora**

- Conservar la trazabilidad entre historias de usuario, criterios de aceptación y casos de prueba documentados en la sección 2.4.
- Ampliar la cobertura unitaria, priorizando condiciones límite, entradas inválidas y rutas alternativas.
- Conciliar los 7 casos de QR identificados en la sección 6.2 con los 9 casos reportados en la sección 6.4.
- Mantener las validaciones de lint, formato, compilación y pruebas automáticas dentro del flujo de CI.
- Complementar la automatización con las pruebas manuales y de usabilidad previstas para el Sprint 3.
---

## 7. Evidencias de ceremonias

<img width="1917" height="1078" alt="ceremonia 1" src="https://github.com/user-attachments/assets/ae3e5c33-405d-4384-abaa-e576cb40405d" />
Estabamos probando la funcionalidad del proyecto, detectando falencias y posibles mejoras

<img width="739" height="1600" alt="ceremonia 2" src="https://github.com/user-attachments/assets/6a6ca536-28ee-4188-beeb-1f2f968624f8" />
Estabamos hablando con la empresa mostrandole avances

---

## 8. Actualización de documentos anteriores

Cambios relevantes respecto al Sprint 1:

- HU-02 deja de ser solamente un stub visual: el widget ahora decodifica QR
  desde cámara e imágenes.
- Se agrega el contrato técnico de `publicToken`.
- Se agrega `POST /api/certificates/qr`.
- El estado del certificado se calcula desde `expiresAt`.
- La base de datos demo requiere aplicar la migración y ejecutar el seed
  contra Neon después del deployment.
- Se mantiene explícitamente fuera de alcance la descarga de PDF.

---
## 9. Desarrollo de código

### 9.1 Cumplimiento funcional

| Criterio | Resultado |
|---|---|
| Historias comprometidas para el Sprint 2 | HU-03 implementada con consulta por QR |
| Consulta por cédula | Implementada y regresionada |
| Lectura desde cámara | Implementada |
| Lectura desde captura pegada | Implementada |
| Lectura desde PNG/JPG/WebP | Implementada |
| Validación de certificados en backend | Implementada |
| Cálculo de vigencia desde `expiresAt` | Implementada |
| Pruebas E2E | 5 suites y 30 pruebas aprobadas |

### 9.2 Gestión técnica

| Práctica | Evidencia |
|---|---|
| Desarrollo mediante ramas | Ramas y Pull Requests en GitHub |
| Revisión de código | Pull Requests del repositorio |
| Integración continua | Workflow CI en GitHub Actions |
| Migraciones de base de datos | Prisma Migrate |
| Separación de base E2E | Configuración Testcontainers / `E2E_DATABASE_URL` |
| Validación antes de merge | Lint, format, build, unit tests y E2E |


### Adicionalmente se mejoró un poco más la wiki del sprint_1 y con lo aprendido ahí ya quedó mucho más completo este sprint_02 incluso con evidencias de estar con el cliente de los ultimos cambios y mejoras para el sprint_02 


nota del sprint 1:
<img width="1476" height="438" alt="image" src="https://github.com/user-attachments/assets/03b9c73b-e510-49fa-805d-4731f2fe0ac5" />
