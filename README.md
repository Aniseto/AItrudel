# AItrudel

> **Transforma referencias musicales en código [Strudel](https://strudel.cc/) ejecutable.**

AItrudel analiza canciones (MP3, URL de YouTube, o descripción en texto) y genera código Strudel funcional que captura sus características musicales esenciales: BPM, escala, progresión de acordes, densidad rítmica, patrones vocales y estructura.

También permite mezclar referencias: el ritmo de una canción + la armonía de otra + el estilo de una tercera → nueva canción.

---

## Estado del proyecto

**🚧 Early Development** — Diseño en curso. No hay versión funcional todavía.

---

## ¿Qué es Strudel?

[Strudel](https://strudel.cc/) es un entorno de live coding musical basado en JavaScript que permite crear música compleja con pocas líneas de código. AItrudel usa Strudel como formato de output: el código generado se puede pegar directamente en el editor de Strudel y escucharse al instante.

---

## Capacidades previstas

- **Análisis de audio**: BPM, tonalidad, acordes, estructura, timbre, patrones rítmicos
- **Generación de código Strudel**: a partir de audio, URL o texto descriptivo
- **Blend de referencias**: combinar características de múltiples canciones
- **Refinamiento iterativo**: ajustar el código generado con instrucciones en lenguaje natural

---

## Stack tecnológico

| Componente | Tecnologías candidatas |
|-----------|----------------------|
| Análisis de audio | `librosa`, `essentia`, `madmom` |
| Separación de stems | `demucs` (Meta), `spleeter` (Deezer) |
| Transcripción melódica | Basic Pitch (Spotify) |
| Descarga de URLs | `yt-dlp` |
| Generación de código | LLM (API externa / modelo local via llama.cpp) |
| Runtime principal | Python 3.11+ |

---

## Documentación

- [`docs/product-vision.md`](docs/product-vision.md) — Problema, propuesta de valor, usuario objetivo, scope
- [`docs/architecture-overview.md`](docs/architecture-overview.md) — Componentes, flujo de datos, decisiones abiertas
- [`docs/user-journeys.md`](docs/user-journeys.md) — Flujos de usuario detallados (4 journeys)

---

## Uso (placeholder)

```bash
# Analizar un MP3 y generar código Strudel
aitrudel analyze --file cancion.mp3

# Generar desde descripción de texto
aitrudel generate --text "techno oscuro 138 BPM con bajo ácido"

# Combinar referencias
aitrudel blend --rhythm ritmo_ref.mp3 --harmony armonia_ref.mp3

# Refinar código existente
aitrudel refine --file output/resultado.strudel --instruction "más variación en el bajo"
```

> ⚠️ La CLI no está implementada todavía. Estos comandos son especificación.

---

## Cómo contribuir

El proyecto está en fase de diseño. Contribuciones bienvenidas en:

- **Investigación**: evaluación de librerías de análisis de audio, calidad de LLMs para generación de código Strudel
- **Prototipado**: spikes de componentes individuales
- **Documentación**: mejoras a los docs fundacionales

Abre un issue o contacta antes de enviar un PR.

---

## Licencia

Por definir.

---

*AItrudel — Early Development — Agosto 2026*
