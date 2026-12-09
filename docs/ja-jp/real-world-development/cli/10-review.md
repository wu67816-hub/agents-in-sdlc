---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys で一連の作業を行い、GitHub Copilot CLI を使いました。次の内容を学びました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みのフィルタリング Issue を見つける。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージする。
- フィルタリング Issue から始め、Plan モードでアプローチを決め、Autopilot モードで実装し、Interactive モードでレビューする。
- カスタム命令でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行する。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認する。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの確認内容を評価する。
- 機能の変更全体をレビューし、フィルタリングの PR に Agent Merge を許可する。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認する。

## リリースしたもの

このワークショップでは、更新済みの `main` からそれぞれ別のブランチを作り、2 つの PR を作成しました。

1. **星評価**: 既存の `starRating` と未評価であることを示す表示を、ゲームカードに追加する。
2. **フィルタリングと品質確認のワークフロー**: フィルタリングを実装し、命令を更新して機能に適用し、`quality-checks` のレポートをカスタマイズして QA プロファイルを作成し、関連するテストを含める。

ワークショップを効率よく進めるため、フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。これらの作業は 1 つの PR にまとめました。

## さまざまな方法で検証する

自動テスト、自分でのブラウザー確認、MCP を介した Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` スキルでは単体テスト、lint、型チェックを実行し、新しい形式でレポートしました。QA では、PR の前に要件とテスト範囲をレビューし、それらの結果をまとめました。

テストは、実際に不足している部分を補うために追加します。QA を実行しても新しいテストが不要な場合があります。変更を許可する前に、コードと検証の証拠を確認し、コードを変更した場合は関連する証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストやツールが、作業の結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整できます。命令は標準を設定し、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル** を選びます。**Plan** は実装前にアプローチを検討するとき、**Interactive** は小さな変更を自分で確認しながら進めるとき、**Autopilot** は範囲の明確なタスクに使います。定型的な編集には応答の速いモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を作るのか、なぜ必要なのか、どのように作るのかを明確に伝えると、結果が大きく変わります。

## さらに試す

主なワークフローを確認しました。ほかにも、次のような CLI 機能があります。

- `/review` でコードレビューエージェントに変更を分析してもらう。
- `/rubber-duck` で問題を話し合い、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

どのツールも、使い続けることで上達します。実際の製品コードや趣味のコード、何年も作りたいと思いながら手をつけていなかった小さなアプリなどで活用してください。チームで学んだことを共有し、ほかのメンバーの経験からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認します。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
