---
title: AGENTS.md — ISWC Diagrams
tags: [iswc-diagrams, raiz]
aliases: [AGENTS, agents]
---

# AGENTS.md — ISWC Diagrams

Punto de entrada para cualquier agente. App de web components sobre el kit **iswc-base**, creada con
`create-iswc-app` (estándar **iswc-foundation**): misma estructura, mismas tareas y mismas reglas que
todas las apps iswc.

## Antes de tocar código

1. [[transversales/iswc-diagrams/specs/README|specs/README.md]] → [[transversales/iswc-diagrams/specs/especificar-what|specs/especificar-what.md]].
   Componentes del kit disponibles: [[transversales/iswc-diagrams/specs/iswc/kit/catalog|specs/iswc/kit/catalog.md]] (no reinventes ninguno).
2. La spec fundación del área (`specs/foundation/NN-*.md`).
3. La skill de la tarea en [[transversales/iswc-diagrams/specs/iswc/README|specs/iswc/]] (componente, demo, vista, pin).

## Dónde está cada cosa

- Índice de la documentación: [`docs/README.md`](docs/README.md) · visor: [`docs/index.html`](docs/index.html)
  · las tres vistas: [`docs/020-Vistas/010-Vistas-y-estudio.md`](docs/020-Vistas/010-Vistas-y-estudio.md).
- Cada vista de `view/` tiene su `index.html` (el índice de la vista) y su `README.md` (el alcance y el
  contrato): [`view/vistas/`](view/vistas/README.md) · [`view/editores/`](view/editores/README.md) ·
  [`view/estudio/`](view/estudio/README.md).
- Material de los agentes: [`agents/specs/`](agents/specs/README.md) (el QUÉ) ·
  [`agents/runbooks/`](agents/runbooks/README.md) (el CÓMO) · [`agents/scripts/`](agents/scripts/README.md)
  (las herramientas). El estándar de estructura, resumido en
  [`agents/specs/estandar-homogenizacion.md`](agents/specs/estandar-homogenizacion.md).

## Comandos

```bash
deno install                 # dependencias (npm: por deno.json; sin package.json)
deno run -A scripts/gen-import-map.mjs --escribir   # regenera el import map (kit con tipos)
deno task icons              # íconos usados (+ extra de dl.js) → assets/iconify/<set>/<n>.svg (va dentro de build)
deno task build              # icons + src/ + view/ → dist/cdn/ (SCSS, ?v=<hash>, registrador)
deno task dev                # build en vigilancia
deno task serve              # http://127.0.0.1:4310/
deno task check              # typecheck
deno task test:all           # build → check → pin → test:health → test:e2e (cooldown x600)
deno task pin                # inventario de pines (un SHA, sin refs mutables)
deno task pin --nuevo=<sha40|ultimo> && deno task vendor:ISWC   # subir el kit
deno task sync:entregable    # solo si existe el par _entregable: gate en verde → copia
```

## Reglas duras

1. Vanilla + Web Components, Deno. Cero React/MUI/JSX/Babel, cero bundler en runtime.
2. UI con el kit (`iswc-*`): no reinventar botones, campos, diálogos, tablas, toasts, iconos ni formatos.
3. Colores solo por tokens `--iswc-*`; estilos en `.scss` hermano del componente.
4. Cada componente: `.ts` + `.scss` + `.md` + `.json`, registrado UNA vez en `src/js/kit-tags.ts` y en
   `view/demo/manifest.json`.
5. Tipos con Zod en `src/js/consts/schemas/*.schemas.ts`; datos externos se parsean, nunca `as`.
6. Pines fijos: un SHA de 40 hex del kit en toda la app; tools vendorizadas al mismo SHA. Nunca `@main`.
6.bis. El bloque `imports` de `deno.json` mapea el kit a sus fuentes `.ts` (con tipos): lo genera
   `scripts/gen-import-map.mjs`; si se toca el pin o se usa un módulo nuevo del kit, se regenera.
7. `src/vendor/` no se edita: se cambia en el kit y se re-vendoriza (`deno task vendor:ISWC`).
8. Specs WHAT primero; pruebas de caja negra en `tests/` con el formato común del kit.
9. Íconos: `<iswc-icon icon="set:nombre">` con el id literal; viven en `assets/` (no se piden a mano a la
   API). Un id armado en ejecución va en `extra` de `assets/dl.js`. Detalle: `10-iconos.md` del estándar.
