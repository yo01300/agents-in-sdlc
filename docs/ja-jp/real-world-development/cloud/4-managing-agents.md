---
title: "演習 4 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー体験の改善や機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも大切です。

cloud agent に割り当てたタスクは、GitHub.com の [agents page][agents-page] などで管理できます。この mission control では、open pull request があるすべての agent タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 進行中のセッションに指示を追加して、機能を依頼します。

## シナリオ

agent にハイ コントラスト モードを依頼したあと、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、一緒に実装するのが自然です。agent がハイ コントラスト モードだけでなくライト モードも追加するよう、作業に指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents page](https://github.com/copilot/agents) に移動します。
2. メイン領域と左側の領域に表示されるタスクの一覧を確認します。割り当てたタスクには、次のようなものがあります。
    - コードのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が行った作業を確認します。次のような操作が表示されます。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP server をセットアップする。
    - タスク完了に向けた各種操作を実行する。

> [!NOTE]
> 表示される手順は、Copilot の進捗状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) パネルも確認します。PR と変更されたファイルを確認して、作業の進捗を監視できます。

## Cloud agent に指示を出す

現在進行中のタスクを確認できたので、ハイ コントラスト モードを作業中の Copilot にライト モードも依頼します。

1. ハイ コントラスト モードを追加しているセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中の agent タスク画面で、作業中のセッションに指示を出すダイアログを強調表示したスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を確認し、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順が終わると、新しい依頼を進行中の作業に組み込みます。

これまでと同様、完了まで数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して指示するための中心的な場所である Copilot agents page を確認しました。進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクの範囲や指示を調整できます。

このレッスンでは、次の内容を確認しました。

- mission control と agents page で cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を仕上げる間に、Copilot が作成した pull request を[反復的に改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents page][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
