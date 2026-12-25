# Narya Board *Modern* — 構想メモ / 仕様ドラフト

**版数**: draft r0.1
**作成日**: 2026-08-04
**位置づけ**: `retro/`（ESP32-WROVER-IE + ESP32-S3-WROOM-1 / NTSC出力）の後継系列。
`modern/` ブランチとして ESP32-P4 単体構成に刷新し、映像出力を **NTSC コンポジット → HDMI** に置き換える。

---

## 1. 設計方針（決定事項）

| 項目 | 決定 | 理由 |
|---|---|---|
| メインSoC | **ESP32-P4-Module**（Waveshare, P4 + 32MB PSRAM + 16/32MB Flash + ESP32-C6H8 同梱） | 1.8V PSRAM 系の電源分離と多層配線を回避。Wi-Fi 6 / BT 5 も同梱でSDIO配線が基板上に出ない。Retro版の「モジュールを載せる」設計思想を踏襲 |
| 映像出力 | **LT8912B を基板上に実装**（MIPI-DSI → HDMI Type-A） | Espressif 公式ドライバ `esp_lcd_lt8912b` があり、Olimex ESP32-P4-PC / MIPI-HDMI アダプタというOSHWの実装例が参照可能 |
| 構成 | **ESP32-P4 単体**（Retro版のデュアルESP32構成は継承しない） | P4 一つで映像・音声・USBホスト・SD・Wi-Fi(C6経由) を全部賄える。基板・ソフト両方が大幅に簡素化 |
| 基板層数 | **4層**（確定） | DSI・TMDS の 100Ω 差動が必須で2層は不可。4層で成立させるため §4 のレイアウト制約を厳守する |

---

## 2. ブロック構成

```
                  ┌──────────────────────────────┐
   USB-C(PWR/JTAG)│  ESP32-P4-Module (25×25mm)   │
        ──────────┤  ESP32-P4 400MHz dual RISC-V │
                  │  32MB PSRAM / 16MB Flash     │
                  │  + ESP32-C6H8 (Wi-Fi6/BT5.3) │
                  └──┬────┬────┬────┬────┬───┬───┘
        MIPI-DSI(2L) │    │I2S │I2S │SDMMC│USB│ I2C/UART/GPIO
                     │    │    │    │     │HS │
                 ┌───▼──┐ │  ┌─▼──────┐ ┌─▼───▼──┐  ┌──────┐
                 │LT8912│◄┘  │PCM5102A│ │microSD │  │GROVE │
                 │  B   │    └───┬────┘ └────────┘  │ ×2   │
                 └───┬──┘        │                  └──────┘
                 HDMI│      3.5mm│                ┌─────────┐
                  Type-A       Line out           │USB2.0HUB│
                                                  │ ×2 Type-A│
                                                  └─────────┘
```

---

## 3. 機能ブロック詳細

### 3.1 メインSoC — ESP32-P4-Module

| 項目 | 値 |
|---|---|
| 型番 | `ESP32-P4-Module`（16MB Flash）/ `ESP32-P4-Module-32MB` |
| SoC | ESP32-P4（HP: RISC-V dual-core 最大400MHz、LP: RISC-V 40MHz、L2MEM 768KB） |
| メモリ | PSRAM 32MB（パッケージ内蔵）、NOR Flash 16MB / 32MB |
| 無線 | ESP32-C6H8 内蔵、SDIO接続。Wi-Fi 6 (802.11 b/g/n/ax) + BT 5.3 |
| 外形 | 25 × 25 mm、88pin キャステレーション（1mm ピッチ）、IPEX / 基板端アンテナ |
| 電源 | 3.3V 単一 |
| 参考価格 | 約 $10 |

**Retro版からの主な変化**

- ESP32-P4 は **Wi-Fi / BT を内蔵しない** SoC だが、本モジュールは C6 を同梱しているので `ESP-HOSTED` 構成が基板設計に露出しない。
- **CH340 が2個とも不要**：P4 には USB Serial/JTAG が内蔵。USB-C 1本で書き込み・デバッグ・電源。
- MIPI-DSI / MIPI-CSI / USB HS はモジュール上の専用ピンに出ており、GPIO を消費しない。

