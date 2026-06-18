---
description: 大きめのエピックを planner で子タスクに分解（人間承認1回）し、各子を issue-flow ループ（dev→tester→spec/code/security review）で自律実装して EPIC ブランチに自動マージ、最後に epic→develop 統合 PR を人間承認で仕上げる自律オーケストレーター。再開可能（冪等）で /loop による自走に対応。
argument-hint: <epic-issue-number | 自然言語の大要件>
---

エピック `$ARGUMENTS` を **分解 → 自律ループ実装 → 統合** で完遂する**オーケストレーター**。
人間の介入は **2 点だけ**: ① Phase A の分解承認 ② Phase C の epic→develop マージ承認。間（Phase B）は無人で進む。

重要: subagent 同士は直接通信できない。各 subagent は結果を**このメインセッション（親）に返すだけ**。親が順に呼び出し戻り値で分岐する。状態の受け渡しは戻り値テキストと `.dev-flow/` 配下ファイルのみ。

**再開可能・冪等**: 本コマンドは**何度呼ばれても安全**に設計する。既に進んだ分は作り直さず、**未完了の最初の地点から再開**する（`/loop` での自走の前提。下記「状態と再開」）。

エージェント: `planner`(分解) / `developer`(実装) / `tester`(AC vs 実装) / `spec-reviewer`(intent/波及) / `code-reviewer`(正確性/品質) / `security-reviewer`(セキュリティ・条件起動)。

## 事前チェック
- `$ARGUMENTS` が空なら使い方を表示して終了
- カレントが Git リポジトリで GitHub リモートがあるか確認
- ベースブランチを特定（`develop` 優先、無ければ `main`）

## 状態と再開（resume）— 冪等性

**起動のたびに、まず「これは新規か再開か」を判定する。** 状態は外部（GitHub + git + `.dev-flow/`）に持ち、メモリに依存しない（モデルは忘れる・リポジトリは忘れない）:

| 状態 | 判定方法 |
| --- | --- |
| 分解済みか | `.dev-flow/epic-plan-<id>.md` が存在 / 入力が既存 epic Issue 番号 |
| エピック Issue | `gh issue view <番号>`（自然言語入力時はタイトル/ラベルで既存を検索） |
| 子 Issue 群 | エピック本文の子チェックリスト / `Epic #<n>` 参照で検索（`gh issue list --search`） |
| epic ブランチ | `git ls-remote --heads origin epic/<n>-*` |
| 各子の進捗 | 子 PR の状態（`gh pr list`）: **マージ済み=完了** / open Draft=実装中（再開）/ 無し=未着手 |

**再開ルール（冪等性の核）**:
- `.dev-flow/epic-plan` と子 Issue が**既にあれば Phase A（分解・承認・起票）をスキップ** — 再分解も再承認も再起票もしない
- epic ブランチが**既にあれば再作成しない**（fetch のみ）
- **マージ済みの子はスキップ**。open な子 PR があれば**その issue-flow ループを途中から再開**（最初からやり直さない）
- 何かを作る前に必ず存在確認（epic Issue / 子 Issue / ブランチ / 子 PR の重複作成を防ぐ）
- **未マージの子のうち依存順で最初のもの**から処理を続ける。全子マージ済みなら Phase C へ

---

## Phase A — 分解（人間承認 1 回・唯一の必須チェックポイント）

> **再開時はスキップ**: `.dev-flow/epic-plan-<id>.md` + 子 Issue が既存なら Phase A は完了済み。再分解・再承認・再起票せず Phase B へ進む。

1. **planner を起動**し `$ARGUMENTS`（epic Issue 番号 or 自然言語の大要件）を渡す。planner が分解案（子タスク一覧・依存DAG・各子 AC+波及+intent・PR規模・各子の `security: 要/不要`）を `.dev-flow/epic-plan-<識別子>.md` に構造化して返す
2. planner が「人間に確認すべき点」を返したら、**AskUserQuestion で確認**してから次へ
3. 分解案を**ユーザーに提示し承認を取る**（子タスク一覧・依存順・各 AC 要約・想定規模）。CLAUDE.md「プラン承認後は Issue 登録」に従い、**承認まで Issue 起票も実装もしない**
4. 承認後（起票順を厳守: **エピック → 子 → ブランチ**）:
   1. **エピック Issue を確定**:
      - 入力が**既存 epic Issue 番号**の場合: それを親エピックとする（新規起票しない）。必要なら本文に「子タスクチェックリスト」節を追記
      - 入力が**自然言語の大要件**の場合: **まとめ役のエピック Issue を 1 件起票する**（必須）。タイトル = 要件サマリ、本文 = ゴール/intent + **子タスクのチェックリスト**（`- [ ] 子: <タイトル>`）。ラベルに `epic` 等があれば付与
   2. **子 Issue 群を起票**（`issue-new` フォーマットの AC 形式）。各子の本文に **親参照 `Epic #<epic番号>`** を記載し、planner の `security: 要/不要` をメモ/ラベルで保持。起票後、**エピック Issue の子チェックリストに各子 Issue へのリンク（`#<子番号>`）を反映**
   3. **EPIC ブランチ `epic/<epic番号>-<slug>` を ベースブランチ（develop）から作成・push**（番号はエピック Issue のもの）

---

## Phase B — 自律ループ（承認後は無人。依存順に各子を処理）

**着手前に進捗を棚卸し**（再開対応）: 各子 PR の状態を `gh pr list`/`gh issue` で確認し、**マージ済みの子はスキップ**。未マージの子を依存順に並べ、先頭から処理する。

