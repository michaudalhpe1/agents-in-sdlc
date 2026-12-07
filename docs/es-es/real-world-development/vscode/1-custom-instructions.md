---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo de agente →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información adicional, asegúrate de que tenga acceso a ella. Los [archivos de instrucciones][instruction-files] proporcionan directrices para la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación.
- generarás la primera parte de los datos para el filtrado (un ayudante de editores) con las instrucciones actuales.
- añadirás un estándar general a `.github/copilot-instructions.md`.
- repetirás el prompt y observarás cómo el código generado sigue el nuevo estándar.
- confirmarás los cambios en `main` para que Copilot use las instrucciones actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no seguir todos los estándares: Copilot no es determinista. El objetivo es observar la tendencia tras actualizar las instrucciones, no obtener siempre un resultado idéntico.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene estándares de desarrollo: las pruebas unitarias son obligatorias para la capa de datos; la interfaz debe tener un aspecto moderno y un tema oscuro; el código debe incluir documentación TSDoc; y cada archivo debe empezar con un bloque de comentarios que describa su objetivo. Usarás archivos de instrucciones para proporcionar este contexto a Copilot.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan a Copilot contexto y preferencias sobre el estilo de programación, las bibliotecas y los comentarios. Puedes crear instrucciones para todo el repositorio o para tipos concretos de archivo y tareas.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, un archivo único que se envía a Copilot con **cada** solicitud del repositorio. Debe contener información general del proyecto.
- `.github/instructions/*.instructions.md`, archivos para tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas unitarias.

> [!NOTE]
> En un IDE, los archivos de instrucciones solo se usan para generar código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube usan las instrucciones del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también admite otros formatos de instrucciones, como AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar las instrucciones

- Limita `copilot-instructions.md` a información global: descripción, estructura y estándares generales del proyecto.
- Usa `*.instructions.md` para tipos de archivo o tareas concretos.
- Escribe en lenguaje natural, con directrices claras y ejemplos.

No existe una única forma correcta de crear instrucciones o usar IA; experimenta para encontrar lo que funciona en el proyecto.

> [!TIP]
> Los proyectos con GitHub Copilot deberían tener una colección sólida de instrucciones, como las de [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede ayudar a crear instrucciones; cada entorno ofrece la función de forma distinta. Para buscar plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones del proyecto

Revisa los archivos del repositorio en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Observa la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**, incluida la guía anidada **GitHub Actions Workflows**.
3. Explora `.github/instructions`; hay archivos para Astro, Drizzle, pruebas y más.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa que `applyTo` define un patrón glob relativo a la raíz del repositorio. Coincide con archivos TypeScript como `**/*.test.ts`.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y observa los enlaces a otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo de instrucciones.

> [!NOTE]
> **Code formatting requirements** documenta los estándares del proyecto, pero aún no exige documentación dentro del código. Añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crea una rama para los cambios

1. Vuelve al codespace del ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían entre ejercicios; se indicarán cuando corresponda.

Primero enviarás un prompt con las instrucciones actuales. Después actualizarás las instrucciones y enviarás el mismo prompt para comparar los resultados.

1. Cierra las pestañas abiertas de ejercicios anteriores para que Copilot solo use el contexto necesario.
2. Abre `src/lib/publishers.ts` para indicar dónde debe estar el ayudante.
3. Selecciona **Agent** en el selector de agentes de Chat para permitir que Copilot aplique cambios.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica cambios, a menudo en el ayudante y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editores. Esto se debe a las convenciones de la capa de datos en `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Observa que el código propuesto **no incluye** comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, puede que añada comentarios aunque no se lo pidas. No pasa nada; el objetivo es observar la mejora de coherencia tras actualizar las instrucciones.

## Añade un estándar para todo el repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Las instrucciones globales pertenecen a `.github/copilot-instructions.md`; las reglas específicas de lenguajes, archivos o tareas pueden ir en archivos `*.instructions.md`.

## Repite el prompt y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el contexto.
2. Selecciona `src/lib/publishers.ts` para centrar a Copilot en el archivo.
3. Envía el mismo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo ahora empieza con un bloque de comentarios similar a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editores para la plataforma de financiación colectiva Tailspin Toys.
    * Proporciona funciones para recuperar información de editores de la base de datos.
    */
   ```

5. Observa que la función incluye un comentario TSDoc parecido a:

   ```typescript
   /**
    * Devuelve una lista de todos los editores con su identificador y nombre.
    *
    * @param db - Cliente de base de datos de Drizzle.
    * @returns Promesa que se resuelve en una matriz de objetos de editor.
    */
   ```

Has guiado a Copilot para que aplique un estándar nuevo al código real que utilizarás en el ejercicio siguiente.

## Confirma los cambios de instrucciones y envía la rama

1. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Comprueba los cambios:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otros cambios relacionados (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina un pull request

Con la rama enviada, crea un pull request asociado a la incidencia del backlog sobre los estándares de documentación. Puedes pedir a Copilot que localice la incidencia, cree el PR y lo combine.

> [!NOTE]
> Es el primer ejercicio en que Copilot actuará en GitHub. La plantilla ya conecta las herramientas de GitHub al espacio de trabajo; quizá VS Code te pida iniciar sesión la primera vez. En un ejercicio posterior aprenderás cómo funciona esta conexión mediante Model Context Protocol.

1. Abre Copilot Chat en tu codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista y confirma que está seleccionado **Agent**.
3. Pide a Copilot que busque la incidencia y cree un PR desde la rama actual:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará el PR.
5. Cuando pida permiso para usar herramientas de GitHub en tu nombre, revisa el comando y selecciona **Allow** según corresponda.
6. Cuando se cree el PR, pídele que lo combine y vuelva a `main`:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Revisa las operaciones solicitadas y selecciona **Allow** cuando corresponda.

¡Ya has creado y combinado un pull request con GitHub Copilot!

## Resumen y próximos pasos

Has explorado cómo Copilot usa las instrucciones del proyecto y has utilizado Copilot Chat en VS Code para:

- enviar un prompt de generación de código y observar el resultado con las instrucciones existentes.
- añadir un estándar general a `.github/copilot-instructions.md`.
- repetir el prompt y observar cómo el código propuesto sigue el estándar nuevo.
- confirmar los cambios de instrucciones y el ayudante en `main` para que el próximo ejercicio pueda continuar.

A continuación, aplicarás las instrucciones en [modo de agente][next-lesson] mientras Copilot añade una funcionalidad.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
