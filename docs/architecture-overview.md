# Arquitectura del Sistema — AItrudel

## Visión General

AItrudel es un pipeline de análisis-y-generación que transforma referencias musicales (audio, URL, texto) en código Strudel ejecutable.

```
┌─────────────────────────────────────────────────────────────────────┐
│                          AItrudel System                            │
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│  │    INPUT     │    │    AUDIO     │    │     FEATURE          │  │
│  │   HANDLER    │───▶│   ANALYZER   │───▶│     EXTRACTOR        │  │
│  │              │    │              │    │                      │  │
│  │ - MP3/WAV    │    │ - librosa    │    │ - BPM, escala        │  │
│  │ - URL        │    │ - essentia   │    │ - acordes, estructura│  │
│  │ - Texto      │    │ - yt-dlp     │    │ - timbre, densidad   │  │
│  └──────────────┘    └──────────────┘    └──────────┬───────────┘  │
│                                                     │              │
│  ┌──────────────────────────────────────────────────▼───────────┐  │
│  │                    FEATURE STORE (JSON)                      │  │
│  │         Representación intermedia normalizada                │  │
│  └──────────────────────────────────────┬─────────────────────-┘  │
│                                         │                          │
│            ┌────────────────────────────▼──────────────────────┐  │
│            │              BLEND ENGINE (opcional)              │  │
│            │   Merge de features de múltiples referencias      │  │
│            └────────────────────────────┬─────────────────────-┘  │
│                                         │                          │
│  ┌──────────────────────┐    ┌──────────▼──────────────────────┐  │
│  │   VOCAL / SAMPLE     │    │     STRUDEL CODE GENERATOR      │  │
│  │      ENGINE          │───▶│                                 │  │
│  │                      │    │  LLM + prompt engineering       │  │
│  │ - patrones vocales   │    │  + Strudel knowledge base       │  │
│  │ - samples de batería │    │  → código Strudel válido        │  │
│  └──────────────────────┘    └──────────┬───────────────────────┘  │
│                                         │                          │
│                              ┌──────────▼───────────┐             │
│                              │    OUTPUT / PREVIEW   │             │
│                              │  código + metadatos   │             │
│                              └───────────────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Componentes Principales

### 1. Input Handler

**Responsabilidad:** Recibir cualquier tipo de input y normalizarlo a audio local.

| Tipo de input | Procesamiento |
|---------------|---------------|
| Archivo MP3/WAV | Carga directa, validación de formato |
| URL de YouTube | Descarga con `yt-dlp`, extrae audio |
| URL de Spotify | Requiere alternativa (yt-dlp con búsqueda, o API Spotify preview) |
| Descripción en texto | Bypass del análisis de audio → va directo al LLM con el texto como contexto |

**Tecnologías candidatas:**
- `yt-dlp` — descarga de audio desde URLs (YouTube, SoundCloud, etc.)
- `pydub` / `soundfile` — normalización de formato de audio
- Validación de duración, sample rate, canales

---

### 2. Audio Analyzer

**Responsabilidad:** Procesar la señal de audio y extraer datos técnicos en bruto.

**Análisis realizados:**
- Waveform y espectrograma
- Onset detection (ataques rítmicos)
- Beat tracking y BPM
- Separación de frecuencias (graves/medios/agudos)
- Detección de silencio y secciones

**Tecnologías candidatas:**

| Librería | Fortaleza | Consideración |
|----------|-----------|---------------|
| `librosa` | Madura, bien documentada, fácil de usar | Python puro, algo lenta |
| `essentia` | Muy completa, algoritmos de investigación | Más compleja de instalar |
| `madmom` | Excelente beat tracking | Menos activa |

**Decisión inicial:** `librosa` como base por accesibilidad; `essentia` para features específicas si librosa se queda corta.

---

### 3. Feature Extractor

**Responsabilidad:** Transformar el análisis raw en una representación musical estructurada y normalizada.

**Features extraídas:**

```json
{
  "bpm": 128.4,
  "bpm_stability": "stable",
  "key": "A minor",
  "mode": "minor",
  "chord_progression": ["Am", "F", "C", "G"],
  "structure": [
    { "section": "intro", "start": 0, "end": 16 },
    { "section": "verse", "start": 16, "end": 48 }
  ],
  "rhythmic_density": 0.72,
  "groove_feel": "straight",
  "timbre_profile": {
    "brightness": 0.6,
    "warmth": 0.4,
    "presence_of_bass": true
  },
  "vocal_pattern": {
    "present": true,
    "register": "mid",
    "rhythmic_density": 0.5,
    "melodic_range": "narrow"
  }
}
```

**Tecnologías candidatas:**
- `librosa.beat`, `librosa.feature` — BPM, MFCCs, chroma
- `music21` — análisis armónico, progresión de acordes
- `chord_extractor` / `autochord` — detección de acordes
- Modelos pre-entrenados (Essentia models, Basic Pitch de Spotify)

---

### 4. Strudel Code Generator

**Responsabilidad:** Generar código Strudel válido y musicalmente coherente a partir del Feature Store.

**Arquitectura interna:**

```
Feature Store JSON
       │
       ▼
  Prompt Builder
  (traduce features a prompt estructurado)
       │
       ▼
   LLM (local o API)
  + Strudel Knowledge Base
  (sintaxis, patrones comunes, ejemplos)
       │
       ▼
  Validator
  (¿es sintácticamente válido Strudel?)
       │
       ▼
  Código Strudel final
