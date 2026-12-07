---
title: "练习 0：准备工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云代理练习前，需要完成一些准备工作。你将创建 Tailspin Toys 仓库的副本，并启动一个可用于编辑指令文件和审查云代理成果的 [Codespace][codespaces]。

## 设置实验仓库

若要创建存放练习代码的仓库副本，需要从[模板][template-repository]创建一个实例。新实例包含实验所需的全部文件，你将在练习过程中使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，创建自己的仓库副本。然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你参加的是由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在你有权使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下创建的仓库路径（**organization-or-user-name/repository-name**），稍后练习中会用到。

## 创建 Codespace

接下来，你将使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，支持多种编程语言、扩展和工具。

1. 打开刚创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮以创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 需要几分钟，不过仍比手动安装所有服务快得多！等待期间，你可以探索 GitHub Copilot 的其他功能，稍后我们会继续介绍。

> [!CAUTION]
> 之后的练习还会用到此 Codespace。现在先不要关闭它，请将其保留在浏览器的一个选项卡中。

> [!NOTE]
> 本研习营旨在 Codespace 或本地 [dev container][dev-containers] 中运行。两者都能确保环境预先安装顺利完成练习所需的组件。如果想在本地运行，请在 VS Code 中打开克隆的仓库，并在系统提示时选择 **Reopen in Container**。VS Code 将构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验仓库的副本！你也开始创建 Codespace，之后将使用它与 Copilot 云代理协作。

## 下一步

接下来，为云代理添加自定义指令。继续学习[练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
