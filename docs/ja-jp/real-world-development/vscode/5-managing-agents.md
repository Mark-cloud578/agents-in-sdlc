---
title: "演習 5 - Agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

VS Code の agent mode では、Copilot が codebase を調査し、変更を提案し、file を編集して command を実行します。Copilot Chat は tool call と file 編集をリアルタイムに表示します。diff を確認して変更ごとに採用または却下し、follow-up prompt で作業を誘導できます。

この演習では、accessibility agent の作業を監視し、提案された編集をレビューして採用し、作業中の session に light-mode toggle を追加するよう依頼します。

## シナリオ

[演習 4][previous-lesson]で使った accessibility custom agent は high-contrast mode を実装中です。作業中に design team から、既定の theme が暗すぎると感じるユーザー向けに light-mode toggle も追加したいという要望がありました。新しい会話を始める代わりに、既存 session を誘導して範囲を広げます。

## Copilot の進捗を監視する

Copilot Chat view には、agent が調べた file、実行した command、提案した編集が順番に表示されます。file 編集は diff と **Keep** / **Undo** の操作とともに inline に表示されます。

1. 演習 4 で使った Copilot Chat view に戻ります。
2. agent が作業する間、chat の tool call と file 読み取り、編集、実行を求める terminal command を確認します。
3. diff が表示されたら、**Keep** で変更を採用し、**Undo** で元に戻して agent に再試行を依頼します。
4. chat 上部の **Files changed** を開き、この session で agent が変更した file 全体を確認します。

> [!NOTE]
> terminal command の実行などで許可が必要な場合、agent は **Allow** を表示して一時停止します。内容を確認し、許可してよい command のみ承認してください。

5. agent が high-contrast mode を実装し終えるまで待ち、変更の要約を確認します。

## light mode を追加するよう agent を誘導する

high-contrast mode が完成したら、同じ会話で light-mode toggle も追加します。同じ chat session を続けるため、agent は変更した component、styling の方法、local storage の使い方など、前の作業のコンテキストを保持しています。

1. Copilot Chat の入力欄に次の prompt を送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. agent が既存の変更を確認し、light mode の追加を提案する様子を見ます。
3. 各 diff を確認し、**Keep** または **Undo** を選択します。
4. 希望と異なる方向に進んだ場合は、chat 入力欄の隣にある **Stop** で停止し、具体的な follow-up を送ります。

> [!TIP]
> 進行中の session に follow-up を送る方が、最初からやり直すより効率的です。たとえば「CSS を簡潔にし、selector を重複させず CSS variable を使う」「toggle を 3 つ目に増やさず、既存の設定 panel に light mode を追加する」「両方の toggle に keyboard shortcut を追加する」と依頼できます。

## 変更全体をレビューする

1. VS Code で **Source Control** view を開きます。
2. 変更された file 全体を確認します。Astro component、style、関連 test が含まれるはずです。
3. 変更 file の diff を開き、ARIA attribute、keyboard navigation、semantic HTML、local storage による設定の保存など、accessibility pattern を確認します。
4. 問題がなければ Source Control panel から変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode で進行中の session を監視し、file 編集を確認して採用または却下し、follow-up prompt でコンテキストを保ちながら作業を拡張しました。次のレッスンでは、[アクセシビリティの変更を pull request として公開][next-lesson]し、lab 全体で作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の利用][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
