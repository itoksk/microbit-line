# micro:bit Workshop Materials

このリポジトリは、micro:bit を使ったライントレースとカーリングのワークショップを実施するための教材一式をまとめたものです。授業ドキュメント、サンプルコード、Google Apps Script を利用した結果集計フロー、配布用ファイルが含まれています。

## コンテンツ一覧

| ファイル | 概要 |
| --- | --- |
| `lesson-microbit-line.html` | ライントレース上級編の授業資料（micro:bit Python Editor 前提）。センサー調整→条件分岐→ライン追従→無線応用まで段階的に体験し、クリア報告フォームで進捗を共有できます。理想の直進速度探し・閾値調整・ログの取り方といった実験プロセスを大切にしています。 |
| `lesson-microbit-line-v2.html` | ライントレース教材の改訂版（生徒向け）。本文とコードの変数名を `LEFT_SPEED` / `RIGHT_SPEED` / `THRESHOLD` に統一し、2026-12-04 に、STEP 1 の短いプログラムへステップごとに行を足して育てる形に変えました（各 STEP は「足す行・消す行」を示し、完成形は折りたたんだ「答えのコード」からコピーできます）。速さやしきい値をページの欄に入れるとコードにも同じ数値が入り、STEP 4 は 4 通りの予想を選ぶと、その予想から if 文を組み立てます。測定値の入力表、交差で止まるコース 2 の課題、停止指示と班ごとのグループ番号を入れた無線操縦コードを追加しています。クリア報告の送り先（`SCRIPT_URL`）と Apps Script は旧版と共通です。 |
| `lesson-microbit-physical-ai.html` | フィジカル AI 入門（生徒向け・2 人 1 組・micro:bit V2 が 2 台）。micro:bit CreateAI で手の動きを見分けるモデルを作り、判定結果を無線で送ってロボットを走らせます。数字や文字を変えて動きの違いを見る活動と、指示が届かなくなったらロボットが自分で止まるしくみを作るステップがあります。2026-12-04 に AI に絞った 8 ステップに作り直しました。開くのは CreateAI とそこから開く MakeCode（Python）だけで、同じプログラムを 2 台に書き込みます。モーターの命令は「プログラミングカーリング」のプロジェクトを拡張機能として読み込みます（`haizen.py` は使いません）。スタート用のファイルは `starter/physical-ai-start.hex`。1 ステップずつ表示し、手順のチェックとメモはブラウザに保存されます。図と写真は Google ドライブから読み込みます（控えは `img/physical-ai/`）。 |
| `lesson-microbit-curling.html` | カーリング初級編の授業資料（MakeCode ブロック前提）。シーケンス制御を信号機で体験→MakeCodeで仮想カーリング→対戦＆ランキング記録の流れ。チームロール（ストラテジスト／プログラマ／テスト係）を回しながら、順番設計と振り返りを重視しています。 |
| `lesson-microbit-curling-v2.html` | カーリングの改訂版（生徒向け・2026-12-03 にライントレース v2 と同じ型で作り直し）。じゃんけんで MakeCode に慣れる → サンプルで走らせる → 曲がりを直す → 100 cm 先の中心に止まる秒数を予想して測る → 場面ごとのルートを A・B ボタンに入れる → 対戦して結果を送る、の順です。ブロックの名前・ルール・対処法は、スイッチエデュケーションの手引書（`curling-doc.pdf`）とサンプルプログラムに合わせています。対戦結果の送り先と項目は元の版と同じです。 |
| `lesson-python-basics.html` | Python の基礎復習資料。授業で出てきた構文（変数・条件分岐・ループ・関数など）を micro:bit と通常 Python の双方向で確認し、学び直しに使えるサンプルと練習課題を整理しました。 |
| `実際にはGoogleドライブに入っているプログラム/` | 授業で配布するモジュール (`haizen.py` など) を格納。micro:bit Python Editor で読み込んで利用します。 |

## ライントレース v2 を使う先生へ

