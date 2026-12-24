# Narya Board *Modern* — Stamp-P4 / P4X 小型版 設計検討

**版数**: draft r0.7 / 2026-12-25
**状態**: KiCad プロジェクト `../narya_v4/` に rev0.2 試作設計（全回路・全配線）を作成。**発注前のレビューが必要**。現状は §7 を参照
**画像**: `narya_v4-render.png`（外観）、`narya_v4-layers.png`（左から表面・L3・裏面）、`narya_v4-schematic.png`（回路図）
**関連**: 旧案は `narya-modern-spec.md`（Waveshare ESP32-P4-Module 版、r0.1）。配置図は `narya-modern-stamp-p4x-floorplan.svg`

記載の確度は次のとおり。
- **確認済**: 公式資料または公開されている基板データで確認
- **概算**: フットプリントや見積りからの計算値
- **未確認**: 実機または回路図の目視で確認が必要

---

## 1. 要件

- M5Stack Stamp-P4X（ESP32-P4NRW32X）または Stamp-P4（ESP32-P4NRW32）と MIPI-HDMI 変換 IC（LT8912B）を使う
- HDMI 端子（音声込み）、LINE 出力、USB Type-A ホスト、SD カード、GROVE（I2C）
- なるべく小さい自作基板 1 枚にまとめる
- 映像は **1280×720（720p）を基準**とする。試作機で安定している設定をそのまま使う（§3.1）

**現状**: ESP32-P4-NANO＋Olimex MIPI-HDMI 構成でおおむね動作し、1280×720 で安定している。CoreP4X は液晶での起動まで確認。

**今回の範囲外**: RTC、ユーザーボタン、GROVE 2 個目、USB ハブ、無線。無線は Stamp-AddOn C6 で後付けの余地がある。

### 1.1 Stamp-P4 と Stamp-P4X

**基板は 1 種類で両対応にする。** M5Stack 公式データを比較した結果、KiCad フットプリントの 65 パッド（位置・寸法）と、Altium シンボルの 65 端子名がすべて一致した。以降の「Stamp-P4X」の端子に関する記述は Stamp-P4 にもそのまま当てはまる。

| | Stamp-P4（S013） | Stamp-P4X（S013-X） |
|---|---|---|
| SoC | ESP32-P4NRW32 | ESP32-P4NRW32X（v3.x） |
| クロック | 360 MHz | 400 MHz |
| 外形 | 29.8×22.0×4.3 mm | 29.8×22.0×4.1 mm |
| Flash / PSRAM | 16 MB / 32 MB | 16 MB / 32 MB |
| 入手性（2026-12-25 時点の検索） | DigiKey 182 個（$12.95）、Mouser 16 個、M5Stack 直販あり | M5Stack の一覧に今週の新製品として掲載。DigiKey / Mouser の掲載は見つからず |
| 近い動作実績 | P4-NANO＋Olimex で 720p が安定（P4-NANO のチップ版は要確認） | CoreP4X で液晶起動まで |

- **初版は Stamp-P4 で組むのが安全**。調達でき、720p の実績がある構成に近い。P4X は入手できた時点で同じ基板に載せる
- ファームは v1.x 用と v3.x 用で別ビルドになる。Stamp-P4 のチップ版は公式ページに記載がないため、届いたら `esptool` で確認する

### 1.2 製造と調達

- 基板製造と実装は JLCPCB。Stamp と LT8912B は Global Sourcing で調達する方針
- Stamp-P4 は DigiKey / Mouser に在庫があり、JLCPCB はこの 2 社からも調達している
- LT8912B は JLCPCB の部品番号 C2892102 がある。現在の在庫は未確認。DigiKey / Mouser での取り扱いは確認できていない
- Global Sourcing の部品は、支払い後のキャンセル・返品ができない。実装できない部品と判定された場合は返金される。**Stamp（半割りスルーホール、上面に部品と USB-C、個装品）を実装できるか、注文前に JLCPCB へ問い合わせる**

## 2. 結論

> **rev0.2 で変わった点**: 外形は **40×66 mm**、USB-A は**左側面**。以下の案A / 案B と `narya-modern-stamp-p4x-floorplan.svg` は初期の検討案として残す。


