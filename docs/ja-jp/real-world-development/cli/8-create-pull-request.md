---
title: "レッスン 8 - feature PR を作成してマージする"
description: "filtering、instruction、skill の更新、QA profile、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

filtering の実装、instruction の更新、skill の更新、品質保証（QA）profile、テストが、1 つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。最初の PR は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理してもらいます。

> [!NOTE]
> 通常は機能、instruction、skill、QA agent を複数の PR に分けます。このワークショップでは手順を簡潔にするため、filtering と品質ワークフロー全体を 1 つの会話とブランチにまとめています。

このレッスンでは、Agent Merge がマージまでの作業を自動化する仕組みを確認し、機能変更と検証結果をレビューして、filtering PR を作成します。レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

filtering の作業を通じて、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、マージを許可する権限は開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージ可能にするために必要な残りの作業を自動化します。有効にすると、失敗した継続的インテグレーション（CI）チェックの修正、レビュー コメントへの対応、必要な場合の rebase など、PR をブロックしている項目に Copilot が取り組みます。その後、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

これまでは自分で **プルリクエストをマージ**を選択していました。Agent Merge に作業を任せる場合も、有効にする前に変更をレビューし、マージ可能だと判断してください。

## Agent Merge で PR を管理する

コードの作成が終わったら、まとめてレビューし、PR を作成して、残りのプロセスを Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent dialog を開きます。
3. **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を実行して PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の CI を監視します。すべて成功すると、マージが実行されます。
7. `PR #14 was squash-merged successfully.` のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、merge queue、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告内容を確認し、リポジトリで許可される手順に従って、レビュー済みの変更を手動でマージしてください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの処理など、開発プロセスの一部を自動化しました。Agent Merge の仕組みを学び、機能全体と検証結果をレビューしてから filtering PR を作成し、Agent Merge を有効にしてマージを確認しました。

次は[Copilot CLI の便利な slash command][next-lesson]を確認し、コンテキスト、モデル、共有、任意の cloud delegation を学びます。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
