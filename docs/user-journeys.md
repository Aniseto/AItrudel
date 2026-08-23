# User Journeys — AItrudel

## Introducción

Este documento describe los flujos de usuario principales de AItrudel. Cada journey refleja un caso de uso real, con el contexto del usuario, los pasos que sigue, y los puntos de valor y fricción esperados.

---

## Journey 1: Usuario sube un MP3 y obtiene código Strudel

**Contexto:**
> María produce música electrónica con Ableton pero quiere explorar live coding. Tiene un track de referencia que ama —un EP de Four Tet— y quiere entender "cómo programaría yo algo que suene así".

### Pasos

```
1. INICIO
   María abre AItrudel (CLI o interfaz web)

2. INPUT
   $ aitrudel analyze --file "four_tet_ref.mp3"
   
   AItrudel confirma: "Archivo recibido. Analizando... (esto puede tardar ~30s)"

3. ANÁLISIS
   - Se muestra progreso: "Detectando BPM... ✓"
                         "Analizando armonía... ✓"
                         "Extrayendo patrones rítmicos... ✓"

4. RESUMEN DE FEATURES (output intermedio)
   ┌─────────────────────────────────────────┐
   │ BPM: 125 (estable)                      │
   │ Tonalidad: D menor                      │
   │ Acordes principales: Dm, Bb, F, C       │
   │ Estructura: intro(8) → loop(32) → break │
   │ Densidad rítmica: alta (0.81)           │
   │ Presencia vocal: sí (fragmentada, baja) │
   │ Timbre: brillante, granular, cálido     │
   └─────────────────────────────────────────┘
   
   "¿Continuar con la generación de código? [S/n]"

5. GENERACIÓN
   AItrudel genera código Strudel basado en las features.
   Muestra el código en pantalla y lo guarda en output/four_tet_ref.strudel

6. OUTPUT
   ```javascript
   // AItrudel — generado desde: four_tet_ref.mp3
   // BPM: 125 | Tonalidad: D menor | Densidad: alta
   
   setcps(125/60/4)
   
   stack(
     // Patrón de kick — densidad alta
     s("bd [~ bd] ~ bd").fast(2),
     
     // Hi-hat granular
     s("hh*8").gain(perlin.range(0.3, 0.8)).pan(rand),
     
     // Bajo — D menor
     note("d2 [~ f2] c2 a1").s("bass").lpf(800),
     
     // Pad armónico — progresión Dm Bb F C
     chord("<dm7 bb^7 fmaj7 cmaj7>").voicing().s("piano")
       .room(0.6).delay(0.125).gain(0.4),
     
     // Elemento granular / textura
     s("glitch:3").chop(8).scramble(4).gain(0.3)
   )
   ```

7. SIGUIENTE PASO (sugerido)
   "Código guardado en output/four_tet_ref.strudel"
   "Puedes abrirlo en https://strudel.cc/ o ejecutarlo con el editor local."
   "¿Quieres refinar algún aspecto? (--refine)"
```

**Valor entregado:** En ~1 minuto, María tiene un punto de partida Strudel funcional que captura la esencia rítmica y armónica de su referencia.

**Puntos de fricción esperados:**
- El tiempo de análisis puede ser alto para archivos largos → solución: analizar solo los primeros 60s por defecto
- La transcripción de acordes puede no ser perfecta en mezclas complejas

---

## Journey 2: Usuario describe un estilo en texto

**Contexto:**
> Pau no tiene un track específico pero sabe exactamente lo que quiere: "algo como techno de Detroit de los 90, oscuro, 138 BPM, con reverb industrial y una línea de bajo ácido".

### Pasos

