---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

agent mode で filtering 機能を構築しました。pull request を開く前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに **Playwright MCP server** を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、branch を公開して PR を作成します。

この演習では、Model Context Protocol（MCP）と MCP server が Copilot に tool を追加する仕組みを学び、Playwright MCP server を workspace に追加します。Copilot にブラウザーで filtering をテストしてもらい、branch を公開して PR を作成します。

## Model Context Protocol (MCP) とは

agent mode は editor の外にある tool と連携すると、さらに強力になります。Model Context Protocol (MCP) は、Copilot agent が外部の tool や service と通信するための標準です。

![MCP server と VS Code 拡張機能が提供する tool を含め、agent mode がコンテキスト、LLM、tool と連携する仕組みの図](../../../_images/ex1-mcp-diagram.png)

[MCP](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent は外部の tool や service とリアルタイムに通信できます。resource を利用して最新情報を取得したり、tool を使ってユーザーに代わり操作したりできます。MCP server は agent と外部 tool の間の通信を管理する bridge で、既存 API や NPM package のような local tool に接続します。それぞれの server は異なる tool と resource のセットを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: repository、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright による browser automation を提供し、Web page の移動、form 入力、button の操作などができます。

ほかにも多くの MCP server があります。GitHub は、発見や貢献を促すため [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> MCP server は project のほかの dependency と同様に扱ってください。利用前に source code を慎重に確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる server のみを使い、機密 resource や操作へのアクセスを許可する際は注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Code workspace で利用する MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次の `github` server が設定済みであることを確認します。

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

この設定は project template に含まれています。そのため、前の演習で Copilot が issue backlog を読めました。これは remote GitHub MCP server を使い、VS Code が HTTP 経由で接続します。Copilot が最初に tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

Copilot が browser を操作して機能をテストできるよう、2 つ目の server を追加します。

1. `.vscode/mcp.json` の `github` と並べて `playwright` entry を追加します。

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

2. file を保存します。

remote の `github` server と異なり、`playwright` は local server です。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せず browser を実行します。デスクトップ環境がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys は end-to-end test に Playwright を使うため、必要な browser は通常すでにインストール済みです。Copilot が browser がないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## server を起動して信頼する

VS Code は MCP server を必要になったときに起動します。Copilot が初めて server の tool を使うと、VS Code は server を起動して信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上にある **Start** 操作を選択し、server を起動して設定を確認します。
2. 信頼確認が表示されたら、設定を確認し、server を信頼して起動できるようにします。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が tool を初めて使うときに VS Code が起動し、信頼確認を表示します。

## filtering 機能をテストする

Playwright MCP server は Copilot が操作できる browser を提供します。agent は page を開き、移動し、filter を適用し、結果を読み取って報告できます。server は screenshot ではなく page の [accessibility tree][playwright-mcp-server] を使います。button、link、list item など、支援技術と同じ構造化された label 付き要素を参照するため、機能確認は簡単な accessibility check にもなります。

server を接続し、app が起動している状態で、次の prompt を Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は browser を起動して各手順を実行し、結果を報告します。issue の受け入れ条件と照らし合わせて読み、問題があれば PR 作成前に追加質問をしたり、コードの修正を依頼したりします。

> [!NOTE]
> テストには app が `http://localhost:4321` で実行されている必要があります。dev server を停止した場合は prompt を送る前に再起動します。Playwright MCP server の初回利用時は browser の download が必要になることがあります。見つからない場合は `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## branch を公開して pull request を作成する

1. Codespace の **Source Control** panel を開き、Copilot が行った変更を確認します。
2. **+** icon を選択して変更を stage します。
3. **Sparkle** button で commit message を生成します。

   ![Copilot が変更した file を示す Source Control panel](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して `filtering-vscode` branch を repository に push します。

## pull request を作成する

1. Copilot Chat panel を開き、**New Chat** を選択します。
2. GitHub tool を使えるよう、agent picker で **Agent** を選択します。
3. 次の prompt で PR を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報取得や操作を行う際に **Continue** を求められたら選択します。GitHub tool の初回利用時は認証が求められることがあります。
5. Copilot が issue を探して適切なものに紐づけた PR を作成したら、link を開いてレビューします。まだ merge しないでください。

## まとめと次のステップ

MCP server が Copilot に tool を追加する仕組みを学び、workspace に Playwright MCP server を追加して browser から filtering をテストし、branch を公開して PR を作成しました。次は、アクセシビリティのような作業を効率化する[custom agent を作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
