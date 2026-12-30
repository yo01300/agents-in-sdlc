---
title: "演習 3 - Playwright MCP server で機能を test する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agent →][next-lesson]

Agent mode で filtering 機能を作成しました。pull request を開く前に、ブラウザーで実際に動作することを確認します。自分で app を操作する代わりに **Playwright MCP server** を接続し、Copilot に実際の browser を操作して機能を test してもらいます。そのあと branch を公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が Copilot の tool を拡張する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot に browser 上で filtering feature を手動 test してもらいます。
- branch を公開し、filtering 作業の pull request を作成します。

## Model Context Protocol (MCP) とは

Agent mode は、editor の外にある tool を使えると、さらに便利になります。Copilot が外部 tool や service と通信する標準的な方法が Model Context Protocol (MCP) です。

![agent mode の内部構成と context、LLM、MCP server や VS Code extension が提供する tool とのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent は外部 tool や service と通信し、最新情報（resource）にアクセスしたり、ユーザーに代わって操作（tool）を実行したりできます。

AI agent は、外部 tool や service との間をつなぐ MCP server を通じて tool と resource にアクセスします。MCP server は、既存 API や NPM package などのローカル tool と AI agent の通信を管理します。各 server は、agent が使える別々の tool と resource の集合を表します。

広く使われている MCP server の例です。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository、issue、pull request を管理する API にアクセスできます。repository の作成と更新、issue や pull request の管理を agent が実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright による browser 自動化機能を提供します。Web page の移動、form の入力、button の選択などを agent が実行できます。

ほかにもさまざまな tool や resource を提供する MCP server があります。GitHub は、発見や ecosystem への貢献を促進するため [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP server をほかの project dependency と同様に扱ってください。利用前に source code を慎重に確認し、公開元を検証し、セキュリティへの影響を検討します。信頼できる server のみを使い、機密 resource や操作への access には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` file で、この VS Code workspace で利用する MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` server が設定済みであることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` entry は project template に含まれています。そのため、前の演習で Copilot が issue backlog を読み取れました。[Remote GitHub MCP server][remote-github-mcp-server] を使うため、ローカルへの install は不要です。VS Code は HTTP で接続し、Copilot が初めて tool を使うときに GitHub 認証を行います。

## Playwright MCP server を追加する

2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は Copilot が操作できる browser を提供します。

1. `.vscode/mcp.json` の `github` と同じ階層に `playwright` entry を追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. file を保存します。

`github` は remote server ですが、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は browser を画面表示なしで実行します。デスクトップ環境のない codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys は end-to-end test に Playwright を使うため、必要な browser は通常すでにインストールされています。Copilot が browser がないと報告した場合は、`npx playwright install chromium` を実行してから再試行します。

## Server を起動して信頼する

VS Code は MCP server を**必要に応じて**起動します。Copilot が初めて tool を必要としたときに server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上に表示される **Start** action を選択し、server を起動します。設定が正しいことを確認できます。
2. VS Code から server を信頼するか聞かれたら、設定を確認し、起動を許可するため信頼を選択します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が tool を初めて使うときに VS Code が起動し、信頼確認を表示します。

## Filtering feature を test する

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際の browser を提供します。自分で app を操作しなくても、agent が page を開き、移動して filter を適用し、結果を読み取って要約します。会話を離れずに動作を確認できます。

Playwright MCP server は screenshot ではなく、page の [accessibility tree][playwright-mcp-server] を使います。agent は button、link、list item など、支援技術と同様に構造化され label 付けされた要素を調べます。そのため、機能確認と簡単な accessibility check を一緒に行えます。

server を接続して app を起動したら、作成した filtering feature を次の prompt で試します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を使って browser を起動し、各手順を実行して結果を報告します。issue の受け入れ条件に照らして報告を確認してください。問題があれば、follow-up question を送るか、PR を作成する前に code を修正するよう依頼します。

> [!NOTE]
> test の実行中は app が `http://localhost:4321` で動作している必要があります。dev server を停止している場合は、prompt を送る前に起動します。Copilot が Playwright MCP server を初めて使う際、browser をダウンロードすることがあります。browser がないと報告された場合は `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Branch を公開して pull request を作成する

feature が動作することを確認したので、チームのレビュー用に PR を作成します。まず `filtering-vscode` branch を公開します。

1. Codespace の **Source Control** panel を開き、Copilot が変更した file を確認します。
2. **+** icon を選択して変更を stage します。
3. **Sparkle** button を使って commit message を生成します。

   ![Copilot の変更が表示された Source Control panel](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して branch を repository に push します。

## Pull request を作成する

github.com や GitHub command-line interface (CLI) など、PR の作成方法はいくつかあります。GitHub Copilot に関連 issue の検索と関連付けを依頼しましょう。

1. Copilot Chat panel を開き、**New Chat** を選択して新しい session を開始します。
2. GitHub tool を使えるよう、agents dropdown で **Agent** が選択されていることを確認します。
3. 次の prompt で PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報の取得や操作を Copilot に許可するため、必要に応じて **Continue** を選択します。GitHub tool の初回使用時に認証を求められた場合は、表示される手順に従います。
5. Copilot が issue を検索し、適切なものを見つけて PR を作成したことを確認します。
6. Copilot が作成した link を選択して PR を確認します。まだ**merge しないでください**。

## まとめと次のステップ

- Model Context Protocol (MCP) と MCP server が Copilot の tool を拡張する方法を学びました。
- Playwright MCP server を workspace に追加しました。
- feature を公開する前に browser で手動 test しました。
- branch を公開し、filtering の pull request を作成しました。

MCP server を使って feature を test しました。Copilot を拡張する方法は MCP だけではありません。次は、accessibility review などの作業を効率化する [custom agent][next-lesson] を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
