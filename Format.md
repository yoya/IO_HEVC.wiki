[[Home]] > [[HEVC 形式|Format]]

# HEVC 形式

HEVC (H.265) の動画データが、どんな部品でどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_HEVC で読みたい人は「レベル 3」から読んでください。
IO_HEVC での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 動画を扱ったことがある人 | HEVC とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | 開始コード、NAL ヘッダ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | NAL ユニットの全種類、NAL ヘッダの値の決まり、エミュレーション防止とバイトストリームの要素、VPS・SPS・profile_tier_level、指数ゴロム符号、プロファイルの全番号、SEI の payloadType、値の上限 |
| 4. 実務 | 実際のファイルを扱う人 | 読む手順、MP4 との違い、版と拡張、落とし穴、安全、hvcC の癖、脆弱性、道具、うんちく |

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

1. VPS (Video Parameter Set): 動画全体の設定。レイヤやサブレイヤの数など。
2. SPS (Sequence Parameter Set): 画像の大きさ、色差フォーマット、ビット深度など、一連の画像に共通の設定。
3. PPS (Picture Parameter Set): 画像ごとに変えられる設定。
4. スライス: 画像そのもの。1 枚の画像は 1 つ以上のスライスでできています。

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

`nal_unit_type` は 6 ビットで、0〜63 のすべての値に名前か役割が決まっています (H.265 の Table 7-1)。0〜31 が画像のデータを運ぶ VCL NAL ユニット、32〜63 がそれ以外 (non-VCL) です。

| 値 | 名前 | 種類 | 中身 | IO_HEVC |
|---|---|---|---|---|
| 0, 1 | `TRAIL_N`, `TRAIL_R` | VCL | 普通のスライス (ランダムアクセス点の後ろで、表示も後ろ) | 名前なし、ヘッダだけ |
| 2, 3 | `TSA_N`, `TSA_R` | VCL | 時間方向のサブレイヤを上へ切り替えられる位置 (Temporal Sub-layer Access) | 名前なし、ヘッダだけ |
| 4, 5 | `STSA_N`, `STSA_R` | VCL | 1 段上のサブレイヤへ切り替えられる位置 (Step-wise TSA) | 名前なし、ヘッダだけ |
| 6, 7 | `RADL_N`, `RADL_R` | VCL | ランダムアクセス点より前に表示され、そこから再生しても正しく復号できる (Random Access Decodable Leading) | 名前なし、ヘッダだけ |
| 8, 9 | `RASL_N`, `RASL_R` | VCL | ランダムアクセス点より前に表示され、そこから再生すると捨てる (Random Access Skipped Leading) | 名前なし、ヘッダだけ |
| 10〜15 | `RSV_VCL_N10` `RSV_VCL_R11` `RSV_VCL_N12` `RSV_VCL_R13` `RSV_VCL_N14` `RSV_VCL_R15` | VCL | 予約 (参照されない / される画像用) | 名前なし、ヘッダだけ |
| 16〜18 | `BLA_W_LP`, `BLA_W_RADL`, `BLA_N_LP` | VCL (IRAP) | Broken Link Access。つなぎ合わせた位置のランダムアクセス点 | 名前なし、ヘッダだけ |
| 19, 20 | `IDR_W_RADL`, `IDR_N_LP` | VCL (IRAP) | IDR。それより前の画像を参照しない | 名前を返す |
| 21 | `CRA_NUT` | VCL (IRAP) | Clean Random Access。後ろに RASL が続いてよい | 名前なし、ヘッダだけ |
| 22, 23 | `RSV_IRAP_VCL22`, `RSV_IRAP_VCL23` | VCL (IRAP) | 予約 (IRAP 用) | 名前なし、ヘッダだけ |
| 24〜31 | `RSV_VCL24`〜`RSV_VCL31` | VCL | 予約 | 名前なし、ヘッダだけ |
| 32 | `VPS_NUT` | non-VCL | ビデオパラメータセット | 名前を返し、先頭を解釈する |
| 33 | `SPS_NUT` | non-VCL | シーケンスパラメータセット | 名前を返し、先頭を解釈する |
| 34 | `PPS_NUT` | non-VCL | ピクチャパラメータセット | 名前を返す。中身は読まない |
| 35 | `AUD_NUT` | non-VCL | アクセスユニットの区切り。`pic_type` (3 ビット、0〜2) と rbsp_trailing_bits | 名前なし、ヘッダだけ |
| 36 | `EOS_NUT` | non-VCL | シーケンスの終わり。中身は空 | 名前なし、ヘッダだけ |
| 37 | `EOB_NUT` | non-VCL | ビットストリームの終わり。中身は空 | 名前なし、ヘッダだけ |
| 38 | `FD_NUT` | non-VCL | フィラーデータ (パディング) | 名前なし、ヘッダだけ |
| 39 | `PREFIX_SEI_NUT` | non-VCL | 前置の SEI (下の payloadType) | 名前を返す |
| 40 | `SUFFIX_SEI_NUT` | non-VCL | 後置の SEI | 名前を返す |
| 41〜47 | `RSV_NVCL41`〜`RSV_NVCL47` | non-VCL | 予約 | 名前なし、ヘッダだけ |
| 48〜63 | `UNSPEC48`〜`UNSPEC63` | non-VCL | 規定なし (unspecified)。H.265 は意味を決めず、アプリケーションに任せる | 名前なし、ヘッダだけ |

