---
name: desktop-ui-design
description: Diseña, mejora, revisa y valida interfaces gráficas de aplicaciones de escritorio en cualquier toolkit, incluido renderizado web en una app de escritorio. Úsala para trabajo visual, interacción, accesibilidad o rendimiento de la interfaz. Excluye sitios web, CLI y tareas de lógica sin cambios de interfaz.
---

# Diseño de interfaces de escritorio

Sitúa el cambio en la tarea principal, las plataformas, las entradas relevantes y las convenciones visuales del proyecto. **Vía rápida:** en un ajuste puntual basta inspeccionar el contexto inmediato, resolver con este núcleo y comprobar el área afectada. En una vista nueva o un rediseño, concreta en una frase qué debe poder hacer el usuario y qué carácter visual corresponde al producto, reflejándolo en composición, tipografía, color e interacción.

## Requisitos obligatorios

- **Accesibilidad e interacción segura:** conserva semántica accesible, operación completa por teclado y puntero, estados comprensibles sin depender solo del color y bloqueo efectivo de acciones indisponibles en todas sus vías de entrada.
- **Integridad funcional y causas comunes:** conserva recorridos, atajos y comportamientos útiles; no alteres interacción ni lógica funcional por motivos meramente estéticos sin justificación. Ante defectos repetidos o cambios compartidos, busca causas comunes y revisa los consumidores afectados antes de aplicar parches aislados.
- **Aislamiento de pruebas gráficas:** ejecuta las pruebas gráficas automatizadas en un entorno aislado; nunca abras ventanas, fuerces el foco, inyectes eventos ni recurras silenciosamente al escritorio real del usuario sin autorización expresa. Aísla configuraciones persistentes y restaura cualquier estado global modificado (o aísla por proceso). Si no existe un entorno seguro, declara la comprobación pendiente o usa una alternativa válida sin darla por superada.
- **Evidencia verificable:** mantén receptivo el hilo de interfaz, mide antes de afirmar mejoras de rendimiento y distingue siempre qué observaste en ejecución, qué limitaciones tenía el entorno y qué queda pendiente.

## Recomendaciones de diseño

- Diseña para ventanas reales (principales, auxiliares y diálogos) y escalado DPI. Elige controles por su función: los estándar facilitan la integración; los estilizados o propios se justifican cuando mejoran la tarea o expresan identidad.
- Trabaja con el toolkit y los recursos existentes, equilibrando calidad estética, nitidez, integración con el escritorio y mantenimiento.

## Referencias bajo demanda

Carga solo la referencia que el encargo necesite:

- [Diseño visual y estética](references/diseno-visual-y-estetica.md): dirección estética, tipografía, color, composición, densidad, iconografía, nitidez, coherencia entre superficies y exploración en encargos abiertos.
- [Diseño y componentes](references/diseno-y-componentes.md): ventanas y diálogos adaptables, DPI, controles, estados, acciones indisponibles, separación de responsabilidades, actualización selectiva y rendimiento.
- [Revisión y validación](references/revision-y-validacion.md): auditoría técnica, crítica estética, pulido local, validación proporcional, accesibilidad, pruebas aisladas, automatización y rendimiento.
- [Procedencia y licencias](references/procedencia-y-licencias.md): fuentes, licencia MIT, mantenimiento y material externo.

Esta skill funciona de forma autónoma. Si el proyecto utiliza además un flujo general de trabajo, comparte con él el encuadre, las pruebas y el registro de resultados; esta skill aporta las decisiones y evidencias específicas de interfaz.
