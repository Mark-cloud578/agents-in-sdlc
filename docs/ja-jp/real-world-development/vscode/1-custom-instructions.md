---
title: "演習 1 - Custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを進める必要がある場合や、Copilot に背景情報を知らせたい場合は、その情報を利用できるようにします。[Instruction file][instruction-files] は、コードの生成方法を伝える手段です。

この演習では、repository と path-scoped instruction が Copilot にプロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を渡す方法を確認します。現在の instruction を使って filtering 用 publishers helper を生成し、`.github/copilot-instructions.md` に repository 全体の標準を追加して同じ prompt を再実行します。最後に instruction の更新と filtering の基礎を `main` に commit し、次の演習で使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習の目的は、instruction を更新した後の傾向を確認することであり、出力を一字一句一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスのガイドラインがあります。データ レイヤーには必ず unit test を用意し、UI はダーク モードでモダンな印象にし、TSDoc doc comment と各ファイルの役割を説明する comment header をコードに追加します。instruction file を使い、これらに沿って作業するための情報を Copilot に渡します。

### Custom instruction

custom instruction は、コーディング スタイルや要件を Copilot が理解できるようにコンテキストと設定を提供します。repository 全体に適用するものと、特定の file type や task に適用するものを作成できます。

- `.github/copilot-instructions.md` は repository へのすべてのリクエストで Copilot に送られます。技術スタック、プロジェクト概要、全体に関係する標準などを記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、file type、task 向けのガイドラインを提供します。

> [!NOTE]
> IDE では instruction file は Copilot Chat のコード生成に使われますが、コード補完や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は `applyTo` frontmatter を持つ repository-level と `*.instructions.md` の instruction の両方を使います。AGENTS.md や CLAUDE.md など、ほかの形式への対応は[サポート情報][custom-instructions-support]を確認してください。

instruction はプロジェクト全体の情報を repository-level file にまとめ、file type や task ごとの詳細は `*.instructions.md` に分けます。自然言語で明確に書き、望ましい例と避ける例を示します。唯一の正解はないため、プロジェクトに合わせて試してください。

> [!TIP]
> この repository には [UI 更新][ui-instructions] や [Astro][astro-instructions] などの instruction があります。Copilot に instruction file の作成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。[awesome-copilot][awesome-copilot] には template と参考資料があります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの instruction file を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクト概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。**Code standards** の **GitHub Actions Workflows** の指針も確認してください。
2. `.github/instructions` を開き、Astro、Drizzle、test などの instruction を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が repository root からの glob を指定することを確認します。たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
4. unit test 作成の instruction を確認します。
5. `.github/instructions/drizzle.instructions.md` の末尾にある、他の instruction や既存 file への link を確認します。path は repository root ではなく、この instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次に TSDoc doc comment と file comment header のルールを追加します。

## 変更用 branch を作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）でターミナルを開きます。
3. branch を作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction 更新前に Copilot Chat を使う

1. Copilot Chat を開き、**New Chat** を選択して新しい会話を始めます。
2. 以前の演習の editor tab を閉じ、`src/lib/publishers.ts` を開きます。
3. Chat view の agent picker で **Agent** を選択します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

Copilot は project を調べ、helper と test などの file を更新します。helper は型付き関数で、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。生成コードに TSDoc doc comment と file-level comment header がないことも確認します。

> [!CAUTION]
> Copilot が instruction なしで doc comment を追加する場合もあります。その場合も問題ありません。標準を追加した後に動作の一貫性が高まることが重要です。

## repository 標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** を探します。コード内ドキュメントのルールがまだないことを確認します。
3. 既存の標準の直後に、次の行を追加して保存します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

## prompt を再実行して変化を確認する

1. Copilot Chat で **New Chat** を選び、コンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開きます。
3. 同じ prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

提案された file の先頭に file comment header があり、関数に TSDoc comment が含まれていることを確認します。たとえば、header は Tailspin Toys Crowd Funding platform 用の publisher data-access helper を説明し、関数の comment は目的、`db` 引数、戻り値を説明します。

## instruction を commit して branch を push する

1. ターミナルで `git status` を実行し、instruction と helper の変更を確認します。
2. `.github/copilot-instructions.md` と `src/lib/publishers.ts`、および status に表示される helper の関連 file を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. branch を push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

1. Codespace で Copilot Chat を開き、agent picker で **Agent** を選択します。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）で Chat view を開きます。
3. instruction の issue を探し、現在の branch から PR を作成して issue を閉じるよう、次の依頼を送信します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub 操作の許可を求められたら、command を確認して適切な場合に **Allow** を選択します。
5. PR 作成後、Copilot に PR を merge してローカル branch を main に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作や shell command の許可を求められたら、内容を確認してから許可します。

> [!NOTE]
> これは Copilot が GitHub 上で操作する最初の演習です。template では GitHub tool が設定済みですが、最初の利用時に VS Code からサインインを求められることがあります。案内に従って認証してください。後の演習では Model Context Protocol による接続方法を学びます。

## まとめと次のステップ

instruction file から Copilot がコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って既存の instruction によるコード生成を観察し、repository 全体の標準を追加して同じ prompt を再実行しました。instruction の更新と helper の基礎を commit して main にマージしたので、次は[agent mode][next-lesson]で機能を実装します。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [より良い custom instruction を書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の personal custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
