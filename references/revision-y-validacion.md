# Revisión y validación

Fuente única de procedimientos de auditoría técnica, crítica estética, pulido local, validación proporcional, accesibilidad, aislamiento de pruebas gráficas y comprobaciones automatizables.

## 1. Modalidades de revisión

Elige la modalidad según el encargo y separa sus hallazgos con claridad:

- **Auditoría técnica:** verifica criterios observables de geometría y adaptabilidad, accesibilidad, teclado y foco, estados y acciones indisponibles, nitidez/renderizado por plataforma y rendimiento.
- **Crítica estética:** evalúa la calidad visual cualitativa mediante cinco ejes observables —(1) **punto focal y recorrido** acorde a la tarea, (2) **jerarquía** clara entre niveles, (3) **equilibrio, densidad adecuada a la tarea, alineación y ritmo** de espaciado, (4) **coherencia de tipografía, color, iconografía, estados y nitidez** entre superficies y (5) **identidad** adecuada al propósito—. Empieza señalando qué funciona bien y conviene conservar; formula cada observación como un ajuste concreto y sepárala de defectos técnicos. Superar la auditoría técnica no implica calidad estética.
- **Pulido local:** corrige defectos concretos de acabado en una vista existente (alineaciones, ritmo de espaciado, bordes redundantes, nitidez, recortes por DPI, contraste, visibilidad de foco y estados incompletos) respetando disposición de paneles, ubicación de controles de uso frecuente, atajos, memoria muscular del usuario y flujos vigentes. Si aparece un límite estructural que exige cambiar el flujo, documéntalo aparte en lugar de rediseñar por cuenta propia.

## 2. Validación proporcional y dimensiones independientes

Selecciona comprobaciones según alcance y riesgo (guía orientativa, no ceremonia obligatoria):

- **Ajuste puntual:** comprobación focalizada antes y después en el área afectada, verificando ausencia de regresiones de interacción o foco sin exigir matrices completas.
- **Cambio relevante:** recorrido funcional completo, crítica estética si cambia presentación, estados límite y comprobación en los tamaños y escalas afectados.
- **Cambio transversal** *(componentes compartidos, tokens, escalado, temas, tipografía o distribución general)*: identifica consumidores y valida también ventanas auxiliares, diálogos y estados afectados.

Distingue siempre cinco dimensiones independientes: **validación geométrica**, **validación funcional**, **inspección estética**, **validación de accesibilidad** y **validación de rendimiento**. Superar una no acredita ninguna de las restantes.

## 3. Aislamiento obligatorio de pruebas gráficas

- *(Requisito)* Ejecuta toda prueba gráfica automatizada en un **entorno aislado** (pantalla virtual, contenedor o sesión dedicada) y **verifica el destino gráfico efectivo** antes de lanzar pruebas que puedan abrir ventanas o inyectar eventos.
- *(Requisito)* **Nunca** abras ventanas, fuerces foco, inyectes eventos ni interfieras con el escritorio real del usuario sin autorización expresa, ni recurras silenciosamente al escritorio real cuando falle el entorno aislado.
- *(Requisito)* Aísla configuraciones persistentes en rutas temporales y **restaura cualquier estado global** del toolkit alterado por una prueba (escala DPI, tema, fuentes o estilos compartidos), o ejecuta suites sensibles en procesos separados.
- *(Requisito)* Declara las **limitaciones del entorno** (p. ej., ausencia de gestor de ventanas, aceleración o hardware objetivo) y no extrapoles evidencia visual o de renderizado de un sistema operativo a otro. Si no existe entorno seguro, declara la comprobación pendiente o usa una alternativa válida sin darla por superada.

## 4. Criterios de ejecución, accesibilidad y rendimiento

