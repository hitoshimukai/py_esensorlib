# py_esensorlib(fork)

Epson のセンサー用 Python ライブラリの fork です。Raspberry Pi で M-A370AD10 を 1PPS 同期で連続記録するため、`accl_logger` に機能を追加しています。ユーザーとのやり取りは日本語です。

## リポジトリとブランチ

- `origin` はユーザーの fork(`hitoshimukai/py_esensorlib`)です。fetch は HTTPS、push は SSH(`git@github.com:hitoshimukai/py_esensorlib.git`)です。この Mac には HTTPS の認証情報がなく、`gh` も入っていません。
- `upstream` は元の配布元(`cubicleguy/py_esensorlib`)です。push 権限はありません。
- 作業ブランチだった `feature/rotate-secs` は、2026-11-26 に `main` へマージしました。`main` は upstream に fork の変更を加えた状態です。
- `deploy` は Pi で使うブランチです(ユーザー指定)。`main` から `CLAUDE.md` を削除したものです。`main` の変更は `main` を `deploy` に merge して反映します。`CLAUDE.md` は modify/delete の衝突になるので、`git rm CLAUDE.md` で削除のまま解決します。
- commit と push は、ユーザーに頼まれたときだけ行います。
- ソースと `README.md` の改行コードは CRLF です。編集しても CRLF を保ってください。LF に変わると diff が全行になります。
- `README.md` は fork で追加・変更した部分だけを日本語で説明しています。fork 元の説明は、fork 元の README へのリンクで済ませています。

## 追加した機能(`accl_logger` のみ)

変更したファイルと行の一覧は `CHANGES_rotate_secs.md` にあります。`imu_logger` と `vibe_logger` は変更していません。

- `--rotate_secs N`: 時計の N 秒境界で CSV を切り替えます。`--max_rows` とは同時に指定できません。`--max_rows` は行数で区切るので、欠損があると区切りが時刻からずれます。そのため採用しませんでした。
- `--secs 0`: Ctrl-C か `--no_data_timeout` で止まるまで無期限に記録します(2026-12-02 追加)。ループを `range(num_samples)` から `itertools.count()` に替えるだけです。負の値、`inf`、`nan` はエラーにしています(fork 元では `--secs inf` が `OverflowError` になっていました)。運用の systemd ユニットも `--secs 0` にしました。
- `--no_data_timeout N`: データが N 秒届かないと、終了コード 1 で終了します。既定値は 600 秒(ユーザー指定)で、`0` なら無期限に待ちます。実装は `accl_fn.py` の `_get_sample()` と例外クラス `NoDataTimeoutError` です。
- CSV は最初のサンプルを受信してから作成します。1PPS が途絶したまま再起動を繰り返しても、ヘッダだけの CSV が増えないようにするためです。
- CSV は列名の行とデータ行だけです。`#` で始まるヘッダ 3 行とフッターは書きません(ユーザー指定)。`helper.write_header(meta=False)` で列名の行だけを書き、`write_footer()` は呼びません。`helper` の既定値は従来どおりなので、`imu_logger` と `vibe_logger` は変わりません。
- CSV のファイル名は `<YYYYMMDD-HHMMSS>_<機種名>_<タグ>.csv`(例: `20261110-100000_A370AD10_sensor1.csv`)です(2026-12-22、ユーザー指定)。`--legacy_fname` を付けると、従来の長い名前(機種名、出力レート、フィルター、`SCL` などの略号入り)になります(ユーザー指定で残したオプション)。短い名前では `helper.set_writer(dev_info=False)` で `helper` による挿入を止め、機種名はセンサーの機種を確認した後に `accl_logger` が `accl.info["prod_id"]` から入れています。`helper` の既定値は従来どおりなので、`imu_logger` と `vibe_logger` の名前は変わりません。
- `--pps_time`: 最後の列 `PcTimeAtPps[JST]` に、Counter の bit 15(1PPS_COUNT)が直前のサンプルから反転した行にだけ、受信直後の `time.time()` を `YYYY-MM-DD HH:MM:SS.sss` で書きます(例: `2026-12-22 13:41:03.117`)。ほかの行は空です(容量のため、ユーザー指定)。ホストのタイムゾーンに関係なく常に JST(定数 `JST`、UTC+9)で書き、ミリ秒未満は切り捨てます(秒の繰り上がりを避けるため)。2026-12-23 にユーザーの指定で、Unix 秒の列 `PcTimeAtPps[unix]` をやめてこの 1 列にしました。最初のサンプルは空、ファイルが変わっても直前の bit は引き継ぎ、壊れたバーストでは更新しません。`--counter` が必要です。gsi-gnss-accel-sw の後処理で GPS 時刻に換算するための列です(2026-12-22、gsi-gnss-accel-sw セッション経由の依頼)。追加列は `helper.write(extra=)` と `helper.write_header(extra_cols=)` で渡します。どちらも既定値では従来と同じ出力です。
- `--rotate_secs` の 2 つ目以降のファイル名は境界の時刻から作ります。時刻を渡さない `time.strftime()` は Linux で粗い時計(C の `time()`)を読み、`time.time()` より数 ms 遅れるので、`050000` が `045959` になっていました。

