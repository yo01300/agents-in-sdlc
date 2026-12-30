---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動 check を実行し、Playwright MCP でブラウザー上のフィルタリングを確認しました。これらの機能を、明確な QA プロセスを持つ custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な品質保証 profile を作成して確認します。
- QA agent を選び、フィルタリング issue に対する結果をレビューします。

## シナリオ

Tailspin Toys では、pull request (PR) を作成する前に、要件、コード品質、自動 check、test coverage、ブラウザー上の動作を一貫して確認したいと考えています。Custom agent に QA プロセスを担当させ、再利用できるレポートを作成します。

## Custom agent とは

Custom agent は、Markdown profile で定義する Copilot の専門的な役割です。profile には agent の目的、instruction、使用できる tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ役割があります。リポジトリの instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行できる check をまとめ、Playwright MCP はブラウザー tool を提供します。QA profile はこれらをどう使い、要件を評価して結果を報告するか Copilot に伝えます。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

feature PR を開く前に、再利用可能な QA profile の作成を Copilot に依頼します。profile には QA が実行する check と守るべき範囲の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. Default agent に、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

新しい agent を使用する前に、想定した QA workflow と制約を Copilot が正しく取り込んだことを確認します。まだ検証だけを行いたい段階で、agent が feature を変更してしまうのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、指定すると agent の表示名がわかりやすくなります。
3. instruction を読み、QA が要件を確認し、リポジトリの instruction に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードを変更する前に確認を求め、変更を commit したり pull request を作成したりしないことを確認します。
5. 責務や制約が欠けている場合は、次に進む前に Default agent に修正を依頼します。

## Issue を基に QA を実行する

Copilot CLI は会話の開始時に project agent を読み込みます。profile を作成した後、同じフィルタリングの会話を再開し、QA を選択します。これにより、issue と計画の内容を引き続き参照できます。

1. 次の prompt を使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成した直後の agent は、利用可能な一覧に表示されないことがあります。上記 command で有効化できます。

2. 次の prompt で QA agent に feature のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、結果のレポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割を workflow に加え、その作業をレビューしました。

- custom agent が instruction、skill、MCP tool と連携する方法を確認しました。
- 再利用可能な品質保証 profile を作成してレビューしました。
- QA agent を選び、フィルタリング issue に対する結果を確認しました。

実装、skill の更新、QA profile、test、検証レポートが揃いました。次は、これらを [feature PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
