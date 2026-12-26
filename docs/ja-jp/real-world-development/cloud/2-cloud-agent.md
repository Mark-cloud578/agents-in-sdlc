---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

多くの organization は技術的負債を抱えています。未解決の security issue、更新が必要な legacy code、backlog に残った feature request などが例です。GitHub Copilot cloud agent は、コード更新や機能追加などを自律的に行い、完了すると人間がレビューできる draft PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

この演習では、コード生成用の環境を確認し、安全な操作、範囲の明確な issue の重要性、issue を Copilot に割り当てる方法を学びます。

## シナリオ

Tailspin Toys には対応したい技術的負債があります。最初の site にはドキュメントがなく、まず app の export function に TSDoc doc comment を追加したいと考えています。

また、design team はゲームの発見性を高めるため、ゲーム詳細に同じカテゴリの他のタイトルを表示したいと考えています。洗練された実装はまだ必要ありませんが、UX の受け入れテストに使える状態にしたい機能です。これは blocker ですが、より優先度の高い issue もあります。どちらも後回しになりやすい作業なので、cloud agent に非同期で対応を依頼できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者のようにバックグラウンドで作業します。[GitHub issue を Copilot に割り当て][assign-issue]るなどの方法で依頼できます。割り当て後、Copilot は進捗を追跡する draft pull request を作成し、環境を準備して作業を開始します。実行中または完了後に session を確認でき、レビュー可能になると PR で通知されます。

## 範囲を明確にした instruction の重要性

GitHub Copilot に魔法はなく、考える作業がなくなるわけではありません。cloud agent に task を依頼するときは[範囲を明確に][cloud-agent-best-practices]します。AI pair programmer と同様に段階的に進め、学び、試し、必要に応じて調整してください。生成 AI を加えてもソフトウェア開発の基本は変わりません。

## repository の custom instruction

前の演習では custom instruction とその効果を学びました。すでに `.github/copilot-instructions.md` を見た場合は内容を思い出し、まだなら cloud agent に作業を割り当てる前に repository の instruction file を読み取り専用で確認します。

- `.github/copilot-instructions.md` の **Code standards**、特に TypeScript 規約と TSDoc doc comment の方針を確認します。
- `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` が `**/*.test.ts` に instruction を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てます。生成 PR で TSDoc、TypeScript 規約、comment header を確認してください。

## cloud agent 用の開発環境を準備する

Copilot は GitHub Actions 上で動作します。`.github/workflows/copilot-setup-steps.yml` に専用の setup workflow を作成すると、必要な開発 tool と dependency を使えるようにできます。この lab には Node.js、project dependency、end-to-end test 用 browser binary、Astro app 用の SQLite database を用意する setup があらかじめ設定されています。

```yaml
name: "Copilot Setup Steps"

# repository の "Actions" tab から setup step をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各 step* に必要な最小限の permission を設定します。Copilot の操作には専用の token が与えられます。
    permissions:
      # dependency の install など setup step の一環で repository を clone する場合は `contents: read` permission が必要です。clone しない場合は、step 完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app の setup - Node.js (app 全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test でデータを使えるよう、local SQLite database を migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

この workflow には `copilot-setup-steps` という job があり、Copilot が PR を開始する前に GitHub Actions で実行されます。`workflow_dispatch` により repository の **Actions** tab から手動実行できるため、Copilot が使う前に成功を確認できます。

## ドキュメントを追加する issue を作成する

Copilot はドキュメント作成を支援できます。次の手順で作業を割り当てます。

1. browser tab で repository を開きます。
2. **Issues** tab、次に **New issue**、**Blank issue** を選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. **Create** で issue を作成します。
6. 右側の **Assign to Copilot** を選択し、assignment dialog で **Assign** を選択します。

   ![issue から Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

7. **Pull Requests** tab を開き、新しく作られた PR を確認します。タイトルは `[WIP]: Code lacks documentation` のような内容です。見つからない場合は少し待ってから browser を更新します。
8. Copilot が todo list を作成するまで数分待ちます。環境の作成、project の分析、実装方法の決定に時間がかかります。

   ![Copilot への割り当て内容を示す画面](../../../_images/ex4-assign-copilot-details.png)

9. todo と PR timeline を確認し、Copilot が作業を始めたら **View session** を選択して session を確認します。最新状態が見えない場合は browser を更新してください。

   ![Copilot session を表示する画面](../../../_images/ex4-view-session.png)

処理には数分かかります。cloud agent が非同期で働いている間に別の作業を進められます。続いてもう一つの issue を割り当て、アプリの機能を実装します。

## 関連ゲームの section を追加する issue を作成する

1. github.com の repository で **Issues**、**New issue**、**Blank issue** を選択します。
2. **Title** を `Show related games on the game details page` にします。
3. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. **Create** で issue を作成します。
5. 右側の **Assign to Copilot** を選択してから **Assign** を選びます。

   ![issue から Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

issue の最初の comment に 👀 が表示されると、Copilot が作業中です。cloud agent は SWE と同じように非同期で作業するので、完了まで常に監視する必要はありません。次は custom agent の作成と利用に進みます。

![Copilot が issue に取り組んでいることを示す目の emoji](../../../_images/ex4-issue-eyes-emoji.png)

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当てて非同期に作業させる方法を学びました。技術的負債への対応、新機能の作成、framework 間のコード移行などに利用できます。custom agent を作成して使う[次の演習][next-lesson]に進みます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow の best practice][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
