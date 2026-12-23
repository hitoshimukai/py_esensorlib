# `--rotate_secs` / `--no_data_timeout` / `--secs 0` / `--legacy_fname` / `--pps_time` 変更箇所一覧

- ブランチ: `feature/rotate-secs`(ベース: `main` の `0c942456`)
- 行番号は、`main` の変更後ファイルのものです(2026-12-23、`--pps_time` を 1 列にした時点)。
- 対象は `accl_logger` のみです。`imu_logger` と `vibe_logger` は変更していません。

## 追加したオプション

| オプション | 既定値 | 内容 |
|---|---|---|
| `--rotate_secs N` | なし(分割しない) | 時計の N 秒境界で CSV を切り替えます。`3600` で毎正時です。`--max_rows` とは同時に指定できません。 |
| `--no_data_timeout N` | `600`(10分) | センサーデータが N 秒届かないと、エラーログを出して終了コード 1 で終了します。`0` で従来どおり無期限に待ちます。 |
| `--secs 0` | (`--secs` の既定値は従来どおり `5`) | `0` を指定すると、Ctrl-C か `--no_data_timeout` で止まるまで無期限に記録します(2026-12-02 追加)。負の値、`inf`、`nan` はエラーです。 |
| `--legacy_fname` | なし(短いファイル名) | CSV のファイル名を従来の長い形式にします(2026-12-22 追加)。 |
| `--pps_time` | なし(列を追加しない) | 最後に `PcTimeAtPps[JST]` の 1 列を追加し、Counter の bit 15(1PPS_COUNT)が反転した行にだけホストの時刻を JST の `YYYY-MM-DD HH:MM:SS.sss` で書きます(2026-12-22 追加、2026-12-23 に 1 列に変更)。`--counter` が必要です。 |

## 変更箇所

### `src/esensorlib/example/accl_logger.py`

| 行 | 変更内容 |
|---|---|
| 32 | `datetime` を import(`--pps_time` の時刻の書式用) |
| 33 | `itertools` を import(`--secs 0` の無限ループ用) |
| 40 | `accl_fn` を import(例外クラスの参照用) |
| 48-49 | 定数 `JST`(UTC+9)を追加(`--pps_time` 用) |
| 95 | `--secs` のヘルプに `0` の意味を追記 |
| 210-217 | `--pps_time` を追加 |
| 289-295 | `--legacy_fname` を追加 |
| 297-299 | `--max_rows` を `--rotate_secs` との排他グループに移動 |
| 306-311 | `--rotate_secs` を追加 |
| 313-320 | `--no_data_timeout` を追加 |
| 322-328, 331 | `--rotate_secs` は 1 以上、`--no_data_timeout` は 0 以上、`--secs` は 0 以上の有限値かを検証 |
| 329-330 | `--pps_time` に `--counter` がなければエラー |
| 357-378 | ファイル名をタイムスタンプとタグから作り、設定の略号(`SCL` など)は `--legacy_fname` のときだけ付ける |
| 407-409 | センサーの機種を確認した後、タイムスタンプの次に機種名を入れる(`--legacy_fname` でないとき) |
| 426 | `device_cfg` に `no_data_timeout` を追加 |
| 442-443 | `--secs 0` のとき無期限に記録する `read_forever` を設定 |
| 448, 451-452 | ファイル名の共通部分 `name_suffix` を保持(`set_writer()` が渡したリストを書き換えるためコピーする) |
| 454-455 | `read_sample` の選択と `exit_code` の初期化 |
| 457-467 | `--pps_time` の準備(Counter の位置、追加する列名、直前の bit 15) |
| 471-473 | 最初のサンプルを受信してから CSV を作成するよう変更 |
| 474 | 最初のサンプルの受信時刻を記録(`--pps_time` 用) |
| 478-482, 504-506, 520-523 | `set_writer()` に `dev_info=args.legacy_fname` を渡す(出力レートなどをファイル名に入れるのは `--legacy_fname` のときだけ) |
| 483-487, 507-509, 524-526 | ヘッダは列名の行だけを書く(`meta=False`)。`--pps_time` のときは列名 `PcTimeAtPps[JST]` を追加(`extra_cols`) |
| 489 | `read_forever` なら `itertools.count()` で無期限にループ |
| 491-493 | 現在の時間区分 `rotate_period` を初期化 |
| 496-500 | サンプルの読み出しをループ先頭に移動し、直後に受信時刻を記録 |
| 510-526 | 時間区分が変わったら新しい CSV とヘッダを作成(ファイル名は境界の時刻) |
| 527-543 | `--pps_time` のとき、bit 15 が反転した行にだけ受信時刻を JST で書く |
| 546-548 | `NoDataTimeoutError` を捕捉してエラーログを出力し、`exit_code = 1` を設定 |
| 549-550 | `log.write_footer()` の呼び出しを削除(フッターを書かない) |
| 551 | `sys.exit(0)` を `sys.exit(exit_code)` に変更 |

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

