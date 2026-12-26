---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

これまでに `quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上の filtering を確認しました。次は、明確な QA プロセスを持つ custom agent にこれらを組み合わせます。

このレッスンでは、custom agent が instruction、skill、MCP tool と連携する方法を確認し、再利用可能な品質保証プロファイルを作成してレビューし、filtering issue の要件に対する結果を確認します。

## シナリオ

Tailspin Toys では、プルリクエスト（PR）を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー上の動作を一貫して確認したいと考えています。custom agent を使うと、QA プロセスを調整し、再利用できるレポートを作成できます。

## custom agent とは

custom agent は、目的、instruction、使用できる tool を Markdown の profile で定義した、Copilot の特化版です。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI から選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリ instruction はチームの標準を示し、`quality-checks` skill は繰り返し実行するチェックをまとめ、Playwright MCP はブラウザー操作 tool を提供します。QA profile は、それらを使って要件を評価し、結果を報告するよう Copilot に指示します。これらに置き換わるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能 PR を開く前に、再利用できる QA profile を Copilot に作成してもらいます。profile には、実施するチェックと agent が守る境界の両方を定義します。

1. Codespace に戻り、filtering の会話が Interactive mode であることを確認します。
2. 既定の agent に、次のように依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## profile を確認する

agent を使う前に、意図した QA の手順と制約が profile に記載されていることを確認します。これにより、検証だけを依頼したのに agent が機能を変更する事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、含めると agent の表示名が明確になります。
3. 要件から検証を始めること、リポジトリ instruction に従うこと、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. 根拠を添えて結果を報告し、実装コードを変更する前に確認を求め、変更を commit したり PR を作成したりしないことを確認します。
5. 責務や制約が不足していたら、続行する前に既定の agent に profile の修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトの agent を読み込みます。profile を作成した後、同じ filtering の会話を再開し、QA を選ぶと、既存の issue と計画の決定事項を利用できます。

1. 次の prompt で agent を選択します。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後は、利用可能な agent の一覧に表示されない場合があります。それでも、上記のコマンドで有効にできます。

2. 次の prompt で機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent の作業が終わったら、レポートを確認します。

## まとめと次のステップ

ワークフローに再利用できる専門的な役割を追加し、その結果を確認しました。custom agent が instruction、skill、MCP tool と連携する方法を確認し、QA profile を作成して、filtering issue に対する結果をレビューしました。

実装、skill の更新、QA profile、テスト、検証レポートが揃いました。次は、それらをまとめて feature PR を作成し、Agent Merge を使います。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
