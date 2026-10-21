# Sprint 1 — AlturiaBot

## 0. Demostración y Accesos del Sprint 1

Para la verificación del funcionamiento del producto, a continuación se presentan las evidencias y enlaces de despliegue:

- **Despliegue del Frontend / Widget (Abajo a la derecha):** [[URL_DEL_FRONTEND]](https://portafolio-web-nine-lyart.vercel.app/)
- **Despliegue del Dashboard (Escalamiento):** [https://alturia-dashboard.vercel.app/](https://alturia-dashboard.vercel.app/)
- **Despliegue del API (Backend):** [[URL_DEL_API]](https://alturia-api.onrender.com/)

**Credenciales / Instrucciones de prueba:**
*Para probar el bot desplegado, ingresa a la URL del frontend y empieza a chatear. Para acceder al dashboard de escalamiento, utiliza el usuario `admin@asisaltura.co` y clave `12345@@54321`.*


## ¿cómo es el flujo de uso de la aplicación? 
(como nuestro equipo usa servicios gratuitos se recomienda abrir este enlace primero https://alturia-api.onrender.com/ para que los servidores gratuitos que usamos puedan cargar correctametne la app).

1) Si eres admin de la empresa que va a responder y darle soporte a los chats de los usuarios cuando ellos escalen a un humano entonces usas esta plataforma, utiliza el usuario `admin@asisaltura.co` y clave `12345@@54321`.* 

<img width="1078" height="628" alt="image" src="https://github.com/user-attachments/assets/1f549d21-99a8-49b3-aa63-c8645d1b9d2a" />

2) **El proyecto es un RAGSAS** por lo que se está usando está página [[URL_DEL_FRONTEND]](https://portafolio-web-nine-lyart.vercel.app/) pero eso solo para demostrar que al ser un SAS se puede insertar el Chat en cualquier página, incluso un portafolio.

<img width="1267" height="758" alt="image" src="https://github.com/user-attachments/assets/71a1c978-1666-474f-ba57-a29576292a26" />

3) En esta sección se pueden usar varios de los features de la applicación y más importante el escalar el caso a un humano en caso de que el chat no pueda responder la pregunta. Se puede presionar el botón o pedir que se escale al asesor humano.

<img width="422" height="700" alt="image" src="https://github.com/user-attachments/assets/9b96a653-cc4e-45e1-b611-ed30aa3b320c" />

 Apenas se pida el escalamiento una persona de admin en la dashboard (https://alturia-dashboard.vercel.app/) puede responder las dudas del usuario si el chat no puede.

<img width="1318" height="265" alt="image" src="https://github.com/user-attachments/assets/aa77f342-597d-4f2a-b272-9e458eda1215" />

<img width="1322" height="924" alt="image" src="https://github.com/user-attachments/assets/4d75c7f6-7048-4771-85cb-93c3cc541e16" />

4) Lo que responda el asesor debe poderse ver reflejado en el chat

<img width="401" height="302" alt="image" src="https://github.com/user-attachments/assets/755452bf-47b0-4bc5-ada9-c28eb583e845" />
 

## 1. Caso de Negocio 

### Sección 1. Descripción del Negocio

#### Descripción del Negocio
AlturiaBot es un producto SaaS de bots conversacionales que las empresas pueden entrenar con sus propios archivos e instrucciones e incrustar directamente en su sitio web. El bot puede leer códigos QR, resolver preguntas frecuentes, ejecutar flujos de negocio específicos (como validar un documento o agendar una cita) y escalar a un humano cuando lo necesite. El primer cliente piloto es **Asis Altura**, un centro de capacitación y certificación en trabajo seguro en alturas, para quien el bot valida vigencia de certificados, agenda cursos de reentrenamiento y resuelve FAQ de trabajadores, empleadores y contratistas.

#### Misión y Visión
- **Misión:** darle a centros de capacitación y certificación —y en general a pymes con procesos repetitivos de validación, agendamiento y FAQ— un canal de atención automatizado, disponible 24/7, sin que cada empresa tenga que construir su propia infraestructura de IA.
- **Visión:** convertirse en la plataforma de referencia de bots conversacionales para centros de certificación y entrenamiento en Colombia, partiendo de la vertical de trabajo en alturas y expandiéndose a otros sectores regulados por el SG-SST que enfrentan el mismo problema (verificación de documentos, agendamiento y atención repetitiva).
- **Coherencia con la solución propuesta:** el motor del bot es genérico (flujos, escalamiento, agendamiento, FAQ) y lo específico de cada cliente (contenido de entrenamiento, validación por cédula/QR) se resuelve subiendo archivos e instrucciones propias — esto permite reutilizar la misma base técnica para Asis Altura y para futuros clientes sin reescribir el producto.
- **Propuesta de valor clara:** menor tiempo de respuesta, disponibilidad continua, menos carga administrativa manual y una puesta en marcha más rápida que desarrollar un bot a la medida desde cero para cada cliente.

### Sección 2. Análisis del Mercado

#### Investigación de mercado
Dos fuerzas de mercado respaldan la oportunidad:

1. **Obligación regulatoria en el sector piloto.** La Resolución 4272 de 2021 del Ministerio del Trabajo (que reemplazó a la Resolución 1409 de 2012) establece los requisitos mínimos de seguridad para el trabajo en alturas y obliga a empleadores, contratistas y centros de entrenamiento a certificar y recertificar periódicamente a los trabajadores mediante reentrenamiento, con distintos ciclos de vigencia según el tipo de certificación (curso vs. examen médico, entre otros). Esto crea una necesidad **recurrente y obligatoria por ley** de validar certificados antes de contratar personal — exactamente el problema que ataca AlturiaBot/Asis Altura, y explica por qué HU-01 diferencia dos tipos de vencimiento.
2. **Brecha entre adopción personal y adopción empresarial de IA conversacional en Colombia.** Datos de Cintel citados por Bloomberg Línea (septiembre 2026) muestran que el 48% de la población colombiana ya usa asistentes conversacionales de IA en su vida diaria, pero solo el 18% de las empresas los ha incorporado de forma organizada a sus procesos. En la misma línea, un análisis de mercado de 2026 encontró que el 78% de las empresas colombianas considera la IA una prioridad estratégica, pero apenas el 23% ha implementado al menos una herramienta. Colombia además lidera la adopción de IA en la región: 24,5% de la población en edad laboral la usó en el primer trimestre de 2026 según el reporte Global AI Diffusion de Microsoft, por encima del promedio mundial (17,8%) y de Brasil, México y Argentina. Esa combinación (usuarios ya cómodos hablando con un bot, pero pocas empresas con un bot bien implementado) es la ventana comercial de AlturiaBot.
3. **Tamaño del universo de pymes.** Según BBVA Research (2024), Colombia tiene 1,7 millones de pymes (99,5% de las empresas registradas), y según Confecámaras (2024) solo el 30% sobrevive más de 5 años, en parte por baja inversión en herramientas digitales. Esto ubica el mercado potencial de mediano plazo (más allá del sector alturas) como muy amplio para un producto horizontal como AlturiaBot.

#### Segmentación del Mercado
- **Segmento primario (foco actual):** centros de capacitación y certificación de trabajo de alto riesgo en Colombia (alturas, espacios confinados, manejo de sustancias, brigadas de emergencia), regulados por el SG-SST, que necesitan validar certificados frente a terceros y gestionar reentrenamientos recurrentes.
- **Segmento secundario (mediano plazo):** pymes colombianas con flujos repetitivos de "verificar documento + agendar + responder FAQ" fuera del sector alturas — por ejemplo clínicas o consultorios que agendan citas y verifican historiales, o cuerpos certificadores de otros oficios.
- Un estudio de automatización con IA para pymes colombianas (2026) reporta que ya el 66% de las micro, pequeñas y medianas empresas del país integran IA en alguna operación, con una proyección del 80% de adopción para 2026 — lo que sugiere que el segmento secundario ya está familiarizado con adoptar este tipo de herramientas.

#### Clientes Objetivo
- **Cliente directo (quien paga):** el centro de capacitación/certificación (ej. Asis Altura), interesado en reducir la carga manual de su personal administrativo y ofrecer un canal de validación 24/7 a empleadores y contratistas.
- **Usuarios finales del cliente:** (1) trabajadores, que consultan el estado y vigencia de su propio certificado; (2) empleadores/contratistas, que validan la idoneidad de un tercero antes de contratarlo; (3) personal administrativo del cliente, que recibe los casos escalados.
- El hecho de que casi la mitad de los colombianos ya use IA conversacional a diario (dato de Cintel citado arriba) reduce la fricción de adopción del lado de trabajadores y empleadores: no hay que enseñarles a usar un chatbot, solo a confiar en este en particular.

### Sección 3. Producto o Servicio

#### Descripción del Producto / Servicio
AlturiaBot es un motor de bot conversacional reutilizable (flujos de menú, agendamiento, FAQ y escalamiento) más una capa de configuración por cliente: archivos de entrenamiento propios, instrucciones específicas y, para Asis Altura, lectura de QR y consulta de vigencia por cédula contra una base de datos institucional en tiempo real. El MVP para Asis Altura se despliega como un widget web embebible en asisaltura.com, con arquitectura pensada para sumar más adelante el canal de WhatsApp Business API — que además es, según fuentes de mercado de 2026, el canal favorito de las pymes latinoamericanas para IA conversacional.

#### Propuesta de Valor
- **Disponibilidad 24/7** para consultas que hoy dependen de horario de oficina.
- **Menor carga administrativa:** las preguntas y validaciones repetitivas las resuelve el bot, no el personal humano.
- **Cumplimiento facilitado:** ayuda a empleadores y contratistas a cumplir con la obligación legal (Res. 4272 de 2021) de verificar certificaciones vigentes antes de asignar trabajo en alturas.
- **Reutilizable entre clientes:** al ser SaaS con entrenamiento por archivos, un nuevo cliente no requiere un desarrollo desde cero, lo que acorta el tiempo de puesta en marcha frente a la competencia genérica (ver tabla de competencia ya documentada en la Wiki de producto).

**Fuentes consultadas para esta sección:**
- Ministerio del Trabajo — Resolución 4272 de 2021 (vía SafetYA y Acierto Ingeniería): requisitos y vigencia de la certificación en trabajo en alturas.
- Cintel / Bloomberg Línea (sep. 2026): adopción de IA generativa en población vs. empresas colombianas.
- Análisis de mercado IA en marketing digital Colombia 2026 (Workitd): brecha intención-implementación de IA en empresas.
- Reporte Global AI Diffusion Q1 2026, Microsoft (vía AI Automation): adopción de IA por país.
- BBVA Research (2024) y Confecámaras (2024), vía FastStrat: tamaño y supervivencia de pymes en Colombia.
- Sense Digital (2026): adopción de IA en pymes colombianas por sector.

---

## 2. Casos de Prueba 

> Las historias de usuario comprometidas para el Sprint 1 son **HU-01**, **HU-02** y **HU-03** (ver Story Mapping / Kanban del proyecto: https://github.com/users/Sebaxdenc/projects/4). Para cada una se listan sus criterios de aceptación (ya definidos en el backlog) y al menos dos casos de prueba: uno de camino feliz y uno o más alternativos, siguiendo el formato "Dado / Cuando / Debe" pedido por la rúbrica.

### Matriz de Bloqueos (Dependencias del Cliente)

Para garantizar la transparencia en los impedimentos del Sprint, se gestionan formalmente los siguientes bloqueos que dependen del cliente (Asis Altura):

| ID Bloqueo | Descripción del Impedimento | Impacto en el Sprint | Acción de Mitigación / Estado |
|---|---|---|---|
| **BLK-01** | El cliente no ha suministrado códigos QR reales de prueba. | Bloquea la ejecución de CP-HU02-01. | Se solicitó formalmente el 30/09/2026 vía correo. En espera de respuesta. |
| **BLK-02** | Falta definición de tipos de certificado y estructura de datos de agendamiento. | Bloquea el desarrollo y pruebas de la HU-03 completa. | Se diseñaron los mocks preliminares y los casos de prueba teóricos. Se agendó reunión de definición técnica para el próximo sprint. |

### Diseño de Casos de Prueba

#### HU-01: Revisión de los dos tipos de vencimiento
**Criterio de Aceptación:** el bot debe solicitar la cédula; si el trabajador existe, devuelve estado y fecha de vencimiento; si no existe, arroja un mensaje de error amigable.

| ID | Tipo | Caso de Prueba |
|---|---|---|
| CP-HU01-01 | Happy path | Dado un trabajador con certificado vigente que ingresa su cédula, cuando el bot consulta la base de datos, debe mostrar el estado "Vigente", la fecha de vencimiento y el tipo de vencimiento (curso o examen médico). |
| CP-HU01-02 | Alternativo | Dado un trabajador con certificado vencido que ingresa su cédula, cuando el bot consulta la base de datos, debe mostrar el estado "Vencido", la fecha en que venció y el tipo de vencimiento correspondiente. |
| CP-HU01-03 | Alternativo (error) | Dado un usuario que ingresa una cédula que no existe en la base de datos, cuando el bot intenta la consulta, debe responder con un mensaje de error amigable indicando que no se encontró información asociada. |

#### HU-02: Lectura/escaneo del QR del certificado
**Criterio de Aceptación:** el bot debe ofrecer la opción de escanear el QR (cámara o imagen); si no puede acceder a la cámara, debe informarlo y sugerir usar la cédula como alternativa.

| ID | Tipo | Caso de Prueba |
|---|---|---|
| CP-HU02-01 | Happy path | Dado un usuario que elige "Escanear QR" con cámara disponible, cuando apunta la cámara a un QR válido de certificado, el bot debe leerlo y mostrar el estado de vigencia asociado. |
| CP-HU02-02 | Alternativo | Dado un usuario que no puede usar la cámara en vivo, cuando sube una imagen del QR desde su dispositivo, el bot debe procesarla y mostrar el resultado de la validación. |
| CP-HU02-03 | Alternativo (error) | Dado un usuario cuyo navegador no otorga permisos de cámara, cuando intenta escanear el QR, el bot debe mostrar un mensaje de error y ofrecer ingresar la cédula manualmente. |

#### HU-03: Descargar certificado
**Criterio de Aceptación:** el bot debe permitir descargar el certificado, con datos exactos a los de la base de datos, sin alteración alguna.

| ID | Tipo | Caso de Prueba |
|---|---|---|
| CP-HU03-01 | Happy path | Dado un trabajador con certificado vigente, cuando selecciona "Descargar certificado", el bot debe entregar un PDF con los datos exactos registrados en la base de datos (nombre, cédula, curso, fechas). |
| CP-HU03-02 | Alternativo | Dado un trabajador con certificado vencido, cuando solicita la descarga, el bot debe permitir descargarlo indicando visiblemente que está vencido — **a confirmar con el cliente si en cambio debe bloquearse la descarga**. |
| CP-HU03-03 | Alternativo (error) | Dado un usuario sin certificados registrados, cuando intenta descargar uno, el bot debe mostrar un mensaje indicando que no hay documento disponible. |

### Ejecución de las Pruebas y Registro de Resultados

A continuación se detalla la ejecución real de los Casos de Prueba en los ambientes desplegados, incluyendo el enlace a los errores (bugs) reportados en el Kanban para su resolución:

| ID Caso de Prueba | Fecha de Ejecución | Estado | Resultado Obtenido | Bug en Kanban (Issue) |
|---|---|---|---|---|
| CP-HU01-01 | 10/10/2026 | Aprobado | El bot consultó la cédula correctamente y mostró el estado "Vigente". | N/A |
| CP-HU01-02 | 09/10/2026 | Aprobado| El bot mostró la fecha de vencimiento y el registro asociado (curso o examen medico). | N/A |
| CP-HU01-03 | 08/10/2026 | Aprobado | Se mostró el mensaje de error amigable correctamente. | N/A |
| CP-HU02-01 | - | Bloqueado | No ejecutado por falta de insumos del cliente (ver Matriz de Bloqueos). | N/A |

### Evidencias Gráficas de Ejecución

A continuación se adjuntan las capturas de pantalla que demuestran la ejecución real de los casos de prueba en los ambientes desplegados:

**Evidencia CP-HU01-01 (Cédula Vigente):**
<img width="546" height="858" alt="resultado correcto y vigente" src="https://github.com/user-attachments/assets/a4aa700b-6269-4187-aeec-dcbadb2aa707" />

**Evidencia CP-HU01-02 (Cédula Vencida):**
<img width="517" height="847" alt="bug cedula vencida" src="https://github.com/user-attachments/assets/fe84e89e-0911-4269-bdd2-2970df5b1e8c" />

**Evidencia CP-HU01-03 (Cédula No Encontrada):**
<img width="567" height="940" alt="cedula inexistente" src="https://github.com/user-attachments/assets/f2c87f01-7eac-44e3-8982-133c16b2d3ea" />

### Conexión HU-CA-CP-Errores
Cada ID de caso de prueba (`CP-HU0X-0Y`) referencia directamente a su historia de usuario y al criterio de aceptación descrito justo antes de su tabla, manteniendo la trazabilidad HU → CA → CP. Se recomienda usar ese mismo ID como título de la tarjeta/issue en el Kanban del proyecto (https://github.com/users/Sebaxdenc/projects/4) al ejecutar cada caso, y si se encuentra un error, crear un issue de tipo "bug" enlazado a ese mismo ID para cerrar el ciclo HU → CA → CP → Error.

---

## 3. Calidad del Software 

Con el objetivo de mantener un código consistente, legible y mantenible, el proyecto Alturia utiliza herramientas de análisis estático, formateo y validación automática.

### Comandos utilizados para control de calidad

| Comando | Función |
|---|---|
| `pnpm lint` | Ejecuta el análisis estático del código en los proyectos del monorepo. |
| `pnpm --filter api run lint` | Revisa el código del API con ESLint sin modificar los archivos. |
| `pnpm --filter api run lint:fix` | Corrige automáticamente los problemas que ESLint puede solucionar. |
| `pnpm --filter api run format` | Aplica automáticamente el formato definido con Prettier. |
| `pnpm --filter api run format:check` | Comprueba que el código cumpla el formato establecido sin modificarlo. |
| `pnpm build` | Verifica que los proyectos del monorepo compilen correctamente. |
| `pnpm --filter api run test` | Ejecuta las pruebas unitarias del API. |
| `pnpm --filter api run test:e2e` | Ejecuta las pruebas end-to-end del API. |
| `pnpm --filter api run test:cov` | Ejecuta las pruebas y genera el reporte de cobertura. |

La separación entre los comandos de revisión y corrección permite comprobar la calidad del código sin modificarlo automáticamente. Cuando es necesario aplicar correcciones se utilizan específicamente `lint:fix` y `format`.

### Estándares utilizados para revisar el código

#### ESLint y TypeScript ESLint

En el API se utiliza **ESLint** junto con **TypeScript ESLint** para realizar análisis estático del código.

La configuración utiliza las reglas recomendadas de ESLint y `recommendedTypeChecked` de TypeScript ESLint, permitiendo realizar validaciones que tienen en cuenta la información de tipos.

Adicionalmente, se configuró la regla `@typescript-eslint/naming-convention` para verificar automáticamente las convenciones de nombramiento del proyecto.

Las principales convenciones utilizadas son:

- Variables, funciones y parámetros: `camelCase`.
- Clases y tipos: `PascalCase`.
- Constantes: se permite `UPPER_CASE`, además de los formatos requeridos según su función dentro del framework.
- Los archivos de NestJS conservan los sufijos correspondientes a su responsabilidad:
  - `*.controller.ts`
  - `*.service.ts`
  - `*.module.ts`
  - `*.spec.ts`
  - `*.schema.ts`

De esta manera, las convenciones de nombres pueden ser verificadas automáticamente por ESLint y no dependen únicamente de la revisión manual del desarrollador.

#### Prettier

**Prettier** es utilizado para mantener un formato uniforme en el código del API.

La configuración utilizada es:

```json
{
  "trailingComma": "all",
  "endOfLine": "auto"
}
```

El formato puede aplicarse automáticamente mediante:

```bash
pnpm --filter api run format
```

También puede verificarse sin modificar ningún archivo mediante:

```bash
pnpm --filter api run format:check
```

La opción `endOfLine: auto` permite compatibilidad entre diferentes sistemas operativos, especialmente Windows y Linux.

#### TypeScript

El API utiliza TypeScript con el modo estricto habilitado:

```json
"strict": true
```

Esto aumenta las validaciones realizadas por TypeScript y permite detectar problemas relacionados con tipos durante el desarrollo y la compilación.

También se utiliza:

```json
"forceConsistentCasingInFileNames": true
```

para mantener consistencia en el uso de mayúsculas y minúsculas en los nombres de archivos importados.

#### Oxlint

Los proyectos `dashboard` y `widget` utilizan **Oxlint** para realizar análisis estático del frontend.

Su configuración incorpora reglas para React y TypeScript, incluyendo validaciones relacionadas con React Hooks.

### Integración continua

El proyecto cuenta con un workflow de integración continua ubicado en:

```text
.github/workflows/ci.yml
```

Para el API se realizan automáticamente verificaciones de:

- ESLint.
- Formato con Prettier.
- Build.
- Migraciones de Prisma.
- Pruebas unitarias.
- Pruebas end-to-end.

Para `dashboard` y `widget` se realizan:

- Lint.
- Build.

De esta manera, los estándares de calidad utilizados durante el desarrollo también son verificados automáticamente mediante GitHub Actions.

### Flujo de trabajo

Los cambios se desarrollan en ramas independientes y posteriormente se integran a `main` mediante Pull Requests.

Como parte del trabajo de calidad del software se creó la rama `quality-software-daniel`, donde se realizaron las siguientes mejoras:

- Incorporación de convenciones de nombramiento verificables mediante ESLint.
- Separación de `lint` y `lint:fix`.
- Incorporación de `format:check`.
- Configuración de Prettier para compatibilidad entre Windows y Linux.

Estas modificaciones fueron integradas mediante el Pull Request **#29 - Improve API code quality configuration**.

Antes del merge, los checks automáticos de GitHub Actions finalizaron correctamente y el Pull Request no presentó conflictos con `main`.

### Referencias

- TypeScript ESLint - Naming Convention: https://typescript-eslint.io/rules/naming-convention/
- ESLint: https://eslint.org/docs/latest/
- Prettier: https://prettier.io/docs/options
- TypeScript - Strict: https://www.typescriptlang.org/tsconfig/strict.html
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow

### Evidencias de Ejecución del Pipeline y Calidad

Para demostrar el funcionamiento de los controles de calidad documentados, a continuación se presentan las evidencias de integración continua:

- **Enlace al Pipeline Exitoso (GitHub Actions):** [(Ver ejecución del workflow CI)](https://github.com/jayounghoyos/Alturia/actions/workflows/ci.yml)
- **Evidencia del Pull Request #28:** [(Ver PR #28 en GitHub)](https://github.com/jayounghoyos/Alturia/actions/runs/32605962376)

**Captura de Integración Continua:**
<img width="2000" height="1000" alt="captura de integracion continua" src="https://github.com/user-attachments/assets/245222d4-15f7-448f-a773-8a39b00795a0" />

**Captura de Análisis Estático Local:**
<img width="2000" height="1000" alt="captura de analisis estatico local" src="https://github.com/user-attachments/assets/bab18e7b-7a15-48da-a18a-cbfe53653687" />
