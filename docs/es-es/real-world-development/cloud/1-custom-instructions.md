---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es esencial al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita conocer información de fondo, asegúrate de que tenga acceso a ese contexto. Los [archivos de instrucciones][instruction-files] proporcionan esa guía para que Copilot entienda no solo *qué* debe hacer, sino también *cómo*.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio e instrucciones específicas de rutas.
- añadirás un estándar general al archivo `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y CLI, aquí no compararás prompts antes y después. El agente en la nube trabaja de forma asíncrona con incidencias de GitHub, por lo que resulta más difícil mostrar el efecto en tiempo real. Verás la influencia de las instrucciones más adelante, al revisar los pull requests que cree.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene directrices de desarrollo: las pruebas unitarias son obligatorias para la capa de datos; la interfaz debe tener un aspecto moderno y un tema oscuro; el código debe incluir documentación TSDoc; y cada archivo debe empezar con un bloque de comentarios que describa su propósito. Los archivos de instrucciones ayudan a Copilot a realizar las tareas de acuerdo con estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan a Copilot contexto y preferencias sobre el estilo de programación y los requisitos. Puedes especificar convenciones, bibliotecas y comentarios, y crear instrucciones para todo el repositorio o para tipos concretos de archivo y tareas.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, un archivo único que se envía a Copilot con **cada** solicitud del repositorio. Debe contener información global del proyecto, como la pila tecnológica, una descripción del trabajo, buenas prácticas y directrices generales.
- `.github/instructions/*.instructions.md`, archivos para tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas unitarias.

> [!NOTE]
> En un IDE, los archivos de instrucciones solo se usan para generar código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube usan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también admite otros formatos de instrucciones, como AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar los archivos de instrucciones

- Limita `copilot-instructions.md` a información global del proyecto, como su objetivo, estructura y estándares generales.
- Usa `*.instructions.md` para tipos de archivo o tareas concretos.
- Escribe en lenguaje natural, con directrices claras y ejemplos de código correctos e incorrectos.

No existe una única forma adecuada de crear archivos de instrucciones, del mismo modo que no hay una única forma de usar IA. Experimenta para descubrir qué funciona en tu proyecto.

> [!TIP]
> Todo proyecto que use GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Explora las instrucciones del proyecto, incluidas las de [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede ayudarte a generar instrucciones; cada entorno ofrece esta opción de forma distinta. Para buscar plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones del proyecto

Revisa los archivos de instrucciones del repositorio en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Observa la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, revisa también las instrucciones anidadas de **GitHub Actions Workflows**.
3. Explora `.github/instructions`, donde hay instrucciones para Astro, Drizzle, pruebas y más.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa que `applyTo` define un patrón glob relativo a la raíz del repositorio. En este caso coincide con archivos de prueba TypeScript como `**/*.test.ts`.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` describe las normas de programación, pero aún no exige documentación dentro del código. Añadirás reglas para comentarios TSDoc y encabezados de comentarios de archivo.

## Añade un estándar para todo el repositorio

1. Desde el terminal del codespace, crea una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md` y busca **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas bajo los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Las instrucciones globales pertenecen a `.github/copilot-instructions.md`; las reglas específicas de lenguajes, archivos o tareas pueden ir en archivos `*.instructions.md`.

## Confirma, envía y combina la actualización de instrucciones

El agente en la nube lee las instrucciones de la rama de destino de la incidencia. En el siguiente ejercicio, partirá de `main`, así que debes combinar los cambios en esa rama para que los pueda usar.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. En github.com, abre un pull request de `custom-instructions-cloud` a `main` y combínalo. El agente en la nube leerá estas instrucciones en el próximo ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main`, puedes omitir la rama y confirmar los cambios directamente. La rama permite practicar un flujo de trabajo habitual.

## Resumen y próximos pasos

Has explorado cómo usa Copilot las instrucciones del proyecto y has añadido un estándar general a `.github/copilot-instructions.md`. Verás su efecto en los pull requests que cree el agente durante el resto del taller.

A continuación, [asignarás tu primera incidencia al agente en la nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