- 最後に列 `PcTimeAtPps[JST]` を 1 列追加します。列名の行にも追加します。
- 値は、`read_sample()` の直後に取った `t = time.time()` を、JST の `YYYY-MM-DD HH:MM:SS.sss` で書いたものです。例: `2026-12-22 13:41:03.117`。コードは `datetime.fromtimestamp(t, JST).replace(tzinfo=None).isoformat(sep=" ", timespec="milliseconds")` です。
  - ホストのタイムゾーン設定に関係なく、常に JST(UTC+9)で書きます。値に時差の表記がないためです(2026-12-23、ユーザー指定)。
  - ミリ秒未満は切り捨てます。四捨五入すると、`.9995` 秒以上で秒が繰り上がり、1PPS の秒と食い違うためです。
  - 当初は `PcTimeAtPps[unix]`(Unix 秒、小数 6 桁)と、マイクロ秒で `+09:00` 付きの `PcTimeAtPps[JST]` の 2 列でした(2026-12-22)。2026-12-23 にユーザーの指定で Unix 秒の列をやめ、この形式の 1 列にしました。
- Counter の bit 15 が直前のサンプルから反転した行にだけ書き、ほかの行は空文字です(容量を増やさないため、ユーザー指定)。
- プロセス開始直後の最初のサンプルは、比較対象がないので空です。`--rotate_secs` や `--max_rows` でファイルが変わっても、直前の bit 15 は引き継ぎます。
- 壊れたバーストの行は従来どおりエラーメッセージの行になり、直前の bit 15 も更新しません。反転した直後のサンプルが壊れていた場合は、次の正常な行に時刻が入ります。
- Counter の位置は `accl.burst_fields.index("counter")` で求めます。`--counter` なしで指定すると、引数のエラーになります。
- 指定しなければ、CSV は従来とバイト単位で同じです。

## 確認状況

偽のセンサーと偽の時計で `accl_logger` 全体を動かすテストを行い、20 項目すべて合格しました。

- 確認した内容: 時刻境界での分割と欠損なし、途中で時刻が飛んだ場合の分割、`--max_rows` と分割なしの従来動作、データ途絶時の終了コードと CSV、Ctrl-C、不正な引数、`_get_sample()` の実時間でのタイムアウト
- 未確認: 実機のセンサーと Raspberry Pi での動作

`--legacy_fname` とファイル名の短縮(2026-12-22)は、同じ方法で 7 項目を確認しました。`--rotate_secs`、`--max_rows`、`--tag` なしのそれぞれで、短い名前(機種名入り)と `--legacy_fname` の名前が期待どおりになること、`helper.set_writer()` の既定の動作(`imu_logger` と `vibe_logger` の名前)が変わらないことです。実機では未確認です。

`--pps_time` は、Counter の bit 15 を 100 サンプルごとに反転させる偽のセンサーで確認しました。1 列にした版(2026-12-23)では 20 項目すべて合格しました。列名(追加は `PcTimeAtPps[JST]` の 1 列だけ)、時刻が反転した行にだけ入ること、値が受信直後のホストの時刻を JST で書いたものであること、書式が `YYYY-MM-DD HH:MM:SS.sss` であること、`TZ=UTC` でも JST で書かれること、`.9996` 秒が `.999` に切り捨てられること、毎正時のファイル切り替えをまたいでも新しいファイルの先頭行で正しく判定されること、最初のサンプルが空であること、壊れたバーストで誤判定しないこと、`--noscale` でも動くこと、`--counter` なしでエラーになることです。また、`--pps_time` なしの CSV は、変更前の版とバイト単位で同じでした(3 条件)。実機では未確認です。