各（未マージの）子タスクについて、以下を回す:

0. **再開判定**: その子の PR が既に open なら新規作成せず**その issue-flow ループを途中から再開**（直近の round 状態は `.dev-flow/feedback-`/`spec-gaps-`/`code-review-`/`security-review-<子>.md` を読んで把握）。PR が無ければ 1 から
1. **最新化**: `git fetch origin <epicブランチ>`。子 feature ブランチ `feature/<子issue>-<slug>` を **origin/<epicブランチ> から**作成（epic が進んでいれば最新を取り込む）。既に着手済みの子を再開する場合は最新 epic に rebase
2. **issue-flow ループを base=epicブランチ で実行**（`/issue-flow` と同じループを内部実行）:
   - `developer` 初回実装（子 issue 番号 / **PR の base は epicブランチ** を明示）→ Draft PR
   - 最大4回: `tester` → OK なら（`spec-reviewer` + `code-reviewer` + 条件で `security-reviewer`）を並列起動 → blocking（GAP/BLOCKING/VULN）あれば `developer` 修正、無ければ最終化（`gh pr ready`）
   - security-reviewer の起動条件は issue-flow と同じ（auth/controller/SQL/Cognito/config/secrets/upload/テナント跨ぎの差分時。planner の `security` 判定を優先）
3. **CI 確認**: 子 PR の必須チェック（`build-test`/`build-check`/`unit-test` 等、リポジトリの必須チェックを動的に確認）green を待つ。flaky は再実行
4. **子 PR を epic に自動マージ（Squash）** → 次の子へ
5. **進捗可視化**: 着手中の子・各 round の verdict・マージ完了を逐次ユーザーに見せる
6. **停止条件**: ある子が 4 round で全 PASS に至らない / 解決不能なコンフリクト → **その子で停止**し、残り子の続行可否をユーザーに提示してエスカレーション（他の独立子は続行してよいか確認）

---

## Phase C — 統合（人間承認・最終ゲート）

1. 全子完了後、`git fetch origin develop`。**develop が epic より進んでいれば、epic に origin/develop をマージして衝突解消**（changelog/docs/共通ファイルの 3-way は両側の意図を統合。Liquibase 採番・パンくず・seed 等の衝突に注意）。解消後 epic に push
2. **epic→develop の統合 PR を作成**（base=develop）。本文に各子 PR と AC 対応をまとめる。CI 必須チェック（build-test/build-check/unit-test）green を確認（`e2e-test` は develop 向け PR では走らない＝リリース develop→main で担保。Issue #1729）
3. **epic→develop のマージは人間承認**（本番経路ゲート）。マージ戦略は **Merge Commit**（git-workflow 規約）。green かつ承認後にマージ
4. マージ後: エピック Issue の子チェックリストが全て閉じている（各子 PR が `Closes #<子>` で自動クローズ）ことを確認し、**エピック Issue をクローズ**、epic ブランチを削除

> `git push --force`（rebase 後など）は deny ルール対象。force-push が要る場面は**ユーザーに実行を依頼**する（コマンドを提示）。

---

## /loop での自走（heartbeat / Tier 1）

本コマンドは**再開可能・冪等**なので、`/loop` で自走できる:

```
/loop /epic-flow <epic番号 or 大要件>     # 自己ペースで再入・継続
```

- **各 tick の役割**: 1 回の発火で「状態を棚卸し → 未完了の最初の地点を 1 ステップ進める → 状態を外部（GitHub/git/.dev-flow）に残して戻る」。次の tick が**再開ルール**で続きを進める（同じ子を二重実装しない）
- **CI 待ちはブロックしない**: 子 PR の CI 待ちは、長時間ブロックせず「pending のまま戻る」→ 次の tick で再確認。短時間ポーリングが要るなら ScheduleWakeup/Monitor を使い**コンテキストを焼かない**
- **ループの停止 / 一時停止条件（重要）**:
  - **Phase A の分解承認**に達したら **loop を止めてユーザーに承認を仰ぐ**（自動承認しない＝味見）
  - **Phase C の epic→develop マージ承認**でも同様に**停止して承認を仰ぐ**
  - ある子が **4 round 超過 / 解決不能コンフリクト**なら停止しエスカレーション
  - **全子マージ済み かつ Phase C 完了**＝ゴール到達で **loop 終了**（無限に回さない）
- **ガードレール**: トークン/コスト budget・時間上限を意識し、進捗が無い tick が続く場合は停止して報告（暴走防止）。`/loop` の各 tick で「今 tick で何を進めたか」を 1 行で可視化

> 自律を上げるほど **検証・停止条件・人間エスカレーション**を強くする（Loop Engineering の原則）。develop への反映（味見）は heartbeat 化後も**人間承認を維持**する。

## 学習の蓄積
- spec-reviewer が GAP、または人間が仕様漏れを指摘したら、その「型」を `~/.claude/ripple-checklist.md` §7 に 1 行追記（次エピックの planner / issue-new の波及分析で予防）。

## 注意
- テスト/devサーバ等のコマンドはハードコードしない（各 subagent が実行時に検出）
- **大量の subagent を起動するためトークンコストが高い**。エピック規模での利用を前提とし、子・round ごとに進捗を可視化して暴走を防ぐ
- 単一 ISSUE だけ回したいときは `/issue-flow <番号>` を使う（本コマンドはそれを子ごとに束ねる上位）
