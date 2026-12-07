---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまです。GitHub Copilot のクラウドエージェントは、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せることで開発プロセスを加速し、開発者がより大きな課題に集中できるようになります。

Copilot クラウドエージェントを使って、次のことを学びます。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- 明確に範囲を定めたイシューが重要な理由。
- イシューを Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。サイトの初期バージョンを作った請負業者が、ドキュメントを十分に整備しませんでした。実際には、ドキュメントがまったくありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc コメントを追加したいと考えています。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示し、閲覧を続けられるようにします。洗練された実装はまだ必要ありません。ユーザー受け入れテストで UX を試せる程度の機能を求めています。この作業は現在のボトルネックですが、ほかに優先度の高いイシューがあります。

どちらも、優先度を下げられやすい作業の例です。Copilot クラウドエージェントに割り当てると、開発者が別のタスクに集中している間に非同期で処理できます。その後、戻って成果をレビューし、期待どおりか確認できます。

## GitHub Copilot クラウドエージェントの概要

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様に、バックグラウンドでタスクを実行できます。人間の開発者と作業する場合と同じように、[GitHub イシューを Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で依頼できます。割り当てると、Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境を準備してタスクを開始します。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業も、詳しく見ると複雑さが潜んでいます。[Copilot クラウドエージェントに依頼するタスクの範囲を慎重に定め][cloud-agent-best-practices]てください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、適宜調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とその活用方法を学びました。すでにカスタム指示の演習を終えていれば、`.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、ここで簡単に確認しましょう。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認しておくと、後でその効果を把握できます。

GitHub の Web UI でリポジトリ内の次のファイルを開くか、起動済みの Codespace を使います。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc コメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターに注目してください。この指示は `**/*.test.ts` に適用されます。

次のセクションで `Code lacks documentation` イシューをクラウドエージェントに割り当てるとき、作成されたプルリクエストに TSDoc コメント、TypeScript の規約、コメントヘッダーが反映されているか確認してください。後の演習で PR をレビューするときにも、改めてこの点を取り上げます。

## Copilot クラウドエージェントの開発環境をセットアップする

誰が作業する場合でも、コードの作成には通常、特定の環境と、状態を整えるセットアップスクリプトが必要です。ソフトウェアエンジニアのように作業する Copilot にタスクを割り当てる場合も同じです。

クラウドエージェントは作業時に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` で設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、エージェントが作業を始める前に環境をカスタマイズし、必要な開発ツールや依存関係を用意できます。ラボの流れをスムーズにし、学習機会を提供するため、この設定はあらかじめ済ませています。セットアップでは、Copilot が Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一の Astro アプリ用にマイグレーションとシードを実行した SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各手順*に必要な最小限の権限を設定します。Copilot は操作用に独自のトークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリをクローンする場合は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (現在、アプリ全体が Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを利用できるように、ローカルの SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは一般的な GitHub ワークフローに似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが 1 つあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動実行できるため、Copilot の作業開始を待たずに正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、多くのプロジェクトでは情報が古いままだったり、ドキュメントが不足していたりします。この種の技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意としているため、クラウドエージェントに割り当てるのに適したイシューです。Copilot はバックグラウンドで必要なドキュメントを作成します。後の演習で成果を確認します。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しいイシューのダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択してイシューを作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot をイシューに割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に新しい PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認できます。

> [!NOTE]
> Copilot が PR に TODO リストを追加するまで、数分かかる場合があります。Copilot は環境を作成し (前述のワークフローを実行します)、プロジェクトを分析して、問題への最適な取り組み方を検討しています。

13. リストを確認し、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot がイシューの作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ウィンドウの再読み込みが必要な場合があります。

16. ライブセッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を理解する過程、考えて適切な計画を決める様子、コードを作成する様子を確認できます。

作業には数分かかる場合があります。Copilot クラウドエージェントの主な目的の 1 つは、非同期にタスクを処理して、開発者がほかの作業に集中できるようにすることです。別のタスクもクラウドエージェントに割り当て、その間にアプリケーションの機能を追加するコードを書いてみましょう。

## ゲーム詳細ページに関連ゲームのセクションを追加する

すでに説明したように、GitHub Copilot クラウドエージェントの大きな利点は作業を分けられることです。デザインチーム向けに関連ゲームのセクションを作る作業に時間がかからないとしても、その時間をほかのタスクに使えます。Copilot クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しいイシューのダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択してイシューを作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Copilot をイシューに割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、イシューの最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![イシューの作業中を示すために、Copilot が目の絵文字を使っている画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot クラウドエージェントはソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューすればよいのです。次はカスタムエージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot クラウドエージェント][copilot-agents]について学びました。クラウドエージェントにイシューを割り当て、非同期で作業させることができます。Copilot は技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに活用できます。

次の概念を学びました。

- コード生成環境をカスタマイズする方法。
- 操作を安全に行う方法。
- 明確に範囲を定めたイシューが重要な理由。
- イシューを Copilot に割り当てる方法。

Copilot がバックグラウンドで作業する間、カスタムエージェントの作成と使用に取り組みます。[Copilot クラウドエージェントは MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで学んだカスタム指示も利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub イシューを Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
