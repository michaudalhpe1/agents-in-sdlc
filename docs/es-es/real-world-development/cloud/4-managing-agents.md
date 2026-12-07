---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente en la nube que realice tres tareas distintas para mejorar la experiencia y añadir funcionalidades. Aunque trabaja de forma autónoma y asíncrona, es importante supervisar estas tareas.

Hay varias herramientas para gestionar tareas asignadas al agente, como la [página de agentes][agents-page] de GitHub.com. Desde este centro puedes ver las tareas con pull requests abiertos, explorar las operaciones realizadas y orientar las sesiones en curso.

En esta lección:

- explorarás la página de agentes para supervisar sus tareas.
- guiarás una sesión en curso para pedir una funcionalidad adicional.

## Escenario

Tras asignar al agente el modo de alto contraste, el equipo decidió que sería buen momento para añadir también un modo claro. Como ya se están actualizando los estilos y añadiendo controles de selección, quieres guiar al agente para que incluya ambos modos.

## Revisa las tareas del agente en la nube

Consulta el estado de las tareas que tiene asignadas el agente.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa las tareas en el panel principal y el panel izquierdo. Deberías ver las tareas asignadas, como:
    - actualizar la documentación del código.
    - generar API para modificar juegos.
    - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en curso y revisa las operaciones de Copilot, que pueden incluir:
    - obtener el código del repositorio.
    - crear el entorno de trabajo.
    - configurar servidores MCP.
    - realizar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos concretos varían según el estado del trabajo y el enfoque del agente.

4. Observa el panel de pull request de la derecha, donde puedes supervisar el PR y los archivos modificados.

## Guía al agente en la nube

Ahora que has visto las tareas activas, pídele a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto depende del nombre que le haya dado Copilot y del estado del trabajo.

    ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que indique que ha terminado la configuración y ha empezado a trabajar. Verás mensajes que confirman que el agente ya está trabajando.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, escribe este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Diálogo para guiar una tarea activa del agente en la nube](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo reconoce y lo incorpora al flujo de trabajo.

## Deja que Copilot trabaje

Copilot incorporará la nueva solicitud al flujo cuando termine el paso en curso. El proceso puede tardar varios minutos; puedes aprovechar el tiempo para repasar lo aprendido.

## Resumen y próximos pasos

En esta lección has explorado la página de agentes de Copilot, un centro para supervisar y guiar tareas del agente en la nube. Puedes seguir tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso.

Has aprendido a:

- supervisar tareas desde mission control y la página de agentes.
- redirigir una sesión activa para pedir funcionalidad adicional.

Mientras Copilot termina la funcionalidad de accesibilidad, puedes [iterar sobre los pull requests que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
