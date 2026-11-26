# Revisión y validación

## Modalidades de revisión

Elige la modalidad según el encargo y evita mezclarlas sin distinción:

- **Auditoría técnica**: verifica criterios observables de accesibilidad, interacción, manejo de foco, estados límite, adaptación de ventana y rendimiento.
- **Crítica estética**: evalúa composición, punto focal, jerarquía visual, equilibrio, coherencia del sistema e identidad respecto al propósito de la aplicación. Apóyate en [Diseño visual y estética](diseno-visual-y-estetica.md) para sus criterios visuales; una interfaz puede superar toda comprobación técnica y aun así resultar plana o incoherente.
- **Pulido**: corrige detalles concretos de acabado en una vista existente (alineación entre controles y paneles, ritmo de espaciado, contraste en los temas activos, visibilidad del foco y estados de control incompletos) respetando la disposición de ventana, los atajos y los flujos actuales.

## Procedimiento proporcional y criterios observables

- **Ajuste puntual o pulido local**: inspecciona el área afectada antes y después en condiciones equivalentes; comprueba alineación, ritmo de espaciado, contraste, estados visuales y ausencia de regresiones de interacción o foco.
- **Crítica estética o revisión de vista**: identifica primero qué funciona y conviene preservar. Evalúa sobre captura o ejecución criterios observables: qué atrae la mirada en el primer vistazo, diferenciación clara entre niveles jerárquicos, densidad adecuada a la tarea, alineación y aire entre grupos, coherencia de iconos/controles y encaje del carácter visual. Formula cada hallazgo como un cambio concreto y sepáralo de los defectos técnicos.
- **Auditoría completa o rediseño**: combina crítica estética, comprobaciones en ejecución y medición de rendimiento cuando exista riesgo o meta explícita. Prioriza por impacto en la tarea, agrupa hallazgos que compartan causa raíz y distingue defectos bloqueantes de mejoras de acabado.

## Comprobaciones en ejecución

- Para cambios en una interfaz existente, compara el estado anterior y posterior en condiciones equivalentes y comprueba las regresiones visuales y de interacción relevantes, incluso fuera del área modificada.
- Recorre la tarea afectada con teclado y puntero cuando corresponda. Comprueba orden y retorno del foco, ausencia de trampas, atajos en contexto, recuperación tras errores y estados de selección o progreso que cambien el flujo.
- Observa la vista con tamaños y datos representativos. Según el cambio, incluye ventana mínima, redimensionado, escala o cambio de monitor, textos largos y temas relevantes. En una colección, prueba vacío y volumen alto cuando puedan cambiar el comportamiento.
- Con controles nuevos o personalizados, revisa lo que expone el árbol de accesibilidad y prueba con un lector de pantalla cuando el riesgo lo justifique. Una captura sirve para examinar recortes, contraste, jerarquía y foco visible. El árbol sirve para examinar semántica expuesta. Registra también las pruebas de interacción realizadas.
- Para interpretar contraste en software de escritorio, usa WCAG2ICT y los criterios aplicables al proyecto. Como referencia AA, el texto normal requiere 4,5:1 y el texto grande 3:1, con las excepciones del criterio. Para contraste no textual, comprueba 3:1 frente a colores adyacentes para la información visual pertinente de componentes, estados y gráficos, conforme al criterio aplicable. [W3C WCAG2ICT](https://www.w3.org/TR/wcag2ict/).

## Rendimiento y evidencia

Mide cuando el riesgo o el objetivo lo justifiquen. Define una línea base y compara con el mismo entorno, método y volumen de datos. Elige las métricas vinculadas al problema, como tiempo desde un arranque en frío hasta poder actuar, latencia de una acción, fluidez de desplazamiento, CPU y memoria de los procesos relevantes en reposo o tamaño distribuido. El intervalo nominal entre refrescos depende de la pantalla y es distinto de la latencia de interacción. Usa objetivos del proyecto o justificados por el escenario.

Evalúa el rendimiento respecto al hardware objetivo, incluidos equipos de prestaciones limitadas cuando formen parte de los requisitos. No impongas umbrales universales ni extrapoles resultados a equipos no probados.

Usa las herramientas ya disponibles. Si solo hay una pantalla virtual, indica qué comportamiento se ha observado allí. Si solo hay código o capturas, detalla qué puedes corroborar con ese material y qué requiere ejecución. Indica plataforma, condiciones, resultado reproducible y límites pertinentes. Comparte el registro con el flujo de proyecto si ambos aplican.
