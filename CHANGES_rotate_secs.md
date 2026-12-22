# `--rotate_secs` / `--no_data_timeout` / `--secs 0` / `--legacy_fname` 変更箇所一覧

- ブランチ: `feature/rotate-secs`(ベース: `main` の `0c942456`)
- 行番号は、`main` の変更後ファイルのものです(2026-12-22 時点)。
- 対象は `accl_logger` のみです。`imu_logger` と `vibe_logger` は変更していません。

## 追加したオプション

| オプション | 既定値 | 内容 |
|---|---|---|
| `--rotate_secs N` | なし(分割しない) | 時計の N 秒境界で CSV を切り替えます。`3600` で毎正時です。`--max_rows` とは同時に指定できません。 |
| `--no_data_timeout N` | `600`(10分) | センサーデータが N 秒届かないと、エラーログを出して終了コード 1 で終了します。`0` で従来どおり無期限に待ちます。 |
| `--secs 0` | (`--secs` の既定値は従来どおり `5`) | `0` を指定すると、Ctrl-C か `--no_data_timeout` で止まるまで無期限に記録します(2026-12-02 追加)。負の値、`inf`、`nan` はエラーです。 |
| `--legacy_fname` | なし(短いファイル名) | CSV のファイル名を従来の長い形式にします(2026-12-22 追加)。 |

## 変更箇所

### `src/esensorlib/example/accl_logger.py`

| 行 | 変更内容 |
|---|---|
| 32 | `itertools` を import(`--secs 0` の無限ループ用) |
| 39 | `accl_fn` を import(例外クラスの参照用) |
| 91 | `--secs` のヘルプに `0` の意味を追記 |
| 276-282 | `--legacy_fname` を追加 |
| 284-286 | `--max_rows` を `--rotate_secs` との排他グループに移動 |
| 293-298 | `--rotate_secs` を追加 |
| 300-307 | `--no_data_timeout` を追加 |
| 309-316 | `--rotate_secs` は 1 以上、`--no_data_timeout` は 0 以上、`--secs` は 0 以上の有限値かを検証 |
| 342-363 | ファイル名をタイムスタンプとタグから作り、設定の略号(`SCL` など)は `--legacy_fname` のときだけ付ける |
| 392-394 | センサーの機種を確認した後、タイムスタンプの次に機種名を入れる(`--legacy_fname` でないとき) |
| 411 | `device_cfg` に `no_data_timeout` を追加 |
| 427-428 | `--secs 0` のとき無期限に記録する `read_forever` を設定 |
| 433, 436-437 | ファイル名の共通部分 `name_suffix` を保持(`set_writer()` が渡したリストを書き換えるためコピーする) |
| 439-440 | `read_sample` の選択と `exit_code` の初期化 |
| 444-446 | 最初のサンプルを受信してから CSV を作成するよう変更 |
| 450-454, 470-472, 484-487 | `set_writer()` に `dev_info=args.legacy_fname` を渡す(出力レートなどをファイル名に入れるのは `--legacy_fname` のときだけ) |
| 455-457, 473, 488 | ヘッダは列名の行だけを書く(`meta=False`) |
| 459 | `read_forever` なら `itertools.count()` で無期限にループ |
| 461-463 | 現在の時間区分 `rotate_period` を初期化 |
| 466 | サンプルの読み出しをループ先頭に移動 |
| 474-488 | 時間区分が変わったら新しい CSV とヘッダを作成(ファイル名は境界の時刻) |
| 492-494 | `NoDataTimeoutError` を捕捉してエラーログを出力し、`exit_code = 1` を設定 |
| 495-496 | `log.write_footer()` の呼び出しを削除(フッターを書かない) |
| 497 | `sys.exit(0)` を `sys.exit(exit_code)` に変更 |

### `src/esensorlib/accl_fn.py`

| 行 | 変更内容 |
|---|---|
| 67-70 | 例外クラス `NoDataTimeoutError` を追加 |
| 1165-1167 | `_get_sample()` の docstring に例外を追記 |
| 1186-1188 | `_cfg` から `no_data_timeout` を取得し、待機開始時刻を記録 |
| 1191-1196 | データ待ちのループでタイムアウトを判定 |

