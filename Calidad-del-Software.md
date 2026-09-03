# Calidad del Software

Con el objetivo de mantener un código consistente, legible y mantenible, el proyecto Alturia utiliza herramientas de análisis estático, formateo y validación automática. Estas herramientas permiten establecer criterios comunes para el equipo y detectar problemas antes de integrar cambios al proyecto.

## Comandos utilizados para control de calidad

Los principales comandos utilizados para revisar la calidad del código son:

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

## Estándares utilizados para revisar el código

### ESLint y TypeScript ESLint

En el API se utiliza **ESLint** junto con **TypeScript ESLint** para realizar análisis estático del código.

La configuración utiliza las reglas recomendadas de ESLint y `recommendedTypeChecked` de TypeScript ESLint, permitiendo realizar validaciones que tienen en cuenta la información de tipos.

Adicionalmente, se configuró la regla `@typescript-eslint/naming-convention` para verificar automáticamente las convenciones de nombramiento del proyecto.

Las principales convenciones utilizadas son:

- Variables, funciones y parámetros: `camelCase`.
- Clases y tipos: `PascalCase`.
- Constantes: se permite `UPPER_CASE`, además de los formatos requeridos según su función dentro del framework.
- Los archivos de NestJS conservan los sufijos correspondientes a su responsabilidad, por ejemplo:
  - `*.controller.ts`
  - `*.service.ts`
  - `*.module.ts`
  - `*.spec.ts`
  - `*.schema.ts`

De esta manera, las convenciones de nombres pueden ser verificadas automáticamente por ESLint y no dependen únicamente de la revisión manual del desarrollador.

### Prettier

**Prettier** es utilizado para mantener un formato uniforme en el código del API.

La configuración utilizada es:

```json
{
  "trailingComma": "all",
  "endOfLine": "auto"
}