# Diseño y componentes

Guía de ingeniería de interfaces de escritorio para estructura de ventanas, adaptabilidad, controles, estados, accesibilidad operativa y rendimiento gráfico. Para dirección visual, color, tipografía y nitidez, consulta [Diseño visual y estética](diseno-visual-y-estetica.md).

## 1. Estructura y adaptabilidad de ventanas y diálogos

- *(Requisito)* Aplica los criterios de adaptación a **todas las superficies**: ventana principal, ventanas auxiliares o flotantes y diálogos modales.
- Parte del contenido y las acciones frecuentes: define qué elemento domina, qué acciones acompañan a su objeto y qué regiones absorben crecimiento, se desplazan o conservan su posición. Elige la navegación por relaciones entre tareas, frecuencia y espacio disponible.
- *(Requisito)* **Protege los controles fijos** (cabeceras, barras de acción y pies de diálogo) frente a áreas expansibles o desplazables para impedir recortes o expulsiones fuera de la ventana al reducir tamaño o aumentar escala.
- Deriva tamaños mínimos, alturas de fila, iconos y saltos de línea de las métricas reales de tipografía, escala DPI y espacio disponible —no de constantes rígidas en píxeles— y acota los diálogos al área útil de pantalla.
- Adapta barras y cabeceras (p. ej., reflujo en varias filas) y muestra barras de desplazamiento únicamente cuando el contenido exceda el espacio visible.
- *(Requisito)* Cuando la plataforma aplique escalado por mapa de bits si no se declara soporte DPI, **inicializa la conciencia DPI antes de crear ventanas**.
- *(Requisito)* Si un texto se trunca legítimamente por falta de espacio, ofrece **acceso alternativo al contenido completo** (ayuda emergente, panel de detalle o expansión accesible) sin ocultar información crítica tras un gesto no descubrible y asegurando que estas ayudas no dependan exclusivamente del puntero y sean accesibles por teclado cuando corresponda.

## 2. Controles, estados e interacción

- Usa controles estándar cuando su semántica y comportamiento encajen. Estilízalos, compónlos o crea uno propio cuando una interacción específica o la identidad del producto lo justifiquen.
- *(Requisito)* Todo control propio debe exponer nombre, rol, valor, estados y acciones pertinentes en la API de accesibilidad, soportar foco, navegación y activación por teclado, ofrecer alternativas a gestos complejos y responder a escala, contraste y temas del sistema.
- Diseña los estados alcanzables de cada control y flujo: separa **selección** y **foco**; indica progreso, bloqueo, cancelación y recuperación en operaciones largas; expresa estados sin depender solo del color.
- *(Requisito)* **Acciones indisponibles:** cuando convenga mantener visible una acción deshabilitada o restringida, diferénciala visual y semánticamente de forma legible (texto, fondo e icono) y **bloquéala en todas sus vías de entrada** (botón, menú, atajos de teclado y lógica subyacente).
- Ajusta `Enter` y `Esc` al contexto activo (edición multilínea, menú abierto, diálogo). Reserva los diálogos bloqueantes para decisiones que realmente detengan el flujo. No hagas depender funciones esenciales solo de atajos, gestos o acciones al situar el puntero.
- Preserva el estado de trabajo relevante al cambiar de vista, redimensionar o interrumpir una operación, facilitando recuperación y evitando pérdidas accidentales de datos.
- Haz perceptible la respuesta a la entrada (cambio visual inmediato, estado de espera o progreso). Ajusta la duración de animaciones a su propósito, frecuencia y coste, respetando la preferencia de movimiento reducido de la plataforma.
- *(Condicional: renderizado web en escritorio)* Integra ventanas, menús, foco y atajos con el sistema; conserva selección, copia y menús contextuales donde aporten utilidad y comprueba el comportamiento en el motor y plataforma reales del proyecto.

## 3. Separación, reutilización y rendimiento gráfico

- *(Recomendación)* Mantén una **separación proporcionada** entre modelo, lógica, interacción y presentación; evita tanto acoplar lógica costosa a eventos visuales como introducir capas o arquitecturas complejas sin necesidad.
- Reutiliza tokens y **componentes compuestos compartidos** para patrones repetidos. Al corregir defectos visuales o modificar piezas compartidas, busca **causas comunes** e identifica todos los **consumidores afectados** en otras ventanas antes de aplicar parches aislados.
- Mantén breves los trabajos en el hilo de interfaz y difiere la inicialización no esencial. Aplica **actualización gráfica selectiva** de los elementos visibles afectados —sin recomponer toda la vista ni repetir cálculos o cargas costosas— cuando el coste observado, la complejidad de la vista y los mecanismos del toolkit lo justifiquen.
- Introduce carga incremental, **virtualización** o trabajo en segundo plano solo cuando exista necesidad o beneficio justificado por datos reales o representativos. Al virtualizar, conserva foco, selección y navegación accesible.
- *(Requisito en trabajo asíncrono)* **Invalida resultados tardíos u obsoletos** (cambios de vista, sesión, tamaño o versión de datos) antes de aplicarlos en pantalla y garantiza la **liberación ordenada** de cachés, recursos gráficos y trabajadores al cerrar o cambiar de contexto.
- Aprovecha las capacidades existentes del proyecto; antes de añadir una dependencia nueva, contrasta su beneficio frente a su coste en distribución, licencia, consumo y mantenimiento.