- 実現可能。初版は **案A（40×60 mm、4 層、片面実装）** を推奨
- ピン配置は **CoreP4X に合わせる**。ファームの主な差分を「液晶 → LT8912B」に絞るため
- 小型版は案B（35×58 mm、両面実装）。案A の動作確認後に検討
- P4X チップ直付けは見送り。モジュールが約 22×30 mm と小さく、コア電源・Flash・水晶を自作する手間に見合わない

| | 案A | 案B |
|---|---|---|
| 外形 | 40×60 mm | 35×58 mm |
| 面積（NANO 50×50＋MIPI-HDMI 24×60 との比） | 約 61% | 約 52% |
| 実装 | 片面 | 両面（microSD と電源が裏） |
| 向き | 初版。測定・手直しが楽 | 動作確認後の小型版 |

寸法はフットプリントを並べて重なりがないことを確認した**概算**。案A は DSI 区間のみ試し配線済み（§6.1）。取付穴は未配置。案B は、モジュールのパッドが基板端に近すぎるため 34 mm から 35 mm に広げた。

## 3. 機能ブロック

| 機能 | 構成 |
|---|---|
| HDMI 映像 | DSI 2 レーン → LT8912B → HDMI Type-A。基準 1280×720（§3.1） |
| HDMI 音声 | I2S 3 本 → 抵抗分圧（1k / 1.2k、3.3V → 1.8V）→ LT8912B |
| LINE 出力 | 同じ I2S を PCM5102A に並列接続 → 3.5mm ジャック |
| USB-A ホスト | モジュールの USB2 HS 端子、VBUS は TPS2065 |
| microSD | SPI で開始。4bit SDMMC（slot1）にも切替可能な配線 |
| GROVE | 内部 I2C と別バス（LT8912B の 0x48/0x49/0x4A との衝突を避ける） |
| 書き込み・給電 | Stamp-P4X 上の USB-C |

### 3.1 映像の基準設定

**1280×720 を基準とする（2026-12-25 決定）。** 試作機で安定している設定を変えずに移植し、基板の合否もこの設定で判定する。1080p30 など他の解像度は合格条件に含めない。

出典: Family mruby の develop ブランチ `main/drivers/display_local/board/naryav4/lgfx_naryav4.hpp`。実機からの読み出しではなくソースの抜粋で、試作機に入っている版も同じ内容。

| 項目 | 値 |
|---|---|
| 解像度 | 1280×720 |
| ピクセルクロック | 80 MHz（PLL_F240M ÷ 3） |
| リフレッシュレート | 約 64.65 Hz（計算値） |
| H: FP / sync / BP / total | 110 / 40 / 220 / 1650 |
| V: FP / sync / BP / total | 5 / 5 / 20 / 750 |
| 同期極性 | H、V とも 1 |
| VIC / アスペクト比 | 4 / 16:9 |
| DSI | 2 レーン、1000 Mbps/レーン |
| DSI PHY 電源 | 内蔵 LDO ch3、2500 mV |
| ピクセル形式 | RGB888 |
| フレームバッファ | 1 枚、約 2.76 MB（PSRAM）、4 KB 境界に配置、表示中の面へ直接描画 |
| disable_lp | true |

ソースの `_dpi` 直前にある「800x600、40 MHz」のコメントは以前の設定の説明で、実際の値ではない。

**帯域（計算値）**

| 項目 | 値 |
|---|---|
| DSI: 画素を送っている区間 | 1920 / 2000 Mbps = 96% |
| DSI: ブランキングを含む 1 ライン平均 | 約 74%（画素データのみ） |
| PSRAM 読み出し: 平均 | 約 179 MB/s |
| PSRAM 読み出し: 画素を送っている区間 | 約 240 MB/s |

