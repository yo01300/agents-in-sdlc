---
title: "演習 4 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発 workflow の特定の task や領域に合わせて、専門的な AI assistant を作成できます。repository の `.github/agents` folder 内の Markdown file で agent を定義し、特定の作業を効果的に進めるための instruction、best practice、coding pattern、専門知識を Copilot に提供できます。チームの専門知識を再利用可能な agent にできます。たとえば、[WCAG][wcag] 準拠を確認する accessibility agent、安全な coding practice に従う security agent、一貫した test pattern を保つ testing agent などです。

Custom agent は project の `.github/agents` folder またはユーザー共通の `~/.copilot/agents` にある Markdown file で定義します。各 file には少なくとも `name` と `description` を含む YAML frontmatter と、その agent の動作、専門性、instruction を記載する Markdown prompt が必要です。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept] はどちらも主に Markdown file で定義され、AI が作業する方法を伝えます。わかりやすく言うと、**custom agent** は作業者で、**skill** は tool です。

Custom agent は専用の context window を持ち、skill やほかの agent を組み合わせて作業を進めます。この lab では accessibility custom agent が guideline に沿って site を review し、更新します。その作業に pull request workflow や test の実行・管理を行う skill を使うこともできます。

> [!NOTE]
> Custom agent の作成に唯一の「正解」はありません。AI のほかの利用と同じように、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング platform を利用しやすくしたいと考えています。最近の feedback では、現在の dark theme は文字と背景の contrast が不十分で読みにくいという指摘がありました。この accessibility の課題に対応するため、ユーザーが切り替えられる high-contrast mode を実装します。

この演習では次のことを行います。

- 既存の accessibility custom agent を確認します。
- Copilot Chat で accessibility agent を使って high-contrast mode を実装します。

## Accessibility custom agent を確認する

Accessibility 用の custom agent はすでに作成されています。Copilot を導く内容を確認しましょう。

Codespace に戻り、accessibility 用の作業を分けるため、`main` から新しい branch を作成します。Exercise 3 の filtering PR とは別にします。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field がある YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は custom agent に必須です。

3. 続く section を確認し、次の内容を読みます。
   - accessibility に配慮した Web site の code を生成する際の主な責務。
   - accessibility の best practice。
   - HTML、CSS、JavaScript の code 例。
   - よくある問題と避けるべきこと。

## Copilot Chat で custom agent を使う

VS Code は `.github/agents` 内に定義された custom agent を Copilot Chat view 下部の agents dropdown に表示します。custom agent を選択すると、その agent 専用の instruction と tool を使う会話になります。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。mode と model は演習ごとに異なります。必要な場合は各手順で説明します。

1. Chat view の agents dropdown で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat view 下部の agents dropdown を選択します（既定では **default** が active agent です）。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次の prompt を accessibility agent に送ります。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat は codebase を調べ、変更を提案して file に適用します。各編集は file path と diff とともに chat に表示されます。
6. agent が変更した file を確認できる **Files changed** の表示が更新されます。

> [!NOTE]
> 作業には数分かかることがあります。Copilot は Astro component、CSS、関連 test などの既存 file を変更します。

次の演習では、作業中の会話を確認して追加の指示を出します。

## まとめと次のステップ

このレッスンでは、特定の task や領域に合わせた GitHub Copilot の専門 AI assistant である [custom agent][custom-agents] を確認しました。チームの専門知識や標準を再利用可能な agent にし、Copilot の作業を導けます。

- custom agent の定義方法を確認しました。
- Copilot Chat の agent mode で custom agent を使いました。

次は、agent の作業を[監視して指示を出し][next-lesson]ます。変更を確認し、同じ session にライト モードの toggle を追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で feature を test する][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
