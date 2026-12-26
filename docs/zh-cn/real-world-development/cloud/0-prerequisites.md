---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要先做好准备。你将创建 Tailspin Toys 仓库的个人副本，并启动一个 [Codespace][codespaces]，用于编辑说明文件和审查云智能体生成的结果。

## 设置练习仓库

要创建用于编写代码的仓库副本，请基于[模板][template-repository]创建一个实例。新实例会包含练习所需的全部文件，后续练习都会在此仓库中完成。

1. 在新的浏览器窗口中，访问 [Tailspin Toys 模板][tailspin-template]。
2. 在练习仓库页面上选择 **Use this template**，创建仓库副本，然后选择 **Create a new repository**。

   ![“Use this template”按钮](../../../_images/ex0-use-template.png)

3. 如果参加的是由 GitHub 或 Microsoft 主办的活动，请按照导师提供的说明操作。否则，可以在你有权使用 GitHub Copilot 的组织中创建新仓库。

   ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下新仓库的路径（**organization-or-user-name/repository-name**），后续练习会用到。

## 创建 Codespace

接下来，使用 Codespace 完成本练习中的任务。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，支持多种编程语言、扩展和工具。

1. 转到刚创建的仓库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

   ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

Codespace 可能需要几分钟才能创建完成，不过这仍比手动安装所有服务快得多。等待期间，可以先探索 GitHub Copilot 的其他功能，稍后会继续介绍。

> [!CAUTION]
> 后续练习还会回到此 Codespace。现在先不要关闭它，请让它保持在浏览器选项卡中。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都已安装顺利完成练习所需的先决条件。如果想在本地运行，请在 VS Code 中打开克隆的仓库，并在出现提示时选择 **Reopen in Container**。VS Code 将构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜！你已经创建了练习仓库的副本，并开始创建 Codespace。后续练习会在其中配合 Copilot 云智能体完成。

## 下一步

接下来添加云智能体需要遵循的自定义说明。继续学习[练习 1：自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
