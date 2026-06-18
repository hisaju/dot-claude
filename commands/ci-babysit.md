---
description: open PR の CI を巡回し、flaky を再実行、green でマージ可能なものを報告、赤が本物なら原因を要約。develop の nightly e2e が赤なら fix Issue を自動起票。develop/main へのマージは行わない（味見は人間）。/schedule での無人トリガ向け。
argument-hint: [base ブランチ（既定: develop）]
---

CI の番人ルーティン。**読み取り + 再実行 + Issue 起票 + 通知に留め、develop/main へのマージは絶対にしない**（味見=マージ判断は人間）。`/schedule`（cron）からの無人実行を想定し、**冪等・短時間**で 1 周する。

base ブランチ = `$ARGUMENTS`（無ければ `develop`）。

## 事前チェック
- Git リポジトリ + GitHub リモートか確認（無ければ報告して終了）
- `gh auth status` が通るか（headless 実行で auth 不在なら、その旨を報告して終了。秘密情報は出力しない）

## やること（1 周）

### 1. open PR の CI 巡回
- `gh pr list --base <base> --state open --json number,title,isDraft,headRefName` で対象を取得
- 各 PR の必須チェックを確認（`gh pr checks <n>`。リポジトリの必須チェックを動的に。例: build-test/build-check/unit-test、main 向けは +e2e-test）
- 状態ごとに対応:
  - **全 green かつ Draft でない** → 「マージ可能」リストに入れて**報告**（**マージはしない**）
  - **flaky で赤**（既知の flaky なテスト = 認証/ダウンロード/タイミング等で、当該 PR の差分と無関係）→ 失敗ジョブを **1 回だけ再実行**（`gh run rerun <run-id> --failed`）。再実行済みのものは再々実行しない（無限ループ防止）
  - **本物の赤**（差分起因と判断できる）→ 失敗の要点（ファイル/テスト名/エラー）を 2〜3 行で要約し**報告**（自動修正はしない。必要なら人間が `/issue-flow` で対処）
  - **Draft / pending** → スキップ（次周で再確認）

### 2. develop の nightly e2e 監視
- `e2e-nightly.yaml`（Issue #1729）の最新実行結果を確認（`gh run list --workflow=e2e-nightly.yaml -L 1`）
- **赤**かつ**同一原因の fix Issue が未起票**なら、**fix Issue を 1 件起票**（`issue-new` フォーマット。タイトルに日付、本文に失敗テスト/ジョブ URL/要点、ラベルに `bug`/`ci` 等があれば付与）。冪等性: 既に同タイトル/同原因の open Issue があれば**起票しない**（`gh issue list --search` で重複チェック）

## ガードレール
- **develop/main への push・マージは行わない**（`gh pr merge` 禁止）。本ルーティンは「監視・再実行・起票・通知」のみ
- 再実行は **PR/ワークフローあたり 1 周 1 回まで**（flaky の無限再実行を防ぐ）
- `--admin` 等で必須チェックをバイパスしない（git-workflow 規約）
- 出力に秘密情報・トークンを含めない

## 出力（1 周の要約）
- マージ可能 PR（番号・タイトル）/ 再実行した PR / 本物の赤 PR（要点）/ nightly 起票した Issue
- 何もなければ「変化なし」。次周で再確認する旨

## 自走トリガ（Tier 1 = `/loop`・サブスク枠）
```
# 対話セッション内で自己ペース巡回（ScheduleWakeup で間隔を空ける）
/loop /ci-babysit develop
```
- **`/schedule`（クラウド routine）や cron→`claude -p` は使わない**: ヘッドレス実行は別枠 Agent SDK
  クレジットを消費する（2026/6/15 課金分離）。サブスク枠で回すため、自走は**対話セッション内の `/loop`**
  に一本化する。代償としてセッションが開いている必要がある（完全無人ではない）。
- 運用詳細は `~/.claude/automation/README.md`（Tier 1）を参照。
