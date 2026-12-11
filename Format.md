[[Home]] > [[HEVC 形式|Format]]

# HEVC 形式

HEVC (H.265) の動画データが、どんな部品でどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_HEVC で読みたい人は「レベル 3」から読んでください。
IO_HEVC での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 動画を扱ったことがある人 | HEVC とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | 開始コード、NAL ヘッダ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | NAL ユニットの種類、VPS・SPS・profile_tier_level のフィールド、指数ゴロム符号 |
| 4. 実務 | 実際のファイルを扱う人 | 読む手順、MP4 との違い、版と拡張、落とし穴、道具 |

例に使う `sample.265` は、ffmpeg (libx265) で 64x64 の画像 2 枚を Main プロファイルで符号化した 1130 バイトのファイルです。

```
% ffmpeg -f lavfi -i testsrc=size=64x64:rate=1 -frames:v 2 -c:v libx265 \
    -x265-params keyint=2:info=0 -pix_fmt yuv420p sample.265
```

# レベル 1: 入門

## HEVC とは

HEVC (High Efficiency Video Coding) は、動画を圧縮する方式 (コーデック) です。H.264 (AVC) の後継で、同じ画質を H.264 の半分ほどのデータ量で表すことを目標に作られました。
ITU-T の VCEG と ISO/IEC の MPEG が共同で作り (JCT-VC)、2013 年 4 月に ITU-T H.265 として承認されました。ISO/IEC 側の番号は 23008-2 (MPEG-H Part 2) です。

HEVC そのものは「圧縮した映像のデータ」の形だけを決めています。音声と組み合わせたり、再生時刻を持たせたりするのは、MP4 や Matroska などの入れ物 (コンテナ) の仕事です。

