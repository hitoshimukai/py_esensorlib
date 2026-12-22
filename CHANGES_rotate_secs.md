# `--rotate_secs` / `--no_data_timeout` / `--secs 0` / `--legacy_fname` / `--pps_time` 変更箇所一覧

- ブランチ: `feature/rotate-secs`(ベース: `main` の `0c942456`)
- 行番号は、`main` の変更後ファイルのものです(2026-12-22、`--pps_time` 追加時点)。
- 対象は `accl_logger` のみです。`imu_logger` と `vibe_logger` は変更していません。

## 追加したオプション

| オプション | 既定値 | 内容 |
|---|---|---|
| `--rotate_secs N` | なし(分割しない) | 時計の N 秒境界で CSV を切り替えます。`3600` で毎正時です。`--max_rows` とは同時に指定できません。 |
| `--no_data_timeout N` | `600`(10分) | センサーデータが N 秒届かないと、エラーログを出して終了コード 1 で終了します。`0` で従来どおり無期限に待ちます。 |
| `--secs 0` | (`--secs` の既定値は従来どおり `5`) | `0` を指定すると、Ctrl-C か `--no_data_timeout` で止まるまで無期限に記録します(2026-12-02 追加)。負の値、`inf`、`nan` はエラーです。 |
| `--legacy_fname` | なし(短いファイル名) | CSV のファイル名を従来の長い形式にします(2026-12-22 追加)。 |
| `--pps_time` | なし(列を追加しない) | 最後に `PcTimeAtPps[unix]` と `PcTimeAtPps[JST]` の 2 列を追加し、Counter の bit 15(1PPS_COUNT)が反転した行にだけホストの時刻を書きます(2026-12-22 追加)。`--counter` が必要です。 |

## 変更箇所

### `src/esensorlib/example/accl_logger.py`

| 行 | 変更内容 |
|---|---|
| 32 | `datetime` を import(`--pps_time` の時刻の書式用) |
| 33 | `itertools` を import(`--secs 0` の無限ループ用) |
| 40 | `accl_fn` を import(例外クラスの参照用) |
| 92 | `--secs` のヘルプに `0` の意味を追記 |
| 207-214 | `--pps_time` を追加 |
| 286-292 | `--legacy_fname` を追加 |
| 294-296 | `--max_rows` を `--rotate_secs` との排他グループに移動 |
| 303-308 | `--rotate_secs` を追加 |
| 310-317 | `--no_data_timeout` を追加 |
| 319-325, 328 | `--rotate_secs` は 1 以上、`--no_data_timeout` は 0 以上、`--secs` は 0 以上の有限値かを検証 |
| 326-327 | `--pps_time` に `--counter` がなければエラー |
| 354-375 | ファイル名をタイムスタンプとタグから作り、設定の略号(`SCL` など)は `--legacy_fname` のときだけ付ける |
| 404-406 | センサーの機種を確認した後、タイムスタンプの次に機種名を入れる(`--legacy_fname` でないとき) |
| 423 | `device_cfg` に `no_data_timeout` を追加 |
| 439-440 | `--secs 0` のとき無期限に記録する `read_forever` を設定 |
| 445, 448-449 | ファイル名の共通部分 `name_suffix` を保持(`set_writer()` が渡したリストを書き換えるためコピーする) |
| 451-452 | `read_sample` の選択と `exit_code` の初期化 |
| 454-464 | `--pps_time` の準備(Counter の位置、追加する 2 列の列名、直前の bit 15) |
| 468-470 | 最初のサンプルを受信してから CSV を作成するよう変更 |
| 471 | 最初のサンプルの受信時刻を記録(`--pps_time` 用) |
| 475-479, 501-503, 517-520 | `set_writer()` に `dev_info=args.legacy_fname` を渡す(出力レートなどをファイル名に入れるのは `--legacy_fname` のときだけ) |
| 480-484, 504-506, 521-523 | ヘッダは列名の行だけを書く(`meta=False`)。`--pps_time` のときは 2 列の列名を追加(`extra_cols`) |
| 486 | `read_forever` なら `itertools.count()` で無期限にループ |
| 488-490 | 現在の時間区分 `rotate_period` を初期化 |
| 493-497 | サンプルの読み出しをループ先頭に移動し、直後に受信時刻を記録 |
| 507-523 | 時間区分が変わったら新しい CSV とヘッダを作成(ファイル名は境界の時刻) |
| 524-539 | `--pps_time` のとき、bit 15 が反転した行にだけ受信時刻を 2 列に書く |
| 542-544 | `NoDataTimeoutError` を捕捉してエラーログを出力し、`exit_code = 1` を設定 |
| 545-546 | `log.write_footer()` の呼び出しを削除(フッターを書かない) |
| 547 | `sys.exit(0)` を `sys.exit(exit_code)` に変更 |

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
| 68-70 | クラスの docstring に `write()` の `extra` を追記 |
| 72-76 | クラスの docstring に `write_header()` の `meta` と `extra_cols` を追記 |
| 122 | `set_writer()` に引数 `dev_info`(既定値 `True`)を追加 |
| 130-132 | docstring に `dev_info` を追記 |
| 141-151 | `dev_info=False` のときは、機種名、出力レート、フィルターをファイル名に入れない |
| 163 | `write()` に引数 `extra`(既定値 `None`)を追加 |
| 172-174 | docstring に `extra` を追記 |
| 185-186 | `extra` があれば、データの後ろに追加する(壊れたバーストの行には付けない) |
| 199-201 | `write_header()` に引数 `meta`(既定値 `True`)と `extra_cols`(既定値 `None`)を追加 |
| 210-214 | docstring に `meta` と `extra_cols` を追記 |
| 448-449 | `extra_cols` があれば、列名の行の後ろに追加する |
| 450-453 | `meta=False` のときは列名の行だけを書く |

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

