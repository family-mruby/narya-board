# Narya Board *Modern* — 文書の入口

Stamp-P4 / P4X と LT8912B で HDMI 出力を持つ小型ボード（`narya_v4`）の設計文書。
**最初にこのファイルを読む。** 文書の置き場所、マスターの所在、書き方のルールはここで決める。

## 現在の状態

| 項目 | 内容 |
|---|---|
| 最新の基板 | **rev0.10**（全回路・全配線の試作設計、54×70.5 mm） |
| 段階 | 発注前。レビューと事前確認が残っている（[verification.md](verification.md) の「発注前チェック」） |
| 実機 | 未製造 |
| 更新日 | 2026-12-26 |

## どこに何を書くか

```
modern/
├── narya_v4/                 KiCad プロジェクト（基板のマスター）
│   └── enclosure/            ケースの設計データと印刷用ファイル（入口は README.md）
└── doc/
    ├── README.md             入口。状態、マスターの所在、ルール
    ├── design.md             今の設計と、その理由・制約
    ├── decisions.md          決定の記録（追記のみ）
    ├── verification.md       発注前チェック、検証計画と結果、未決事項
    ├── images/               最新 rev の画像だけを置く
    └── archive/              役目を終えた文書。更新しない
```

| 書きたいこと | 置き場所 |
|---|---|
| 今の仕様、回路の理由、設計上の制約 | `design.md` を**書き換える** |
| 方針を決めた、変えた、やめた | `decisions.md` に**追記する** |
| 試した、測った、確認した。疑問が出た | `verification.md` |
| 長い調査や比較で、上の 3 つに収まらないもの | `doc/` に新しいファイルを作り、下の「追加の文書」に 1 行足す |

### 追加の文書

（まだない）

### archive の中身

| フォルダー | 内容 | 使わなくなった理由 |
|---|---|---|
| `2026-08-p4-module/` | Waveshare ESP32-P4-Module 版の仕様、部品表、ピン表、ブロック図 | Stamp-P4 / P4X を使う構成に変更 |
| `2026-12-stamp-p4x-study/` | 分割前の設計検討メモ r0.8。案A / 案B の比較、rev0.1 の試し配線、rev0.3 の画像を含む | 内容を `doc/` の各文書へ移した。配置案の図と rev0.1 の配線画像は git のコミット `c46feb2` にある |

リポジトリの外（1 つ上の作業フォルダー）にも関連資料がある。`HW_DESIGN.md`（P4-NANO＋Olimex の 2 枚構成）、`MODERN_DESIGN.md`（2026-08 のチップ直付け案）、`ref/MIPI-HDMI/`（Olimex の設計データ）。

## マスターの所在

同じ情報が 2 か所にあって食い違ったら、**マスターが正しい**。先にマスターを直し、それから文書を直す。

| 情報 | マスター | 文書での扱い |
|---|---|---|
| 接続、部品の値、LCSC 番号 | `narya_v4.kicad_sch` と、その下の 2 ページ（下の「回路図の構成と描き方」） | 選んだ理由だけを `design.md` に書く |
| 外形、配置、配線、穴位置 | `narya_v4.kicad_pcb` | 主な寸法だけを写す |
| 線幅、間隔、等長などの検査ルール | `narya_v4.kicad_pro`、`narya_v4.kicad_dru` | 理由と計算値を書く |
| GPIO の割り当て | `narya_v4.kicad_sch` | ファーム開発用に `design.md` §3 へ写す |
| 部品表 | 回路図から書き出す（`narya_v4-bom.csv` は生成物） | 書かない |
| ケースの形 | `narya_v4/enclosure/source/`（Claude の 3D Builds の設計データ） | STL、3MF、STEP は書き出したもので、直接編集しない |
| 映像タイミングの設定 | Family mruby の `main/drivers/display_local/board/naryav4/lgfx_naryav4.hpp` | 基準値を `design.md` §2.1 へ写す |
| 決定とその理由 | `decisions.md` | — |
| 確認の状態 | `verification.md` | 他の文書には「未確認」とだけ書く |