| 使われている所 | 入れ物 |
|---|---|
| iPhone などで撮った動画 (`.mov` `.mp4`) | MP4 / QuickTime |
| iPhone の写真 (`.heic`) | HEIF ([IO_HEIF](https://github.com/yoya/IO_HEIF)) |
| Ultra HD Blu-ray | MPEG-2 TS |
| 配信 (HLS、DASH) | MP4 (fMP4)、MPEG-2 TS |
| 生のストリーム (`.265` `.hevc`) | 入れ物なし (この形を IO_HEVC が読む) |

## 全体の形

HEVC のデータは、**NAL ユニット** という単位の並びです。NAL ユニットには、画像そのものを運ぶもの (スライス) と、復号に必要な設定を運ぶもの (パラメータセット) があります。
入れ物に入れずにファイルにするときは、NAL ユニットの前に **開始コード** (`00 00 01` か `00 00 00 01`) を置いて区切ります。この形を、仕様書の付録の名前から **Annex B 形式** (バイトストリーム) と呼びます。

![HEVC バイトストリームの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-overview.svg)

1. **VPS** (Video Parameter Set): 動画全体の設定。レイヤやサブレイヤの数など。
2. **SPS** (Sequence Parameter Set): 画像の大きさ、色差フォーマット、ビット深度など、一連の画像に共通の設定。
3. **PPS** (Picture Parameter Set): 画像ごとに変えられる設定。
4. **スライス**: 画像そのもの。1 枚の画像は 1 つ以上のスライスでできています。

1 枚の画像に必要な NAL ユニットのまとまりを **アクセスユニット** と呼びます。

# レベル 2: 基礎

## 開始コードで区切る

Annex B 形式では、開始コード `00 00 01` を探せば NAL ユニットの区切りが分かります。
開始コードの前には `00` が 1 つ付いて `00 00 00 01` になることがあります。仕様では、VPS・SPS・PPS と、アクセスユニットの最初の NAL ユニットの前には、この `00` (zero_byte) を付けることになっています。

NAL ユニットの中に `00 00 01` と同じ並びが出てこないように、符号化する側は `00 00` の後に `00`〜`03` が来るところへ `03` を挟みます。これを **エミュレーション防止バイト** と呼びます。読む側は `00 00 03` の `03` を捨ててから中身を解釈します。

## NAL ヘッダ

NAL ユニットの先頭 2 バイトは NAL ヘッダです。

![NAL ヘッダのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-nal-header.svg)

| ビット | 名前 | 内容 |
|---|---|---|
| 1 | `forbidden_zero_bit` | 常に 0 |
| 6 | `nal_unit_type` | NAL ユニットの種類 (レベル 3 の表) |
| 6 | `nuh_layer_id` | レイヤの番号。普通の動画では 0 |
| 3 | `nuh_temporal_id_plus1` | 時間方向の階層 (TemporalId) に 1 を足した値。0 は使わない |

H.264 の NAL ヘッダは 1 バイトでしたが、HEVC では 2 バイトになりました。`nal_unit_type` は `(1 バイト目 >> 1) & 0x3f` で取り出せます。

## 数はビット単位、上位ビットから

HEVC の中身は、バイトの区切りに関係なくビット単位で詰められています。1 つの値は上位ビットから順に並びます (ビッグエンディアン)。
固定長の値 (`u(n)`) のほかに、長さが値によって変わる指数ゴロム符号 (`ue(v)` `se(v)`) が多く使われます (レベル 3)。

## 実際のバイト列

`sample.265` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 0000 0001 4001 0c01 ffff 0160 0000 0300  ....@......`....
00000010: 9000 0003 0000 0300 1e95 9809 0000 0001  ................
00000020: 4201 0101 6000 0003 0090 0000 0300 0003  B...`...........
00000030: 001e a020 8105 9656 6924 caf0 1680 8000  ... ...Vi$......
00000040: 0003 0080 0000 0300 8400 0000 0144 01c1  .............D..
00000050: 72b4 2240 0000 0128 01af 1380 8bc5 f717  r."@...(........
```

- 0 バイト目の `00 00 00 01` が開始コード、4 バイト目の `40 01` が VPS (`nal_unit_type` 32) の NAL ヘッダです。
- 0x1c バイト目に次の開始コード、0x20 バイト目の `42 01` が SPS (33) です。
- 0x4d バイト目の `44 01` が PPS (34)、0x54 バイト目の 3 バイトの開始コードの後の `28 01` が IDR スライス (20) です。
- `00 00 03 00` のように、`00 00` の後に `03` が挟まっているのがエミュレーション防止バイトです。

## IO_HEVC で見る

`sample/hevcdump.php` は NAL ユニットごとにヘッダと中身を表示します ([[利用方|Usage]] の「サンプル」)。

```
% php sample/hevcdump.php -f sample.265
header:
    forbidden_zero_bit:0 nal_unit_type:32(VPS_NUT)
    nuh_layer_id:0 nuh_temporal_id_plus1:1
unit:
    vps_video_parameter_set_id:0 vps_base_layer_internal_flag:1
    vps_base_layer_available_flag:1 vps_max_layers_minus1:0
    vps_max_sub_layers_minus1:0 vps_temporal_id_nesting_flag:1
    profile_tier_level: profilePresentFlag:1 maxNumSubLayersMinus1:0
(中略)
    ps_seq_parameter_set_id:0 chroma_format_idc:1
    pic_width_in_luma_samples:64 pic_height_in_luma_samples:64
    conformance_window_flag:0
    bit_depth_luma_minus8:0 bit_depth_chroma_minus8:0
    log2_max_pic_order_cnt_lsb_minus4:4
    sps_sub_layer_ordering_info_present_flag:1
header:
    forbidden_zero_bit:0 nal_unit_type:34(PPS_NUT)
    nuh_layer_id:0 nuh_temporal_id_plus1:1
unit:
header:
    forbidden_zero_bit:0 nal_unit_type:20(IDR_N_LP)
    nuh_layer_id:0 nuh_temporal_id_plus1:1
unit:
header:
    forbidden_zero_bit:0 nal_unit_type:1((unknown))
    nuh_layer_id:0 nuh_temporal_id_plus1:1
unit:
```

`nalList` の各要素の `_offset` と `_length` は、開始コードを除いた NAL ユニットの位置と長さです。[[利用方|Usage]] の「NAL ユニットの一覧」のコードで出すと、こうなります。

```
32(VPS_NUT) offset:4 length:24
33(SPS_NUT) offset:32 length:41
34(PPS_NUT) offset:77 length:7
20(IDR_N_LP) offset:87 length:849
1((unknown)) offset:940 length:190
```

# レベル 3: 詳細

## NAL ユニットの種類

`nal_unit_type` の値です (H.265 の Table 7-1)。0〜31 が画像のデータを運ぶ VCL NAL ユニット、32 以降がそれ以外 (non-VCL) です。

| 値 | 名前 | 内容 |
|---|---|---|
| 0, 1 | `TRAIL_N`, `TRAIL_R` | 普通のスライス |
| 2〜5 | `TSA_N` `TSA_R` `STSA_N` `STSA_R` | 時間方向の階層を切り替えられる位置のスライス |
| 6, 7 | `RADL_N`, `RADL_R` | ランダムアクセス点の前に表示され、正しく復号できるスライス |
| 8, 9 | `RASL_N`, `RASL_R` | ランダムアクセス点の前に表示され、そこから再生すると捨てるスライス |
| 16〜18 | `BLA_W_LP` `BLA_W_RADL` `BLA_N_LP` | 繋ぎ合わせた位置のランダムアクセス点 |
| 19, 20 | `IDR_W_RADL`, `IDR_N_LP` | IDR (それより前の画像を参照しない) |
| 21 | `CRA_NUT` | CRA (前の画像を参照するスライスが後に続いてよいランダムアクセス点) |
| 22〜31 | | 予約 (22, 23 はランダムアクセス点用) |
| 32 | `VPS_NUT` | VPS |
| 33 | `SPS_NUT` | SPS |
| 34 | `PPS_NUT` | PPS |
| 35 | `AUD_NUT` | アクセスユニットの区切り |
| 36, 37 | `EOS_NUT`, `EOB_NUT` | シーケンスの終わり、ストリームの終わり |
| 38 | `FD_NUT` | 詰め物 |
| 39, 40 | `PREFIX_SEI_NUT`, `SUFFIX_SEI_NUT` | SEI (補助情報。エンコーダの名前や HDR の情報など) |
| 41〜47 | | 予約 |
| 48〜63 | | 規定なし (アプリケーションが自由に使う) |

名前の `_N` は他の画像から参照されない画像、`_R` は参照される画像です。16〜23 の画像を IRAP (ランダムアクセス点) と呼び、再生はここから始められます。
IO_HEVC の `getUnitTypeString()` が名前を返すのは 19, 20, 32, 33, 34, 39, 40 だけで、それ以外は `(unknown)` です ([[機能|API]])。

## RBSP と記法

NAL ヘッダの後の中身から、エミュレーション防止バイトを取り除いたものを RBSP と呼びます。仕様書のシンタックス表は RBSP をビット単位で読む手順で、次の記法を使います。

| 記法 | 意味 | IO_HEVC_Bit のメソッド |
|---|---|---|
| `u(n)` | n ビットの符号無し整数 | `getUIBits(n)` |
| `f(n)` | n ビットの決まった値 | `getUIBits(n)` |
| `ue(v)` | 符号無しの指数ゴロム符号 | `getUIBitsEG()` |
| `se(v)` | 符号付きの指数ゴロム符号 | `getSIBitsEG()` |

RBSP の最後には `rbsp_stop_one_bit` (1) があり、その後バイトの区切りまで 0 で埋めます。

## 指数ゴロム符号

`ue(v)` は、先頭の 0 の数 n を数え、1 を読み、続く n ビットを x として `2^n - 1 + x` を値にします。小さい値ほど短くなります。

| ビット列 | 値 (`ue`) | 値 (`se`) |
|---|---|---|
| `1` | 0 | 0 |
| `010` | 1 | 1 |
| `011` | 2 | −1 |
| `00100` | 3 | 2 |
| `00101` | 4 | −2 |
| `0000001000001` | 64 | −32 |

`se(v)` は `ue(v)` の値 k を、奇数なら `(k + 1) / 2`、偶数なら `−k / 2` に置き換えます。

## VPS の先頭

| 大きさ (ビット) | 記法 | 内容 | IO_HEVC のプロパティ |
|---|---|---|---|
| 4 | u(4) | VPS の番号 (0〜15) | `vps_video_parameter_set_id` |
| 1 | u(1) | ベースレイヤがこのストリームにあるか | `vps_base_layer_internal_flag` |
| 1 | u(1) | ベースレイヤが使えるか | `vps_base_layer_available_flag` |
| 6 | u(6) | レイヤの数 − 1 | `vps_max_layers_minus1` |
| 3 | u(3) | サブレイヤの数 − 1 | `vps_max_sub_layers_minus1` |
| 1 | u(1) | 時間方向の入れ子の制約 | `vps_temporal_id_nesting_flag` |
| 16 | u(16) | 予約。`0xffff` | (検査だけして持たない) |
| 96 + α | | profile_tier_level (下) | `profile_tier_level` |
| 1 | u(1) | サブレイヤごとの並べ替え情報があるか | `vps_sub_layer_ordering_info_present_flag` |

この後にも値が続きますが、IO_HEVC はここで読むのをやめます。最初の 4 バイトは `sample.265` では `0c 01 ff ff` です。

## SPS の先頭

![SPS の先頭のバイト配置とビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-sps.svg)

| 記法 | 内容 | IO_HEVC のプロパティ |
|---|---|---|
| u(4) | 参照する VPS の番号 | `sps_video_parameter_set_id` |
| u(3) | サブレイヤの数 − 1 | `sps_max_sub_layers_minus1` |
| u(1) | 時間方向の入れ子の制約 | `sps_temporal_id_nesting_flag` |
| | profile_tier_level (下) | `profile_tier_level` |
| ue(v) | SPS の番号 (0〜15) | `ps_seq_parameter_set_id` (仕様書の `sps_seq_parameter_set_id`) |
| ue(v) | 色差フォーマット (下の表) | `chroma_format_idc` |
| u(1) | 色ごとに別々に符号化するか (`chroma_format_idc` が 3 のときだけある) | `separate_colour_plane_flag` |
| ue(v) | 幅 (輝度の画素数) | `pic_width_in_luma_samples` |
| ue(v) | 高さ | `pic_height_in_luma_samples` |
| u(1) | 切り取り範囲 (conformance window) があるか | `conformance_window_flag` |
| ue(v) ×4 | 左・右・上・下の切り取り量 (フラグが 1 のときだけある) | `conf_win_left_offset` など |
| ue(v) | 輝度のビット深度 − 8 | `bit_depth_luma_minus8` |
| ue(v) | 色差のビット深度 − 8 | `bit_depth_chroma_minus8` |
| ue(v) | POC (表示順の番号) の下位ビットの長さ − 4 | `log2_max_pic_order_cnt_lsb_minus4` |
| u(1) | サブレイヤごとの並べ替え情報があるか | `sps_sub_layer_ordering_info_present_flag` |

この後に、符号化ブロックの大きさや使う道具のフラグなど多くの値が続きますが、IO_HEVC はここまでしか読みません。

| `chroma_format_idc` | 色差フォーマット | 切り取り量の単位 (横, 縦) |
|---|---|---|
| 0 | 4:0:0 (白黒) | 1, 1 |
| 1 | 4:2:0 | 2, 2 |
| 2 | 4:2:2 | 2, 1 |
| 3 | 4:4:4 | 1, 1 |

## profile_tier_level

プロファイル (使える道具の組み合わせ)、ティア、レベル (処理量の上限) を表します。VPS と SPS の両方にあり、サブレイヤが無ければ 12 バイト (96 ビット) です。

| 大きさ (ビット) | 内容 | IO_HEVC のプロパティ |
|---|---|---|
| 2 | プロファイル空間 (0 のみ使う) | `general_profile_space` |
| 1 | ティア (0: Main、1: High) | `general_tier_flag` |
| 5 | プロファイル (下の表) | `general_profile_idc` |
| 32 | 互換のあるプロファイル (j ビット目が 1 なら profile_idc j に適合) | `general_profile_compatibility_flag` (32 個の配列) |
| 1 | プログレッシブ | `general_progressive_source_flag` |
| 1 | インターレース | `general_interlaced_source_flag` |
| 1 | フレームを詰め込んでいない | `general_non_packed_constraint_flag` |
| 1 | フィールドを含まない | `general_frame_only_constraint_flag` |
| 43 | プロファイルごとの制約フラグ、または予約 | `general_max_12bit_constraint_flag` など |
| 1 | `general_inbld_flag`、または予約 | `general_inbld_flag` |
| 8 | レベルの 30 倍 | `general_level_idc` |

この後、サブレイヤの数 − 1 が 1 以上のときは、サブレイヤごとの present_flag と、それぞれの値が続きます (`sub_layers`)。

43 ビットの中身は、`general_profile_idc` (または互換のフラグ) で変わります。

- 4〜11 (範囲拡張など): `max_12bit` `max_10bit` `max_8bit` `max_422chroma` `max_420chroma` `max_monochrome` `intra` `one_picture_only` `lower_bit_rate` の 9 個のフラグ (5, 9, 10, 11 では続けて `max_14bit`)、残りは予約。
- 2 (Main 10): 7 ビットの予約、`one_picture_only_constraint_flag`、35 ビットの予約。
- それ以外: 43 ビットの予約。

`sample.265` は Main (1) ですが、Main 10 (2) の互換フラグも立っているので、2 の形で読みます。

| `general_profile_idc` | プロファイル |
|---|---|
| 1 | Main (8 ビット、4:2:0) |
| 2 | Main 10 (10 ビットまで、4:2:0) |
| 3 | Main Still Picture (静止画 1 枚) |
| 4 | 範囲拡張 (Main 4:2:2 10、Main 4:4:4 など) |
| 5〜11 | 高スループット、マルチビュー、スケーラブル、3D、スクリーンコンテンツなどの拡張 |

レベルは 1, 2, 2.1, 3, 3.1, 4, 4.1, 5, 5.1, 5.2, 6, 6.1, 6.2 で、`general_level_idc` はその 30 倍 (3.1 なら 93) です。`sample.265` は 30 (レベル 1) です。

# レベル 4: 実務

## 仕様どおりの読み方

1. 開始コードを探して NAL ユニットに分ける。
2. NAL ユニットごとにエミュレーション防止バイトを取り除いて RBSP にする。
3. VPS・SPS・PPS を番号ごとに覚えておく。後から同じ番号のものが来たら置き換える。
4. スライスのヘッダにある PPS の番号から PPS を、PPS から SPS を、SPS から VPS をたどる。

パラメータセットは、それを使うスライスより前にあれば、ストリームの途中で何度出てきてもかまいません。配信用のストリームは、途中から再生できるように IRAP ごとに入れ直していることが多くあります。

IO_HEVC は 1 と、2 の一部 (読みながら防止バイトを飛ばす)、VPS と SPS の先頭だけを行います。PPS やスライスは解釈しません ([[設計|Design]] の「既知の制限」)。

## MP4 や Matroska の中の HEVC

MP4 (ISO/IEC 14496-15) や Matroska の中では、開始コードを使いません。

- NAL ユニットの前に、その長さ (1, 2, 4 バイトのどれか。多くは 4 バイト) を置きます。
- VPS・SPS・PPS は、サンプルエントリの `hvcC` ボックス (Matroska では CodecPrivate) にまとめて入れます。`hvc1` ではパラメータセットを `hvcC` だけに置き、`hev1` ではストリームの中にも置けます。

`sample.265` を `ffmpeg -c copy` で MP4 にすると、`mdat` の中は `00 00 00 18 40 01 0c 01 …` のように 4 バイトの長さ (0x18 = 24) の後に VPS が続きます。
IO_HEVC は開始コードしか探さないので、この形はそのままでは読めません。`ffmpeg -i in.mp4 -c:v copy -bsf:v hevc_mp4toannexb out.265` で Annex B 形式にしてから読みます。
HEIF の中の `hvcC` や画像データの扱いは [IO_HEIF](https://github.com/yoya/IO_HEIF) の Wiki を、ボックス構造は [IO_ISOBMFF の ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) を見てください。

## 版と拡張

H.265 は版を重ねて機能を足してきました。新しい版でも、NAL ユニットと VPS・SPS の先頭の形は変わりません。

| 版 (承認) | 主な追加 |
|---|---|
| 2013 年 4 月 | 最初の版。Main、Main 10、Main Still Picture |
| 2014 年 10 月 | 範囲拡張 (4:2:2、4:4:4、12 ビットなど)、スケーラブル (SHVC)、マルチビュー (MV-HEVC) |
| 2015 年 4 月 | 3D (3D-HEVC) |
| 2016 年 12 月 | スクリーンコンテンツ符号化 (SCC) |

その後も 2026 年 1 月の版まで改訂が続いています。スケーラブルやマルチビューでは `nuh_layer_id` が 0 でない NAL ユニットが現れ、SPS の形も変わります (Annex F)。IO_HEVC はこれに対応していません。

## よくある落とし穴

- **表示する大きさ**: 符号化は最小のブロック (多くは 8 画素) の倍数の大きさで行うので、`pic_width_in_luma_samples` は表示する幅より大きいことがあります。切り取り量は色差の単位 (上の表) で数えます。たとえば 66x66 の 4:2:2 を x265 で符号化すると、幅・高さは 72、`conf_win_right_offset` が 3 (×2 = 6)、`conf_win_bottom_offset` が 6 (×1 = 6) で、表示は 66x66 です。
- **ビット深度**: `bit_depth_luma_minus8` は 8 を引いた値です。10 ビットなら 2 です。
- **4 バイトの開始コード**: `00 00 00 01` の先頭の `00` は前の NAL ユニットの末尾ではありません。`00 00 01` だけを探すと、前の NAL ユニットに `00` が 1 つ余分に付きます。
- **NAL ユニットの末尾の 0**: ストリームの最後などに `00` の詰め物 (trailing_zero_8bits) が付くことがあります。
- **SEI**: x265 は既定で、設定を文字列で書いた大きな SEI (`PREFIX_SEI_NUT`) を最初の IDR の前に入れます。`info=0` を付けると入りません。

## 安全

HEVC のデータを読むプログラムでは、次の点に気を付けます。

- **値の範囲**: `ue(v)` は最大 32 ビットの値になります。VPS・SPS・PPS の番号 (0〜15, 0〜15, 0〜63)、画像の大きさ、サブレイヤの数などは、配列の大きさやメモリの確保に使う前に範囲を確かめます。
- **長さの検査**: NAL ユニットの中身が途中で切れていても、読み進めて次の NAL ユニットや範囲外を読まないようにします。IO_HEVC は NAL ユニットの長さで読む範囲を区切らないので、壊れたデータでは次の NAL ユニットまで読みます。
- **参照の検査**: 存在しない番号のパラメータセットを参照するスライスや、途中で内容が変わったパラメータセットに備えます。
- **長さ前置の形**: MP4 の中の長さの値が、残りのデータより大きいことがあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `ffprobe -show_streams in.265` | プロファイル、大きさ、色の情報 |
| `ffmpeg -i in.265 -c copy -bsf:v trace_headers -f null -` | VPS・SPS・PPS・スライスヘッダの全フィールドをビット位置付きで出す |
| `ffmpeg -i in.mp4 -c:v copy -bsf:v hevc_mp4toannexb out.265` | MP4 の中の HEVC を Annex B 形式で取り出す |
| `xxd in.265` | バイト列をそのまま見る |
| `php sample/hevcdump.php -f in.265` | IO_HEVC で NAL ユニットごとに出す |
| `php sample/hevcnalu.php -f in.265 -t 33` | 指定した種類の NAL ユニットを取り出す |

## 00 00 03 01 は開始コードに見えないようにした符号列

Annex B では `00 00 01` が NAL unit の開始を示す。ペイロードに同じ並びが必要なとき、エンコーダは `00 00 03 01` と書く。読み手はまず開始コードで個々の NAL unit を切り出し、NAL ヘッダを除いた中で emulation prevention の `03` を外して RBSP を得る。

この順番には理由がある。先にストリーム全体から `03` を除くと、元のペイロードの途中に偽の開始コードが出現する。`main.hevc` は 3 バイト・4 バイトの開始コードと、エミュレーション防止バイトを含む IDR スライスを同じファイルで扱う例。

[テストデータ生成コード](https://github.com/yoya/IO_HEVC/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_HEVC/blob/master/tests/run.php)

## 仕様

- [ITU-T H.265 High efficiency video coding](https://www.itu.int/rec/T-REC-H.265) (無料で読める。ISO/IEC 23008-2 と同じ内容)
  - 7.3 シンタックス、Table 7-1 NAL ユニットの種類、9.2 指数ゴロム符号、Annex A プロファイル・ティア・レベル、Annex B バイトストリーム
- ISO/IEC 14496-15 (MP4 に AVC・HEVC を入れる方法。`hvcC` の形)
