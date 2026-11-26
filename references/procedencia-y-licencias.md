# Procedencia y licencias

Segunda versión (`v2`). Licencia propia de esta skill: **MIT** (`Copyright (c) 2026 elhombreimposible`, véase [LICENSE](../LICENSE)).

## Criterio de autoría y alcance de la licencia

- Fuentes de la primera versión contrastadas el 18 de noviembre de 2026; fuentes añadidas y revisadas para la segunda versión contrastadas el 26 de noviembre de 2026 sobre las ramas por defecto (`main` o `master`) de cada repositorio. No se fijaron hashes de commit específicos en las consultas iniciales.
- Los textos de esta skill se han redactado en español a partir de principios generales de diseño, prácticas de ingeniería de escritorio, estándares técnicos públicos y el estudio comparativo de las fuentes listadas. En la revisión previa a la publicación no se identificaron fragmentos de código, hojas de estilo, tablas ni traducciones literales copiadas de terceros, y los pasajes revisados por cercanía conceptual se redactaron con criterios propios de escritorio manteniendo su atribución.
- Mientras no se incluya material protegido de terceros en este repositorio, no se adjuntan copias de archivos `LICENSE`, `NOTICE` o `THIRD_PARTY_NOTICES` ajenos. La licencia MIT de `desktop-ui-design` cubre únicamente el material original de esta skill y no modifica ni sustituye las licencias de las fuentes consultadas.

## Fuentes de referencia

| Autor y proyecto | Repositorio y recursos consultados | Licencia verificada | Aportación conceptual observada |
| --- | --- | --- | --- |
| The Qt Company — `qt-ui-design` | [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) · [SKILL.md](https://github.com/TheQtCompanyRnD/agent-skills/blob/main/skills/qt-ui-design/SKILL.md) | `LicenseRef-Qt-Commercial OR BSD-3-Clause` ([LICENSE](https://github.com/TheQtCompanyRnD/agent-skills/blob/main/LICENSE)) | Encuadre proporcional al alcance (omisión de trámites en microajustes) y adaptación de la geometría al contexto. |
| Microsoft — `win-dev-skills` | [microsoft/win-dev-skills](https://github.com/microsoft/win-dev-skills) | `MIT` ([LICENSE](https://github.com/microsoft/win-dev-skills/blob/main/LICENSE) · [THIRD_PARTY_NOTICES.md](https://github.com/microsoft/win-dev-skills/blob/main/THIRD_PARTY_NOTICES.md)) | Organización modular de skills de escritorio y catálogo que remite el mantenimiento de WinUI y la inspección de interfaces a `winappCli`. |
| Microsoft — `winappCli` (`winui-design` y `winapp-ui-automation`) | [microsoft/winappCli](https://github.com/microsoft/winappCli) · [winui-design/SKILL.md](https://github.com/microsoft/winappCli/blob/main/plugins/winui/agent-plugin/skills/winui-design/SKILL.md) · [winapp-ui-automation/SKILL.md](https://github.com/microsoft/winappCli/blob/main/plugins/winapp/skills/winapp-ui-automation/SKILL.md) | `MIT` ([LICENSE](https://github.com/microsoft/winappCli/blob/main/LICENSE)) | Selección semántica de controles por intención, soporte de temas del sistema y validación dual en ejecución combinando inspección del árbol de accesibilidad/UI Automation y capturas reales. |
| Amine Chraibi — `pyqt6-ui-designer` | [aminechraibi/pyqt6-ui-designer](https://github.com/aminechraibi/pyqt6-ui-designer) | **Sin licencia explícita** (marcador en [README#license](https://github.com/aminechraibi/pyqt6-ui-designer#license); todos los derechos reservados por defecto) | Referencia comparativa únicamente para ideas generales (centralizar decisiones de estilo y revisar estados interactivos). Excluidos su texto, traducciones, código, QSS y tablas. |
| Yetone — `native-feel-skill` | [yetone/native-feel-skill](https://github.com/yetone/native-feel-skill) · [SKILL.md](https://github.com/yetone/native-feel-skill/blob/master/SKILL.md) | `MIT` ([LICENSE](https://github.com/yetone/native-feel-skill/blob/master/LICENSE)) | Atención a la primera respuesta interactiva, convenciones de escritorio y consumo en reposo. Referencia técnica complementaria: [informe de Raycast](https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast). |
| Paul Bakaus — `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [Documentación](https://impeccable.style/docs/impeccable/) | `Apache-2.0` ([LICENSE](https://github.com/pbakaus/impeccable/blob/main/LICENSE) · [NOTICE.md](https://github.com/pbakaus/impeccable/blob/main/NOTICE.md)) | Dirección estética explícita, roles semánticos de color, control de ruido estructural y separación operativa entre auditoría técnica, crítica estética y pulido acotado. |
| Anthropic — `frontend-design` | [anthropics/skills (`frontend-design`)](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | `Apache-2.0` en la subcarpeta de esta skill ([LICENSE.txt](https://github.com/anthropics/skills/blob/main/skills/frontend-design/LICENSE.txt)); otras skills del mismo repositorio usan términos distintos | Definición intencional de dirección estética antes de implementar, adecuación de la personalidad visual al dominio y autocrítica temprana frente a patrones genéricos. |
| NextLevelBuilder — `ui-ux-pro-max-skill` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `MIT` ([LICENSE](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/LICENSE)) | Priorización de accesibilidad y legibilidad, paletas estructuradas por rol y coherencia tipográfica previa al código (sin incorporar catálogos extensos ni motores locales). |
| Hueyexe — `ui-visual-composition` | [hueyexe/frontend-agent-skills (`ui-visual-composition`)](https://github.com/hueyexe/frontend-agent-skills/tree/main/ui-visual-composition) | `MIT` ([LICENSE](https://github.com/hueyexe/frontend-agent-skills/blob/main/LICENSE)) | Composición visual como comunicación funcional, validación de jerarquía en escala de grises antes del color, uso de tokens reutilizables y atención a estados visuales. |

## Estándares y documentación de formato

Para mantener la guía, contrasta accesibilidad y movimiento con [WCAG2ICT](https://www.w3.org/TR/wcag2ict/) y [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion). Para el formato y descubrimiento de skills, consulta [Agent Skills](https://agentskills.io/specification), [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills) y [Antigravity](https://antigravity.google/docs/skills).

## Declaración de no afiliación

`desktop-ui-design` es un proyecto independiente. La mención de los proyectos, autores, organizaciones o marcas anteriores responde exclusivamente a fines de reconocimiento y trazabilidad, y no implica respaldo, patrocinio, aval ni colaboración oficial por parte de ninguno de ellos.

## Política para futuras incorporaciones de material externo

Si en el futuro se incorpora texto, código, tablas o traducciones de terceros (o si en una revisión se identifica material que requiera aviso adicional):

1. Verifica la licencia exacta del archivo o subdirectorio concreto y excluye cualquier obra sin licencia explícita o incompatible con la redistribución prevista.
2. Registra en este documento el recurso exacto, el commit o versión, el alcance de la adaptación y su licencia.
3. Conserva todos los avisos de copyright y textos exigidos por los términos aplicables:
   - **MIT y BSD-3-Clause:** incluir el aviso de copyright y el texto de condiciones y descargo correspondiente (respetando la cláusula de no respaldo de BSD-3-Clause).
   - **Apache-2.0:** incluir copia de la licencia, conservar los avisos de `NOTICE` aplicables y declarar las modificaciones realizadas en los archivos afectados.
