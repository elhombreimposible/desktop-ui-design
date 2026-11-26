# Diseño visual y estética

Guía práctica para tomar decisiones de dirección visual, composición, crítica estética y pulido en aplicaciones de escritorio. Complementa la arquitectura e interacción de [Diseño y componentes](diseno-y-componentes.md) y el método de [Revisión y validación](revision-y-validacion.md).

## 1. Dirección estética y personalidad visual

- Antes de elegir colores, fuentes o estilos de controles, formula una dirección concreta en dos o tres decisiones verificables: qué hace la vista, qué carácter visual corresponde a su propósito (p. ej., sobrio y técnico, editorial, táctil, expresivo o integrado con el sistema) y qué elemento lleva el protagonismo visual.
- Ajusta la expresividad al contexto de uso. Una herramienta de trabajo prolongado suele ganar claridad con un lienzo sereno donde destaque el contenido del usuario; una aplicación creativa, educativa o de ocio puede justificar mayor riqueza cromática, textura o carácter propio. No hay un estilo válido para todas las aplicaciones.
- Evita soluciones por inercia cuando no respondan al problema: tarjetas idénticas anidadas sin jerarquía, degradados gratuitos o estética de página promocional trasladada a una ventana de trabajo.

## 2. Tipografía y jerarquía

- Define una escala corta con roles explícitos: título de vista, encabezados de sección, cuerpo y controles, metadatos secundarios y, si procede, texto monoespaciado o cifras. Evita crear tamaños sueltos sin función.
- Parte de la tipografía del sistema cuando primen la integración nativa, la legibilidad inmediata y el arranque ligero. Incorpora una fuente propia cuando aporte identidad real, mejor lectura o cobertura específica, comprobando glifos, fuentes de respaldo, pesos, licencia y efecto en peso y arranque.
- Construye jerarquía combinando tamaño, peso, espaciado y contraste tonal, no solo agrandando texto. En contadores, tablas o medidas que cambian o se comparan, usa figuras tabulares o monoespaciadas. Mantén anchos de línea e interlineados cómodos en textos continuos.

## 3. Paletas cromáticas y uso semántico del color

- Define la paleta por **roles** antes que por muestras sueltas: superficies (fondo base, plano secundario, área de trabajo), tinta (primaria, secundaria, atenuada), bordes o separadores, acento principal y estados semánticos (éxito, aviso, error, información).
- Reserva el color de acento para la acción principal, la selección activa y los puntos de atención clave. Cuando demasiados elementos compiten en saturación, la jerarquía desaparece.
- Si la aplicación admite tema claro y oscuro, ajusta luminosidad, contraste entre superficies y saturación por separado para cada tema en lugar de invertir valores mecánicamente. Verifica la legibilidad de cada combinación antes de consolidar la paleta.

## 4. Espaciado, proporciones y composición

- Valida primero la jerarquía sin depender del color (en escala de grises o esquema simple): orden de lectura, tamaño relativo, peso y agrupación deben explicar qué es primario y qué es secundario.
- Aplica proximidad con intención: menos espacio entre elementos que forman una unidad y más separación entre bloques distintos. Adopta una escala modular coherente (p. ej., múltiplos de 4 u 8 unidades lógicas) y úsala de forma consistente en márgenes, rellenos y huecos.
- Prefiere el espacio en blanco, la alineación limpia y cambios sutiles de superficie frente a rodear cada bloque con bordes o tarjetas anidadas. Alinea cabeceras, etiquetas y controles sobre ejes claros para reducir el ruido visual.

## 5. Densidad visual en aplicaciones de escritorio

- Elige la densidad según la frecuencia de uso, la complejidad de los datos y la experiencia del usuario:
  - **Densa / técnica**: paneles de inspección, tablas, barras de herramientas y flujos repetitivos donde conviene ver muchos datos y actuar rápido sin desplazamiento constante.
  - **Equilibrada**: vistas generalistas que combinan lectura, configuración y acciones principales.
  - **Holgada / focalizada**: asistentes, lectura o tareas ocasionales donde la claridad inmediata prima sobre el volumen simultáneo.
- Distingue densidad útil de saturación. Comprimir controles solo mejora la vista si se conservan la escaneabilidad, los márgenes internos legibles, objetivos cómodos de puntero y una separación clara entre grupos.

## 6. Iconografía y coherencia de componentes

- Usa un único estilo de iconos en la aplicación (mismo lenguaje de trazo o relleno, peso visual, radio y proporción óptica) y ajusta su tamaño a la métrica de los controles.
- Acompaña los iconos con etiqueta visible cuando la acción no sea universalmente inequívoca o haya espacio suficiente. Reserva los botones de solo icono para acciones muy frecuentes y reconocibles, siempre con nombre accesible y ayuda contextual.
- Consolida decisiones reutilizables —radios, grosores de borde, elevación y estados (reposo, sobrevuelo, pulsado, seleccionado, enfocado, deshabilitado)— en tokens o estilos compartidos para que toda la interfaz pertenezca al mismo sistema visual.

## 7. Exploración de alternativas visuales

- En vistas principales nuevas, rediseños o encargos de identidad abiertos, plantea dos o tres direcciones visuales realmente diferenciadas antes de bajar al detalle de implementación.
- Contrasta cada opción en ejes concretos —estructura y foco dominante, superficies y paleta, carácter tipográfico y densidad— y explica qué gana y qué sacrifica frente a la tarea principal. Evita ofrecer variaciones casi idénticas que solo cambien un color de acento.
- Cuando la dirección visual ya esté asentada o el cambio sea acotado, omite la exploración abierta y trabaja con coherencia dentro del sistema existente.

## 8. Crítica estética independiente de la auditoría técnica

- Separa la crítica estética de la auditoría técnica (accesibilidad, teclado, errores o rendimiento). Una interfaz puede pasar todas las comprobaciones técnicas y resultar plana, confusa o incoherente.
- Evalúa cinco ejes observables:
  1. **Punto focal y recorrido**: qué atrae la mirada al abrir la vista y si el orden visual sigue la tarea principal.
  2. **Jerarquía**: si primario, secundario y terciario se distinguen de un vistazo.
  3. **Equilibrio y ritmo**: si proporciones, alineación y espaciado respiran de forma regular.
  4. **Coherencia del sistema**: si tipografía, color, iconos, radios y estados hablan el mismo idioma.
  5. **Identidad**: si el tono visual encaja con el propósito del producto en lugar de parecer genérico.
- Empieza señalando qué funciona bien y conviene conservar. Formula cada observación como un ajuste concreto y observable, evitando valoraciones vagas.

## 9. Pulido local de interfaces de escritorio existentes

- Cuando el encargo sea afinar una vista ya en uso, mantén la disposición de paneles, la ubicación de controles frecuentes, los atajos de teclado y la memoria muscular del usuario.
- Centra el ajuste en defectos concretos de acabado: desalineaciones entre etiquetas, barras de herramientas y campos, saltos irregulares de relleno o margen, bordes redundantes entre paneles contiguos, recortes al cambiar de escala DPI, contrastes justos en tema claro u oscuro, indicadores de foco poco visibles y estados de control incompletos.
- Si durante el ajuste local aparece un límite estructural de ventana o navegación que no puede resolverse sin cambiar el flujo, documéntalo por separado en lugar de reorganizar la interfaz por tu cuenta.
