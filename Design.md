[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | ファイル | 役割 |
|---|---|---|
| `IO_HEVC` | `IO/HEVC.php` | 入口。データを NAL ユニットに分け、`nalList` に入れる |
| `IO_HEVC_NAL` | `IO/HEVC/NAL.php` | NAL ユニット 1 個。ヘッダ (`header`) と、種類ごとの中身 (`unit`) |
| `IO_HEVC_NAL_VPS` | `IO/HEVC/NAL/VPS.php` | VPS (nal_unit_type 32) |
| `IO_HEVC_NAL_SPS` | `IO/HEVC/NAL/SPS.php` | SPS (nal_unit_type 33) |
| `IO_HEVC_NAL_PPS` | `IO/HEVC/NAL/PPS.php` | PPS (nal_unit_type 34)。中身は解釈しない |
| `IO_HEVC_NAL_Unknown` | `IO/HEVC/NAL/Unknown.php` | それ以外の種類。中身は解釈しない |
| `IO_HEVC_ProfileTierLevel` | `IO/HEVC/ProfileTierLevel.php` | profile_tier_level |
| `IO_HEVC_Bit` | `IO/HEVC/Bit.php` | `IO_Bit` の派生。エミュレーション防止バイトの読み飛ばしと指数ゴロム符号 |
| `IO_HEVC_Dump` | `IO/HEVC/Dump.php` | ダンプの書式の補助 |
| `IO_Bit` (別パッケージ) | | ビット単位の読み込み |

`IO/HEVC/ProfleTierLevel.php` (古い誤記のファイル名) は、`ProfileTierLevel.php` を読むだけのファイルとして残っています。

## データの持ち方

`IO_HEVC` のプロパティ

| プロパティ | 内容 |
|---|---|
| `nalList` | `IO_HEVC_NAL` の配列 (出てきた順) |
| `_hevcdata` | `parse()` に渡したデータ |

`IO_HEVC_NAL` のプロパティ

| プロパティ | 内容 |
|---|---|
| `header` | NAL ヘッダの配列。キーは `forbidden_zero_bit`, `nal_unit_type`, `nuh_layer_id`, `nuh_temporal_id_plus1` |
| `unit` | 種類ごとのオブジェクト (上のクラス表) |
| `_offset` / `_length` | 元のデータでの、NAL ヘッダの先頭の位置と長さ (開始コードを除く) |
| `_startOffset` | 元のデータでの、開始コードの先頭の位置 (4 バイトの開始コードなら先頭の 00 から)。2 個目からは前の NAL ユニットの終わりと同じ |

VPS・SPS・profile_tier_level の値は、仕様書 (H.265 7.3) のシンタックス要素名のプロパティで持ちます (`$sps->unit->pic_width_in_luma_samples` など)。
条件付きの要素 (`separate_colour_plane_flag`, `conf_win_*_offset` など) は、条件を満たすときだけ作られます。

| オブジェクト | 主なプロパティ |
|---|---|
| VPS | `vps_video_parameter_set_id` `vps_base_layer_internal_flag` `vps_base_layer_available_flag` `vps_max_layers_minus1` `vps_max_sub_layers_minus1` `vps_temporal_id_nesting_flag` `profile_tier_level` `vps_sub_layer_ordering_info_present_flag` |
| SPS | `sps_video_parameter_set_id` `sps_max_sub_layers_minus1` `sps_temporal_id_nesting_flag` `profile_tier_level` `ps_seq_parameter_set_id` `chroma_format_idc` `separate_colour_plane_flag` `pic_width_in_luma_samples` `pic_height_in_luma_samples` `conformance_window_flag` `conf_win_left_offset` `conf_win_right_offset` `conf_win_top_offset` `conf_win_bottom_offset` `bit_depth_luma_minus8` `bit_depth_chroma_minus8` `log2_max_pic_order_cnt_lsb_minus4` `sps_sub_layer_ordering_info_present_flag` |
| profile_tier_level | `profilePresentFlag` `maxNumSubLayersMinus1` `general_profile_space` `general_tier_flag` `general_profile_idc` `general_profile_compatibility_flag` (32 個の 0/1 の配列) `general_progressive_source_flag` `general_interlaced_source_flag` `general_non_packed_constraint_flag` `general_frame_only_constraint_flag` `general_max_*_constraint_flag` など `general_inbld_flag` `general_level_idc` `sub_layer_profile_present_flag` `sub_layer_level_present_flag` (配列) `sub_layers` |

`sub_layers[i]` は、サブレイヤ i の値 (`sub_layer_profile_idc`, `sub_layer_level_idc` など) をシンタックス要素名をキーにした配列で持ちます。present_flag が 0 の値は入りません。

## parse の流れ

1. 開始コード `00 00 01` を探す (`00 00 00 01` の先頭の 00 は読み飛ばされる)。
2. 開始コードの直後から `IO_HEVC_NAL::parse()` で NAL ヘッダを読み、`nal_unit_type` に応じたクラスで中身を読む。
3. 次の開始コード (無ければデータの末尾) までを、その NAL ユニットの `_length` にする。

NAL ユニットの区切りは、中身をどこまで読んだかではなく開始コードで決まります。

```mermaid
flowchart TD
    A["IO_HEVC::parse()"] --> B["開始コード 00 00 01 を探す"]
    B --> C["IO_HEVC_NAL::parse(): NAL ヘッダ (2 バイト)"]
    C --> D{"nal_unit_type"}
    D -- 32 --> V["IO_HEVC_NAL_VPS"]
    D -- 33 --> S["IO_HEVC_NAL_SPS"]
    D -- 34 --> P["IO_HEVC_NAL_PPS (中身は読まない)"]
    D -- それ以外 --> U["IO_HEVC_NAL_Unknown (中身は読まない)"]
    V --> PTL["IO_HEVC_ProfileTierLevel"]
    S --> PTL
    V --> N["nalList に追加。次の開始コードまでが _length"]
    S --> N
    P --> N
    U --> N
    N --> B
```

中身は `IO_HEVC_Bit` (エミュレーション防止バイトを読み飛ばす `IO_Bit` の派生) で読みます。

## build の流れ

1. 最初の NAL ユニットの `_startOffset` より前のバイト列を、入力のまま書く (NAL ユニットが無ければ入力全体)。
2. NAL ユニットごとに、`_startOffset` から `_offset` まで (開始コード) を入力のまま書く。
3. `header` の 4 つの値から NAL ヘッダ (2 バイト) を書く。
4. `_offset + 2` から `_length - 2` バイト (エミュレーション防止バイトを含む中身) を入力のまま書く。

手を加えずに parse したものは、入力と同じバイト列になります。

# 実装詳細

## エミュレーション防止バイト

`IO_HEVC_Bit` は `getUI8()` `getUIBit()` `getData()` の前に、直前の 2 バイトが `00 00` で次が `03` なら、その `03` を読み飛ばします。`getUIBits()` は `getUIBit()` を使うので読み飛ばされますが、`getUI16BE()` などは読み飛ばしません。

## 指数ゴロム符号

- `getUIBitsEG()`: ue(v)。先頭の 0 の数を数え、`2^e - 1 + (続く e ビット)` を返す。
- `getSIBitsEG()`: se(v)。ue(v) の値が奇数なら `(v + 1) / 2`、偶数なら `-v / 2`。

## profile_tier_level

`general_profile_idc` と `general_profile_compatibility_flag` によって、制約フラグ (`general_max_12bit_constraint_flag` など)、`general_max_14bit_constraint_flag`、`general_one_picture_only_constraint_flag`、`general_inbld_flag` のどれを読むかが決まります (H.265 7.3.3)。サブレイヤも同じ条件で読みます。

## エラー

- VPS の `vps_reserved_0xffff_16bits` が 0xffff でないとき、profile_tier_level の予約ビットが 0 でないときに `Exception` を投げます。
- データが足りないときは `IO_Bit_Exception` が出ます。
- `getNALByType()` / `getNALRawDataByType()` は、その種類が無ければ `null` を返します。
- `hevcdump.php` / `hevcnalu.php` は、`parse()` の例外をメッセージとスタックトレース付きで標準出力に出し、終了コード 1 で終わります。
- `build()` は、`header` の値がビット幅に収まらないとき、`parse()` の前に呼んだときに `Exception` を投げます。`hevcrebuild.php` は例外のメッセージを標準エラーに出し、終了コード 1 で終わります。

# 既知の制限

- VPS と SPS は先頭の一部だけを解釈する。PPS、スライス、SEI などは解釈しない。
- `nuh_layer_id` が 0 でない SPS (H.265 Annex F) には対応していない。
- SPS のプロパティ名 `ps_seq_parameter_set_id` は仕様書の `sps_seq_parameter_set_id` の誤記だが、互換性のためそのままにしている。
- NAL ユニットの長さで読む範囲を区切らない。中身が途中で切れていると、次の NAL ユニットのデータまで読む。
- `parse()` の `$opts` と、hevcdump.php の `-t` `-v` `-d` は効果が無い。
- hevcnalu.php は `-t` が必須 (無いと警告が出て何も出力しない)。標準入力 (`-f -`) には対応していない。
- `build()` は VPS・SPS などの中身を書き直さない。`$nal->unit` の値 (`pic_width_in_luma_samples` など) を変えても出力には反映されない。