- 生徒向けのページです。授業の進め方や時間配分は載せていません。
- プログラムは 1 本を育てていきます。各 STEP の黒い枠は「足す行（緑の地）・消す行（取り消し線）・前のままの行（うすい文字）」を示すだけで、クリックしてもコピーされません。生徒がエディターで自分で書き換えます。
- 打ち間違いが見つからない班や、時間が足りない班のために、各 STEP に「答えのコード」を折りたたんであります。開いて枠をクリックするとコピーできます。答えを使わせるかどうかは、先生が声をかけて決めてください。
- 速さ・しきい値・曲がるときの速さは、ページの欄に入れると、足す行の表示・答えのコード・「しきい値をロボットに測らせる」のコードに同じ数値が入ります。数値と STEP 4 の予想は、そのパソコンのブラウザに保存されます（先生には届きません）。速さの欄は、はじめから 45 が入っています。空欄は 0 として扱います。
- ページの数値を変えても、エディターのプログラムは変わりません。コースで調整するときは、エディターの数値を直接書き換えるか、コースの章の「数値の行だけをコピーする」の 5 行で置き換えます。
- STEP 2 のセンサーの測定は、STEP 1 のプログラムに `display.scroll(pin1.read_analog())` を足して、B ボタンで止めたときに数値を表示する形に変えました。A・B ボタンで左右の数値を出す元のプログラムは「うまく動かないとき」の章に残しています。
- STEP 3 は、書き換える行を折りたたんであります。どの行を入れ替えるかを班で予想させてから開かせてください。
- STEP 4 の章では、予想の表を 4 つとも選ぶまで、コードも答えも表示されません（「走りをよくするコード」の章の折りたたみには、4 通りの動きが入ったコードがあります）。表示されるのは「予想から組み立てたコード」で、予想が違っていれば線に戻れない動きになります。走らせて、どの場合が違っていたかを班で話し合う時間を取ってください。
- STEP 4 の答えのコードは、左右のセンサーが両方とも黒のときに停止します。コース 2（8 の字）の交差で止まるのは意図した課題で、生徒が `else:` の下を書き換えて解決します。
- 無線操縦は、班ごとに違う `GROUP` の番号（1〜255）を割り当ててください。同じ番号の班があると混信します。0 のままでは「SET GROUP」と表示されて動きません。
- 授業前に実機で確かめること: `haizen.py` のモーターのピン割り当て（同じフォルダの `0haizen.py` とは割り当てが違います）、左のセンサーが `pin1`・右が `pin2` であること、白で数値が小さく黒で大きくなること、micro:bit Python Editor のボタンの表記（「開く…」「micro:bitに送る」）、STEP 2 で足す行（B ボタンで止めたときに左のセンサーの数値が LED に流れること。2026-12-04 に足した行で、実機ではまだ確かめていません）。
- コードを直すとき: ページの中のプログラムは、HTML の下のほうにある JavaScript の `LN`（行）と `rows`（各 STEP で足す行・消す行）が正本です。ここを直すと、足す行の表示と答えのコードの両方が変わります。
- 「発展 直角と鋭い角を曲がる」の章（2026-12-04 追加）: 数値の調整だけでは曲がれない直角・鋭角のコース向けです。外れ方から作戦を選ぶ表と、3 つの作戦（内側のタイヤを逆に回す `TURN_SLOW` をマイナスに／曲がる動きを少し続ける `TURN_KEEP`／黒が続いたらその場で向きを変える `TURN_BACK`・`SHARP_COUNT`）があります。コードは文法の確認までで、実機では走らせていません。授業で使う前に、使うコースで数値の目安を確かめてください。
- コードの枠をクリックしてもコピーできないことがあった不具合を、2026-12-04 に直しました（ライントレース v2・フィジカル AI 入門とも）。ページのどこかの文字を選択したままだとコピーされなかった点と、ブラウザのコピー機能が断られたときに別の方法でやり直していなかった点の 2 つです。

## ページのデザインについて（ライントレース v2・フィジカル AI 入門で共通）

