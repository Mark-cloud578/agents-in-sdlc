---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に環境を準備します。Tailspin Toys repository のコピーを作成し、[Codespace][codespaces] を起動します。Codespace で instruction file を編集し、cloud agent が作成する内容をレビューします。

## lab repository を準備する

コードを作成する repository のコピーを、[template][template-repository] から作ります。新しい repository には lab に必要な file が含まれます。

1. 新しいブラウザー window で [Tailspin Toys template][tailspin-template] を開きます。
2. lab repository のページで **Use this template** を選択し、次に **Create a new repository** を選択します。

   ![テンプレートを使用するボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft 主催のイベントで参加している場合は、メンターの案内に従います。それ以外の場合は GitHub Copilot にアクセスできる organization に repository を作成します。

   ![repository template の設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成した repository path（**organization-or-user-name/repository-name**）を控えておきます。後の演習で使います。

## Codespace を作成する

次に Codespace を使って演習に取り組みます。[GitHub Codespaces][codespaces] は、browser からコードを書き、実行し、debug できる cloud 開発環境です。

1. 作成した repository に移動します。
2. 緑色の **Code** button を選択します。

   ![Code button を選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** tab を選択し、**+** button で新しい Codespace を作成します。

   ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。手動で service を install するより短時間で環境を用意できます。後の演習で戻るため、browser tab で開いたままにしてください。

> [!NOTE]
> この workshop は Codespace またはローカルの [dev container][dev-containers] で動作します。どちらにも演習に必要な前提条件が入っています。ローカルで作業する場合は clone した repository を VS Code で開き、確認が表示されたら **Reopen in Container** を選択します。同じ dev container が構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

> [!CAUTION]
> 後の演習で Codespace に戻ります。今は browser tab で開いたままにしてください。

## まとめ

lab repository のコピーを作成し、cloud agent と作業するときに使う Codespace の作成を始めました。

## 次のステップ

次は、cloud agent が従う custom instruction を追加する[演習 1][next-lesson]に進みます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template から repository を作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
