---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：GitHub Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应该了解某些背景信息，就要确保它能访问这些上下文。[说明文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解要做什么，也了解应该如何完成。

本练习将：

- 了解项目上下文、编码准则和文档标准如何通过仓库自定义说明及按路径限定范围的说明文件提供给 Copilot。
- 向 `.github/copilot-instructions.md` 添加一项新的全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 开发环境不同，本练习不会比较提示执行前后的结果。Copilot 云智能体会异步处理 GitHub 议题，因此难以实时并排展示说明的影响。后续审查云智能体创建的拉取请求时，可以看到说明文件发挥的作用。

## 说明文件

### 场景

Tailspin Toys 与优秀的开发团队一样，制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件开头都应添加一段注释，说明该文件的作用。

通过说明文件，可以确保 Copilot 获得正确的信息，并按照这些实践要求完成任务。

### 自定义说明

自定义说明可向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。这是一项强大的功能，可以引导 Copilot 提供更相关的建议和代码片段。可以指定偏好的编码约定、库，甚至希望包含的注释类型。既可以为整个仓库创建说明，也可以针对特定文件类型创建说明，为任务提供上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单一仓库级说明文件。它应包含适用于仓库大多数聊天或 CLI 请求的项目信息，例如技术栈、项目概况、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，用于指导特定语言（如 TypeScript 或 Astro），或特定任务（如创建 UI 组件或一组单元测试）。

> [!NOTE]
> 说明文件的其他格式及其支持情况因环境而异。依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。
>
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 的代码生成，不适用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，都会使用仓库级说明及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持采用其他标准的说明文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理说明文件的最佳实践

全面讨论如何创建说明文件超出了本工作坊范围。不过，示例项目展示了一种有代表性的做法：

- 让 `copilot-instructions.md` 聚焦于项目级指导，例如项目概况、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件，为特定文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体说明。
- 使用自然语言，保持指导清晰，并提供代码应该和不应该如何编写的示例。

创建说明文件没有唯一正确的方法，使用 AI 也是如此。通过不断尝试，可以找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一套完善的说明文件。浏览本项目中的文件时，会看到它们涵盖多种任务，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面的入口各不相同（例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）；当前开发环境的课程会在相关位置介绍。
>
> 想寻找模板或起点？可以看看 [awesome-copilot][awesome-copilot]，其中汇集了说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义说明文件

花些时间阅读此仓库附带的说明文件，包括核心文件 `copilot-instructions.md` 和一组面向不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub Web UI 中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览，留意其中针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用相对于仓库根目录的 glob 决定说明适用于哪些文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件都适用。
5. 留意其中为本项目创建单元测试制定的专门说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。查看它指向其他说明文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成更小、可复用的文件，并为 Copilot 指定生成代码时可参考的示例。（这些路径是相对于说明文件所在位置，而不是仓库根目录。）

> [!NOTE]
> `.github/copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求在代码中编写文档。接下来会添加 TSDoc 文档注释和文件注释头规则。

## 添加新的仓库标准

这是本练习中唯一需要编辑的内容：添加一项项目级规则，要求在代码中使用 TSDoc 文档注释和文件注释头。云智能体会在本开发环境的后续练习中处理分配给它的议题时读取此规则。

编辑前先创建分支。云智能体会读取议题目标分支中的说明，但仍应以干净的方式提交本次更改：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在补充仓库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，应该位于第 27 行附近。注意该部分记录了项目编码标准，但尚未要求在代码中添加文档，因此生成的 helper 没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 为文件添加注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 上一课介绍了两种说明文件：用于全局指导的仓库级 `.github/copilot-instructions.md`，以及针对特定语言、文件类型或任务的 `*.instructions.md` 文件。刚添加的文档注释规则属于项目级标准，应放在仓库级文件中。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明。下一课将把议题分配给 Copilot，届时它会从 `main` 创建分支。因此，必须先将说明更改合并到 `main`，云智能体才能读取。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求并完成合并。下一课中，云智能体处理分配给它的议题时会读取这些说明。

> [!TIP]
> 如果希望本工作坊直接在 `main` 上操作，可以跳过创建分支的步骤并直接提交到 `main`。此处保留分支步骤，是为了让工作坊更贴近真实项目流程。

## 总结和后续步骤

已经了解 Copilot 如何从项目中的说明文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了一项新的全仓库标准。后续练习审查云智能体生成的拉取请求时，可以看到这项标准发挥的作用。

下一课将[把第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [为 Copilot 编写更佳自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
