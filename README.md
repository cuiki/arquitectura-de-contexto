# Arquitectura de Contexto · Context Architecture

Una skill para trabajar con Claude y otros agentes con el contexto **gobernado**: cada decisión, criterio, evidencia y estándar dice de dónde viene, quién lo aprobó y hasta cuándo vale. Incluye las plantillas para usar el método en tus proyectos.

[English below](#english)

## Qué incluye

- `es/skills/arquitectura-de-contexto/`: la skill, en español.
- `es/plantillas/`: instrucciones generales para Claude, cabecera de proyecto, `PROJECT-STATE`, `CLAUDE.md` para Claude Code, el dossier del caso para portafolio y los prompts de auditoría, cierre, arranque y caso.
- `en/`: lo mismo en inglés, con la skill `context-architecture`.
- `dist/`: las dos skills en ZIP, listas para subir a Claude.

Instala una sola versión por agente.

## Instalar

**Claude (app, chat y Cowork).** Descarga [arquitectura-de-contexto.zip](https://github.com/cuiki/arquitectura-de-contexto/raw/main/dist/arquitectura-de-contexto.zip) y súbelo en Customize > Skills > Upload a skill.

**Claude Code.**

```
/plugin marketplace add cuiki/arquitectura-de-contexto
/plugin install arquitectura-de-contexto@arquitectura-de-contexto
```

**Codex y otros agentes** (Cursor, Gemini CLI, Copilot y más), con [skills.sh](https://skills.sh):

```
npx skills@latest add cuiki/arquitectura-de-contexto --skill arquitectura-de-contexto -g
```

**A mano.** Copia la carpeta `es/skills/arquitectura-de-contexto` a `~/.claude/skills/` (Claude Code) o a `~/.agents/skills/` (Codex).

## Cómo se usa

1. Pega `es/plantillas/instrucciones-generales.md` en tus instrucciones de Claude y llena lo que está entre corchetes.
2. En cada proyecto, pega `es/plantillas/cabecera-proyecto.md` en sus instrucciones y ajústala.
3. Para un proyecto que ya existe, empieza con `prompt-auditoria.md`. Para pasar un chat a esta forma de trabajo, usa `prompt-cierre.md` en el chat viejo y `prompt-arranque.md` en uno nuevo.

## Crédito

Basado en Solca, A. (2026). *Arquitectura de Contexto: un marco para gobernar el criterio organizacional en el trabajo entre personas e inteligencia artificial* (preprint v1.0, https://doi.org/10.5281/zenodo.23547546). La skill es una operacionalización propia del método, no parte del paper. El propio paper declara que sus hipótesis no están probadas.

## Licencia

MIT. Ver [LICENSE](LICENSE).

---

## English

A skill for working with Claude and other agents on **governed** context: every decision, criterion, piece of evidence and standard says where it comes from, who approved it and how long it holds. It comes with templates to use the method in your projects.

### What's inside

- `en/skills/context-architecture/`: the skill, in English.
- `en/templates/`: general instructions for Claude, project header, `PROJECT-STATE`, `CLAUDE.md` for Claude Code, the case dossier for a portfolio, and the audit, closing, start and case prompts.
- `es/`: the same in Spanish, with the `arquitectura-de-contexto` skill.
- `dist/`: both skills as ZIP files, ready to upload to Claude.

Install one version per agent.

### Install

**Claude (app, chat and Cowork).** Download [context-architecture.zip](https://github.com/cuiki/arquitectura-de-contexto/raw/main/dist/context-architecture.zip) and upload it in Customize > Skills > Upload a skill.

**Claude Code.**

```
/plugin marketplace add cuiki/arquitectura-de-contexto
/plugin install context-architecture@arquitectura-de-contexto
```

**Codex and other agents** (Cursor, Gemini CLI, Copilot and more), with [skills.sh](https://skills.sh):

```
npx skills@latest add cuiki/arquitectura-de-contexto --skill context-architecture -g
```

**By hand.** Copy the `en/skills/context-architecture` folder to `~/.claude/skills/` (Claude Code) or `~/.agents/skills/` (Codex).

### How to use it

1. Paste `en/templates/general-instructions.md` into your Claude instructions and fill in what's in brackets.
2. In each project, paste `en/templates/header.md` into its instructions and adjust it.
3. For an existing project, start with `audit.md`. To move a chat to this way of working, use `closing-prompt.md` in the old chat and `start-prompt.md` in a new one.

### Credit

Based on Solca, A. (2026). *Context Architecture: A Framework for Governing Organizational Judgment in Human-AI Work* (preprint v1.0, https://doi.org/10.5281/zenodo.23546876). The skill is an independent operationalization of the method, not part of the paper. The paper itself states that its hypotheses are untested.

### License

MIT. See [LICENSE](LICENSE).