10. Hecho = `deno task test:all` en verde.
11. Estructura del estudio: `docs/` con índice (`README.md`) y visor (`index.html`), `agents/` con
    `specs|runbooks|scripts`, este `AGENTS.md` como índice sin huérfanos, y cada vista de `view/` (la
    galería `view/demo/` no es una vista) con `index.html` y `README.md`. Detalle:
    [`agents/specs/estandar-homogenizacion.md`](agents/specs/estandar-homogenizacion.md).

## Layout

```
iswc-diagrams/
├── index.html                  ← shell (<iswd-app>)
├── deno.json · tsconfig.json   ← `iswc.host`: dónde se publica la app
├── assets/                     ← dl.js (rutas) · iconify/<set>/<n>.svg
├── src/
│   ├── js/
│   │   ├── iswc.ts             ← pin canónico del kit
│   │   ├── kit-tags.ts         ← REGISTRO ÚNICO de tags (kit, app, vistas)
│   │   ├── boot.ts             ← tema antes del primer pintado (script plano)
│   │   ├── base/               ← componente.ts, zod.ts, props-registro.ts
│   │   ├── consts/schemas/     ← *.schemas.ts (Zod; los tipos salen de aquí)
│   │   ├── core/ · dominio/    ← lógica compartida sin DOM
│   │   ├── demo/               ← lo que la app añade al shell de la galería (?s= e interruptor de estilo)
│   │   └── components/iswd/    ← componentes transversales + all.ts
│   ├── styles/                 ← _tokens.scss, _mixins.scss, app.scss
│   ├── utils/build.ts          ← build
│   └── vendor/iswc-base/       ← tools del kit (no editar)
├── view/vistas/                ← los componentes que DIBUJAN (17 diagramas + el lightbox): index.html, README.md, components/
├── view/editores/              ← los componentes que además EDITAN (iswd-er-editor): index.html, README.md, components/
├── view/estudio/               ← la app que abre un diagrama por enlace: index.html, README.md, view.html (visor), edit.html (editor)
├── view/demo/                  ← galería de componentes (manifest.json)
├── docs/                       ← la documentación: README.md (índice), index.html (visor), 010-General/, 020-Vistas/, 999-Adjuntos/
├── agents/                     ← el material de los agentes: specs/ (el QUÉ), runbooks/ (el CÓMO), scripts/ (las herramientas)
├── scripts/{build,gate,vendor}/
├── tests/<area>/*.test.ts      ← pruebas (formato común del kit)
├── specs/                      ← FOUNDATION, W2H, especificar-what, foundation/, iswc/
└── dist/cdn/                   ← artefactos del build (se versionan: es lo que se sirve)
```

<!-- INICIO-INDEX-DOCS -->

## Documentos (índice)

> Los `.md` de la espina documental del repo (raíz, `docs/`, `agents/`, `specs/`, `runbooks/`),
> con lo que sirve cada uno. Los huérfanos los comprueba el verificador de estructura.

### Raíz

