# Sección 1: Generalidades del Proyecto

## 1.1 Descripción del problema y su solución software
**Problema:** En el centro de capacitación, la validación de vigencia de certificados, el agendamiento de citas y la resolución de dudas frecuentes se realizan de forma manual. Esto genera tiempos de espera prolongados, sobrecarga al personal administrativo y dificulta a empleadores y contratistas verificar rápidamente si un trabajador es apto para laborar.

**Solución:** Desarrollo de un chatbot inteligente y automatizado, integrado con la base de datos de Asis Alturas S.A.S, que permite a los usuarios consultar vigencias por número de cédula y resolver preguntas frecuentes, operando 24/7 y escalando a un humano solo cuando es estrictamente necesario.

## 1.2 Personas y roles del proyecto
| Foto | Nombre | Correo Institucional | Rol |
| :---: | :--- | :--- | :--- |
| <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/897d0239-965d-4337-96d1-f1e250566265"  style="border-radius:50%;"> | Sebastian Andres Medina Cabezas | samedinac@eafit.edu.co | Backend developer |
| <img width="80" height="80" alt="image" src="https://github.com/user-attachments/assets/fbbad462-d5d3-4f27-b617-5e01bc1eb358" style="border-radius:50%;"> | Juan Andrés Young Hoyos | jayoungh@eafit.edu.co | Full-Stack Developer |
| 📸 | Daniel Urbano Viana Polo | duvianap@eafit.edu.co | Tester |
| 📸 | Diego Mesa | dmesao1@eafit.edu.co | Front-end/software architect |

## 1.3 Público objetivo y contexto
* **Trabajadores:** Personas que interactúan con el bot para consultar el estado de su certificado y agendar cursos de reentrenamiento.
* **Empleadores/Contratistas:** Empresas que consultan el sistema usando la cédula de un tercero para validar la autenticidad de los certificados antes de una contratación.
* **Personal Administrativo (Asis Altura):** Usuarios que reciben los casos escalados y administran la base de datos centralizada.
* **Sistemas que interactúan:** El chatbot (frontend web), el backend de procesamiento de lenguaje/lógica, y la base de datos SQL/NoSQL que almacena las vigencias.

> **Diagrama de Contexto:**
> ```mermaid
> graph TD
>     T[Trabajador<br/>Consulta y agenda citas]
>     E[Empleador / Contratista<br/>Valida certificados]
>     P[Personal administrativo<br/>Atiende casos escalados]
>     D[(Base de datos institucional<br/>Certificados y citas)]
>     C{{Chatbot Asis Altura<br/>Web 24/7}}
>
>     T -->|Consulta vigencia / agenda| C
>     E -->|Valida certificado por cédula| C
>     C -->|Escala conversación| P
>     C -->|Consulta / actualiza datos| D
>     D -->|Retorna estado y fecha| C
>
>     style C fill:#7F77DD,stroke:#3C3489,color:#fff
>     style T fill:#378ADD,stroke:#185FA5,color:#fff
>     style E fill:#378ADD,stroke:#185FA5,color:#fff
>     style P fill:#1D9E75,stroke:#0F6E56,color:#fff
>     style D fill:#888780,stroke:#5F5E5A,color:#fff
> ```

## 1.4 Descripción del proceso de interacción
1. **El usuario (Trabajador/Empleador)** ingresa a la web de Asis Altura y abre el widget del chatbot.
2. **El sistema** despliega un menú de opciones (Validar Certificado, Agendar Cita, FAQ, Hablar con asesor).
3. Si selecciona **Validar Certificado**, el bot solicita la cédula. El sistema consulta la base de datos y retorna la fecha de vigencia.
4. Si la consulta es compleja, el sistema transfiere el chat al **Personal Administrativo**.

## 1.5 Glosario de términos
* **Trabajo en alturas:** Toda labor que se realiza a más de 1.50 metros sobre un nivel inferior.
* **Certificado de vigencia:** Documento que avala que el trabajador aprobó el curso de alturas y está apto por un periodo determinado.
* **Reentrenamiento:** Curso periódico obligatorio para renovar el certificado de alturas.
* **Escalamiento (Handoff):** Acción del chatbot de transferir la conversación a un asesor humano.

# Sección 2: Determinación de necesidades

