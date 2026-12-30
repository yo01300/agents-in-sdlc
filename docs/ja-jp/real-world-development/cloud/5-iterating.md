---
title: "演習 5: GitHub Copilot の作業を反復的に改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot に複数のタスクを依頼しました。コードへのドキュメント追加、デザイン チーム向けの関連ゲーム機能、ハイ コントラストとライト モードの切り替えなどのアクセシビリティ機能です。コード変更を確認し、必要なら Copilot にフィードバックを送って改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進めます。チーム全体に review を有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監督を受けずに作業するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取り権限を持ち、書き込みは作業対象のブランチに限られます。
- Cloud agent は GitHub Actions 内に一時的な専用環境を作成して実行されます。
- GitHub Actions workflow の実行には、人による承認が必要です。
- MCP server を含め、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために GitHub Copilot cloud agent が作成した最初の pull request (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に、GitHub Copilot が firewall によってブロックされたという警告が表示されることがあります。Copilot は MCP server などの外部リソースに既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent の firewall をカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた pull request を開きます。

> [!NOTE]
> Copilot が作業中の場合、pull request のタイトルに **[WIP]** が付いています。その場合は完了まで待ちます。数分かかることがあるので、休憩したり、これまでに学んだことを振り返ったりしてください。

4. 準備ができたら **Files changed** タブを選び、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc の doc comment やその他のドキュメントを確認します。具体的な変更内容は異なります。

    変更を確認するときは、TSDoc の doc comment、TypeScript の規約、コメント ヘッダーを確認してください。これらは演習 2 の最初に確認した custom instruction file によるものです。

6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の実行待ちを示す通知を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. pull request の checks セクションに workflow が追加されます。問題がなければ、単一 Astro app の project check が成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

pull request の Copilot との作業は一方通行ではありません。チーム メンバーに依頼するのと同じように、pull request やコードのインライン コメントで Copilot に言及できます。Copilot はコメントを確認し、修正するための新しいセッションを開始します。結果は非決定的なので、決まった文面を指定することはできません。たとえば、次のような修正を依頼できます。

- 各コード ファイルの先頭に、役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro file に TSDoc の doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. 上記の例などから依頼内容を選び、**@copilot** を指定して、生成されたドキュメントの変更をコメントで依頼します。
2. **View Session** を選択して Copilot の作業を確認します。Copilot が変更のための新しいセッションを開始します。
3. **Back to pull request** を選択して pull request に戻ります。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、pull request に新しい commit が追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

問題がなければ、PR を draft から ready for review に変更し、`main` ブランチに merge できます。

![PR を ready for review に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページへの関連ゲーム表示を依頼した issue に対し、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow が承認待ちであることを示す通知を確認します。
7. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. workflow は pull request の checks セクションに追加されます。問題がなければ、単一 Astro app の project check が成功します。完了まで数分かかることがあります。
9. **任意:** Copilot が作成したブランチに切り替え、codespace で関連ゲーム機能を手動テストできます。codespace に移動してターミナルを開き、`<branch-name>` を Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が実装されました。Copilot cloud agent に追加の変更を依頼して、繰り返し改善できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーと TSDoc の doc comment を追加したりできます（この issue は custom instruction を更新する**前**に割り当てました）。前と同じように、**Conversation** タブでコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、pull request のタイトルに **[WIP]** が付いています。その場合は完了まで待ちます。数分かかることがあります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点に注目してください。
   - モード切り替え用の UI component。
   - ユーザー設定を保持する local storage の利用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更。
   - アクセシビリティ属性（ARIA label、キーボード操作など）。
   - モード切り替えを管理する JavaScript/TypeScript。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow が承認待ちであることを示す通知を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. pull request の checks セクションに workflow が追加されます。問題がなければ、単一 Astro app の project check が成功します。完了まで数分かかることがあります。
10. **任意:** Copilot が作成したブランチに切り替え、codespace でアクセシビリティ機能を手動テストできます。codespace に移動してターミナルを開き、`<branch-name>` を Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードの切り替えを試します。ページを再読み込みしても設定が保持されることを確認してください。

アクセシビリティ custom agent が、アクセシビリティのベスト プラクティスに沿って機能実装を導いたことを確認できます。問題や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 追加の作業を委任する

Cloud agent にはバックログから実際の作業を依頼し、自分は別のことに取り組めます。リポジトリに issue を追加して Copilot に割り当て、実践してみましょう。次のようなアイデアがあります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスのレッスンを完了しました。

- このリポジトリに含まれる custom instruction file を確認し、cloud agent の出力に影響することを確認しました。
- Copilot cloud agent に issue を割り当て、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用の custom agent を作成して使用し、ハイ コントラストとライト モードの切り替えを追加しました。
- Copilot agents page を mission control として使い、アクセシビリティのセッションを監視して作業中に指示を追加しました。
- Copilot cloud agent が作成した pull request をレビューし、`@copilot` に変更を依頼し、workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスで、今回学んだ内容をさらに深められます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat の agent mode と MCP の連携を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、QA agent、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への連携を使い、ターミナルから 2 つの変更をレビューして届けます。

自分のリポジトリでは、次の内容を試してみましょう。

- リファクタリングや test coverage の issue を cloud agent に割り当てる。
- 別の分野向けの custom agent を作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent の firewall を設定する][agent-firewall]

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
