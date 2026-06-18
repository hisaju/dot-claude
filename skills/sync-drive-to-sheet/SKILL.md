---
name: sync-drive-to-sheet
description: Google Driveフォルダ内のファイルと管理スプレッドシートを同期し、台本シートのリンクもセットする
---

Google Driveフォルダ内のファイルと管理スプレッドシートを同期するスキルです。
以下の引数を受け取ります（スペース区切り）：

$ARGUMENTS の形式:
  <DriveフォルダURL> <管理シートURL> <台本シートURL（任意）>

## 手順

### Step 1: DriveフォルダURL からフォルダIDを抽出し、ファイル一覧を取得
- URLからフォルダIDを抽出する（`/folders/`の後ろの部分）
- `gws drive files list` でファイル名とwebViewLinkを取得する
  ```
  gws drive files list --params '{"q": "'\''{フォルダID}'\'' in parents", "fields": "files(name,webViewLink)"}'
  ```

### Step 2: 管理シートURLからスプレッドシートIDを抽出し、シート情報を取得
- URLからスプレッドシートIDを抽出する（`/d/`と`/edit`の間の部分）
- URLに `gid=` がある場合、そのgidに対応するシート名を特定する
- `gws sheets spreadsheets get` でシート一覧を取得
  ```
  gws sheets spreadsheets get --params "{\"spreadsheetId\": \"ID\", \"fields\": \"sheets.properties\"}"
  ```

### Step 3: 管理シートのI列を読み取る
- `gws sheets spreadsheets values get` でI列とJ列を読み取る
- **注意**: `--params`にJSON文字列を渡す際、日本語シート名はダブルクォートエスケープ（`\"`）で囲む。シングルクォートの `--params '{}'` 形式だと日本語が壊れるため、必ずシェルスクリプトファイル経由で実行する

### Step 4: I列の値とDriveファイル名をマッチング
- 完全一致でなく、部分一致やキーワードベースでマッチングする
- I列の値がDriveファイル名に含まれている、またはファイル名のキーワードがI列に含まれている場合にマッチとする
- マッチ結果をユーザーに一覧表示して確認を求める

### Step 5: マッチしたファイルのリンクをJ列にセット
- `gws sheets spreadsheets values update` で書き込む
- **注意**: valueInputOptionは`RAW`を使用する
- 既にJ列に値がある場合は上書きしない（空セルのみ更新）
- 書き込みコマンドはシェルスクリプトファイル経由で実行する（日本語エスケープ対策）
  ```bash
  cat <<'SCRIPT' > /tmp/gws_update.sh
  #!/bin/bash
  gws sheets spreadsheets values update \
    --params "{\"spreadsheetId\": \"ID\", \"range\": \"シート名!範囲\", \"valueInputOption\": \"RAW\"}" \
    --json '{"values": [["value1"],["value2"]]}'
  SCRIPT
  bash /tmp/gws_update.sh
  ```

### Step 6: 台本シートURLが指定されている場合
- 台本シートのスプレッドシートID・gidを抽出する
- 台本シートのA-C列を読み取り、B列が「タイトル」の行を探してタイトルとその行番号を特定する
- 管理シートのI列の値と台本シートのタイトルをマッチングする
- マッチした台本のセルへのリンクを生成する
  ```
  https://docs.google.com/spreadsheets/d/{スプレッドシートID}/edit?gid={gid}#gid={gid}&range=A{行番号}
  ```
- 管理シートのN列にリンクをセットする

### 重要な注意事項
- gws CLIでの日本語シート名の取り扱い: `--params`はダブルクォートエスケープで、シェルスクリプトファイル経由で実行する
- `gws sheets +read`ヘルパーは日本語シート名でエラーになるため、`gws sheets spreadsheets values get`を使用する
- 書き込み前に必ずマッチ結果をユーザーに確認する
- 既存データがあるセルは上書きしない
