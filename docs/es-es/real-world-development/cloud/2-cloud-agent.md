---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que casi todas las organizaciones tengan deuda técnica: incidencias de seguridad pendientes, código heredado que necesita actualizarse o solicitudes de funcionalidad que siguen en el backlog por falta de tiempo. El agente en la nube de GitHub Copilot puede actualizar código y añadir funcionalidades de forma autónoma. Al terminar, crea un pull request (PR) en borrador para que lo revise una persona. Así puedes delegar tareas tediosas y centrarte en problemas de mayor alcance.

En este ejercicio explorarás cómo usar el agente en la nube para:

- personalizar el entorno de generación de código.
- asegurar que las operaciones se realicen de forma segura.
- comprender la importancia de delimitar claramente las incidencias.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere resolver algunas deudas técnicas. Los contratistas que crearon la primera versión del sitio dejaron la documentación en mal estado: prácticamente no existe. Como primer paso, se quieren añadir comentarios TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles. Aún no hace falta una implementación pulida: solo algo que permita hacer pruebas de aceptación de la experiencia. Aunque esta tarea bloquea al equipo, otras incidencias tienen mayor prioridad.

Ambas son tareas que suelen quedar relegadas y que puedes asignar al agente en la nube. El agente trabajará en segundo plano mientras te ocupas de otras tareas, y después podrás volver para revisar su trabajo.

## Presentación del agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes, por ejemplo, [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). El agente crea un PR en borrador para seguir el progreso, configura un entorno y empieza a trabajar. Puedes inspeccionar la sesión mientras se ejecuta o después de que termine. Cuando la solución esté lista para revisión, te mencionará en el pull request.

## La importancia de delimitar bien las instrucciones

GitHub Copilot no hace milagros: no puedes saltarte el análisis. Incluso las tareas aparentemente sencillas pueden tener complejidades ocultas. [Delimita bien las tareas del agente en la nube][cloud-agent-best-practices] y úsalo como compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo guían a Copilot. Antes de asignar trabajo al agente, revisa los archivos de instrucciones que ya existen en el repositorio para reconocer su influencia en los resultados:

- `.github/copilot-instructions.md`: revisa **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa que el frontmatter `applyTo` aplica las instrucciones a los archivos `**/*.test.ts`.

Cuando asignes al agente la incidencia `Code lacks documentation`, fíjate en los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios: proceden de estos archivos de instrucciones. Volveremos a comentarlo al revisar los PR.

## Configura el entorno de desarrollo del agente

Para crear código suele ser necesario configurar el entorno y ejecutar scripts de preparación. Lo mismo se aplica al agente, que trabaja de forma parecida a un ingeniero de software.

El agente usa [GitHub Actions][github-actions] como entorno. Puedes personalizarlo mediante el flujo de trabajo de configuración `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de empezar. El flujo de trabajo de este taller ya está configurado con Node.js, dependencias, navegadores para pruebas de extremo a extremo y la base de datos SQLite migrada y preparada para la aplicación Astro:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Asigna a estos pasos los permisos mínimos necesarios. Copilot tendrá su propio token para sus operaciones.
    permissions:
      # Para clonar el repositorio durante la configuración (por ejemplo, para instalar dependencias), necesitas el permiso `contents: read`. Si no lo clonas aquí, Copilot lo hará automáticamente al terminar estos pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de frontend y aplicación: Node.js (toda la aplicación usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos en la base de datos SQLite local para que las compilaciones y pruebas dispongan de datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier flujo de trabajo de GitHub, pero hay dos aspectos importantes:

- Incluye un único trabajo, `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en el pull request.
- El desencadenador `workflow_dispatch` permite ejecutar manualmente el flujo de trabajo desde la pestaña **Actions**. Así puedes comprobar que funciona sin esperar a que Copilot lo ejecute.

## Añade documentación

Aunque todo el mundo reconoce la importancia de la documentación, muchos proyectos tienen información obsoleta o carecen de ella. Esa deuda técnica reduce la productividad y dificulta mantener el código o incorporar desarrolladores. Copilot destaca en la creación de documentación, así que le asignaremos esta incidencia. Trabajará en segundo plano; en un ejercicio futuro volverás para revisar los resultados.

1. Abre tu repositorio en github.com en una pestaña nueva.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y, después, **Blank issue**.
4. Escribe `Code lacks documentation` en **Title**.
5. Escribe esta descripción:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecciona **Create** para crear la incidencia.
7. En el lado derecho, selecciona **Assign to Copilot**.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign**.
9. Abre la pestaña **Pull Requests** y el nuevo PR generado, con un título parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la ventana.
10. Al cabo de unos minutos, Copilot debería crear una lista de tareas.

> [!NOTE]
> La lista puede tardar varios minutos en aparecer. Copilot está creando el entorno (ejecutando el flujo de trabajo anterior), analizando el proyecto y determinando cómo abordar la tarea.

11. Revisa la lista de tareas que va a completar.
12. Desplázate por la cronología del PR hasta ver que Copilot ha empezado a trabajar.
13. Selecciona **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que debas actualizar la ventana para ver el indicador actualizado.

14. Recorre la sesión en directo para ver cómo Copilot explora el código y comprende el estado del proyecto, se detiene a planificar y genera código.

El proceso puede durar varios minutos. Una ventaja importante del agente en la nube es que trabaja de forma asíncrona, de modo que puedes ocuparte de otra tarea. Aprovecharemos esa característica para asignarle otra incidencia y, mientras tanto, escribir código para añadir funcionalidades a la aplicación.

## Añade una sección de juegos relacionados a la página de detalles

Una ventaja del agente en la nube es poder dividir el trabajo: puedes ocuparte de una tarea mientras él trabaja en otra. Vamos a asignarle la sección de juegos relacionados que solicita el equipo de diseño.

1. Vuelve al repositorio en github.com.
2. Selecciona **Issues**, después **New issue** y **Blank issue**.
3. En **Title**, escribe `Show related games on the game details page`.
4. En **Description**, escribe:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

5. Selecciona **Create**.
6. En el lado derecho, selecciona **Assign to Copilot**.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

7. Selecciona **Assign**.

Al poco tiempo verás 👀 en el primer comentario de la incidencia: Copilot ya está trabajando.

![Copilot usa el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot está trabajando en la segunda solicitud. No es necesario supervisarlo continuamente; revisa el resultado cuando haya terminado. Ahora veremos cómo crear y usar agentes personalizados.

## Resumen y próximos pasos

En esta lección has explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Puedes asignarle incidencias para que las resuelva de forma asíncrona y pedirle que gestione deuda técnica, cree funcionalidades o migre código entre frameworks.

Has aprendido a:

- personalizar el entorno de generación de código.
- asegurar que las operaciones se realicen de forma segura.
- delimitar claramente las incidencias.
- asignar incidencias a Copilot.

Mientras Copilot trabaja en segundo plano, puedes crear y usar agentes personalizados. [El agente en la nube también puede usar servidores MCP][cloud-agent-mcp] e instrucciones personalizadas, que ya hemos explorado en módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
