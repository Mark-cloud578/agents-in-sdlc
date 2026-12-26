---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で進め方を決め、Autopilot で issue に基づく filtering を実装し、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前のレッスンでは、小さな機能を追加しました。より大きな変更には、さらにしっかりしたプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って動作し、必要なものを適切な方法で作れるよう支援します。このレッスンでは、issue から新機能を作成し、コードの妥当性と機能の動作を確認して、最終的にプロジェクトへマージする、agent を活用した開発プロセスを始めます。

> [!NOTE]
> この機能の作業では、同じ会話とブランチを使い続けます。通常はファイル種別ごとに別のブランチや PR を使いますが、ここでは中核となる概念に集中するため簡略化します。

このレッスンでは、GitHub issue から会話を始め、Plan mode で要件を決め、Autopilot mode で機能を実装し、コードをレビューして、転送ブラウザーで手動検証します。続きのレッスンでは、リポジトリ instruction の更新、既存の `quality-checks` skill のカスタマイズ、MCP による検証、QA agent の作成、機能 PR の作成を行います。

## シナリオ

Tailspin Toys のカタログが増えてきたため、訪問者がカテゴリと publisher でゲームを絞り込めるようにします。バックログの issue には機能の説明がありますが、カテゴリを組み合わせる方法など、コーディング前に合意が必要な詳細もあります。Plan mode で仕様を決めてから、Autopilot に範囲を明確にした実装を許可します。

## 背景

AI coding agent を開発フローに導入しても、基本は変わりません。一般的な流れは次のとおりです。

1. 必要な作業を記述した issue を用意します。
2. 実装する内容を計画します。
3. コードを作成してレビューします。
4. テストを実行し、コードを検証します。
5. 新しい機能を手動で検証します。
6. プルリクエスト（PR）を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 詳細な手順はチームや組織によって異なりますが、一般的には上記の流れを基にしています。

この標準的な進め方を守ることで、AI が生成したコードも要件を満たし、手作業で書いたコードと同じレビュー プロセスを通せます。

## 会話 mode

**会話 mode** は、agent にどの程度の自律性を与えるかを決めます。<kbd>Shift</kbd>+<kbd>Tab</kbd> で mode を切り替えます。

- **Interactive**: agent と相談しながら進めます。agent は変更を提案し、次の操作に進む前に入力を待ちます。
- **Plan**: agent が最初に計画を作成します。プロジェクト ファイルを編集することはできません。
- **Autopilot**: agent がコードを書き、テストを実行し、タスクを完了したと判断するまで自律的に作業を反復します。

最初は Plan mode で計画をレビューし、その後 Autopilot で実装します。

## issue から始める

1. Codespace に戻ります。停止中の場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、filtering 用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue を prompt に追加し、**Session** タブに戻ります。

prompt の先頭に `#7`（または同様の番号）が追加されます。`#` を使うと、GitHub 上の issue やプルリクエスト（PR）をコンテキストに含められます。

## filtering 機能を計画する

計画を立てると、機能の実装やタスクの進め方を Copilot に依頼する前に、アプローチを決められます。複雑な作業では、計画に時間をかけると役立ちます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替え、prompt の下に **Plan** と表示されることを確認します。
2. issue への参照の後に、次の prompt を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べ、適切なアプローチを計画します。

3. filtering の動作について質問された場合は、希望に応じて回答します。唯一の正解はありません。
4. 計画ができたら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して展開します。
5. 計画を読み、内容が自分の決定と異なる場合は修正を依頼します。

## Autopilot を承認する

計画のレビューが終わったら、実装に進みます。Autopilot は、タスクが完了したと判断するまで Copilot が作業を反復できるようにします。

1. **Accept plan and build on autopilot (recommended)**（または利用中のバージョンで同等の選択肢）を選択します。
2. prompt の下に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まる場合があります。先に計画を確認してください。依存関係が不足している、または port が競合していると報告された場合は、チェック完了と判断する前に環境の問題を解決します。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同様にマージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替え、**Plan** や **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、filtering の実装とテストを確認します。
3. 変更を issue と計画時の決定事項に照らし合わせます。
4. レビュー後、<kbd>Esc</kbd> で差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば修正を依頼します。

## 新機能を試す

1. Copilot に次の prompt を送り、アプリを起動します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら、**ブラウザーで開く**を選択します。
3. 計画で決めたカテゴリと publisher の組み合わせを試します。
4. reset と結果が空の場合の動作が、issue と合意事項に沿っていることを確認します。
5. Codespace に戻り、Copilot に起動した開発 server の停止を依頼します。

## まとめと次のステップ

会話 mode を使い分けて、機能を作成しレビューしました。GitHub issue から会話を開始し、Plan mode で要件を決め、Autopilot mode で機能を実装し、コードをレビューして転送ブラウザーで検証しました。

次は[custom instruction を使って、コードが記録されたプラクティスに従うようにする][next-lesson]方法を学びます。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