### 3.2 映像出力 — MIPI-DSI → HDMI (LT8912B)

| 項目 | 値 |
|---|---|
| ブリッジIC | Lontium **LT8912B**、QFN-64 7.5×7.5mm EPAD付 |
| 電源 | コア 1.8V ＋ I/O 3.3V |
| 制御 | I2C（+ RESET）。Espressif 公式 `esp_lcd_lt8912b` ドライバあり |
| 出力 | HDMI 1.4、**HDCP なし**、最大 1080p60（IC単体の能力） |
| 音声 | I2S / SPDIF 入力を HDMI に埋め込み可能 |
| 色形式 | **ドライバは RGB888 のみ対応**（RGB565 での帯域削減は不可） |

#### 帯域の制約（重要）

ESP32-P4 の MIPI-DSI は **2データレーン × 最大 1.5 Gbps/lane = 3.0 Gbps** が上限。
RGB888 固定のため、実際に出せる解像度は以下のとおり計算で決まる。

| モード | pixel clock | 生データ | レーン単価 | +20%マージン | 判定 |
|---|---|---|---|---|---|
| 1920×1080 @60 | 148.50 MHz | 3564 Mbps | 2562 Mbps | 3074 Mbps | **✗ 不可** |
| 1920×1080 @30 | 74.25 MHz | 1782 Mbps | 1281 Mbps | 1537 Mbps | ○ 公式BSPに設定あり |
| **1280×720 @60（標準タイミング）** | 74.25 MHz | 1782 Mbps | 1281 Mbps | 1537 Mbps | △ 上限超過 |
| **1280×720 @60（reduced blanking）** | 64.0 MHz | 1536 Mbps | 1104 Mbps | 1325 Mbps | **◎ 主ターゲット** |
| 800×600 @60 | 39.79 MHz | 955 Mbps | 686 Mbps | 824 Mbps | ◎ 余裕 |
| 640×480 @60 | 25.20 MHz | 605 Mbps | 435 Mbps | 522 Mbps | ◎（※下記注） |

*計算式は ESP-IoT-Solution の MIPI DSI ガイドに従い、`pclk × bpp × 1.25(8b10b) × 1.15(protocol) ÷ lanes × 1.2(margin)`。*

- **主ターゲットは 1280×720@60Hz**。ただし CEA 標準の 74.25MHz タイミングだと計算上 1.5Gbps 上限を僅かに超える。
  Espressif 公式 BSP（`esp32_p4_function_ev_board`）は **reduced blanking（htotal 1440 / vtotal 741 → 約 64MHz）で `lane_bit_rate_mbps = 1000`** を使っている。本設計もこれに倣う。
- 1080p は **30Hz なら公式 BSP に設定があり実用可能**。60Hz は CVT-RB（138.6MHz / 133.3MHz）を使っても超過するため回避不能。
  公式 BSP の `LT8912B_1920x1080_PANEL_60HZ_DPI_CONFIG` には `This setting is not working yet` とコメントが付いている。
- **公式 BSP がサポートする解像度**: 800×600@60 / 1280×720@60 / 1280×800@60 / 1920×1080@30。
- 640×480@60 は必要レーンレートが DSI の推奨下限（480 Mbps/lane）付近まで落ちるので、レーンレートを固定して blanking を伸ばすか、レトロ解像度を内部でスケールアップして 720p タイミングで出す方が安全。
- フレームバッファ: 720p RGB888 = 2.76MB / 面。ダブルバッファで 5.5MB → 32MB PSRAM で余裕。
  PSRAM 帯域は 720p60 の読み出しだけで約 166 MB/s 必要。1080p60 は帯域面でも成立しない。

#### 回路上の注意