- タイミングの形は CTA の 720p60（VIC 4）と同じだが、クロックは規格の 74.25 MHz より約 7.7% 高い。**接続先によっては映らない可能性がある**
- 既定のクロック源 240 MHz の整数分周で作れるのは 80 MHz や 60 MHz で、74.25 MHz は作れない。APLL も選べるが未検証
- ESP-IDF v5.5.3 と v6.0 のどちらも、DPI の既定クロック源は PLL_F240M。P4X（v3.x）用に別の既定値はなく、80 MHz をそのまま使える見込み
- 一方、DSI PHY の PLL 基準クロックは v3.x で選択肢が異なる。1000 Mbps/レーンの動作は P4X で確認する
- 旧仕様 §3.2 の計算式（×1.25×1.15×1.2）では必要レートが 1656 Mbps/レーンとなるが、実際は 1000 Mbps/レーンで安定している。この式は**可否の判定に使わない**（×1.25 は 8b/10b 符号化の係数だが、D-PHY はこの符号化を使わない）

## 4. ピン割り当て（案）

パッド番号は Stamp-P4X 回路図 V1.0 から抽出したもの。**KiCad に入れる前に回路図 PDF とピンマップ画像で目視確認すること。**

| 機能 | 信号 | GPIO | パッド | CoreP4X と同じか |
|---|---|---|---|---|
| I2S | BCLK | G6 | 18 | 同じ |
| I2S | LRCK | G4 | 16 | 同じ |
| I2S | DATA | G3 | 45 | 同じ |
| 内部 I2C（LT8912B） | SDA | G11 | 4 | 同じ |
| 内部 I2C（LT8912B） | SCL | G9 | 6 | 同じ |
| GROVE | SDA | G18 | 25 | 同じ（PORT.A） |
| GROVE | SCL | G16 | 27 | 同じ（PORT.A） |
| microSD | CS / D3 | G50 | 10 | 同じ |
| microSD | MOSI / CMD | G7 | 8 | 同じ |
| microSD | MISO / D0 | G8 | 7 | 同じ |
| microSD | SCK / CLK | G10 | 5 | 同じ |
| microSD | D1（4bit 用） | G49 | 12 | 追加 |
| microSD | D2（4bit 用） | G1 | 9 | 追加 |
| USB-A | D+ / D− | 専用端子 | 40 / 41 | 同じ |
| LT8912B | RESET | G12（仮） | 3 | 新規。1k/1.2k で 1.8V に分圧。起動直後はリセット状態 |
| HDMI | HPD 検出 | G15（仮） | 1 | 新規 |
| PCM5102A | XSMT | G14（仮） | 2 | 新規 |
| microSD | カード検出 | G0（仮） | 11 | CoreP4X は I/O エキスパンダ |
| USB-A | VBUS EN | G33（仮） | 50 | CoreP4X は I/O エキスパンダ |
| USB-A | 過電流 FLG | G31（仮） | 51 | 新規 |
| HDMI DDC（EDID） | SDA / SCL | G28 / G30（仮） | 52 / 53 | 新規。内部 I2C と分けたので 0x4A の衝突がない |
| UART0 | TX / RX | G37 / G38 | 30 / 32 | 裏面テストパッド |
| BOOT | ボタン SW1 | G35 | 36、48 | — |
| RESET | ボタン SW2 | CHIP_EN | 34 | — |
| 予備デバッグ USB | D− / D+ をテストパッドへ | G26 / G27 | 19 / 17 | §6-4 参照 |

**DSI パッド（57〜64）**: 57 D0_N、58 D0_P、59 GND、60 CK_P、61 CK_N、62 GND、63 D1_N、64 D1_P

**電源パッド**: 14 VIN、15 5V_USB_IN、28 SOC_3.3V、39 SYS_5V

**外部に出ている GPIO**: G0〜G39、G41、G49、G50、G52 の 44 本

### microSD の注意

- 旧仕様の SDMMC slot0（CLK=G43、CMD=G44、D0〜D3=G39〜G42）は、G40・G42〜G44 が端子に出ていないため**使えない**
- Stamp-AddOn C6 は CLK=G43、CMD=G44、D0〜D3=G45〜G48、RST=G42 を使用（販売店資料）。slot0 の固定ピンと並びが違うため、slot1 を使うと推定
- したがって **AddOn C6 と併用するときは SD を SPI のままにする**

## 5. 電源

