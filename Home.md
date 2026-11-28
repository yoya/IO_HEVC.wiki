# 紹介

IO_HEVC は、HEVC (H.265) のバイトストリーム (Annex B 形式) を NAL ユニットに分けて解釈する PHP ライブラリです。
VPS と SPS の主な値 (プロファイル・ティア・レベル、画像サイズ、色差フォーマット、ビット深度) を読めます。
[IO_HEIF](https://github.com/yoya/IO_HEIF) が HEVC の Annex B バイトストリームから HEIC の hvcC box を作るときに使っています。
ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

composer でも、PHP の include_path に置いても動きます。PHP 5.4 以降と IO_Bit (2.4 か 4.x) が必要です。

```
% composer require yoya/io_hevc
```

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_HEVC.git
% cp -r IO_Bit/IO IO_HEVC/IO <PHP_INCLUDE_DIR>/.
```

## できること

- 開始コード (`00 00 01` / `00 00 00 01`) でバイトストリームを NAL ユニットに分ける
- NAL ヘッダ (`nal_unit_type`, `nuh_layer_id`, `nuh_temporal_id_plus1`) を読む
- VPS: profile_tier_level まで
- SPS: profile_tier_level、画像サイズ、conformance window、ビット深度、`log2_max_pic_order_cnt_lsb_minus4` まで
- profile_tier_level: general の値とサブレイヤの値
- 種類を指定して NAL ユニットを取り出す (解釈した値、または元のバイト列)
- エミュレーション防止バイトの読み飛ばしと、指数ゴロム符号の読み込み (`IO_HEVC_Bit`)
- 構造のダンプ (`sample/hevcdump.php`)、NAL ユニットの取り出し (`sample/hevcnalu.php`)

PPS・スライス・SEI の中身は解釈しません。書き出し (build) の機能もありません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_HEVC/wiki/Design) | クラスの構成、NAL ユニットの持ち方、NAL への分け方、エミュレーション防止バイト、既知の制限 |
| [利用方](https://github.com/yoya/IO_HEVC/wiki/Usage) | NAL ユニットの一覧・SPS の値・元のバイト列の取り出し・指数ゴロム符号のコード例、サンプル |
| [機能](https://github.com/yoya/IO_HEVC/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [HEVC 形式](https://github.com/yoya/IO_HEVC/wiki/Format) | HEVC の構造の解説 (入門から実務まで、図付き) |

# テスト

```
% php tests/run.php
```

失敗すると終了コード 1 を返します。IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` で動かします。
