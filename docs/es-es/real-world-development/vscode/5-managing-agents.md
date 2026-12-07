---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Cuando usas el modo de agente, GitHub Copilot trabaja con autonomía: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu máquina y en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada edición. Puedes revisar cada diff, aceptar o rechazar los cambios y guiar la conversación con prompts de seguimiento.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás los cambios propuestos.
- pedirás al agente que añada un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño pide también un modo claro para las personas a quienes les resulte demasiado oscuro el tema predeterminado. En vez de iniciar otra conversación, ampliarás la tarea desde la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra los pasos del agente: archivos que explora, comandos que ejecuta y cambios que propone. Cada edición aparece en el chat con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del Ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cada llamada a herramienta, lectura, edición y comando de terminal.
3. Cuando proponga una edición:
    - selecciona **Keep** para aceptar el cambio.
    - selecciona **Undo** para revertirlo y permitir que el agente vuelva a intentarlo.
4. Abre **Files changed** en la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta pide permiso —por ejemplo, para ejecutar un comando de terminal—, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que consideres seguros.

5. Espera a que termine el modo de alto contraste. El agente mostrará un mensaje final con el resumen de los cambios.

## Guía al agente para añadir un modo claro

Ahora ampliarás la conversación para añadir un control de modo claro. Como continúas en la misma sesión, el agente conserva el contexto de los componentes, los estilos y el patrón de almacenamiento local que ya ha utilizado.

1. Envía este prompt de seguimiento en Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente revisará los cambios anteriores y propondrá los cambios necesarios para el modo claro.
3. Revisa cada edición y selecciona **Keep** o **Undo** según corresponda.
4. Si el agente toma un rumbo no deseado —por ejemplo, intenta rediseñar los controles—, detenlo con **Stop** junto al campo de chat y envía una aclaración.

> [!TIP]
> Guiar una sesión en curso es más rápido que empezar de nuevo. Usa prompts de seguimiento para solicitar ajustes (por ejemplo, simplificar el CSS con variables), corregir el rumbo o ampliar el alcance.

## Revisa los cambios

Antes de confirmar el trabajo, revisa todos los archivos modificados.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos; debería incluir componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y revisa los diffs. Confirma que se aplican los patrones de accesibilidad del agente: atributos ARIA, navegación por teclado, HTML semántico y almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y próximos pasos

Has usado el modo de agente de Copilot Chat para supervisar y guiar una sesión en curso: has revisado cada edición, aceptado o rechazado los cambios y enviado prompts para ampliar la tarea sin perder contexto.

En esta lección has aprendido a:

- supervisar el trabajo de un agente en tiempo real.
- aceptar y rechazar ediciones concretas.
- guiar una sesión con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como pull request y revisarás los cambios que ha creado el agente personalizado local durante el taller.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
