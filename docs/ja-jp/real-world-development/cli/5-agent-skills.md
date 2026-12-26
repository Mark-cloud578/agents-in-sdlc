---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、filtering の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、手動で動作を確認したり、instruction file を使って標準を守ったりしてきました。テストや lint、継続的インテグレーション（CI）のほかの作業はどうでしょうか。

このような作業には **agent skill** が適しています。skill は、こうした処理を適切に実行する方法を Copilot が理解できるようにします。

このレッスンでは、既存の `quality-checks` skill を確認し、結果の書式をカスタマイズしてから再読み込みし、実行します。

## シナリオ

Tailspin Toys では、unit test、lint、type check に `quality-checks` skill を使っています。チームは、結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用できるタスクの instruction、実行可能な script、補助 resource をまとめたもので、agent が必要なときに読み込みます。基本的には、skill 名のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown ファイルには skill の名前と説明を定義する frontmatter、機能の概要、呼び出すタイミングのガイダンスを記載します。必要に応じて、script やほかの resource を含むサブフォルダーも追加できます。

> [!NOTE]
> skill に追加ファイルやフォルダーは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存の command を使うため、`SKILL.md` のみで構成されています。

skill は、チームで共有して再利用するためにプロジェクトの `.github/skills` に置くことも、ユーザーの `~/.copilot/skills` に置くこともできます。

## skill を確認する

Tailspin Toys チームが unit test、lint、type check の実行に用意した `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces のエディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。description は Copilot が skill を呼び出すタイミングを判断するために使います。
3. instruction を読み、テストと lint の手順をどのように案内しているか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接 skill を呼び出すことも、自然言語で依頼することもできます。3 種類のチェックを実行してもらいましょう。

1. Interactive mode の filtering 会話に戻ります。
2. 次の prompt を送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力されるレポートを確認します。

## レポートをカスタマイズする

どの command が実行され、成功したか、tool がどのような結果を返したかを含むレポートに改善します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

Copilot CLI は、会話を再起動せずに編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと同じ prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最初のレポートと比較して、結果を確認します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。unit test、lint、type check の `quality-checks` skill を確認し、結果の形式を改善して、再読み込み後にもう一度実行しました。

この変更は filtering とともに feature PR に含まれます。次は[Playwright MCP server を使ってサイトを直接操作][next-lesson]します。

## skill の例

次のコミュニティの例は参考資料であり、追加の演習ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と組み込みの export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