- **Interacción y estados:** recorre la tarea con teclado y puntero comprobando orden y retorno del foco, ausencia de trampas, atajos en contexto, recuperación ante errores y bloqueo efectivo de acciones indisponibles por botón, menú, atajo y lógica.
- **Geometría, renderizado y datos:** prueba ventana inicial, mínima y ampliada, escalas DPI relevantes, textos largos y colecciones vacías o extensas. Comprueba nitidez de textos, bordes, iconos y formas en las plataformas y densidades objetivo.
- **Accesibilidad:** usa [W3C WCAG2ICT](https://www.w3.org/TR/wcag2ict/) para interpretar criterios en escritorio distinguiendo requisitos aplicables, excepciones y recomendaciones (no presentes criterios web como obligación legal universal). Como referencia AA: contraste **4,5:1** en texto normal, **3:1** en texto grande y **3:1** no textual frente a colores adyacentes para información visual pertinente de componentes, estados y gráficos. Distingue la legibilidad práctica deseable en controles indisponibles de las excepciones de contraste para componentes inactivos contempladas en los estándares aplicables. Verifica legibilidad y escalado tipográfico, comprensión de estados sin depender solo del color, movimiento reducido, acceso alternativo a contenido truncado y **validación dual** en controles nuevos o propios (capturas para presentación + árbol de accesibilidad o lector de pantalla para semántica expuesta).
- **Rendimiento gráfico:** mide solo cuando el riesgo o el objetivo lo justifiquen, fijando línea base y repitiendo condiciones (entorno, método y volumen de datos). Elige métricas vinculadas al problema (arranque interactivo, latencia de interacción, fluidez de desplazamiento, renderizado, consumo en reposo/recursos o tamaño distribuido). Distingue intervalo nominal de refresco de latencia de interacción; evalúa sobre hardware objetivo sin umbrales universales arbitrarios ni extrapolaciones.

## 5. Harness Engineering aplicado a interfaces

Cuando el riesgo o la repetición lo justifiquen, transforma las directrices en comprobaciones ejecutables siguiendo esta secuencia:

1. **Requisito de interfaz** → 2. **Criterio observable** → 3. **Comprobación ejecutable** (si es viable) → 4. **Evidencia** → 5. **Corrección** → 6. **Prevención de regresiones**.

Deriva las expectativas de requisitos observables y fuentes independientes de la lógica comprobada. *(Recomendación)* Cuando resulte útil, comprueba la eficacia del detector frente a un defecto conocido o introducido deliberadamente en un entorno de prueba.

Mecanismos reutilizables (agnósticos al toolkit; impleméntalos en el proyecto, no en la skill):

- **Auditoría geométrica automatizada:** recorre una matriz `(ventana/estado × tamaño × escala DPI)` comparando dimensiones asignadas frente a requeridas (cuando el toolkit las exponga) y verificando contención y visibilidad de controles fijos. Al evaluar contenedores con desplazamiento, excluye únicamente el desbordamiento legítimo respecto al área visible del contenedor —no todos sus descendientes— para seguir comprobando recortes internos, controles inaccesibles, contenido inalcanzable mediante desplazamiento y visibilidad de controles fijos; revisa falsos positivos y límites del instrumento.
- **Comparaciones visuales reproducibles:** captura estados antes y después con datos, dimensiones, escala, tema y plataforma equivalentes; genera vistas ampliadas de detalles finos cuando proceda y distingue diferencias aceptables de regresiones.
- **Pruebas contractuales de estados:** comprueba representación visual y accesible de acciones indisponibles y ausencia de efectos indebidos al activarlas por cualquier vía.
- **Comprobaciones de contraste:** calcula ratios sobre pares cromáticos a partir de tokens, considerando fondos reales, transparencias, estados y excepciones; no sustituye una auditoría completa de accesibilidad.
- **Aislamiento y restauración del entorno:** verifica no interferencia con el usuario, aislamiento de configuración persistente, restauración del estado global o aislamiento por proceso y ausencia de recursos o hilos residuales.
- **Rendimiento gráfico:** registra las magnitudes relevantes en comparaciones reproducibles sin umbrales universales arbitrarios.
- **Regresiones transversales:** identifica consumidores de piezas compartidas y ejecuta pruebas sobre las demás ventanas y estados afectados.

Ante comprobaciones repetitivas, aprovecha o crea mecanismos persistentes en el proyecto (pruebas, validadores, hooks o CI) según su utilidad y coste. Registra plataforma, condiciones, resultado reproducible y límites, compartiendo el registro con el flujo del proyecto si ambos aplican.