- DSI 差動 3ペア（CLK + D0 + D1）、TMDS 差動 4ペア。いずれも **100Ω 差動インピーダンス制御**。
- LT8912B の直下にべた GND、EPAD にサーマルビア多数。
- HDMI コネクタ側は TMDS/CEC/DDC/HPD すべてに **ESD 保護アレイ**を実装。HDMI +5V は電流制限スイッチ経由（規格上 55mA 以上供給）。
- HPD の 100kΩ プルダウン、DDC I2C の 4.7kΩ プルアップ（+3.3V）を忘れない。

### 3.3 音声

Retro版の PCM5102A 構成をそのまま踏襲しつつ、HDMI 音声を追加。

- **HDMI 音声**: P4 の I2S(0) → LT8912B の I2S 入力 → HDMI に埋め込み
- **アナログ音声**: P4 の I2S(1) → **PCM5102A** → 3.5mm ステレオジャック（`PJ-327C-4A`, Retro版流用）
- ESP32-P4 は I2S を 3ch 持つので同時使用可能

### 3.4 USB

| ポート | 用途 | 実装 |
|---|---|---|
| USB 2.0 **High-Speed** OTG | USB ホスト（キーボード / マウス / ゲームパッド） | → **USB2.0 HUB (SL2.1A or CH334F)** → Type-A × 2 |
| USB 2.0 Full-Speed / Serial-JTAG | 書き込み・デバッグ・電源入力 | USB-C × 1 |

- Retro版の **CH340C ×2 は削除**（P4 内蔵 USB Serial/JTAG に置き換え）。
- Type-A の VBUS には過電流保護スイッチ（`TPS2065` 系、Retro版流用）。

### 3.5 ストレージ

- microSD（`TF-PUSH`, Retro版流用）、**SDMMC 4bit** 接続
- ESP32-P4 の SDMMC は 2 スロット。slot0 は固定 IOMUX ピン、slot1 は GPIO マトリクス経由で任意 GPIO に振れる（P4 では slot1 も 8bit 可）。片方は C6 との SDIO リンク（モジュール内部）で使われるため、microSD はもう一方に割り当てる。**具体的な GPIO 割当はモジュールのピン配置表と回路図で確定させること**（→ §6 の未確定事項）

> **⚠ 基板設計上の重要な注意 — SDMMC の I/O 電源は `ESP_LDO_VO4` ドメイン**
> ESP32-P4 は `SOC_SDMMC_IO_POWER_EXTERNAL = 1` だが、これは**外付け LDO が要るという意味ではない**。
> P4 の**内蔵 LDO chan4** の出力がモジュールの **pin 66 (`ESP_LDO_VO4`)** に出ており、これが **GPIO39〜48 の電圧ドメイン**を駆動する。
> - 基板側にはこのピンへの**デカップリング（1µF + 10µF 程度）だけ**を置けばよい。外付けの切替 LDO は不要。
> - ドメインの**デフォルトは 1.8V**。3.3V の SD カードを使うには、ソフト側で `esp_ldo_acquire_channel()` を使い **3300mV に設定**する。
> - **GPIO39〜48 は全部この同じドメイン**。SD カード以外の 3.3V 固定機器をここに繋がないこと。
>   将来 UHS-I（1.8V 信号）に切り替えるとドメイン全体が 1.8V になるため、**この10本は SD 専用に確保**しておくのが安全。
> - なお UHS-I は 4-line SD カード専用。8bit バスは 3.3V eMMC の Default/High Speed でのみ使える組み合わせ。

**SDMMC slot0 の固定 IOMUX ピン（ESP-IDF ソースで確定）**

| 信号 | GPIO | モジュール pin |
|---|---|---|
| CLK | GPIO43 | 71 |
| CMD | GPIO44 | 72 |
| D0〜D3 | GPIO39, 40, 41, 42 | 67, 68, 69, 70 |
| D4〜D7 | GPIO45, 46, 47, 48 | 73, 74, 75, 76 |

slot1 は IOMUX を通らず GPIO マトリクス経由なので任意の GPIO に振れるが、本設計では **microSD を slot0 の IOMUX ピンに直結**して信号品質を優先する。

### 3.6 拡張・その他

