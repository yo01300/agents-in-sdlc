---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI の workflow、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連の workflow で GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されていたフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果をレビューして、最初の pull request (PR) を手動で merge しました。
- フィルタリング issue から始め、Plan mode で方針を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- custom instruction で agent を導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを試しました。
- 品質保証 (QA) custom agent を作成して選択し、要件、test coverage、skill の結果、ブラウザーでの根拠を確認しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR の処理を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使う slash command を確認しました。

## 作成したもの

このワークショップでは、更新済み `main` からそれぞれ別のブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価の状態をゲーム カードに表示します。
2. **フィルタリングと品質 workflow:** フィルタリングを実装し、instruction を更新して feature に適用し、`quality-checks` のレポートをカスタマイズし、QA profile と関連する test を追加します。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、その作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動 test、ブラウザーでの手動確認、MCP を使った Copilot のブラウザー操作でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告しました。QA はその結果を要件と test coverage のレビューに組み合わせました。

追加する test は、実際に不足している部分を補うものである必要があります。QA の実行で新しい test が不要という結果になることもあります。merge を許可する前に、コードと検証の根拠を確認し、変更後は関係する検証結果を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストと tool が作業の結果を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整しましょう。Instruction は標準を定め、skill は繰り返し実行する作業を説明し、custom agent は専門家の役割を定義し、MCP server は外部 tool に接続します。agent の要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに合った **mode と model** を選択します。構築前に方針を考えるには **Plan**、範囲を絞った変更を自分で確認しながら進めるには **Interactive**、範囲が明確な作業には **Autopilot** を使います。定型的な編集には高速な model、複雑な作業にはより高性能な model を選びます。

環境と同様に、コンテキストも重要です。*何を*作成するか、*なぜ*必要か、*どのように*進めたいかを明確にすると、結果が大きく変わります。

## さらに確認する

主要な workflow は完了しました。Copilot CLI には、次のような追加機能があります。

- `/review` で code review agent に変更を分析してもらう。
- `/rubber-duck` で問題を整理し、別の視点を得る。
- `/fleet` で独立した小タスクを並行して実行する。
- `/worktree` で別の作業を分離する。
- `/delegate` で Copilot cloud agent に作業を送信する。

## 次のステップ

どの tool も、使い続けることで上達します。本番コード、趣味のコード、何年も作ろうと思っていた小さな app などで試してみましょう。チームと学びを共有し、互いに学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI command reference][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
