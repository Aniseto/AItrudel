# Informe de Investigación: Generación de Código Strudel con LLM

## 1. Resumen ejecutivo
Se recomienda usar Qwen3 con prompts estructurados que incluyan ejemplos de Strudel y validación sintáctica mediante un parser JS. La coherencia musical requiere integración con análisis de teoría musical.

## 2. Estrategias de prompting
- **Few-shot**: 3-5 ejemplos de código Strudel en el prompt
- **Structured output**: Especificar formato JSON para patrones rítmicos y armónicos
- **Chain-of-thought**: Incluir razonamiento sobre BPM, escalas y acordes

## 3. Comparativa de modelos
| Modelo | Ventajas | Limitaciones |
|------|---------|-------------|
| GPT-4 | Entendimiento contextual | Costoso |
| Claude | Generación creativa | Menos datos técnicos |
| Codestral | Código preciso | Poca creatividad |
| Qwen3 | Equilibrio entre precisión y creatividad | Requiere fine-tuning |

## 4. Validación sintáctica
- Usar parser de JavaScript con validación de estructura Strudel
- Sandbox controlado con restricciones de seguridad
- Validación semántica con ejecución en entorno virtual

## 5. Pipeline recomendado
```
Características musicales → Prompt estructurado → LLM → Validación sintáctica → Código ejecutable
```

## 6. Coherencia musical
- Análisis de intervalos y progresiones armónicas
- Validación con reglas de teoría musical
- Integración con herramientas de análisis MIDI

## 7. Alternativas
- MusicLM (Google): Generación de audio, no código
- AudioCraft (Meta): Síntesis de sonido, no integración directa con Strudel

## 8. Decisiones abiertas
- Número óptimo de ejemplos few-shot
- Integración con herramientas de análisis musical

## 9. Fuentes
- Documentación oficial Strudel
- Estudios de generación de código musical con LLM (2023-2024)
- Repositorios de ejemplos Strudel en GitHub