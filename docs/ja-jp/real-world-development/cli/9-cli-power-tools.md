---
title: "レッスン 9 - GitHub Copilot CLI の便利な機能"
description: "コンテキスト、モデルの選択、セッション共有、cloud agent への任意の委任に使う slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

多くの CLI tool と同様に、GitHub Copilot CLI には slash command があり、機能の詳細や設定オプションを確認できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、便利な command をさらにいくつか見ていきます。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使い、Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` で利用できるモデルを確認します。
- `/share` でセッションを export または共有する方法を学びます。
- 並列作業、worktree、cloud agent への委任に使える任意の command を確認します。

## シナリオ

主要な CLI workflow は完了しました。追加機能として、コンテキスト管理、モデル切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent] への任意の委任を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの context window 上限に近づくことがあります。Copilot CLI は必要に応じて会話を自動で compact しますが、slash command を使って状況を確認し、自分で compact することもできます。

1. Codespace に戻ります。Copilot CLI が起動していない場合は、リポジトリのルートから開始します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. 使用中のモデル、token 使用量、system instruction、tool、message、空き領域の割合を確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比較します。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> context window がいっぱいになると、Copilot CLI は自動でコンテキストを compact します。タイミングを自分で選ぶ場合は `/compact` を使ってください。無関係な作業に切り替えるとき、新しい会話を始めるには `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では、利用できるモデルの一覧を表示し、使うモデルを選べます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況に関する情報を確認します。
3. 現在のモデルを使うか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有すると、AI tool の使い方を全員で改善できます。`/share` は、セッションを Markdown または HTML file に export したり、共有 link を作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みの version で利用できる `/share` の option を確認します。
2. セッションを共有する場合は、用途に合った出力先を選びます。たとえば `/share file` はローカルの Markdown file に export します。
3. export した内容を誰かに送ったり公開したりする前に確認します。session export に prompt、response、プロジェクトの詳細が含まれる場合があります。

Link や gist の公開は任意です。チームが共有するつもりのないリポジトリや会話の内容は公開しないでください。

## 任意: 作業の並列化や委任

このワークショップの主要な内容は完了しました。Copilot CLI には、大きな作業に使える command もあります。

- `/fleet` は独立した小タスクを subagent に割り当て、並行して実行できます。
- `/worktree` は別の作業用に分離された Git worktree を作成できます。
- `/delegate` は Copilot cloud agent に作業を送信します。cloud agent は非同期に作業し、pull request を作成する場合があります。

これらの command は追加の worktree やリモート作業を作成することがあるため、任意です。試す場合は、範囲を明確にした新しいタスクから始め、通常の workflow で結果をレビューしてください。非同期 agent 作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI の slash command で設定やセッション共有を行い、内部の状況を確認できます。

- `/context` と `/compact` でコンテキスト管理を確認しました。
- `/model` で利用可能なモデルを確認しました。
- `/share` でセッションを export または共有する方法を学びました。
- 並列作業、worktree、cloud agent への委任に使える任意の command を確認しました。

Copilot CLI には、ほかにも多くの slash command があります。次は、ここまでに学んだことを[振り返り][next-lesson]、さらに学ぶための手順を確認しましょう。

## リソース

- [Copilot CLI command reference][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
