---
title: "レッスン 4 - custom instruction で Copilot を導く"
description: "リポジトリ instruction を確認し、ドキュメント標準を追加して、filtering のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合、そのガイダンスを Copilot が利用できるようにします。[Instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。filtering 機能を作成したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、リポジトリ instruction とパス単位の instruction が agent に渡る方法を確認し、コーディング標準を守るために instruction file を更新して、その影響を確かめます。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- コメントではコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の export 関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。`db` 引数を注入できる場合は、その内容も記載します。
- 再利用可能な Astro component は `Props` の契約を説明し、関連コードが変わったらコメントも最新に保ちます。
- 既存の formatting と lint のガイダンスを維持します。

instruction file を使い、これらのプラクティスに沿うために必要な情報を Copilot に渡します。

## Instruction file

custom instruction は、コーディング スタイルや要件を Copilot が理解できるよう、コンテキストと設定を提供します。repository 全体に適用するものと、特定のファイル種別やタスクに適用するものを作成できます。

- `.github/copilot-instructions.md` は、リポジトリに対するすべてのリクエストで Copilot に送られる単一の instruction file です。一般的なリクエストに関係するプロジェクト情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> ほかの instruction 形式への対応状況は環境によって異なります。特定の形式を前提にする前に、[custom instruction のサポート情報][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの instruction を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が、instruction を適用するファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` のリンクを確認します。ほかの instruction とプロジェクト内の例を参照することで、大きな instruction を小さな再利用可能なファイルに分けられます。

## チームのガイダンスに合わせて instruction を更新する

既存のファイルには不足があります。`.github/copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc comment が含まれるようにします。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクション（35 行目付近）を探します。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリ instruction を読み込みます。更新を保存したら、filtering のコンテキストを保ったまま会話を終了して再開します。

1. filtering の会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチの repository root で、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択画面が表示されたら filtering の会話を選び、`game-filters-cli` ブランチが checkout されていることを確認します。

3. 次の prompt で、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc comment がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。次は、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI 用 custom instruction の追加][instruction-files]
- [custom instruction のサポート][custom-instructions-support]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
