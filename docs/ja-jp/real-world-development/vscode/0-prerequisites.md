---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、環境を準備します。Tailspin Toys repository のコピーを作成し、作業用の [Codespace][codespaces] を起動して、エディターで GitHub Copilot Chat が動作することを確認します。

## 演習用 repository を準備する

[template][template-repository] から新しい repository を作成します。新しい repository には演習に必要なファイルが含まれます。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template] を開きます。
2. lab repository のページで **Use this template** を選択し、次に **Create a new repository** を選択して自分用のコピーを作成します。

    ![テンプレートを使用するボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受けている場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を使える organization に新しい repository を作成します。

    ![repository template の設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成した repository のパス（**organization-or-user-name/repository-name**）を控えておきます。演習中に参照します。

> [!NOTE]
> **バックログは準備済みです**
>
> template から repository を作成すると、GitHub issue のバックログも自動的に用意されます。ワークショップではこの issue を使うため、自分で作成する必要はありません。

## Codespace を作成する

[GitHub Codespaces][codespaces] は、ブラウザーで直接コードを書き、実行し、デバッグできるクラウド開発環境です。複数の言語、拡張機能、tool に対応した IDE を利用できます。

1. 作成した repository を開きます。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する画面](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選び、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成する画面](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、service を手動で install するより早く準備できます。待っている間に GitHub Copilot の機能を確認しても構いません。後の演習で使うため、ブラウザーのタブで開いたままにしてください。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で動作します。どちらも必要な前提条件がそろった環境を提供します。ローカルで実行する場合は、clone した repository を VS Code で開き、確認が表示されたら **Reopen in Container** を選択してください。Codespace と同じ dev container が構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

VS Code で GitHub Copilot Chat の agent mode を使うには、IDE に GitHub Copilot Chat 拡張機能が必要です。GitHub Codespace では通常、すでにインストールされています。

> [!TIP]
> 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension] からインストールできます。または、Visual Studio Code の Extensions ビューで **GitHub Copilot Chat** を検索し、**Install** を選択します。

拡張機能のインストール後、GitHub アカウントでの認証が必要になる場合があります。

1. Codespace に戻ります。
2. エディター右側に Copilot Chat が表示されていない場合は、Codespace 上部にある **Copilot Chat** アイコンを選択します。
3. Copilot Chat に `Hello world` のようなメッセージを入力し、<kbd>Enter</kbd> を押します。
4. 未認証の場合は GitHub アカウントへのサインインが求められます。表示される手順に従って認証します。

    ![Copilot Chat の認証を求める画面](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat が表示されることを確認します。

[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat

## まとめ

lab repository のコピーを作成し、コードを書くための Codespace の準備を始めました。

## 次のステップ

Copilot にプロジェクトの慣例を教える[演習 1 - Custom instruction][next-lesson]に進みます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template から repository を作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
