---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI の mode、customization、MCP tool、pull request 自動化を学びながら、Tailspin Toys に 2 つの変更を実装、検証、リリースします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** を使うと、ターミナルから GitHub Copilot を agent 型コーディング アシスタントとして利用できます。コマンドラインからコードベースを調査し、コードを生成し、command を実行し、外部 tool に接続できるため、グラフィカル editor に切り替えずに作業できます。

このワークショップでは、Tailspin Toys の一連の workflow に沿って学びます。GitHub Codespaces で project を準備し、Copilot CLI を install します。星評価を追加して最初の pull request (PR) を手動で merge し、filtering issue では Plan、Autopilot、Interactive mode を使います。repository instruction を更新して filtering に適用し、既存の `quality-checks` skill をカスタマイズして project check を実行します。Playwright Model Context Protocol (MCP) server で browser の動作を確認し、QA custom agent で要件、coverage、検証の根拠をレビューします。最後に filtering の変更全体を確認して Agent Merge を使い、context、model、session 共有、cloud delegation 用の slash command を学びます。

ワークショップでは PR を 2 つ作成します。星評価の変更と、instruction の更新、skill の更新、QA profile、test を含む filtering の変更です。filtering と品質 workflow は同じ会話と branch を使います。また、[GitHub Copilot CLI と Foundry を使う全 3 モジュールの任意のシリーズ][foundry]では、model を準備し、hosted agent を構築・deploy して site に統合できます。

## レッスン

| レッスン | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | repository と Codespace を作成する |
| [1. Copilot CLI をインストールする][ex1] | インストール | Copilot CLI を install して認証し、使い方を確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR を merge する |
| [3. Agent mode: Plan と Autopilot][ex3] | Agent mode | issue に基づいて feature を計画し、Autopilot で構築して Interactive mode でレビューする |
| [4. Custom instruction で Copilot を導く][ex4] | Context | instruction を確認して更新し、filtering に適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し実行できる check | 既存 skill を確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | Browser での確認 | CLI で MCP を設定し、filtering の動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件と coverage | 専門 profile を作成・選択し、最終的な検証の根拠を集める |
| [8. Feature PR を作成して merge する][ex8] | Review と merge | 変更全体をレビューし、PR を作成して Agent Merge を使う |
| [9. GitHub Copilot CLI の便利な機能][ex9] | CLI 機能 | context、model、共有、cloud agent への任意の委任を確認する |
| [10. 振り返りと次のステップ][ex10] | まとめ | workflow、再利用可能な customization、追加リソースを確認する |
| [任意: Foundry を組み込む][foundry] | Hosted agent | model を準備し、catalog に基づいた agent を deploy して Web site に接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランの GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] repository と Codespace を作成できる権限

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
