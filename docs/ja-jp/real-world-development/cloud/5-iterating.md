---
title: "演習 5 - GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

これまでに GitHub Copilot と複数の task に取り組み、ドキュメントの追加、関連ゲーム機能の実装、high-contrast mode と light mode の追加を依頼しました。生成 AI を使っても、ソフトウェア設計と DevOps の基本は変わりません。生成コードをレビューし、通常の開発プロセスを行います。ここでは各 PR をレビューし、必要なら Copilot に修正を依頼します。

## GitHub Copilot cloud agent とセキュリティ

cloud agent は非同期に監視なしで作業するため、安全を保つ制約があります。

- Copilot は repository への読み取りアクセスを持ち、書き込みは作業用 branch のみに許可されます。
- cloud agent は GitHub Actions 内に一時的な環境を作成して動作します。
- GitHub Actions workflow の実行には人間の承認が必要です。
- MCP server を含め、[外部 resource へのアクセスは既定で制限][agent-firewall]されています。

## 生成されたドキュメントをレビューする

最初に、コードのドキュメントを追加した cloud agent の PR を GitHub.com の標準 PR interface で確認します。

> [!NOTE]
> PR に Copilot の firewall に関する warning が表示されることがあります。MCP server などの外部 resource へのアクセスは既定で制限されているため、想定どおりの表示です。必要であれば、[Copilot cloud agent の firewall][agent-firewall]を設定または無効化できます。

1. browser tab で repository を開きます。
2. **Pull Requests** を選択して PR list を開きます。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR title に **[WIP]** が含まれます。完了するまで待ちます。数分かかることがあります。

4. **Files changed** tab を選択し、変更をレビューします。TSDoc doc comment、TypeScript 規約、comment header を確認します。これらは演習 2 で確認した custom instruction に基づきます。

   ![プルリクエストの Files changed tab](../../../_images/shared-pr-files-changed.png)

5. 確認が終わったら **Conversation** tab に戻り、下部まで移動します。
6. workflow が承認待ちになっている場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

7. PR の checks section で workflow が実行されます。Astro app の project check が成功することを確認します。

## GitHub Copilot に変更を依頼する

PR の comment や code の inline comment で **@copilot** を tag すると、Copilot に追加修正を依頼できます。非決定的な結果のため、必ず同じ prompt を使う必要はありません。例として、各 code file に comment header や TSDoc doc comment を追加する、Astro app の構造を説明する README を作成する、といった依頼があります。

1. 生成されたドキュメントに変更を依頼する comment を追加し、user と同じように **@copilot** を tag します。
2. **View Session** を選び、Copilot の作業を確認します。Copilot は更新のために新しい session を開始します。
3. **Back to pull request** を選んで PR に戻ります。

   ![PR に戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了したら、新しい commit を確認します。
5. **Files changed** tab で変更をレビューします。

満足するまで反復できます。問題がなければ draft から ready に変更し、PR を main branch にマージします。

![draft PR を review-ready に変更する操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com の repository で **Pull Requests** を開きます。
2. **Show related games on the game details page** などのタイトルの PR を選択します。
3. **Files changed** tab で生成コードをレビューします。
4. 問題がなければ **Conversation** tab に戻り、workflow の承認待ちがある場合は **Approve and run workflows** を選びます。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

5. project check が成功したことを確認します。
6. **任意:** Copilot の branch を Codespace で checkout して手動テストできます。branch 名を `<branch-name>` に入れます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

関連ゲーム機能の更新も、PR の **Conversation** tab に comment を追加して Copilot に反復を依頼できます。たとえば関連ゲーム数の調整、comment header や TSDoc doc comment の追加などです。instruction の更新前に割り当てた task である点に注意してください。

## アクセシビリティ機能をレビューする

最後に custom accessibility agent が実装した機能を確認します。この PR には演習 3 の high-contrast mode と、演習 4 で依頼した light mode の両方が含まれるはずです。

1. repository の **Pull Requests** tab を開きます。
2. **Add high contrast mode to website** などのタイトルの PR を選択します。
3. Copilot がまだ作業中で PR に **[WIP]** がある場合は、完了まで待ちます。
4. **Files changed** tab で実装をレビューします。mode 切り替え用 toggle UI、user preference 保存の local storage 利用、high-contrast と light mode の CSS/style、ARIA label や keyboard navigation などの accessibility attribute、mode 切り替えの JavaScript/TypeScript を確認します。
5. **Conversation** tab に戻り、workflow が承認待ちなら **Approve and run workflows** を選択します。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

6. project check の成功を確認します。
7. **任意:** Codespace で PR branch を checkout し、app を起動します。`<branch-name>` は Copilot が作成した branch 名に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

browser で high-contrast と light-mode toggle を試し、page reload 後も設定が保持されることを確認します。custom accessibility agent が accessibility best practice に沿って機能実装を支援したことを確認してください。懸念や改善点があれば、前の PR と同様に **@copilot** を tag して依頼できます。

## 任意の演習 - さらに作業を委任する

cloud agent に実際の backlog item を任せる練習として、repository に issue を追加して Copilot に割り当てます。たとえば、ゲーム詳細ページに backer interest form を作る、ゲーム一覧にページネーションを追加する、data-access helper に入力検証と error handling を追加する、などです。

## まとめ

Cloud agent harness を完了しました。repository の custom instruction を確認し、issue を cloud agent に割り当て、非同期の環境準備、計画、実装を確認しました。accessibility 用 custom agent を作成して high-contrast と light mode を追加し、agents page で session を監視・誘導して、Copilot の PR をレビューして comment で変更を依頼しました。

## レビューと次のステップ

Cloud agent harness を完了しました。ほかの環境も体験したい場合は、[VS Code harness][vscode-harness-link]で IDE から Copilot Chat agent mode と MCP integration を使うか、[CLI harness][cli-harness-link]で Plan と Autopilot mode、agent skill、QA agent、Playwright MCP、Agent Merge、任意の `/delegate` を使ってターミナルから変更を届けます。

自分の repository では、refactoring や test coverage の issue を cloud agent に割り当てる、別分野の custom agent を作成する、別の stack 用に `copilot-setup-steps.yml` を設定する、といった方法を試してください。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow の best practice][cloud-agent-best-practices]
- [Copilot cloud agent firewall の設定][agent-firewall]

---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
[vscode-harness-link]: ../../vscode/
[cli-harness-link]: ../../cli/
