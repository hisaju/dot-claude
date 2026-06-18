# 自走ルーチン運用（Tier 1 — `/loop` インタラクティブ）

ループエンジニアリング・ハーネスの自走は **Tier 1 = インタラクティブセッション内の `/loop`** で回す。

## なぜ Tier 1（`claude -p` を使わない）か

- **`claude -p`（ヘッドレス）= 別枠 Agent SDK クレジット**を消費する（2026/6/15 課金分離。Routines /
  Agent SDK / GitHub Actions と同枠）。※細部は第三者情報ベースで確証は弱いが、方針として回避する。
- **サブスク枠（セッション上限）を使うのはインタラクティブセッションだけ。** よって自走は
  **対話セッション内で `/loop`** を回す形にする（cron→`claude -p` の無人方式=Tier 2 方式A は別枠課金に
  なるため不採用。runner / launchd plist は削除済み）。
- 代償: **完全無人ではない**（セッションが開いている必要があり、Mac/セッションを閉じると止まる）。
  得るもの: 別枠クレジットを食わない + ローカルの全ハーネス（agents/commands）が使える。

## 使い方

普通に Claude Code の対話セッションを開いて、`/loop` に各コマンドを渡す:

```
/loop /epic-flow <epic番号 or 大要件>   # エピックを分解→自律実装→統合まで自走（再開可能）
/loop /ci-babysit develop               # open PR の CI 巡回・flaky 再実行・nightly 赤で fix Issue 起票
/loop /backlog-pull ready               # ready ラベルの Issue を1件ずつ /issue-flow で自走
```

- `/loop` の各 tick は「状態を棚卸し → 1ステップ進める → 外部(GitHub/git/.dev-flow)に残して戻る」。
  ScheduleWakeup で間隔を空け、**コンテキストを焼かずに**再入する。
- epic-flow は **冪等・再開可能**（state = `.dev-flow/epic-plan-*.md` + GitHub 子チェックリスト + 子 PR 状態）。
  中断・コンテキスト切れをまたいで「未マージの子」から再開する。
- **停止条件**（暴走防止）: epic-flow の Phase A 分解承認 / Phase C develop マージ承認に達したら停止して
  人間に承認を仰ぐ（味見は人間）。子が 4round 超過 / 解決不能コンフリクトでも停止しエスカレーション。
  全子マージ済み＝ゴール到達で loop 終了。

## 「無人っぽさ」も欲しい場合（任意・上級・脆い）

`teammateMode: tmux` を利用し、常駐の対話 `claude` セッションを tmux で立てておき、cron から
`tmux send-keys` で `/ci-babysit develop` 等を打ち込む。セッション自体は対話なので**サブスク枠**のまま
起動を無人化できるが、セッション死活・コンテキスト肥大に弱く常用は要注意。

## 権限（`.claude/settings.local.json`）

本体リポジトリ `<REPO>/.claude/settings.local.json`（gitignore 済み・チーム非共有）に、自走時に
gh/git/docker の承認プロンプトを減らす allow ルールを置いてある（committed `.claude/settings.json` と union）。

- allow（追加分）: `gh pr checks/ready/create/edit`, `gh run list/view/rerun`,
  `gh issue create/edit/comment`, `git fetch/checkout/switch/pull/add/commit/merge/rebase/stash`,
  `git push`（feature/* のみ）, `docker compose up/run/exec`（テスト実行）。
- deny（二重封鎖）: `gh pr merge`, `gh api`, develop/main 直 push, force-push, `reset --hard`。

> `/loop` は対話セッション内で動くため、allowlist 外のツールは（ヘッドレスのように自動 deny されず）
> その場であなたに承認を求められる。承認すれば続行する。

## 関連

- コマンド定義: `~/.claude/commands/{issue-flow,epic-flow,ci-babysit,backlog-pull}.md`
- エージェント: `~/.claude/agents/{planner,developer,tester,spec-reviewer,code-reviewer,security-reviewer}.md`
- ガードレールの考え方（Tier 3）: `~/Documents/loop-engineering-勉強会/ループエンジニアリング.md` 11章
