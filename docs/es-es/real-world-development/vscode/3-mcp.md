---
title: "Ejercicio 3 - Prueba tu funcionalidad con el servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear el filtrado con el modo de agente. Antes de abrir un pull request, debes confirmar que funciona en el navegador. En vez de probar la aplicación manualmente, conectarás el **servidor Playwright MCP** y dejarás que Copilot use un navegador real. Después publicarás la rama y abrirás el PR.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot.
- añadirás el servidor Playwright MCP al espacio de trabajo.
- pedirás a Copilot que lo use para probar el filtrado en un navegador.
- publicarás la rama y abrirás un pull request.

## ¿Qué es Model Context Protocol (MCP)?

El modo de agente es más potente cuando puede acceder a recursos externos al editor. Model Context Protocol (MCP) permite que Copilot se comunique con herramientas y servicios externos mediante un protocolo estándar.

![Diagrama del modo de agente y su interacción con el contexto, el LLM y las herramientas, incluidas las de servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que los agentes de IA se comuniquen con herramientas y servicios externos en tiempo real. Así pueden acceder a información actualizada mediante recursos y realizar acciones con herramientas.

Los recursos y herramientas están disponibles a través de un servidor MCP, que conecta al agente con servicios externos y herramientas como las API existentes o paquetes locales de NPM. Cada servidor ofrece un conjunto distinto de herramientas y recursos.

Algunos servidores MCP populares:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: proporciona API para gestionar repositorios de GitHub, crear repositorios, actualizarlos y administrar incidencias y pull requests.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: ofrece automatización del navegador, como abrir páginas, rellenar formularios y seleccionar botones.

Hay muchos servidores MCP disponibles. GitHub mantiene un [registro MCP](https://github.com/mcp) para facilitar su descubrimiento y las contribuciones.

> [!CAUTION]
> Por seguridad, trata los servidores MCP como cualquier otra dependencia. Antes de usar uno, revisa su código fuente, verifica quién lo publica y considera las implicaciones de seguridad. Usa solo servidores de confianza y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo de VS Code.

1. Abre `.vscode/mcp.json` en tu codespace.
2. Deberías encontrar un servidor `github` ya configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

La plantilla del proyecto incluye esta entrada y por eso Copilot pudo leer el backlog en el ejercicio anterior. Se conecta al [servidor GitHub MCP remoto][remote-github-mcp-server] mediante HTTP; no tienes que instalarlo localmente. La primera vez que Copilot use una herramienta, te autenticarás con GitHub.

## Añade el servidor Playwright MCP

El [servidor Playwright MCP][playwright-mcp-server] ofrece a Copilot un navegador controlable para probar la funcionalidad.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

A diferencia del servidor remoto `github`, `playwright` es local: VS Code lo inicia ejecutando `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin ventana visible, requisito para un codespace sin escritorio.

> [!NOTE]
> Tailspin Toys ya usa Playwright en las pruebas de extremo a extremo, por lo que normalmente el navegador ya está instalado. Si Copilot informa de que falta, pídele que ejecute `npx playwright install chromium` y vuelva a intentarlo.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP cuando se necesitan. La primera vez que Copilot usa sus herramientas, VS Code inicia el servidor y te pide confirmar que confías en él.

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright` para iniciarlo y confirmar que está configurado correctamente.
2. Si VS Code solicita confirmar que confías en el servidor, revisa la configuración y autorízalo.

Iniciarlo manualmente es opcional: si no lo haces, VS Code lo iniciará y pedirá autorización la primera vez que Copilot necesite sus herramientas.

## Prueba el filtrado

El [servidor Playwright MCP][playwright-mcp-server] permite que Copilot controle un navegador real. Puede abrir una página, aplicar filtros y leer los resultados, sin que tengas que salir de la conversación. El servidor usa el [árbol de accesibilidad][playwright-mcp-server] de la página en vez de capturas de pantalla; así, el agente razona sobre elementos estructurados y etiquetados, igual que las tecnologías de asistencia.

Con el servidor conectado y la aplicación en marcha, pide a Copilot que pruebe el filtrado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá un navegador mediante Playwright MCP, seguirá los pasos y comunicará sus resultados. Compara el informe con los criterios de aceptación de la incidencia. Si algo no funciona, pide más información o solicita que corrija el código antes de crear el pull request.

> [!NOTE]
> La aplicación debe estar en ejecución en `http://localhost:4321`. Si detuviste el servidor de desarrollo, reinícialo antes de enviar el prompt. La primera vez, Playwright MCP podría descargar un navegador; si falta, pide a Copilot que ejecute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea un pull request

Ahora que has confirmado que la funcionalidad funciona, publicarás la rama `filtering-vscode`.

1. Abre el panel **Source Control** en el codespace y revisa los cambios de Copilot.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de commit con el botón **Sparkle**.

   ![Panel Source Control con los cambios realizados](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama al repositorio.

## Crea el pull request

Puedes crear un pull request desde github.com, la CLI de GitHub u otros medios. En este ejercicio, pide a Copilot que lo cree y lo asocie a la incidencia correcta.

1. Abre el panel Copilot Chat y selecciona **New Chat**.
2. Confirma que está seleccionado **Agent** para que Copilot use las herramientas de GitHub.
3. Envía este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Cuando sea necesario, selecciona **Continue** para permitir que Copilot recopile información y realice operaciones. La primera vez, quizá tengas que autenticarte con GitHub.
5. Observa cómo Copilot busca la incidencia y crea el PR.
6. Selecciona el enlace para revisarlo, pero **no lo combines todavía**.

## Resumen y próximos pasos

En este ejercicio:

- has aprendido qué es MCP y cómo los servidores MCP amplían Copilot.
- has añadido el servidor Playwright MCP al espacio de trabajo.
- lo has usado para probar el filtrado en un navegador antes de publicarlo.
- has publicado la rama y abierto un pull request.

Has usado un servidor MCP para probar una funcionalidad. MCP es solo una forma de ampliar Copilot. A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas, como las revisiones de accesibilidad.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor GitHub MCP][github-mcp-server]
- [Registro GitHub MCP][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
