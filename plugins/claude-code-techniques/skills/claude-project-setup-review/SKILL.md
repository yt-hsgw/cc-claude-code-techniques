---
name: claude-project-setup-review
description: >
  Claude CodeプロジェクトのCLAUDE.md、AGENTS.md、Skills、Hooks、Permissions、
  Worktrees、MCP導入方針をレビューするときに使う。
---

# Claude Project Setup Review

## いつ使うか

- Claude Code向けのプロジェクト初期設定を作る、見直す、整理するとき
- CLAUDE.md、AGENTS.md、Hooks、Permissions、MCP、Skillsの導入可否を判断するとき
- 「このプロジェクトのClaude Code運用を改善して」と言われたとき

## レビュー順序

1. プロジェクトの目的、Stack、主要コマンドを確認する
2. CLAUDE.mdまたはAGENTS.mdが短く実用的か確認する
3. Skillsは1 Skill 1関心事になっているか確認する
4. Hooksは決定的処理だけを扱っているか確認する
5. Permissionsが最小権限になっているか確認する
6. MCPが必要最小限で、CLI代替がないか確認する
7. worktree運用時のgitignore、ローカル設定、CI差分を確認する

## セキュリティ観点

- 秘密情報、APIキー、トークン、個人情報が含まれていないか
- Hookのコマンドが任意実行やサプライチェーン実行に近づいていないか
- `--dangerously-skip-permissions` を前提にしていないか
- `|| true` で検証失敗を握りつぶしていないか
- ユーザー入力由来のパスやファイル名を検証しているか

## 出力

```text
Findings:

推奨設定:

採用しない方がよい設定:

権限境界:

代替案:

次のアクション:
```

## 禁止事項

- 長大なCLAUDE.mdを無批判に生成しない
- Hooksで外部送信や破壊的操作を自動化しない
- MCPを便利さだけで追加しない
- 認証情報をREADME、Skill、設定例に埋め込まない
