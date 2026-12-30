---
title: "レッスン 8 - Feature PR を作成して merge する"
description: "フィルタリング、instruction、skill 更新、QA profile、test をまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) profile、test がすべて 1 つのブランチに保存されています。まとめてレビューして pull request を開きましょう。星評価の PR は自分で merge しましたが、今回は **Agent Merge** に進行を任せます。

> [!NOTE]
> 通常は feature、instruction の更新、skill の更新、QA agent をそれぞれ別の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリングと品質 workflow を同じ会話とブランチで進め、1 つの PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、merge lifecycle の自動化について学びます。
- feature 全体の変更と検証結果を確認します。
- フィルタリングの PR を作成します。
- レビュー後に限って Agent Merge を有効にし、PR の merge を確認します。

## シナリオ

フィルタリング workflow では、Copilot を使って feature を計画、実装、検証しました。Tailspin Toys では、開発者が merge を許可する権限を保ったまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、pull request の merge に必要な残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている問題（失敗した continuous integration (CI) check の修正、review comment への対応、必要な rebase など）に取り組みます。リポジトリで許可されている場合は、GitHub の auto-merge も有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に作業を任せることもできます。Agent Merge を有効にする前に、変更をレビューして問題がないことを確認してください。

## Agent Merge で PR を管理する

コードが揃ったので、レビューして PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` command で PR を作成します。
5. `/pr agentmerge` command で Agent Merge を有効にします。
6. Copilot は PR の continuous integration を確認します。check がすべて成功すると merge します。
7. Copilot から `PR #14 was squash-merged successfully.` のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、merge queue、リポジトリ設定、権限不足を迂回しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されている場合は、レビュー済みの PR を手動で merge してください。

## まとめと次のステップ

コード生成、test と検証、pull request の処理など、開発プロセスの一部を自動化しました。

- Agent Merge と merge lifecycle の自動化について学びました。
- feature 全体の変更と検証結果を確認しました。
- フィルタリングの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR が merge されたことを確認しました。

次は、コンテキスト、モデル、共有、任意の cloud delegation に役立つ [Copilot CLI の slash command][next-lesson] を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI の command reference][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
