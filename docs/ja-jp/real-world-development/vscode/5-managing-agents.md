---
title: "演習 5 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agent][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、codebase を調べ、変更を提案して file を編集し、command を実行します。VS Code の Copilot Chat では tool call と file 編集をリアルタイムに確認できます。diff を確認し、変更ごとに採用または取り消し、editor から離れずに follow-up prompt で作業を調整できます。

この演習では、次のことを行います。

- accessibility agent の作業をリアルタイムに監視します。
- 提案された file 編集をレビューして採用します。
- 作業中の agent に指示を出し、high-contrast に加えてライト モードの toggle を追加します。

## シナリオ

[演習 4][previous-lesson] で使った accessibility custom agent は high-contrast mode を実装中です。作業中にデザイン チームから、既定の theme が暗すぎると感じるユーザー向けにライト モードの toggle も追加したいという要望がありました。新しい会話を始めず、既存の session に追加の指示を出します。

## Copilot の進捗を監視する

Copilot Chat view には、agent が調べる file、実行する command、提案する編集が順番に表示されます。各 file の編集は diff と **Keep** / **Undo** control とともに chat に表示されます。

1. 演習 4 で使った Copilot Chat view に戻ります。
2. agent の作業中に chat をスクロールし、tool call を確認します。file の読み取り、編集、実行許可を求める terminal command などが表示されます。
3. agent が file の編集を提案すると、diff が表示されます。
    - 変更を採用するには **Keep** を選択します。
    - 変更を取り消し、agent に別の方法を試させるには **Undo** を選択します。
4. Chat 上部の **Files changed** を開き、この session で agent が変更した file 全体を確認することもできます。

> [!NOTE]
> terminal command の実行など、tool call の許可を求められると agent は停止し、**Allow** prompt を表示します。許可する前に command を確認してください。

5. agent が high-contrast mode を実装し終えるまで待ちます。最後に変更の概要が表示されます。

## Agent にライト モードも追加してもらう

High-contrast mode が追加されたら、同じ会話でライト モードの toggle も実装します。同じ chat session を続けるため、agent は変更済み component、style、local storage の使い方などの context を引き継ぎます。

1. Copilot Chat の入力欄に、次の follow-up prompt を送ります。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent は既存の変更を確認し、ライト モードの追加を提案します。
3. 追加された各編集を確認し、**Keep** または **Undo** を選択します。
4. toggle UI の変更など、希望と異なる方向に進んだ場合は、chat 入力欄の横にある **Stop** button で停止し、明確な follow-up message を送ります。

> [!TIP]
> 進行中の session に指示を追加すると、最初からやり直すより早く変更できます。「selector を重複させず CSS variable を使う」などの調整、「3 つ目の toggle を作らず既存の設定 panel に追加する」などの修正、「両方の toggle に keyboard shortcut を追加する」などの範囲拡大を prompt で依頼できます。

## 変更内容をレビューする

commit する前に agent が変更した file をすべて確認します。

1. VS Code で **Source Control** view を開きます。
2. 変更された file の一覧をレビューします。Astro component、style、関連 test などが含まれます。
3. 変更した file の diff をいくつか開き、custom agent が指示した accessibility pattern が反映されていることを確認します。ARIA attribute、keyboard navigation、semantic HTML、local storage による設定の保持などを確認します。
4. 問題がなければ Source Control panel から変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode を使い、進行中の session を監視して指示を出しました。file 編集を確認して採用または取り消し、context を保ったまま follow-up prompt で作業を拡張しました。

- agent の作業をリアルタイムに監視しました。
- file 編集を個別に採用または取り消しました。
- session の途中で追加の prompt を送り、作業の方向を調整しました。

[次のレッスン][next-lesson]では accessibility 機能を pull request として公開し、この lab で作成した local custom agent の変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の利用][agent-mode]

---

| [← 前のレッスン: Custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
