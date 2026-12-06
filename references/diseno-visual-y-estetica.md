# Diseño visual y estética

Guía para decisiones de dirección visual, composición, tipografía, color, densidad, iconografía y nitidez en aplicaciones de escritorio. Complementa la ingeniería de [Diseño y componentes](diseno-y-componentes.md); los procedimientos de auditoría técnica, crítica estética y pulido local se concentran en [Revisión y validación](revision-y-validacion.md).

Una interfaz técnicamente correcta no es necesariamente una interfaz estéticamente satisfactoria: la claridad visual, la proporción y la coherencia reducen carga cognitiva y errores.

## 1. Dirección estética y personalidad visual

- *(Recomendación)* Antes de elegir colores, fuentes o estilos, formula dos o tres decisiones observables: tarea principal de la vista, carácter visual adecuado al propósito (sobrio y técnico, editorial, táctil, expresivo o integrado con el sistema) y elemento protagonista.
- Ajusta la expresividad al uso real: herramientas prolongadas suelen beneficiarse de un lienzo sereno donde destaque el contenido; aplicaciones creativas, educativas o de ocio admiten mayor riqueza visual. No existe un estilo universal válido para todas las aplicaciones.
- Evita soluciones por inercia ajenas al problema: tarjetas idénticas anidadas sin jerarquía, degradados gratuitos o estética promocional trasladada a una ventana de trabajo.

## 2. Tipografía y legibilidad

- *(Recomendación)* Define una escala tipográfica corta con roles explícitos (título de vista, encabezados de sección, cuerpo y controles, metadatos secundarios y, si procede, cifras o texto monoespaciado); evita tamaños sueltos sin función.
- Parte de la tipografía del sistema cuando primen integración nativa, legibilidad inmediata y arranque ligero. Incorpora una fuente propia solo cuando aporte identidad, mejor lectura o cobertura lingüística real, comprobando glifos, respaldo, pesos, licencia y coste en arranque y distribución.
- Construye jerarquía combinando tamaño, peso, espaciado y contraste tonal, no solo agrandando texto. En contadores, tablas o medidas comparables usa figuras tabulares o monoespaciadas; mantén anchos de línea e interlineados cómodos en textos continuos.

## 3. Color semántico y contraste

- *(Recomendación)* Define la paleta por **roles** antes que por muestras sueltas: superficies (fondo base, plano secundario, área de trabajo), tinta (primaria, secundaria, atenuada), bordes o separadores, acento principal y estados semánticos (éxito, aviso, error, información).
- Reserva el acento para la acción principal, la selección activa y los puntos de atención clave; saturar demasiados elementos anula la jerarquía.
- *(Requisito)* No comuniques estados críticos ni diferencias funcionales únicamente mediante color; acompáñalos de texto, forma, icono o patrón.
- Si se admiten tema claro, oscuro o alto contraste, calibra luminosidad, contraste entre superficies y saturación por separado en cada tema en lugar de invertir valores mecánicamente, verificando la legibilidad de cada par relevante.

## 4. Espaciado, proporciones y composición

- *(Criterio observable)* Valida primero la jerarquía sin depender del color (en escala de grises o esquema simple): orden de lectura, tamaño relativo, peso y agrupación deben indicar de inmediato qué es primario y qué es secundario.
- Aplica proximidad con intención: menor separación dentro de una unidad lógica y mayor entre bloques distintos. Adopta una escala modular coherente con el proyecto (p. ej., múltiplos de 4 u 8 unidades lógicas) sin imponer una geometría fija universal.
- Prefiere aire, alineación en ejes claros y cambios sutiles de superficie frente a rodear cada grupo con bordes o tarjetas anidadas.

## 5. Densidad visual

- Ajusta la densidad a la frecuencia de uso, complejidad de los datos y perfil del usuario:
  - **Densa / técnica:** paneles de inspección, tablas, barras de herramientas y flujos repetitivos que requieren visión simultánea y acción rápida.
  - **Equilibrada:** vistas generalistas que combinan lectura, configuración y acciones principales.
  - **Holgada / focalizada:** asistentes, lectura o tareas ocasionales donde prima la claridad inmediata.
- Distingue densidad útil de saturación: compactar solo mejora la vista si conserva escaneabilidad, márgenes internos legibles, objetivos cómodos de puntero y separación clara entre grupos.

## 6. Iconografía, nitidez y coherencia transversal

- Usa un único lenguaje de iconos en toda la aplicación (mismo estilo de trazo o relleno, peso visual y proporción óptica) ajustado a la métrica de los controles. Acompaña los iconos con etiqueta visible cuando la acción no sea inequívoca o haya espacio; reserva botones de solo icono para acciones muy frecuentes y reconocibles, siempre con nombre accesible y ayuda contextual.
- *(Criterio observable)* Cuida la **nitidez** de textos, bordes finos, líneas, iconos y formas redondeadas en las plataformas y densidades DPI objetivo: evita escalado bitmap borroso, trazos subpíxel difuminados y bordes desproporcionados.
- *(Recomendación)* Consolida tokens (color, tipografía, espaciado, radios, grosores de borde, estados —incluidos foco y deshabilitado, con iconografía legible—) y **componentes compuestos reutilizables** (campos de solo lectura, barras, pies de diálogo, menús) para mantener una identidad coherente entre **todas las superficies**: pantalla inicial, ventana principal, ventanas auxiliares, diálogos y menús. Equilibra personalización, integración con el escritorio y rendimiento.

## 7. Exploración de alternativas visuales

- *(Recomendación condicional)* Aplica exploración abierta **solo** en encargos de identidad abiertos, vistas principales nuevas con incertidumbre real o cuando se soliciten opciones: plantea dos o tres direcciones realmente diferenciadas (estructura y foco dominante, superficies y paleta, carácter tipográfico y densidad) explicando qué gana y qué sacrifica cada una frente a la tarea principal.
- Omite esta exploración cuando el sistema visual ya esté asentado o el cambio sea acotado; trabaja entonces con coherencia dentro del sistema existente.
