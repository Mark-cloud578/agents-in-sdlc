---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーから filtering 機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスとの連携、Copilot で使える追加の自動化など、開発にはさまざまな作業があります。MCP server を使うと、Copilot CLI に組み込まれた機能だけでなく、追加の tool やサービスも利用できます。

このレッスンでは、Model Context Protocol（MCP）と Copilot CLI での使い方を学び、未設定の場合は Playwright MCP server を追加して、agent にブラウザーで filtering 機能を試してもらいます。

## シナリオ

unit test と end-to-end test は重要ですが、UI の変更を検証するには、実際に UI を操作する必要があります。ユーザーと同じように作業中の Web サイトを使えるように Copilot を設定し、変更が期待どおりに動くか確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部の tool やサービスと通信するための仕組みです。MCP を使うと、AI agent はリアルタイムで外部サービスとやり取りし、最新情報にアクセスしたり、ユーザーに代わって操作を実行したりできます。

tool と resource へのアクセスは MCP server を通じて行います。server は AI agent と外部サービスの間をつなぎ、それぞれ異なる tool と resource のセットを提供します。

- **[GitHub MCP Server][github-mcp]**: GitHub repository、issue、pull request を管理する API にアクセスします。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を提供します。

ほかにも多くの MCP server が公開されています。GitHub は、エコシステム内の発見や貢献を促すために [MCP registry][mcp-registry] をホストしています。

> [!CAUTION]
> MCP server は、プロジェクト内のほかの依存関係と同様に扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、Copilot がユーザーと同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップ手順をスキップして次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次の command を入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` と入力して <kbd>Tab</kbd> を押します。
4. server type が **STDIO** であることを確認し、<kbd>Enter</kbd>、次に <kbd>Tab</kbd> を押します。
5. **Command** に次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP dialog を閉じます。

## Playwright で機能を試すよう Copilot に依頼する

これまでは機能が期待どおりに動作することを手動で確認しました。今度は Copilot CLI で利用できる Playwright MCP server を使います。

1. 次の prompt を使い、Playwright MCP server で動作を確認するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、自動的に MCP server の利用を判断するため、明示的に指定しなくてもかまいません。使う server が分かっているときは、指定すると結果の一貫性を高め、token の消費も抑えられます。

2. Copilot がブラウザーで機能を確認する手順を表示する様子を見ます。
3. 報告を読み、すべて期待どおりに動作していることを確認します。

Copilot はアプリを起動し、Playwright で Web サイトを操作し、作業後に server を停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を確認しました。MCP と Copilot CLI での使い方を学び、未設定の場合は Playwright MCP server を追加し、agent にブラウザーで機能を試してもらいました。

次は、skill とブラウザー tool を専門的な役割にまとめる [QA custom agent を作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