```
1. INPUT
   $ aitrudel generate --text "techno Detroit 90s, oscuro, 138 BPM, bajo ácido, reverb industrial"

2. PROCESAMIENTO
   AItrudel envía el texto al LLM con contexto musical y de Strudel.
   No hay análisis de audio (no hay referencia de audio).
   
   El LLM interpreta:
   - Género: techno industrial / Detroit techno
   - BPM: 138 (especificado)
   - Elementos: kick industrial, bajo TB-303, reverb grande, atmósfera oscura
   - Escala típica del género: menor, modal (frigio)

3. OUTPUT
   ```javascript
   // AItrudel — generado desde: descripción textual
   // "techno Detroit 90s, oscuro, 138 BPM"
   
   setcps(138/60/4)
   
   stack(
     // Kick industrial duro
     s("bd").bank("RolandTR909").gain(1.1).distort(0.3),
     
     // Snare en tiempo 2 y 4
     s("~ sd ~ sd").bank("RolandTR909"),
     
     // Hi-hat cerrado rápido
     s("hh*16").gain("0.4 0.6".fast(2)).pan(sine.range(-0.3,0.3)),
     
     // Bajo ácido TB-303
     note("e1 [e1 g1] ~ [~ bb0]").s("sawtooth")
       .lpf(sine.range(200,1800).slow(8))
       .resonance(0.7)
       .distort(0.4),
     
     // Pad oscuro ambiental
     note("e2").s("pad").room(0.9).size(0.8).gain(0.25).slow(16)
   )
   ```

4. SIGUIENTE PASO
   "¿Quieres ajustar algún parámetro? Ejemplos:"
   "  --add 'añadir stab de sintetizador cada 4 compases'"
   "  --modify 'hacer el bajo más agresivo'"
   "  --combine --file 'mi_referencia.mp3' (añadir features de un audio real)"
```

**Valor entregado:** Sin ningún archivo de audio, Pau obtiene un punto de partida que captura la estética descrita. El flujo es inmediato (sin análisis).

---

## Journey 3: Usuario combina referencias múltiples

**Contexto:**
> Laura quiere combinar: el ritmo de "Gasolina" (reggaeton duro), la armonía de una canción de bossa nova que ama, y el sonido vocal fragmentado de FKA Twigs.

### Pasos

```
1. INPUT MÚLTIPLE
   $ aitrudel blend \
     --rhythm "gasolina_ref.mp3" \
     --harmony "bossa_nova_ref.mp3" \
     --vocal "fka_twigs_ref.mp3"

2. ANÁLISIS PARALELO
   AItrudel analiza cada archivo de forma independiente:
   
   [gasolina_ref.mp3]
   → BPM: 96 | Patrón rítmico: dembow 3+3+2 | Densidad: alta
   
   [bossa_nova_ref.mp3]
   → Tonalidad: E mayor | Acordes: Emaj7 C#m7 F#m7 B7 | Feel: laid-back
   
   [fka_twigs_ref.mp3]
   → Vocal: fragmentada, alta densidad, registro soprano | Ritmo vocal: sincopado

3. BLEND ENGINE
   AItrudel combina las features según las fuentes especificadas:
   
   ┌─────────────────────────────────────────────────────┐
   │ BLEND PLAN                                          │
   │                                                     │
   │ Ritmo:    dembow pattern ← gasolina_ref.mp3         │
   │ BPM:      96             ← gasolina_ref.mp3         │
   │ Armonía:  Emaj7 C#m7 F#m7 B7 ← bossa_nova_ref.mp3  │
   │ Tonalidad: E mayor        ← bossa_nova_ref.mp3      │
   │ Vocal:    fragmentada, soprano ← fka_twigs_ref.mp3  │
   └─────────────────────────────────────────────────────┘
   
   "¿Este plan de mezcla es correcto? [S/n/editar]"

4. GENERACIÓN
   El Code Generator recibe el JSON mezclado y genera código coherente.

5. OUTPUT
   ```javascript
   // AItrudel — blend: ritmo(gasolina) + armonía(bossa) + vocal(fka_twigs)
   // BPM: 96 | Tonalidad: E mayor | Patrón: dembow
   
   setcps(96/60/4)
   
   stack(
     // Dembow pattern (reggaeton) en E mayor
     s("bd ~ [bd ~] ~").bank("RolandTR808"),
     s("~ sd ~ ~"),
     s("hh hh [hh hh] hh").gain(0.5),
     
     // Armonía bossa nova — Emaj7 C#m7 F#m7 B7
     chord("<emaj7 c#m7 f#m7 b7>").voicing().s("nylon")
       .delay(0.25).room(0.4).gain(0.3),
     
     // Bajo — E mayor sobre dembow
     note("e1 [~ b0] e1 ~").s("bass").gain(0.8),
     
     // Vocal fragmentada (estilo FKA Twigs)
     s("east:0 ~ east:2 [east:1 ~]").chop(4)
       .vowel(rand).room(0.5).gain(0.5)
   )
   ```

6. ATRIBUCIÓN
   El output incluye metadatos con qué feature viene de cada fuente,
   para que Laura pueda rastrear y ajustar elementos específicos.
```

