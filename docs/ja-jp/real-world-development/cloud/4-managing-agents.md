---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善と機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するには、GitHub.com の[エージェント ページ][agents-page]など、さまざまなツールを利用できます。このミッション コントロールでは、開いているプルリクエスト (PR) を持つすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加して作業の方向を調整したりできます。

このレッスンでは、次の内容を学習します。

- エージェント ページで cloud agent のタスクを監視する。
- 実行中のセッションに追加の機能を依頼し、作業の方向を調整する。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するとよいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに行っているため、同時に実装するのが合理的です。ハイ コントラスト モードとライト モードの両方を追加するよう、エージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側のペインにあるタスクの一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような手順が含まれます。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するために、さまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用したアプローチによって異なります。

4. 右側に表示される PR ペインも確認します。PR や変更されたファイルを確認して、作業をさらに監視できます。

## cloud agent に指示を出す

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![ミッション コントロールに表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。以下のようなメッセージが表示されたら作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot agents ページで、実行中の Copilot タスクに指示を出すダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業の流れに取り込むことを確認します。

## Copilot の作業を待つ

Copilot は、更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が完了した後、新しい依頼を作業に取り入れます。

前と同じように、完了まで数分かかります。これまでに学習して試した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視し、ガイドするための中心的な場所である Copilot agents ページを確認しました。このミッション コントロールで、実行中と完了済みのタスクを追跡し、作業内容をレビューし、進行中のタスクの範囲を変更したり追加のガイダンスを提供したりできます。

次の概念を学びました。

- ミッション コントロールとエージェント ページを使って、cloud agent のタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