## コードの注意点

- `helper.LoggerHelper.set_writer(to=list)` は、渡されたリストを書き換えます(機種名などを `insert` する)。同じリストを使い回さないでください。
- 変更前の `_get_sample()` は、データが届くまで無期限に待ちます。1PPS が途絶するとセンサーは出力を止めるので、ロガーが止まったままになっていました。`--no_data_timeout` はこの対策です。
- ロガーは、Ctrl-C(SIGINT)を受けるとセンサーをコンフィグレーションモードに戻してから終了します。SIGTERM ではこの処理が走りません。systemd では `KillSignal=SIGINT`、`timeout` では `-s INT` を指定します。
- 同じシリアルポートを 2 つのプロセスが開いても、エラーにならずに奪い合いになります。pyserial の `device reports readiness to read but returned no data (... multiple access on port?)` が出たら、別のロガー(古い crontab など)が動いていないか確認してください。
- cron や systemd で動かすときは `TQDM_DISABLE=1` を付けます(tqdm 4.66 以降)。付けないと進捗バーがログを埋めます。

## テスト

リポジトリにテストはありません。実機がない環境では、次の方法で `accl_logger` 全体を確認しました。テスト用のスクリプトはリポジトリに入れていません。

- `esensorlib.sensor_device.SensorDevice` を偽物に差し替えます。偽物は、`read_sample()` を呼ぶたびに偽の時計を 10 ms 進め、指定した回数で `NoDataTimeoutError` や `KeyboardInterrupt` を発生させます。
- `time.time` と `time.strftime` を偽の時計に差し替え、`runpy.run_module("esensorlib.example.accl_logger", run_name="__main__")` を別プロセスで実行して、出力された CSV を検査します。
- 依存パッケージ(tqdm、pyserial、tabulate、loguru)はリポジトリの外にインストールし、`PYTHONPATH` に `src` を加えて実行します。

Raspberry Pi の実機では、`--rotate_secs 60 --secs 200` でファイルの切り替えを確認済みです。

## Raspberry Pi での使い方

- Pi では `/home/gsi/py_esensorlib` に fork を clone して `deploy` ブランチを使い、`/home/gsi/venv/bin/pip install -e` で入れています。変更の反映は、push のあと Pi で `git pull` するだけです。
- センサーは `/dev/ttyUSB0`(sensor1)と `/dev/ttyUSB1`(sensor2)の 2 台で、この割り当ては固定です。
- 測定条件は `--drate 100 --model a370ad10 --ext_trigger 1pps_pos --counter --tempc --ndflags --chksm` です。

連続記録の運用(systemd ユニット、USB メモリへの転送、Pi への導入手順)は、別リポジトリ `/Users/hmukai/2026/gsi-gnss-accel-sw` で管理しています。そちらの `CLAUDE.md` と `systemd/` を参照してください。

## 未追跡のファイル(commit しない)

`tmp/` は `.gitignore` で除外しています。手元だけで使う資料を置きます。

- `tmp/m-a370_datasheet_j_rev20251023.pdf`: M-A370 のデータシート(日本語)です。1PPS は 4.11 節、FLAG レジスタは 6.4 節、COUNT レジスタは 6.5 節にあります。
- `tmp/accl_csv_columns.csv`: `accl_logger` の CSV の各列の意味をまとめた表です(BOM 付き UTF-8)。