**Valor entregado:** Laura obtiene una combinación musical que sería difícil de conceptualizar técnicamente sin análisis. El sistema hace explícito el plan de mezcla antes de generar.

---

## Journey 4: Usuario refina iterativamente el resultado

**Contexto:**
> Carlos ha obtenido un primer código de AItrudel (desde un MP3) pero quiere ajustarlo: el bajo suena demasiado simple, y quiere añadir más variación al hi-hat.

### Pasos

```
1. PUNTO DE PARTIDA
   Carlos tiene output/mi_ref.strudel de una sesión anterior.

2. REFINAMIENTO POR TEXTO
   $ aitrudel refine --file output/mi_ref.strudel \
     --instruction "el bajo es demasiado simple, añade más movimiento melódico"
   
   AItrudel carga el código existente, lo analiza, y aplica la modificación.
   
   Antes:
   note("d2 ~ d2 ~").s("bass")
   
   Después:
   note("d2 [f2 e2] [~ d2] [c2 ~]").s("bass").legato(0.8)

3. REFINAMIENTO ESPECÍFICO DE COMPONENTE
   $ aitrudel refine --file output/mi_ref.strudel \
     --component hihat \
     --instruction "más variación de velocidad, patrón más humano"
   
   Solo modifica el patrón de hi-hat, manteniendo el resto intacto.

4. VARIACIONES AUTOMÁTICAS
   $ aitrudel variations --file output/mi_ref.strudel --count 3
   
   AItrudel genera 3 variaciones del patrón:
   - Variación A: misma armonía, ritmo más sparse
   - Variación B: mismo ritmo, armonía extendida (acordes maj9)
   - Variación C: estructura diferente (añade break en compás 8)

5. HISTORIAL Y COMPARACIÓN
   AItrudel mantiene un historial de versiones en la sesión:
   
   v1: generación inicial
   v2: bajo con más movimiento (--refine)
   v3: hi-hat más variable (--refine)
   
   $ aitrudel diff v1 v3  → muestra los cambios entre versiones

6. EXPORT FINAL
   $ aitrudel export --file output/mi_ref.strudel --format strudel
   
   Output: mi_ref_final.strudel (listo para pegar en strudel.cc)
```

**Valor entregado:** Carlos puede iterar sin volver a analizar el audio. El sistema entiende el código generado y puede modificarlo de forma quirúrgica. El flujo converge hacia un resultado que el usuario considera suyo.

**Puntos de fricción esperados:**
- El refinamiento por texto puede ser ambiguo → solución: confirmación antes de aplicar cambios
- La modificación "quirúrgica" requiere que el LLM entienda el código Strudel existente

---

## Resumen de Journeys

| Journey | Input | Complejidad | Valor principal |
|---------|-------|-------------|-----------------|
| 1 — MP3 a código | Archivo de audio | Media | Traducción directa de referencia |
| 2 — Texto a código | Descripción textual | Baja | Exploración rápida sin audio |
| 3 — Blend múltiple | 2-3 referencias | Alta | Combinación creativa |
| 4 — Refinamiento | Código previo + instrucción | Media | Iteración y personalización |

---

*Documento en estado: DRAFT — Versión 0.1 — Agosto 2026*
