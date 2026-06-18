# dot-claude

社内共有用の Claude Code 設定一式（`~/.claude` の公開可能な部分）。

エージェント / スラッシュコマンド / スキル / フックと、ループエンジニアリング（自走開発）の運用ドキュメントをまとめています。会話履歴・セッション・プラン・テレメトリなどの個人/実行時データは `.gitignore` の許可リスト方式で除外しています。

## 構成

| パス | 内容 |
| --- | --- |
| `agents/` | サブエージェント定義（planner / developer / tester / spec-reviewer / code-reviewer / security-reviewer） |
| `commands/` | スラッシュコマンド（issue-new / issue-flow / epic-flow / ci-babysit / backlog-pull） |
| `skills/` | スキル（tdd-workflow / playwright-check / pr-creation / sync-drive-to-sheet） |
| `hooks/` | フック（rtk-rewrite.sh: RTK によるコマンド書き換え） |
| `automation/` | 自走ルーチン運用（`/loop` ベース）のドキュメント |
| `ripple-checklist.md` | 波及・完全性チェックリスト（仕様漏れ防止） |
| `RTK.md` / `CLAUDE.md` | RTK（トークン最適化プロキシ）のグローバル指示 |
| `.claude.json` | MCP サーバ設定（headroom / serena） |
| `settings.json` | 共有設定（フック / 言語 / プラグイン等） |

## 使い方

各ファイルを自分の `~/.claude/` 配下にコピー（またはシンボリックリンク）して利用します。

- `settings.json` の `hooks` に書かれた `rtk-rewrite.sh` のパスは各自の環境（`$HOME`）に合わせて調整してください。
- `settings.local.json`（ローカル固有の権限上書き）は共有していません。各自で用意します。
- RTK / serena / headroom など外部ツールは別途インストールが必要です。

## 自走開発フロー

`automation/README.md` を参照。`/loop` でコマンドを回す Tier 1 方式を採用しています。

```
/loop /epic-flow <epic番号 or 大要件>   # エピック分解→自律実装→統合
/loop /ci-babysit develop               # open PR の CI 巡回・nightly 監視
/loop /backlog-pull ready               # ready ラベルの Issue を1件ずつ自走
```