micro:bit 公式の作品ページ（例: [AI 活動タイマー](https://microbit.org/ja/projects/make-it-code-it/ai-activity-timer/)）の作りを参考にしています。

- 灰色の地に白い紙面を置き、見出しは太く大きくする。図は角丸の枠に入れ、枠の下に「○○ を開く」の丸いボタンを置く
- STEP の番号は、micro:bit の LED 表示（5×5 の点）で描く。準備・対処・ふりかえりなどの章には付けず、見出しも小さくして、STEP との差をつける
- 目次は、今いるステップの行を濃くし、その中の小見出しは点で示す（見えている小見出しの点が赤くなる）
- 山にする章は 2 つまで（ライントレース: STEP 4 とコース／フィジカル AI: STEP 3 と STEP 5）。見出しの帯を暗くするのはここだけ
- 文字は Zen Kaku Gothic New（本文・見出し）、Bebas Neue（番号）、JetBrains Mono（コード）。色は紺 `#14213A`・青 `#0B5CD6`（リンク）・赤 `#E5173F`（今いる場所と LED）・緑 `#1B7A4B`（できた）

## フィジカル AI 入門を使う先生へ

- 必要なもの（ペアごと）: micro:bit V2 が 2 台、ロボットベース、電池ボックス、手首に付けるバンド、Chrome か Edge が使えるパソコン。パソコンに Bluetooth がない場合は、中継用の micro:bit V2 がもう 1 台要ります（[公式ユーザーガイド](https://microbit.org/get-started/user-guide/microbit-createai/)）。
- ペアごとに違う無線グループの番号（1〜255）を割り当ててください。
- メモの提出先はページに入れていません。STEP 7 の「メモをファイルでダウンロード」で、書いたメモがテキストファイル（`physical-ai-memo-日付.txt`）になります。そのファイルを提出させるか、「メモを全部コピー」で写した文章を Classroom やフォームに貼り付けて提出させてください。
- 2026-12-04 に、AI に絞った 8 ステップ（STEP 0〜7）に作り直しました。傾きを if 文で見分ける前半（旧 STEP 4〜6）と、LED・センサーの導入（旧 STEP 1・2）は外しています。流れは「フィジカル AI とは → 動きを覚えさせる → ロボットにつなぐ → 走らせて数える・数字を変えて試す → 止まるしくみ → アイデア → ふりかえり」です。
- 開くのは CreateAI と、そこから開く MakeCode だけです。プログラムは 1 つで、「手」と「ロボット」の 2 台に同じものを書き込みます。手の側は AI が見分けた結果を無線で送り、ロボットの側は届いた文字でタイヤを回します。ロボットに載せた micro:bit でもモデルは動きますが、送った文字を受けた「手」にはモーターがないので何も起きません。
- スタート用のファイル `starter/physical-ai-start.hex` を配ってください（ページの STEP 0 にダウンロードのリンクがあります）。CreateAI の「インポート」で開くと、アクション名 `go`・`turn`・`stop`、モーターの命令（拡張機能）、STEP 3 のプログラムが最初から入っています。生徒が書き換えるのは `GROUP` の番号だけです。
  - このファイルは、CreateAI で公式作品「AI ライトスイッチ」の見本データを開き、アクション名を変え、拡張機能とプログラムを入れて「保存」したものです。保存したファイルを開き直すと、アクション名・プログラム・拡張機能が残ることを画面で確かめました。
  - 各アクションに、公式の見本データ（Micro:bit Educational Foundation・CC BY-SA 4.0）が 3 個ずつ残っています。見本を全部消したり 1 個ずつにしたりすると、プログラムが「`ml.event.go` が無い」というエラーになり、「保存」が終わらなくなるためです（3 個は学習できる最少の数）。生徒には、STEP 2 で最初にこの 9 個を消してから自分の見本を記録するよう指示しています。
  - ファイルを作り直すとき: CreateAI でアクション `go`・`turn`・`stop` を作って学習 →「MakeCodeで編集」→ 拡張機能でカーリングのプロジェクトのリンクを入れる → Python に切り替えて STEP 3 の黒い枠のプログラムを貼る → CreateAI に戻って「保存」（各アクションに見本が 3 個以上あり、学習済みの状態で保存する）。
- モーターの命令は、スイッチエデュケーションが MakeCode で公開している「プログラミングカーリング」のプロジェクト（<https://makecode.microbit.org/31054-33237-88937-15896>）を拡張機能として読み込んでいます。`curling.set_motor_speed(左, 右)`（−100〜100）でタイヤを回します。
  - 拡張機能として読み込むと、そのプロジェクトに書いてあるプログラムも一緒に入ります。このため、Python で `on_forever` という名前の関数を作ると「Duplicate function declaration」のエラーになります（ページのプログラムは `send_action`・`check_time` という名前にしています）。A ボタンで 1 秒前進する動きも付いてきますが、ページのプログラムが A ボタンを自分で定義しているので上書きされるはずです（実機では未確認）。
  - `curling.set_auto_collision_detect(curling.collision_enable.OFF)` の行は消させないでください。消すと、P1・P2 の状態によってロボットが勝手に 1 秒進みます。
  - モーターの端子は「P13 と P14」「P15 と P16」の組で、ライントレースの `haizen.py`（P13 と P15・P14 と P16）とは組み合わせが違います。同じフォルダの `0haizen.py` はカーリングと同じ組です。
- 授業前に実機で確かめること（どれも未確認）: ロボットの A ボタンで 1 秒まっすぐ進むか、`L` で左に回るか（逆なら `on_received_string` の `L` と `R` の行の数値を入れ替える）、`SPEED` の 80 が速すぎないか、同じプログラムを 2 台に続けて書き込む手順（つなぐ micro:bit の選び直し）、STEP 5 の電池を抜く実験を安全にできる場所。画面でも確かめられていないことが 3 つあります。①スタート用のファイルを、拡張機能を一度も入れたことがないパソコンで開いたときに、MakeCode にカーリングの命令が入っているか（別のブラウザ環境で開いてアクション名が並ぶところまでは確認。ファイルを作ったのと同じブラウザでは、MakeCode まで開いてプログラムと拡張機能が残ることを確認）②STEP 2 の「仮の記録を全部消す → 自分の見本を記録 → 学習」のあと、MakeCode のプログラムが残っているか（記録を足したり消したりして学習し直す場合は残ることを確認。全部消した直後は MakeCode 側がエラーの状態になるので、記録して学習し直したあとに開くこと）③「ダウンロード」を押したときの画面の案内の文言。先生のパソコンで一度、スタート用のファイルを開いて STEP 2〜3 を通してください。
- 図と写真の置き場所: ページは Google ドライブの共有フォルダー（リンクを知っている人が見られる設定）にある `physical-ai_*.png` を読み込みます。同じ画像の控えが `img/physical-ai/` にあり、ドライブから読み込めないときは自動で控えに切り替わります。画像を差し替えるときは、ドライブに新しいファイルを入れて、HTML の `thumbnail?id=` の ID を書き換えてください。
- 黒い枠（STEP 3・5）をクリックすると、その段階の完成したプログラムがコピーされます。貼るときは、MakeCode の中身を全部消してから貼らせてください（消さずに貼ると前のコードの後ろに足されます）。STEP 5 の枠は「足す行・消す行」を示します。
- 無線グループの番号とモーターの速さは、ページの欄に入れるとコードに入ります。無線グループの番号は STEP 0 のメモの欄と同じ値です。
- STEP 3-2「プログラムを読む」に、動き → 送る文字 → タイヤの動きの表と、命令ごとの「いつ動く？」の表（Python の書き方とブロックでの名前を並べたもの）があります。
- STEP 4 は、相手のペアと「手」の micro:bit を交換して相手のモデルを試す活動（4-1）と、プログラムを 1 か所変えて動きの違いを見る活動（4-2・速さ・回る向き・「分からない」ときの動き）、チャレンジの障害物コースです。当たった回数の予想や記録の表は、時間がかかるので外しました（依頼者の指示）。「ロボットが自分で感じて動く」話は、読み物のコラムとして折りたたみに入れています。
- アクションの名前は半角小文字の `go`・`turn`・`stop` です。空白を入れた名前は `_` になります（`turn right` → `ml.event.turn_right`）。
- MakeCode で手で打つときの注意（画面で確かめたこと）: Enter キーを押すと字下げが自動で入り、`def` のかたまりを抜ける行（`ml.on_start(…)` など）でも字下げが残ります。そのまま打つと、エラーの印は出ないのに登録が行われず、何も起きません。Backspace で 4 つ分戻り、Tab で 4 つ分進みます。
- コードの確かめ方（どれも画面での検査で、実機では動かしていません）: STEP 3・5 のプログラムと「もっと工夫する」は、アクション名を go・turn・stop にしたモデルと拡張機能を入れた CreateAI の MakeCode の Python 画面で、エラーの印が出ないことを確かめました（わざと綴りを変えるとエラーの印が出ることも確認）。STEP 3 の完成形が STEP 5 の「前のまま＋消す」行と一致すること、学習し直してもプログラムと拡張機能が残ることも確かめました。STEP 6 の公式 4 作品は、拡張機能を入れていない CreateAI の MakeCode で確かめたものです。
- STEP 6 に、micro:bit 公式の 4 作品のプログラムを MakeCode の Python にして載せています。活動タイマーとスポーツデータ記録装置は、公式の MakeCode プロジェクトを MakeCode で Python に変換した結果です。運動タイマーも同じ変換結果をもとにしています。AI ライトスイッチは、公式のプログラムが Python に変換できない命令（`radio.sendMessage`）を使っているため、同じ動きを `radio.send_string` で書き直しました。どれも CC BY-SA 4.0 です。
- コードを直すとき: HTML の下のほうにある JavaScript の `rows`（各段階で足す行・消す行）が正本です。
- 図の種類と出どころ:
  - `cai-*.png`・`mc-*.png`: micro:bit CreateAI と MakeCode の日本語画面を開いて撮ったもの。`mc-python-menu.png`（Python への切り替え）は今のページでは使っていません（フォルダーには残しています）。
  - `off-*.png`: [microbit.org](https://microbit.org/ja/) の写真・図・作品の画像（CC BY-SA 4.0）。変更せずに使い、図の下に出典とライセンスを書いています。
  - `blk-*.png`・`mc-ml-toolbox.png`・`mc-radio-toolbox.png`: ブロックで作っていたときの図。今のページでは使っていません（フォルダーには残しています）。
- 出典と参考: 定義の引用は [NVIDIA 用語集](https://www.nvidia.com/ja-jp/glossary/physical-ai/)。STEP 3 の作り方は micro:bit 公式の作品「[AI ライトスイッチ](https://microbit.org/ja/projects/make-it-code-it/ai-light-switch/)」と同じで、画面の図はその見本データを開いて撮りました。ステップごとに進める構成は、山本 周 さんの「[micro:bit AI ラボ](https://yamashu00.github.io/microbit-ai-lab/)」を参考にしています。
- 生徒が書いたメモは、そのパソコンのブラウザに保存されるだけで、先生には届きません。提出させる場合は、最後のステップでコピーした文章を貼る場所を決めておいてください。


## レッスン設計のポイント

- **生徒が迷わない導入**
  - カーリング初級編は MakeCode でブロックを並べるところから入ることで、コードに不慣れな生徒でも順序づくりを体験できます。
  - ライントレース上級編ではセンサー値の測定・ノートへの記録を徹底し、実験と調整のサイクルを意識させます。

- **役割リレーと協働学習**
  - カーリングはストラテジスト（戦略係）、プログラマ、テスト担当をローテーションし、同じ問題でも異なる視点を持てるよう設計。
  - ライントレースではハドルタイムを用意し、他班との閾値や速度の共有を推奨しています。

- **ハマりどころの先回り**
  - シーケンス制御では「順番が崩れると危険」という実例（信号機・自動ドア・洗濯機など）を押さえ、順序設計の重要性を実感させます。
  - ライントレースは「まっすぐ進まない」「黒線で止まらない」といった典型的なトラブルをヒントカードにまとめ、原因究明と対策をすぐ参照できるようにしています。

- **成果の可視化と称賛**
  - 進捗フォーム（ライン）／対戦結果フォーム（カーリング）を整備し、Google Apps Script でリアルタイムにランキング・最新ログを表示。誰がどこまで到達したかをクラス全体で共有できます。
  - 表示は「勝ち点」「得失点差」「直近のメモ」など、生徒が工夫を語り合える情報を重視しています。

## 事前準備

1. **micro:bit と周辺機材**
   - micro:bit 本体 + USB ケーブル
   - RoboBase LineSensor ボード（左右モーター付き）
   - 授業資料で参照するコース PDF を印刷（必要に応じて）

2. **micro:bit Python Editor (ラインレース用)**
   - <https://python.microbit.org/v/3> を開く
   - `実際にはGoogleドライブに入っているプログラム/haizen.py` を読み込む
   - `lesson-microbit-line.html` に記載されたコードを段階的に貼り付けて保存・転送

3. **MakeCode (カーリング用)**
   - シーケンス制御の導入では空の MakeCode プロジェクトを使用（<https://makecode.microbit.org/?lang=ja>）
   - カーリング本編はサンプルプロジェクト URL から開始（資料内に記載）

4. **Google Apps Script / スプレッドシート**
   - ライントレース進捗フォームとカーリング対戦フォームを受け付ける Web アプリを Apps Script で用意（同一スプレッドシート内でシートを分けても可）
   - README 末尾に掲載した 2 種類のスクリプト（進捗ログ／対戦ログ）を貼り付け、ウェブアプリとして公開
   - 発行した URL を `lesson-microbit-line.html` の `SCRIPT_URL`、`lesson-microbit-curling.html` の `MATCH_SCRIPT_URL` にそれぞれ設定

## Google Apps Script 連携

授業内で利用するフォームは Google Apps Script で受け付けています。必要に応じて同じスプレッドシートを共有しつつシートを分け、以下のサンプルをコピーしてウェブアプリとして公開してください。

### ライントレース進捗ログ API (`SCRIPT_URL`)

`lesson-microbit-line.html` のクリア報告フォームから送信された内容を `line_clears` シートに保存し、最新 12 件とリーダーボード表示に利用します。ヘッダーは `timestamp|group|course|cleared` の順番です。

```javascript
const SHEET_NAME = 'line_clears';
const SPREADSHEET_ID = '';  // 既存のスプレッドシートを使う場合は ID を指定
const HEADERS = ['timestamp', 'group', 'course', 'cleared'];

function doGet(e) {
  const action = (e && e.parameter && e.parameter.action)
    ? e.parameter.action.toLowerCase()
    : 'read';
  if (action !== 'read') {
    return respond({ status: 'error', message: 'action=read を指定してください。' }, 400);
  }
  return respond({ status: 'success', records: getRecords() });
}

function doPost(e) {
  const params = e && e.parameter ? e.parameter : {};
  const group = sanitize(params.group);
  const course = sanitize(params.course);
  const cleared = sanitize(params.cleared || '1');

  if (!group || !course) {
    return respond({ status: 'error', message: 'group と course は必須です。' }, 400);
  }

  const sheet = getSheet();
  ensureHeader(sheet);
  sheet.appendRow([new Date(), group, course, cleared]);

  return respond({ status: 'success' });
}

function getRecords() {
  const sheet = getSheet();
  ensureHeader(sheet);
  const lastRow = sheet.getLastRow();
  if (lastRow <= 1) return [];
  const values = sheet.getRange(2, 1, lastRow - 1, HEADERS.length).getValues();
  return values
    .filter(row => row.some(cell => cell !== '' && cell !== null && cell !== undefined))
    .map(row => ({
      timestamp: formatDate(row[0]),
      group: String(row[1] || ''),
      course: String(row[2] || ''),
      cleared: String(row[3] || ''),
    }))
    .reverse();
}

function getSheet() {
  const ss = SPREADSHEET_ID
    ? SpreadsheetApp.openById(SPREADSHEET_ID)
    : SpreadsheetApp.getActiveSpreadsheet();

  if (!ss) {
    const created = SpreadsheetApp.create('line-clears-data');
    return initSheet(created);
  }

  let sheet = ss.getSheetByName(SHEET_NAME);
  if (!sheet) {
    sheet = ss.insertSheet(SHEET_NAME);
  }
  ensureHeader(sheet);
  return sheet;
}

function initSheet(ss) {
  let sheet = ss.getSheetByName(SHEET_NAME);
  if (!sheet) {
    sheet = ss.insertSheet(SHEET_NAME);
  }
  ensureHeader(sheet);
  return sheet;
}

function ensureHeader(sheet) {
  const header = sheet.getRange(1, 1, 1, HEADERS.length).getValues()[0] || [];
  const needs = HEADERS.some((name, index) => header[index] !== name);
  if (needs) {
    sheet.clear();
    sheet.getRange(1, 1, 1, HEADERS.length).setValues([HEADERS]);
    sheet.setFrozenRows(1);
    sheet.autoResizeColumns(1, HEADERS.length);
  }
}

function sanitize(value) {
  return String(value || '').trim();
}

function formatDate(value) {
  if (!value) return '';
  return Utilities.formatDate(new Date(value), Session.getScriptTimeZone(), 'yyyy/MM/dd HH:mm');
}

function respond(body, statusCode) {
  const output = ContentService
    .createTextOutput(JSON.stringify(body))
    .setMimeType(ContentService.MimeType.JSON);
  if (statusCode) {
    output.setStatusCode(statusCode);
  }
  return output;
}
```

### カーリング対戦ログ API (`MATCH_SCRIPT_URL`)

`lesson-microbit-curling.html` の対戦記録フォームでは勝敗とランキングを集計します。ヘッダーは `timestamp|matchId|teamA|teamB|scoreA|scoreB|winner|loser|notes` です。

以下のコードを Google Apps Script に貼り付け、`matches` シート（ヘッダーは `timestamp|matchId|teamA|teamB|scoreA|scoreB|winner|loser|notes`）を自動生成できるようにします。リポジトリで使用している最新のデプロイ URL は `lesson-microbit-curling.html` の `MATCH_SCRIPT_URL` に記載されています。

```javascript
/* eslint-disable no-var */
/**
 * 試合結果API（Apps Script Webアプリ）
 * シートは自動初期化。列は:
 * timestamp | matchId | teamA | teamB | scoreA | scoreB | winner | loser | notes
 */

const SHEET_NAME = 'matches';                 // シート名（存在しなければ自動作成）
const SPREADSHEET_ID = '';                    // 既存シートを使う場合はIDを指定。空なら「バインド先」を使用
const CACHE_DURATION = 60;                    // ランキングキャッシュ秒
const HEADERS = [
  'timestamp', 'matchId', 'teamA', 'teamB', 'scoreA', 'scoreB', 'winner', 'loser', 'notes',
];

/**
 * POST: 試合登録
 * 受入: teamA, teamB, scoreA, scoreB, notes（x-www-form-urlencoded推奨）
 */
function doPost(e) {
  try {
    /** 入力取り出し・整形 */
    const P = e && e.parameter ? e.parameter : {};
    const teamA = (P.teamA || '').trim();
    const teamB = (P.teamB || '').trim();
    const scoreA = Number.parseInt(P.scoreA, 10);
    const scoreB = Number.parseInt(P.scoreB, 10);
    const notes  = (P.notes || '').trim();

    /** バリデーション */
    if (!teamA || !teamB || Number.isNaN(scoreA) || Number.isNaN(scoreB)) {
      return json({ status: 'error', message: 'teamA/teamB/scoreA/scoreB を確認してください。' });
    }

    /** 勝敗判定 */
    const winner = scoreA === scoreB ? 'draw' : (scoreA > scoreB ? teamA : teamB);
    const loser  = scoreA === scoreB ? ''     : (scoreA > scoreB ? teamB : teamA);

    /** 競合回避ロック */
    const lock = LockService.getScriptLock();
    lock.tryLock(5000);

    /** シート準備・ヘッダー整備 */
    const sheet = getSheet();                 // A/B対策：安定取得＋自動作成
    ensureHeader(sheet);                      // C対策：ヘッダー強制

    /** 行追加 */
    const ts = new Date();
    const matchId = makeMatchId(ts);          // 例: 20250924-071530-1a2b3c4d
    sheet.appendRow([
      ts, matchId, teamA, teamB, scoreA, scoreB, winner, loser, notes,
    ]);

    lock.releaseLock();

    /** 集計キャッシュ破棄→最新を返す */
    clearRankingCache();
    return json({
      status: 'success',
      message: '記録しました！',
      ranking: buildRanking(),
      recentMatches: getRecentMatches(),
    });
  } catch (err) {
    return json({ status: 'error', message: String(err) });
  }
}

/**
 * GET: `?action=ranking` でランキング＋直近取得
 */
function doGet(e) {
  try {
    const action = ((e && e.parameter && e.parameter.action) || '').toLowerCase();
    if (action === 'ranking') {
      return json({
        status: 'success',
        ranking: buildRanking(),
        recentMatches: getRecentMatches(),
      });
    }
    return json({ status: 'error', message: 'action=ranking を指定してください。' });
  } catch (err) {
    return json({ status: 'error', message: String(err) });
  }
}

/**
 * OPTIONS: プリフライトには任意ヘッダー不可のため200を素直に返す
 * （フロント側はプリフライト不要な“simple request”で送ること）
 */
function doOptions() {
  return ContentService.createTextOutput('ok');  // setHeaderは不可
}

/**
 * JSONレスポンス（Apps Scriptは任意ステータスコード非対応）
 */
function json(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

/**
 * ランキング生成（キャッシュ付き）
 * 勝ち=3点, 引き分け=1点, 負け=0
 */
function buildRanking() {
  const cache = CacheService.getScriptCache();
  const hit = cache.get('ranking');
  if (hit) return JSON.parse(hit);

  const sheet = getSheet();
  ensureHeader(sheet);
  const values = safeGetValues(sheet);
  const header = values.shift();
  const idx = indexOf(header);

  /** チーム別集計 */
  const stats = {};
  for (const row of values) {
    const ta = String(row[idx.teamA] || '').trim();
    const tb = String(row[idx.teamB] || '').trim();
    if (!ta || !tb) continue;

    const sa = Number(row[idx.scoreA] || 0);
    const sb = Number(row[idx.scoreB] || 0);

    ensureTeam(stats, ta);
    ensureTeam(stats, tb);

    stats[ta].pointsFor     += sa;
    stats[ta].pointsAgainst += sb;
    stats[tb].pointsFor     += sb;
    stats[tb].pointsAgainst += sa;

    if (sa === sb) {
      stats[ta].draws++; stats[tb].draws++;
    } else if (sa > sb) {
      stats[ta].wins++;  stats[tb].losses++;
    } else {
      stats[tb].wins++;  stats[ta].losses++;
    }
    stats[ta].matchCount++; stats[tb].matchCount++;
  }

  /** ソート */
  const ranking = Object.keys(stats).map((team) => {
    const r = stats[team];
    const diff = r.pointsFor - r.pointsAgainst;
    const points = r.wins * 3 + r.draws;
    return {
      team,
      matches: r.matchCount,
      wins: r.wins,
      draws: r.draws,
      losses: r.losses,
      pointsFor: r.pointsFor,
      pointsAgainst: r.pointsAgainst,
      diff,
      points,
    };
  }).sort((a, b) => (
    b.points - a.points
      || b.diff - a.diff
      || b.pointsFor - a.pointsFor
      || a.team.localeCompare(b.team)
  ));

  cache.put('ranking', JSON.stringify(ranking), CACHE_DURATION);
  return ranking;
}

/**
 * 直近試合の取得
 */
function getRecentMatches(limit = 10) {
  const sheet = getSheet();
  ensureHeader(sheet);
  const values = safeGetValues(sheet);
  const header = values.shift();
  const idx = indexOf(header);

  const rows = values.slice(-limit).reverse();
  return rows.map((r) => ({
    timestamp: formatDate(r[idx.timestamp]),
    matchId: r[idx.matchId] || '',
    teamA: r[idx.teamA],
    teamB: r[idx.teamB],
    scoreA: r[idx.scoreA],
    scoreB: r[idx.scoreB],
    winner: r[idx.winner],
    loser: r[idx.loser],
    notes: r[idx.notes] || '',
  }));
}

/**
 * シート取得：ID指定 > アクティブ > 新規作成
 */
function getSheet() {
  /** スプレッドシート取得 */
  const ss = SPREADSHEET_ID
    ? SpreadsheetApp.openById(SPREADSHEET_ID)
    : SpreadsheetApp.getActiveSpreadsheet();

  if (!ss) {
    // スタンドアロンでActiveが取れない場合は新規作成（B対策）
    const created = SpreadsheetApp.create('matches-data');
    return initAndGetSheet(created);
  }

  /** 既存/新規シート */
  let sheet = ss.getSheetByName(SHEET_NAME);
  if (!sheet) {
    sheet = ss.insertSheet(SHEET_NAME);
  }
  return sheet;
}

/**
 * 新規作成されたスプレッドシートにシートを用意
 */
function initAndGetSheet(ss) {
  const sheet = ss.getSheetByName(SHEET_NAME) || ss.insertSheet(SHEET_NAME);
  ensureHeader(sheet);
  return sheet;
}

/**
 * ヘッダー行と書式を保証（C対策）
 */
function ensureHeader(sheet) {
  const lastColumn = sheet.getLastColumn();
  const headerNow = lastColumn ? sheet.getRange(1, 1, 1, lastColumn).getValues()[0] : [];
  const needs = HEADERS.some((h, i) => headerNow[i] !== h) || headerNow.length !== HEADERS.length;

  if (needs) {
    sheet.clear();
    sheet.getRange(1, 1, 1, HEADERS.length).setValues([HEADERS]);
    sheet.setFrozenRows(1);
    sheet.autoResizeColumns(1, HEADERS.length);
  }
}

/**
 * ヘッダ→インデックスマップ
 */
function indexOf(header) {
  const map = {};
  header.forEach((name, i) => { map[name] = i; });
  return {
    timestamp: map.timestamp,
    matchId:   map.matchId,
    teamA:     map.teamA,
    teamB:     map.teamB,
    scoreA:    map.scoreA,
    scoreB:    map.scoreB,
    winner:    map.winner,
    loser:     map.loser,
    notes:     map.notes,
  };
}

/**
 * チーム集計構造の初期化
 */
function ensureTeam(stats, team) {
  if (!stats[team]) {
    stats[team] = {
      matchCount: 0, wins: 0, draws: 0, losses: 0,
      pointsFor: 0, pointsAgainst: 0,
    };
  }
}

/**
 * 日付整形（シートのタイムゾーンに合わせる）
 */
function formatDate(value) {
  if (!value) return '';
  return Utilities.formatDate(new Date(value), Session.getScriptTimeZone(), 'yyyy/MM/dd HH:mm');
}

/**
 * 行列値の取得（データが無い場合はヘッダーのみ返す）
 */
function safeGetValues(sheet) {
  const lastRow = sheet.getLastRow();
  const lastCol = Math.max(sheet.getLastColumn(), HEADERS.length);
  if (lastRow < 1) return [HEADERS.slice()];
  return sheet.getRange(1, 1, lastRow, lastCol).getValues();
}

/**
 * ランキングキャッシュのクリア
 */
function clearRankingCache() {
  CacheService.getScriptCache().remove('ranking');
}

/**
 * 一意なmatchId生成（時刻 + UUID切り出し）
 */
function makeMatchId(ts) {
  const t = Utilities.formatDate(ts, Session.getScriptTimeZone(), 'yyyyMMdd-HHmmss');
  return `${t}-${Utilities.getUuid().slice(0, 8)}`;
}
```

### 公開手順

1. Apps Script に上記を貼り付けて保存
2. 「デプロイ」→「新しいデプロイ」→「種類: ウェブアプリ」
3. 実行するユーザー: **自分** / アクセスできるユーザー: **全員（匿名含む）**
4. 発行された URL を該当する HTML の定数に設定（ライン: `SCRIPT_URL` / カーリング: `MATCH_SCRIPT_URL`）

## 運用のヒント

- MakeCode や micro:bit Python Editor の準備は授業開始前に行い、生徒がすぐコードを改造できる状態にしておくとスムーズです。
- ランキング用スプレッドシートは教師用にバックアップをつくり、Apps Script の実行アカウントで編集権限を確保してください。
- `実際にはGoogleドライブに入っているプログラム/` に授業で配布する追加モジュールやサンプルコードをまとめておくと、生徒の環境差異が減ります。
- HTML 資料はブラウザで開くだけで利用できるため、タブレットや Chromebook からでも閲覧可能です。

以上のセットアップで、ライントレース上級編・カーリング初級編・Python 基礎復習という 3 本立てのカリキュラムを一貫して実施できます。授業中に得られた記録はスプレッドシートに集約されるため、振り返りレポートや評価にも活用可能です。

## 2026-12-03 午前の版

`before-2026-12-03/` に、デザインを変える前のライントレース v2 とフィジカル AI 入門を残しています（見比べるための控え）。作り直す前のカーリング v2 も同じフォルダーにあります。元の教材 `lesson-microbit-line.html`・`lesson-microbit-curling.html` は変更していません。

## カーリング v2 を使う先生へ

- 作り直す前の v2 にあった「OPEN / MID / FINAL」のブロックは、サンプルプログラムに入っていません。v2 では実際のブロック（すすむ・かいてん・まがりをなおす・ぶつかったらはしる）で説明しています。
- ふりがなは付けていません。作り直す前の版には読みの誤り（結果・追加など）があったためです。小学生に使う場合は、ふりがなを付け直してください。
- 元の版の信号機の導入（画像 2 枚）は入れていません。導入は、作り直す前の v2 と同じじゃんけんです。
- 山にする章は STEP 4（中心に止める）と試合の 2 つです。
- STEP 3〜5 の入力欄は、そのパソコンのブラウザに保存されるだけです。試合で使う数値はノートにも書かせてください。
- 写真と図はスイッチエデュケーションの教材のものです（元の版から使っている Google ドライブの画像をそのまま読み込み）。STEP 4・STEP 5・試合の「できあがりの例」の 3 枚は、MakeCode 公式の描画機能にサンプルプログラムを読み込ませて作りました（控えは `img/curling/`）。
- 授業前に実機で確かめること: 「まがりをなおす」のプラスとマイナスの向き（手引書では、左に曲がるときにスライダーを右へ）、1 秒で進む長さ（STEP 4 の表が 1〜3 秒で足りるか）、サンプルのページのボタンの表示（確認した画面では「Edit Code」）。
