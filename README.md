# La Línea Cero — Recorrido Virtual Atmosférico en 3D

Proyecto final de **Graficación por Computadora (*Computer Graphics*)**  
Escuela Superior de Cómputo (ESCOM), IPN · Grupo 6CV3 · Semestre Agosto–Diciembre 2026  
Profesora: Rosaura Palma Orozco

## Descripción general

Recorrido virtual 3D, guiado por cámaras y sin navegación libre, de una estación del Metro de la Ciudad de México con ambientación de suspenso y abandono. La escena se construye de manera procedural mediante scripts en Python (`bpy`) a partir de fotografías de referencia reales (andenes laterales, foso de vías, túneles, muros con travertino y banda de línea, luminarias fluorescentes y letreros colgantes) con técnicas *low-poly*.

El recorrido de 105 segundos parte de un túnel oscuro, muestra el paso de un tren que cruza la estación sin detenerse, bordea un vagón estacionado, sube por una escalera hacia un pasillo con una correspondencia tapiada y finaliza en un vestíbulo frente a una cortina metálica por cuya rendija se filtra la luz exterior. El objetivo es demostrar cómo la iluminación, el sombreado, la niebla volumétrica y los materiales PBR transforman la percepción de un espacio cotidiano.

**Técnicas de graficación aplicadas:**
- Modelado 3D *low-poly* procedural (668 mallas, 29,892 triángulos).
- Texturizado PBR procedural (65 materiales con nodos de ruido, Voronoi, ladrillo, rampas de color y mapas de relieve).
- Iluminación con 76 fuentes (focos, puntuales y de área), sombras duras (57 luces), parpadeo animado y niebla volumétrica.
- Cámaras y proyección en perspectiva sobre curvas Bezier con avance por longitud de arco, distancia focal variable (20–35 mm) y restricción *Track To*.
- Animación jerárquica del tren (`Tren_Rig`) con perfil de velocidad Bezier (*smoothstep*).
- Síntesis de audio en Python sincronizada con la distancia y posición del tren respecto a la cámara.

## Tecnologías utilizadas

- **Blender 5.0** (motor **EEVEE**): modelado, materiales PBR procedurales, iluminación, cámaras y renderizado (2,520 cuadros a 1920×1080, 24 fps).
- **Python (API `bpy` de Blender):** generación procedural, animación y pruebas automáticas.
- **NumPy y SciPy:** síntesis de audio ambiental y efectos sonoros (`09_audio.py`).
- **FFmpeg:** codificación de video H.264 y mezcla con pista de audio AAC (`LaLineaCero.mp4`).
- **Git / GitHub:** control de versiones.
- **Godot 4:** contemplado en la propuesta inicial como opción para navegación interactiva en tiempo real; descartado del alcance actual y documentado como trabajo futuro.

## Integrante

- **Brandon Velázquez Beltrán** (Boleta: 2023630925 · Grupo: 6CV3)

## Estructura del repositorio

```text
├── LaLineaCero.blend       Escena principal de Blender
├── scripts/                Scripts bpy numerados en orden de ejecución y módulos compartidos
├── renders/                Video final (LaLineaCero.mp4), versión sin audio, pista de audio y capturas
├── docs/                   Reporte técnico (PDF), presentación (PPTX), bitácora de IA e informe de pruebas
│   └── referencias/        FUENTES.md: fuentes de las fotos de referencia (no se incluyen las imágenes)
├── texturas/               LICENCIAS.md (no se usan recursos de terceros; materiales 100 % procedurales)
└── README.md
```

> **Nota:** La carpeta `renders/frames/` (2,520 archivos PNG, 5.61 GB) está excluida del historial de Git mediante `.gitignore`, pero puede regenerarse íntegramente ejecutando el render en Blender.

## Instrucciones de instalación

