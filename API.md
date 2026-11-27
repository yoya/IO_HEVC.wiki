[[Home]] > [[機能|API]]

# 機能

クラスごとのメソッドの一覧です。プロパティは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_HEVC

| メソッド | 内容 |
|---|---|
| `parse($hevcdata, $opts = array())` | バイトストリームを NAL ユニットに分けて読み、`nalList` を作る。`$opts` は見ない |
| `getNALByType($type)` | `nal_unit_type` が `$type` の最初の `IO_HEVC_NAL`。無ければ `null` |
| `getNALRawDataByType($type)` | 同じく、元のバイト列 (開始コードを除き、NAL ヘッダとエミュレーション防止バイトを含む)。無ければ `null` |
| `dump()` | すべての NAL ユニットを表示する |

## IO_HEVC_NAL

| メソッド | 内容 |
|---|---|
| `parse($bit)` | `IO_HEVC_Bit` の現在の位置から NAL ヘッダと中身を読む |
| `parseNALU_Header($bit)` | NAL ヘッダ (2 バイト) を読み、配列で返す |
| `getUnitTypeString($type)` | `nal_unit_type` の名前 (19 `IDR_W_RADL`, 20 `IDR_N_LP`, 32 `VPS_NUT`, 33 `SPS_NUT`, 34 `PPS_NUT`, 39 `PREFIX_SEI_NUT`, 40 `SUFFIX_SEI_NUT`、それ以外は `(unknown)`) |
| `dump()` | ヘッダと中身を表示する |

## IO_HEVC_NAL_VPS / IO_HEVC_NAL_SPS / IO_HEVC_NAL_PPS / IO_HEVC_NAL_Unknown

| メソッド | 内容 |
|---|---|
| `parse($bit)` | 中身を読む (PPS と Unknown は何もしない) |
| `dump()` | 表示する (PPS と Unknown は何も出さない) |

## IO_HEVC_ProfileTierLevel

| メソッド | 内容 |
|---|---|
| `parse($bit, $profilePresentFlag, $maxNumSubLayersMinus1)` | profile_tier_level を読む |
| `hasConstraintFlags($idc, $compat)` | 制約フラグ (12bit〜lower_bit_rate) を読む条件か (idc 4〜11) |
| `has14bitConstraintFlag($idc, $compat)` | `max_14bit_constraint_flag` を読む条件か (idc 5, 9, 10, 11) |
| `hasOnePictureOnlyFlag($idc, $compat)` | `hasConstraintFlags()` が偽のとき、`one_picture_only_constraint_flag` を読む条件か (idc 2) |
| `hasInbldFlag($idc, $compat)` | `inbld_flag` を読む条件か (idc 1〜5, 9, 11) |
| `dump()` | 表示する |

`$idc` は profile_idc、`$compat` は compatibility_flag の配列です。どれも `$idc` か `$compat[j]` のどちらかが当てはまれば真です。

## IO_HEVC_Bit

`IO_Bit` のメソッドに加えて、次のものがあります。

| メソッド | 内容 |
|---|---|
| `getUI8()` `getUIBit()` `getData($length)` | エミュレーション防止バイトを読み飛ばして読む。`getData()` はデータの末尾で止まる |
| `getUIBitsEG()` | 符号無しの指数ゴロム符号 ue(v) |
| `getSIBitsEG()` | 符号付きの指数ゴロム符号 se(v) |
