---
name: claude-code-techniques
description: >
  Claude Codeの並行エージェント運用、PM/Developer/Reviewer分担、Skills、Hooks、
  Worktrees、MCP、TDD、PRレビュー、CLAUDE.md設計を実務品質で適用するときに使う。
trigger: /claude-code-techniques
---

# Claude Code Techniques

## いつ使うか

- `/claude-code-techniques` を実行したとき
- 「Claude Codeの運用を設計して」「並行エージェントで進めて」「PMと開発者に分けて」と言われたとき
- `.claude/agents/`, `.claude/skills/`, `.claude/commands/`, Hooks, Worktrees, MCP, TDD, PRレビュー体制を設計するとき
- Claude Codeでの実装前に、仕様、設計、レビュー、実装の順序を明示したいとき

## 基本方針

Claude Codeを単なる補助ではなく、PM、実装者、レビュアー、設計者、セキュリティ担当を必要に応じて分離するオーケストレーション・システムとして扱う。

必ず次の順序を守る。

1. 仕様: 目的、成功条件、入力、出力、権限境界を確認する
2. 設計: データ・ファイル構造、状態、トランザクション境界、副作用を先に決める
3. レビュー: 破綻シナリオ、スケール、セキュリティ、代替案を確認する
4. 実装: 担当ファイル境界を明示し、可能ならTDDで進める

## 初期診断

作業開始時に、ユーザーの依頼を以下のいずれかへ分類する。

| 分類 | 代表例 | 主な成果物 |
| --- | --- | --- |
| チーム編成 | PM、開発者、レビュアーに分けたい | WBS、担当表、依存関係グラフ |
| プロジェクト憲法 | CLAUDE.mdを作りたい | 最小限のCLAUDE.md、運用ルール |
| 自動化 | HooksやSkillsを入れたい | Skill/Hook設計、権限allowlist |
| 並行実装 | 複数worktreeで進めたい | worktree戦略、レビュー統合手順 |
| レビュー | PRや差分を多観点レビューしたい | セキュリティ、性能、テスト観点レポート |

不明点が実装リスクに直結する場合だけ質問する。質問しない場合は、仮定を明示してから進める。

## 推奨ワークフロー

### Step 1: PMとして受け入れ基準を定義

ユーザー要件をWBSに分解し、以下を出力する。

- Acceptance Criteria
- 担当ロール
- 並列化できる作業と直列にすべき作業
- 実装前にレビューすべき設計判断

```mermaid
flowchart TD
  A["User request"] --> B["PM: scope and acceptance criteria"]
  B --> C["Design review"]
  C --> D["Dev A: implementation"]
  C --> E["Dev B: independent review"]
  D --> F["Cross review"]
  E --> F
  F --> G["Main session: integration"]
```

### Step 2: エージェント分担を決める

標準は3役で開始する。

- PM: 親セッション。仕様、進行管理、統合、最終判断を担当する
- Dev A: 実装担当。既存構造を読み、テストまたは検証可能な成果物から着手する
- Dev B: 相互レビュー担当。実装とは独立した観点で、破綻シナリオ、セキュリティ、スケール、テスト不足を見る

大規模または高リスクな変更では、ArchitectとSecurity Reviewerを追加する。

詳細テンプレートは `references/agent-roles.md` を読む。

### Step 3: ファイル境界とトランザクション境界を明示

複数エージェントを使うときは、担当ファイル境界を先に決める。

- 同じファイルを複数エージェントに同時編集させない
- 同じ関心事を複数案で試す場合はworktreeを分ける
- 設定ファイル、権限設定、生成物は親セッションが最終統合する
- 破壊的操作、認証情報、外部サービス連携は必ずユーザー承認を挟む

### Step 4: 技法別に必要な参照だけ読む

必要な情報だけを読み、巨大コンテキストを避ける。

- 並行エージェント、worktree、レビュー体制: `references/agent-roles.md`
- Skills、Slash Commands、Hooks、MCP、CLAUDE.md: `references/automation-patterns.md`
- TDD、レビュー、危険ケース、公開前確認: `references/review-checklist.md`

### Step 5: 実装前レビュー

実装前に以下を短く確認する。

- なぜその構成にするのか
- 採用しなかった代替案
- 失敗した場合の戻し方
- セキュリティ境界
- テストまたは検証方法

## セキュリティと権限境界

- 秘密情報、APIキー、トークン、個人情報をSkill、Hook、CLAUDE.md、READMEに書かない
- Hookは決定的処理だけに使い、任意コマンド実行や広すぎるallowlistを避ける
- `--dangerously-skip-permissions` を前提にしない
- ユーザー入力から作るファイル名はkebab-caseなどに正規化する
- `rm`, `git reset`, `git checkout --`, credential操作、外部公開は事前承認を必要とする
- Web、MCP、CLIから取った情報は信頼境界を分け、コード生成前に検証する

## 出力フォーマット

設計またはレビュー時は、次の順序で出力する。

1. 結論
2. 受け入れ基準
3. 設計理由
4. 代替案とトレードオフ
5. 危険ケース
6. 次の実装ステップ

## 重要な注意事項

- UIから設計しない。データ、ファイル、状態、副作用の順に設計する
- mega-skill化を避ける。1 Skill 1関心事を原則にする
- CLAUDE.mdは短く保つ。自動生成の長文コンテキストを無批判に入れない
- レビューは実装者と別コンテキストで行う
- 60%を超える長大コンテキストではhandoffまたはcompactを検討する
