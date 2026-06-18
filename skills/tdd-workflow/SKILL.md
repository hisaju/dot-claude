---
name: tdd-workflow
description: 受け入れ条件からTDD（Red→Green→Refactor）で小さく実装する手順。テスト/Lintランナーは実行時にリポジトリから検出する。ハードコードしない。
---

受け入れ条件を満たす実装を、TDDで小さく安全に回す手順。

## サイクル（1機能ずつ）
1. **Red**: 対象の受け入れ条件（AC）を1つ選び、それを満たさないことを示す**失敗するテストを先に書く**
2. **Green**: テストを通す**最小限の実装**を行う
3. **Refactor**: 重複排除・命名整理。テストは緑のまま保つ
- 大きなACは複数の小さなテストに分割し、AC全体が緑になるまで繰り返す

## テスト/Lintコマンドの検出（ハードコード禁止）
設定ファイルを調べて特定する。複数該当すれば併用:
- **パッケージマネージャ**: `pnpm-lock.yaml`→pnpm / `yarn.lock`→yarn / `package-lock.json`→npm / `bun.lockb`→bun
- **JS/TS**: `package.json` の `scripts.test` / `scripts.lint`（無ければ test の有無も確認）
- **Python**: `pyproject.toml`・`pytest.ini`・`tests/` → `pytest`。lint は ruff/flake8 等を設定から判断
- **Go**: `go.mod` → `go test ./...`、`go vet ./...`
- **Ruby**: `Gemfile` → `bundle exec rspec`、`bundle exec rubocop`
- **Make等**: `Makefile` の `test`/`lint` ターゲット
- いずれも特定できなければ**推測せず、使うコマンドをユーザーに質問する**

## 完了条件
- 対象ACに対応するテストがすべて緑
- 既存テストを壊していない（全テスト実行で確認）
- Lintエラーが無い
