# Benchmark local de modelos en Intel Arc Pro B70

Reporte HTML autónomo: abra `index.html` en un navegador. No descarga fuentes, scripts ni gráficos externos.

## Alcance

Comparación de Mistral 5 Nano MXFP4 (LXC 50229), Qwen4 35B-A3B Uncensored Q5 mixed (LXC 50227) y Muse Glimmer 1.5 30B Q6_K (LXC 50230), con seis tareas de la suite `local-three-models-es-v2`.

## Limitaciones

- Es una evaluación local propia, con una pasada por tarea y un warmup descartado.
- Los resultados de velocidad son tokens de completion divididos por tiempo total de petición; incluyen prefill.
- Qwen T6 excedió el contexto configurado antes de inferencia, por lo que el total queda parcial (85/85 en T1–T5); no se le asigna cero en T6.
- La suite no mide visión ni uso de herramientas. El parámetro `xhigh` se envió, pero su semántica efectiva no está confirmada igual entre motores.
- No incluye direcciones IP, credenciales, logs del host ni configuración privada.

Los datos agregados usados por el HTML están en `resultados_publicos.json`.