| レール | 生成 | 供給先 |
|---|---|---|
| 5V | Stamp の USB-C → 5V_USB_IN（15 番、JP1）。代替は SYS_5V（39 番、JP2） | USB-A VBUS、HDMI +5V、降圧 IC |
| 3.3V（モジュール内） | 内蔵 SY8089。回路図の注記は 600mA | P4 本体。**外部負荷には使わない** |
| 3.3V（基板側） | 降圧 IC を追加（SY8089 系） | LT8912B 周辺、SD、PCM5102A |
| 1.8V | LDO または降圧 IC | LT8912B コア |

- 5V 入力の合計は約 1.2A（**概算**。USB 機器 500mA を含む）
- モジュールの USB-C 保護 IC（AW32901）を通せる電流は**未確認**
- LT8912B の 1.8V 電流も**未確認**。試作機で実測し、LDO か降圧 IC かを決める

## 6. 設計上の注意点

1. **LT8912B の I2S は 1.8V 側**
   - Adafruit の LT8912B 基板は、74LVC125A を 1.8V で動かして BCLK / LRCLK / DIN を変換している
   - rev0.2 では部品を減らすため、IC の代わりに抵抗分圧（1k / 1.2k）を使う。実機では未確認
   - 旧ピン表（`NaryaBoard-Modern-Pinmap.xlsx`）は 3.3V 直結なので、そのまま流用しない
   - I2C と RESET も 1.8V 側。BSS138 で変換する
   - LT8912B のピン: 58 = DATA、59 = LRCK、60 = BCLK
2. **HDMI 音声の形式**: 48kHz、Philips I2S、32bit スロット（64fs）、MCLK 不要。Adafruit の試験では 44.1kHz は無音だったため、48kHz へのリサンプルが必要。ピクセルクロックが規格値と違うため、LT8912B が音声クロックの再生値（CTS）を自動計測しない場合は調整が要る。48kHz（N=6144）での計算値は、80 MHz で 80000、74.25 MHz で 74250
3. **DSI は直結できず、並べ替えが必要**。詳細は §6.1
4. **USB 書き込み**: CoreP4X は出荷時の eFuse（USB_PHY_SEL=1）でデバッグ USB が G26/G27 側。Stamp-P4X の USB-C は G24/G25 につながる。単体モジュールの eFuse 状態は**未確認**
5. **CoreP4X の I/O エキスパンダ（M5IOE1）依存**: 電源のオンオフと SD カード検出の処理は GPIO 直結に書き換える
6. **ファーム**: P4X（v3.x）は ESP-IDF 5.5.3 以降または 6.0 以降。v1.x 用とはイメージを共用できない

### 6.1 Stamp-P4X → LT8912B の DSI 配線

**判断: 成立する。** KiCad の試し配線（`../narya_v4/`）で、DSI 6 本の配線は DRC 違反 0 件。並びが合わないため、D0 と D1 はビアで層を替えて並べ替えた。画像: `narya-modern-dsi-routing.png`（左が表面、右が裏面）

**試し配線の結果**

| ペア | 長さ P / N（ビア込み） | ペア内の差 | ビア（1 本あたり） |
|---|---|---|---|
| CK | 8.5 / 8.7 mm | 0.25 mm | 0 |
| D0 | 13.1 / 12.9 mm | 0.16 mm | 2 |
| D1 | 16.6 / 16.6 mm | 0.01 mm | 2 |

- 線幅 0.18 mm、間隔 0.15 mm。JLC04161H-7628 で差動 約 104Ω（近似式による計算値。発注前に JLCPCB の計算ツールで確定する）
- ビアは 0.5 / 0.3 mm。最小間隔 0.15 mm
- CK と D1 の差は約 8 mm、約 50 ps。1 ビット 1000 ps の約 5% で、初版では調整しない
- モジュールを当初の配置図より 0.4 mm 左へ寄せた。右側のパッドが基板端に 0.26 mm まで近づいていたため
- LT8912B の 5 番ピン（VCCA）は D1 と CK に挟まれる。電源はピンのすぐ外側のビアで裏面へ逃がす。隙間が狭いので、電源配線のときに最初に確認する

部品面から見た並び（モジュールの DSI 辺を上、LT8912B の 1〜16 番ピンを下に向けて向かい合わせた場合、左 → 右）

