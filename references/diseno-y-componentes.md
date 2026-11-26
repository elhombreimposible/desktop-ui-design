# Diseño y componentes

## Estructura de ventana y adaptación

Para decisiones de dirección estética, tipografía, color, espaciado, densidad e iconografía, consulta [Diseño visual y estética](diseno-visual-y-estetica.md).

- Parte del contenido y de las acciones frecuentes. Decide qué elemento domina, qué acciones quedan cerca de su objeto y qué regiones crecen, se desplazan o conservan su posición al redimensionar. Escoge la navegación por las relaciones entre tareas y su frecuencia. Una mesa de trabajo puede necesitar un inspector estable, mientras que una utilidad breve puede resolverse en una sola ventana.
- Adapta tamaños al contenido, a las unidades lógicas del toolkit y a las métricas del sistema. Revisa el tamaño mínimo útil, la ampliación, los cambios de escala y los textos largos sin ocultar información esencial tras un gesto de puntero.

## Controles e interacción

- Usa controles estándar cuando su semántica y comportamiento encajen. Estiliza o compón los existentes si resuelven la interacción, o crea uno propio cuando una interacción específica o un rasgo de identidad lo justifique. Para un control propio expón nombre, rol, valor, estados y acciones pertinentes en la API de accesibilidad. Define foco, navegación y activación con teclado, alternativas a gestos cuando proceda y respuesta a escala, contraste y temas.
- Diseña para los estados alcanzables. Considera selección y foco por separado, y en operaciones largas indica progreso, bloqueo, cancelación y recuperación según lo que admita el flujo. Ajusta Enter y Esc al contexto activo, como la edición multilínea o un menú abierto. Reserva los diálogos bloqueantes para decisiones que realmente detengan el flujo.
- Preserva el estado de trabajo relevante al cambiar de vista, redimensionar o interrumpir una operación. Facilita la recuperación y evita pérdidas accidentales de datos.
- No hagas depender las funciones esenciales exclusivamente de gestos, atajos o acciones al situar el puntero; proporciona alternativas visibles y accesibles.
- Si el renderizado es web, integra la experiencia de ventanas, menús y atajos con el sistema. Conserva selección, copia y acciones contextuales donde sean útiles. Comprueba el comportamiento en el motor y plataforma que usa el proyecto.
- Haz perceptible la respuesta a la entrada. Elige la duración de una transición por su propósito, frecuencia y coste, y respeta la preferencia de movimiento reducido que exponga la plataforma.

## Coste de implementación

Mantén breves los trabajos en el hilo de interfaz. Difiere la inicialización no esencial y considera carga incremental, virtualización o trabajo en segundo plano según la operación y el coste observado. Al virtualizar, conserva foco, selección y navegación accesible. Aprovecha las capacidades existentes y compara el beneficio de una dependencia nueva con su coste de distribución, licencia, consumo y mantenimiento.
