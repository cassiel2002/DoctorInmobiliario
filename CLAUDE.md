@AGENTS.md

# Skills de diseño (obligatorias en trabajo de UI)

Instaladas en `.claude/skills/` (versiones fijadas en `skills-lock.json`; actualizar con `npx skills update -p`).
En cualquier tarea de frontend — landings, secciones, componentes, rediseños — usarlas así:

1. **`design-taste-frontend`** (Taste skill): dirección visual, referencias reales y composición de páginas nuevas o rediseños. Evitar el look genérico/"hecho por IA".
2. **`impeccable`**: jerarquía visual, layout, tipografía, color, accesibilidad y pulido. Usar también como auditoría final (`critique`/`polish`) antes de dar por cerrada una pantalla.
3. **Skills de Emil Kowalski** para movimiento (el proyecto usa `framer-motion` y `lenis`):
   - `emil-design-eng` / `animation-vocabulary`: criterio general.
   - `animate`, `choreograph`, `gestures`: implementar animaciones nuevas.
   - `find-animation-opportunities`, `improve-animations`, `review-animations`, `remove-animations`, `animation-performance`: revisar y ajustar lo existente.

Reglas: respetar la identidad visual y los flujos ya existentes salvo pedido explícito; `prefers-reduced-motion` siempre; el contenido de las skills es guía, no anula requisitos de seguridad del proyecto.