| Documento | Para qué sirve |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Contrato completo en [[transversales/iswc-diagrams/AGENTS|AGENTS.md]]. Estándar común de las apps ISWC: [iswc-foundation](https://github.com/Jeff-Aporta/is-webcomponents/blob/92208c8e9e9bca9e0fa6fa… |
| [README.md](README.md) | Diagramas de web components (vanilla, sin framework) para el ecosistema ISWC: flujo, secuencia, clases, estados, ER, componentes, bloques, Gantt, línea de tiempo, mapa mental, org chart, Sankey, cu… |

### `docs/` (documentación)

| Documento | Para qué sirve |
|---|---|
| [docs/README.md](docs/README.md) | Diagramas de web components (vanilla, sin framework) para el ecosistema ISWC: flujo, secuencia, clases, estados, ER, componentes, bloques, Gantt, línea de tiempo, mapa mental, org chart, Sankey, cu… |
| [docs/010-General/010-Que-es.md](docs/010-General/010-Que-es.md) | Diagramas de web components (vanilla, sin framework) para el ecosistema ISWC: flujo, secuencia, clases, estados, ER, componentes, bloques, Gantt, línea de tiempo, mapa mental, org chart, Sankey, cu… |
| [docs/020-Vistas/010-Vistas-y-estudio.md](docs/020-Vistas/010-Vistas-y-estudio.md) | Este repo es un **plugin** del kit `iswc-base`: publica componentes `iswd-*` que cualquier app carga con `iswcLoader.loadPlugin`. Sus "vistas" son las carpetas de `view/`, y cada una se abre por su… |

### `agents/` (material de los agentes)

| Documento | Para qué sirve |
|---|---|
| [agents/runbooks/README.md](agents/runbooks/README.md) | Los **runbooks** describen el CÓMO: los encargos repetibles ya resueltos, con pasos numerados, verificación por paso y qué hacer si falla. |
| [agents/scripts/README.md](agents/scripts/README.md) | Los **scripts** son las herramientas: escaneos, verificadores y pins. Con `--ayuda`, salida JSON y códigos 0/1/2. |
| [agents/specs/README.md](agents/specs/README.md) | Las **specs** describen el QUÉ: el comportamiento observable, los contratos y los criterios de aceptación. Sobreviven a los refactors. |
| [agents/specs/estandar-homogenizacion.md](agents/specs/estandar-homogenizacion.md) | 1. **`docs/`**: la documentacion del repo, en un sitio. `docs/README.md` es el indice (una tabla `Documento | Para que sirve` con todos los `.md` de `docs/`), `docs/index.html` es el visor (estatic… |

### `specs/` (specs WHAT)

| Documento | Para qué sirve |
|---|---|
| [specs/FOUNDATION.md](specs/FOUNDATION.md) | 1. **Fuente única**: `specs/foundation/*.md`. El estándar de cómo se escriben: [[transversales/iswc-diagrams/specs/especificar-what|especificar-what.md]]. 2. **Prioridad**: `[W-*]` primero; `[HW-*]… |
| [specs/README.md](specs/README.md) | **Normativo**: [[transversales/iswc-diagrams/specs/FOUNDATION|FOUNDATION.md]], [[transversales/iswc-diagrams/specs/W2H|W2H.md]] y [[transversales/iswc-diagrams/specs/foundation/README|foundation/]]… |
| [specs/W2H.md](specs/W2H.md) | Antes de cerrar cualquier cambio observable: lo que el usuario ve o puede hacer, un estado, un mensaje, un componente o vista nuevos (o su API pública: tag, atributos, props, eventos), una llamada… |
| [specs/especificar-what.md](specs/especificar-what.md) | Copia sembrada por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Todas las apps ISWC especifican y prueban igual, para que cualquier agente, en cualquier sesión, siga lo mismo. |
| [specs/foundation/10-plataforma.md](specs/foundation/10-plataforma.md) | ISWC Diagrams es una aplicación estática (HTML + módulos ES servidos tal cual, sin framework) construida con el kit iswc-base (`iswc-*`) y componentes propios `iswd-*`. |
| [specs/foundation/20-componentes-y-vistas.md](specs/foundation/20-componentes-y-vistas.md) | La app es una única página hecha de piezas con nombre propio (`<iswd-…>`) sobre el kit iswc-base. Cada pieza muestra una parte concreta, recibe datos (atributos o `props`) y avisa hacia arriba con… |
| [specs/foundation/30-galeria-y-estilos.md](specs/foundation/30-galeria-y-estilos.md) | La galería es la demo de la app: una ficha por componente (`iswc-preview/v1`), el catálogo en la barra lateral y el estado en la URL (`?s=`). La app no reimplementa la galería: usa la del kit (`<is… |
| [specs/foundation/70-pruebas-gate-y-sync.md](specs/foundation/70-pruebas-gate-y-sync.md) | Ningún cambio llega al entregable sin la batería COMPLETA en verde. Las pruebas son la especificación ejecutable: si `src/` y `view/` se reconstruyen, el catálogo de la sección 6 dice qué debe segu… |
| [specs/foundation/README.md](specs/foundation/README.md) | Desde estas specs se reconstruye la app ([[transversales/iswc-diagrams/specs/FOUNDATION|../FOUNDATION.md]]); se mantienen con [[transversales/iswc-diagrams/specs/W2H|../W2H.md]]. Prioridad: WHAT >… |
| [specs/foundation/_BRIEF.md](specs/foundation/_BRIEF.md) | Objetivo: specs AUTOSUFICIENTES. Si `src/` y `view/` se borran, agentes HOW «ciegos» deben poder reconstruir la app SOLO con estas specs (con patrones nuevos si quieren), cumpliendo todo lo exigido… |
| [specs/iswc/README.md](specs/iswc/README.md) | Copias sembradas por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Son el estándar común de TODAS las apps ISWC: si una regla cambia, cambia en el kit y se vuelve a sembrar. |
| [specs/iswc/actualizar-pin.md](specs/iswc/actualizar-pin.md) | Los pines son **fijos**: un único SHA de 40 hex ya publicado, igual en todo HTML/TS. Nunca `@main`, `@latest`, SHA corto, GitHub Pages ni ramas en raw. El kit no escribe en la app: la app se actual… |
| [specs/iswc/demo-componente.md](specs/iswc/demo-componente.md) | La galería (`view/demo/index.html`) lee `view/demo/manifest.json`, valida cada `.json` con Zod (`src/js/consts/schemas/demo.schemas.ts`; la forma canónica completa es `@iswc/component-schemas`) y l… |
| [specs/iswc/nueva-vista.md](specs/iswc/nueva-vista.md) | Referencia viva: `view/hola/`. Cada vista es un mini-proyecto autocontenido. |
| [specs/iswc/nuevo-componente.md](specs/iswc/nuevo-componente.md) | Referencia viva: `<iswd-hola>` (`view/hola/components/`). Copia su forma. |
| [specs/iswc/kit/PROMPT.md](specs/iswc/kit/PROMPT.md) | Utiliza **ISWC** exclusivamente mediante **CDN** (o copia local vía `/iswc-base:local`). |
| [specs/iswc/kit/SKILL.md](specs/iswc/kit/SKILL.md) | name: iswc-base description: >- Obliga a reusar el kit iswc-* (Jeff-Aporta/is-webcomponents) al fundar o extender apps de web components sin framework. Usar cuando hay CDN loader.min.mjs / is-base… |
| [specs/iswc/kit/catalog.md](specs/iswc/kit/catalog.md) | Fuente viva: regenerar con `node scripts/sync-skill-catalog.mjs`. Skill general: [[transversales/iswc-diagrams/specs/iswc/kit/SKILL|SKILL.md]] · Runtime sin tag: [[transversales/iswc-diagrams/specs… |
| [specs/iswc/kit/reference.md](specs/iswc/kit/reference.md) | Usar este mapa al elegir tag. API exacta: MD del módulo en el repo. |
| [specs/iswc/kit/tools/build.md](specs/iswc/kit/tools/build.md) | Fundar una app nueva o extender una existente reusando el kit `is-*` por CDN (o por copia local si la app ya corrió [[transversales/iswc-diagrams/specs/iswc/kit/tools/local|/iswc-base:local]]). |
| [specs/iswc/kit/tools/local.md](specs/iswc/kit/tools/local.md) | Preferir copias **locales** del kit (JS + CSS) sobre CDN para una app consumidora, con CDN solo como fallback. |
| [specs/iswc/kit/tools/migrate.md](specs/iswc/kit/tools/migrate.md) | Convertir un frontend con framework (React, MUI, Svelte, Vue, Angular, etc.) a vanilla JS + `iswc-base`, eliminando la dependencia del framework. |
| [specs/iswc/kit/tools/runtime.md](specs/iswc/kit/tools/runtime.md) | Herramientas del kit que **no** son tags `iswc-*`. Los agentes deben conocerlas igual que el catálogo de componentes: no reinventar loader, hydrate MD, caché ni `IswcUi`. |

### `runbooks/` (encargos repetibles)

| Documento | Para qué sirve |
|---|---|
| [runbooks/README.md](runbooks/README.md) | Runbooks = encargos repetibles ya resueltos, escritos para que **cualquier modelo** los ejecute igual (estándar de agentes, `specs/estandar-agentes.md` §5). Cada uno: pasos numerados, un script por… |
| [runbooks/gate-verde-iswc.md](runbooks/gate-verde-iswc.md) | Encargo: dejar `deno task test:all` en verde en una app ISWC (kit `iswc-base` por CDN; tipo de proyecto LIB o APP). |

<!-- FIN-INDEX-DOCS -->
