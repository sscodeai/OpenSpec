# OpenSpec 日本語ドキュメント

OpenSpec は、AI コーディングアシスタントと一緒に開発するときに、コードを書く前に「何を作るか」を合意するための仕組みです。

人間が変更内容を説明し、AI が proposal、spec、design、tasks を作成します。その計画を人間と AI が一緒に確認してから実装に進むため、途中で「思っていたものと違う」と気づくリスクを減らせます。

## 最初に読むページ

まずは次の 2 つを読むと、OpenSpec の使い方をつかみやすくなります。

1. [Getting Started](getting-started.md): インストール後、最初の change を作るまでの流れ。
2. [How Commands Work](how-commands-work.md): `/opsx:propose` をどこに入力するのか。ターミナルではなく AI チャットに入力します。

OpenSpec には 2 種類の操作があります。

- `openspec init` や `openspec update` のような `openspec ...` コマンドは、ターミナルで実行します。
- `/opsx:explore` や `/opsx:propose` のような `/opsx:*` slash command は、AI アシスタントのチャットに入力します。

ここを混同しないことが、最初のつまずきを避ける一番の近道です。

## 30 秒で見る流れ

```text
1. Install        npm install -g @fission-ai/openspec@latest
2. Initialize     cd your-project && openspec init
3. Explore        AI チャットで /opsx:explore
4. Propose        AI チャットで /opsx:propose add-dark-mode
5. Build          AI チャットで /opsx:apply
6. Archive        AI チャットで /opsx:archive
```

1 と 2 はターミナルで実行します。3 以降は AI アシスタントのチャットで実行します。

## 目的別ガイド

**初めて使う場合**  
[Getting Started](getting-started.md) から始めて、次に [Core Concepts at a Glance](overview.md) を読むのがおすすめです。

**まだ何を作るか決まっていない場合**  
[Explore First](explore.md) を読み、AI チャットで `/opsx:explore` を使います。コードを書く前に、選択肢や方針を整理できます。

**すぐに動かしたい場合**  
[Installation](installation.md) を見てインストールし、`openspec init` を実行します。その後、[How Commands Work](how-commands-work.md) で slash command の入力場所を確認してください。

**既存の大きなコードベースに導入したい場合**  
[Using OpenSpec in an Existing Project](existing-projects.md) が出発点になります。すべてを一度に文書化する必要はありません。

**AI が作った plan を確認したい場合**  
[Reviewing a Change](reviewing-changes.md) と [Writing Good Specs](writing-specs.md) を参照してください。実装前に plan を軽くレビューするだけでも、方向違いを早めに見つけられます。

**チームで使いたい場合**  
[OpenSpec on a Team](team-workflow.md) と [Stores: User Guide](stores-beta/user-guide.md) を参照してください。複数 repo や複数チームにまたがる計画を扱えます。

## ドキュメント一覧

### Start here

| Doc | 内容 |
|-----|------|
| [Getting Started](getting-started.md) | インストール後、初期化して最初の change を作るまで。 |
| [Explore First](explore.md) | `/opsx:explore` で曖昧なアイデアを具体化する方法。 |
| [How Commands Work](how-commands-work.md) | slash command と CLI の違い、入力場所。 |
| [Core Concepts at a Glance](overview.md) | specs、changes、deltas、archive の全体像。 |
| [Installation](installation.md) | npm、pnpm、yarn、bun、Nix でのインストール。 |

### Daily use

| Doc | 内容 |
|-----|------|
| [Workflows](workflows.md) | よく使う進め方と command の組み合わせ。 |
| [Examples & Recipes](examples.md) | 実際の change の例。 |
| [Writing Good Specs](writing-specs.md) | よい requirement と scenario の書き方。 |
| [Reviewing a Change](reviewing-changes.md) | AI が作った plan を短時間で確認する方法。 |
| [OpenSpec on a Team](team-workflow.md) | branch、pull request、review と OpenSpec の関係。 |
| [Using OpenSpec in an Existing Project](existing-projects.md) | 既存プロジェクトへの導入方法。 |
| [Editing & Iterating on a Change](editing-changes.md) | artifact の更新、手戻り、手動編集の扱い。 |
| [Commands](commands.md) | `/opsx:*` slash command のリファレンス。 |
| [CLI](cli.md) | `openspec` ターミナルコマンドのリファレンス。 |

### Understand it

| Doc | 内容 |
|-----|------|
| [Concepts](concepts.md) | specs、changes、artifacts、schemas、archive の詳しい説明。 |
| [OPSX Workflow](opsx.md) | 新しい workflow の考え方と構成。 |
| [Glossary](glossary.md) | 用語集。 |

### Customize

| Doc | 内容 |
|-----|------|
| [Customization](customization.md) | project config、custom schema、shared context。 |
| [Multi-Language](multi-language.md) | 英語以外の言語で artifact を生成する方法。 |
| [Supported Tools](supported-tools.md) | 対応する AI ツールとファイル配置先。 |

### Help

| Doc | 内容 |
|-----|------|
| [FAQ](faq.md) | よくある質問。 |
| [Troubleshooting](troubleshooting.md) | よくある失敗と対処法。 |
| [Migration Guide](migration-guide.md) | 旧 workflow からの移行。 |

## 日本語で artifact を生成する

OpenSpec のドキュメントや CLI 表示は現時点では主に英語ですが、AI が生成する proposal、spec、design、tasks は日本語にできます。

`openspec/config.yaml` に次のような context を追加します。

```yaml
schema: spec-driven

context: |
  言語：日本語
  すべての成果物は日本語で作成してください。
  技術用語、コード、ファイルパスは必要に応じて英語のままにしてください。
```

この設定は Markdown artifact に効きます。`openspec ...` コマンドや `/opsx:*` command 名、ファイルパス、コードは翻訳せず、そのまま使うのが安全です。

## 困ったとき

- Discord: [discord.gg/YctCnvvshC](https://discord.gg/YctCnvvshC)
- GitHub Issues: [github.com/Fission-AI/OpenSpec/issues](https://github.com/Fission-AI/OpenSpec/issues)
- ターミナルから feedback を送る: `openspec feedback "your message"`

ドキュメントの誤り、古い情報、わかりにくい説明を見つけた場合は、issue または PR を歓迎します。
