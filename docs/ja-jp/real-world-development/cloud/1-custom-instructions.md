---
title: "演習 1 - Custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、コンテキストを利用できるようにします。[Instruction file][instruction-files] を使うと、何をしてほしいかだけでなく、どのように作業してほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更の前後で prompt を比較しません。Copilot cloud agent は GitHub issue を非同期に処理するため、その影響をリアルタイムで並べて示すのは困難です。cloud agent が作成する pull request を後の演習でレビューする際に、instruction file の効果を確認します。

## Instruction file

### シナリオ

Tailspin Toys には開発作業に関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには必ず unit test を用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc の doc comment を使って、コードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

Instruction file を使い、これらのプラクティスに沿って Copilot が作業できるよう情報を提供します。

### Custom instruction

Custom instruction では、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解しやすくします。好みのコーディング規約、ライブラリ、追加したいコメントの種類などを指定でき、より適切な提案やコード スニペットを得るのに役立ちます。リポジトリ全体、または特定のファイル種別に適用する instruction を作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティス、全体に適用するガイダンスなど、プロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用するガイドラインです。TypeScript や Astro などの言語別ガイドライン、UI component や unit test を作成する手順などを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file がコード生成に使われるのは Copilot Chat のみです。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの形式の instruction file][custom-instructions-support] もサポートしています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成に関する詳しい説明はこのワークショップの範囲外ですが、サンプル プロジェクトの例から、代表的な方法を確認できます。

- `copilot-instructions.md` では、開発するものの説明、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルの内容を扱います。
- `*.instructions.md` では、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関するガイドラインを扱います。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を記載します。

Instruction file の作成にも AI の使い方にも、唯一の正解はありません。実際に試し、プロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file を用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction file を生成させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で方法は異なります。必要な場合は、使用している環境のレッスンで説明します。
>
> template や出発点を探す場合は、instruction file、custom agent、その他のリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターか GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスも確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、test などの instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` を確認します。これは repo root からの glob で、たとえば `**/*.test.ts` に一致する TypeScript test file に instruction が適用されます。
5. このプロジェクトで unit test を作成するための instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認します。`unit-tests.instructions.md` などの instruction file や、プロジェクト内のファイルへのリンクがあります。大きな instruction を小さな再利用可能なファイルに分け、Copilot に例を示せます。ここに記載されたパスは repo root ではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内のドキュメントはまだ必要とされていません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## リポジトリの標準を追加する

コードに TSDoc の doc comment とファイル レベルのコメント ヘッダーを追加する、プロジェクト全体のルールを設定します。後の演習で issue を割り当てると、cloud agent がこのルールを参照します。

作業用のブランチを作成します。cloud agent は issue の対象ブランチから instruction を読み取りますが、変更を分けて commit します。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるファイルです。コーディング標準を明記して、提案の質を高めます。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。既存の標準は記載されていますが、コード内のドキュメントについてのルールはありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction は `.github/copilot-instructions.md` にリポジトリ全体向けに記述する方法と、`*.instructions.md` に言語やファイル種別ごとに記述する方法があります。今回のようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## Instruction の変更を commit、push、merge する

cloud agent は issue の対象ブランチにある instruction file を読み込みます。次の演習では Copilot に `main` からブランチを作成させるため、instruction の変更を `main` に反映してください。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成し、merge します。次の演習で issue を割り当てると、cloud agent はこの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接 commit できます。ブランチを使う手順は、実際のプロジェクトの進め方に近づけるために用意しています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りのハーネスで cloud agent が作成する pull request を確認し、この標準が使われていることを確認します。

次は、[Copilot cloud agent に最初の issue を割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [Custom instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot の custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
