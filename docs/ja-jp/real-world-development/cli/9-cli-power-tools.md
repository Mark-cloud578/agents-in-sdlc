---
title: "レッスン 9 - Copilot CLI の便利な機能"
description: "コンテキストの管理、モデルの選択、セッション共有、cloud agent への任意の委任に使える slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI には、多くの slash command があります。`/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使ってきました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、`/context` と `/compact` で会話のコンテキストを調べ、`/model` で利用可能なモデルを確認し、`/share` でセッションをエクスポートまたは共有します。また、並行作業、worktree、cloud agent への委任に使える任意のコマンドも紹介します。

## シナリオ

CLI の中核的なワークフローが完了しました。追加機能として、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent] への任意の委任を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大 context window に近づくことがあります。Copilot CLI は必要に応じて会話を自動的に compact します。slash command を使うと、状況の確認や手動での compact もできます。

1. Codespace に戻り、Copilot CLI が起動していない場合は repository root から起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在の token 使用量、system instruction、tool、メッセージ、空き領域へのコンテキストの割り当てを確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> context window がいっぱいになると、Copilot CLI は自動的に compact します。タイミングを自分で選びたい場合は `/compact` を使います。関係のないタスクに切り替えるときに会話を新しくしたい場合は、`/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、利用可能なモデルを表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 使用できるモデルと利用情報を確認します。
3. 現在のモデルを使うか、別のモデルを選択します。一覧を閉じる場合は <kbd>Esc</kbd> を押します。

## セッションを共有する

チームで協力し、学びを共有すると、AI tool の使い方を改善できます。`/share` は、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、利用中のバージョンにある `/share` の選択肢を確認します。
2. 共有する場合は、目的に合った出力先を選びます。たとえば `/share file` はローカルの Markdown ファイルにエクスポートします。
3. エクスポートした内容を確認してから共有または公開します。セッションの出力には prompt、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有するつもりのないリポジトリや会話の内容は公開しないでください。

## 任意: 作業の分担や委任

中核となるワークショップは完了しました。Copilot CLI には、大きなタスクに役立つ次のコマンドもあります。

- `/fleet` は独立したサブタスクを subagent に割り当て、並行して実行できます。
- `/worktree` は別のタスク用に分離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送り、非同期で処理させます。作業が完了すると、pull request が作成される場合があります。

これらのコマンドは追加の worktree やリモート作業を作成するため、任意の機能です。試すときは、範囲の明確な新しいタスクから始め、通常の手順で結果をレビューしてください。非同期 agent 作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

このレッスンでは、`/context` と `/compact` でコンテキストを調べ、`/model` でモデルを確認し、`/share` でセッションをエクスポートまたは共有する方法を学びました。また、作業の並行化、worktree、cloud agent への委任に使える任意のコマンドも確認しました。

slash command はほかにもあります。最後に[学んだことを振り返り][next-lesson]、次の学習ステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