- **GROVE × 2**（I2C / UART）— Retro版と同じ `ZX-HY2.0-4PWZ`
- **GPIO 拡張ヘッダ** — 2×20 ピンヘッダ
- **RTC** — `RX8900CE`（Retro版流用、I2C）
- **MIPI-CSI カメラ用 15pin FPC** — 任意。P4 の ISP を活かすなら実装しておくと後で効く
- **Ethernet (RMII + LAN8720/IP101)** — 任意。GPIO 消費が大きいので初版は見送り推奨
- ボタン: BOOT / RESET（+ ユーザーボタン数個）
- IR受光（`TSOP38236`）— Retro版の資産、リモコン入力用に残すか要検討

### 3.7 電源系統

| レール | 用途 | 採用部品 | LCSC# | 想定電流 |
|---|---|---|---|---|
| 5V | USB-C 入力、HDMI +5V、USB Type-A VBUS | TPS2065CDBV（電流制限） | C353882 | 約 1055mA |
| **3.3V / 2A** | P4 モジュール、LT8912B I/O、SD、周辺 | **SY8089A1AAC**（降圧DC-DC 2A） | C479074 | 約 1230mA |
| ↑ インダクタ | — | SWPA4030S2R2MT 2.2µH / Isat 2.95A | C36409 | — |
| **1.8V** | LT8912B コア | AP2112K-1.8TRG1（LDO 600mA） | C176944 | 約 300mA（暫定） |

- P4 は Wi-Fi 送信時 + DSI 動作時のピーク電流が大きい。Retro版の `AP7361C-33E`(LDO 1A) では余裕が乏しいので、**3.3V は DC-DC（SY8089A1AAC、固定FBで部品点数が少ない）** に変更する。より安価な TPS563201（C116592, $0.026）もあるが外付け FB 分圧が必要。
- 電源投入シーケンス（1.8V と 3.3V の順序）は LT8912B のデータシートで要確認。

> **⚠ 1.8V レールの発熱 — 要検証**
> LT8912B コアを仮に 300mA とすると、3.3V→1.8V の LDO 損失は **(3.3−1.8)×0.3 = 0.45W**。
> SOT-23-5 / SOT-25 の θJA は概ね 250℃/W なので **約110℃の温度上昇**となり、熱的に成立しない。
> 対策は次のいずれか:
> 1. **LT8912B の実消費電流をデータシート（NDA）で確定させる** ← まずこれ。300mA より大幅に小さければ問題ない
> 2. SOT-223 など放熱面積の大きいパッケージの LDO に変更する
> 3. 1.8V も DC-DC 化する（部品点数は増える）
>
> **この 1.8V の消費電流が、本設計で最も影響の大きい未確定パラメータ。**

---

## 3.8 ピンアサイン

詳細は **`NaryaBoard-Modern-BOM.xlsx` の「ピンアサイン」シート**（88pin 全数、重複チェック式つき）。ここでは要点のみ。

### GPIO の全体像

| 区分 | 本数 | 内容 |
|---|---|---|
| モジュールに露出している P4 GPIO | **49** | GPIO0〜13, GPIO20〜54 |
| モジュール内部専有（使用不可） | 6 | **GPIO14〜19 = ESP32-C6 との SDIO リンク**（CLK:18 / CMD:19 / D0-D3:14-17） |
| 割当済み | 35 | 下表のとおり |
| 予備（GPIO ヘッダへ開放） | 6 | GPIO0, 1, 23, 30, 32, 33 |
| 未使用・使用禁止 | 8 | strapping 4本 + LDO_VO4 ドメイン 3本 + GPIO54 |

> **当初懸念していた GPIO 不足は発生しない。** Waveshare の「28本」という記載は DEV-KIT の 2×20 ヘッダに出ている本数であって、モジュール自体は 49本出している。**I/O エキスパンダは不要**。
>
> また **Flash / PSRAM は専用ピンを使い GPIO を一切消費しない**（ESP32 / S3 とは異なるアーキテクチャ）。GPIO24〜37 は素直に汎用として使える。

### 主要な割当

