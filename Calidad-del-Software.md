# Calidad del Software

Con el objetivo de mantener un código consistente, legible y mantenible, el proyecto Alturia utiliza herramientas de análisis estático, formateo y validación automática.

## Comandos utilizados para control de calidad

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
- Los archivos de NestJS conservan los sufijos correspondientes a su responsabilidad:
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

### TypeScript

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

### Oxlint

Los proyectos `dashboard` y `widget` utilizan **Oxlint** para realizar análisis estático del frontend.

Su configuración incorpora reglas para React y TypeScript, incluyendo validaciones relacionadas con React Hooks.

## Integración continua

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

## Flujo de trabajo

Los cambios se desarrollan en ramas independientes y posteriormente se integran a `main` mediante Pull Requests.

Como parte del trabajo de calidad del software se creó la rama `quality-software-daniel`, donde se realizaron las siguientes mejoras:

- Incorporación de convenciones de nombramiento verificables mediante ESLint.
- Separación de `lint` y `lint:fix`.
- Incorporación de `format:check`.
- Configuración de Prettier para compatibilidad entre Windows y Linux.

Estas modificaciones fueron integradas mediante el Pull Request **#29 - Improve API code quality configuration**.

Antes del merge, los checks automáticos de GitHub Actions finalizaron correctamente y el Pull Request no presentó conflictos con `main`.

## Referencias

- TypeScript ESLint - Naming Convention: https://typescript-eslint.io/rules/naming-convention/
- ESLint: https://eslint.org/docs/latest/
- Prettier: https://prettier.io/docs/options
- TypeScript - Strict: https://www.typescriptlang.org/tsconfig/strict.html
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow