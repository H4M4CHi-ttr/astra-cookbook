# Astra Cookbook

[![License MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Examples 30](https://img.shields.io/badge/examples-30-2ea44f)](recipes/)
[![Git LFS](https://img.shields.io/badge/storage-Git%20LFS-6e40c9)](.gitattributes)
[![Documentation PDF](https://img.shields.io/badge/docs-PDF-b31b1b)](ichigo-ichie.pdf)

Astra が提唱する実践パターンを、再現可能な最小構成で学ぶための非公式サンプル集です。各章は独立して試せます。

[Quick start](#quick-start) · [Examples](#examples) · [Installation](#installation) · [Troubleshooting](#troubleshooting) · [License](#license)

## Quick start

最初のサンプルでは、入力を固定し、パラメータを一つだけ変えて出力の差を確認します。

```yaml
experiment: 01-ichigo
batch_size: 4
input:
  cooked_rice_g: 160
  strawberry_g: 45
variants:
  control: no_coffee
  treatment: pinch_of_ground_coffee
```

まず、温かいごはんを 160 g 用意します。

[苺とおかかの焦がしバターサンド](recipes/01-ichigo.md)を作り、最初の1個だけ、いちごの片側にごく少量のコーヒーを振ります。何も振っていない側から食べて、ふた口目に焦がしバターの香りがどう変わるか比べてください。

![おこげで苺とおかかバターを挟んだサンドの完成イメージ](https://media.githubusercontent.com/media/H4M4CHi-ttr/astra-cookbook/main/photos/01-ichigo.png)

> [!NOTE]
> 同じ入力で再実行するには、もう1個必要です。

## Examples

**苺一会（いちごいちえ）** · [全30品のレシピブックをダウンロード（PDF）](ichigo-ichie.pdf)

| # | 実践パターン | レシピ | 所要時間 | カード |
| --- | --- | --- | --- | --- |
| 01 | A/Bテスト | [苺とおかかの焦がしバターサンド](recipes/01-ichigo.md) | 約25分 | [PNG](png/01-ichigo.png) |
| 02 | 冷却と後処理 | [白桃と焼きなすのほうじ茶びたし](recipes/02-momo.md) | 約15分＋冷蔵20分 | [PNG](png/02-momo.png) |
| 03 | 最小有効量 | [海苔とバニラのコーンポタージュ](recipes/03-corn.md) | 約20分 | [PNG](png/03-corn.png) |
| 04 | 水分の隔離 | [パインと塩昆布のチーズ春巻き](recipes/04-pine.md) | 約20分 | [PNG](png/04-pine.png) |
| 05 | 酸による色の変化 | [焼きさばのブルーベリーみぞれ](recipes/05-saba.md) | 約20分 | [PNG](png/05-saba.png) |
| 06 | 余熱の利用 | [鶏ももの山椒チョコみそ焼き](recipes/06-chicken.md) | 約25分 | [PNG](png/06-chicken.png) |
| 07 | 抽出時間の分離 | [干ししいたけの紅茶クリームうどん](recipes/07-udon.md) | 約20分＋一晩 | [PNG](png/07-udon.png) |
| 08 | 最後の10秒 | [梨と桜えびのクミン炒飯](recipes/08-pear.md) | 約15分 | [PNG](png/08-pear.png) |
| 09 | 結晶のサイズ制御 | [春菊とホワイトチョコのアイス](recipes/09-shungiku.md) | 約25分＋冷凍4時間 | [PNG](png/09-shungiku.png) |
| 10 | レイヤー構成 | [ごぼう茶と黒糖のティラミス](recipes/10-gobo.md) | 約20分＋冷蔵1時間 | [PNG](png/10-gobo.png) |
| 11 | 書き込み順序 | [焼きいもとしば漬けのカナッペ](recipes/11-shibazuke.md) | 約20分 | [PNG](png/11-shibazuke.png) |
| 12 | 遅延評価 | [キウイと厚揚げの青のりあえ](recipes/12-kiwi.md) | 約15分 | [PNG](png/12-kiwi.png) |
| 13 | 差分適用 | [れんこんの黒糖コーヒーきんぴら](recipes/13-renkon.md) | 約15分 | [PNG](png/13-renkon.png) |
| 14 | 同一データの再利用 | [枝豆とメロンの冷製スープ](recipes/14-melon.md) | 約15分＋冷蔵30分 | [PNG](png/14-melon.png) |
| 15 | 段階的な統合 | [鮭といちじくの黒酢バター焼き](recipes/15-fig.md) | 約20分 | [PNG](png/15-fig.png) |
| 16 | 依存関係の分離 | [焼きバナナと豚のしょうが焼き](recipes/16-banana.md) | 約20分 | [PNG](png/16-banana.png) |
| 17 | 破壊的変更の回避 | [焼きみかんとしらすの混ぜご飯](recipes/17-mikan.md) | 約15分 | [PNG](png/17-mikan.png) |
| 18 | 希釈率の固定 | [すいかと梅の冷やしそうめん](recipes/18-suika.md) | 約20分 | [PNG](png/18-suika.png) |
| 19 | 境界面の処理 | [ミニトマトと豆腐白玉の黒みつがけ](recipes/19-shiratama.md) | 約25分＋冷蔵30分 | [PNG](png/19-shiratama.png) |
| 20 | 乳化の安定化 | [みそピーナツとライムの生チョコ](recipes/20-ganache.md) | 約20分＋冷蔵3時間 | [PNG](png/20-ganache.png) |
| 21 | リーク対策 | [干し柿とブルーチーズの焼き餃子](recipes/21-hoshigaki.md) | 約25分 | [PNG](png/21-hoshigaki.png) |
| 22 | インターフェース設計 | [たことぶどうのわさびマリネ](recipes/22-grape.md) | 約15分 | [PNG](png/22-grape.png) |
| 23 | 後処理の分離 | [カリフラワーのきなこ唐揚げ](recipes/23-kinako.md) | 約20分 | [PNG](png/23-kinako.png) |
| 24 | 部分更新 | [あさりとりんごの白みそチャウダー](recipes/24-asari.md) | 約25分 | [PNG](png/24-asari.png) |
| 25 | 多層防御 | [たらの柿ピー焼きと抹茶塩](recipes/25-kakipi.md) | 約25分 | [PNG](png/25-kakipi.png) |
| 26 | 負荷分散 | [牛肉とたくあんの花椒炒め](recipes/26-takuan.md) | 約15分 | [PNG](png/26-takuan.png) |
| 27 | 非同期処理 | [まいたけのココナッツご飯](recipes/27-maitake.md) | 約35分＋浸水30分 | [PNG](png/27-maitake.png) |
| 28 | 粒度の調整 | [ごぼうとカシューナッツの担々そば](recipes/28-cashew.md) | 約25分 | [PNG](png/28-cashew.png) |
| 29 | バッチ処理 | [青のりとレモンの塩サブレ](recipes/29-aonori.md) | 約35分＋冷蔵1時間 | [PNG](png/29-aonori.png) |
| 30 | 回帰テスト | [苺とおこげの麦茶アフォガート](recipes/30-affogato.md) | 約20分 | [PNG](png/30-affogato.png) |

全品2人分。Astra が考案した未試作のレシピです。写真は生成した完成イメージで、調理時間は目安です。

## Installation

GitHub 上で読む場合、セットアップは不要です。手元で写真とPDFも開く場合は、SHA-256 対応の Git と [Git LFS](https://git-lfs.com/) を用意してください。

```sh
git clone https://github.com/H4M4CHi-ttr/astra-cookbook.git
cd astra-cookbook
git lfs install --local
git lfs pull
```

## Repository layout

```text
recipes/           材料・手順・調理のポイント（Markdown）
photos/            完成イメージ（PNG）
png/               印刷用レシピカード（PNG）
ichigo-ichie.pdf   表紙と写真付き目次を含む全34ページ
social-preview.png GitHub 用の書影（1280 × 640 px）
```

## Troubleshooting

| 症状 | 対処 |
| --- | --- |
| PNG を開くと数行のテキストが表示される | リポジトリ直下で `git lfs pull` を実行します。 |
| 紅茶の香りより渋みが強い | ティーバッグを1分で引き上げ、絞らずに取り出します。 |
| 4個作ったのに3個しか残っていない | Quick start の仕様です。 |
| 最後まで進んだら、また苺とごはんが出てきた | [回帰テスト](recipes/30-affogato.md)です。今回は挟まず、アイスをすくってください。 |

## License

[MIT License](LICENSE) © 2026 H4M4CHi-ttr
