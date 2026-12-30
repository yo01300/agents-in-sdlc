---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で方針を決め、Autopilot で issue に基づく絞り込みを実装し、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな feature を追加したところで、次はより確実なプロセスが必要な変更に取り組みます。GitHub Copilot は組織の既存 workflow に沿って作業できます。このレッスンから、issue に基づいて feature を実装し、コードが有効で期待どおりに動作することを確かめ、プロジェクトに merge する一般的な agent 開発プロセスを扱います。

> [!NOTE]
> feature workflow を通じて、同じ会話と branch を使います。通常はファイルの種類ごとに異なる branch や PR を使いますが、ここでは主な概念に集中するため簡略化しています。

このレッスンでは、次のことを行います。

- GitHub issue から新しい Copilot の会話を始めます。
- Plan mode で要件を決めます。
- Autopilot mode で feature を実装します。
- コードをレビューします。
- 転送されたブラウザーで feature を手動検証します。

feature の作業を続ける中で、リポジトリ instruction の更新、既存 `quality-checks` skill のカスタマイズ、MCP 検証、QA agent の作成、feature PR の作成を行います。

## シナリオ

Tailspin Toys のカタログが増えており、訪問者はカテゴリや publisher でゲームを絞り込みたいと考えています。バックログの issue には feature の説明がありますが、複数カテゴリの組み合わせなど、実装前に決めるべき詳細もあります。Plan mode で判断内容を決めてから、Autopilot に範囲を明確にした実装を依頼します。

## 背景

AI coding agent を開発 workflow に追加しても、基本は変わりません。ほとんどの開発者は、次のような流れで作業します。

1. 必要な作業を説明する issue から始めます。
2. 作成するものの plan を決めます。
3. コードを作成してレビューします。
4. test を実行してコードを検証します。
5. 新しい機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードレビューと continuous integration が成功したら、コードを merge します。

> [!NOTE]
> チームや組織によって詳細は異なりますが、多くは上記の流れに近いものです。

標準的な手順に沿うことで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じレビュー プロセスを経るようにできます。

## 会話 mode

**会話 mode** は agent に許可する自律性の度合いを決めます。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押して mode を切り替えます。

- **Interactive**: agent と一緒に作業します。agent は変更を提案し、次の操作に進む前に入力を待ちます。
- **Plan**: agent は最初に計画を作成し、project file を編集しません。
- **Autopilot**: agent が自律的にコードを書き、test を実行し、タスクが完了するまで反復します。

まず Plan mode で計画を確認し、そのあと Autopilot で実装します。

## Issue から作業を始める

フィルタリングに取り組む前に、Codespace とリポジトリの準備を確認します。

1. Codespace に戻ります。停止中の場合は再起動します。
2. 星評価の PR が merge されたことを確認します。
3. ターミナルが開いていない場合は <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング用の branch を作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue を prompt に追加し、**Session** タブに戻ります。

prompt が `#7`（または同様の番号）で始まることに注目してください。`#` を使うと、GitHub issue や pull request (PR) を Copilot のコンテキストに追加できます。

## フィルタリング feature を計画する

計画すると、実装や作業を Copilot に任せる前に方法を決められます。複雑な作業では、少し時間をかけて計画するのが有効です。Plan mode に切り替えて計画を依頼します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替え、prompt の下に **Plan** と表示されていることを確認します。
2. 前の手順で追加した issue の後に、次の prompt を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot は project を調査し、最適な方法を検討して計画を作成します。

3. フィルタリングの動作について質問された場合は、希望に合わせて回答します。唯一の正解はありません。
4. 計画が完成したら <kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画全体を確認します。
6. 決めた内容と異なる箇所があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画の作成とレビューが終わったので、実装を開始します。Autopilot を使うと、Copilot は完了と判断するまで問題に取り組みます。

1. **Accept plan and build on autopilot (recommended)** またはインストール済み version で同様の名前が付いた option を選択します。
2. prompt の下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿ってコードを生成し、test を実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まることがあります。先に計画をレビューしてください。依存関係が不足していたり port が競合したりする場合は、check を完了と見なす前にセットアップを解決してください。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様に merge 前にレビューします。コードを確認してからサイトを起動し、表示を検証します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替えます。mode 表示に **Plan** または **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルタリングの実装と test を確認します。
3. issue の要件と計画で決めた内容を比較します。
4. レビューが終わったら <kbd>Esc</kbd> を押して diff 表示を閉じます。
5. project check の結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新しい機能を試す

これまでと同様に app を起動し、Codespaces の転送 port からサイトを開きます。

1. Copilot に app の起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたカテゴリと publisher の filter、および組み合わせを試します。
4. reset と検索結果がない場合の動作が、issue と合意内容に沿っていることを確認します。
5. Codespace に戻り、Copilot に起動した dev server の停止を依頼します。

## まとめと次のステップ

会話 mode を使い分けて、feature の作成とレビューを行いました。

- GitHub issue から Copilot の会話を始めました。
- Plan mode で要件を決めました。
- Autopilot mode で feature を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで手動検証しました。

次は、code generation が文書化されたプラクティスに従うよう [custom instruction][next-lesson] を使います。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI command reference][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
