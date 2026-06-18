---
description: 指定ラベル（既定 ready）の open Issue を優先/依存順に 1 件拾い、/issue-flow で自走実装して Draft 解除（ready PR）まで進める。develop へのマージはしない（味見は人間）。/schedule での無人トリガ向けのバックログ自走。
argument-hint: [ラベル（既定: ready）]
---

バックログ自走ルーティン。**「次にやるべき Issue」を 1 件拾って `/issue-flow` で完了（ready PR）まで進める**。develop へのマージはしない（issue-flow は `gh pr ready` で終わる＝マージ判断＝味見は人間）。`/schedule`（cron）からの無人実行を想定。

対象ラベル = `$ARGUMENTS`（無ければ `ready`）。

## 事前チェック
- Git リポジトリ + GitHub リモート / `gh auth status`（不在なら報告して終了）

## やること（1 周 = 1 Issue）

1. **対象 Issue の選定**:
   - `gh issue list --label <ラベル> --state open --json number,title,labels,createdAt` で候補取得
   - 既に **open PR が紐づく Issue（実装中）は除外**（`gh pr list --search "<issue番号>"` / `Closes #` 参照で確認）
   - 残りから **1 件**選ぶ（優先度ラベルがあれば優先、無ければ古い順）。**1 周 1 件**（並行で複数自走させない＝コスト/衝突抑制）
   - 候補が無ければ「処理対象なし」で終了
2. **依存チェック**: その Issue が他 Issue の完了に依存する旨（本文に `Depends on #` 等）があり、未完了なら**スキップ**して次候補へ
3. **自走実装**: 選んだ Issue を **`/issue-flow <番号>`** で回す（dev→tester→spec/code/security review、最大4round）。base はリポジトリ既定（develop）
4. **完了時**: ready PR まで到達したら**報告**（PR URL）。**develop へはマージしない**（人間が CI green を確認してマージ＝味見）
5. **未完了時**: 4round 超過 / ブロッカーなら停止して**エスカレーション報告**（次周で人間が判断）

## ガードレール
- **1 周 1 Issue**（無人で大量並行させない。トークン/コスト・衝突を抑える）
- **develop/main へマージしない**。issue-flow の `gh pr ready` で止める
- ラベルは入力で制御（誤って広いラベルを拾わない。既定 `ready` のみ）
- 進捗が無い周が続く / budget 逼迫時は停止して報告（暴走防止）

## 出力（1 周の要約）
- 拾った Issue（番号・タイトル）/ issue-flow の結果（ready PR or エスカレーション）/ 対象が無ければ「なし」

## 自走トリガ（Tier 1 = `/loop`・サブスク枠）
```
# 対話セッション内で ready の Issue を1件ずつ自走（ScheduleWakeup で間隔を空ける）
/loop /backlog-pull ready
```
- **`/schedule`（クラウド routine）や cron→`claude -p` は使わない**: ヘッドレス実行は別枠 Agent SDK
  クレジットを消費する（2026/6/15 課金分離）。サブスク枠で回すため、自走は**対話セッション内の `/loop`**
  に一本化する（完全無人ではない＝セッションが開いている必要あり）。
- 注意: 1 Issue = dev + 複数レビュー round でトークン消費が大きい。`/loop` の各 tick は **1 Issue** に留め、
  ready PR は人間がレビュー・マージ（味見）する前提。運用詳細は `~/.claude/automation/README.md`。