生成物（部品表、画像）は手で編集しない。

フットプリント（`narya_v4/lib/narya_v4.pretty/`）の出どころは次のとおり。新しい部品は、まず LCSC / EasyEDA の公式データを easyeda2kicad で変換して使う。

| 部品 | 出どころ |
|---|---|
| HDMI、USB-A、microSD、LINE、GROVE、DAC、スイッチ、RTC | Retro のライブラリー（EasyEDA のデータを変換したもの） |
| Stamp | M5Stack 公式の KiCad データ |
| LT8912B | 自作。EasyEDA にデータがないため（2026-12-25） |
| RGB LED、そのほかの標準部品 | KiCad 付属 |

3D モデルは `narya_v4/lib/narya_v4.3dshapes/`（圧縮 STEP の `.stpz`）に置き、フットプリントから `${KIPRJMOD}` で参照する。コネクタ、DAC、ボタンは Retro で使った EasyEDA のデータ、LT8912B と RGB LED はフットプリントに合わせて作った簡易形状。標準部品は KiCad 付属、Stamp は M5Stack のフットプリントに内蔵のモデルを使う。

## 書き方のルール

1. **日本語で、結論から書く。** 理由は後に続ける
2. **`design.md` には今の設計だけを書く。** 「以前は〜だった」は `decisions.md` に書く
3. **1 つの事実は 1 か所に書く。** 他の文書からはリンクする
4. **確度を付ける。** 印のない記述は「確認済」とみなす
   - **確認済**: 公式資料、公開されている基板データ、実測のどれかで確認した
   - **概算**: 計算や見積もりで出した
   - **推定**: 資料から読み取ったが、裏付けがない
   - **未確認**: 確認が必要。`verification.md` にも項目を作る
5. **変わりやすい情報には日付を付ける。** 在庫、価格、入手性など
6. **外部の情報には出典を付ける。** `design.md` の「参考資料」へ URL を足す
7. **日付は `YYYY-MM-DD`、寸法は mm** で書く
8. **ファイル名**は英小文字とハイフン。版数や日付を付けない（履歴は git で見る）。`archive/` のフォルダー名だけは `YYYY-MM-内容`
9. 文書に版数を付けない。**版数を持つのは基板だけ**

### 決定の番号と状態

- `decisions.md` の決定は `D-01` から連番。欠番にせず、番号を使い回さない
- 過去の決定の本文は書き換えない。変えるときは新しい決定を足し、古い決定の状態を「D-xx で置き換え」にする

### 基板の版数

- `rev0.x` は発注前の試作設計。最初に発注する版を `rev1.0` とする
- 番号は、基板裏面のシルク、回路図の表題欄（全 3 ページ）、この README の 3 か所でそろえる
- 発注したら、製造データ（ガーバー、部品表、部品座標）を `narya_v4/production/revX.Y/` に置き、git にタグ `modern-revX.Y` を付ける。CSV は `.gitignore` の対象なので `git add -f` で追加する
- 版ごとに KiCad のフォルダーを複製しない。古い版は git の履歴から取り出す

### 回路図の構成と描き方

`narya_v4.kicad_sch` を開くと 1 ページ目が出る。右側の箱をダブルクリックすると、ほかのページが開く。

| ページ | ファイル | 用紙 | 内容 |
|---|---|---|---|
| 1 | `narya_v4.kicad_sch` | A3 | Stamp、電源、ボタン、GPIO ヘッダー、図面の読み方、取り付け穴 |
| 2 | `hdmi.kicad_sch` | A2 | LT8912B、レベル変換、ESD 保護、HDMI 端子、DDC、HPD |
| 3 | `peripherals.kicad_sch` | A3 | DAC と LINE OUT、USB-A、microSD、GROVE、RTC、RGB LED |