| 機能 | GPIO | 備考 |
|---|---|---|
| **MIPI-DSI**（→LT8912B） | 専用ピン 34-39 | GPIO を消費しない |
| **MIPI-CSI**（カメラ、初版未実装） | 専用ピン 41-46 | 同上 |
| **USB 2.0 HS**（→USB HUB→Type-A×2） | 専用ピン 48, 49 | 専用 PHY。GPIO を消費しない |
| **USB 2.0 FS / Serial-JTAG**（→USB-C） | GPIO24, 25 | 書き込み・デバッグ・電源。HS と両立可能 |
| **microSD**（SDMMC slot0） | GPIO39-44 + CD:45 | ★LDO_VO4 ドメイン |
| **I2C0**（LT8912B, RX8900） | SDA:7 / SCL:8 | 内部バス。4.7kΩ プルアップ |
| **I2C1**（GROVE #1） | SDA:9 / SCL:10 | 外部バス。内部と分離 |
| **UART1**（GROVE #2） | TX:26 / RX:27 | |
| **I2S0**（HDMI 音声 → LT8912B） | MCLK:2 / BCLK:3 / WS:4 / DOUT:5 | |
| **I2S1**（アナログ音声 → PCM5102A） | BCLK:20 / WS:21 / DOUT:22 | XSMT は 10kΩ プルアップで常時 ON |
| LT8912B RESET | GPIO11 | 10kΩ プルダウン + ソフトで解除 |
| HDMI HPD 検出 | GPIO12 | 分圧して 3.3V に落とす |
| USB HUB RESET | GPIO28 | |
| USB 電源 EN / 過電流 FLG | GPIO29 / GPIO31 | 2ポート分をまとめて制御・ワイヤードOR |
| BOOT ボタン | GPIO35 | strapping pin |
| RESET ボタン | `ESP_EN` (pin 87) | |
| ユーザーボタン ×3 + モード SW | GPIO49, 50, 51, 52 | |
| ステータス LED ×2 | GPIO13, 53 | |
| IR 受光（継続要否は未決） | GPIO6 | 不要なら GPIO ヘッダへ |

### 注意が必要なピン

- **GPIO34〜38 は strapping pin**。GPIO35 を BOOT ボタンに使い、**34 / 36 / 37 / 38 は未使用のまま**にする（GPIO36 は 10kΩ プルアップ推奨）。
- **GPIO54 は C6 の `CHIP_PU` と内部共用**の可能性が高い。外部負荷をつけると C6 がリセットされる恐れがあるため **使用禁止**扱いとする。
- **C6 のファーム書き込み用**に `C6_U0RXD` (pin4) / `C6_U0TXD` (pin5) / `C6_IO9` (pin9, BOOT) をテストパッドかピンヘッダに出しておくこと。SDIO は内部完結なので通常運用では触らない。

---

## 4. 基板スタックアップ / レイアウト指針（4層で確定）

### スタックアップ

```
L1  Top     : 高速差動（DSI / TMDS）＋部品面      ← 差動はすべてここ
L2  GND     : ベタGND（分割禁止）                  ← L1 のリターンパス
L3  PWR     : 3.3V / 1.8V / 5V ポリゴン
L4  Bottom  : 低速信号・GPIO・部品裏面
```

- JLCPCB 4層標準 `JLC04161H-7628` を想定。L1↔L2 間の誘電体厚は約 0.2mm。
- **DSI・TMDS はすべて L1（Top）に配線し、L2 のベタ GND を必ずリターンパスにする。**
  L4 に落とすと L3(PWR) がリターンになり、インピーダンスもノイズも破綻する。

### 4層で成立させるための制約（厳守）