## `--pps_time` の仕様

GNSS の時刻とサンプルを対応付けるための列です。1PPS モードの Counter は、bit 15(1PPS_COUNT)が 1PPS ごとに反転し、bit 14:0 がサンプルごとに 1 増えます(データシート 4.11 節、6.5 節)。秒の中の位置は Counter から分かりますが、どの秒かは分からないので、秒の先頭の行にホストの時刻を残します。GPS 時刻への換算は gsi-gnss-accel-sw 側の後処理で行います(2026-12-22、gsi-gnss-accel-sw セッション経由のユーザー決定)。

- 最後に次の 2 列を追加します。列名の行にも追加します。どちらも同じ `t = time.time()` から作ります(2 列にしたのは、gsi-gnss-accel-sw セッション経由のユーザーの追加指定)。
  1. `PcTimeAtPps[unix]`: Unix 秒、小数 6 桁(`f"{t:.6f}"`)。例: `1766378463.117664`
  2. `PcTimeAtPps[JST]`: ISO 形式(`datetime.fromtimestamp(t).astimezone().isoformat(timespec="microseconds")`)。例: `2026-12-22T13:41:03.117664+09:00`。ホストのタイムゾーンで書くので、JST になるのはホストが `Asia/Tokyo` のときです。
- `t` は `read_sample()` の直後に取ります。Counter の bit 15 が直前のサンプルから反転した行にだけ 2 列とも書き、ほかの行は 2 列とも空文字です(容量を増やさないため、ユーザー指定)。
- プロセス開始直後の最初のサンプルは、比較対象がないので空です。`--rotate_secs` や `--max_rows` でファイルが変わっても、直前の bit 15 は引き継ぎます。
- 壊れたバーストの行は従来どおりエラーメッセージの行になり、直前の bit 15 も更新しません。反転した直後のサンプルが壊れていた場合は、次の正常な行に時刻が入ります。
- Counter の位置は `accl.burst_fields.index("counter")` で求めます。`--counter` なしで指定すると、引数のエラーになります。
- 指定しなければ、CSV は従来とバイト単位で同じです。

## 確認状況

偽のセンサーと偽の時計で `accl_logger` 全体を動かすテストを行い、20 項目すべて合格しました。

- 確認した内容: 時刻境界での分割と欠損なし、途中で時刻が飛んだ場合の分割、`--max_rows` と分割なしの従来動作、データ途絶時の終了コードと CSV、Ctrl-C、不正な引数、`_get_sample()` の実時間でのタイムアウト
- 未確認: 実機のセンサーと Raspberry Pi での動作

`--legacy_fname` とファイル名の短縮(2026-12-22)は、同じ方法で 7 項目を確認しました。`--rotate_secs`、`--max_rows`、`--tag` なしのそれぞれで、短い名前(機種名入り)と `--legacy_fname` の名前が期待どおりになること、`helper.set_writer()` の既定の動作(`imu_logger` と `vibe_logger` の名前)が変わらないことです。実機では未確認です。

`--pps_time`(2026-12-22)は、Counter の bit 15 を 100 サンプルごとに反転させる偽のセンサーで 17 項目を確認しました。2 列の列名、時刻が反転した行にだけ 2 列とも入り、値が受信直後のホストの時刻であること、毎正時のファイル切り替えをまたいでも新しいファイルの先頭行で正しく判定されること、最初のサンプルが空であること、壊れたバーストで誤判定しないこと、`--noscale` でも動くこと、`--counter` なしでエラーになることです。また、`--pps_time` なしの CSV は、変更前の版とバイト単位で同じでした(3 条件)。実機では未確認です。
