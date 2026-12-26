# 設計 — narya_v4 rev0.10

今の設計だけを書く。経緯は [decisions.md](decisions.md)、確認の状態は [verification.md](verification.md)、書き方は [README.md](README.md)。
接続、寸法、部品番号のマスターは `../narya_v4/` の KiCad データ。

## 1. 要件と仕様

### 1.1 要件

- M5Stack Stamp-P4 または Stamp-P4X と、MIPI-HDMI 変換 IC（LT8912B）を使う
- HDMI（音声込み）、LINE 出力、USB Type-A ホスト、microSD、GROVE（I2C）を 1 枚に載せる
- 外形は 100×100 mm 以内で、なるべく小さくする。ただし**安定して動くことを優先**する
- 余った GPIO を外から使えるようにする。状態表示の LED を付ける
- ケースに入れたまま RESET を横から押せるようにする
- 映像は 1280×720 を基準とする（§2.1）

範囲外: 汎用のユーザーボタン（MODE ボタンは 1 個ある）、2 個目の GROVE、USB ハブ。無線は基板には載せず、Stamp-AddOn C6 を使う（§3.2）。

### 1.2 基板の仕様

| 項目 | 内容 |
|---|---|
| 外形 | 54×70.5 mm、角 R4、4 層（JLC04161H-7628）、部品はすべて表面 |
| 取付穴 | M3（φ3.2、めっきなし）×4。基板端から 4 mm、ピッチ 46×62.5 mm。周囲 半径 3.4 mm は配線・ビア禁止 |
| 上辺 | LINE（左）、GROVE（中央）、状態 LED と電源 LED（右） |
| 右辺 | RESET、BOOT（上）、HDMI（中央） |
| 左辺 | MODE（上）、microSD（中央）、USB-A（下） |
| 下辺 | Stamp の USB-C（基板端から約 0.5 mm 突き出る。概算） |

| 表面 | 裏面 |
|---|---|
| ![表面](images/board-top.png) | ![裏面](images/board-bottom.png) |

配線は [images/layers.pdf](images/layers.pdf)（L1、L2、L3、L4 の順に 1 ページずつ）、回路図は [images/schematic.pdf](images/schematic.pdf)（3 ページ: マイコンと電源、HDMI、周辺）。

### 1.3 Stamp-P4 と Stamp-P4X

**1 種類の基板で両方に対応する。** 公式データで、フットプリントの 65 パッド（位置と寸法）と端子名がすべて一致した。以降の「Stamp」は両方を指す。

| | Stamp-P4（S013） | Stamp-P4X（S013-X） |
|---|---|---|
| SoC | ESP32-P4NRW32 | ESP32-P4NRW32X（v3.x） |
| クロック | 360 MHz | 400 MHz |
| 外形 | 29.8×22.0×4.3 mm | 29.8×22.0×4.1 mm |
| Flash / PSRAM | 16 MB / 32 MB | 16 MB / 32 MB |
| 入手性（2026-12-25） | DigiKey 182 個（$12.95）、Mouser 16 個。M5Stack 直販は残り 3 個 | M5Stack 直販で 2026-12-25 に発売（$12.95、在庫 10 個以上の表示）。DigiKey / Mouser の掲載は見つからず |
| 近い動作実績 | P4-NANO＋Olimex で 720p が安定（P4-NANO のチップ版は未確認） | CoreP4X で液晶の起動まで |

- **初版は Stamp-P4 で作る**（D-24）。調達でき、720p の実績がある構成に近い
- ファームは v1.x 用と v3.x 用で別ビルド。P4X は ESP-IDF 5.5.3 以降または 6.0 以降
- Stamp-P4 のチップ版は公式ページに記載がない（未確認）

## 2. 機能ブロック