1. **部品どうしは線でつなぐ。** ラベルだけでつながない
2. 別のページへ行く信号だけ、旗の形のグローバルラベルにする。ページ内の信号名はローカルラベルで線の上に書く（例外は GPIO ヘッダー、MODE ボタン、LT_HPD。線が混み合うため、同じページの中でもラベルでつなぐ）
3. パスコンは対象の IC の近くに描き、緑の文字で受け持つ IC とピン番号を書く。**基板で部品を動かして受け持つピンが変わったら、この文字も直す**
4. 部品の役割は青い文字で短く書く
5. ローカルラベルの信号は、基板側の名前が `/ページ名/信号名`（例: `/HDMI/TMDS_D0_P`。1 ページ目だけは `/LX` のように `/信号名`）になる。`.kicad_pro` と `.kicad_dru` の検査ルールは信号名で対象を選ぶので、ラベルの種類やページ名を変えたら、ルールの名前も合わせる

## 作業ごとの手順

### 基板を変更したとき

1. KiCad を直し、ERC と DRC を実行する（エラー 0、未配線 0）
2. 版数を上げたら、シルクと回路図の表題欄を直す
3. 部品表と画像を作り直す（下のコマンド）
4. `design.md` の該当箇所を直す（寸法、GPIO、理由）
5. 方針が変わったなら `decisions.md` に追記する
6. `verification.md` の「設計チェックの結果」に 1 行足す
7. この README の「現在の状態」を直す

### JLCPCB に実装を注文するとき

1. 在庫のない部品（Stamp、LT8912B）を先に調達し、JLCPCB の倉庫への到着を待つ（[design.md](design.md) §10）
2. `verification.md` の「発注前チェック」をすべて済にする。版数を `rev1.0` に上げる
3. KiCad の Fabrication Toolkit（Retro と同じプラグイン）で書き出す。設定は「自動の位置・角度補正」「ゾーンの塗り直し」「DNP を除く」を有効にする
4. できた `production/` の 3 ファイルを使う: ガーバー（`narya_v4.zip`）、部品表（`bom.csv`）、部品座標（`positions.csv`）
5. 注文画面で「PCB Assembly」を選び、表面だけの実装にする。部品の向きをプレビューで 1 つずつ確かめる
6. 向きが違う部品は、回路図のその部品に `FT Rotation Offset`（反時計回りの角度）を足し、書き出し直す

2026-12-25 に rev0.6 で試し、部品表と部品座標の 120 点が回路図とすべて一致した。向きは JLCPCB の画面で未確認。

### 実機で確認したとき

1. `verification.md` の該当項目に、日付、条件、結果を書く
2. `design.md` の「未確認」や「推定」を直す
3. 結果で方針が変わったなら `decisions.md` に追記する

### 文書が役目を終えたとき

`archive/YYYY-MM-内容/` へ移し、上の「archive の中身」に理由を書く。

### 部品表と画像の書き出し

`modern/narya_v4/` で実行する（Git Bash などの bash 用。KiCad 9 の `kicad-cli`）。

```bash
# 部品表
kicad-cli sch export bom \
  --fields 'Value,Reference,Footprint,LCSC Part,${QUANTITY}' \
  --labels 'Comment,Designator,Footprint,JLCPCB Part #,Qty' \
  --group-by 'Value,Footprint,LCSC Part' --ref-range-delimiter '' \
  -o narya_v4-bom.csv narya_v4.kicad_sch

# 基板の外観（表面、裏面）
kicad-cli pcb render --side top    --background opaque -w 1600 --height 1600 -o ../doc/images/board-top.png    narya_v4.kicad_pcb
kicad-cli pcb render --side bottom --background opaque -w 1600 --height 1600 -o ../doc/images/board-bottom.png narya_v4.kicad_pcb

# 配線（L1〜L4 を 1 ページずつ）
kicad-cli pcb export pdf --mode-multipage -l F.Cu,In1.Cu,In2.Cu,B.Cu --cl Edge.Cuts \
  -o ../doc/images/ narya_v4.kicad_pcb   # 出力名は narya_v4.pdf に決まっている
mv ../doc/images/narya_v4.pdf ../doc/images/layers.pdf

# 回路図
kicad-cli sch export pdf -o ../doc/images/schematic.pdf narya_v4.kicad_sch
```
