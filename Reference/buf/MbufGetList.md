---
doctype: Reference
module: buf
function: MbufGetList
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / buf / MbufGetList"
json_schema: 1
---

# MbufGetList

> Read the values in the source buffer, at the specified positions, and place their values in a user-defined array.

## Syntax

```c
void MbufGetList(
    AIL_ID             SrcBufId,           //in
    AIL_INT            NumPixels,          //in
    const AIL_DOUBLE * PixXArrayPtr,       //in
    const AIL_DOUBLE * PixYArrayPtr,       //in
    AIL_INT64          InterpolationMode,  //in
    void *             UserArrayPtr        //out
)
```

## Description

This function reads the values in the source buffer, at the specified positions, and places their values in a user-defined array.

If the source buffer is compressed, Aurora Imaging Library decompresses the data before copying it to the user-supplied array.

When executing the operation on a buffer that has multiple bands, the bands are read sequentially. For example, with a planar RGB buffer, the red band is read first; the red values at the specified positions are placed in the first third of the user-defined array. Then, the green band is read; the green values at the specified positions are placed in the second third of the user-defined array (immediately following the red values). Finally, the blue band is read; the blue values at the specified positions are placed in the last third of the user-defined array (immediately following the green values). If you want to read, for example, 3 pixels, the function will store the red band of each pixel, then the green band, and finally the blue band (RRR, GGG, BBB not RGB, RGB, RGB).

> **Note:** Note that if the source buffer has multiple bands, its format should match the implicit format of the user array; otherwise an internal conversion has to be done (from the source to a temporary buffer) before executing the operation using the temporary buffer. Likewise, if the source buffer is compressed, an internal decompression has to be done (from the source to a temporary buffer) before executing the operation using the temporary buffer.

## Parameters

### `SrcBufId` *(in, AIL_ID)*

Specifies the identifier of the source buffer. This buffer can be a single-band (monochrome) or multi-band buffer and is not limited to image buffers.

If the specified buffer is an image buffer with an associated region of interest (ROI), an error will occur.

### `NumPixels` *(in, AIL_INT)*

Specifies the number of values to get.

### `PixXArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following: array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPixels`)

Specifies the address of an array containing the X-position corresponding to the pixels to get.

### `PixYArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following: array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPixels`)

Specifies the address of an array containing the Y-position corresponding to the pixels to get.

### `InterpolationMode` *(in, AIL_INT64)*

Specifies the interpolation mode. The specified mode controls how the function behaves with non-integer positions.

This parameter must be set to one of the values below.

*For specifying the interpolation mode*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as [`M_NEAREST_NEIGHBOR`](../../Reference/buf/MbufGetList.md) with [`M_OVERSCAN_ENABLE`](../../Reference/buf/MbufGetList.md). |
| `M_BICUBIC` | Specifies bicubic interpolation. The value placed in the user-defined array is determined by taking a weighted average of the 16 values (4x4) that surround the specified position. Note that the sum of the weights used for bicubic interpolation might be greater than one. If this occurs and the result reflects an overflow or underflow, the result is saturated according to the depth and data type of the array. |
| `M_BILINEAR` | Specifies bilinear interpolation. The value placed in the user-defined array is determined by taking a weighted average of the 4 values (2x2) that surround the specified position. |
| `M_NEAREST_NEIGHBOR` | Specifies nearest neighbor interpolation. The value placed in the user-defined array is that of the value of the pixel closest to the specified position. |

*For overscan*

> **Usage:** You can add one of the following values to the above-mentioned values to determine how the function behaves with positions that fall outside the source buffer.

| Value | Description |
| --- | --- |
| `M_OVERSCAN_CLEAR` | Sets the destination position to 0, if the associated point falls outside the source buffer. |
| `M_OVERSCAN_DISABLE` | Leaves the destination position as is, if the associated point falls outside the source buffer. |
| `M_OVERSCAN_ENABLE` | Uses the values of the source buffer's ancestor buffer, if the associated point falls outside the source buffer. If the source buffer is not a child buffer or if the point falls outside the ancestor buffer, it leaves the destination point as is. |

### `UserArrayPtr` *(out, *void)*

Accepts the address of one of the following: array of `buffer` [optionally, in C++: a reference to a `std::vector<buffer>`] (and a maximum array rank for C# of 1) — required array size: (`NumPixels`) * `M_SIZE_BAND`

Specifies the address of a user-defined array in which the values are placed. The data type of this array must match the data type of the source buffer. Its number of entries is determined by the number of values to get and also by the number of bands of the source buffer.

## Type-specific versions of the function when using a C compiler

```c
void MbufGetListDouble(AIL_ID SrcBufId, AIL_INT NumPixels, const AIL_DOUBLE *PixXArrayPtr, const AIL_DOUBLE *PixYArrayPtr, AIL_INT64 InterpolationMode, void *UserArrayPtr)
void MbufGetListInt32(AIL_ID SrcBufId, AIL_INT NumPixels, const AIL_INT32 *PixXArrayPtr, const AIL_INT32 *PixYArrayPtr, AIL_INT64 InterpolationMode, void *UserArrayPtr)
void MbufGetListInt64(AIL_ID SrcBufId, AIL_INT NumPixels, const AIL_INT64 *PixXArrayPtr, const AIL_INT64 *PixYArrayPtr, AIL_INT64 InterpolationMode, void *UserArrayPtr)
```
