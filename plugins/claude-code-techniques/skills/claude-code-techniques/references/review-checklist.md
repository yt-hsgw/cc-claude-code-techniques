# Review Checklist

## 実装前チェック

- 仕様、設計、レビュー、実装の順序になっているか
- データモデル、ファイル構造、状態、副作用をUIより先に決めたか
- トランザクション境界が明示されているか
- 代替案とトレードオフを最低1つ示したか
- 不明点を仮定として明示したか

## セキュリティチェック

- すべての入力を検証しているか
- ファイル名やパスにユーザー入力を直接使っていないか
- APIキー、トークン、個人情報、OAuth credentialを保存していないか
- HookやMCPの権限が最小限か
- `--dangerously-skip-permissions` を前提にしていないか
- コマンドインジェクション、SSRF、XSS、SQL injection、prototype pollutionの経路がないか
- 認証、認可、IDOR、権限昇格の境界を説明できるか

## 並行エージェントチェック

- 担当ファイル境界が明示されているか
- 同じファイルを複数エージェントが同時編集していないか
- Dev Aの実装をDev Bが独立レビューしているか
- PMがレビュー結果を統合して最終判断しているか
- worktreeや生成物がgitignoreされているか

## TDDチェック

- 失敗するテストを先に書いたか
- 実装フェーズでテストを書き換えていないか
- 最小実装で通した後にリファクタしたか
- テストできない成果物には代替検証を用意したか

## GitHub公開前チェック

- `.claude-plugin/marketplace.json` が存在する
- `plugins/<name>/.claude-plugin/plugin.json` が存在する
- `plugins/<name>/skills/<name>/SKILL.md` が存在する
- READMEにインストール方法と使い方がある
- LICENSEがある
- manifestのrepository、author、version、licenseが一致している
- JSONが妥当
- 秘密情報が含まれていない

## 破綻シナリオ

- Hookのallowlistが広すぎて任意コマンド実行に近づく
- 巨大なCLAUDE.mdやSkillが毎回読み込まれ、コンテキストを圧迫する
- PRレビューで「好み」が優先され、バグやセキュリティが見落とされる
- worktree前提のスクリプトがCIのクリーンクローンで壊れる
- プラグイン公開後にREADMEのインストール名とmanifest名がズレる
