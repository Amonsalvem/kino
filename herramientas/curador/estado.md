# Estado del curador

Memoria del curador entre corridas. El curador lo reescribe cada semana. Última corrida: 15 dic 2026 (`informes/2026-12-15.md`).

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

- Cerrar o integrar los PR del curador #36, #39 y #40: los cuatro reescriben este archivo.
- Revisar por qué no hubo corrida el 7 dic 2026.
- Decidir si `curador-semanal.yml` fija `--permission-mode default` (recomendación del 16 nov).
- `KINO_PERSONA` sin definir en sesiones en la nube (quinta semana).
- `personas/nico.md` no existe; lo decide Alejandro con Nico.
- Opcional: `REVIEW.md` en la raíz para `/code-review`; probar con `/eval-builder` (Claude Code 2.1.347).
- Opcional: activar secret scanning de logs de Actions (GitHub, 8 dic 2026).
- Número libre para decisiones: D-025 (D-024 está en el PR #38).
- Fuentes con acceso parcial: `x.ai/news` y `api.github.com` dieron 403 por `WebFetch`; el CHANGELOG de Claude Code no trae fechas (se usan las releases por `gh api`); docs.x.ai redirige a docs.grok.com y sus release notes no cargaron.
- `mentor`: evaluar su retiro desde el 30 dic 2026 (8 semanas desde el PR #12).

## Fuentes que vigilar

Las de `prompt.md` §3.3. El curador agrega aquí una fuente nueva cuando le sirvió dos semanas seguidas.
