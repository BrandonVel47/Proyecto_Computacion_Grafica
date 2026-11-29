# Uso de Herramientas de IA

Bitácora de uso de IA del proyecto *La Línea Cero* (resumida también en la sección 7.7 y el
Anexo A del reporte técnico).

**Herramienta:** Claude, de Anthropic.

**Punto de partida.** El autor elaboró en Blender los modelos iniciales de la estación (andenes,
foso de vías, vagón, escalera, muros y luminarias) y seleccionó las fotografías de referencia.
Como esos modelos tenían problemas de proporción, escala y acabado, se rehicieron con apoyo de
la IA como scripts procedurales en Python (`bpy`), tomando como base los modelos del autor, las
fotografías y sus indicaciones. Todos los scripts fueron ejecutados, revisados y validados por el
autor en Blender, quien puede explicar técnicamente cada componente.

| Fecha | Uso de la herramienta | Contribución del autor |
|---|---|---|
| 2026-11-23 (antes de crear el repositorio) | Plan de trabajo por fases, propuesta de distribución de la estación y primera versión del script de geometría (`01_geometria_base.py`) a partir de los modelos iniciales del autor | Tema, objetivos y alcance; modelos iniciales en Blender; fotografías de referencia; decisión de rehacer los modelos como scripts; ejecución y revisión en Blender |
| 2026-11-24 | Reescritura (v2) del script de geometría para seguir con más fidelidad las fotografías de referencia | Selección de las fotografías, corrección de proporciones, creación del repositorio en GitHub y revisión del resultado |
| 2026-11-25 | Módulos compartidos (`layout.py`, `lib_bpy.py`, `lib_materiales.py`), vagón y torniquetes (`02_vagon_y_accesos.py`), materiales procedurales, iluminación con parpadeo y niebla, primer recorrido de cámara y ajuste de sombras de EEVEE | Decisiones de diseño del vagón, la paleta y los estados de las luminarias; detección de defectos (vagón flotando, escena sin cámara, memoria de sombras agotada) y revisión de los cuadros de verificación |
| 2026-11-26 a 27 | Ampliación del escenario (`03_pasillos.py`, `04_detalles.py`, `05_tren.py`), reorganización de los scripts 00 a 08 con cámara por longitud de arco, ajustes de iluminación, sintetizador de audio (`09_audio.py`) y comandos de FFmpeg | Idea de ampliar la estación con pasillos y un tren en movimiento, recorrido narrativo y encuadres, render completo de 2,520 cuadros, ajuste auditivo del sonido del tren y codificación del video |
| 2026-11-28 | Suite de 12 pruebas automáticas (`10_pruebas.py`), gráficas con Matplotlib, borradores y revisión de estilo del documento técnico | Ejecución y validación de las pruebas, revisión del video cuadro por cuadro y revisión y adaptación de todo el documento |
| 2026-11-29 | Revisión del documento contra la rúbrica, presentación en PowerPoint y corrección de esta bitácora | Revisión de los cambios y aprobación final de los entregables |

No se usaron texturas, modelos ni audios de terceros o prefabricados por IA.
