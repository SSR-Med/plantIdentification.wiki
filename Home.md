## Identificación de plantas

Este programa identifica plantas a partir de grafos y una segmentación del canal verde de cada imagen de planta. La idea se basa en segmentar la planta según el canal verde, para luego utilizar grafos en:
1. Limpieza.
2. Identificación de componentes (plantas).
3. Creación de componentes.

Luego de ello se compara con un modelo por defecto de YoloV5, para poder distinguir la eficiencia entre los dos.
