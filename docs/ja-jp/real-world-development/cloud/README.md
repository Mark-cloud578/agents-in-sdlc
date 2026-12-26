---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** は、GitHub Copilot がクラウドで非同期に作業できる機能です。GitHub で作業を割り当てると、cloud agent はバックグラウンドで repository を調査し、変更を行い、pull request を作成します。その間、別の作業を続けられます。

演習では、cloud agent が従う custom instruction を追加してから、GitHub issue を割り当てて実装を依頼します。custom agent を使って進め方を調整し、agents dashboard から session を監視して誘導し、最後に PR をレビューして作業を反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | repository と Codespace を作成する |
| [1. Custom instruction][ex1] | コンテキスト | cloud agent が使う instruction を追加する |
| [2. Cloud agent][ex2] | 非同期 agent | issue を Copilot cloud agent に割り当てる |
| [3. Custom agent][ex3] | 専門 agent | custom agent を確認して使う |
| [4. Agent の管理][ex4] | 監視 | agent session を監視して誘導する |
| [5. 反復][ex5] | レビュー | PR をレビューし、Copilot の作業に反復して次の手順を選ぶ |

## 前提条件

参加前に次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** plan がある GitHub account
- [ ] account または organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料 plan がありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** にはこのワークショップで使う agent、MCP、code review、Copilot CLI が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> cloud agent は Copilot Free 以外の **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Business または Enterprise では、管理者が organization に対して有効化する必要があります。

> [!NOTE]
> この harness では MCP を扱いません。Copilot で MCP server を使う方法については [CLI harness](../cli/) または [VS Code harness](../vscode/) を参照してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
