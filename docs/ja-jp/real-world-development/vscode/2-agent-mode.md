---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さな更新でも、通常は複数の file を変更し、test などを実行する必要があります。必要な file を探して変更し、test を実行して問題を直し、見落とした file を見つけて再度変更する作業が続きます。Copilot Agent Mode は、IDE 内でより自律的に作業し、project を調べ、複数 file を更新し、test を実行して問題を修正します。サイトに機能を追加するために Agent Mode を使ってみましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験です。agent mode は IDE 内で動作し、短い feedback loop と対話を可能にします。cloud agent は team の一員のように非同期で働き、issue と pull request を通じてやり取りします。

この演習では、Copilot Agent Mode が project を調べて関連 file を特定し、UI とデータ レイヤーにまたがる機能を実装する方法を学びます。merge 前に、生成された変更と test もレビューします。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと publisher で絞り込めるようにします。前の演習で publishers helper を追加しました。残りのデータ レイヤー、UI、test の作業を Copilot Agent Mode で完了します。

## Tailspin Toys の Web サイトを起動する

Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディング サイトです。ゲーム一覧と詳細を表示する単一の Astro app で、build 時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite database を直接 query します。別の backend API や client-side UI framework はありません。再利用可能な data-access helper は `src/lib/` に置き、対話処理は標準 DOM API を使った小さな Astro `<script>` に追加します。

1. 前の演習後、main にいることを確認して Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）でターミナルを開きます。
3. filtering 用 branch を作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. サイトを起動します。

   ```bash
   npm run dev
   ```

5. Astro server の URL `http://localhost:4321` が表示されたら、Mac では <kbd>Command</kbd>、Windows/Linux では <kbd>Ctrl</kbd> を押しながら URL を選択してサイトを開きます。Codespace では localhost の link が `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。

ホームページにはゲームの title、image、説明が表示されます。ゲームを選択すると、title、説明、publisher、category などの詳細ページが開きます。

## Copilot で backlog を確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択します。各手順で必要な mode と model を指定します。

1. Chat view の agent picker で **Agent** を選択します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. model list から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> この model の選択は、特定の model を推奨するものではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、比較的一貫した体験を目的に記載しています。LLM は確率的に動作するため、提案が異なることは想定内です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP command を使う場合がありますが、タスクは完了できるはずです。

3. 次の prompt で repository の issue backlog を表示して優先順位を付けてもらいます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue list を取得する操作を許可するため **Continue** を選択します。
5. issue の一覧と提案された優先順位を確認します。

## Instruction file を確認する

コード生成を依頼する前に、Copilot にコンテキストを与える UI instruction を確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. architecture の概要、component 設計、testability、accessibility の原則、Astro、Tailwind CSS、Drizzle などの file-specific instruction への link を確認します。

> [!TIP]
> Instruction file から、別の instruction file や project 内の file を参照できます。path は instruction file の場所からの相対パスです。複雑な instruction を小さな再利用可能な単位に分け、例や template を示せます。

## filtering 機能を実装する

filtering を完成させるには、データ レイヤーのロジック、filter の動作を確認する test、ゲーム一覧の UI を更新し、test を実行して成功させる必要があります。

1. 既存の Copilot 会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** を選択して UI instruction を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat view で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. **Claude Sonnet 4.5** を選択します。
5. 次の prompt で、backlog issue に基づく実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が project を調べ、data-layer helper、UI、test を見つけて更新し、test を実行する様子を確認します。処理には数分かかることがあります。編集中は **Keep** と **Undo** が表示されても、作業中に選択する必要はありません。

   ![Copilot が project file を調査する様子](../../../_images/ex3-agent-mode-explores.png)

7. Copilot から求められたら **Continue** を選択して test を実行します。

   ![Copilot Chat で test 実行を確認する dialog](../../../_images/ex3-agent-mode-run-tests.png)

8. test の失敗や処理の一時停止が発生することもあります。Copilot はコード生成と test を反復し、error がなくなるまで作業します。

   ![Copilot Agent Mode の chat session と提案された変更](../../../_images/ex3-agent-mode-proposed-changes.png)
9. 生成コードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いて新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

Copilot Agent Mode で UI とデータ レイヤーを更新し、project を調査して複数 file を協調して変更し、生成された変更と test をレビューしました。次は[Playwright MCP server で機能をテスト][next-lesson]し、PR を作成します。

### ボーナス演習 - ページネーションを実装する

ゲーム一覧が増えた場合に備えて、今回学んだ方法でページネーションを追加してみましょう。既存の instruction に従い、page size をユーザーが選べるようにするか固定値にするかを決め、必要なガイダンスを含む prompt を作成します。Copilot に追加の変更やコンテキストを求めながら反復するのは通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
