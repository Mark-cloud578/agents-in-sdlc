---
title: "演習 4 - Agent を監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前の演習では、Copilot cloud agent に user experience と機能を改善する3つの task を依頼しました。cloud agent は非同期かつ自律的に作業しますが、状況の監視も重要です。

GitHub.com の [agents page][agents-page] などの tool から、cloud agent に割り当てた task を管理できます。この mission control では、open PR のある task を確認し、実行中の session を調査して追加指示を出せます。

このレッスンでは、agents page で cloud agent の task を監視し、実行中の session に追加機能を依頼します。

## シナリオ

high-contrast mode の実装を依頼した後、team は light mode も追加することにしました。サイトの style と toggle をすでに変更中なので、agent に light mode も実装するよう誘導します。

## Copilot cloud agent の task を確認する

1. [Copilot agents page](https://github.com/copilot/agents) を開きます。
2. main pane と左 pane の task list を確認します。割り当てた task として、codebase のドキュメント追加、game 更新用 API の生成、サイトの high-contrast mode などが表示されます。
3. 実行中の task を選び、Copilot が行った操作を確認します。repository の checkout、環境作成、MCP server の設定、task を完了するための処理などが表示されます。

> [!NOTE]
> 表示される手順は Copilot の進捗とアプローチによって異なります。

4. 右側の PR pane で、pull request と変更 file を確認します。

## cloud agent を誘導する

実行中の task を確認したので、high-contrast mode に取り組んでいる agent に light mode も追加するよう依頼します。

1. high-contrast mode を実装している session を選びます。タイトルは Copilot の命名や作業状態によって異なります。

   ![Mission control に表示された accessibility session](../../../_images/ex6-accessibility-session.png)

2. setup が完了して作業が始まるまで数分待ちます。
3. **Steer active session while Copilot is working** dialog に次の prompt を入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents page で active session を誘導する dialog](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が prompt を受け取り、作業計画に取り込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新された task に取り組みます。message を送信した時点で実行中の step を終えてから、新しい要望を取り込みます。処理には数分かかることがあります。その間に学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、cloud agent task を監視して誘導するための中心的な場所である Copilot agents page を使いました。active と completed の task を追跡し、作業内容を確認し、実行中の task の範囲を調整する方法を学びました。次は、Copilot が作成した PR を[反復して改善][next-lesson]します。

## リソース

- [Copilot agents page][agents-page]
- [custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
