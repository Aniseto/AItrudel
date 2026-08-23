# Visión de Producto — AItrudel

## El Problema

Crear música electrónica, generativa o experimental requiere dominar herramientas complejas: DAWs, síntesis, programación live coding. Para alguien que tiene una idea musical concreta —"quiero algo que suene como Bicep pero con el ritmo de Rosalía"— la distancia entre esa idea y el sonido real es enorme.

Por otro lado, herramientas como [Strudel](https://strudel.cc/) han democratizado el live coding musical: con pocas líneas de JavaScript se puede generar música compleja y en tiempo real. Pero siguen requiriendo conocimiento técnico y musical para producir resultados interesantes.

**El gap**: hay músicos, creativos y experimentadores que saben lo que quieren escuchar pero no saben cómo codificarlo.

---

## Propuesta de Valor

AItrudel analiza canciones de referencia y genera código Strudel ejecutable que captura sus características musicales esenciales.

> **"Dime cómo suena, y yo te digo cómo programarlo."**

- Subes un MP3, un link de YouTube o describes un estilo en texto.
- AItrudel analiza BPM, escala, progresión de acordes, densidad rítmica, patrones vocales y estructura.
- Genera código Strudel funcional que reproduce esas características.
- Puedes mezclar referencias: el ritmo de una canción, la armonía de otra, el timbre de una tercera.

---

## Usuario Objetivo

### Perfil primario
**Músico experimentador con conocimientos básicos de código**
- Usa Strudel o tiene curiosidad por el live coding musical
- Tiene referencias musicales claras pero le cuesta traducirlas a código
- Quiere explorar combinaciones estilísticas sin dominar teoría musical avanzada

### Perfil secundario
**Productor / beatmaker sin background en live coding**
- Quiere explorar texturas y estructuras rítmicas de canciones que le inspiran
- Busca un punto de partida generativo, no una copia exacta
- Valora la capacidad de iterar y modificar el resultado

### Perfil terciario
**Desarrollador creativo / hacker musical**
- Quiere construir sobre AItrudel: pipelines propios, integraciones, experimentos
- Valora la API y la composabilidad del sistema

---

## Capacidades Core del Producto

### 1. Análisis Musical
- Extracción de BPM y variaciones de tempo
- Detección de escala y tonalidad
- Progresión de acordes (simplificada y compacta)
- Estructura de la canción (intro, verso, estribillo, bridge...)
- Densidad rítmica por instrumento/sección
- Caracterización del timbre y textura sonora
- Patrones vocales: ritmo, registro, densidad silábica

### 2. Generación de Código Strudel
- Output de código Strudel válido y ejecutable
- El código refleja las características extraídas
- Parametrizable: nivel de fidelidad, complejidad del patrón, qué características priorizar

### 3. Mezcla de Referencias
- Combinar características de múltiples canciones:
  - Ritmo de canción A
  - Armonía/escala de canción B
  - Patrón vocal/timbre de canción C
- Control granular sobre qué elemento viene de qué fuente

### 4. Refinamiento Iterativo
- El usuario puede ajustar el código generado
- AItrudel puede modificar características específicas manteniendo el resto
- Sugerencias de variaciones sobre el patrón actual

---

## Qué NO es AItrudel

| ❌ No es | ✅ En cambio es |
|----------|----------------|
| Un generador de audio (no produce MP3/WAV) | Un generador de código Strudel ejecutable |
| Un clon o cover de canciones | Un destilador de características musicales |
| Una herramienta de transcripción exacta | Un sistema de captura de esencia musical |
| Un DAW o editor de audio | Un puente entre referencia y live coding |
| Una herramienta de separación de stems (por ahora) | Un analizador de mezcla completa |
| Un producto de streaming o distribución musical | Una herramienta de creación y exploración |

---

## Métricas de Éxito (early-stage)

- El código Strudel generado es sintácticamente válido y ejecutable
- El resultado suena reconociblemente relacionado con la referencia (test subjetivo)
- Un usuario sin conocimientos de Strudel puede obtener un patrón funcional en < 2 minutos
- La mezcla de referencias produce resultados musicalmente coherentes

---

*Documento en estado: DRAFT — Versión 0.1 — Agosto 2026*