## 2.1 Requisitos Funcionales principales
A partir del análisis de las necesidades del centro de alturas, se extraen los siguientes requerimientos core:
1. El sistema debe permitir consultar la vigencia de un certificado ingresando un número de cédula.
2. El sistema debe gestionar el agendamiento de citas mostrando fechas y horarios disponibles.
3. El sistema debe registrar nuevos usuarios capturando sus datos básicos.
4. El sistema debe permitir el escalamiento de la conversación a un asesor humano.

### Documentación del proceso de Elicitación
* **Técnica usada:** Entrevistas no estructuradas y análisis de requerimientos en audio suministrado por el cliente.
* **Participantes:** Equipo de desarrollo y representante de Asis Altura.
* **Fecha:** [Miercoles 5 de Agosto].
* **Evidencias:**  [Evidencia de reunion](https://youtu.be/s8L_MJu3xoU)  .

## 2.2 Análisis de la competencia

| Aplicación / Solución | Empresa que la ofrece | Costo Aproximado | Factor Diferenciador de nuestra propuesta |
| :--- | :--- | :--- | :--- |
| **Zendesk Answer Bot** | Zendesk | Desde $55 USD/mes | Nuestra solución está hecha a la medida del dominio de certificados de alturas, sin sobrecostos de licencias genéricas. |
| **ManyChat (Integrado a DB)** | ManyChat | Desde $15 USD/mes + Dev | Acceso directo y optimizado a la base de datos de Asis sin depender de integraciones complejas de terceros (como Zapier). |
| **Chatbots Genéricos (Dialogflow)** | Google | Pago por uso | Enfoque nativo en la validación por cédula de contratistas, con flujos predefinidos para la normativa local. |


# Sección 3: User Story Mapping y Backlog del Producto

## 3.1 Story/backlog del producto 
Historias de usuario, priorizadas por el viaje del usuario (Descubrimiento -> Consulta -> Agendamiento -> Soporte).

Kanban: https://github.com/users/Sebaxdenc/projects/4

<img width="1380" height="1314" alt="story-mapping-asis-altura" src="https://github.com/user-attachments/assets/af9297ee-cd6d-4398-96d2-7666153be81b" />


## 3.3 Sprint 1 Planning
Historias de usuario comprometidas para la primera iteración (además de compromiso para que todo lo demás sea en inglés y dejar de usar el español para mejor estandarización del repo y documentos).

### HU-01: Revisión de los dos tipos de vencimiento
* **Descripción:** Como contratista, quiero ingresar una cédula en el bot para verificar si un trabajador tiene su certificado de alturas vigente y que pueda darme y diferenciar los dos tipos de vencimiento de mis certificados.
* **Tareas:** 
  - [ ] Diseñar el modelo de datos para certificados.
  - [ ] Crear endpoint de consulta por cédula.
  - [ ] Implementar el flujo de validación en el chatbot.
* **Criterios de Aceptación:** El bot debe solicitar cédula; si existe, devuelve estado y fecha; si no, arroja mensaje de error amigable.
* **Estimación de esfuerzo:** 5 Story Points.
* **Responsable:** Sebastian Medina.

### HU-02: Lectura/scaneo del QR del ceritificado 
* **Descripción:** Como usuario, quiero poder leer/scanear el QR que tienen los ceritificados para verificar si ese certificado sigue vijentte (va de la mano con HU-01 para los tipos de vencimiento).
* **Tareas:** 
  - [ ] Diseñar la lectura y estructura de los datos .
  - [ ] Crear endpoint de consulta por estructura de lectura del Qr.
  - [ ] Implementar el flujo de validación del QR.
* **Criterios de Aceptación:** El bot debe dar la opcion de scaneo del QR, si existe dar la posibilidad y usar la camara(por el momento solo usar la camara o de ser más sencillo que suba l imagen) en caso de poder hacer y si no dar un error de no poder acceder a esta funcion de que intente de otra manera o con la cedula.
* **Estimación de esfuerzo:** 5 Story Points.
* **Responsable:** Juan Andrés Young Hoyos.

### HU-03: Descargar certificados 
* **Descripción:** Como usuario, quiero poder descargar el certificado (el descargar solo es unica y exclusivamente descargar el certificado)
* **Tareas:** 
  - [ ] Diseñar sistema de descarga.
  - [ ] Crear endpoint de consulta que le sirva a la descarga(PDF probablemente).
  - [ ] Implementar el flujo de validacion del PDF(que solo sean los datos exactos que tenemos sin cambio alguno).
* **Criterios de Aceptación:** El bot debe dar la opcion de descargar el certificado y debe ser exacto a la información de la base de datos sin alteracion/modificación alguna. 
* **Estimación de esfuerzo:** 5 Story Points.
* **Responsable:** Juan Andrés Young Hoyos.



#  Diseño de la Arquitectura

## 4.1 Alcance del MVP
El Producto Mínimo Viable (MVP) abarca el despliegue del chatbot como un widget embebido en la web de Asis Altura (asisaltura.com), cubriendo las 14 pantallas ya prototipadas: consulta de vigencia por cédula (con sus 4 estados), agendamiento de curso, preguntas frecuentes y escalamiento a un asesor humano. Se conecta a una base de datos propia con información de trabajadores, certificados y cursos (inicialmente simulada, migrable a los datos reales de Asis Altura).

**Explícitamente fuera de alcance en esta fase:**
* Pasarela de pagos.
* Canal de WhatsApp (la arquitectura se diseña desacoplada para no bloquear esta integración a futuro — ver 4.5).
* Panel administrativo completo (el MVP solo genera el *ticket* de escalamiento; la gestión del ticket queda para un sprint posterior).
* Lectura de QR y descarga de certificados en PDF (HU-02 y HU-03) quedan modeladas en el dominio (4.3) pero su implementación se prioriza después del Sprint 1.

## 4.2 Dimensiones del sistema y Requisitos no funcionales

**Carga y rendimiento**
* **Usuarios concurrentes esperados:** 50–100 usuarios/día (trabajadores y empleadores), con picos en horario laboral (7–9 a.m. y 4–6 p.m.).
* **Concurrencia pico estimada:** ~10–15 sesiones de chat simultáneas.
* **Throughput:** < 5 solicitudes/segundo en el pico — carga baja, no requiere balanceo de carga en el MVP; el diseño stateless de la API (4.4) permite escalar horizontalmente si el volumen crece.
* **Tiempo de respuesta:** < 2 segundos para consultas de vigencia (lectura indexada por cédula); < 1 segundo para la navegación del menú (no depende de BD).

**Seguridad**
* Los datos sensibles del trabajador (notas internas) nunca se exponen por el chat; la consulta por cédula solo retorna estado binario (Vigente/Vencido) y fecha de vencimiento.
* Cédula y demás datos viajan por HTTPS; no se almacena información de contacto sin el consentimiento explícito capturado en el flujo de agendamiento (Ley 1581 de 2012, tratamiento de datos personales).
* Rate limiting por IP/sesión en el endpoint de consulta para mitigar scraping masivo de cédulas.

**Disponibilidad**
* 99.9% de uptime esperado para el servicio de consulta (chatbot disponible 24/7; el handoff a un asesor humano respeta el horario laboral de Asis Altura).

**Mantenibilidad y escalabilidad**
* Frontend y backend desacoplados por una API REST versionada, de modo que un futuro canal (WhatsApp Business API, app móvil) pueda reutilizar el mismo backend sin tocar la lógica de negocio.

## 4.3 Modelado del dominio

Principales entidades del sistema:

1. **Trabajador:** Persona identificada por cédula; puede tener uno o más certificados y citas asociadas.
2. **Certificado:** Documento con fecha de emisión, fecha de vencimiento y estado (Vigente/Vencido). Vinculado a un curso.
3. **Curso:** Programa de formación (avanzado o reentrenamiento) que Asis Altura ofrece.
4. **SesiónDeCurso:** Fecha, hora, sede y cupos disponibles de una convocatoria concreta de un curso — es lo que el usuario agenda.
5. **Cita:** Relaciona a un trabajador con una sesión de curso; tiene un código de reserva y un estado (Confirmada/Cancelada).
6. **Escalamiento:** Ticket generado cuando el bot transfiere la conversación a un asesor; conserva el historial de la conversación y el motivo.

**Diagrama entidad-relación:**

```mermaid
erDiagram
    TRABAJADOR ||--o{ CERTIFICADO : posee
    TRABAJADOR ||--o{ CITA : agenda
    TRABAJADOR ||--o{ ESCALAMIENTO : genera
    CURSO ||--o{ CERTIFICADO : acredita
    CURSO ||--o{ SESION_CURSO : ofrece
    SESION_CURSO ||--o{ CITA : "es reservada en"

    TRABAJADOR {
        uuid id PK
        string cedula UK
        string nombre
        string telefono
    }
    CERTIFICADO {
        uuid id PK
        uuid trabajador_id FK
        uuid curso_id FK
        string tipo_vencimiento "curso | examen_medico"
        date fecha_emision
        date fecha_vencimiento
        string estado "vigente | vencido"
    }
    CURSO {
        uuid id PK
        string nombre
        string tipo "avanzado | reentrenamiento"
    }
    SESION_CURSO {
        uuid id PK
        uuid curso_id FK
        date fecha
        time hora
        int cupos_disponibles
        string sede
    }
    CITA {
        uuid id PK
        uuid trabajador_id FK
        uuid sesion_id FK
        string codigo_reserva UK
        string estado "confirmada | cancelada"
    }
    ESCALAMIENTO {
        uuid id PK
        uuid trabajador_id FK
        string motivo
        json historial_conversacion
        string estado "abierto | cerrado"
    }
```

## 4.4 Descripción de los componentes

| Componente | Tecnología propuesta | Responsabilidad |
| :--- | :--- | :--- |
| **Widget de chat** | React + TypeScript, empaquetado como script embebible | Interfaz de conversación; renderiza menú, formularios y respuestas del bot; se embebe en `asisaltura.com`. |
| **API REST** | Node.js + Express + TypeScript | Expone los endpoints de consulta de vigencia, cursos, disponibilidad, citas y escalamientos. Se elige Node/Express para compartir lenguaje (TS) con el frontend, reduciendo la curva de aprendizaje del equipo. |
| **Controlador de flujos** | Máquina de estados dentro del backend | Maneja las rutas deterministas del menú (validar certificado, agendar, escalar) sin necesidad de NLP — el flujo es fijo y ya está definido en los mockups. |
| **Módulo de FAQ** | Claude API (modelo económico tipo Haiku) sobre una base de preguntas frecuentes curada | Responde preguntas en texto libre; si la confianza de la respuesta es baja, la conversación se enruta al Controlador de flujos para escalar (D1), tal como documenta el mapa de flujo del `.pen`. |
| **Base de datos** | PostgreSQL | Relacional porque el dominio (4.3) tiene relaciones 1-N claras y el agendamiento necesita transacciones ACID para evitar doble-reserva de cupos — un requisito que una base documental no garantiza igual de simple. |
| **Almacenamiento de archivos** | Object storage (ej. Supabase Storage / S3-compatible) | Guarda evidencias de QR y los PDF de certificados para las HU-02/HU-03, fuera del alcance del Sprint 1 pero ya contemplado en el diseño. |
| **Bandeja de escalamiento** | Notificación al Personal Administrativo (canal a definir: correo, Slack, o panel propio) | Recibe el ticket de `Escalamiento` con el historial de la conversación. |

> **Nota:** se recomienda un proveedor gestionado tipo Supabase para PostgreSQL + Storage, ya que cubre ambas necesidades (BD relacional y archivos) con una sola pieza de infraestructura — razonable para el tamaño del equipo (4 personas) y la carga esperada (4.2). Esta elección de proveedor queda abierta a validación con Asis Altura si ya cuentan con infraestructura propia.

## 4.5 Diagrama de componentes del sistema

```mermaid
flowchart TB
    subgraph Cliente["Cliente"]
        W["Widget de Chat<br/>React + TypeScript"]
    end

    subgraph Backend["Backend · Node.js + Express + TS"]
        API["API REST"]
        FC["Controlador de Flujos<br/>(máquina de estados)"]
        FAQ["Módulo FAQ<br/>(Claude API)"]
    end

    subgraph Datos["Datos"]
        DB[(PostgreSQL)]
        ST[("Storage<br/>PDFs / QR")]
    end

    ADMIN["Personal Administrativo<br/>(bandeja de escalamiento)"]

    W <-->|HTTPS / JSON| API
    API --> FC
    FC -->|intención de menú| DB
    FC -->|texto libre / baja confianza| FAQ
    FAQ -->|respuesta o señal de escalar| FC
    FC -->|certificados, cursos, citas| DB
    FC -->|adjuntos| ST
    FC -->|POST /escalamientos| ADMIN

    style W fill:#378ADD,stroke:#185FA5,color:#fff
    style API fill:#7F77DD,stroke:#3C3489,color:#fff
    style FC fill:#7F77DD,stroke:#3C3489,color:#fff
    style FAQ fill:#7F77DD,stroke:#3C3489,color:#fff
    style DB fill:#888780,stroke:#5F5E5A,color:#fff
    style ST fill:#888780,stroke:#5F5E5A,color:#fff
    style ADMIN fill:#1D9E75,stroke:#0F6E56,color:#fff
```

**Justificación del diseño:**

* **Cliente-servidor desacoplado, no microservicios completos:** dado el tamaño del equipo (4 personas) y la carga esperada (< 5 req/s), un backend modular único (API + Controlador de flujos + FAQ como módulos internos) cumple los mismos objetivos de desacople que microservicios separados, sin la sobrecarga operativa de desplegar y orquestar varios servicios independientes. Los módulos están separados por responsabilidad para poder extraerlos como microservicios más adelante si el volumen lo justifica.
* **Separación Controlador de flujos vs. módulo FAQ:** las rutas críticas del negocio (validar certificado, agendar cita) son deterministas y no dependen de un modelo de lenguaje — esto cumple el NFR de tiempo de respuesta (< 2s) y de seguridad (el estado del certificado nunca pasa por un LLM). El LLM solo interviene en preguntas de texto libre, con un umbral de confianza que dispara el escalamiento (D1), igual que lo describe el mapa de flujo de los mockups.
* **PostgreSQL sobre NoSQL:** las relaciones Trabajador–Certificado–Cita–SesiónDeCurso son estables y con cardinalidades conocidas (4.3); además, el agendamiento requiere una transacción atómica al descontar un cupo, algo que un modelo relacional resuelve de forma nativa y una base documental requeriría simular.
* **Frontend embebible y stateless en el backend:** permite que, si Asis Altura decide sumar el canal de WhatsApp (fuera de alcance del MVP, 4.1), solo se agregue un nuevo cliente que consuma la misma API REST, sin duplicar lógica de negocio.

# Diseño de Interfaces (Mockups)

## Flujo A: Validación de Documentos

| Solicitud | Válido | Vencido |
|-----------|--------|---------|
| <img width="420" height="1000" alt="A1-solicitud-cedula" src="https://github.com/user-attachments/assets/89c17c95-9cb7-4a18-96b0-a7c69ae029c7" /> | <img width="420" height="970" alt="A2-certificado-vigente" src="https://github.com/user-attachments/assets/a7adf8f5-4c62-4cea-9544-92f0e9eccb87" /> | <img width="420" height="970" alt="A3-certificado-vencido" src="https://github.com/user-attachments/assets/a20a84f3-65bf-4a4b-bf8f-41d44164e2f9" /> |

| No Encontrado |
|---|
| <img width="420" height="970" alt="A4-documento-no-encontrado" src="https://github.com/user-attachments/assets/bc142a08-da2c-4d62-8eae-5e79a1c1811a" /> |

## Flujo B: Agendamiento de Cita

| Selección | Contacto |
|-----------|----------|
| <img width="420" height="970" alt="B1-seleccion-de-curso" src="https://github.com/user-attachments/assets/9b14e1f3-ae45-4732-ba06-1cea23555969" /> | <img width="420" height="970" alt="B3-datos-de-contacto" src="https://github.com/user-attachments/assets/7167312e-cfda-41df-b8ff-79e88ce9ec26" /> |

| Confirmación |
|---|
| <img width="420" height="970" alt="B4-confirmacion" src="https://github.com/user-attachments/assets/6f8cbb69-fbdc-4799-aa96-89bbdf676fbe" /> |

## Menú y Consultas

| Menú Principal | Preguntas Frecuentes | Escalamiento |
|---|---|---|
| <img width="420" height="1090" alt="03-menu-principal" src="https://github.com/user-attachments/assets/4baa5008-896a-4401-a544-38cae32fd5e0" /> | <img width="420" height="970" alt="C1-preguntas-frecuentes" src="https://github.com/user-attachments/assets/d159e257-b6fb-431a-9b5a-bfd6b9078171" /> | <img width="420" height="970" alt="D1-escalamiento-asesor" src="https://github.com/user-attachments/assets/8bb961c3-2467-4b19-ab56-7d0609518393" /> |


### 


## Bibliografía 

https://es.venngage.com/blog/diagrama-de-contexto/