1. **差動ペアはビアを使わない。** どうしても必要なら、ペア両側にグラウンドビアを隣接配置（stitching via）。
2. 100Ω 差動、L1 のマイクロストリップで設計。JLCPCB のインピーダンス計算値で線幅／ギャップを確定させる（目安: W≈0.2mm / S≈0.15mm、要計算）。
3. ペア内スキュー ±0.15mm 以内、ペア間は 3W 以上（≥0.6mm）離す。
4. **DSI 配線長**: P4 モジュール ↔ LT8912B を **30mm 以内**（上限 50mm）。
5. **TMDS 配線長**: LT8912B ↔ HDMI コネクタを **30mm 以内**、同一層・ビアなし。
6. **L2 の GND は絶対にスリットを入れない。** 差動ペアの直下を他ネットが横切らないこと。
7. L3(PWR) の 3.3V / 1.8V ポリゴン境界が、L1 の差動ペア直下に来ないよう配置段階で避ける。

### 配置プラン

- 基板の片辺に **HDMI コネクタ → LT8912B → P4 モジュール** を一直線に並べ、DSI/TMDS を最短化する。
- モジュールを挟んだ反対側に USB-C / USB Type-A / microSD / 音声ジャックを配置。
- LT8912B 直下は L2 ベタ GND、EPAD にサーマルビアを 4×4 程度打つ。
- 1.8V LDO は LT8912B の至近に置き、デカップリングを EPAD 周りに集める。

---

## 5. Retro版からの部品継承マップ

| Retro版 | Modern版での扱い |
|---|---|
| ESP32-WROVER-IE + ESP32-S3-WROOM-1 | → **ESP32-P4-Module 1個に統合** |
| AV-5 コンポジットジャック（NTSC） | → **HDMI Type-A に置換** |
| CH340C × 2 | → **削除**（P4 内蔵 USB Serial/JTAG） |
| PCM5102A + PJ-327C-4A | → **そのまま継承** |
| TF-PUSH microSD | → そのまま継承（SDMMC 4bit 化） |
| USB-231-ARY (Type-A) + TPS2065 | → 継承。HUB 追加で 2ポート化 |
| ZX-HY2.0-4PWZ GROVE × 2 | → そのまま継承 |
| RX8900CE RTC | → そのまま継承 |
| TSOP38236 IR | → 継続要否は要検討 |
| AP7361C-33E (LDO 1A) | → **DC-DC に置換**（電流不足のため） |

---

## 6. 未確定事項 / 次にやること

1. ~~ESP32-P4-Module の詳細ピン配置~~ → **解決済み**（§3.8）。ただし以下は現物の回路図 PDF で目視確認すること:
   - モジュール回路図上での **P4 側 SDIO 結線**（状況証拠は極めて強いが現物未照合）
   - **GPIO54 と C6 `CHIP_PU` の共用**が直結か、間にバッファ / 抵抗があるか
   - **DSI / CSI の CLK 極性順**（pin36/37, pin43/44）
2. ~~GPIO 予算の精査~~ → **解決済み**。露出 49本に対し割当 35本・予備 6本で成立。**I/O エキスパンダは不要**。
3. **LT8912B のデータシート入手**（Lontium は基本 NDA）。当面は Olimex ESP32-P4-PC / MIPI-HDMI の OSHW 回路図と `esp_lcd_lt8912b` ドライバが実質のリファレンス。
4. **LT8912B の入手性** — JLCPCB(C2892102) は現在 **在庫 0**、単価 $2.84〜3.11、Extended part かつ QFN-64 0.4mm ピッチ EP 付きのため PCBA 時に組立フィクスチャ費用が発生する。LCSC 直買いも並行調査。
   **代替候補の比較**（調査済み）:

   | IC | 仕様 | LCSC/JLCPCB | 判断 |
   |---|---|---|---|
   | **LT8912B** | HDMI 1.4 / 1080p60 / HDCP なし / 1.8V 単一 / QFN-64 | C2892102（在庫変動） | **採用**。`esp_lcd_lt8912b` 公式ドライバ + BSP サポートあり |
   | LT9611UXC | HDMI 2.0b / 4K@60 / HDCP 2.2 / 1.2V core + 3.3V IO / QFN-64 / **内蔵MCU+SPI Flashで自動起動** | C2833766（$5.5〜8.2） | 保留。初期化コードが不要な利点はあるが **esp_lcd 公式ドライバなし**、1.2V レール追加が必要 |
   | LT9611（非UXC） | HDMI 1.4 / 1080p60 | 単体ICの流通が不安定 | 見送り |
   | ITE IT6161 / IT61620 | DSI→HDMI 1.4 | LCSC/JLCPCB で基本入手不可 | 見送り |
   | Toshiba TC358870 | **HDMI→DSI（逆方向）** | C3008712 | **用途違い。混同注意** |

   → ブリッジ IC を上位品に替えても **ボトルネックは P4 側の 2レーン×1500Mbps** なので 1080p60 は出せない。HDCP が不要なら LT8912B を維持するのが合理的。