![nal_unit_type の 64 個の値の分類](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-nal-types.svg)

- 0〜15 の名前の `_N` (偶数) は、同じサブレイヤの他の画像から参照されない画像、`_R` (奇数) は参照されうる画像です。
- 16〜23 が IRAP (Intra Random Access Point) で、再生はここから始められます。
- 名前の綴りは H.265 と FFmpeg の `hevc.h` に合わせています。HM (リファレンス実装) は `NAL_UNIT_CODED_SLICE_TRAIL_N` のような長い名前を使います。
- IO_HEVC の「名前を返す」は `getUnitTypeString()` が名前を返すもの、「ヘッダだけ」は NAL ヘッダの 2 バイトだけを読み、中身を `IO_HEVC_NAL_Unknown` として持つものです。

### NAL ヘッダの値の決まり

| フィールド | 値 | 決まり |
|---|---|---|
| `forbidden_zero_bit` | 1 | 使えない。HM は 1 なら assert で止まる |
| `nuh_temporal_id_plus1` | 0 | 使えない (TemporalId は `nuh_temporal_id_plus1 − 1`) |
| TemporalId | 0 以外 | `nuh_layer_id` が 0 の BLA・IDR・CRA・VPS・SPS・EOS・EOB では使えない (HM の検査) |
| TemporalId | 0 | `nuh_layer_id` が 0 の TSA・STSA では使えない (HM の検査) |
| `nuh_layer_id` | 0 以外 | スケーラブル・マルチビュー・3D の拡張のレイヤ。FFmpeg は上限を 62 としている |

tests/data の `rext444.hevc` の最後の NAL ユニットは、ヘッダが `50 2f` です。

```
0101 0000 0010 1111
F=0, nal_unit_type = 101000 = 40 (SUFFIX_SEI_NUT), nuh_layer_id = 000101 = 5, nuh_temporal_id_plus1 = 111 = 7
```

`nal_unit_type` は `(0x50 >> 1) & 0x3f`、`nuh_layer_id` は 1 バイト目の最下位ビットと 2 バイト目の上位 5 ビットにまたがります。

## エミュレーション防止とバイトストリームの決まり

H.265 の NAL ユニットのセマンティクスの決まりです (HM の `NALwrite.cpp` のコメントに引用があります)。