```
LT8912B  :  D0P(1) D0N(2) | D1P(3)  D1N(4)  | CKP(7)  CKN(8)
Stamp-P4X:  D0N(57) D0P(58) | CKP(60) CKN(61) | D1N(63) D1P(64)
```

| ペア | ずれ | 配線方針 |
|---|---|---|
| CK | P/N の並びは一致 | L1 のまま、ビアなしで直結 |
| D1 | CK をまたぐ。P/N も逆 | L4 で CK の下をくぐり、P/N を入れ替える |
| D0 | P/N が逆 | L4 で P/N を入れ替える |

**端子の形状**

- Stamp-P4X の端子は、モジュール基板の端面にある半割りスルーホール。底面パッドではない
- 公式フットプリントのパッドは長さ 1.0 mm で、中心がモジュールの端とほぼ一致する。約 0.5 mm が外側に見え、約 0.5 mm がモジュールの下に入る
- DSI（57〜64 番）は USB-C の反対側の辺にあり、幅 0.5 mm、1.0 mm ピッチ。配線はパッドの外側から LT8912B へ直接引き出せる
- モジュールの基板は 22×28 mm。全長 29.8 mm との差の約 1.8 mm は USB-C の張り出しと推定
- USB-C 側の端子（39〜45 番）にもはんだ付け部が要るため、自作基板はモジュール基板の端より 0.8 mm 以上外へ延ばす。この場合、USB-C は基板端から約 1 mm 突き出る（概算）

**根拠（基板データの解析）**

| 基板 | DSI 1 本あたりのビア | 配線 |
|---|---|---|
| Olimex MIPI-HDMI Rev.B（試作機で使用中） | 2 個 | 表面と裏面を通る。裏面だけで約 17 mm 以上 |
| Adafruit LT8912B（2 層基板） | 2 個 | 合計で約 15〜26 mm |

- 試作機はこのビアに加えて FFC とコネクタを通り、1000 Mbps/レーンで安定している
- 自作基板はモジュールと IC のパッド間が約 6 mm で、FFC もない

**設計ルール**

1. L4 を通る範囲は、L3 も切れ目のない GND にする（L2・L3 とも GND）。電源パターンは置かない
2. 信号ビアのすぐ横に GND ビアを置く
3. 100Ω 差動。ペア内の長さの差は 0.5 mm 以内（KiCad のカスタムルールに設定済み）、ペア間は 10 mm 以内を目安にする（1000 Mbps の 1 ビットは 1000 ps、10 mm の差は約 60 ps）
4. モジュールの DSI 端子の間にある GND（56、59、62、65）は、それぞれ近くのビアで L2 に落とす
5. LT8912B の向きは Olimex と同じにする。TMDS は右側面（21〜31 番）から出るので、IC の右側に約 6 mm の配線領域を空ける。水晶と 1.8V 電源は左側に置く
6. モジュールの直下には、L1 に DSI 以外の配線やビアを置かない

**P/N とレーンの入れ替えレジスタ**: 公開ドライバのレジスタ名とコメントから、LT8912B にはその設定があると読める。ただし設定値は非公開で未検証のため、**基板側で正しくつなぐ**。

**未確認**
- Stamp の DSI 端子の並びは、回路図 PDF と公式の部品ライブラリ（P4、P4X とも）で一致。発注前に実物の導通でも確認する
- モジュール内部の DSI 配線長とペア間の差
- P4X（v3.x）での 1000 Mbps/レーンの動作

## 7. rev0.2 試作設計（KiCad `../narya_v4/`）

### 仕様

| 項目 | 内容 |
|---|---|
| 外形 | 40×66 mm、4 層（JLC04161H-7628）、部品はすべて表面 |
| 上辺 | LINE（左）、GROVE（中央）、HDMI（右） |
| 左辺 | microSD（上）、USB-A（下） |
| 下辺 | Stamp の USB-C |
| 部品表 | `../narya_v4/narya_v4-bom.csv` |

40×60 mm では部品の占有率が 91% になり、配線の余地がなかったため縦を 6 mm 延ばした。

### チェック結果（KiCad 9.0.8）