`set_config()` に `no_data_timeout` を渡さない場合の動作は従来と同じです。

### `src/esensorlib/example/helper.py`

| 行 | 変更内容 |
|---|---|
| 61-66 | クラスの docstring に `set_writer()` の `dev_info` を追記 |
| 71-74 | クラスの docstring に `meta` を追記 |
| 120 | `set_writer()` に引数 `dev_info`(既定値 `True`)を追加 |
| 128-130 | docstring に `dev_info` を追記 |
| 139-149 | `dev_info=False` のときは、機種名、出力レート、フィルターをファイル名に入れない |
| 192 | `write_header()` に引数 `meta`(既定値 `True`)を追加 |
| 201-203 | docstring に `meta` を追記 |
| 437-440 | `meta=False` のときは列名の行だけを書く |

既定値は従来と同じなので、`imu_logger` と `vibe_logger` の CSV とファイル名は変わりません。

### `README.md`

fork 元の内容を削除し、fork で追加・変更した部分だけを説明する内容に書き換えました(2026-11-26)。fork 元の説明は、README からリンクしている fork 元の README を参照します。

## 新オプションを指定しなくても変わる動作(`accl_logger` のみ)

- データが 600 秒(10 分)届かないと終了します。従来どおりにするには `--no_data_timeout 0` を指定します。トリガー間隔が 600 秒を超える外部トリガー運用でも指定が必要です。
- CSV は最初のサンプルを受信してから作成します。1PPS が途絶した状態で再起動を繰り返しても、ヘッダだけの CSV は増えません。
- CSV は列名の行(`Sample No.,Flags[dec],...`)とデータ行だけになります。先頭の `#Log esensorlib`、`#Creation Date:`、`#Scaled Data` の 3 行と、末尾のフッター(`#Log End`、`#Sample Count`、`#Output Rate`)は書きません(2026-11-20、ユーザー指定)。
- CSV のファイル名は `<YYYYMMDD-HHMMSS>_<機種名>_<タグ>.csv`(例: `20261110-100000_A370AD10_sensor1.csv`)になります(2026-12-22、ユーザー指定)。`--tag` がなければ `<YYYYMMDD-HHMMSS>_<機種名>.csv`、`--max_rows` を指定すると後ろに `_0000` などが付きます。従来は機種名に加えて、出力レート、フィルター、`SCL` などの略号が入っていました。従来の名前にするには `--legacy_fname` を指定します。

## `--rotate_secs` の仕様

- 2 つ目以降のファイル名は、境界の時刻(`3600` なら `HH0000`)で始まります。1 つ目は起動時刻です。
  - 当初は切り替えた時点の `time.strftime()` を使っていました。`time.strftime()` は時刻を渡さないと C の `time()` を呼び、Linux では粗い時計を読むので、`time.time()` より数 ms 遅れます。1PPS 同期のサンプルは境界の直後に届くため、05 時のファイルが `045959` になっていました(2026-11-11、実機)。
- `Sample No.` はファイルをまたいで連番のままです。
- 列名の行は各ファイルの先頭に書かれます(`--max_rows` と同じ)。フッターは書きません。
- 境界は Unix 時刻基準です。`3600` は日本時間の毎正時に一致しますが、`86400` は日本時間の 9:00 になります。

## 確認状況

偽のセンサーと偽の時計で `accl_logger` 全体を動かすテストを行い、20 項目すべて合格しました。

- 確認した内容: 時刻境界での分割と欠損なし、途中で時刻が飛んだ場合の分割、`--max_rows` と分割なしの従来動作、データ途絶時の終了コードと CSV、Ctrl-C、不正な引数、`_get_sample()` の実時間でのタイムアウト
- 未確認: 実機のセンサーと Raspberry Pi での動作

`--legacy_fname` とファイル名の短縮(2026-12-22)は、同じ方法で 7 項目を確認しました。`--rotate_secs`、`--max_rows`、`--tag` なしのそれぞれで、短い名前(機種名入り)と `--legacy_fname` の名前が期待どおりになること、`helper.set_writer()` の既定の動作(`imu_logger` と `vibe_logger` の名前)が変わらないことです。実機では未確認です。
