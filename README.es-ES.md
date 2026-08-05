

# Solid Typed Routes Plugin

Un plugin de Vite para generar rutas tipadas para aplicaciones Solid.js. Este plugin también crea validación de parámetros de búsqueda si exportas un objeto `searchParams` desde la ruta.

## Repositorio de Github

Si aún no estás aquí, consulta el repositorio de Github [AQUÍ](https://github.com/alfredomariamilano/solid-typed-router)

## Demo

Consulta una demostración funcional en Stackblitz [AQUÍ](https://stackblitz.com/github/alfredomariamilano/solid-hack-typed-routes?file=README.md)

## Instalación

Este plugin aún está en desarrollo activo. Para probarlo, instálalo mediante
```bash
npm i @bizarreal/vite-plugin-solid-typed-router --save-dev
```

## Uso

Agrega el plugin a tu configuración de Vite:
```typescript
import { defineConfig } from 'vite';
import solid from 'vite-plugin-solid';
import { solidTypedRouterPlugin } from '@bizarreal/vite-plugin-solid-typed-router';

export default defineConfig({
  plugins: [
    solid(),
    solidTypedRouterPlugin({
      // options
    }),
  ],
});
```

## Opciones

El plugin acepta las siguientes opciones:

- routesDefinitions (predeterminado: `[]`): Array de definiciones de rutas.
- searchParamsSchemas (predeterminado: `{}`): Definición de los esquemas de parámetros de búsqueda.
- root (predeterminado: `process.cwd()`): El directorio raíz del proyecto.
- routesPath (predeterminado: `'src/routes'`): La ruta al directorio de rutas.
- typedRouterPath (predeterminado: `'src/typedRouter.gen.ts'`): La ruta al archivo de rutas tipadas.
- typedSearchParamsPath (predeterminado: `'src/typedSearchParams.gen.ts'`): La ruta al archivo de parámetros de búsqueda tipados.
- replacements (predeterminado: `{ ':': '$', '*': '$$', '.': '_dot_', '-': '_dash_', '+': '_plus_' }`): Reemplazos personalizados para parámetros de ruta y nombres de ruta.

## Validación de Parámetros de Búsqueda

Si exportas un objeto searchParams desde una ruta, el plugin creará automáticamente la validación de parámetros de búsqueda para esa ruta. Necesitas tener `valibot` >= 1 instalado. Hazlo ejecutando `npm i valibot@^1.0.0-beta.5`.
```typescript
import { createSearchParams } from "@/generated/typedRouter.gen"
import { object, optional, pipe, string, transform } from "valibot"

const searchParamsSchema = optional(
    object({
      thing: string(),
    }),
    {
      thing: 'thing',
    },
  )

export const searchParams = createSearchParams('/thisroute', searchParamsSchema)
```

Si deseas usar los parámetros de búsqueda desde otras rutas distintas a la actual, puedes importar el archivo generado `typedSearchParams.gen.ts` en el punto de entrada de tu aplicación
```typescript
import '~/typedSearchParams.gen.ts'
```
o bien tendrás que precargar la ruta
```typescript
// The example is in Solid Start
import type { RouteDefinition } from '@solidjs/router'

export const route = {
  preload() {
    // do anything  or nothing at all
  } as RouteDefinition
}
```

## Recomendaciones

Recomiendo a los usuarios agregar `**/*.gen.ts` (o las rutas específicas que utilicen para los archivos generados) a su `.gitignore`.