- 未配線 0、設計ルールのエラー 0、回路図と基板の不一致 0
- DRC の警告は 21 件。シルクの基板端からのはみ出し 16、シルクの重なり 2、部品ライブラリとの差 2、使っていないビア 1
- LT8912B、HDMI 端子、PCM5102A の接続は、Olimex・Retro の実績回路と突き合わせて一致
- 部品番号は Retro で使った番号の流用か、LCSC / JLCPCB のページ・部品一覧での照合による。発注時に JLCPCB の BOM 画面で型番と在庫を再確認する

### 主な部品と理由

| 用途 | 部品 | 理由 |
|---|---|---|
| 3.3V | SY8089A1AAC（100k / 22k で 3.33V） | 分圧抵抗が必要。旧仕様の「固定 FB」は誤り |
| 1.8V | AP2112K-1.8（600 mA） | Adafruit も SOT-23-5 の LDO（AP2127K-1.8）を使っている |
| LT8912B の電源フィルタ | BLM18PG121SN1D（2 A）×2、GZ1608D601TF（200 mA、PLL のみ） | 電流が不明な系統には 2 A 品を使う |
| DAC 用 3.3V | ME6211C33 | Retro と同じ独立 LDO |
| USB-A の電源 | TPS2065C、100 µF（1206） | Retro の 120 µF 電解はスペースの都合で変更。DC バイアスで実効容量は下がる |
| ESD | TPD4E05U06 ×4 | HDMI は Adafruit と同じ構成。USB-A にも使う |

### 5V の取り出し（裏面のはんだジャンパー）

- JP1（出荷時接続）: Stamp の 5V_USB_IN（15 番）から取る
- JP2（出荷時開放）: SYS_5V（39 番）から取る
- Stamp 回路図からの推定では、SYS_5V の手前に理想ダイオードがある。USB-A の負荷を避けるため 15 番を既定にした。**15 番が USB-C の 5V に直結しているかは未確認**
- JP1 と JP2 を同時に接続しない

### 発注前に必ず確認すること

1. Stamp の実物で、5V_USB_IN（15 番）に USB-C の 5V が出るか、2 A 近く流せるか
2. LT8912B のフットプリントを、メーカーの寸法図または実物と照合する
3. コネクタ（HDMI-001、TF-PUSH、PJ-327C-4A、USB-231-ARY）の張り出しを実物またはデータシートで確認する。HDMI-001 だけは実績がない
4. 差動インピーダンスを JLCPCB の計算ツールで確定する
5. HDMI 音声を P4-NANO＋Adafruit 6539 で確認する
6. 回路図と配線を人の目でレビューする。配線の多くは自動配線

### 既知の弱点

- 取付穴がない。ケースで基板の縁を押さえる前提
- microSD と USB-A の横に並ぶ配線は、部品の下を通っている
- LT_VDD（1.8V）と +1V8 は細い配線（0.25 mm）で引いている
- USB-A の D+/D− は、ESD 素子がコネクタの手前ではなく分岐した先にある
- 降圧電源（左上）が LINE 端子と DAC に近い。ノイズが乗る場合は次版で離す

## 8. 検証計画

| # | 内容 | 使う機材 | 状態 |
|---|---|---|---|
| 1 | P4X 向けビルドと起動 | CoreP4X | 液晶での起動は確認済み |
| 2 | USB-A ホスト、SPI の SD、PORT.A の I2C、I2S 音声 | CoreP4X | 未 |
| 3 | HDMI 音声（**80 MHz の基準設定のまま**確認する） | P4-NANO＋Adafruit 6539（15→22 ピン DSI 変換ケーブルが必要） | 未 |
| 4 | LT8912B の 1.8V 電流測定 | P4-NANO＋Olimex MIPI-HDMI | 未 |
| 5 | Stamp 単体の USB-C 書き込みと、チップ版の確認 | Stamp-P4（入手できれば P4X も） | 未 |
| 6 | P4X での 720p 出力（§3.1 の基準設定、長時間の連続表示） | 初版基板 | 未（事前に試せる構成がない） |
| 7 | 720p 表示と HDMI 音声・SD・USB の同時動作（PSRAM アンダーランの有無） | P4-NANO、のちに初版基板 | 未 |