| 機能 | 構成 |
|---|---|
| HDMI 映像 | DSI 2 レーン → LT8912B → HDMI Type-A |
| HDMI 音声 | I2S 3 本 → 抵抗分圧（1k / 1.2k、3.3V → 1.8V）→ LT8912B |
| LINE 出力 | 同じ I2S を PCM5102A に並列接続 → 3.5 mm ジャック |
| USB-A ホスト | Stamp の USB2 HS 端子。VBUS は TPS2065C |
| microSD | SPI で開始する。4bit SDMMC（slot1）にも切り替えられる配線 |
| GROVE | 内部 I2C と別のバス（LT8912B の 0x48 / 0x49 / 0x4A、RTC の 0x32 との衝突を避ける） |
| HDMI DDC（EDID） | 内部 I2C と別のバス |
| 書き込みと給電 | Stamp の USB-C |
| GPIO ヘッダー | 2×10 ピン、2.54 mm（未実装の穴 J6、§3.1） |
| RTC | RX8900CE（U8）、内部 I2C の 0x32。電池コネクタ J7（1.25 mm、2 ピン、§3.3） |
| 状態表示 | RGB LED（WS2812B 系、D7）。電源 LED（緑、D1）とは別 |
| 表示器（任意） | 0.96 インチの I2C OLED（SSD1306）用コネクタ J8（1.25 mm、4 ピン、3.3V）。GROVE と同じバス（§3.3） |

### 2.1 映像の基準設定

**1280×720 を基準とし、基板の合否もこの設定で判定する。** 試作機（P4-NANO＋Olimex MIPI-HDMI）で安定している値をそのまま使う。1080p30 などは合格条件に含めない。

マスターは Family mruby の develop ブランチ `main/drivers/display_local/board/naryav4/lgfx_naryav4.hpp`。2026-12-25 に写した。

| 項目 | 値 |
|---|---|
| ピクセルクロック | 80 MHz（PLL_F240M ÷ 3） |
| リフレッシュレート | 約 64.65 Hz（計算値） |
| H: FP / sync / BP / total | 110 / 40 / 220 / 1650 |
| V: FP / sync / BP / total | 5 / 5 / 20 / 750 |
| 同期極性 | H、V とも 1 |
| VIC / アスペクト比 | 4 / 16:9 |
| DSI | 2 レーン、1000 Mbps/レーン |
| DSI PHY 電源 | 内蔵 LDO ch3、2500 mV |
| ピクセル形式 | RGB888 |
| フレームバッファ | 1 枚、約 2.76 MB（PSRAM）、4 KB 境界、表示中の面へ直接描画 |
| disable_lp | true |

ソースの `_dpi` 直前にある「800x600、40 MHz」のコメントは以前の設定の説明で、実際の値ではない。

| 帯域（計算値） | 値 |
|---|---|
| DSI: 画素を送っている区間 | 1920 / 2000 Mbps = 96% |
| DSI: ブランキングを含む 1 ライン平均 | 約 74%（画素データのみ） |
| PSRAM 読み出し: 平均 | 約 179 MB/s |
| PSRAM 読み出し: 画素を送っている区間 | 約 240 MB/s |

- クロックは規格の 74.25 MHz より約 7.7% 高い。**接続先によっては映らない可能性がある**
- 既定のクロック源 240 MHz の整数分周では 74.25 MHz を作れない。APLL も選べるが未確認
- ESP-IDF v5.5.3 と v6.0 のどちらも、DPI の既定クロック源は PLL_F240M。P4X でも 80 MHz をそのまま使える見込み（推定）
- DSI PHY の PLL 基準クロックは v3.x で選択肢が異なる。P4X での 1000 Mbps/レーンは未確認

### 2.2 HDMI 音声の形式

- 48 kHz、Philips I2S、32bit スロット（64fs）、MCLK 不要
- Adafruit の試験では 44.1 kHz は無音だった。48 kHz へのリサンプルが必要
- ピクセルクロックが規格値と違うため、LT8912B が CTS（音声クロックの再生値）を自動計測しない場合は調整が要る。48 kHz（N=6144）での計算値は、80 MHz で 80000、74.25 MHz で 74250

## 3. ピン割り当て

マスターは回路図。CoreP4X に合わせ、ファームの差分を減らす。「仮」は基板の都合で決めたもので、変更できる。

