---
title: "演習 3 - Custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや領域に合わせて、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルで agent を定義し、対象の作業を効果的に進めるための具体的な指示、ベスト プラクティス、コーディング パターン、専門知識を Copilot に与えます。チームの知識を再利用できる agent として共有できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディングに従うセキュリティ agent、一貫した test pattern を保つ testing agent などです。

Custom agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、その agent の動作、専門性、指示を記述する Markdown prompt が必要です。

### Custom agent と agent skill の比較

Custom agent と [agent skill][agent-skills-concept] には共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。簡潔に言えば、**custom agent** は作業者で、**skill** はツールです。

Custom agent には専用の context window があり、skill（場合によってはほかの agent）を組み合わせて作業を進めます。このラボでは、アクセシビリティ custom agent がガイドラインに沿ってサイトをレビューして更新します。その作業の一部として、pull request ワークフローや test の実行・管理に使う skill を呼び出すこともできます。

> [!NOTE]
> Custom agent の作成に唯一の正解はありません。AI を使うほかの場面と同様に、環境やシナリオに合わせてテストと改善を繰り返してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

このレッスンでは、次のことを行います。

- custom agent の定義方法を確認します。
- custom agent にタスクを割り当てます。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のフィードバックでは、現在のダーク テーマは文字と背景のコントラストが足りず、読みにくいという意見が寄せられました。このアクセシビリティ上の課題に対応するため、ユーザーが切り替えられるハイ コントラスト モードをデザイン チームが求めています。

アクセシビリティは重要なので、この機能をできるだけ早く実装します。custom agent を使って機能を生成しましょう。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに用意されています。Copilot をどのように導くか理解するため、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は custom agent に必須です。

3. 続くセクションを確認します。次の内容が記載されています。
   - アクセシブルな Web サイトのコード生成に関する主な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題と避けるべきこと。

## Issue を作成して割り当てる

Mission control は、環境内のすべての agent を管理する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を与えられます。まず、ハイ コントラスト モードの作成を Copilot に依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

    ![custom agent と accessibility が選択された Copilot cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた GitHub Copilot の専門 AI アシスタントである [custom agent][custom-agents] を確認しました。チームの専門知識や標準を再利用できる agent にまとめることで、Copilot が作業をより効果的に進められます。

このレッスンでは、次の内容を確認しました。

- custom agent の定義方法。
- タスクを custom agent に割り当てる方法。

Copilot がハイ コントラスト モードを実装している間に、[agents page で agent セッションを監視し、指示を出す][next-lesson]方法を確認しましょう。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使用する準備][org-custom-agents]
- [Enterprise で custom agent を使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
