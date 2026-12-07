---
title: "Ejercicio 2 - Añade funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso un cambio sencillo suele afectar a varios archivos y requerir tareas como ejecutar pruebas. Como desarrollador, normalmente tienes que localizar los archivos, hacer los cambios, ejecutar las pruebas, depurar, averiguar qué archivo falta y volver a modificar el código. El modo de agente de Copilot puede coordinar estos pasos.

El modo de agente trabaja con autonomía en el IDE: explora el proyecto, realiza cambios, ejecuta tareas como las pruebas y corrige los errores que encuentra. Veamos cómo usarlo para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE con ciclos rápidos de comentarios; el agente en la nube trabaja de forma asíncrona con incidencias y pull requests.

En este ejercicio aprenderás a:

- explorar el proyecto e identificar archivos pertinentes con el modo de agente.
- implementar funcionalidades en la interfaz y la capa de datos.
- revisar los cambios y las pruebas antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres que se puedan filtrar por categoría y editor. En el ejercicio anterior añadiste un ayudante de editores; ahora completarás la capa de datos, la interfaz y las pruebas con el modo de agente.

## Ejecuta el sitio de Tailspin Toys

Antes de hacer cambios, explora el sitio. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. El sitio es una única aplicación Astro que genera páginas HTML estáticas al compilar. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz del lado cliente. Los ayudantes de acceso a datos están en `src/lib/` y la interactividad se implementa con pequeños elementos `<script>` de Astro y las API estándar del DOM.

### Inicia el sitio

La tarea `npm run dev` inicia el único servidor de desarrollo de Astro. Para ejecutarlo en GitHub Codespaces:

1. Vuelve al codespace; deberías estar en `main` después del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, aparecerá una dirección parecida a esta:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si se abre un cuadro de diálogo para abrir `http://localhost:4321` en un navegador, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor Astro en el terminal.

> [!NOTE]
> En Codespaces, al seleccionar el enlace localhost se redirige a una dirección como `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del codespace.

### Explora el sitio

Las funciones principales incluyen:

- **Página de inicio**: muestra juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra más información, como título, descripción, editor y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían entre ejercicios; se indicarán cuando corresponda.

El sitio funciona, pero queremos añadir capacidades. El proyecto de plantilla ya ha creado un backlog de incidencias. Pide a Copilot que lo muestre:

1. Selecciona **Agent** en el selector de agentes de Chat. El agente planifica y aplica cambios en varios archivos, ejecuta comandos de terminal y usa herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores no recomiendan un modelo sobre otro. Se usó Claude Sonnet 4.5 al crear este taller para obtener sugerencias relativamente coherentes, pero como los LLM son probabilísticos, tus resultados pueden ser distintos.

> [!NOTE]
> Debido al carácter probabilístico de los LLM, Copilot puede usar un comando MCP diferente y aun así completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que enumere las incidencias.
5. Revisa la lista generada.

Copilot también puede priorizar las incidencias según su utilidad para las personas usuarias.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que dará contexto a su trabajo. Usarás `.github/instructions/ui.instructions.md`, que describe cómo añadir funcionalidades al sitio.

1. En tu codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa sus directrices, incluida:
   - una descripción de la arquitectura.
   - principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - enlaces a instrucciones específicas para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden incluir enlaces a otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo de instrucciones, lo que permite reutilizar directrices y proporcionar ejemplos.

## Implementa el filtrado

Para completar el filtrado, la aplicación necesitará al menos tres cambios:

- añadir o ajustar la lógica restante en la capa de datos (`src/lib/`).
- añadir o actualizar las pruebas del comportamiento del filtro.
- actualizar la página de lista de juegos para incluir la interfaz de filtrado.

Las pruebas deben terminar correctamente antes de combinar el cambio. El modo de agente puede encargarse de estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Seleccionar las instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que sigue seleccionado **Claude Sonnet 4.5**.
5. Envía este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza la capa de datos, la interfaz y las pruebas, y después modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar unos minutos en explorar, editar y probar el proyecto. Durante el proceso pueden aparecer los controles **Keep** y **Undo** en el editor. No hace falta seleccionarlos mientras el agente sigue trabajando.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot solicita autorización para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas y pruebas fallidas durante el proceso. Copilot alterna entre generar código y ejecutar pruebas hasta completar la tarea y dejar de detectar errores.

   ![Sesión completa de Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado para detectar posibles problemas.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y próximos pasos

Has usado el modo de agente para añadir funciones al sitio Tailspin Toys y has aprendido a explorar el proyecto, coordinar cambios en varias áreas y revisar el código y las pruebas antes de combinarlo.

Ahora [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás un pull request.

### Ejercicio extra: implementa la paginación

Cuando crezca la lista de juegos, será necesario paginarla. Usa lo aprendido para pedir a Copilot que implemente la paginación. Sigue las instrucciones existentes, decide si el tamaño de página debe ser fijo o configurable y proporciona suficiente contexto. Es normal iterar con Copilot para ajustar el resultado.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: diferencias y usos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
