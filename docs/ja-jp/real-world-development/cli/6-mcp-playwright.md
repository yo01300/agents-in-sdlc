---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスとの連携、Copilot で利用する自動化など、ソフトウェア開発には多くの作業があります。MCP server を使うと、Copilot CLI に組み込まれている機能以外のツールやサービスも利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での使い方を確認します。
- まだ使用できない場合は Playwright MCP server を追加します。
- agent にブラウザーを操作させ、フィルタリング機能を確認します。

## シナリオ

Unit test と end-to-end test は重要ですが、UI の更新を検証するには、実際に UI を操作する必要があります。ユーザーと同じように Web サイトを使えるよう Copilot に許可すると、変更が想定どおりに動作するか確認し、自動化に対する信頼を高められます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部のツールやサービスと通信するための仕組みです。MCP を使うと、AI agent は外部のツールやサービスとリアルタイムにやり取りし、最新情報にアクセスしたり、ユーザーに代わって操作を実行したりできます。

ツールやリソースには、AI agent と外部サービスをつなぐ MCP server を通じてアクセスします。それぞれの MCP server が、AI agent から利用できるツールとリソースのセットを提供します。

よく使われている MCP server の例です。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を提供します。

ほかにもさまざまな MCP server があります。GitHub は、エコシステム内で MCP の発見や貢献を促進するために [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server は、プロジェクト内のほかの依存関係と同様に扱ってください。利用する前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討してください。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、Copilot がユーザーと同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Playwright MCP がすでに Copilot CLI で設定済みの場合は、このセットアップを飛ばして次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次の command を入力し、MCP server の追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力して <kbd>Tab</kbd> を押します。
4. server type が **STDIO** であることを確認し、<kbd>Enter</kbd>、次に <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

これまでは機能が想定どおり動作することを手動で確認しました。今度は Copilot で利用できる Playwright MCP server を使って、同じ確認を行います。

1. 次の prompt を使い、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常は MCP server の使用を明示しなくても、Copilot が自動的に判断します。ここでは使う server がわかっているため、指定すると結果が安定し、token の節約にもなります。

2. Copilot がブラウザーで機能を確認する手順を実行する様子を見ます。
3. 報告を読み、すべて想定どおりに動作することを確認します。

Copilot は server を起動し、Playwright で Web サイトを操作してから server を停止し、結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を確認しました。

- Model Context Protocol (MCP) と Copilot CLI での使い方を学びました。
- まだ利用できない場合は Playwright MCP server を追加しました。
- agent にブラウザーを操作させ、フィルタリング機能を確認しました。

次は、skill とブラウザー ツールを組み合わせる [QA custom agent を作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
