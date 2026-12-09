---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように実行してほしいかも伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム命令やパスに応じた命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、影響をリアルタイムで並べて示すのが難しいためです。このハーネスの後半で、cloud agent が作成するプルリクエストをレビューするときに、命令ファイルの影響を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データレイヤーには、必ず単体テストを用意する。
- UI はダークモードにし、現代的な印象にする。
- コードのドキュメントとして TSDoc のドキュメントコメントを追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加する。

命令ファイルを使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に提供します。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に伝え、コーディングスタイルや要件を理解しやすくできます。コーディング規約、ライブラリ、コードコメントの書き方などを指定できるため、より適切な提案やコードスニペットを得るのに役立ちます。リポジトリ全体に適用する命令ファイルも、特定の種類のファイルやタスクに適用する命令ファイルも作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに関するすべてのリクエストで Copilot に渡される単一の命令ファイルです。Copilot へのほとんどのチャットや CLI リクエストに関係するプロジェクト全体の情報を記載します。使用する技術スタック、開発する内容の概要、ベストプラクティス、全体に適用するガイダンスなどが該当します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルの種類向けの命令ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成や単体テストの追加などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われます。コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コードを生成するときにリポジトリレベルの命令ファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準の命令ファイル][custom-instructions-support]もサポートしています。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプルプロジェクトには代表的な方法を示す例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、開発する内容、プロジェクトの構造、全体に適用するコーディング標準など、プロジェクト全体に関するガイダンスを記載する。
- `*.instructions.md` は、単体テスト、Astro コンポーネント、データレイヤーなどのファイルの種類や、特定のタスクに関する詳細な命令に使用する。
- 明確で簡潔な自然言語を使う。コードのよい例と、避けるべき例を示す。

AI の使い方と同様に、命令ファイルの作り方に決まった方法はありません。試行錯誤を通じて、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した命令ファイルを用意することをお勧めします。このプロジェクトでは、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルを確認できます。
>
> Copilot に命令ファイルを生成してもらうこともできます。手順は利用する環境によって異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。現在の環境に合わせた手順は、各レッスンで説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに含まれる命令ファイルを読みましょう。共通の `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらの内容は、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどに関する命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドでは、命令を適用するファイルを決める glob (リポジトリのルートからの相対パス) を指定します。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトで単体テストを作成するための命令を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などのほかの命令ファイルや、プロジェクト内の既存ファイルへのリンクを確認します。これにより、大きな命令セットを再利用可能な複数のファイルに分け、コード生成時に参考にする例を Copilot に示せます (ここでのパスはリポジトリのルートではなく、命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc のドキュメントコメントとファイルヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で行う編集は、コード内に TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーを追加する、プロジェクト全体のルールを 1 つ追加することです。後の演習で Issue を割り当てると、cloud agent はこのルールを適用します。

編集する前に、作業用のブランチを作成します (cloud agent は Issue の対象となるブランチから命令を読み込みますが、変更をコミットするためにブランチを作成します)。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` ではプロジェクト全体の情報を Copilot に提供します。コードの提案を改善するために、リポジトリのコーディング標準を文書化しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパー関数にドキュメントコメントがありませんでした。
3. 既存の標準の直下に、ファイルコメントヘッダーと TSDoc のドキュメントコメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリレベル (`.github/copilot-instructions.md`) に置いて全体に適用することも、特定の言語、ファイルの種類、タスクに適用する `*.instructions.md` として作成することもできます。今回追加したドキュメントコメントのルールのように、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 命令の更新をコミット、プッシュ、マージする

cloud agent は、Issue の対象となるブランチから命令ファイルを読み込みます。次の演習では Copilot に Issue を割り当て、Copilot は `main` からブランチを作成します。そのため、cloud agent が命令を適用できるように、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けてプルリクエストを作成し、マージします。次の演習で割り当てた Issue に取り組むとき、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップで `main` に直接変更を加える場合は、ブランチ作成とプッシュの手順を省略して、`main` にコミットしてもかまいません。実際のプロジェクトと同じ手順を体験できるよう、ここではブランチを使っています。

## まとめと次のステップ

このプロジェクトの命令ファイルから Copilot がコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの残りで cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されていることを確認します。

次は、[Copilot cloud agent に最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot によりよいカスタム命令を作成するための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
