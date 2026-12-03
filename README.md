# dev-guide

Flujo de trabajo de desarrollo para Claude Code: especificaciones ligeras, un plan por fases, TDD y guardarraíles de git, todo definido en un único `CLAUDE.md`.

## Contenido

| Ruta | Descripción |
|---|---|
| `CLAUDE.md` | Flujo de trabajo y guardarraíles. El `~/.claude/CLAUDE.md` global le indica a Claude que lo descargue para tareas de código. |
| `openspec/schemas/spec-plan/` | Esquema [OpenSpec](https://github.com/Fission-AI/OpenSpec) `spec-plan`: specs ligeras → un único `plan.md` que también es la lista de tareas. |
| `.github/workflows/` | Acciones de GitHub para Claude Code (`claude.yml`, `claude-code-review.yml`). |

## Flujo en resumen

1. **Explore**: `/opsx:explore`, sin artefactos.
2. **Propose**: `/opsx:propose` genera specs y `plan.md`.
3. **Apply**: una fase por ejecución: tests en rojo → aprobación → verde → verificación → un commit.
4. **Verify**: `openspec validate`, suite completa en verde, revisión de la diff.
5. **Finish**: `/opsx:archive`, merge, push y limpieza de tags de sesión.

Los detalles (tabla por etapa, guardarraíles, valores por defecto) están en [`CLAUDE.md`](CLAUDE.md).

## Uso en un proyecto nuevo

```bash
openspec init
gh repo clone fzanart/dev-guide /tmp/dev-guide -- --depth 1
cp -r /tmp/dev-guide/openspec/schemas/spec-plan openspec/schemas/
# en openspec/config.yaml: schema: spec-plan
```

Herramientas esperadas: Git, [uv](https://docs.astral.sh/uv/) + pytest (proyectos Python), OpenSpec, CodeGraph.

## Esquema `spec-plan`

Adaptado de `codely-spec-plan` de [CodelyTV/agent-harness](https://github.com/CodelyTV/agent-harness). Artefactos: `specs` (comportamiento observable, escenarios con valores concretos) y `plan` (objetivo, decisiones, fases verticales con contratos, tests y tareas).
