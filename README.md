# VEILWATCH D4OL0TH

**日本語**

🔗 **https://d4ol0th.github.io/veilwatch-d4ol0th/**

日本・台湾周辺の中国・ロシア軍機／艦艇の動きを、公開情報（OSINT）から地図上に整理して見られる単一HTMLのビューアです。

- 台湾国防部「即時軍事動態」（2020-09-19〜）
- 日本防衛省・統合幕僚監部の報道発表（2020〜）

を座標化して表示します。サーバー不要で、`index.html` をブラウザで開くだけで動きます。

## 使い方

- GitHub Pages で公開している場合は、公開URLを開くだけです。
- ローカルでは `index.html` をダウンロードしてブラウザ（Chrome 推奨）で開いてください。
- 起動画面はクリック・タップ・何かキーでスキップできます。

## ご注意

- 航跡・活動範囲は、公式の示意図・行動概要図を読み取った**概略位置**であり、実際の航跡ではありません。
- 台湾発表の艦艇は隻数のみ（航跡なし）、日本発表の航空機・艦艇は公表された事例のみで、全飛行・全航行ではありません。
- 公式発表の誤読・抽出誤差が含まれる可能性があります。重要な用途では必ず一次情報（下記）を確認してください。

## データの出典・クレジット

アプリ右下の「© CREDITS」ボタンからも確認できます。

| 出典 | 内容 | 条件 |
|---|---|---|
| 台湾国防部「即時軍事動態」（www.mnd.gov.tw） | 発表・示意図を座標化（加工） | OGDL-Taiwan-1.0 |
| Taiwan Strait Watch | 2020-09〜2024年の活動範囲・日次集計（加工） | CC BY 4.0 |
| Taiwan ADIZ Violations Database（Gerald C. Brown / Ben Lewis） | 2023年10月以前の日次数 | — |
| 防衛省・統合幕僚監部ウェブサイト（https://www.mod.go.jp/js/） | 報道発表資料を座標化して加工して作成 | 政府標準利用規約 2.0 |
| Wikimedia Commons | 機種・艦種の写真（44件。撮影者・ライセンスは [PHOTO_CREDITS.md](PHOTO_CREDITS.md) とアプリ内の各写真下に表示） | Public Domain / CC BY |
| armsnet.app | 機種の諸元テキスト（47機種。参照元の多くは U.S. Army TRADOC G-2 ODIN / Worldwide Equipment Guide） | 各ページの表記に従う |
| Natural Earth | 海岸線・国境 | パブリックドメイン |
| Google ニュース RSS | ティッカーの見出し（権利は各報道機関） | — |
| D3.js v7.9.2（Copyright 2010-2026 Mike Bostock） | 描画ライブラリ | ISC License |

本アプリは公開情報から独自に作成したもので、上記の各機関とは関係がなく、承認・推奨を受けたものではありません。

## 免責事項

- 本アプリは現状のまま（as is）提供するもので、内容の正確性・完全性・最新性・特定目的への適合性について、いかなる保証もしません。
- 本アプリの利用、または利用できなかったことによって生じたいかなる損害・不利益（直接・間接を問いません）についても、VEILWATCH D4OL0TH は一切の責任を負いません。**本アプリの利用は、利用者ご自身の判断と責任で行ってください。**
- 本アプリの情報をもとにした判断・行動・発信の結果についても、同様に責任を負いません。
- 本アプリからリンクしている外部サイトの内容や、ニュースティッカーの取得に使う外部サービスについても、責任を負いません。
- 本アプリは予告なく変更・停止・削除することがあります。

## 利用規約・ライセンス

**All rights reserved.** オープンソースではありません。閲覧・リンク・出典を明記したスクリーンショットの利用は自由ですが、ファイルの転載・再配布・改変・商用利用・データの抽出公開は禁止しています。詳しくは [利用規約（TERMS.md）](TERMS.md) と [LICENSE](LICENSE) をご覧ください。

第三者の素材（上表）は、それぞれの元のライセンスに従います。

-------------------------


# VEILWATCH D4OL0TH

**English**

🔗 **https://d4ol0th.github.io/veilwatch-d4ol0th/**

A single-file HTML viewer that maps Chinese and Russian military aircraft and ship activity around Japan and Taiwan, compiled from open-source information (OSINT).

It digitizes and plots:

- Taiwan Ministry of National Defense (MND) daily PLA activity releases (from 2020-09-19)
- Japan Ministry of Defense / Joint Staff press releases (from 2020)

No server is required. Open `index.html` in a browser and it runs.

## Usage

- If published on GitHub Pages, just open the URL above.
- To run locally, download `index.html` and open it in a browser (Chrome recommended).
- The boot screen can be skipped with a click, a tap, or any key.
- The UI language follows your browser setting (Japanese, English, Korean, Traditional Chinese, Simplified Chinese).

## Caveats

- Tracks and activity areas are **approximate positions** read from official diagrams. They are not actual flight paths.
- Taiwan MND publishes ship counts only (no tracks). Japan MOD releases cover only publicly announced cases, not every flight or voyage.
- The data may contain misreadings or extraction errors. For any important use, always check the primary sources listed below.

## Sources and credits

These are also available in the app via the **© CREDITS** button at the bottom right.

| Source | Content | Terms |
|---|---|---|
| Taiwan MND PLA activity releases (www.mnd.gov.tw) | Releases and diagrams, digitized (modified) | OGDL-Taiwan-1.0 |
| Taiwan Strait Watch | Activity areas and daily counts, Sep 2020–2024 (modified) | CC BY 4.0 |
| Taiwan ADIZ Violations Database (Gerald C. Brown / Ben Lewis) | Daily counts before Oct 2023 | — |
| Japan MOD / Joint Staff website (https://www.mod.go.jp/js/) | Press release diagrams, digitized and modified | Government of Japan Standard Terms of Use 2.0 |
| Wikimedia Commons | Photos of aircraft and ship types (44 items; authors and licenses in [PHOTO_CREDITS.md](PHOTO_CREDITS.md) and under each photo in the app) | Public Domain / CC BY |
| armsnet.app | Specification text for 47 types (mostly referencing U.S. Army TRADOC G-2 ODIN / Worldwide Equipment Guide) | As stated on each page |
| Natural Earth | Coastlines and borders | Public Domain |
| Google News RSS | Ticker headlines (rights belong to each publisher) | — |
| D3.js v7.9.2 (Copyright 2010-2026 Mike Bostock) | Rendering library | ISC License |

This app was made independently from open sources. It is not affiliated with, or endorsed by, any of the agencies or organizations above.

## Disclaimer

- The App is provided "as is", without any warranty of accuracy, completeness, timeliness, or fitness for a particular purpose.
- VEILWATCH D4OL0TH accepts no liability for any loss or damage, direct or indirect, arising from the use of, or inability to use, the App. **You use the App at your own risk and on your own judgment.**
- The same applies to any decision, action, or publication based on information from the App.
- VEILWATCH D4OL0TH is not responsible for the content of external sites linked from the App, or for the external services used to fetch the news ticker.
- The App may be changed, suspended, or removed without notice.

## Terms of use and license

**All rights reserved.** This is not open source. Viewing, linking, and screenshots with credit are allowed; republishing, redistributing, modifying, commercial use, and extracting the data are prohibited. See the [Terms of Use (TERMS.en.md)](TERMS.en.md) and [LICENSE](LICENSE).

Third-party materials (table above) remain under their original licenses.
