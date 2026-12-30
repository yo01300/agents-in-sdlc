---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリ更新でも、複数の file の変更や test 実行が必要になる場合があります。必要な file を探し、変更し、test を実行し、問題を debug して、見落とした file を修正する作業を繰り返します。

Copilot Agent Mode を使うと、IDE の中でより自律的に作業できます。開発者と同様に project の構造を確認し、必要な変更を行い、test などの task を実行し、見つかった問題を自動的に修正します。このレッスンでは、Agent Mode で新機能を追加します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。Agent mode は IDE 内で動作し、短い feedback loop と対話を可能にします。Cloud agent はチームの一員のように非同期で作業し、issue と pull request を通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode で project を調べ、関連 file を見つけ、複数 file にわたる変更を行う方法。
- UI と data layer にまたがる新機能を実装する方法。
- codebase に merge する前に、Copilot Agent Mode が生成した変更と test をレビューする方法。

## シナリオ

ゲーム一覧が増えてきたため、カテゴリと publisher による絞り込みを追加します。前の演習では publishers helper を作成しました。ここでは Copilot Agent Mode で data layer、UI、test の残りを完成させます。

## Tailspin Toys website を起動する

変更を加える前に、現在の機能を確認します。Tailspin Toys は developer をテーマにしたボードゲームのクラウドファンディング platform です。単一の Astro app で、build 時に page を static HTML として render します。page は frontmatter から Drizzle ORM を通じてローカル SQLite database を直接 query します。別の backend API や client-side UI framework はありません。再利用可能な data-access helper は `src/lib/` にあり、interactivity は標準 DOM API を使った小さな scope の Astro `<script>` で追加します。

### Website を起動する

`npm run dev` task で Astro dev server を起動できます。

1. 前の演習のあと `main` に戻っている Codespace に戻ります。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して terminal を開きます。
3. filtering 用の branch を作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次の command で website を起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の起動後、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開く dialog が表示された場合は、**x** を選択して閉じます。

5. terminal に表示された `http://localhost:4321` の URL を <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択します。

> [!NOTE]
> Codespace terminal で localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。これは Web server を実行する codespace への private tunnel です。

### Website を確認する

Website の主な機能は次のとおりです。

- **Home Page**: ボードゲームの一覧、title、image、説明を表示します。
- **Game Details Page**: ゲームを選択すると、title、説明、publisher、category などの詳細を表示します。

## Copilot で backlog を確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。mode と model は演習ごとに異なります。必要な場合は各手順で説明します。

最初の website は動作していますが、新しい機能を追加したいところです。template から project を作成したときに issue backlog も自動的に追加されています。GitHub Copilot に内容を確認してもらいましょう。

1. Chat view の agents dropdown で **Agent** を選択します。Agent は複数 file の変更を計画・実装し、terminal command を実行して tool を呼び出します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能な model の一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> この workshop の作成者が特定の model を推奨する意図はありません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。LLM は確率的に動作するため、提案が異なる場合があります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot は別の MCP command を使うことがありますが、task は完了できるはずです。

3. 次の prompt を Copilot に送信して、issue backlog を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue 一覧を取得する command の実行を許可するため **Continue** を選択します。
5. Copilot が生成した issue 一覧を確認します。

Copilot がユーザーに最も役立つと考えた順に issue を優先順位付けしたことを確認します。

## Instruction file をレビューする

コード生成を開始する前に、Copilot に context を提供する instruction file を確認します。Website の機能追加に関するガイダンスを含む [user interface (UI) instruction][ui-instructions] を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関するガイダンスを確認します。アーキテクチャの概要、component の設計、test 可能性、accessibility の原則、Astro、Tailwind CSS、Drizzle などの file 別 instruction への link が含まれます。

> [!TIP]
> Instruction file からほかの instruction file や project 内の file を参照できます。path は instruction file の場所からの相対 path です。これにより再利用しやすくなり、複雑な instruction を小さく分け、例や template を示せます。

## Filtering 機能を実装する

Filtering を完成するには、少なくとも次の 3 つを更新します。

- data layer (`src/lib/`) に残りの filtering logic を追加または調整する。
- filtering の動作を test する file を追加または更新する。
- ゲーム一覧 page に filtering UI を追加する。

codebase に merge する前に test を実行して成功させます。Copilot Agent Mode に依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** を選択し、instruction file を追加します。

   ![UI instruction file を選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat view の agents dropdown で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. model が **Claude Sonnet 4.5** のままであることを確認します。
5. backlog の関連 issue に基づいて機能を実装するよう、次の prompt を送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が project を確認し、data-layer helper、UI、test を探して変更し、test を実行する様子を見ます。

   ![Copilot が project file を調べている様子](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は project の調査、file の更新、test 実行など複数の作業を行います。task や codebase によって数分かかることがあります。作業中に editor へ **Keep** と **Undo** が表示される場合があります。作業が完了するとすべての変更に対して選べるようになるため、処理中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択し、test を実行します。

   ![test 実行の確認 dialog](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり test が失敗したりすることがあります。Copilot は code generation と test を繰り返し、error が見つからなくなるまで続けます。

   ![Copilot Agent Mode の完了した Chat session](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成された code に問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成した code は、必ずレビューしてください。

10. Website を開いている browser に戻り、新機能を試します。
11. 動作と code を確認したら、Copilot Chat window で **Keep** を選択します。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys website に機能を追加しました。

- UI と data layer にわたる機能を実装しました。
- project を調べて関連 file を見つけ、調整された変更を行う方法を確認しました。
- codebase に merge する前に、変更と test をレビューしました。

次は [Playwright MCP server で feature を test][next-lesson] し、pull request を作成します。

### 追加の演習 — ページ分割を実装する

ゲーム一覧が増えるとページ分割が必要になります。この演習で学んだことを使い、Copilot に実装を依頼します。

- 既存の instruction file を使うなど、project の best practice に従います。
- page size をユーザーに選ばせるか、固定にするかなど実装方法を決めます。
- 希望する実装に必要なガイダンスを prompt に含めます。
- Copilot に変更や context を伝えながら反復します。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
