---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "Copilot CLI でゲーム カードを変更し、転送されたブラウザーで確認して、最初の pull request を merge します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールし、会話を試しました。次に、プロジェクトに初めて変更を加えます。小さな変更から始めましょう。ゲームのデータには星評価が含まれていますが、ホーム ページのゲーム カードには表示されていません。agent に表示を依頼し、変更をレビューして、最初の pull request として merge します。

このレッスンでは、次のことを行います。

- feature branch で Copilot の会話を開始します。
- 小さな変更を agent に依頼します。
- `/diff` で変更をレビューします。
- 転送されたブラウザーで app を実行して確認します。
- 最初の pull request を作成して merge します。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、詳細ページにはすでに表示されています。しかし、ホーム ページのゲーム カードには、タイトル、カテゴリ、publisher、説明しか表示されていません。最初のセッションの練習として、各カードに評価を表示するよう agent に依頼します。小さく完結しているので、最初の作業に適しています。

## 会話の構成

**会話**は、Copilot CLI でタスクに取り組む場所です。Copilot app と異なり、通常の CLI 会話では、専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git branch を使います。保存した会話はあとから再開できます。ファイルと branch はディスク上の通常の Git 状態として残ります。

会話では、prompt と agent の応答、ファイルを確認して編集する agent の tool 操作、`/diff` で確認できる変更の 3 つを扱います。

## 会話を始めて変更を依頼する

新しい会話を始めて feature の実装を開始します。

1. Codespace に戻ります。
2. まだターミナルを開いていない場合は <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot をまだ起動していない場合は、次の command を実行します。

   ```bash
   copilot --yolo
   ```

4. slash command `/new` を使い、<kbd>Enter</kbd> を押して新しい session を開始します。
5. 次の prompt で変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを確認し、ゲーム詳細を表示するファイルを探し、必要なコードを作成します。Copilot CLI で新機能を追加できました。

## 差分をレビューする

小さな変更であっても、AI が生成した変更は merge する前にレビューします。Copilot CLI で変更内容を確認しましょう。

1. `/diff` を入力し、変更されたすべての file を調べます。
2. ゲーム カードに評価がある場合は数値が、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態を test が確認していることを確認します。
4. Copilot が実行した check の結果をレビューし、失敗があれば修正を依頼します。
5. レビューが終わったら <kbd>Esc</kbd> を押して diff 画面を閉じます。

> [!NOTE]
> 生成 AI tool は確率的に動作するため、生成されるコードは例と異なる場合があります。完全一致を期待せず、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作すると決めつけず、Copilot に Web サイトを起動してもらい、Codespaces で転送されたブラウザーから UI を確認します。

1. Copilot に app の起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. ゲーム カードに 5 段階評価が表示されることを確認します。
4. Copilot に戻り、起動した server を停止するよう依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を開いて merge する

feature ができました。pull request (PR) を使って新しいコードをプロジェクトに merge します。

1. Default agent に、変更を commit するよう依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は PR 作成時に既存の commit を push し、PR URL を表示します。
3. Copilot CLI に表示された URL を <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択し、PR を開きます。
4. 変更されたファイルと check をレビューします。
5. 準備ができたら **Merge pull request** を選択し、merge を確認します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI で初めての変更をリリースしました。

- feature branch で Copilot の会話を開始しました。
- ゲーム カードへの小さな変更を agent に依頼しました。
- `/diff` で変更をレビューしました。
- 転送されたブラウザーで星評価を確認しました。
- 最初の pull request を作成して merge しました。

次は、[フィルタリング issue から始め、Plan と Autopilot mode を使う][next-lesson]ことで、より大きな feature を作成します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