| 機能 | 信号 | GPIO | パッド | CoreP4X との関係 |
|---|---|---|---|---|
| I2S | BCLK | G6 | 18 | 同じ |
| I2S | LRCK | G4 | 16 | 同じ |
| I2S | DATA | G3 | 45 | 同じ |
| 内部 I2C（LT8912B） | SDA | G11 | 4 | 同じ |
| 内部 I2C（LT8912B） | SCL | G9 | 6 | 同じ |
| GROVE | SDA | G18 | 25 | 同じ（PORT.A） |
| GROVE | SCL | G16 | 27 | 同じ（PORT.A）。表示器（J8）も同じ 2 本につなぐ |
| microSD | CS / D3 | G50 | 10 | 同じ |
| microSD | MOSI / CMD | G7 | 8 | 同じ |
| microSD | MISO / D0 | G8 | 7 | 同じ |
| microSD | SCK / CLK | G10 | 5 | 同じ |
| microSD | D1（4bit 用） | G49 | 12 | 追加 |
| microSD | D2（4bit 用） | G1 | 9 | 追加 |
| microSD | カード検出 | G0（仮） | 11 | CoreP4X は I/O エキスパンダ |
| USB-A | D+ / D− | 専用端子 | 40 / 41 | 同じ |
| USB-A | VBUS EN | G33（仮） | 50 | CoreP4X は I/O エキスパンダ |
| USB-A | 過電流 FLG | G31（仮） | 51 | 新規 |
| LT8912B | RESET | G12（仮） | 3 | 新規。**起動直後はリセット状態。High で解除** |
| HDMI | HPD 検出 | G15（仮） | 1 | 新規 |
| HDMI DDC | SDA / SCL | G28 / G30（仮） | 52 / 53 | 新規 |
| PCM5102A | XSMT | G14（仮） | 2 | 新規 |
| 状態 LED | RGB LED のデータ | G29（仮） | 54 | 新規 |
| RTC | 割り込み（Low で有効、10k でプルアップ） | G13（仮） | 29 | 新規。J6 の 14 番にも出ている |
| UART0 | TX / RX | G37 / G38 | 30 / 32 | 裏面テストポイントと J6 |
| BOOT | ボタン SW1 | G35 | 36、48 | — |
| RESET | ボタン SW2 | CHIP_EN | 34 | — |
| MODE | ボタン SW3（押すと Low、10k でプルアップ、100nF） | G32（仮） | 46 | 新規。J6 の 6 番にも出ている |
| 予備デバッグ USB | D− / D+ | G26 / G27 | 19 / 17 | 裏面テストポイント |

- DSI: 57 D0_N、58 D0_P、60 CK_P、61 CK_N、63 D1_N、64 D1_P（59、62 は GND）
- 電源: 14 VIN（未使用）、15 5V_USB_IN、28 SOC_3.3V（未使用）、39 SYS_5V
- 端子に出ている GPIO は G0〜G39、G41、G49、G50、G52 の 44 本

### 3.1 GPIO ヘッダー（J6）

HDMI 端子の下、Stamp の右側にある。裏面のシルクに全ピンの名前がある。

| ピン | 信号 | ピン | 信号 |
|---|---|---|---|
| 1 | 3V3 | 2 | GND |
| 3 | G52 | 4 | G41 |
| 5 | G23 | 6 | G32 |
| 7 | G21 | 8 | G22 |
| 9 | G19 | 10 | G20 |
| 11 | G17 | 12 | GND |
| 13 | TX（G37） | 14 | G13 |
| 15 | RX（G38） | 16 | G39 |
| 17 | G2 | 18 | G5 |
| 19 | GND | 20 | 5V |

- 自由に使えるのは 11 本。G32 は MODE ボタンにつながっている（10k のプルアップと 100nF があるので、速い信号には使えない）。G13 は RTC の割り込みと共用で、RTC の割り込みを使わなければ入力や出力に使える（10k のプルアップ付き）。G17 と G19〜G23 は ADC にも使える
- 信号は Stamp に直結で、保護素子はない。**5V の信号を入れない**
- 3V3 と 5V は出力として使う。外から給電しない
- G39 と G41 は 3.3V。Stamp-P4 と Stamp-P4X の回路図で、GPIO39〜48 の電源（VDDPST_5）が SOC_3.3V につながっている
- G34 と G36 は起動時の設定に関わるため、ヘッダーに出さず、裏面のテストポイントだけにした

