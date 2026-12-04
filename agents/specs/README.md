---
title: Las specs (el QUÉ)
Estado: vigente
Autor: Jeff Aporta
tags: [agents, specs]
aliases: [specs]
---

# Las specs (el QUÉ)

Las **specs** describen el QUÉ: el comportamiento observable, los contratos y los criterios de aceptación. Sobreviven a los refactors.

> El estándar completo: [estandar-homogenizacion.md](../specs/estandar-homogenizacion.md).

## Lo que ya hay en el repo (se indexa aquí, no se mueve)

| Documento | Para qué sirve |
|---|---|
| [specs/FOUNDATION.md](../../specs/FOUNDATION.md) | 1. **Fuente única**: `specs/foundation/*.md`. El estándar de cómo se escriben: [[transversales/iswc-diagrams/specs/especificar-what|especificar-what.md]]. 2. **Prioridad**: `[W-*]` primero; `[HW-*]… |
| [specs/README.md](../../specs/README.md) | **Normativo**: [[transversales/iswc-diagrams/specs/FOUNDATION|FOUNDATION.md]], [[transversales/iswc-diagrams/specs/W2H|W2H.md]] y [[transversales/iswc-diagrams/specs/foundation/README|foundation/]]… |
| [specs/W2H.md](../../specs/W2H.md) | Antes de cerrar cualquier cambio observable: lo que el usuario ve o puede hacer, un estado, un mensaje, un componente o vista nuevos (o su API pública: tag, atributos, props, eventos), una llamada… |
| [specs/especificar-what.md](../../specs/especificar-what.md) | Copia sembrada por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Todas las apps ISWC especifican y prueban igual, para que cualquier agente, en cualquier sesión, siga lo mismo. |
| [specs/foundation/10-plataforma.md](../../specs/foundation/10-plataforma.md) | ISWC Diagrams es una aplicación estática (HTML + módulos ES servidos tal cual, sin framework) construida con el kit iswc-base (`iswc-*`) y componentes propios `iswd-*`. |
| [specs/foundation/20-componentes-y-vistas.md](../../specs/foundation/20-componentes-y-vistas.md) | La app es una única página hecha de piezas con nombre propio (`<iswd-…>`) sobre el kit iswc-base. Cada pieza muestra una parte concreta, recibe datos (atributos o `props`) y avisa hacia arriba con… |
| [specs/foundation/30-galeria-y-estilos.md](../../specs/foundation/30-galeria-y-estilos.md) | La galería es la demo de la app: una ficha por componente (`iswc-preview/v1`), el catálogo en la barra lateral y el estado en la URL (`?s=`). La app no reimplementa la galería: usa la del kit (`<is… |
| [specs/foundation/70-pruebas-gate-y-sync.md](../../specs/foundation/70-pruebas-gate-y-sync.md) | Ningún cambio llega al entregable sin la batería COMPLETA en verde. Las pruebas son la especificación ejecutable: si `src/` y `view/` se reconstruyen, el catálogo de la sección 6 dice qué debe segu… |
| [specs/foundation/README.md](../../specs/foundation/README.md) | Desde estas specs se reconstruye la app ([[transversales/iswc-diagrams/specs/FOUNDATION|../FOUNDATION.md]]); se mantienen con [[transversales/iswc-diagrams/specs/W2H|../W2H.md]]. Prioridad: WHAT >… |
| [specs/foundation/_BRIEF.md](../../specs/foundation/_BRIEF.md) | Objetivo: specs AUTOSUFICIENTES. Si `src/` y `view/` se borran, agentes HOW «ciegos» deben poder reconstruir la app SOLO con estas specs (con patrones nuevos si quieren), cumpliendo todo lo exigido… |
| [specs/iswc/README.md](../../specs/iswc/README.md) | Copias sembradas por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Son el estándar común de TODAS las apps ISWC: si una regla cambia, cambia en el kit y se vuelve a sembrar. |
| [specs/iswc/actualizar-pin.md](../../specs/iswc/actualizar-pin.md) | Los pines son **fijos**: un único SHA de 40 hex ya publicado, igual en todo HTML/TS. Nunca `@main`, `@latest`, SHA corto, GitHub Pages ni ramas en raw. El kit no escribe en la app: la app se actual… |
| [specs/iswc/demo-componente.md](../../specs/iswc/demo-componente.md) | La galería (`view/demo/index.html`) lee `view/demo/manifest.json`, valida cada `.json` con Zod (`src/js/consts/schemas/demo.schemas.ts`; la forma canónica completa es `@iswc/component-schemas`) y l… |
| [specs/iswc/nueva-vista.md](../../specs/iswc/nueva-vista.md) | Referencia viva: `view/hola/`. Cada vista es un mini-proyecto autocontenido. |
| [specs/iswc/nuevo-componente.md](../../specs/iswc/nuevo-componente.md) | Referencia viva: `<iswd-hola>` (`view/hola/components/`). Copia su forma. |
| [specs/iswc/kit/PROMPT.md](../../specs/iswc/kit/PROMPT.md) | Utiliza **ISWC** exclusivamente mediante **CDN** (o copia local vía `/iswc-base:local`). |
| [specs/iswc/kit/SKILL.md](../../specs/iswc/kit/SKILL.md) | name: iswc-base description: >- Obliga a reusar el kit iswc-* (Jeff-Aporta/is-webcomponents) al fundar o extender apps de web components sin framework. Usar cuando hay CDN loader.min.mjs / is-base… |
| [specs/iswc/kit/catalog.md](../../specs/iswc/kit/catalog.md) | Fuente viva: regenerar con `node scripts/sync-skill-catalog.mjs`. Skill general: [[transversales/iswc-diagrams/specs/iswc/kit/SKILL|SKILL.md]] · Runtime sin tag: [[transversales/iswc-diagrams/specs… |
| [specs/iswc/kit/reference.md](../../specs/iswc/kit/reference.md) | Usar este mapa al elegir tag. API exacta: MD del módulo en el repo. |
| [specs/iswc/kit/tools/build.md](../../specs/iswc/kit/tools/build.md) | Fundar una app nueva o extender una existente reusando el kit `is-*` por CDN (o por copia local si la app ya corrió [[transversales/iswc-diagrams/specs/iswc/kit/tools/local|/iswc-base:local]]). |
| [specs/iswc/kit/tools/local.md](../../specs/iswc/kit/tools/local.md) | Preferir copias **locales** del kit (JS + CSS) sobre CDN para una app consumidora, con CDN solo como fallback. |
| [specs/iswc/kit/tools/migrate.md](../../specs/iswc/kit/tools/migrate.md) | Convertir un frontend con framework (React, MUI, Svelte, Vue, Angular, etc.) a vanilla JS + `iswc-base`, eliminando la dependencia del framework. |
| [specs/iswc/kit/tools/runtime.md](../../specs/iswc/kit/tools/runtime.md) | Herramientas del kit que **no** son tags `iswc-*`. Los agentes deben conocerlas igual que el catálogo de componentes: no reinventar loader, hydrate MD, caché ni `IswcUi`. |