| 決まり | 内容 |
|---|---|
| 防止バイト | `emulation_prevention_three_byte` は 0x03。読む側は捨てる |
| NAL ユニットの最後 | 最後のバイトは 0x00 にならない |
| 現れない 3 バイト | バイト境界から始まる `00 00 00`、`00 00 01`、`00 00 02` は NAL ユニットの中に現れない |
| 現れない 4 バイト | `00 00 03` で始まる 4 バイトは、`00 00 03 00`〜`00 00 03 03` 以外は現れない |
| cabac_zero_word | RBSP が `00` で終わるとき (スライスの末尾に cabac_zero_word を足した場合だけ起きる) は、最後に 0x03 を 1 つ足す |

書く側の手順は単純で、`00 00` の後に 0x00〜0x03 のバイトが来たら、その前に 0x03 を入れます。HM の `writeNaluContent()` もこの形です。

![エミュレーション防止バイトの入れ方と外し方](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-epb.svg)

Annex B のバイトストリームの中の要素です (HM の `AnnexBread.cpp` が同じ名前で読みます)。

| 要素 | 値 | 位置 |
|---|---|---|
| `leading_zero_8bits` | 0x00 | 最初の開始コードの前に任意の数 |
| `zero_byte` | 0x00 | 開始コードの直前。これが付くと 4 バイトの開始コード |
| `start_code_prefix_one_3bytes` | `00 00 01` | NAL ユニットの直前 |
| `trailing_zero_8bits` | 0x00 | NAL ユニットの後に任意の数 |

