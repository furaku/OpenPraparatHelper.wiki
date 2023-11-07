# 概要
指定されたcells_fileから細胞を読み込み、それらについて検索や問い合わせが出来ます。

## cells_fileの指定
「ファイル指定」ボタンをクリックし、ファイル選択ダイアログにてファイルを指定してください。

![image](https://github.com/furaku/OpenPraparatHelper/assets/6436617/b7e7d2d8-8a6e-4736-af1d-787cd979fe87)

## cells_fileの汎用問い合わせ機能
![image](https://github.com/furaku/OpenPraparatHelper/assets/6436617/8c221ccf-310e-4056-bdc0-69fd7630976f)

### 読み込み
読み込むIDを指定して、「読み込み」ボタンをクリックしてください。

* 指定されたIDを見つけるまでファイルから読み込まれ、見つけた細胞を内部のDBに登録します。
* IDはカンマ「,」区切りで複数可能で、一つも指定しない場合には全ての細胞をDBに登録します。
* 再度「読み込み」ボタンを押された場合は新しく登録されていないIDの細胞だけが追加で登録されます。

![image](https://github.com/furaku/OpenPraparatHelper/assets/6436617/136b44ba-76a8-4d06-b137-c047afa177fa)

#### 捕捉
cells_fileには細胞以外に光の粒子も書き出される。さらにOpenPraparatが動作中にメモリに確保されいるが存在していない領域も書き出されます。
その中から、存在する細胞だけがDBに登録されます。

また、このファイルはテキストファイルの為に検索には最初から読み込む必要が有ります。
その為、登録するIDは指定できますが、不要な箇所もファイルから読み込む必要が有り、実質的にはIDの指定は効果が無いものとなっています。

### 検索
検索用SQLを指定して、「検索」ボタンをクリックしてください。

* 内部のDBに登録した細胞を検索出来ます。
* SQLは「SELECT t_cell.*」から始めることをお勧めします。
* SQLはテーブル結合や副問い合わせも可能です。
* SQKの種類はSqliteのものになります。
* 結果中の本の値は長すぎる場合には切り詰めています。
* テーブル構成につきましては後述します。

SQL例)1つでも結合している細胞を最大100個検索する。

`SELECT t_cell.*
FROM t_cell
INNER JOIN t_connection
ON t_cell.cell_id = t_connection.cell_id
LIMIT 100`

![image](https://github.com/furaku/OpenPraparatHelper/assets/6436617/ad991837-303c-4e82-bce6-f6a3bae4a8a2)

### 問い合わせ
結果の型とSQLを指定して、「問い合わせ」ボタンをクリックしてください。

* 内部のDBから1列のデータを問い合わせ出来ます。（※1行ではない）
* SQLは「SELECT」から始めることをお勧めします。
* SQLはテーブル結合や副問い合わせも可能です。
* SQKの種類はSqliteのものになります。
* 検索結果の文字列が長すぎる場合には切り詰めて表示します。
* テーブル構成につきましては後述します。

SQL例)結合している細胞の結合数を問い合わせる（但し、0個は含まれない）

`SELECT count(*)
FROM t_connection
GROUP BY t_connection.cell_id`

![image](https://github.com/furaku/OpenPraparatHelper/assets/6436617/357a6c8c-4294-4012-b19f-40919d9c11da)

### テーブル構成
#### t_cell 細胞の主テーブル
レコード毎に一つの細胞を表す。

列
* cell_id（INTEGER）：細胞のID
* age（INTEGER）：歳
* alpha（REAL）：α
* energy（REAL）：エネルギー
* do_mechanics_process（INTEGER）：力学演算を行うか。0=false,それ以外はtrue
* do_hit_block（INTEGER）：ブロックとの衝突を行うか。0=false,それ以外はtrue
* do_hit_cell（INTEGER）：他の細胞との衝突を行うか。0=false,それ以外はtrue
* position_x（REAL）：位置X
* position_y（REAL）：位置Y
* position_z（REAL）：位置Z
* position_of_division_x（INTEGER）：分割位置X
* position_of_division_y（INTEGER）：分割位置Y
* position_of_division_z（INTEGER）：分割位置Z
* velocity_x（REAL）：速度X
* velocity_y（REAL）：速度Y
* velocity_z（REAL）：速度Z
* color_red（REAL）：赤色
* color_green（REAL）：緑色
* color_blue（REAL）：青色
* light_red（REAL）：光赤色
* light_green（REAL）：光緑色
* light_blue（REAL）：光青色
* do_spring_process（INTEGER）：バネの運動演算を行うか。0=false,それ以外はtrue
* force_x（REAL）：力X
* force_y（REAL）：力Y
* force_z（REAL）：力Z
* mass（REAL）：質量
* radius（REAL）：半径
* alpha_channel_red（REAL）：光赤吸収率赤色
* alpha_channel_green（REAL）：光緑吸収率緑色
* alpha_channel_blue（REAL）：光青吸収率青色
* book（TEXT）：本
* bookmark（TEXT）：栞
* advanced_bookmark（TEXT）：拡張栞
* waiting_connection_hands（INTEGER）：接続待ちの結合手のインデックス(0オリジン)
* is_waiting_disconnection（INTEGER）：切断待ちか。0=false,それ以外はtrue
* is_enabled_neuralnetwork（INTEGER）：ニューラルネットワークが有効か。0=false,それ以外はtrue
* is_eatingtry（INTEGER）：捕食試行中か。0=false,それ以外はtrue
* is_takingtry（INTEGER）：取り込み試行中か。0=false,それ以外はtrue
* is_emittingtry（INTEGER）：発光試行中か。0=false,それ以外はtrue
* connection_count（INTEGER）：細胞結合手数

#### t_connection 細胞の結合を表すテーブル
レコード毎に一つの結合を表す。未結合の結合の手は登録されていない。

列
* cell_id（INTEGER）：細胞のID。t_cell.cell_idと関連付け可能
* hand_id（INTEGER）：自身の結合の手のインデックス(0オリジン)
* target_cell_id（INTEGER）：相手の細胞のID
* spring_constant（REAL）：バネ定数
* length（REAL）：バネ自然長
* s（REAL）：パラメータS

#### t_nuralnetowork_value 細胞のニューラルネットワークに関する値がまとめられているテーブル
レコード毎に一つの値を表す。次の4つの値をそれぞれのインデックスで登録されている。
入力値：is_output=0 and is_weight=0
出力値：is_output=1 and is_weight=0
入力側重み係数：is_output=0 and is_weight=1
出力側重み係数：is_output=1 and is_weight=1

列
* cell_id（INTEGER）：細胞のID。t_cell.cell_idと関連付け可能
* index_（INTEGER）：インデックス(0オリジン)。列名に注意
* is_output（INTEGER）：出力用か。0=false,それ以外はtrue
* is_weight（INTEGER）：重み係数か。0=false,それ以外はtrue
* value（REAL）：値