5. **リスクヘッジ案** — 初版は「LT8912B オンボード」＋「Olimex 互換 15pin DSI FPC コネクタ」を **両方載せて 0Ω / DNP で切り替え可能**にしておくと、ブリッジ側で失敗しても基板が死なない。
6. 電源投入シーケンス、EMI（HDMI はコモンモードチョーク要否）の検討。
7. **LT8912B コアの消費電流の確定** — 3.3V→1.8V LDO の熱設計が成立するかがこれで決まる（→ §3.7 の警告）。
8. **LT8912B の水晶周波数の確定** — データシートに XTALI/XTALO の周波数記載がない（`CMOS 1.8V compatible clock signal` を入れてもよい、とだけ書かれている）。25MHz と仮定して `X322525MOB4SI`(C9006, Basic part) を候補に置いているが、要 NDA 資料。

### 確定した主要部品（2026-08-04 時点、JLCPCB/LCSC で実在確認済み）

| 用途 | 採用部品 | LCSC# | Basic/Ext | 在庫 | 単価 |
|---|---|---|---|---|---|
| HDMI ブリッジ | LT8912B | C2892102 | Ext | **0 ⚠** | $3.112 |
| HDMI コネクタ | HC-HDMI0019T-1 | C7501809 | Ext | 17,587 | $0.088 |
| TMDS ESD (×2) | TPD4E02B04DQAR | C106794 | Ext | 9,094 | $0.100 |
| USB HUB | SL2.1A | C192893 | Ext | 12,353 | $0.107 |
| 3.3V DC-DC | SY8089A1AAC | C479074 | Ext | 337,528 | $0.089 |
| インダクタ | SWPA4030S2R2MT 2.2µH | C36409 | Ext | 8,089 | $0.043 |
| 1.8V LDO | AP2112K-1.8TRG1 | C176944 | Ext | 12,170 | $0.070 |
| 水晶 25MHz | X322525MOB4SI | C9006 | **Basic** | 230,894 | $0.029 |
| 2×20 ヘッダ | 2.54mm 2x20P | C50980 | Ext | 2,170 | $0.214 |

**部品費 概算**: 約 **$14.2 / 台**（Retro 流用部品の単価は未計上）。
**JLCPCB PCBA 初期費用（Economic）**: Extended 約14種 × $3 + セットアップ $8 + ステンシル $1.5 + THT 手はんだ $3.94 ≒ **$55.4**。
→ ピンヘッダを SMD 化または後付けにすれば THT 手はんだ費は不要。

**⚠ 調達リスク**: LT8912B は JLCPCB 在庫ゼロ。SL2.1A も 12k 程度、HDMI コネクタの最安品も 2〜3万個台。発注前に **Parts Pre-order で押さえる**こと。SL2.1A は 0〜70℃品なので、温度範囲が必要なら CH334F（C5187527, -40〜85℃）に変更。

---

## 7. 参考資料

- ESP32-P4 データシート / 製品ページ — Espressif
- MIPI DSI LCD 詳細ガイド（帯域計算式） — ESP-IoT-Solution
- SDMMC Host Driver (ESP32-P4) — ESP-IDF Programming Guide
- `esp_lcd_lt8912b` — espressif/esp-bsp
- ESP32-P4-Module / ESP32-P4-Module-DEV-KIT — Waveshare Wiki
- ESP32-P4-PC / MIPI-HDMI（OSHW、KiCad ソース公開） — Olimex
- LT8912B Product Brief — Lontium Semiconductor
