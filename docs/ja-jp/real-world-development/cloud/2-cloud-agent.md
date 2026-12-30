---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instruction][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行します。作業が完了すると、人がレビューできる draft PR を作成します。時間のかかる作業を任せることで、開発者はより大きな課題に集中できます。

Copilot cloud agent では、次の内容を確認します。

- コード生成環境のカスタマイズ。
- 操作を安全に行う方法。
- issue の範囲を明確に定める重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを構築した委託先がドキュメントを残しておらず、コードの説明がほとんどありません。まず、アプリケーションのすべての exported function に TSDoc の doc comment を追加します。

デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示します。まずは受け入れテストで UX を確認できる程度の実装を希望しています。この作業は現在ブロッカーですが、ほかに優先度の高い issue があります。

どちらも、優先度が下がりやすい作業の例です。Copilot cloud agent に割り当てれば、非同期に作業している間、開発者は別のタスクに集中できます。あとで戻って、作業をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人の開発者と同様にバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当て][assign-issue]ます。割り当てると Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を開始します。作業中も完了後もセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 明確な指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業でも、詳細を確認すると複雑なことがあります。[Copilot cloud agent に依頼する作業の範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、改善します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instruction

前の演習では custom instruction とその役割を確認しました。custom instruction の演習を終えていれば `.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、この機会にざっと見てみましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction file を読み取り専用で確認し、あとでその効果を見つけられるようにします。

GitHub Web UI または起動中の codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc の doc comment に関するルールを確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てると、これらの instruction file から TSDoc の doc comment、TypeScript の規約、コメント ヘッダーが反映されます。後の演習で PR をレビューするときに確認します。

## このリポジトリの custom instruction

前の演習では custom instruction とその役割を確認しました。custom-instructions の実習を終えていれば `.github/copilot-instructions.md` の動作を確認しています。まだの場合は、この機会に簡単に確認しましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction file を読み取り専用で確認し、あとでその効果を見つけられるようにします。

GitHub Web UI または起動中の codespace で、次の file を開きます。

- `.github/copilot-instructions.md` - **Code standards** section、特に TypeScript の規約と TSDoc doc comment の期待事項を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` に適用されます。

次の section で `Code lacks documentation` issue を cloud agent に割り当てる際、これらの instruction file から TSDoc doc comment、TypeScript の規約、comment header が反映されます。後の演習で PR をレビューするときに確認します。

## Copilot cloud agent の開発環境を設定する

コードを作成する際は、通常、環境のセットアップが必要です。タスクを Copilot に割り当てる場合も同様です。Copilot はソフトウェア エンジニアのように作業します。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` に設定する [専用の setup workflow][setup-workflow] を使うと、作業開始前に必要な開発ツールと依存関係をインストールできます。このラボ用の workflow はあらかじめ設定されています。Node.js、プロジェクトの依存関係、end-to-end test 用のブラウザー、単一 Astro app 用に移行・seed 済みの SQLite database を用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" tab から setup step を test できます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の step に必要な最小限の permission を設定します。Copilot の操作には専用 token が使われます。
    permissions:
      # 依存関係の install などのため setup step で repository を clone する場合は `contents: read` permission が必要です。clone しない場合は step の完了後に Copilot が自動で clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app の setup - Node.js (app 全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test で利用するデータを local SQLite database に migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と似ていますが、重要な点が 2 つあります。

- `copilot-setup-steps` という 1 つの job があり、Copilot が pull request の作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` が設定されているため、リポジトリの **Actions** タブから手動で実行できます。Copilot の作業を待たずに workflow の成功を確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、情報が古かったり、そもそも存在しなかったりするプロジェクトもあります。こうした技術的負債を放置すると生産性が低下し、コードの保守や新しい開発者の参加が難しくなります。Copilot はドキュメント作成にも役立つため、cloud agent に依頼します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

  ![Copilot の割り当て内容を確認する](../../../_images/ex4-assign-copilot-details.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo list を作成します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。前述の workflow を使った環境の作成、プロジェクトの分析、問題を解決する方法の検討を行っています。

13. todo list と、これから実行する作業を確認します。
14. pull request のタイムラインを下へスクロールし、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ブラウザーを更新してください。

16. 実行中のセッションを確認します。Copilot がコードを調査して状況を把握し、計画を考え、コードを作成する様子を確認できます。

完了まで数分かかります。cloud agent の主な利点は、開発者が別の作業に取り組めるよう、タスクを非同期で処理できることです。もう 1 つのタスクも Copilot cloud agent に割り当て、その間にアプリケーションの機能を実装する作業を始めましょう。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent では、作業を分けられます。デザイン チーム向けの関連ゲーム表示に長い時間がかからないとしても、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことを確認できます。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組み始めました。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常時監視する必要はありません。完了後にレビューできます。それでは、custom agent の作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。issue を割り当てると Copilot が非同期に作業します。技術的負債の解消、新機能の作成、別の framework へのコード移行などを依頼できます。

次の内容を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- issue の範囲を明確に定める。
- issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業している間に、custom agent の作成と利用に進みます。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。前のモジュールで確認した custom instruction も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