![Annex B のバイトストリームの要素 (main.hevc)](https://raw.githubusercontent.com/wiki/yoya/IO_HEVC/images/hevc-annexb.svg)

tests/data の `main.hevc` (make.php で作る 114 バイトの生成データ) は、これらを 1 つのファイルに入れています。

```
00000000: 0000 0000 0146 0150 0000 0001 4001 0c01  .....F.P....@...
(中略)
00000050: 0105 02ab cd80 0000 0126 01af 0000 0300  .........&......
00000060: 0003 0102 0380 0000 0001 0202 d000 0003  ................
00000070: 0280                                     ..
```

- 先頭の `00` が `leading_zero_8bits`、続く `00 00 00 01` が 4 バイトの開始コードです。
- `46 01 50` は AUD (35) です。`50` = `010` (`pic_type` 2) + `1` (rbsp_stop_one_bit) + `0000`。
- `26 01 af 00 00 03 00 00 03 01 02 03 80` は IDR_W_RADL (19) のスライスで、防止バイトが 2 つ入っています。2 つ目の `00 00 03 01` を外すと `00 00 01` になり、外す前にストリーム全体を開始コードで切らないと、ここで NAL ユニットが切れてしまいます。
- `02 02` は TRAIL_R (1) で、`nuh_temporal_id_plus1` が 2 (TemporalId 1) です。

IO_HEVC の解析結果です (`start` は開始コードの始まり。2 つ目以降は前の NAL ユニットの直後。`offset` は NAL ヘッダの位置)。

```
35 1 start:1 offset:5 length:3
32 1 start:8 offset:12 length:24
33 1 start:36 offset:39 length:29
34 1 start:68 offset:71 length:4
39 1 start:75 offset:79 length:7
19 1 start:86 offset:89 length:13
1 2 start:102 offset:106 length:8
```

列は `nal_unit_type`、`nuh_temporal_id_plus1`、`_startOffset`、`_offset`、`_length` です。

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

プロファイルの番号は下の「プロファイルの番号の全一覧」にあります。

レベルは 1, 2, 2.1, 3, 3.1, 4, 4.1, 5, 5.1, 5.2, 6, 6.1, 6.2 で、`general_level_idc` はその 30 倍 (3.1 なら 93) です。`sample.265` は 30 (レベル 1) です。

## プロファイルの番号の全一覧

`general_profile_idc` は 5 ビットです。

| 値 | プロファイル | 規定の場所 |
|---|---|---|
| 0 | (使わない) | |
| 1 | Main (8 ビット、4:2:0) | A.3.2 |
| 2 | Main 10 (10 ビットまで、4:2:0) | A.3.3 |
| 3 | Main Still Picture (静止画 1 枚) | A.3.4 |
| 4 | 範囲拡張 (Format range extensions: Main 4:2:2 10、Main 4:4:4、Main 12 など) | A.3.5 |
| 5 | 高スループット (High throughput) | A.3.6 |
| 6 | Multiview Main (MV-HEVC) | G.11.1 |
| 7 | Scalable Main、Scalable Main 10 (SHVC) | H.11.1 |
| 8 | 3D Main (3D-HEVC) | I.11.1 |
| 9 | スクリーンコンテンツ符号化 (SCC) | A.3.7 |
| 10 | Scalable 範囲拡張 | H.11.1 |
| 11 | 高スループットのスクリーンコンテンツ符号化 | A.3.8 |
| 12〜31 | (予約) | |

番号と規定の場所は GStreamer の `gsth265parser.h` の注記で、1〜5 は HM の `Profile::Name`、1〜4・6・9 は FFmpeg の `AV_PROFILE_HEVC_*` と一致します。`general_profile_space` は 0 以外を使いません (FFmpeg の CBS は 0 以外をエラーにします)。

## SEI の payloadType

SEI NAL ユニットの中には、`payloadType` と `payloadSize` (どちらも、0xFF のバイト 1 つにつき 255 を足し、最後に 0〜254 の 1 バイトを足す可変長の形) を持つ SEI メッセージが並びます。H.265 で使う主な値です。H.265 の Annex D とその後の版の全部を確かめられなかったので、HM (`SEI.h`) と FFmpeg (`sei.h`) の両方が同じ番号で持つものに限っています。

| payloadType | 名前 | | payloadType | 名前 |
|---|---|---|---|---|
| 0 | buffering_period | | 132 | decoded_picture_hash (MD5 / CRC / チェックサム) |
| 1 | pic_timing | | 133 | scalable_nesting |
| 2 | pan_scan_rect | | 134 | region_refresh_info |
| 3 | filler_payload | | 135 | no_display |
| 4 | user_data_registered_itu_t_t35 | | 136 | time_code |
| 5 | user_data_unregistered (16 バイトの UUID と自由なデータ) | | 137 | mastering_display_colour_volume |
| 6 | recovery_point | | 138 | segmented_rect_frame_packing_arrangement |
| 9 | scene_info | | 139 | temporal_motion_constrained_tile_sets |
| 15 | picture_snapshot | | 140 | chroma_resampling_filter_hint |
| 16, 17 | progressive_refinement_segment_start / end | | 141 | knee_function_info |
| 19 | film_grain_characteristics | | 142 | colour_remapping_info |
| 22 | post_filter_hint | | 143 | deinterlaced_field_identification |
| 23 | tone_mapping_info | | 144 | content_light_level_info |
| 45 | frame_packing_arrangement | | 145 | dependent_rap_indication |
| 47 | display_orientation | | 146 | coded_region_completion |
| 56 | green_metadata | | 147 | alternative_transfer_characteristics |
| 128 | structure_of_pictures_info | | 148 | ambient_viewing_environment |
| 129 | active_parameter_sets | | 149 | content_colour_volume |
| 130 | decoding_unit_info | | 150〜152, 154〜158 | 360 度映像の投影・回転・パッキング、regional_nesting、MCTS 抽出 |
| 131 | temporal_sub_layer_zero_index | | 200〜202 | sei_manifest、sei_prefix_indication、annotated_regions |

`payloadType` の番号は H.264・H.265・H.266 で共通の空間です。同じ番号は同じ意味ですが、同じ名前でも規格によって番号が違うものがあります。scalable nesting は H.264 では 30、H.265 では 133 です (FFmpeg の `sei.h` の注記)。

## 値の上限

FFmpeg の `hevc.h` が、H.265 の各節を引いて定数にしている上限です。配列の大きさを決めるときの目安になります。

| 項目 | 上限 | 根拠の節 |
|---|---|---|
| VPS の番号 (`vps_video_parameter_set_id`) | 0〜15 (u(4)) | 7.4.2.1 |
| SPS の番号 | 0〜15 | 7.4.3.2.1 |
| PPS の番号 | 0〜63 | 7.4.3.3.1 |
| サブレイヤの数 | 7 (`vps_max_sub_layers_minus1` は 0〜6) | 7.4.3.1 |
| レイヤの数 | 63 (`vps_max_layers_minus1` は 0〜62) | 7.4.3.1 |
| DPB の大きさ (MaxDpbSize) | 16 | A.4.2 |
| short_term_ref_pic_set の数 | 64 | 7.4.3.2.1 |
| CTB の大きさ (CtbLog2SizeY) | 4〜6 (16〜64 画素) | A.3 |
| 輝度の画素数 (MaxLumaPs) | 35651584 (表 A.6 の最大) | A.4.1 |
| 幅・高さ | sqrt(MaxLumaPs × 8) から 16888 | A.4.1 |
| タイルの行・列 | 22 行、20 列 | A.4.1 |
| スライスセグメントの数 | 600 | A.4.2 |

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

- 表示する大きさ: 符号化は最小のブロック (多くは 8 画素) の倍数の大きさで行うので、`pic_width_in_luma_samples` は表示する幅より大きいことがあります。切り取り量は色差の単位 (上の表) で数えます。たとえば 66x66 の 4:2:2 を x265 で符号化すると、幅・高さは 72、`conf_win_right_offset` が 3 (×2 = 6)、`conf_win_bottom_offset` が 6 (×1 = 6) で、表示は 66x66 です。
- ビット深度: `bit_depth_luma_minus8` は 8 を引いた値です。10 ビットなら 2 です。
- 4 バイトの開始コード: `00 00 00 01` の先頭の `00` は前の NAL ユニットの末尾ではありません。`00 00 01` だけを探すと、前の NAL ユニットに `00` が 1 つ余分に付きます。
- NAL ユニットの末尾の 0: ストリームの最後などに `00` のパディング (trailing_zero_8bits) が付くことがあります。
- SEI: x265 は既定で、設定を文字列で書いた大きな SEI (`PREFIX_SEI_NUT`) を最初の IDR の前に入れます。`info=0` を付けると入りません。

## 安全

HEVC のデータを読むプログラムでは、次の点に気を付けます。

- 値の範囲: `ue(v)` は最大 32 ビットの値になります。VPS・SPS・PPS の番号 (0〜15, 0〜15, 0〜63)、画像の大きさ、サブレイヤの数などは、配列の大きさやメモリの確保に使う前に範囲を確かめます。
- 長さの検査: NAL ユニットの中身が途中で切れていても、読み進めて次の NAL ユニットや範囲外を読まないようにします。IO_HEVC は NAL ユニットの長さで読む範囲を区切らないので、壊れたデータでは次の NAL ユニットまで読みます。
- 参照の検査: 存在しない番号のパラメータセットを参照するスライスや、途中で内容が変わったパラメータセットに備えます。
- 長さ前置の形: MP4 の中の長さの値が、残りのデータより大きいことがあります。

## hvcC の実装の癖

FFmpeg の `hevc.h` の `ff_hevc_is_hvcc()` は、extradata が hvcC (ISO/IEC 14496-15 の HEVCDecoderConfigurationRecord) か Annex B かを、次のように見分けています。

- 23 バイト以上あること (hvcC の固定部分の大きさ)。
- 1 バイト目 (`configurationVersion`) が 1。または 0 で、2 バイト目が 0 でないか 3 バイト目が 1 より大きいこと。

`configurationVersion` が 0 の hvcC は規格が固まる前の形で、古い muxer がまだ書く、と FFmpeg の注記にあります。Annex B の extradata は `00 00 00 01` か `00 00 01` で始まるので、この条件で区別できます。

## 脆弱性の例

| CVE | 実装 | 内容 |
|---|---|---|
| CVE-2014-9319 | FFmpeg 2.1.6 より前など | `hevc_ps.c` の `ff_hevc_decode_nal_sps` で範囲外アクセス。細工した .bit ファイルでサービス拒否 |
| CVE-2015-8217 | FFmpeg 2.8.2 より前 | `hevc_ps.c` の `ff_hevc_parse_sps` が `chroma_format_idc` を検査せず、配列の範囲外アクセス |

どちらも SPS の解析で起きていて、IO_HEVC が読む範囲 (`chroma_format_idc` など) に当たります。表の値を配列の添字に使う前に範囲を確かめる、という上の「安全」の項目の実例です。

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

Annex B では `00 00 01` が NAL ユニットの始まりを示します。ペイロードに同じ並びが必要なとき、エンコーダは `00 00 03 01` と書きます。読む側は、まず開始コードで NAL ユニットを切り出し、NAL ヘッダの後ろでエミュレーション防止バイトの `03` を外して RBSP を得ます。

この順番には理由があります。先にストリーム全体から `03` を外すと、元のペイロードの途中に偽の開始コードが現れます。tests/data の `main.hevc` は、3 バイトと 4 バイトの開始コードと、エミュレーション防止バイトを含む IDR スライスを 1 つのファイルに入れた例です。

[テストデータ生成コード](https://github.com/yoya/IO_HEVC/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_HEVC/blob/master/tests/run.php)

## うんちく

- `forbidden_zero_bit` は HEVC では常に 0 で、HM は 1 なら assert で止まります。AV1 にも同じ役の `obu_forbidden_bit` があり、こちらは MPEG-2 TS のストリーム ID に見える並びを作らないためと説明されています (IO_AV1 の Wiki)。
- `nal_unit_type` の `_N` と `_R` は偶数と奇数で交互に並ぶので、0〜15 では最下位ビットで「参照されうるか」が分かります。
- SEI の `payloadType` は H.264・H.265・H.266 で共通の番号の空間です。HM が持つ H.265 の SEI の番号は、0〜56 の一部と、128 (`structure_of_pictures_info`) から先です。
- H.265 の版は ITU-T の一覧で 11 あります: 04/13、10/14、04/15、12/16、02/18、06/19、11/19、08/21、09/23、07/24、01/26。今有効なのは 01/26 だけで、ほかは置き換えられた版です。
- FFmpeg の `hevc.h` の NAL ユニットの種類の表は、2018 年 2 月の版 (T-REC-H.265-201802) の Table 7-1 を出典にしています。IO_HEVC の `NAL.php` は 2016 年 12 月の版を出典にしています。

## 仕様

- [ITU-T H.265 High efficiency video coding](https://www.itu.int/rec/T-REC-H.265) (無料で読める。ISO/IEC 23008-2 と同じ内容)
  - 7.3 シンタックス、Table 7-1 NAL ユニットの種類、9.2 指数ゴロム符号、Annex A プロファイル・ティア・レベル、Annex B バイトストリーム
- ISO/IEC 14496-15 (MP4 に AVC・HEVC を入れる方法。`hvcC` の形)
- [HM (HEVC のリファレンス実装)](https://vcgit.hhi.fraunhofer.de/jvet/HM) (`NALwrite.cpp` のエミュレーション防止の決まり、`NALread.cpp` の NAL ヘッダの検査、`AnnexBread.cpp`、`SEI.h`。確認には GitHub の写し KanaLab/HM を使った)
- [FFmpeg の libavcodec/hevc/hevc.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/hevc/hevc.h) (Table 7-1 の名前、値の上限、`ff_hevc_is_hvcc()`)、[sei.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/sei.h)、[cbs_h265_syntax_template.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/cbs_h265_syntax_template.c)、[cbs_sei_syntax_template.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavcodec/cbs_sei_syntax_template.c)
- [GStreamer の gsth265parser.h](https://github.com/GStreamer/gstreamer/blob/main/subprojects/gst-plugins-bad/gst-libs/gst/codecparsers/gsth265parser.h) (`general_profile_idc` の番号と規定の節)
- [CVE-2014-9319](https://www.cve.org/CVERecord?id=CVE-2014-9319)、[CVE-2015-8217](https://www.cve.org/CVERecord?id=CVE-2015-8217) (FFmpeg)
