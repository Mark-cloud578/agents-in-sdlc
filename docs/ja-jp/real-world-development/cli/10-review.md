---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連の開発ワークフローに取り組みました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みの filtering issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト（PR）を手動でマージしました。
- filtering issue から始め、Plan mode でアプローチを決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- custom instruction で agent の作業を導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol（MCP）server を追加し、実際のブラウザーで filtering を確認しました。
- QA custom agent を作成して選択し、要件、テスト カバレッジ、skill の結果、ブラウザーの証拠を評価しました。
- filtering の変更全体をレビューし、Agent Merge による PR の処理を承認しました。
- context、モデル、共有、任意の cloud delegation に使える slash command を確認しました。

## 作成したもの

このワークショップでは、更新済みの `main` からそれぞれ別のブランチを作成し、2 つの PR を行いました。

1. **星評価:** 既存の `starRating` と未評価状態をゲーム カードに表示します。
2. **filtering と品質ワークフロー:** filtering を実装し、instruction を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA profile を作成して、関連するテストを追加します。

手順を簡潔にするため、filtering の計画から PR 作成まで、同じ会話とブランチを使いました。

## 検証方法の違い

自動テスト、自分で行うブラウザー確認、MCP 経由で Copilot が行うブラウザー確認という複数の方法でコードを検証しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で報告しました。QA agent は、PR 作成前に要件とテスト カバレッジのレビュー結果をこれらの結果に加えました。

追加のテストは、実際に不足している部分を補うものである必要があります。QA の実行で新しいテストが不要と判断されることもあります。コードと証拠をレビューし、変更後は影響する証拠を更新してからマージを承認してください。

## ベスト プラクティス

Copilot に与えるコンテキストと tool は、作業結果を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し行う作業をまとめ、custom agent は専門家の役割を定め、MCP server は外部 tool に接続します。agent の要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに合わせて **mode とモデル**を選びます。作成前の検討には **Plan**、変更を確認しながら進める場合は **Interactive**、範囲の明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選択します。

インフラと同じように、コンテキストも重要です。何を作るのか、なぜ必要か、どのように進めるのかを明確に伝えると、出力が大きく変わります。

## さらに試す

中核的なワークフローを学びました。Copilot CLI には、ほかにも役立つ機能があります。

- `/review` で code review agent に変更を分析してもらいます。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` でタスクを Copilot cloud agent に送ります。

## 次のステップ

ツールを上達させるには、使い続けるのが一番です。本番コード、趣味のコード、いつか作ろうと思っていた小さなアプリなどで試してみましょう。チームと学びを共有し、互いに学び、ドキュメントも確認してください。

ターミナルから Tailspin Toys をさらに拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境も比べたい場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
