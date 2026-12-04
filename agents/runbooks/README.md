---
title: Los runbooks (el CÓMO)
Estado: vigente
Autor: Jeff Aporta
tags: [agents, runbooks]
aliases: [runbooks]
---

# Los runbooks (el CÓMO)

Los **runbooks** describen el CÓMO: los encargos repetibles ya resueltos, con pasos numerados, verificación por paso y qué hacer si falla.

> El estándar completo: [estandar-homogenizacion.md](../specs/estandar-homogenizacion.md).

## Lo que ya hay en el repo (se indexa aquí, no se mueve)

| Documento | Para qué sirve |
|---|---|
| [runbooks/README.md](../../runbooks/README.md) | Runbooks = encargos repetibles ya resueltos, escritos para que **cualquier modelo** los ejecute igual (estándar de agentes, `specs/estandar-agentes.md` §5). Cada uno: pasos numerados, un script por… |
| [runbooks/gate-verde-iswc.md](../../runbooks/gate-verde-iswc.md) | Encargo: dejar `deno task test:all` en verde en una app ISWC (kit `iswc-base` por CDN; tipo de proyecto LIB o APP). |
