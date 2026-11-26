# desktop-ui-design

Skill en español para diseñar, mejorar, revisar y validar interfaces gráficas de aplicaciones de escritorio con agentes de código, independientemente del toolkit gráfico utilizado (incluidas aplicaciones de escritorio con renderizado web).

> **Alcance:** orientada a trabajo visual, estructura de ventana, interacción, accesibilidad y rendimiento de interfaces de escritorio. No cubre sitios web convencionales, utilidades de línea de comandos (CLI) ni cambios de lógica sin impacto en la interfaz.

## Capacidades principales

- **Encuadre proporcional al encargo:** distingue entre microajustes puntuales (que se resuelven con el núcleo) y vistas nuevas o rediseños (que requieren concretar tarea principal y carácter visual).
- **Dirección estética y sistema visual:** criterios para tipografía, paletas cromáticas por roles semánticos, composición en escala de grises, densidad según tarea, iconografía, tokens reutilizables y exploración de alternativas visuales.
- **Arquitectura de ventana, controles e interacción:** selección de controles estándar o personalizados por función, adaptación al redimensionado y escala del sistema, manejo completo de teclado y puntero, estados alcanzables y gestión del coste en el hilo de interfaz.
- **Modalidades diferenciadas de revisión:** separa **auditoría técnica**, **crítica estética** y **pulido local** (mejoras concretas de acabado respetando disposición de ventana, atajos y flujos existentes).
- **Validación basada en evidencia:** pautas para comprobaciones en ejecución (teclado, puntero, tamaños, temas, árbol de accesibilidad y contraste conforme a WCAG2ICT) y medición comparativa de rendimiento, distinguiendo siempre lo observado de lo no verificado.

## Compatibilidad

