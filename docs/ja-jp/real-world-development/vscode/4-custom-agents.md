---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定の task や領域に合わせた AI assistant を作成できます。repository の `.github/agents` にある Markdown file で agent を定義し、専用の instruction、best practice、coding pattern、専門知識を与えます。たとえば [WCAG][wcag] 準拠を確認する accessibility agent、secure coding を確認する security agent、test pattern を維持する testing agent を作成できます。

custom agent は project の `.github/agents` または global な `~/.copilot/agents` に置く Markdown file で定義します。各 file には最低限 `name` と `description` を含む YAML frontmatter を置き、その後に agent の振る舞い、専門性、instruction を記載します。

### custom agent と agent skill の比較

custom agent と [agent skill][agent-skills-concept] はどちらも Markdown file で AI に作業方法を伝えます。簡潔に区別すると、**custom agent は作業者、skill は tool** です。custom agent は独自の context window を持ち、skill や他の agent を連携させます。この演習では accessibility agent がガイドラインに沿ってサイトをレビュー、更新し、必要に応じて PR workflow や test 実行用の skill を使います。

> [!NOTE]
> custom agent の作成に唯一の正解はありません。環境とシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もが使えるクラウドファンディング platform を目指しています。現在の dark theme は文字色と背景色の contrast が不足して読みにくいという feedback がありました。design team は、ユーザーが切り替えられる high-contrast mode を求めています。アクセシビリティは重要なため、custom agent を使って機能を実装します。

この演習では、既存の accessibility custom agent を確認し、Copilot Chat の agent mode で high-contrast mode を実装します。

## accessibility custom agent を確認する

1. Codespace に戻り、ターミナルを開いて `main` からアクセシビリティ用の新しい branch を作成します。Exercise 3 の filtering PR とは分けて作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開き、`name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> custom agent には `name` と `description` を含む frontmatter が必要です。

3. accessible な Web サイト向けコード生成の責務、アクセシビリティの best practice、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat view 下部にある agent picker には `.github/agents` の custom agent が表示されます。agent を選ぶと、その instruction と tool を使う chat session にできます。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択します。必要な mode と model は各手順に記載されています。

1. Chat view の agent picker で **Agent** を選択します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. chat view 下部の agent picker を開きます。既定では **default** が選択されています。
3. **Accessibility agent** を選択します。
4. 次の prompt を送ります。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat が codebase を調べ、変更を提案して project file に適用します。変更は file path と diff とともに chat に表示されます。
6. **Files changed** の表示で、agent が変更した file を確認します。

処理には数分かかることがあります。Astro component、CSS、関連 test などの実 file が変更されます。次の演習では、作業中の変更を確認して agent の作業を誘導します。

## まとめと次のステップ

custom agent を使って専門的な task や領域に関する team の知識と標準を再利用できます。この演習では、agent の定義を確認し、Copilot Chat の agent mode で使いました。次は[agent の作業を監視して誘導][next-lesson]し、同じ session に light mode の toggle を追加します。

## リソース

- [custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
