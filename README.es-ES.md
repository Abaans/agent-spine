

# agent-spine

**UNA ESTRUCTURA BASE para agentes de código.**

agent-spine es una estructura base para gestionar tu vida y trabajo a través de agentes de código con IA (Claude Code, Codex, Gemini CLI, Cursor, cualquiera de ellos) utilizando **archivos simples como único estado**. Sin bases de datos, sin dependencia de plugins, sin desviaciones de configuración por agente. Un solo `AGENTS.md` es el contrato; cada agente lee las mismas habilidades, la misma memoria, los mismos objetos tipados. Este es un sistema operativo personal basado en archivos.

## Por qué

La mayoría de las configuraciones de "productividad con IA" fracasan de una de tres maneras: el estado queda atrapado dentro de una sola herramienta, los agentes sobrescriben las propias notas del humano, o cada agente necesita sus propias instrucciones duplicadas. agent-spine soluciona las tres con convenciones, no con software:

1. **Contrato independiente del agente.** `AGENTS.md` es la única fuente de verdad. `CLAUDE.md` y `GEMINI.md` son plantillas mínimas de dos líneas que apuntan a él, por lo que los agentes que cargan automáticamente su propio archivo terminan siguiendo las mismas reglas.
2. **Habilidades portátiles.** Una habilidad es simplemente una carpeta con un `SKILL.md`. Cualquier agente la ejecuta leyendo el archivo y siguiendo su contenido; no se requiere un registro de plugins. La integración con comandos con barra diagonal es un atajo, nunca una dependencia.
3. **Límites de escritura entre humano y agente.** Cada carpeta de dominio se divide en `inputs/` (solo humano: los agentes nunca escriben aquí), `data/` (propiedad del agente, sobrescribe al actualizar), `objects/` (gestión compartida: los agentes pueden actualizar las claves del frontmatter, el cuerpo de la nota es tuyo) y `outputs/` (entregables del agente). El límite es una regla explícita que siguen los agentes, reforzada por revisión: simple, y sobrevive a cualquier cambio de herramienta.
4. **Objetos tipados.** Las notas que representan *cosas* (una tarea, un proyecto, una persona) llevan metadatos en YAML (frontmatter) que cumplen con un esquema sencillo (`OBJECT-MODEL.md`). Cualquier herramienta que pueda consultar el frontmatter — Obsidian Bases, un script, un agente — puede generar vistas sin tener que analizar texto libre.

## Estructura

```
AGENTS.md          # el contrato: quién eres, reglas, cómo funcionan las habilidades
CLAUDE.md          # plantilla mínima → AGENTS.md
GEMINI.md          # plantilla mínima → AGENTS.md
OBJECT-MODEL.md    # esquemas de frontmatter para notas tipadas
templates/         # una plantilla por tipo de objeto
toolbox/           # habilidades portátiles, una carpeta cada una
  today/SKILL.md
  weekly-review/SKILL.md
  refresh-domain/SKILL.md
work/              # dominio de ejemplo
  AGENTS.md        # tono del dominio + reglas
  inputs/          # datos base mantenidos por humanos (los agentes nunca escriben)
  data/            # JSON actualizado por agentes (seguro para sobrescribir)
  objects/         # notas tipadas (gestión compartida)
  outputs/         # entregables del agente
personal/          # segundo dominio de ejemplo, misma estructura
memory/            # hechos entre sesiones a los que los agentes pueden añadir información
```

## Inicio rápido

1. Clona el repositorio y edita `AGENTS.md`: completa quién eres, tus dominios y tus reglas innegociables.
2. Renombra/añade carpetas de dominio para que coincidan con tu vida (`work/`, `freelance/`, `health/`…). Mantén la estructura de cuatro subcarpetas.
3. Coloca tus datos base en la carpeta `inputs/` de cada dominio (objetivos, listas de proyectos, contactos).
4. Apunta cualquier agente de código a la raíz del repositorio y ejecuta una habilidad: *"lee `toolbox/today/SKILL.md` y síguela."*

## El patrón de reglas innegociables

El corazón del contrato es una lista numerada corta de reglas estrictas que todo agente debe cumplir. El conjunto inicial en `AGENTS.md`:

1. `inputs/` es mantenido por humanos: los agentes nunca escriben en él.
2. Las comunicaciones en tu nombre son **solo borradores**: el agente redacta, tú envías.
3. Dinero: el agente muestra los costos, tú ejecutas las transacciones.
4. Conectores externos (correo, calendario, gestores de incidencias) son **solo fuentes**: lee de ellos, nunca almacenes estado en ellos.

Adáptalas, pero mantén la sección: es la diferencia entre un agente que asiste y uno que se apodera silenciosamente de tu identidad.

## Estado

Etapa temprana. Extraído de un sistema personal que ha estado en uso diario; las convenciones son estables, pero las herramientas que las rodean (paneles, scripts de sincronización) aún no se incluyen. Se aceptan incidencias y PRs.

## Licencia

MIT
