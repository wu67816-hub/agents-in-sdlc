---
title: "GitHub Copilot app"
slug: ja-jp/real-world-development/app
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント主導の開発を1つの集中したワークスペースで実現します。並列エージェント セッション、切り替え可能なセッション モード、共有キャンバス、GitHub Issue とプルリクエストのネイティブ管理機能を備えています。さらに **Agent Merge** を使うと、リベース、レビューのフィードバック、継続的インテグレーション (CI) の修正、マージまでプルリクエストを進められます。

このワークショップでは、Tailspin Toys で一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認する。
2. 星評価に対象を絞った変更を加えてブラウザーでレビューし、最初のプルリクエスト (PR) を手動でマージする。
3. フィルタリング Issue から開始し、**Plan** モードでアプローチを定義して、**Autopilot** モードで構築した後、**Interactive** モードでレビューする。
4. リポジトリの命令を更新し、フィルタリングの作業に適用する。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックに使用する。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングの動作を確認する。
7. 品質保証 (QA) カスタムエージェントを作成して使い、要件、テスト範囲、検証の証拠をレビューする。
8. フィルタリングの変更全体をレビューし、2つ目の PR に Agent Merge を使用する。
9. キャンバスが利用できることを確認してから、Database Explorer を使い、リポジトリを基にしたトリアージ キャンバスを作成してテストする。必要な機能を利用できない場合は、ブロッカーを記録して読み取り専用の代替手段を使うか、まとめに進む。

ワークショップの焦点を絞るため、PR は2つ作成します。1つ目は星評価、2つ目はフィルタリングと命令・スキル・QA プロファイル・テストの更新です。それぞれ更新済みの `main` から開始します。フィルタリングと品質確認のワークフローでは1つのセッション、worktree、ブランチを共有するため、各ツールを学びながら作業を積み重ねられます。最後のキャンバス演習では、PR ワークフローを繰り返さず、共有サーフェスの作成とテストに集中できるよう同じセッションを使います。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成する |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認する |
| [2. 星評価の追加で小さな成果を得る][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、PR 1 をマージする |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューする |
| [4. カスタム命令による Copilot のガイド][ex4] | コンテキスト | 命令を確認して更新し、フィルタリングに適用する |
| [5. quality-checks スキルのカスタマイズと使用][ex5] | 繰り返し実行できるチェック | 既存のスキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP による機能の検証][ex6] | ブラウザーでの観察 | Customize から MCP を設定し、フィルタリングの動作を確認する |
| [7. QA エージェントの作成と使用][ex7] | 要件とテスト範囲 | 専門家プロファイルを作成して選択し、最終検証の証拠を収集する |
| [8. 機能 PR の作成とマージ][ex8] | レビューとマージ | フィルタリング、命令、スキル、QA プロファイル、テストをレビューし、2つ目の PR に Agent Merge を使う |
| [9. キャンバスの確認と作成][ex9] | コラボレーション | Database Explorer を使い、リポジトリを基にしたトリアージ キャンバスを作成してテストする |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認する |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランが設定された GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで実行します。そのため、[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI ポリシーとは別の設定です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
