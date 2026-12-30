---
title: "演習 1 - Custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で進める必要がある task や、Copilot に伝えておくべき背景情報がある場合は、コンテキストを使えるようにします。[Instruction file][instruction-files] は、コード生成の指針を伝える方法の 1 つです。

この演習では、次のことを行います。

- repository custom instruction と path-scoped instruction file を通じて、project 固有のコンテキスト、coding guideline、documentation standard が Copilot に伝わる方法を確認します。
- 既存の instruction のまま、filtering 用の最初の data slice（publishers helper）を作成します。
- `.github/copilot-instructions.md` に repository 全体の標準を追加します。
- 同じ prompt をもう一度実行し、生成コードが新しい標準に従うことを確認します。
- instruction の更新と filtering slice を `main` に commit し、次の演習から使えるようにします。

> [!CAUTION]
> 生成コードが、指定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習では instruction の更新後に、動作がどのように変化するかを見ることが目的です。生成結果の文字単位の一致を目指すものではありません。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。

- data layer には必ず unit test を用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc の doc comment を使って、コードに documentation を追加します。
- 各 file の先頭に、file の役割を説明するコメントを追加します。

Instruction file を使って、これらのプラクティスに沿うための情報を Copilot に提供します。

### Custom instruction

Custom instruction では、Copilot に context と希望を伝え、coding style や要件を理解しやすくします。coding convention、使用する library、追加するコメントの種類などを指定でき、より適切な提案や code snippet を得るのに役立ちます。repository 全体、または task 用に特定の file type へ適用できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は repository への**すべて**の依頼に適用されます。技術 stack、開発中のものの概要、best practice、全体に関わるガイダンスなど project level の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の task や file type に関する guideline を記載します。TypeScript や Astro などの言語、UI component や unit test などの task に利用できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat の code generation にのみ使われ、code completion や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository-level instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの形式の instruction file][custom-instructions-support] もサポートしています。

### Instruction file 管理の best practice

Instruction file の作成に関する詳細はこのワークショップの範囲外ですが、sample project にある例から基本を確認できます。

- `copilot-instructions.md` では、開発中のもの、project の構造、全体的な coding standard など project-wide な内容に集中します。
- `*.instructions.md` では、unit test、Astro component、data layer など file type や個別 task に関する指示を記載します。
- 自然な言葉で、明確なガイダンスと code の良い例・悪い例を示します。

Instruction file の作成にも AI の使い方にも唯一の正解はありません。試しながら project に合う方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使う各 project で、充実した instruction file を用意しましょう。この project には [UI 更新][ui-instructions] や [Astro][astro-instructions] などの task 用 file があります。
>
> Copilot に instruction file を生成させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、環境によって方法は異なります。必要な場合は、環境ごとのレッスンで案内します。
>
> template や出発点を探す場合は、instruction file、custom agent などのリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization

## このプロジェクトの custom instruction file を確認する

この repository に含まれる instruction file を確認します。中心となる `copilot-instructions.md` と、task ごとの `*.instructions.md` があります。editor または GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. project の説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開き、Astro、Drizzle data layer、test などの instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。これは repo root からの glob で、たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
5. この project で unit test を作成するための instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認し、`unit-tests.instructions.md` などの instruction file や project 内の既存 file への link を確認します。大きな instruction を小さな再利用可能な file に分け、Copilot に例を示せます。ここに記載された path は repo root ではなく instruction file からの相対 path です。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには coding standard が記載されていますが、コード内の documentation はまだ必要とされていません。次の手順で TSDoc の doc comment と file comment header のルールを追加します。

## 変更用 branch を作成する

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しい terminal を開きます。
3. 新しい branch を作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。mode と model は演習ごとに異なります。必要な場合は各手順で説明します。

Custom instruction の影響を確認するため、まず現在の instruction のまま prompt を送信し、次に instruction を更新して同じ prompt をもう一度送信します。

1. 前の演習の editor tab をすべて閉じ、Copilot が必要な context のみを読み込むようにします。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に示します。
3. Chat view の agents dropdown で **Agent** を選択します。

   ![Chat view の agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot は project を調べて code を更新します。helper file と test file の両方が変更されることがあります。
6. 提案された helper が `db` client を最初の argument として受け取る型付き関数で、publisher の型付き配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の data layer 規約によるものです。
7. 提案された code に TSDoc doc comment と file-level comment header が**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction 更新後に一貫性が改善されることがこの演習の目的です。

## Repository 全体の標準を追加する

`.github/copilot-instructions.md` は Copilot に project 全体の情報を伝える file です。coding standard を追加して、提案の質を高めます。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近の **Code formatting requirements** セクションを探します。coding standard は記載されていますが、コード内の documentation ルールはありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> instruction file は、全体向けの `.github/copilot-instructions.md` または言語、file type、task 向けの `*.instructions.md` に作成できます。今回のような project-wide な標準は repository-level file に記載します。

## 同じ prompt をもう一度実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して buffer をクリアします。
2. `src/lib/publishers.ts` を開き、対象 file を Copilot に示します。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメント block があることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された function に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しい project 標準を適用し、次の演習で使う code に反映できました。

## Instruction と branch を commit、push する

Instruction file も repository の asset と同様に source control で管理します。更新した instruction と helper を commit して push します。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しい terminal を開きます。
2. instruction と helper の変更を確認します。

   ```bash
   git status
   ```

3. instruction と Copilot が helper のために変更した file を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更（test など）が表示された場合は、それらの file も追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. branch を repository に push します。

   ```bash
   git push -u origin custom-instructions
   ```

## Pull request を作成して merge する

branch を push したので、バックログの documentation 標準に関する issue を pull request に関連付けます。GitHub tool がすでに project に接続されているため、Copilot に issue の検索、PR 作成、merge を依頼できます。

> [!NOTE]
> この演習では、Copilot に GitHub 上の操作を依頼します。project template では GitHub tool が workspace に接続済みです。初回の tool 使用時に VS Code から GitHub へのサインインが求められることがあります。表示される手順に従ってください。Model Context Protocol による接続方法は、後の演習で扱います。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat view を開き、agent picker で **Agent** を選択します。
3. instruction file の更新に関する issue を検索し、現在の branch から PR を作成するよう Copilot に依頼します。PR には instruction と filtering 用 publishers helper の土台の両方を記載します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を検索して PR を作成します。
5. GitHub 操作を許可するよう求められた場合は、command を確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次の prompt で PR を merge し、ローカル branch を `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作や shell command の許可を求められた場合は、command を確認して適切な場合に **Allow** を選択します。

GitHub Copilot の支援で pull request を作成して merge しました。

## まとめと次のステップ

Copilot が instruction file から context を得る方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存 instruction の状態で code generation prompt を送り、Copilot の提案を確認しました。
- `.github/copilot-instructions.md` に repository 全体の標準を追加しました。
- 同じ prompt を再送して、新しい標準を取り入れた code を確認しました。
- instruction と helper の土台を `main` に commit し、次の演習で利用できるようにしました。

次は [agent mode][next-lesson] で instruction を使い、codebase 全体にわたる新機能を Copilot に追加してもらいます。

## リソース

- [GitHub Copilot の instruction file][instruction-files]
- [Custom instruction を作成するための best practice][instructions-best-practices]
- [Copilot の custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
