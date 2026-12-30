---
title: "レッスン 4 - Custom instruction で Copilot を導く"
description: "リポジトリ instruction を確認し、ドキュメント標準を追加してフィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法で進める必要があるタスクでは、Copilot がそのガイダンスを参照できるようにします。[Instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリングを作成したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instruction とパス単位の instruction file が agent に適用される方法を確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。

- コメントはコードの繰り返しではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の exported function は、目的、parameter、戻り値を TSDoc/JSDoc で説明します。inject 可能な `db` argument がある場合はそれも説明します。
- 再利用可能な Astro component は `Props` contract を説明します。関連するコードの変更時にはコメントを最新状態に保ちます。
- 既存の formatting と lint のガイダンスを維持します。

Instruction file を使い、これらの開発プラクティスに沿って Copilot が作業できるようにします。

## Instruction file

Custom instruction では、コーディング スタイルや要件を理解できるよう、Copilot にコンテキストと設定を渡します。好みのコーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体、または特定の file type 向けに設定できます。

Instruction file は次の 2 種類です。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**の依頼に適用されます。多くの依頼に関係する project レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、file type、タスクに関するガイドラインを記載します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの形式の instruction file][custom-instructions-support] もサポートしています。

### Instruction file を管理するためのベスト プラクティス

このワークショップでは作成方法の詳細は扱いませんが、サンプル project の例から基本を確認できます。

- `copilot-instructions.md` は、開発するものの説明、project の構造、全体的な coding standard など project 全体の内容に使います。
- `*.instructions.md` は、unit test、Astro component、data layer など file type や個別のタスクに関する instruction に使います。
- 明確な自然言語で指示し、コードの良い例と悪い例を示します。

Instruction file と AI の使い方に、唯一の正解はありません。プロジェクトに合う方法が見つかるまで試して改善します。

> [!TIP]
> GitHub Copilot を使う project では、instruction file を充実させましょう。この project には [UI 更新][ui-instructions] や [Astro][astro-instructions] など、さまざまな作業向けの file があります。
>
> Copilot に instruction file の生成を依頼することもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、環境によって方法が異なります。必要な場合は、各環境のレッスンで紹介します。
>
> template や出発点を探す場合は、instruction file や custom agent などのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

## このプロジェクトの custom instruction file を確認する

starter project に含まれる instruction file を変更前に確認し、影響を見てみましょう。

1. Codespace に戻ります。
2. Codespaces editor で `.github/copilot-instructions.md` を開きます（ターミナルではありません）。
3. project の説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリに対する Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` folder を開き、Astro、Drizzle data layer、test などの file を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。ここでは instruction の対象となる file を glob で指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や project 内の既存 file への link を確認します。これにより大きな instruction を小さく再利用しやすい file に分け、Copilot に参照先を示せます。

## チームのガイダンスに合わせて instruction file を更新する

現在の file はよい出発点ですが、TypeScript に新しく追加する code に TSDoc comment がありません。`copilot-instructions.md` の **Code formatting guidance** セクション（35 行目付近）を探し、最後の箇条書きに次を追加します。

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

file は自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時に repository instruction を読み込みます。instruction の変更後、filtering の会話を終了して再開し、feature のコンテキストを保ったまま新しいガイダンスを読み込ませます。

1. filtering の会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで、`game-filters-cli` branch に切り替えてから保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

3. prompt が表示された場合は filtering の会話を選択し、`game-filters-cli` branch が checkout 済みであることを確認します。
4. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. `/diff` を入力し、変更された TypeScript file を確認します。新しい TSDoc comment が追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が custom instruction を読み取る方法を確認し、新しい標準を feature に適用しました。

- repository instruction とパス指定 instruction file が agent に適用される方法を確認しました。
- coding standard に従うよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行][next-lesson]し、lint と test を一貫して実行します。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [Custom instruction のサポート][custom-instructions-support]
- [Custom instruction の作成に関するベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
