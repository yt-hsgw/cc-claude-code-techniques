# cc-claude-code-techniques

Claude Codeの並行エージェント運用、Skills、Hooks、Worktrees、MCP、TDD、レビュー体制を実務品質で設計・実行するためのプラグインです。

`/claude-code-techniques` を入口に、PM、開発者、開発者レビューの3役を基本形として、仕様から設計、レビュー、実装までを安全に進めます。

単一の巨大Skillではなく、入口Skillと3つの単一責務Skillに分けています。

## Install

```text
/plugin marketplace add yt-hsgw/cc-claude-code-techniques
/plugin install claude-code-techniques@cc-claude-code-techniques
```

## Usage

```text
> /claude-code-techniques
> この機能をPM、Dev A、Dev Bの3役で進めて
```

```text
> Claude CodeのHooksとSkillsをこのプロジェクト向けに設計して
```

```text
> PRレビューをセキュリティ、スケール、テスト不足の観点で分担して
```

## Concept

```mermaid
flowchart TD
  U["User"] --> PM["PM / Main Claude"]
  PM --> DA["Dev A / Implementation"]
  PM --> DB["Dev B / Cross Review"]
  PM --> AR["Architect or Security Reviewer when needed"]
  DA --> PM
  DB --> PM
  AR --> PM
```

## Included Knowledge

- `claude-code-techniques`: 全体入口と適用判断
- `parallel-agent-workflow`: PM、Dev A、Dev Bを中心にした並行エージェント設計
- `claude-project-setup-review`: CLAUDE.md、Skills、Hooks、Permissions、MCPの導入レビュー
- `claude-code-review-team`: セキュリティ、スケール、テスト不足を中心にした相互レビュー
- 並行エージェントによるチーム開発
- PM、Developer、Reviewer、Architect、Security Reviewerの役割分担
- CLAUDE.mdの最小設計
- Skills、Slash Commands、Hooksの使い分け
- Worktreesを使った並行作業
- MCPサーバーの導入判断
- TDDワークフロー
- PRレビューを会話的に深掘りする運用
- アンチパターンと危険ケース

## File Structure

```text
cc-claude-code-techniques/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── claude-code-techniques/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           ├── claude-code-techniques/
│           │   ├── SKILL.md
│           │   └── references/
│           │       ├── agent-roles.md
│           │       ├── automation-patterns.md
│           │       └── review-checklist.md
│           ├── parallel-agent-workflow/
│           │   └── SKILL.md
│           ├── claude-project-setup-review/
│           │   └── SKILL.md
│           └── claude-code-review-team/
│               └── SKILL.md
├── docs/
│   └── design-review.md
├── README.md
└── LICENSE
```

## Design Policy

- 仕様、設計、レビュー、実装の順序を守る
- UIではなく、データ、ファイル、状態、副作用から設計する
- 実装者とレビュアーのコンテキストを分ける
- Hook、MCP、外部連携では権限境界を明示する
- 秘密情報はコード、Skill、READMEに書かない

## Safety Notes

- Hooks例はデフォルト無効として扱い、利用前にユーザー承認とパス検証を行ってください
- `|| true` で検証失敗を握りつぶす運用は推奨しません
- モデル名、Claude Codeのバージョン、並列数などの時点依存情報は、重要判断前に公式情報で再確認してください

## License

MIT