La skill sigue la especificación [Agent Skills](https://agentskills.io/specification) (`SKILL.md` con frontmatter YAML y carpeta `references/`).

### Comprobado hasta ahora

- **Estructura y metadatos:** frontmatter YAML válido en `SKILL.md`, enlaces internos relativos en ASCII, metadatos opcionales en `agents/openai.yaml` conforme a la guía de OpenAI Codex y archivo `LICENSE` (MIT).
- **Descubrimiento local en Linux:** se ha verificado la resolución del enlace simbólico global en `~/.agents/skills/desktop-ui-design` (ruta de usuario de Codex y ruta detectada en el entorno local actual de Antigravity).
- **Independencia de toolkit:** las instrucciones se expresan mediante criterios observables sin depender de un framework concreto (aplicables a Qt/PyQt/PySide/QML, GTK, WinUI, WPF, wxWidgets, Tkinter, Slint, Iced, Tauri, Electron, etc.).

### Pendiente de comprobación práctica completa

- **Pruebas de activación en sesiones nuevas de Codex y Antigravity:** las rutas oficiales se han contrastado con la documentación y el enlace global en Linux resuelve correctamente, pero las pruebas de activación en sesiones nuevas de ambos agentes (incluida la ruta global documentada `~/.gemini/config/skills/` en Antigravity) siguen pendientes.
- **Otros clientes compatibles con Agent Skills** (como Claude Code, GitHub Copilot o Cursor): teóricamente compatibles por seguir `SKILL.md`, sin pruebas sistemáticas realizadas.
- **Windows y macOS:** no se han realizado pruebas sistemáticas fuera de Linux. En particular, en Windows sin `core.symlinks=true` (o sin Modo de desarrollador), Git puede materializar el enlace simbólico `agent.md -> SKILL.md` como un archivo de texto con la ruta `SKILL.md`; esto no afecta a los agentes que leen directamente `SKILL.md`.

## Estructura de archivos

```text
desktop-ui-design/
├── SKILL.md                               # Núcleo de instrucciones y enrutamiento a referencias
├── agent.md -> SKILL.md                   # Enlace simbólico de compatibilidad hacia SKILL.md
├── README.md                              # Documentación pública del repositorio
├── LICENSE                                # Licencia MIT de la skill
├── .gitignore                             # Exclusiones básicas de archivos temporales y de editor
├── agents/
│   └── openai.yaml                        # Metadatos de presentación para Codex
└── references/
    ├── diseno-visual-y-estetica.md        # Dirección estética, tipografía, color, densidad, crítica y pulido
    ├── diseno-y-componentes.md            # Estructura de ventana, controles, interacción y coste de implementación
    ├── revision-y-validacion.md           # Auditoría técnica, crítica estética, pulido, ejecución y rendimiento
    └── procedencia-y-licencias.md         # Fuentes de referencia, licencias verificadas y criterios de atribución
```

## Cómo funciona (Progressive Disclosure)

La skill está organizada en tres niveles de carga para evitar consumir contexto innecesario:

1. **Descubrimiento:** el agente lee únicamente `name` y `description` del frontmatter de `SKILL.md` para decidir si la tarea entra en el alcance de la skill.
2. **Núcleo (`SKILL.md`):** al activarse, carga las directrices esenciales. Para un microajuste o un cambio técnico acotado, este nivel basta.
3. **Referencias bajo demanda (`references/`):** solo se leen los documentos pertinentes al encargo concreto (estética, componentes, revisión/validación o procedencia).

## Instalación

Las rutas oficiales varían según el agente y el alcance (usuario o proyecto).

### OpenAI Codex

Según la documentación oficial de [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills):

- **Alcance de usuario (global):** `~/.agents/skills/desktop-ui-design`
- **Alcance de repositorio (proyecto):** `.agents/skills/desktop-ui-design`

```bash
# Instalación global para Codex
git clone https://github.com/elhombreimposible/desktop-ui-design.git ~/.agents/skills/desktop-ui-design
```

### Antigravity

Según la documentación oficial de [Antigravity](https://antigravity.google/docs/skills):

- **Alcance global documentado:** `~/.gemini/config/skills/desktop-ui-design`
- **Alcance de workspace (proyecto):** `.agents/skills/desktop-ui-design` (o `.agent/skills/desktop-ui-design`)

```bash
# Instalación global en la ruta documentada de Antigravity
git clone https://github.com/elhombreimposible/desktop-ui-design.git ~/.gemini/config/skills/desktop-ui-design
```

> **Nota sobre instalación compartida con enlace simbólico:** si mantienes una única copia local del repositorio (por ejemplo, para compartirla entre Codex y Antigravity), puedes enlazarla desde la ruta correspondiente con `ln -s /ruta/local/desktop-ui-design ~/.agents/skills/desktop-ui-design` (y, si tu configuración de Antigravity utiliza la ruta global documentada, también hacia `~/.gemini/config/skills/desktop-ui-design`). En Linux se ha comprobado el descubrimiento en `~/.agents/skills/desktop-ui-design`; la ruta `~/.gemini/config/skills/desktop-ui-design` corresponde a la documentación oficial y queda pendiente de prueba independiente en instalación limpia.
>
> **Nota para Windows:** si clonas el repositorio en Windows y necesitas que `agent.md` funcione como enlace simbólico, habilita `git config --global core.symlinks true` con permisos de enlace simbólico; en caso contrario, utiliza directamente `SKILL.md`.

## Ejemplos de activación y uso

La skill se activa automáticamente cuando pides tareas de interfaz de escritorio, o de forma explícita mencionando `desktop-ui-design`.

### Ejemplos en los que aplica

- **Microajuste puntual:** *"Corrige la alineación de las etiquetas y el orden de tabulación en el diálogo de preferencias."* (Usa solo el núcleo de `SKILL.md`).
- **Diseño de una vista nueva:** *"Diseña una vista de gestión de biblioteca con barra lateral de colecciones, tabla principal y panel de propiedades adaptable."* (Carga `references/diseno-y-componentes.md` y `references/diseno-visual-y-estetica.md`).
- **Crítica estética y pulido local:** *"Haz una crítica estética de esta ventana principal y propón un pulido de espaciado, jerarquía y contraste sin cambiar los atajos ni la disposición de paneles."* (Carga `references/diseno-visual-y-estetica.md` y `references/revision-y-validacion.md`).
- **Auditoría técnica y rendimiento:** *"Audita la accesibilidad por teclado, el contraste en modo oscuro y la fluidez de desplazamiento de la lista de resultados."* (Carga `references/revision-y-validacion.md`).

### Ejemplos en los que no aplica

- Maquetar un sitio web promocional o un blog.
- Diseñar argumentos o salida en texto de una herramienta CLI.
- Refactorizar lógica de negocio o consultas de base de datos sin cambios en la interfaz gráfica.

## Desarrollo asistido por inteligencia artificial

Este proyecto se ha desarrollado con asistencia de inteligencia artificial, utilizando principalmente **OpenAI Codex y Google Antigravity** para la investigación, el diseño, la redacción, la implementación y la revisión de la skill.

El desarrollo se ha realizado mediante un proceso iterativo de definición de requisitos, contraste de fuentes, revisión cruzada entre agentes y validación de resultados, bajo dirección y supervisión humana.

Las decisiones de diseño, la selección de las recomendaciones incorporadas y la publicación del proyecto se han realizado bajo responsabilidad de su mantenedor.

El uso de inteligencia artificial se reconoce expresamente por transparencia y no implica afiliación ni respaldo por parte de los proveedores de los modelos utilizados.

## Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Consulta el archivo [LICENSE](LICENSE) para ver el texto completo.

Copyright (c) 2026 elhombreimposible.

La licencia MIT cubre únicamente el contenido original de `desktop-ui-design`. Los proyectos externos consultados como referencia conservan sus propias licencias y derechos de autor.

## Créditos, referencias y agradecimientos

Los textos de esta skill se han redactado en español a partir de principios generales de diseño de interfaces, accesibilidad e ingeniería de escritorio, y del estudio comparativo de los siguientes proyectos de consulta pública (en la revisión previa no se identificaron fragmentos de código, estilos, tablas ni traducciones literales copiadas de terceros):

- **Anthropic** — [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) (`Apache-2.0` en `skills/frontend-design/LICENSE.txt`; otras skills del mismo repositorio tienen términos distintos)
- **NextLevelBuilder** — [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (`MIT`)
- **Hueyexe** — [ui-visual-composition](https://github.com/hueyexe/frontend-agent-skills/tree/main/ui-visual-composition) (`MIT`)
- **Paul Bakaus** — [impeccable](https://github.com/pbakaus/impeccable) (`Apache-2.0`, con `NOTICE.md`)
- **The Qt Company** — [agent-skills (`qt-ui-design`)](https://github.com/TheQtCompanyRnD/agent-skills) (`LicenseRef-Qt-Commercial OR BSD-3-Clause`)
- **Microsoft** — [win-dev-skills](https://github.com/microsoft/win-dev-skills) (`MIT`, con `THIRD_PARTY_NOTICES.md`) y [winappCli](https://github.com/microsoft/winappCli) (`MIT`, consultadas `winui-design` y `winapp-ui-automation` para selección de controles e inspección de interfaces)
- **Yetone** — [native-feel-skill](https://github.com/yetone/native-feel-skill) (`MIT`)
- **Amine Chraibi** — [pyqt6-ui-designer](https://github.com/aminechraibi/pyqt6-ui-designer) *(sin licencia explícita; consultado únicamente como referencia comparativa de conceptos generales, excluyendo texto, traducciones, código, QSS y tablas)*

Para el detalle completo de licencias verificadas, enlaces a cada recurso, aportaciones conceptuales y política de incorporación de material externo, consulta [references/procedencia-y-licencias.md](references/procedencia-y-licencias.md).

**Aviso de no afiliación:** este proyecto es independiente. La mención de los repositorios, organizaciones o estándares anteriores es únicamente informativa y de atribución, y no implica respaldo, patrocinio ni colaboración oficial de ninguno de sus autores.
