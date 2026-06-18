---
description: ISSUE駆動の開発フロー。developer↔tester を最大4回往復させ、tester OK後に spec-reviewer / code-reviewer（+セキュリティ差分なら security-reviewer）で intent・正確性・脆弱性を叩き、全 PASS なら Draft 解除して完了、超過なら停止してエスカレーション。
argument-hint: <issue-number>
---

ISSUE #$1 を developer・tester・spec-reviewer・code-reviewer・security-reviewer のループで完了まで導く**オーケストレーター**。

重要: subagent 同士は直接通信できない。各 subagent は結果を**このメインセッションに返すだけ**。
したがって往復は、**ここ（親）が順に呼び出し、戻り値で分岐するループ**として実装する。
状態の受け渡しは「戻り値テキスト」と `.dev-flow/` 配下のファイル（`feedback-$1.md`=tester / `spec-gaps-$1.md`=spec-reviewer / `code-review-$1.md`=code-reviewer / `security-review-$1.md`=security-reviewer）のみ。

役割分担（重複させない）:
- **tester**: 書かれた AC vs 実装（テスト・画面確認）→ OK/NG
- **spec-reviewer**: AC 自体の取りこぼし＝intent 未達 / 波及漏れ（`~/.claude/ripple-checklist.md` 観点）→ PASS/GAP
- **code-reviewer**: コードの正確性（blocking）+ 品質（advisory）→ CLEAN/BLOCKING
- **security-reviewer**: 脅威モデリング（認可・越権・インジェクション・シークレット・トークン等）→ SECURE/VULN。**セキュリティ差分時のみ起動**

### security-reviewer の起動条件
子/Issue の差分が次に触れる場合のみ起動する: auth / `@PreAuthorize` / controller / repository・SQL / Cognito / config・secrets・env / ファイルアップロード / テナント跨ぎデータアクセス。純粋な docs / UI コピー / テストのみの差分では起動しない（`git diff --name-only <ベース>...HEAD` で判定。Issue に planner の `security: 要/不要` 判定があれば優先）。

## 事前チェック
- `$1` が空/非数値なら使い方を表示して終了
- カレントが Git リポジトリか確認

## ループ（最大4回）
1. **初回実装**: `developer` を Task で起動し ISSUE番号 `$1` を渡す。戻り値から **ブランチ名・PR URL・テスト実行コマンド** を控える
2. 以下を **最大4回** 繰り返す（round = 1..4）:
   - **a. tester** を起動（ISSUE番号 `$1` / ブランチ名 / テスト実行コマンド）。verdict で分岐:
     - **NG** → `developer` を「修正モード」で起動（`.dev-flow/feedback-$1.md` を読ませる）→ 次の round へ
     - **OK** → b へ
   - **b. レビュアーを並列起動**（独立なので 1 メッセージで同時に）: **spec-reviewer** + **code-reviewer**（常時）+ **security-reviewer**（上記セキュリティ差分条件を満たす時のみ）。各 verdict を集約:
     - **spec=GAP または code=BLOCKING または security=VULN**（=blocking 指摘あり）→ 指摘を集約して `developer` を「修正モード」で起動（該当の `.dev-flow/*-$1.md` を読ませる）。spec の GAP は**追加 AC を ISSUE 本文に追記**。→ 次の round へ
     - **spec=PASS かつ code=CLEAN かつ security=SECURE（or 非起動）** → `developer` を「最終化モード」で起動（`gh pr ready` で Draft 解除）→ 完了報告して**終了**
   - **advisory（code-reviewer の品質指摘）は finalize をブロックしない**。記録し、重要なら別 Issue 化（nitpick 無限ループを避ける）
3. **4回試しても全 PASS に到達しなければ停止**し、以下を私に提示してエスカレーション:
   - 各 round の tester / spec / code / security verdict と要点
   - 残っている blocking 項目（`.dev-flow/feedback-` / `spec-gaps-` / `code-review-` / `security-review-$1.md`）
   - ブランチ名・PR URL（Draft のまま）

## 学習の蓄積（仕様漏れを次回減らす）
- spec-reviewer が GAP を出した時、またはユーザーが仕様漏れを指摘した時は、**その「型」を `~/.claude/ripple-checklist.md` §7 に 1 行追記**する（恒久的なチェック項目化）。これがチェックリストを育てる唯一の仕組み。

## 注意
- テスト/devサーバ等のコマンドはここにハードコードしない。各 subagent/skill が実行時に検出し、不明なら質問する
- ループ回数・各 round の各 verdict を逐次ユーザーに見せる
- レビュアー（spec/code/security）は **tester OK の後だけ**回す（NG のうちは実装が固まっておらず無駄打ち）
- 大きいエピックを自律で回すなら `/epic-flow` を使う（本コマンドを子タスクごとに内部で回す）
