# Estado del curador

Memoria del curador entre corridas. El curador lo reescribe cada semana. Última corrida: 28 dic 2026 (`informes/2026-12-28.md`).

## Inventario

| Pieza | Tipo | Qué hace | Quién la usa | Estado |
|---|---|---|---|---|
| `corrector-muletillas` | Skill | Revisa el texto antes de subirlo | Toda IA, en cada commit con texto | Vigente |
| `registro-ia` | Skill | Llena «Uso de IA» del PR y el perfil de cada persona | Toda IA, en cada PR o issue | Vigente |
| `mentor` | Skill | Enseña GitHub y su rol a Alejandro mientras trabaja | Claude, en sesiones con Alejandro | Vigente |
| `preparar-entorno.sh` | Hook `SessionStart` | Revisa node, python, git y Chromium | Claude Code | Vigente |
| `registrar-prompt.py` | Hook `UserPromptSubmit` | Guarda los prompts en `registro-ia/` con consentimiento | Claude Code | Vigente |
| `prompt-grok.md` | Prompt | Conecta Grok al repositorio | Nico | Vigente |
| Curador semanal | Agente en GitHub Actions | Este agente | GitHub, cada lunes | Vigente (primera corrida 9 nov 2026) |

Actions sin IA (solo lectura para el curador): «Revisar texto», «Resumen de PR», «Aprobar decisiones».

## Pendientes

- Cerrar o integrar los PR del curador #36, #39, #40, #41 y #42: los seis (con este) reescriben este archivo. `main` aún trae el estado del 9 nov. Cuarta semana que se pide.
- Decidir si `curador-semanal.yml` fija `--permission-mode default` y el modelo (5.6 es el predeterminado desde el 21 dic).
- `KINO_PERSONA` sin definir en sesiones en la nube (séptima semana).
- `personas/nico.md` no existe; lo decide Alejandro con Nico.
- Opcional: `REVIEW.md` en la raíz para `/code-review`; probar con `/eval-builder` (Claude Code 2.1.347).
- Opcional: activar secret scanning de logs de Actions (GitHub, 8 dic 2026).
- Opcional: `registrar-prompt.py` puede registrar `attachments` (Claude Code 2.1.348); sin necesidad hoy.
- Número libre para decisiones: D-031 (D-030 está en el PR #43).
- Fuentes con acceso parcial: el CHANGELOG de Claude Code no trae fechas (se usan las releases por `gh api`); docs.x.ai redirige a docs.grok.com y sus release notes no cargan; `x.ai/news` se consulta con `WebSearch`; github.blog/changelog redirige a `blog.github.com` y pesa 264.000 caracteres (se leyeron los primeros 100.000).
- `mentor`: 8 semanas se cumplen el 30 dic 2026 (PR #12). En esta corrida se mantiene: AGENTS.md §6 la exige en toda sesión con Alejandro y ninguna función nativa la reemplaza. Reevaluar el 4 ene 2027 con evidencia de uso; `registro-ia/` no tiene registros de sesión para medirlo.

## Fuentes que vigilar

Las de `prompt.md` §3.3. El curador agrega aquí una fuente nueva cuando le sirvió dos semanas seguidas.
