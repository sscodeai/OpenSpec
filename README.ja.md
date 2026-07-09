# OpenSpec

OpenSpec は、AI コーディングアシスタントと一緒に開発するときに、コードを書く前に「何を作るか」を合意するための軽量な spec フレームワークです。

チャットだけで要件を伝えると、AI は自信満々に違うものを作ってしまうことがあります。OpenSpec は、変更ごとに proposal、spec、design、tasks を残し、人間と AI が同じ計画を見ながら進められるようにします。

## OpenSpec の考え方

```text
→ 固定的ではなく、流動的に進める
→ ウォーターフォールではなく、反復的に進める
→ 複雑にしすぎず、使いやすくする
→ 新規開発だけでなく、既存コードベースでも使える
→ 個人プロジェクトからチーム開発まで広げられる
```

> [!TIP]
> 新しい artifact-guided workflow が利用できます。
>
> まずは AI チャットで `/opsx:propose "作りたいもの"` を実行してください。詳しくは [OPSX Workflow](docs/opsx.md) を参照してください。

## 最短で使い始める

**Node.js 20.19.0 以上が必要です。**

OpenSpec をグローバルにインストールします。

```bash
npm install -g @fission-ai/openspec@latest
```

プロジェクトのディレクトリに移動して初期化します。

```bash
cd your-project
openspec init
```

その後は AI アシスタントのチャットで OpenSpec の slash command を使います。

```text
AI CHAT  /opsx:explore
AI CHAT  /opsx:propose add-dark-mode
AI CHAT  /opsx:apply
AI CHAT  /opsx:archive
```

重要なのは、入力する場所が 2 種類あることです。

- `openspec init` や `openspec update` のような `openspec ...` コマンドは、ターミナルで実行します。
- `/opsx:propose` や `/opsx:apply` のような `/opsx:*` コマンドは、AI アシスタントのチャットに入力します。

## 基本的な流れ

```text
/opsx:explore ──► /opsx:propose ──► /opsx:apply ──► /opsx:sync ──► /opsx:archive
   任意
```

まだ何を作るべきか曖昧な場合は、`/opsx:explore` から始めます。AI がコードベースを読み、選択肢を整理し、実装前に計画を具体化します。

作りたいものが決まっている場合は、`/opsx:propose <作りたいもの>` から始めます。AI は change 用のディレクトリを作り、proposal、spec、design、tasks を生成します。

## OpenSpec が作るもの

`openspec init` を実行すると、プロジェクトに次のような構成が作られます。

```text
openspec/
├── specs/              # 現在のシステム仕様
│   └── <domain>/
│       └── spec.md
├── changes/            # 変更案。change ごとに 1 ディレクトリ
│   └── <change-name>/
│       ├── proposal.md
│       ├── design.md
│       ├── tasks.md
│       └── specs/      # 何が変わるかを表す delta spec
│           └── <domain>/
│               └── spec.md
└── config.yaml         # プロジェクト設定
```

主な artifact は次のとおりです。

| Artifact | 役割 |
|----------|------|
| `proposal.md` | なぜ変更するのか、何を変更するのかを説明します。 |
| `specs/` | 追加、変更、削除される要件を delta spec として記述します。 |
| `design.md` | 技術的な方針や設計判断をまとめます。 |
| `tasks.md` | 実装作業をチェックリストにします。 |

## 日本語で artifact を生成する

`openspec/config.yaml` の `context:` に言語指示を書くと、AI が生成する proposal、spec、design、tasks を日本語にできます。

```yaml
schema: spec-driven

context: |
  言語：日本語
  すべての成果物は日本語で作成してください。
  技術用語、コード、ファイルパスは必要に応じて英語のままにしてください。
```

コマンド、ファイルパス、コードブロックは英語のまま扱うことをおすすめします。

## ドキュメント

- [日本語ドキュメント入口](docs/README.ja.md)
- [Documentation Home](docs/README.md)
- [Getting Started](docs/getting-started.md)
- [How Commands Work](docs/how-commands-work.md)
- [Commands](docs/commands.md)
- [CLI](docs/cli.md)
- [Multi-Language](docs/multi-language.md)
- [FAQ](docs/faq.md)

## 更新

OpenSpec 本体を更新します。

```bash
npm install -g @fission-ai/openspec@latest
```

各プロジェクトで AI 向けの指示や slash command を更新します。

```bash
openspec update
```

## 開発

- 依存関係のインストール: `pnpm install`
- ビルド: `pnpm run build`
- テスト: `pnpm test`
- CLI のローカル開発: `pnpm run dev` または `pnpm run dev:cli`

## ライセンス

MIT
