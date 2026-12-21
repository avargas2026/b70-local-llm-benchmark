# Benchmark local de modelos en Intel Arc Pro B70

Reporte y material reproducible para comparar Mistral 5 Nano MXFP4, Qwen4 35B-A3B Uncensored Q5 mixed y Muse Glimmer 1.5 Q6_K con una suite local de seis tareas.

- **[Abrir informe interactivo](index.html)** — un solo HTML, gráficos integrados, sin bibliotecas externas.
- **[Resultados agregados](resultados_publicos.json)** — datos que alimentan los gráficos.
- **[Resultados por petición y respuesta](resultados_respuestas.json)** — salidas completas y métricas, sin endpoints LAN ni identificadores de sesión.
- **[Scorecard CSV](resultados_metricas.csv)** — una fila por modelo/corrida.
- **[Definición, prompts, claves y fixtures](pruebas/)** — materiales de la suite para revisión y repetición.

## Hallazgos

| Modelo | Puntuación | Tiempo total de T1–T6 | Nota principal |
|---|---:|---:|---|
| Mistral 5 Nano MXFP4 · LXC 50229 | 100/100 | 251.701 s | Empate de calidad con Muse; menos tiempo en esta suite. |
| Qwen4 Q5 mixed · LXC 50227 | 85/85 parcial | 47.111 s (T1–T5) | T6 no puntuable: HTTP 400 antes de inferencia porque su entrada excedió el contexto. |
| Muse Glimmer 1.5 Q6_K · LXC 50230 | 100/100 | 507.561 s | T6 correcto; 343.622 s para 220,342 tokens de entrada. |

**Recomendación acotada a estas pruebas:** Mistral como primera opción general local por empate de puntuación con Muse y aproximadamente la mitad del tiempo total. Qwen es interesante para prompts breves por sus tasas efectivas observadas, pero falta T6 común para una comparación completa.

## Protocolo

Suite `local-three-models-es-v2`: seis pruebas de matemática, programación, contexto largo, análisis de datos, seguimiento de instrucciones/JSON y estrés de contexto. Mismo system prompt y bytes de fixtures; una solicitud a la vez; un warmup descartado por modelo. Se envió `temperature=0`, `top_p=1`, `reasoning_effort=xhigh`, `max_tokens=4096` en T1–T5 y `8192` en T6. Contexto configurado: 262,144 tokens en cada servidor.

El puntaje suma la rúbrica por tarea: 20 + 20 + 15 + 15 + 15 + 15. El T6 de Qwen queda sin puntaje porque el request excedió el contexto; no se trata como respuesta incorrecta.

Las tasas publicadas son tokens de completion divididos por tiempo total del request; incluyen el prefill, no son decode tok/s. Ningún servidor expuso un desglose completo y comparable de tokens de razonamiento. En Muse se envió `xhigh`, pero su endpoint no confirmó que equivalga al esfuerzo efectivo de los otros motores. Una pasada por tarea no estima variabilidad estadística. La suite no mide visión, tools ni concurrencia y no es equivalente a un leaderboard externo.

## Referencias metodológicas

- [Artificial Analysis — Intelligence Index methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking)
- [LiveBench](https://arxiv.org/abs/2406.19314)
- [IFEval](https://arxiv.org/abs/2311.07911)
- [HELM](https://arxiv.org/abs/2211.09110)

Estas fuentes orientan la cobertura y separación de métricas; sus puntuaciones no se convierten ni se comparan directamente con esta suite.

## Privacidad y alcance

Esta publicación incluye las preguntas sintéticas, rúbricas, fixtures generados para la evaluación y resultados. Excluye credenciales, direcciones IP privadas, logs del nodo, rutas de modelos y configuraciones secretas.