### 3.2 無線（Stamp-AddOn C6）

Stamp の上にある 20 ピンのコネクタへ重ねる。この基板側の配線は要らない。

- 使う信号は G42（電源とリセット）、G43（CLK）、G44（CMD）、G45〜G48（D0〜D3）、G40、G51。**この基板で使うピンや J6 とは重ならない**（Stamp-P4、Stamp-P4X、C6 アドオンの回路図で確認）
- **microSD は SPI で使う。** 4bit SDMMC に切り替えると、C6 と同じ slot1 を取り合う
- C6 アドオン（A172）は M5Stack で在庫切れとみられる。次の入荷予定は 2027-01-29、300 個（2026-12-25、[M5Stack の製品一覧](https://m5stack.com/overview)）
- C6 の電源は Stamp の SYS_5V から取る。5V 側の最大は 500 mA（アドオンの回路図の注記）。USB-C の 5V は合計で約 1.7A になる（概算）
- アンテナは LT8912B 側の端に来る。その上にケースの金属やケーブルを置かない。HDMI や DSI の配線に近いので、通信距離と表示の両方を実機で確かめる
- アドオンは Stamp の外形に収まる（27.0×18.0 mm）。ケースの高さは実物で測って決める

### 3.3 RTC と電池

- RTC、コンデンサ、電池端子は、USB-A の下（左下）にある
- J7 は Molex PicoBlade（1.25 mm、2 ピン、縦向き 53398-0271）。PC 用のコネクタ付き CR2032（Molex 51021-0200 相当のプラグ）を挿す。横向きの品は、挿す場所が取れないので使わない
- J8 は Molex PicoBlade（1.25 mm、4 ピン、縦向き 53398-0471）。ピンは左から 1: GND、2: 3V3、3: SCL、4: SDA で、秋月 115870 の端子と同じ並び。アドレスは 0x3C / 0x3D なので、GROVE に同じアドレスの機器をつながない
- 1 番が BAT+、2 番が GND。基板の端のシルクに「+」「-」がある。**市販の電池は極性が逆の品がある**ので、挿す前にテスターで確かめる。逆のときはプラグの端子を差し替える。逆に挿すと D8 が電流を止める想定で、時刻は保持されない（推定）
- 端子には 1.6〜5.5V が必要で、ダイオードで約 0.3〜0.4V 下がる（概算）
- **充電はしない。** 充電池や大容量コンデンサを使うなら、D8 をショートする
- 電池がないと、電源を切ったときに時刻が消える。無線があれば NTP で合わせ直せる
- Retro との違い: 0Ω（R40）をダイオードに替え、割り込みと FOE の 0Ω、FOUT のテストポイントを省いた

### 3.4 ファームへの注意

- MODE ボタンは起動直後に G32 を読んで判定する。Low なら押されている。電源を入れてから 100nF が充電されるまで約 1 ms かかるので（概算）、5 ms ほど待ってから読む。ハードウェアの起動モードは変わらない（書き込みモードは BOOT を使う）

- CoreP4X の I/O エキスパンダ（M5IOE1）に頼る処理（電源のオンオフ、SD カード検出）は、GPIO 直結に書き換える
- CoreP4X は eFuse（USB_PHY_SEL=1）でデバッグ USB が G26 / G27 側にある。Stamp の USB-C は G24 / G25 につながる。Stamp 単体の eFuse は未確認。書き込めない場合に備えて、G26 / G27 をテストポイントに出した
- SDMMC slot0 は、G40 と G42〜G44 が端子に出ていないので使えない

## 4. 電源

| レール | 作り方 | 供給先 |
|---|---|---|
| +5V | Stamp の USB-C → 15 番 → JP1 | USB-A、HDMI の 5V、GROVE、降圧 IC、DAC 用 LDO |
| +3V3 | SY8089A1AAC（降圧、100k / 22k で 3.33V） | LT8912B 周辺、microSD、PCM5102A のデジタル側、1.8V LDO |
| +3V3A | ME6211C33（+5V から） | PCM5102A のアナログ側 |
| +1V8 | AP2112K-1.8（+3V3 から、600 mA） | LT8912B の 3 系統（VDD、VCCA、VCCPLL。各系統にフェライト） |
| Stamp 内部の 3.3V | 内蔵 SY8089。回路図の注記は 600 mA | Stamp だけ。**外部の負荷には使わない** |

- 5V 入力の合計は約 1.2A（概算。USB 機器 500 mA を含む。J6 につなぐ回路の分は含まない）
- RGB LED は +3V3 から最大約 36 mA（1 色 12 mA × 3）
- Stamp の USB-C 保護 IC（AW32901）を通せる電流は未確認
- LT8912B の 1.8V 電流は、720p60 で標準 110 mA（データシート、3 系統の合計）。1.8V LDO の発熱は約 0.17 W（概算）で、600 mA の定格にも余裕がある

### 4.1 5V の取り出し（裏面のはんだジャンパー）

| ジャンパー | 初期状態 | 取り出し元 |
|---|---|---|
| JP1 | 接続 | 5V_USB_IN（15 番） |
| JP2 | 開放 | SYS_5V（39 番） |

- **JP1 と JP2 を同時に接続しない**
- SYS_5V の手前には理想ダイオード（CH213K）がある。USB-A の負荷を避けるため 15 番を既定にした
- 15 番は USB-C の VBUS に直結（Stamp-P4 と Stamp-P4X の回路図で確認。実物の電圧と電流は未測定）

## 5. LT8912B まわり

- I2S、I2C、RESET は 1.8V 側。I2S と RESET は抵抗分圧、I2C は BSS138 で変換する。3.3V を直結しない
- I2S の端子は 58 = DATA、59 = LRCK、60 = BCLK
- I2S の抵抗分圧は実機で未確認。Adafruit の基板は 74LVC125A を 1.8V で動かして変換している
- P/N やレーンを入れ替えるレジスタはあると読めるが、設定値が公開されていない。**基板側で正しくつなぐ**

### 5.1 配置と向き

DSI（1〜8 番）と HDMI（21〜31 番）は、IC の隣り合う辺にある。Stamp と HDMI 端子を上下に並べると、どちらかが必ず 90° 曲がる。
そこで **HDMI 端子を右辺に置き**、DSI は真下の Stamp へ、HDMI は真横の端子へ、ほぼ直線で届くようにした。

**パスコンと水晶の位置**

- 1.8V の電源端子ごとに、100nF を近くに置く。最寄りまでの距離は 1.6〜3.8 mm。26 番（VCCA）だけは HDMI の配線に挟まれていて 4.1 mm（表面だけで実装するときの限界）
- C8、C9、C12、C13 を動かすときは、担当する端子（18、33、5、26 番）から離さない
- 水晶は負荷容量 12 pF。負荷コンデンサは 18 pF ×2（直列で 9 pF、寄生容量 3〜5 pF を見込む。概算）。IC までの配線は L1 だけで、ビアを使わない
- 比較の基準は Olimex ESP32-P4-PC Rev.C と Adafruit LT8912B Rev.B の配置。メーカーの指針（データシート R1.8）は「各電源端子の近くに 0.1 µF と 0.01 µF を 1 個ずつ、差動ペア内の差は 0.127 mm 以内、水晶の配線は短く」
- 0.01 µF は載せていない。Olimex と Adafruit の基板も載せていない

### 5.2 DSI の並べ替え

向かい合わせると並びが合わないため、D0 と D1 はビアで層を替えて並べ替える（左 → 右）。

```
LT8912B :  D0P(1)  D0N(2)  | D1P(3)  D1N(4)  | CKP(7)  CKN(8)
Stamp   :  D0N(57) D0P(58) | CKP(60) CKN(61) | D1N(63) D1P(64)
```

| ペア | ずれ | 配線 |
|---|---|---|
| CK | なし | L1 のまま、ビアなし |
| D0 | P/N が逆 | L4 で P/N を入れ替える |
| D1 | CK をまたぎ、P/N も逆 | L4 で CK の下をくぐり、P/N を入れ替える |

参考にした基板も DSI 1 本あたり 2 個のビアを使っている（Olimex MIPI-HDMI Rev.B、Adafruit LT8912B）。試作機は、これに FFC とコネクタが加わっても 1000 Mbps/レーンで安定している。

### 5.3 Stamp の端子の形

- 端子はモジュール基板の端面にある半割りスルーホール。公式フットプリントのパッドは長さ 1.0 mm で、約半分がモジュールの外側に見える
- USB-C 側の端子（39〜45 番）にもはんだ付け部が要る。基板はモジュールの端より 0.8 mm 以上外へ延ばす

## 6. 高速配線

### 6.1 長さ（rev0.10）

| 信号 | 長さ P / N | ペア内の差 | ビア（1 本あたり） |
|---|---|---|---|
| HDMI D2 | 7.98 / 7.94 mm | 0.04 mm | 0 |
| HDMI D1 | 7.86 / 7.81 mm | 0.04 mm | 0 |
| HDMI D0 | 7.81 / 7.86 mm | 0.04 mm | 0 |
| HDMI CK | 7.94 / 7.98 mm | 0.04 mm | 0 |
| DSI CK | 8.69 / 8.69 mm | 0.01 mm 未満 | 0 |
| DSI D0 | 8.79 / 8.79 mm | 0.01 mm 未満 | 2 |
| DSI D1 | 12.50 / 12.50 mm | 0.01 mm 未満 | 2 |
| USB-A | 25.89 / 25.89 mm | 0.01 mm 未満 | 2 |

平面上の長さで、ビアは含まない。HDMI のペア間の差は 0.17 mm 以内。

### 6.2 差動インピーダンス（概算）

| 区間 | 目標 | 線幅 / 間隔 | 計算値 |
|---|---|---|---|
| DSI | 100Ω | 0.18 / 0.15 mm | 約 99Ω |
| HDMI、IC の出口 | 100Ω | 0.20 / 0.20 mm | 約 103Ω |
| HDMI、ESD 素子の前後 | 100Ω | 0.25 / 0.25 mm | 約 99Ω |
| USB-A | 90Ω | 0.24 / 0.15 mm | 約 89Ω |

- 2 次元の差分法で計算した（プリプレグ 0.2104 mm、εr 4.4、外層銅 35 µm、ソルダーレジストあり）。JLCPCB の計算ツールでは未確認
- DSI の D0・D1 を入れ替える部分と、HDMI 端子の直前 約 1 mm は、間隔が広がるのでこの値から外れる

### 6.3 守ること

1. 高速線の直下の層は、切れ目のない GND にする。L1 の下は L2、L4 の上は L3。電源パターンを置かない
2. DSI と HDMI の周囲では、同じ層のベタ GND を抜く
3. 信号ビアの近くに GND ビアを置く
4. ペア内の差は DSI と HDMI が 0.1 mm 以内、USB が 0.3 mm 以内。HDMI の長さは 7.6〜8.3 mm（KiCad のルールで検査する）
5. DSI のペア間の差は 10 mm 以内を目安にする（約 60 ps。1 ビットは 1000 ps）
6. 高速線と水晶には、テストポイントを付けない
7. 注文時は「Impedance control」と層構成 JLC04161H-7628 を指定する

### 6.4 配置を見直すとき

- **U1、U2、J1、D2、D3 はまとめて動かす。** 位置関係が変わると高速配線は引き直しになる
- ロックしてあるのは HDMI、DSI、USB の配線だけ
- スルーホール部品のパッドは基板端から 1 mm 以上離す（ルール設定済み。今の最小は、スイッチの位置決め穴が 1.37 mm、それ以外が 1.77 mm）
- 降圧電源（U3、L1）は LINE と DAC から離しておく。今は J6 と右辺の間にある
- RESET と BOOT は右辺、MODE は左辺から動かさない。押す部分が基板端から約 0.4 mm 出る（3D モデル上の値）。HDMI 端子の出っ張りより短いので、ケース側に押し棒が要る

## 7. 主な部品と選んだ理由

値と番号のマスターは回路図。

| 用途 | 部品 | 理由 |
|---|---|---|
| 3.3V | SY8089A1AAC | 2A。出力電圧は分圧抵抗で決める |
| 1.8V | AP2112K-1.8 | 600 mA。Adafruit も同じ SOT-23-5 の LDO（AP2127K-1.8） |
| LT8912B の電源フィルタ | BLM18PG121SN1D ×2、GZ1608D601TF（PLL だけ） | 電流が不明な系統には 2A 品を使う |
| DAC 用 3.3V | ME6211C33 | Retro と同じ独立 LDO |
| USB-A の電源 | TPS2065C、100 µF（1206） | 積層セラミックなので、電圧をかけると実効容量が下がる |
| ESD | TPD4E05U06 ×4 | HDMI は Adafruit と同じ構成。USB-A にも使う |
| 状態 LED | WS2812B-2020-V6（C52917434） | 電源 3.3〜5.3V、High の判定が電源の 0.55 倍以上（データシート）。3.3V の電源と信号だけで使える。旧品種 C965555 は 3.7V 以上が必要 |
| RTC | RX8900CE:UB0（C5903517） | Retro と同じ。水晶内蔵、温度補償あり。Economic 実装に対応、在庫 790 個（2026-12-25） |
| 電池コネクタ | 53398-0271（C122410） | PC 用の電池をそのまま挿せる。高さ 4.7 mm。Economic と Standard の両対応、Extended 部品（2026-12-26、部品ページ）。在庫は未確認 |
| RESET / BOOT / MODE | GT-TC018A-H0375-L1（C963235） | 横押しの表面実装。Retro でも使用 |

## 8. テストポイント

裏面、φ1.5 mm、34 か所。

| まとまり | 表示 |
|---|---|
| 電源 | 5V、3V3、1V8、3V3A（DAC）、VBUS（USB-A）、H5V（HDMI）、VDD / VCCA / PLL（LT8912B） |
| 起動・書き込み | TX、RX、EN、BOOT、D−、D+（予備デバッグ USB） |
| I2C | SDA、SCL（3.3V 側）、SDA18、SCL18（1.8V 側） |
| LT8912B | RST、BCK18、LR18、DAT18（1.8V 側） |
| HDMI | HPD、HSDA、HSCL |
| 音声 | DOUT |
| 予備 GPIO | G34、G36（起動時の設定に関わる。起動中に外から駆動しない） |
| GND | 3 か所と、オシロの GND 線用の穴 2 か所（両面） |

## 9. 既知の弱点

- ケーブルが 4 辺すべてから出る。ケースの形に影響する
- microSD と USB-A の横に並ぶ配線は、部品の下を通っている
- Stamp の下の L1 にも、5V と低速の配線が通っている
- RGB LED の信号 G29 は基板の右下から上辺まで長く引いている。起動直後の点灯を防ぐため 10k で GND に落とした
- LT8912B の VDD（0.15 mm、一部 0.2 mm）と +1V8（0.25 mm）は細い配線で引いている
- 降圧電源の 3.3V は、内層を通って HDMI 端子の下から基板上部へ回る。負荷時の電圧降下は未計算
- 高速線以外の配線の多くは自動配線

## 10. 製造と調達

- 基板製造と実装は JLCPCB。Stamp と LT8912B は Global Sourcing で調達する
- LT8912B（C2892102）は、JLCPCB で在庫切れの表示（2026-12-25）。代理店には在庫表示があるが、正規品かどうかの確認が必要
- Stamp-P4（S013）の JLCPCB 部品番号は C54799499。在庫 0 で予約注文の扱い、実装区分は SMT Assembly（Economic / Standard）。表示価格の約 $0.04 は仮の値とみられる（推定）。P4X（S013-X）の番号は見つからない（2026-12-25）
- HDMI 端子（HDMI-001、C138388）は JLCPCB の在庫が 6,697 個（2026-12-25）。先行調達は不要。Harucom Board は別の端子 HDA65-N1S1-4000-A（C22357889、在庫 20 個）を使っている。代替候補の C7501809 はフットプリントが未確認
- RGB LED は Standard 実装だけの対応（2026-12-25）。Economic では付かないので、費用を抑えるときは LED を手で付けるか外す
- LED を除けば、部品ページの表示と基板の条件は Economic 実装に収まる（2026-12-25）。注文は 1.6 mm、緑、HASL か ENIG、2〜50 枚、片面実装。LT8912B の端子間隔 0.4 mm は Economic の下限ちょうど
- Standard 実装は単品 70×70 mm 以上が条件。この基板は幅 54 mm なので、Standard にするなら面付けが要る
- J6 は部品表に入れていない。使うときに市販の 2×10 ピンヘッダーをはんだ付けする
- 調達の入口（2026-12-25 の部品ページ）: Stamp-P4 は Pre-order（最小 1 個）。LT8912B は通常購入できず、Request a Quote（最小 3 個、目安 $3.17）か Global Sourcing を使う
- 部品が JLCPCB の倉庫に届いてから、基板と実装を注文する。調達した部品だけを送ってもらうことはできない
- Global Sourcing の部品は、数が足りない場合があるので余分に頼む。モジュールは関税 3〜30%、湿気に弱い部品は乾燥（$8）が加わることがある
- Global Sourcing の部品は、支払い後のキャンセルと返品ができない。実装できないと判定された場合は返金される

## 11. 参考資料

- [JLCPCB の部品実装の条件（Economic / Standard）](https://jlcpcb.com/capabilities/pcb-assembly-capabilities)
- [Stamp-P4X（M5Stack Docs）](https://docs.m5stack.com/en/core/Stamp-P4X)、[回路図 V1.0](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1308/StampP4X_V1.0_sche_20260624.pdf)、[KiCad フットプリント](https://github.com/m5stack/M5_Hardware/blob/master/KiCad/Footprints/M5Stack.pretty/Stamp-P4X.kicad_mod)
- [Stamp-P4（M5Stack Docs、回路図あり）](https://docs.m5stack.com/en/core/Stamp-P4)
- [M5Stack 公式の部品データ（P4 / P4X）](https://github.com/m5stack/M5_Hardware)
- [CoreP4X（M5Stack Docs）](https://docs.m5stack.com/en/core/CoreP4X)、[回路図](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1302/CoreP4X_SCH_20261112.pdf)
- [Stamp-AddOn C6 のピン（Kuriosity）](https://kuriosity.sg/products/stamp-addon-c6-for-p4-module-esp32-c6-wi-fi-6?variant=68383026348345&country=ZM&currency=SGD)
- [Adafruit LT8912B 基板データ](https://github.com/adafruit/Adafruit-LT8912B-DSI-to-DVI-Converter-PCB)、[ライブラリ（HDMI 音声）](https://github.com/adafruit/Adafruit_LT8912B)、[CircuitPython 版の音声試験結果](https://github.com/adafruit/Adafruit_CircuitPython_LT8912B/pull/2)
- [ESP32-P4 v3.x User Guide](https://documentation.espressif.com/esp32-p4-chip-revision-v3.x_user_guide_en.html)
- [JLCPCB Global Sourcing の条件](https://jlcpcb.com/help/article/global-sourcing-parts-order-terms-conditions)
- [Stamp-AddOn C6 For P4（M5Stack Docs）](https://docs.m5stack.com/en/stamp/Stamp-AddOn_C6_For_P4)、[回路図](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1220/SCH_C6_Add-on_Stamp-P4_2026_03_16_15_10_59.pdf)
- [RX8900CE アプリケーションマニュアル（Epson）](https://download.epsondevice.com/td/pdf/app/RX8900CE_en.pdf)
- LT8912 Datasheet R1.8（Lontium、2016-11-08）。「Confidential」の表示があるので、PDF をリポジトリーに入れない
- Olimex MIPI-HDMI Rev.B: リポジトリの外の `ref/MIPI-HDMI/`
