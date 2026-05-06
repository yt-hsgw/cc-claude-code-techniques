# Automation Patterns

## CLAUDE.md

CLAUDE.mdはプロジェクトの憲法として扱う。短く、実務で守るルールだけを書く。

推奨構成:

```markdown
# Project: <name>

## Stack
- <runtime/framework>

## Commands
- `<command>`: <purpose>

## Conventions
- <coding rule>

## Don't
- <known trap>
```

注意:

- 自動生成された長文をそのまま置かない
- AGENTS.mdやCLAUDE.mdは人間がレビューする
- 例外なく強制したいものはHooksへ寄せる

## Skills

Skillは「1 Skill 1関心事」にする。コミット、PR、レビュー、命名、チェンジログを1つのmega-skillに詰め込まない。

最小例:

```markdown
---
name: lint-after-edit
description: ソース編集後にリンターを走らせる。
---

編集後に `pnpm lint --fix` を実行する。
エラーが残る場合は修正するか、ユーザーへ明示する。
```

## Slash Commands

明示的な入口が必要な作業はSlash Commandにする。自動適用したい作業はSkillにする。小さく目の前で動かすならSkill、大きく裏で走らせるならSubagentが向く。

## Hooks

HooksはClaudeの判断に任せず、必ず行う処理に使う。

適した用途:

- format
- lint
- 型チェック
- 禁止ファイル検出
- secret scan

避ける用途:

- 任意の外部送信
- 広すぎるシェル実行
- 破壊的な削除
- 認証情報の自動生成や保存

Hook設計では以下を明示する。

- イベント
- 対象ファイル
- 実行コマンド
- 失敗時の扱い
- 権限allowlist

## MCP

MCPは外部世界との接続として有効だが、増やしすぎるとコンテキストを圧迫する。CLIで軽く済むものはCLIを優先する。

代表例:

| Use | Candidate |
| --- | --- |
| ブラウザ検証 | Playwright MCP |
| DB調査 | Postgres/MySQL MCP |
| デザイン取込 | Figma MCP |
| 最新ドキュメント | Context7 MCP |
| GitHub作業 | gh CLI or GitHub MCP |

## Plan Mode and Thinking Effort

大きな変更では、計画フェーズに思考を使い、実装は小さく通す。高コストな判断、難しいアーキテクチャ、難バグ、セキュリティ判断では高い思考量を使う。

## Context Management

- `/context` で使用率を確認する
- 60%を超えたらhandoffまたはcompactを検討する
- レビューには新しいコンテキストを使うと見落としが減る
