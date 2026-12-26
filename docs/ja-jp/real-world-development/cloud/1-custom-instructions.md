---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを進める必要がある場合や、Copilot に知らせたい背景情報がある場合は、そのガイダンスを参照できるようにします。[Instruction file][instruction-files] を使うと、Copilot に何を実行するかだけでなく、どのように実行するかも伝えられます。

この演習では、repository custom instruction と path-scoped instruction がプロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に渡す方法を確認し、`.github/copilot-instructions.md` に repository 全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の harness と異なり、この演習では prompt の変更前後を比較しません。Copilot cloud agent は GitHub issue を非同期で処理するため、リアルタイムの比較が難しいためです。instruction の影響は、この harness 後半で cloud agent が作成した PR をレビューするときに確認できます。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスのガイドラインがあります。

- データ レイヤーには必ず unit test を用意します。
- UI は dark mode で、現代的な印象にします。
- コードには TSDoc doc comment を追加します。
- 各 file の先頭に役割を説明する comment block を追加します。

instruction file を使い、これらに沿ってタスクを実行するための情報を Copilot に渡します。

### Custom instruction

custom instruction は、コーディング スタイルや要件を Copilot が理解できるように、コンテキストと設定を提供します。repository 全体にも、特定の file type や task にも作成できます。

- `.github/copilot-instructions.md` は repository への**すべての** request で Copilot に送信される単一の file です。技術 stack、project の概要、全体に関係する標準などの project-level 情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語や file type、UI component や unit test などの task に関するガイドラインを記載します。

> [!NOTE]
> IDE では instruction file は Copilot Chat のコード生成にのみ使われ、code completion や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は repository-level instruction と `applyTo` frontmatter を持つ `*.instructions.md` の両方を使います。Copilot は AGENTS.md や CLAUDE.md など[ほかの標準形式の instruction file][custom-instructions-support]もサポートします。

### Instruction file を管理する best practice

1. `copilot-instructions.md` は、構築中のもの、project の構造、全体のコーディング標準など、project-level のガイダンスに集中させます。
2. `*.instructions.md` は、unit test、Astro component、data layer など file type や task 固有の指示に使います。
3. 自然言語で明確に書き、望ましいコードと避けるべきコードの例を示します。

instruction file の作り方や AI の使い方に唯一の正解はありません。project に合う方法を試してください。

> [!TIP]
> GitHub Copilot を使う project には、充実した instruction file を用意します。この project には [UI 更新][ui-instructions]や [Astro][astro-instructions] などの instruction があります。Copilot に作成を依頼することもでき、VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。template を探すときは [awesome-copilot][awesome-copilot] を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## この project の instruction file を確認する

repository には中核の `copilot-instructions.md` と、task ごとの `*.instructions.md` が含まれます。editor または GitHub web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. project の概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを読みます。**Code standards** 内の **GitHub Actions Workflows** の指針は、Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` を開き、Astro、Drizzle data layer、test などの instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は repository root からの glob を指定します。たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
5. project の unit test 作成に固有の instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾にある他の instruction や既存 file への link を確認します。大きな指示を再利用しやすい file に分割し、例を参照できます。path は instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準がありますが、コード内ドキュメントはまだ必須ではありません。次に TSDoc doc comment と file comment header のルールを追加します。

## repository 標準を追加する

次は、コード内に TSDoc doc comment と file-level comment header を置く project-wide rule を追加します。cloud agent は後の演習で issue を実装するときにこの標準を読み込みます。

1. `.github/copilot-instructions.md` の **Code formatting requirements** を開きます。
2. 既存標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. file を保存します。

## instruction の変更を commit、push、merge する

cloud agent は、issue の対象 branch にある instruction を読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` から branch を作成します。instruction の変更を `main` に入れておきます。

1. Codespace terminal で新しい branch を作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開き、変更内容を確認します。**Code formatting requirements** は 27 行目付近にあります。
3. 既存の標準の直後に先ほどの TSDoc と file header の2行を追加し、保存します。
4. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

5. branch を push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

6. github.com で `custom-instructions-cloud` から `main` に向けた pull request を作成して merge します。次の演習で cloud agent が issue を処理するときに新しい instruction を読み取れます。

> [!TIP]
> このワークショップでは branch を使い、実際の project での手順を練習します。直接 `main` で作業する場合は branch 手順を省略できます。

## まとめと次のステップ

project の instruction file から Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に repository 全体の標準を追加しました。次は[最初の issue を Copilot cloud agent に割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot の instruction file][instruction-files]
- [custom instruction 作成の best practice][instructions-best-practices]
- [Copilot 向け custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
