# Copilot Reuse Playbook (Template)

Este repositorio es una PLANTILLA para forzar la reutilización de código, librerías y componentes en cualquier proyecto.

## Uso rápido
1. Marca este repo como **Template Repository** en GitHub.
2. En cada proyecto nuevo, pulsa **Use this template** o copia:
   - `copilot-instructions.md`
   - la carpeta `.copilot/prompts/`
3. En GitHub del proyecto → **Settings → Copilot → Code review → Use custom instructions**.
4. En VS Code: abre Copilot Chat y llama a los prompts de `.copilot/prompts/`.

## Contenido
- `copilot-instructions.md`: reglas que Copilot debe seguir para reutilizar lo existente.
- `.copilot/prompts/`: prompts listos para revisión, refactor y búsqueda de duplicación.
- `.github/workflows/reuse-check.yml`: verificación automática de duplicación y coherencia.
- `CONTRIBUTING.md`: checklist de PRs con enfoque de reutilización.
