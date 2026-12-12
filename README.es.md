[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextTask

[Flujo de trabajo y criterios de aceptación (inglés)](docs/WORKFLOW.md)

> Este repositorio público de documentación se basa en la especificación del Framework. La implementación, la publicación y la preparación operativa requieren una revisión por separado. Se conservan el material y el historial originales del Framework.
>
> [Especificación original](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md) · [Planificación y análisis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextTask)

> **Estándar de localización:** El inglés es el idioma canónico, predeterminado y de respaldo. El selector ofrece las ocho versiones de la documentación. [Política de HCC](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Dependencias del repositorio y del módulo

- **Repositorio de producto independiente:** [NextTask](https://github.com/human-centered-computing/nexttask)
- [Catálogo de repositorios del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Módulos y repositorios relacionados (referencias de diseño, no pruebas de integración en funcionamiento):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.md)
- [NextProject](https://github.com/human-centered-computing/nextproject) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md)

## Propósito

Espacio de NextLife para asignar tareas, seguir estados, fijar plazos y coordinar equipos.

## Integración de comentarios y reparto de responsabilidades

Cada comentario entrante se evalúa para **(1) respuesta**, **(2) tarea operativa** y **(3) proyecto de transformación institucional**. NextTask gestiona **solo las tareas operativas** cuando se justifica una asignación ejecutable. Cada tarea enlaza su comentario original, la unidad responsable, el plazo, las actualizaciones y la evidencia de finalización. Si no se requiere una tarea, se documenta el motivo en la evaluación original sin abrir una tarea ficticia.

Un problema recurrente o estructural puede exigir una acción inmediata en NextTask y un proyecto a largo plazo en [NextProject](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md). NextProject también puede crear aquí tareas de implementación enlazadas. Completar una tarea no cierra el comentario ni demuestra una mejora duradera. La recepción de comentarios y las integraciones automáticas son propuestas, no funciones desplegadas aquí.

## Arquitectura

La configuración, las interfaces y las integraciones específicas de esta aplicación se mantienen aquí. Los componentes compartidos de código abierto de Core deben conservar su versionado independiente y referenciarse mediante el [catálogo central de Core](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) en lugar de copiarse en este módulo.

## Trabajo existente

El repositorio personal NextLife contiene un [espacio de trabajo existente para la aplicación NextTask](https://github.com/muratdelen/NextLife/tree/main/apps/NextTask). Sirve de referencia para una evaluación y migración posteriores; **su código fuente y configuración no se han copiado aquí**. Revisa las dependencias, licencias, privacidad y secretos antes de cualquier migración.

**Estado:** Solo estructura documental; este repositorio aún no contiene la implementación migrada de la aplicación.
