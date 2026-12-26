---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定の task や領域に合わせた AI assistant を作成できます。repository の `.github/agents` にある Markdown file で agent を定義し、専用の instruction、best practice、coding pattern、専門知識を与えます。たとえば [WCAG][wcag] 準拠を確認する accessibility agent、secure coding を確認する security agent、test pattern を保つ testing agent を作成できます。

custom agent は project の `.github/agents` または global な `~/.copilot/agents` に置く Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter を置き、その後に agent の振る舞い、専門性、instruction を記載します。

### custom agent と agent skill の比較

custom agent と [agent skill][agent-skills-concept] はどちらも主に Markdown file で AI に作業方法を伝えます。簡潔に区別すると、**custom agent は作業者、skill は tool** です。custom agent は独自の context window を持ち、skill や他の agent を連携させます。この lab では accessibility agent がガイドラインに沿ってサイトをレビュー、更新し、PR workflow や test 実行用の skill を使うこともできます。

> [!NOTE]
> custom agent の作成に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もが使えるクラウドファンディング platform を目指しています。user feedback では、現在の dark theme は文字色と背景色の contrast が足りず、読みにくいという指摘がありました。design team は user が切り替えられる high-contrast mode を求めています。アクセシビリティは重要なので、custom agent で機能をすばやく実装します。

この演習では custom agent の定義を確認し、issue を Copilot に割り当てます。

## accessibility custom agent を確認する

accessibility 用 agent はすでに用意されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> custom agent には `name` と `description` を含む frontmatter が必要です。

3. accessible な Web サイト向けコード生成の責務、アクセシビリティの best practice、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## issue を作成して割り当てる

Mission control は環境内の agent 作業を管理する場所です。Copilot cloud agent に task を割り当て、進捗を監視し、追加の指示を出せます。

1. repository に移動します。
2. **Issues** tab、**New issue**、**Blank issue** を選択します。
3. **Title** に `Add high contrast mode to website` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. **Create** で issue を作成します。
6. 右側の **Assign to Copilot** を選択して割り当て dialog を開きます。
7. custom agent list から **Accessibility agent** を選択します。

   ![Copilot の割り当て画面で Accessibility custom agent を選択する箇所](../../../_images/ex5-select-custom-agent.png)

8. **Assign** を選びます。Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] は、特定 task や領域に合わせた専門 AI assistant です。team の専門知識と標準を再利用可能な agent にして、Copilot の作業を導けます。high-contrast mode の実装を割り当てたので、次は[agent session を監視して誘導][next-lesson]します。

## リソース

- [custom agent について][custom-agents]
- [organization で custom agent を使う準備][org-custom-agents]
- [enterprise で custom agent を使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
