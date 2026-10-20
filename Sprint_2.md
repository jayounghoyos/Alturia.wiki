# Sprint 2 — AlturiaBot MVP Versión 2

> Documento de trabajo para la Wiki del proyecto.  
> Este documento reúne el avance técnico del Sprint 2, el caso de negocio
> actualizado, la estrategia de pruebas, el protocolo de usabilidad y los
> espacios para las evidencias exigidas por la entrega.

## 0. Datos generales de la entrega

| Campo | Información |
| --- | --- |
| Proyecto | AlturiaBot |
| Cliente piloto | Asis Altura |
| Sprint | 2 |
| Fecha de corte | 20/10/2026 |
| Repositorio | [Sebaxdenc/Alturia](https://github.com/Sebaxdenc/Alturia) |
| Tablero | [Kanban del proyecto](https://github.com/users/Sebaxdenc/projects/4) |
| Rama de entrega | `[POR COMPLETAR: rama o commit que se presentará]` |
| Product Owner | `[POR COMPLETAR]` |
| Scrum Master | `[POR COMPLETAR]` |
| Tech Lead | `[POR COMPLETAR]` |
| Integrantes | Sebastian Medina; Juan Andrés Young Hoyos; `[POR COMPLETAR]` |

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

## 1. Evidencias de despliegue y demostración

### Enlaces

| Componente | Enlace | Estado |
| --- | --- | --- |
| Widget/frontend | [URL del widget](https://portafolio-web-nine-lyart.vercel.app/) | Verificar que incluya la versión QR |
| Dashboard | [alturia-dashboard.vercel.app](https://alturia-dashboard.vercel.app/) | Disponible desde Sprint 1 |
| API | [alturia-api.onrender.com](https://alturia-api.onrender.com/) | Verificar migración y seed en Neon |
| Base de datos | Neon | No publicar la cadena de conexión |

> **Importante:** los enlaces heredados del Sprint 1 deben verificarse después
> del deployment del Sprint 2. Reemplazar la URL del widget si la demo está
> publicada en otro proyecto de Vercel.

### Datos demo para la presentación

Después de aplicar la migración y el seed contra Neon, se pueden usar estos
payloads como contenido de un código QR:

```text
demo-worker1-course
demo-worker1-medical
demo-worker2-course
demo-worker2-medical
```

El backend también acepta los siguientes formatos preparados para una futura
integración:

```text
alturia://certificate/demo-worker1-course
https://example.com/certificates/demo-worker1-course
https://example.com/verify?token=demo-worker1-course
```

Comandos para preparar Neon:

```powershell
$env:DATABASE_URL = "<cadena de conexión de Neon>"
pnpm --filter api exec prisma migrate deploy
pnpm --filter api run seed
```

No incluir la cadena de conexión ni credenciales en esta Wiki.

### Evidencias de demostración

**Captura 1 — Menú principal del widget**

`[POR COMPLETAR: insertar captura del widget con la opción "Leer código QR"]`

<!--
![Menú principal del widget](./evidencias/sprint-2/menu-qr.png)
-->

**Captura 2 — Escaneo exitoso desde cámara**

`[POR COMPLETAR: insertar captura de la cámara detectando un QR]`

<!--
![Lectura QR desde cámara](./evidencias/sprint-2/qr-camara.png)
-->

**Captura 3 — Lectura desde captura pegada**

`[POR COMPLETAR: insertar captura posterior a Ctrl+V con resultado válido]`

<!--
![Lectura QR desde captura](./evidencias/sprint-2/qr-captura.png)
-->

**Captura 4 — Lectura desde PNG/JPG**

`[POR COMPLETAR: insertar captura de la carga de imagen y resultado]`

<!--
![Carga de imagen QR](./evidencias/sprint-2/qr-imagen.png)
-->

**Captura 5 — QR inválido o no registrado**

`[POR COMPLETAR: insertar respuesta para un token no registrado]`

<!--
![QR no registrado](./evidencias/sprint-2/qr-no-encontrado.png)
-->

**Captura 6 — Certificado vencido**

`[POR COMPLETAR: insertar resultado usando demo-worker2-course]`

<!--
![Certificado vencido](./evidencias/sprint-2/qr-vencido.png)
-->

**Captura 7 — Endpoint en funcionamiento**

`[POR COMPLETAR: insertar evidencia de Postman, Insomnia, curl o navegador]`

Ejemplo de solicitud:

```http
POST /api/certificates/qr
Content-Type: application/json

{"payload":"demo-worker1-course"}
```

---

## 2. Producto software — MVP Versión 2

### 2.1 Arquitectura implementada

| Capa | Implementación |
| --- | --- |
| Widget | React + Vite |
| Lector QR | `@zxing/browser` en el navegador |
| API | NestJS |
| Persistencia | PostgreSQL en Neon mediante Prisma |
| Contratos | Esquemas Zod compartidos en `packages/shared` |
| Hosting API | Render |
| Hosting frontend | Vercel |
| IA conversacional | Ollama en desarrollo u OpenRouter en producción |

La lectura del QR no usa IA. El navegador decodifica el contenido visual y el
backend valida el token contra la base de datos.

### 2.2 Componentes principales modificados

- [QrScannerCard.tsx](../apps/widget/src/components/QrScannerCard.tsx):
  cámara, pegado de imágenes y carga de archivos.
- [ChatWidget.tsx](../apps/widget/src/ChatWidget.tsx): integración del lector
  con el flujo conversacional.
- [api.ts](../apps/widget/src/api.ts): llamada al endpoint de consulta QR.
- [certificates.controller.ts](../apps/api/src/certificates/certificates.controller.ts):
  endpoint público `POST /api/certificates/qr`.
- [certificates.service.ts](../apps/api/src/certificates/certificates.service.ts):
  extracción del token, búsqueda y cálculo de vigencia.
- [schema.prisma](../apps/api/prisma/schema.prisma): campo único
  `Certificate.publicToken`.
- [seed.ts](../apps/api/prisma/seed.ts): tokens de los certificados demo.
- [certificate.schema.ts](../packages/shared/src/schemas/certificate.schema.ts):
  contrato de entrada del payload QR.

### 2.3 Historias de usuario y criterios de aceptación

#### HU-02 — Leer y validar un certificado por QR

**Como** trabajador, empleador o contratista,  
**quiero** leer el QR de un certificado usando la cámara, una captura pegada o
una imagen del computador,  
**para** conocer si el certificado registrado está vigente.

| ID | Criterio de aceptación | Estado |
| --- | --- | --- |
| CA-02-01 | El widget ofrece la opción de leer un código QR. | Implementado |
| CA-02-02 | El lector solicita la cámara y detecta un QR legible. | Implementado |
| CA-02-03 | El usuario puede pegar una captura dentro del lector. | Implementado |
| CA-02-04 | El usuario puede subir PNG, JPG/JPEG o WebP. | Implementado |
| CA-02-05 | Un token registrado devuelve tipo, estado y fecha de vencimiento. | Implementado |
| CA-02-06 | Un token no registrado muestra un mensaje amigable. | Implementado |
| CA-02-07 | Si no hay permiso de cámara, se ofrece consultar por cédula. | Implementado |
| CA-02-08 | La cámara se detiene al cerrar o después de leer el código. | Implementado |
| CA-02-09 | El estado se calcula con `expiresAt`, no con un valor almacenado obsoleto. | Implementado |
| CA-02-10 | El QR no expone datos personales directamente. | Implementado en el formato demo |

#### HU-01 — Consulta de vigencia por cédula

La HU-01 del Sprint 1 se conserva como regresión funcional.

| ID | Criterio de aceptación | Estado |
| --- | --- | --- |
| CA-01-01 | Se puede consultar usando una cédula válida. | Implementado |
| CA-01-02 | Se muestran de forma independiente curso y examen médico. | Implementado |
| CA-01-03 | Una cédula inexistente devuelve un mensaje amigable. | Implementado |
| CA-01-04 | La vigencia se calcula actualmente desde `expiresAt`. | Implementado en Sprint 2 |

---

## 3. Backlog y trazabilidad

> Actualizar los estados en el tablero oficial y cerrar las tarjetas del
> Sprint 2 antes de la entrega. Esta tabla es el resumen documental.

| ID | Trabajo | Estado | Evidencia |
| --- | --- | --- | --- |
| S2-01 | Agregar dependencia y lector QR | Hecho | Build del widget |
| S2-02 | Permitir cámara | Hecho | `QrScannerCard.tsx` |
| S2-03 | Permitir pegar captura | Hecho | `QrScannerCard.tsx` |
| S2-04 | Permitir PNG/JPG/WebP | Hecho | `QrScannerCard.tsx` |
| S2-05 | Crear `publicToken` y migración | Hecho | Migración Prisma |
| S2-06 | Crear endpoint `POST /api/certificates/qr` | Hecho | Build y prueba manual pendiente |
| S2-07 | Calcular vigencia desde `expiresAt` | Hecho | Servicio de certificados |
| S2-08 | Sembrar tokens demo | Hecho en código | Ejecutar contra Neon |
| S2-09 | Pruebas automáticas QR | Pendiente | Agregar en este Sprint |
| S2-10 | Protocolo de usabilidad | En documentación | Ejecutar en Sprint 3 |
| S2-11 | Evidencias de ceremonias | Pendiente de adjuntar | Carpeta de evidencias |

**Enlace a las tarjetas/Issues del Sprint 2:**  
`[POR COMPLETAR: enlaces de las tarjetas cerradas y bugs encontrados]`

---

## 4. Caso de negocio — Sección 4: Finanzas

> Los valores de personal y operación deben diligenciarse con los datos reales
> del equipo. Los valores de infraestructura que aparecen como `$0` son una
> estimación del plan gratuito y deben confirmarse en las cuentas activas.

### 4.1 Presupuesto de pre-operación

| Rubro | Unidad | Costo unitario (COP) | Cantidad | Subtotal (COP) | Fuente/observación |
| --- | --- | ---: | ---: | ---: | --- |
| Personal de desarrollo | hora | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | Definir tarifa o trabajo académico |
| Personal de pruebas/documentación | hora | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | Incluye evidencias y Wiki |
| Equipos | equipo | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | Portátiles, cámara o celular |
| Neon PostgreSQL | proyecto | 0 en plan demo | 1 | 0 | Confirmar límites del plan |
| Render API | servicio | 0 en plan demo | 1 | 0 | Puede tener cold start |
| Vercel frontend | proyecto | 0 en plan demo | 2 | 0 | Widget y dashboard |
| OpenRouter | cuenta/modelo | 0 para modelo free actual | 1 | 0 | Verificar disponibilidad del modelo |
| Librería `@zxing/browser` | licencia | 0 | 1 | 0 | Dependencia open source |
| Dominio/SSL | dominio | `[POR COMPLETAR]` | 1 | `[POR COMPLETAR]` | Si se compra dominio propio |
| Transporte | desplazamiento | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | Visitas o pruebas con cliente |
| Registro de propiedad intelectual | trámite | `[POR COMPLETAR]` | 1 | `[POR COMPLETAR]` | Si aplica |
| Publicidad | campaña | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | Fuera del MVP actual |
| **TOTAL** |  |  |  | **`[POR COMPLETAR]`** |  |

### 4.2 Presupuesto de operación — costos fijos

| Rubro | Valor mensual (COP) | Observación |
| --- | ---: | --- |
| Neon | 0 en plan demo | Confirmar uso y límites |
| Render | 0 en plan demo | Servicio puede dormir por inactividad |
| Vercel | 0 en plan demo | Confirmar límites del proyecto |
| Dominio | `[POR COMPLETAR]` | Solo si se usa dominio propio |
| Mantenimiento técnico | `[POR COMPLETAR]` | Horas mensuales estimadas |
| **TOTAL FIJO** | **`[POR COMPLETAR]`** |  |

### 4.3 Presupuesto de operación — costos variables

| Rubro | Valor por unidad/cliente (COP) | Observación |
| --- | ---: | --- |
| Consultas al proveedor LLM | `[POR COMPLETAR]` | Depende del proveedor y tokens |
| Almacenamiento adicional | `[POR COMPLETAR]` | Depende del plan |
| Soporte por cliente | `[POR COMPLETAR]` | Tiempo de atención |
| Mensajería/WhatsApp futuro | `[POR COMPLETAR]` | Fuera del MVP |
| **TOTAL VARIABLE ESTIMADO** | **`[POR COMPLETAR]`** |  |

**Datos que necesito del equipo para cerrar Finanzas:**

- Valor por hora de cada integrante o decisión de valorar el trabajo como
  aporte académico.
- Si ya se pagó dominio, hosting, herramientas o transporte.
- Planes actuales de Neon, Render, Vercel y OpenRouter.
- Moneda exigida por el curso: COP u otra.
- Si el presupuesto debe representar costo real o precio comercial del producto.

---

## 5. Caso de negocio — Sección 5: Riesgos

### 5.1 Inventario de riesgos

| Código | Riesgo | Probabilidad | Impacto | Nivel | Responsable | Mitigación |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Asis Altura no entrega el formato real del QR o los datos reales. | Probable | Crítico | Alto | Tech Lead | Mantener token opaco demo y parser aislado; solicitar muestra anonimizada. |
| R2 | Neon o Render entra en suspensión y genera demora en la primera consulta. | Probable | Moderado | Moderado | Tech Lead | Hacer warm-up antes de la demo y documentar cold start. |
| R3 | El navegador bloquea la cámara o el usuario no concede permisos. | Posible | Moderado | Moderado | Tech Lead | Permitir pegar captura, subir imagen y consultar por cédula. |
| R4 | La imagen está borrosa o no contiene un QR legible. | Posible | Moderado | Moderado | Tech Lead | Mostrar error claro y ofrecer alternativas. |
| R5 | `expiresAt` y el estado histórico se contradicen. | Posible | Crítico | Alto | Tech Lead | Calcular siempre el estado en backend desde `expiresAt`. |
| R6 | Datos demo se mezclan con datos reales en Neon. | Poco probable | Crítico | Moderado | Product Owner | Separar seed manual, migración y datos de producción; revisar antes de sembrar. |
| R7 | Se exponen datos personales en una respuesta pública. | Poco probable | Crítico | Moderado | Tech Lead | Devolver únicamente tipo, estado y fecha; revisar contratos. |
| R8 | El proveedor LLM gratuito cambia o deja de estar disponible. | Probable | Moderado | Moderado | Tech Lead | Mantener proveedores intercambiables y configurar modelo por variable de entorno. |
| R9 | La cobertura automática no cubre errores del QR. | Posible | Moderado | Moderado | `[POR COMPLETAR]` | Agregar happy path y alternativa por cada funcionalidad. |
| R10 | Falta evidencia de ceremonias o pruebas para la rúbrica. | Posible | Crítico | Alto | Scrum Master | Guardar actas, fotos, grabaciones y links en la carpeta de evidencias. |

### 5.2 Matriz de probabilidad e impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
| --- | --- | --- | --- | --- | --- |
| Seguro | Bajo | Moderado | Alto | Extremo | Extremo |
| Muy probable | Mínimo | Bajo | Moderado | Alto | Extremo |
| Posible | Mínimo | Bajo | Moderado | Moderado | Alto |
| Poco probable | Mínimo | Bajo | Bajo | Moderado | Alto |
| Raro | Mínimo | Mínimo | Bajo | Moderado | Alto |

### 5.3 Matriz RACI

| Actividad | Product Owner | Scrum Master | Tech Lead | Stakeholder Asis Altura |
| --- | --- | --- | --- | --- |
| Identificar riesgos | A | R | C | C |
| Priorizar riesgos | A | R | C | C |
| Decidir alcance del MVP | A | C | R | C |
| Implementar mitigaciones técnicas | I | C | R | I |
| Validar información real del QR | A | C | R | C |
| Ejecutar pruebas automáticas | I | C | R | I |
| Ejecutar pruebas de usabilidad | A | R | C | C |
| Aprobar resultado de la demo | A | R | C | C |

> Reemplazar los roles por nombres reales cuando el equipo los confirme.

---

## 6. Protocolo de pruebas de usabilidad

> Estas pruebas se planean en Sprint 2 y se ejecutan con usuarios en Sprint 3.
> No se deben presentar como ejecutadas hasta contar con participantes y
> evidencias.

### 6.1 Objetivo

Evaluar si un trabajador o empleador puede verificar un certificado de forma
autónoma, usando cédula, cámara, captura pegada o imagen cargada, entendiendo
correctamente el resultado de vigencia y sabiendo qué hacer cuando la consulta
falla.

### 6.2 Participantes

| Grupo | Cantidad objetivo | Perfil |
| --- | ---: | --- |
| Trabajadores | 3 | Personas que consultarían su propia certificación |
| Empleadores/contratistas | 3 | Personas que verificarían un trabajador |
| Personal administrativo | 1–2 | Personas que conocen el proceso actual |

`[POR COMPLETAR: participantes confirmados, consentimiento y fecha]`

### 6.3 Tareas

| ID | Tarea para el participante | Éxito esperado |
| --- | --- | --- |
| U-01 | Consultar un certificado usando una cédula demo válida. | Encuentra el menú, escribe la cédula e interpreta estado y fecha. |
| U-02 | Leer un QR válido desde la cámara. | Concede permiso, enfoca el QR y llega al resultado. |
| U-03 | Pegar una captura de QR con `Ctrl + V`. | Pega la imagen y obtiene el resultado sin usar cámara. |
| U-04 | Subir un archivo PNG/JPG con QR. | Selecciona la imagen correcta y obtiene el resultado. |
| U-05 | Consultar un QR no registrado. | Comprende que no está registrado y no interpreta el error como certificado válido. |
| U-06 | Consultar un certificado vencido. | Identifica que está vencido y reconoce la acción de renovación. |
| U-07 | Continuar sin conceder permiso de cámara. | Encuentra y usa la alternativa de cédula. |

### 6.4 Hipótesis y métricas

| Hipótesis | Métrica | Criterio objetivo |
| --- | --- | --- |
| H1: El usuario encuentra la consulta QR sin ayuda. | Tasa de éxito U-02/U-03/U-04 | ≥ 80% |
| H2: La alternativa por cédula es comprensible. | Tasa de éxito U-01/U-07 | ≥ 90% |
| H3: El resultado de vigencia es entendible. | Respuesta correcta a pregunta posterior | ≥ 90% |
| H4: El flujo no genera frustración excesiva. | SUS o escala de satisfacción 1–5 | Promedio ≥ 4 |
| H5: La consulta es suficientemente rápida. | Tiempo desde inicio hasta resultado | Medir; fijar umbral después del piloto |

### 6.5 Guion y preguntas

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

**Evidencias Sprint 3:**

- `[POR COMPLETAR: enlace a protocolo firmado o consentimiento]`
- `[POR COMPLETAR: grabaciones o fotografías]`
- `[POR COMPLETAR: tabla de resultados por participante]`
- `[POR COMPLETAR: análisis y conclusiones]`

---

## 7. Pruebas automáticas de software

### 7.1 Estrategia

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

### 7.2 Casos automáticos mínimos para completar

| ID | Caso | Tipo | Estado |
| --- | --- | --- | --- |
| AT-QR-01 | Devuelve un certificado válido para `demo-worker1-course`. | Unit/integración | `[POR COMPLETAR: implementar]` |
| AT-QR-02 | Devuelve `null` para `token-no-registrado`. | Unit/integración | `[POR COMPLETAR: implementar]` |
| AT-QR-03 | Acepta `alturia://certificate/demo-worker1-course`. | Unit | `[POR COMPLETAR: implementar]` |
| AT-QR-04 | Acepta URL con `/certificates/` o `?token=`. | Unit | `[POR COMPLETAR: implementar]` |
| AT-QR-05 | Rechaza payload vacío o inválido. | Unit | `[POR COMPLETAR: implementar]` |
| AT-QR-06 | Marca como `VALID` una fecha futura aunque `status` almacenado sea `EXPIRED`. | Unit | `[POR COMPLETAR: implementar]` |
| AT-QR-07 | Marca como `EXPIRED` una fecha pasada aunque `status` almacenado sea `VALID`. | Unit | `[POR COMPLETAR: implementar]` |
| AT-CED-01 | Conserva consulta válida por cédula. | Unit/integración | `[POR COMPLETAR: implementar]` |
| AT-CED-02 | Conserva respuesta no encontrada por cédula. | Unit/integración | `[POR COMPLETAR: implementar]` |

### 7.3 Comandos de validación

```bash
pnpm --filter api lint
pnpm --filter api run format:check
pnpm --filter api build
pnpm --filter api exec jest --runInBand
pnpm --filter widget lint
pnpm --filter widget build
pnpm --filter api exec prisma migrate deploy
```

### 7.4 Resultados conocidos al corte

| Validación | Resultado |
| --- | --- |
| Build API | Aprobado durante la implementación del Sprint 2 |
| Build widget | Aprobado durante la implementación del Sprint 2 |
| Lint API | Aprobado durante la implementación del Sprint 2 |
| Lint widget | Aprobado durante la implementación del Sprint 2 |
| Jest API existente | 1 suite aprobada, 1 prueba aprobada |
| Validación del esquema Prisma | Aprobada con `DATABASE_URL` configurada |
| Pruebas específicas QR | Pendientes de agregar/documentar |
| Cobertura (`test:cov`) | `[POR COMPLETAR: ejecutar y pegar porcentaje]` |

**Captura de CI:**

`[POR COMPLETAR: insertar captura del workflow de GitHub Actions del commit de entrega]`

**Enlace de ejecución CI:**

`[POR COMPLETAR: URL exacta de GitHub Actions]`

---

## 8. Evidencias de ceremonias

Por cada ceremonia guardar fecha, asistentes, decisiones, tareas y evidencia.
Se recomienda subir los archivos a una carpeta como
`wiki/evidencias/sprint-2/` o adjuntarlos en el tablero.

### Sprint Planning

| Campo | Información |
| --- | --- |
| Fecha | `[POR COMPLETAR]` |
| Asistentes | `[POR COMPLETAR]` |
| Sprint Goal | Implementar validación QR y mejorar confiabilidad de vigencia |
| Decisiones | `[POR COMPLETAR]` |
| Acta | `[POR COMPLETAR: enlace]` |
| Grabación/fotos | `[POR COMPLETAR: enlace]` |

### Daily meetings

| Fecha | Asistentes | Resumen | Evidencia |
| --- | --- | --- | --- |
| `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[enlace]` |
| `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[enlace]` |
| `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[enlace]` |

Agregar filas para cada daily realizada.

### Sprint Review

| Campo | Información |
| --- | --- |
| Fecha | `[POR COMPLETAR]` |
| Participantes del equipo | `[POR COMPLETAR]` |
| Cliente/stakeholder | `[POR COMPLETAR]` |
| Funcionalidades demostradas | Cédula, cámara QR, captura pegada, archivo QR |
| Feedback recibido | `[POR COMPLETAR]` |
| Evidencia | `[POR COMPLETAR: enlace a grabación, acta o capturas]` |

### Sprint Retrospective

| Qué salió bien | Qué se debe mejorar | Acción | Responsable |
| --- | --- | --- | --- |
| `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` |
| `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` | `[POR COMPLETAR]` |

---

## 9. Actualización de documentos anteriores

Cambios relevantes respecto al Sprint 1:

- HU-02 deja de ser solamente un stub visual: el widget ahora decodifica QR
  desde cámara e imágenes.
- Se agrega el contrato técnico de `publicToken`.
- Se agrega `POST /api/certificates/qr`.
- El estado del certificado se calcula desde `expiresAt`.
- La base de datos demo requiere aplicar la migración y ejecutar el seed
  contra Neon después del deployment.
- Se mantiene explícitamente fuera de alcance la descarga de PDF.

Documentos relacionados:

- [Visión del producto](./vision.md)
- [Sprint 0](./sprint_0.md)
- [Sprint 1](./sprint_1.md)
- [README técnico](../README.md)
- [Guía de despliegue](../DEPLOY.md)

---

## 10. Presentación y sustentación

### Presentación para el cliente

Estructura sugerida:

1. Problema y objetivo del Sprint 2.
2. Qué cambió desde el Sprint 1.
3. Demo de consulta por cédula.
4. Demo de QR desde cámara.
5. Demo de pegar captura y subir imagen.
6. Demo de QR vencido y QR inexistente.
7. Limitación actual: datos simulados y formato real pendiente.
8. Próximos pasos y solicitud concreta a Asis Altura.

**Presentación/diapositivas:** `[POR COMPLETAR: enlace]`

### Presentación para el profesor

| Área | Evidencia para mostrar |
| --- | --- |
| Desarrollo | Demo funcional del widget y endpoint QR |
| Caso de negocio | Presupuesto, riesgos y mitigaciones |
| Usabilidad | Protocolo, tareas, hipótesis y métricas |
| Automatización | CI, lint, builds, Jest y coverage |

**Fecha de sustentación:** `[POR COMPLETAR]`  
**Enlace de la presentación:** `[POR COMPLETAR]`  
**Integrantes asistentes:** `[POR COMPLETAR]`

---

## 11. Información pendiente solicitada al equipo

Para cerrar este documento antes de entregarlo, necesito:

1. Nombres y roles oficiales: PO, SM, TL y stakeholders.
2. Fecha de inicio, cierre y sustentación del Sprint 2.
3. Lista real de integrantes.
4. Enlaces a las tarjetas cerradas del Kanban.
5. Actas, fotos o grabaciones de Planning, Dailies, Review y Retrospective.
6. URL definitiva del widget actualizado y confirmación de que apunta al API
   correcto.
7. Confirmación de que la migración QR ya fue aplicada en Neon.
8. Confirmación de que el seed demo ya fue ejecutado en Neon.
9. Capturas de cámara, captura pegada, archivo subido, QR vencido y QR no
   encontrado.
10. Resultado de `pnpm --filter api run test:cov`.
11. Costo real o supuesto académico de las horas de trabajo.
12. Planes y costos reales de Neon, Render, Vercel, dominio y proveedor LLM.
13. Participantes previstos para las pruebas de usabilidad del Sprint 3.
14. Feedback recibido de Asis Altura o constancia de que no hubo respuesta.
