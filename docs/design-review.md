# Design Review

## Specification

`claude-code-techniques.md` の内容を、Claude Codeで呼び出せるプラグインとして提供する。利用者は `/claude-code-techniques` または関連する依頼文から、並行エージェント、Skills、Hooks、Worktrees、MCP、TDD、レビュー運用の実務的な進め方を引き出せる。

## Adopted Design

`cc-company` と同じClaude Codeプラグイン形式を採用する。

```mermaid
flowchart TD
  A[".claude-plugin/marketplace.json"] --> B["plugins/claude-code-techniques"]
  B --> C[".claude-plugin/plugin.json"]
  B --> D["skills/claude-code-techniques/SKILL.md"]
  B --> H["skills/parallel-agent-workflow/SKILL.md"]
  B --> I["skills/claude-project-setup-review/SKILL.md"]
  B --> J["skills/claude-code-review-team/SKILL.md"]
  D --> E["references/agent-roles.md"]
  D --> F["references/automation-patterns.md"]
  D --> G["references/review-checklist.md"]
```

## Design Reasons

- `cc-company` と同じ構造にすることで、ユーザーの期待するインストール体験に合わせる
- 入口Skillと単一責務Skillを分け、詳細情報を `references/` に分離してコンテキスト肥大化を抑える
- PM、Dev A、Dev Bの3役を標準にして、実装とレビューの責務を分ける
- セキュリティ、権限、破壊的操作の境界をSkill内に明記する

## Transaction Boundaries

- Marketplace manifest更新はリポジトリ公開単位の変更
- Plugin manifest更新はプラグインバージョン単位の変更
- Skill本文更新は実行ワークフローの変更
- references更新は知識ベースの変更

## Trade-offs

採用案: 入口Skill + 3つの単一責務Skill + 複数reference。

- 利点: 入口が明確で、並行設計、セットアップレビュー、コードレビューが個別に発火しやすい
- 欠点: 1ファイル構成より保守対象は増える

代替案: 1つのSkillに集約する。

- 利点: 初期導入が単純
- 欠点: mega-skill化しやすく、自動発火条件と権限境界が曖昧になる

## Security Review

- 秘密情報は含めない
- HookやMCPの導入は手順だけ示し、認証情報を保存しない
- 破壊的コマンドは承認必須とする
- ユーザー入力由来のファイル名は正規化する方針を明記する
- GitHub公開前にJSON妥当性とsecret混入を確認する

## Acceptance Criteria

- `cc-company` 互換の `.claude-plugin` 構造がある
- Skillの入口と単一責務Skillがある
- 元Markdownの主要トピックがSkillまたはreferencesに反映されている
- READMEにインストール方法と利用例がある
- LICENSEがある
- JSON manifestが構文的に妥当