- CoreP4X の DSI は内蔵液晶につながり、公式資料の外部端子一覧にないため、HDMI の検証には使えない
- Olimex MIPI-HDMI は LT8912B の I2S 3 本が未配線のため、HDMI 音声の検証には使えない
- 3 は基板の発注前に済ませる

## 9. 未決事項

- LT8912B の調達。JLCPCB（C2892102）は在庫切れの表示。代理店の在庫表示はあるが、正規品かどうかの確認が必要
- 基板の取付穴とケース
- 仮割り当てにした GPIO（§4 の「仮」）
- 80 MHz（約 64.65 Hz）で映らないモニタやテレビがあった場合の対応

## 10. 検討の経緯

- **2026-12-25** 案A / 案B を作成し、案A を推奨とした
- **2026-12-25** SD を G16〜G22 の SDMMC slot1 とする案を取り下げ。CoreP4X と同じ SPI 配線に 2 本足す形へ変更（CoreP4X のファームを流用するため）
- **2026-12-25** 映像の基準を 1280×720 に決定（試作機で安定しているため）
- **2026-12-25** 試作機の実際の設定値を §3.1 に転記。旧仕様の帯域計算式による判定は実績と合わないため取り下げ
- **2026-12-25** DSI の並びを座標で確認し、§6.1 を追加。CK ではなく D0・D1 をビアで並べ替える方針に変更。TMDS の配線領域を空けるため、LT8912B・水晶・1.8V 電源・DAC の配置を修正
- **2026-12-25** Stamp-P4X の端子が端面（半割りスルーホール）であることを、公式フットプリントで確認して §6.1 に追記
- **2026-12-25** Stamp-P4 と P4X の端子が完全に同一と確認し、両対応の基板とする方針にした（§1.1）
- **2026-12-25** JLCPCB で製造し、Stamp と LT8912B は Global Sourcing で調達する方針を追記（§1.2）
- **2026-12-25** KiCad プロジェクト `narya_v4` で DSI 区間を試し配線し、結果を §6.1 に追記
- **2026-12-25** 全回路の試作設計 rev0.2 を作成（§7）。外形を 40×66 mm に変更、USB-A を左側面へ移動、USB 電源制御と DDC のピンを変更

## 11. 参考資料

- [Stamp-P4X（M5Stack Docs）](https://docs.m5stack.com/en/core/Stamp-P4X)
- [Stamp-P4X 回路図 V1.0](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1308/StampP4X_V1.0_sche_20260624.pdf)
- [Stamp-P4（M5Stack Docs）](https://docs.m5stack.com/en/core/Stamp-P4)
- [M5Stack 公式の部品データ（P4 / P4X）](https://github.com/m5stack/M5_Hardware)
- [JLCPCB Global Sourcing の条件](https://jlcpcb.com/help/article/global-sourcing-parts-order-terms-conditions)
- [Stamp-P4X KiCad フットプリント](https://github.com/m5stack/M5_Hardware/blob/master/KiCad/Footprints/M5Stack.pretty/Stamp-P4X.kicad_mod)
- [CoreP4X（M5Stack Docs）](https://docs.m5stack.com/en/core/CoreP4X)
- [CoreP4X 回路図](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1302/CoreP4X_SCH_20261112.pdf)
- [Stamp-AddOn C6 のピン（Kuriosity）](https://kuriosity.sg/products/stamp-addon-c6-for-p4-module-esp32-c6-wi-fi-6?variant=68383026348345&country=ZM&currency=SGD)
- [Adafruit LT8912B 基板データ](https://github.com/adafruit/Adafruit-LT8912B-DSI-to-DVI-Converter-PCB)
- [Adafruit LT8912B ライブラリ（HDMI 音声）](https://github.com/adafruit/Adafruit_LT8912B)
- [CircuitPython 版の音声試験結果](https://github.com/adafruit/Adafruit_CircuitPython_LT8912B/pull/2)
- [ESP32-P4 v3.x User Guide](https://documentation.espressif.com/esp32-p4-chip-revision-v3.x_user_guide_en.html)
- ローカル: `ref/MIPI-HDMI/`（Olimex MIPI-HDMI Rev.B）、`HW_DESIGN.md`、`MODERN_DESIGN.md`
