---
name: pr-creation
description: PRを最初は必ずDraftで作成し、テスターOK後にready解除する規約。タイトル/本文テンプレ（Closes #<番号>を含む）、ベースブランチ指定、ラベル付け規約。
---

PR は **最初は必ず Draft** で作成し、テスター OK 後に解除する。

## 作成（Draft）
```
gh pr create --draft --base <ベースブランチ> --title "<title>" --body "<body>"
```
- **ベースブランチ**: `develop` があればそれ、無ければ `main`（さらに無ければ `master`）
- push 前に変更サマリを確認（developer が直前にコミット済みであること）

### タイトル
- `<type>: <簡潔な変更内容> (#<番号>)` 形式（type 例: feat / fix / refactor / test / chore）

### 本文テンプレート
- リポジトリに `.github/PULL_REQUEST_TEMPLATE.md` があれば**それを基にする**
  - テンプレ内のコメント（`<!-- ... -->`）は**必ず削除**する
- 無ければ以下の最小テンプレ:
```
## 概要
<何を・なぜ>

## 変更点
- <主な変更>

## 確認方法
- <テスト実行コマンド / 動作確認手順>

Closes #<番号>
```
- **本文に必ず `Closes #<番号>` を含める**（ISSUEと自動クローズ紐付け）

### ラベル
- ISSUE のラベルを引き継ぐ（`--label`）。type に対応するラベル（bug/enhancement 等）があれば付与

## 解除（テスターOK後）
```
gh pr ready <PR>
```
- developer の「最終化モード」からのみ実行する
