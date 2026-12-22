# Dibujo con series de Fourier

¿Cómo se puede dibujar un gato con círculos en movimiento? OpenCV extrae el contorno de `cat.jpg` y toma 300 puntos de referencia. La transformada discreta de Fourier descompone esa trayectoria en rotaciones. Al sumarlas, el extremo del último radio reproduce la silueta.

## Generación del video

Instala FFmpeg y comprueba que `ffmpeg -version` funciona en la terminal. Desde la carpeta que contiene la imagen, ejecuta lo siguiente.

```bash
python3 -m pip install opencv-python numpy matplotlib
python3 cat.py
```

El programa guarda la animación en `cat_animation.mp4` a 30 cuadros por segundo.