1. Instalar [Blender 5.0](https://www.blender.org/download/) o posterior.
2. Clonar el repositorio:
   ```bash
   git clone https://github.com/BrandonVel47/Proyecto_Computacion_Grafica.git
   cd Proyecto_Computacion_Grafica
   ```
3. *(Opcional, solo para regenerar el audio y codificar el video)* Contar con Python 3 con `numpy` y `scipy`, además de `ffmpeg` en el `PATH` del sistema:
   ```bash
   pip install numpy scipy
   ```
4. No se requiere descargar texturas externas: todos los materiales se generan de forma procedural mediante nodos de Blender.

## Instrucciones de ejecución

### 1. Reconstruir la escena y renderizar en Blender
1. Abrir `LaLineaCero.blend` en Blender desde la raíz del repositorio (para que los scripts localicen la carpeta `scripts/`).
2. Ir a la pestaña **Scripting**.
3. Abrir `scripts/00_construir_todo.py` y ejecutarlo con **Alt+P** (*Run Script*). Esto reconstruye toda la escena ejecutando los scripts `01` a `08` en orden (~2.1 s).
4. Para renderizar la secuencia completa: **Render → Render Animation** (los cuadros se guardan en `renders/frames/`).

### 2. Regenerar audio, video y pruebas automáticas (opcional)
- **Audio:** `python scripts/09_audio.py` (genera `renders/audio_ambiente.wav`).
- **Video con FFmpeg:**
  ```bash
  ffmpeg -framerate 24 -i renders/frames/frame_%04d.png -c:v libx264 -preset veryfast -crf 18 -pix_fmt yuv420p -movflags +faststart renders/LaLineaCero_mudo.mp4
  ffmpeg -i renders/LaLineaCero_mudo.mp4 -i renders/audio_ambiente.wav -c:v copy -c:a aac -b:a 192k -shortest renders/LaLineaCero.mp4
  ```
- **Pruebas automáticas:** ejecutar `scripts/10_pruebas.py` dentro de Blender (o en modo *headless* con `blender -b LaLineaCero.blend -P scripts/10_pruebas.py`). Actualiza `docs/pruebas_resultados.txt` (12 de 12 pruebas aprobadas).

### Descripción de scripts

| Script / Módulo | Función |
|---|---|
| `00_construir_todo.py` | Ejecuta los scripts `01` a `08` en orden |
| `01_geometria_base.py` | Estación: andenes, foso, vías, túneles, muros, techo, vigas, nicho de acceso y luminarias |
| `02_vagon_y_accesos.py` | Vagón naranja estacionado (con bogies y ruedas) y torniquetes |
| `03_pasillos.py` | Escalera de dos tramos, pasillo con correspondencia tapiada y vestíbulo con cortina de salida |
| `04_detalles.py` | Bancas, botes, gabinetes, cámaras, señalización, anuncios, semáforos, mapa, charcos y desorden |
| `05_tren.py` | Tren de 3 vagones que cruza la estación por la vía sur (animación jerárquica con `Tren_Rig`) |
| `06_materiales.py` | Asignación de materiales PBR procedurales por nombre de objeto |
| `07_iluminacion.py` | Luminarias fijas, parpadeantes y apagadas, semáforos, luz bajo cortina, niebla y ajustes de EEVEE |
| `08_camara.py` | Cámara sobre curva Bezier con punto de mira, avance por longitud de arco y distancia focal animada |
| `09_audio.py` | Síntesis de audio ambiental estéreo sincronizada con la distancia al tren |
| `10_pruebas.py` | Suite de 12 pruebas automáticas de reproducibilidad, geometría, iluminación, cámara y tren |
| `layout.py` | Medidas, textos de señalización y parámetros compartidos de animación |
| `lib_bpy.py` | Funciones auxiliares de modelado con `bmesh` |
| `lib_materiales.py` | Constructor de nodos para materiales PBR procedurales |

## Entregables

- **Documento técnico:** [`docs/Reporte_Proyecto_Final.pdf`](docs/Reporte_Proyecto_Final.pdf)
- **Presentación:** [`docs/Presentacion_La_Linea_Cero.pptx`](docs/Presentacion_La_Linea_Cero.pptx)
- **Producto funcional (video):** [`renders/LaLineaCero.mp4`](renders/LaLineaCero.mp4)

## Evidencias visuales

- **Video final con audio (105 s, 1080p, 24 fps):** [`renders/LaLineaCero.mp4`](renders/LaLineaCero.mp4)
- **Informe de pruebas automáticas (12/12 aprobadas):** [`docs/pruebas_resultados.txt`](docs/pruebas_resultados.txt)

### Capturas del recorrido

**Llegada al andén y tren aproximándose (cuadro 400)**  
![Llegada al andén](renders/captura_anden.png)

**Acceso con torniquetes y escalera (cuadro 1300)**  
![Acceso y escalera](renders/captura_escalera.png)

**Vestíbulo y cortina metálica de salida (cuadro 2450)**  
![Vestíbulo y salida](renders/captura_vestibulo.png)

## Créditos, licencias y uso de IA

- **Atribución de texturas y recursos:** [`texturas/LICENCIAS.md`](texturas/LICENCIAS.md)
- **Uso de herramientas de IA:** [`docs/uso_ia.md`](docs/uso_ia.md)
- **Fotografías de referencia (solo guía visual; las imágenes no se redistribuyen):** [`docs/referencias/FUENTES.md`](docs/referencias/FUENTES.md)
