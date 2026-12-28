# design-beta (AI Skill)

Skill de estilo **Design Beta** para que cualquier agente de IA diseñe interfaces de producto premium (tipo Linear / Raycast / Vercel / Apple): neutras, precisas y sin clichés de IA.

## Instalación (1 comando)

### OpenCode (recomendado)
```bash
mkdir -p ~/.config/opencode/skills/design-beta && curl -fsSL https://raw.githubusercontent.com/justinleoni/design-beta-skill/main/skills/design-beta/SKILL.md -o ~/.config/opencode/skills/design-beta/SKILL.md
```

> Reemplaza `justinleoni` por el dueño del repo (ver abajo).

### Con la CLI de skills (skills.sh)
```bash
npx skills add justinleoni/design-beta-skill
```

### Manual
Copia `skills/design-beta/SKILL.md` a:
- **OpenCode:** `~/.config/opencode/skills/design-beta/SKILL.md`
- **Claude Code:** `~/.claude/skills/design-beta/SKILL.md`

## Uso
Una vez instalada, pídele a tu agente:
- "Diseña un dashboard con el skill design-beta"
- "Revisa esta UI con design-beta"

El skill se activa automáticamente cuando pides diseñar o revisar interfaces.

## Qué define
Tema oscuro/claro, paleta neutra con un solo acento, tipografía, rejilla 4px, radios, layout de app, componentes, chat con agente, movimiento y checklist de entrega.

## Licencia
MIT
