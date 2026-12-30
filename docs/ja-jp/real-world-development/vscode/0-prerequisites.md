---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーと作業用の [codespace][codespaces] を作成し、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボ用リポジトリをセットアップする

コードの作業に使うリポジトリを作成するため、[template][template-repository] から新しいインスタンスを作成します。新しいインスタンスにはラボに必要な file がすべて含まれます。

1. 新しいブラウザー ウィンドウで [Tailspin Toys template][tailspin-template] に移動します。
2. ラボのリポジトリ ページで **Use this template** ボタンを選択し、**Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft 主催のイベントで参加している場合はメンターの案内に従います。それ以外の場合は GitHub Copilot を利用できる組織にリポジトリを作成します。

    ![リポジトリ template の設定を入力する](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）を控えてください。このあとラボで使います。

> [!NOTE]
> **バックログの準備は完了しています**
>
> template からリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこの issue を使います。自分で issue を登録する必要はありません。

## Codespace を作成する

次に、ラボの演習に使う codespace を作成します。

[GitHub Codespaces][codespaces] は、ブラウザー上で直接コードを作成、実行、デバッグできるクラウド開発環境です。複数の言語、extension、tool を利用できる IDE を提供します。

1. 作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい codespace を作成する](../../../_images/ex0-create-codespace.png)

codespace の作成には数分かかりますが、必要なサービスを手作業でインストールするよりも短時間で済みます。作成中に GitHub Copilot の機能を確認してみましょう。

> [!CAUTION]
> 今後の演習で codespace に戻ります。ブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers] で動作するように構成されています。どちらも必要な前提条件がインストールされています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択します。codespace と同じ dev container が構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

GitHub Copilot Chat の agent mode を使うには、IDE に GitHub Copilot Chat extension が必要です。GitHub Codespace を使っている場合は、すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat extension がない場合は [Visual Studio Code Marketplace からインストール][copilot-chat-extension]できます。Visual Studio Code の Extensions view で **GitHub Copilot Chat** を検索し、**Install** を選択する方法もあります。

Extension をインストールしたら、GitHub アカウントで認証します。

1. Codespace に戻ります。
2. エディター右側に Copilot Chat が表示されていない場合は、codespace 上部の **Copilot Chat** icon を選択します。
3. Copilot Chat window に `Hello world` のような message を入力して <kbd>Enter</kbd> を押します。Copilot Chat が起動します。
4. 認証されていない場合は GitHub アカウントへのサインインが求められます。表示される手順に従って認証します。

    ![Copilot Chat の認証 prompt の例](../../../_images/ex1-copilot-authentication.png)

5. 認証すると Copilot Chat window が表示されます。

## まとめ

ラボ用リポジトリのコピーを作成し、コードを書くための codespace を作成しました。

## 次のステップ

Copilot に作業を依頼しましょう。[演習 1 - Custom instruction][next-lesson] に進み、Copilot にプロジェクトの規約を伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template からリポジトリを作成する][template-repository]
- [Codespaces の使用を開始する][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
