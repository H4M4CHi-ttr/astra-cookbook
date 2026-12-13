# Astra Cookbook

[![License MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Examples 10](https://img.shields.io/badge/examples-10-2ea44f)](recipes/)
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

**苺一会（いちごいちえ）** · [全10品のレシピブックをダウンロード（PDF）](ichigo-ichie.pdf)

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
ichigo-ichie.pdf   表紙と写真付き目次を含む全12ページ
```

## Troubleshooting

| 症状 | 対処 |
| --- | --- |
| PNG を開くと数行のテキストが表示される | リポジトリ直下で `git lfs pull` を実行します。 |
| 紅茶の香りより渋みが強い | ティーバッグを1分で引き上げ、絞らずに取り出します。 |
| 4個作ったのに3個しか残っていない | Quick start の仕様です。 |

## License

[MIT License](LICENSE) © 2026 H4M4CHi-ttr
