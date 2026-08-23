# AGENTS.md — AItrudel

## Normas de trabajo

### Pull Requests obligatorios

**Todo cambio al repositorio debe ir mediante PR, sin excepciones:**
- Resultados de investigación
- Código fuente
- Documentación
- ADRs
- Configuración

Flujo:
1. Crear rama desde `main` con nombre descriptivo (ej: `research/audio-analysis`, `feat/audio-analyzer`, `adr/001-audio-stack`)
2. Hacer commit(s) en la rama
3. Abrir PR hacia `main`
4. Esperar aprobación de Jordi antes de merge

**Nunca hacer push directo a `main`.**

### Gobernanza

- Issues `status:proposed` → requieren aprobación de Jordi para pasar a `status:approved`
- Solo issues `status:approved` se delegan a implementación
- Las investigaciones pueden arrancarse con `status:proposed` (son análisis, no cambios)
- Los ADRs requieren aprobación explícita de Jordi

### Ramas

| Prefijo | Uso |
|---------|-----|
| `research/` | Resultados de investigación |
| `feat/` | Nueva funcionalidad |
| `fix/` | Corrección de bugs |
| `adr/` | Architecture Decision Records |
| `docs/` | Documentación |