```

**Tecnologías candidatas:**

| Opción | Ventajas | Desventajas |
|--------|----------|-------------|
| GPT-4o / Claude API | Alta calidad, conoce Strudel | Coste, dependencia externa |
| Qwen2.5-Coder local (llama.cpp) | Sin coste, privado | Puede necesitar fine-tuning para Strudel |
| Fine-tuned model (futuro) | Máxima precisión | Requiere dataset de entrenamiento |

**Decisión inicial:** LLM vía API con prompt cuidadosamente diseñado. Evaluar calidad antes de invertir en modelo local.

**Strudel Knowledge Base:** Colección de patrones de referencia, documentación de funciones Strudel, ejemplos etiquetados por característica musical.

---

### 5. Vocal / Sample Engine

**Responsabilidad:** Detectar y caracterizar elementos vocales y de percusión para su representación en Strudel.

**Funciones:**
- Detectar presencia y patrón rítmico de voces
- Extraer patrones de batería / percusión
- Sugerir samples de Strudel equivalentes (de la librería de samples incorporada)
- Mapear timbre vocal a síntesis disponible en Strudel

**Tecnologías candidatas:**
- `spleeter` (Deezer) — separación de stems (voz, batería, bajo, otros)
- `demucs` (Meta) — separación de mayor calidad
- Basic Pitch (Spotify) — transcripción de melodía vocal a MIDI

**Nota:** La separación de stems tiene coste computacional alto. Puede ser opcional o limitada a ciertos inputs.

---

## Flujo de Datos End-to-End

```
Usuario
  │
  │  input: MP3 "cancion.mp3"
  ▼
Input Handler
  │  audio normalizado (WAV, 44100 Hz, mono/stereo)
  ▼
Audio Analyzer
  │  datos raw: onset frames, beat frames, chroma, MFCCs...
  ▼
Feature Extractor
  │  JSON estructurado con features musicales
  ▼
[Blend Engine — si hay múltiples referencias]
  │  JSON merged con atribución de fuente por feature
  ▼
Vocal/Sample Engine ──────────────────────────────┐
  │  patrones vocales, samples sugeridos           │
  ▼                                                │
Strudel Code Generator ◀────────────────────────--┘
  │  código Strudel validado
  ▼
Output
  │  código Strudel + metadatos (features usadas, fuentes)
  ▼
Usuario
```

---

## Decisiones de Arquitectura Abiertas

Estas decisiones requieren investigación o prototipado antes de resolverse:

| # | Decisión | Opciones | Bloqueante |
|---|----------|----------|------------|
| 1 | **Librería de análisis principal** | librosa vs essentia | Evaluar calidad de chord detection |
| 2 | **LLM para generación** | API externa vs local (llama.cpp) | Evaluar calidad con ejemplos reales |
| 3 | **Separación de stems** | spleeter vs demucs vs omitir en v1 | Coste computacional, necesidad real |
| 4 | **Formato del Feature Store** | JSON flat vs JSON schema vs dataclass | Depende de cómo lo consuma el LLM |
| 5 | **Interfaz de usuario v1** | CLI pura vs API REST vs notebook Jupyter | Depende del perfil de early adopters |
| 6 | **Validación del código Strudel** | Parseo sintáctico vs ejecución en sandbox | Complejidad vs fiabilidad |
| 7 | **Manejo de URLs de Spotify** | yt-dlp + búsqueda vs Spotify Web API preview | Términos de servicio, calidad |

---

*Documento en estado: DRAFT — Versión 0.1 — Agosto 2026*
