---
doctype: Reference
module: im
function: MimFindExtreme
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimFindExtreme"
json_schema: 1
---

# MimFindExtreme

| Board | Supported |
| --- | --- |
| Clarity UHD | Yes |
| Concord PoE | No |
| GenTL | Yes |
| GevIQ | Yes |
| GigE Vision | Yes |
| Host System | Yes |
| Indio | No |
| Octo | Yes |
| Radient eV-CL | Yes |
| Rapixo CL | Yes |
| Rapixo CoF | Yes |
| Rapixo CXP | Yes |
| USB3 Vision | Yes |
| V4L2 | Yes |

> Find an image buffer's extremes (minimum and/or maximum pixel values).

## Syntax

```c
void MimFindExtreme(
    AIL_ID    SrcImageBufId,      //in
    AIL_ID    ExtremeResultImId,  //out
    AIL_INT64 ExtremeType         //in
)
```

## Description

This function finds the maximum and/or minimum value of the specified source image and stores results in the specified extreme result buffer.

You can read the minimum and/or maximum from the result buffer, using [`MimGetResult1d`](../../Reference/im/MimGetResult1d.md) or [`MimGetResult`](../../Reference/im/MimGetResult.md), specifying [`M_VALUE`](../../Reference/im/MimGetResult.md) as the result type.

You can limit this function's results to a region of the source image buffer using a region of interest (ROI) set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md).

## Parameters

### `SrcImageBufId` *(in, AIL_ID)*

Specifies the identifier of the data source of the operation. This parameter must be given an image buffer identifier. The buffer must be 1-band.

This image buffer can have an ROI set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md). The ROI must be defined in raster format ([`M_RASTER`](../../Reference/buf/MbufInquire.md) or [`M_VECTOR_AND_RASTER`](../../Reference/buf/MbufInquire.md)). An error is generated if the ROI is only in vector format ([`M_VECTOR`](../../Reference/buf/MbufInquire.md)).

### `ExtremeResultImId` *(out, AIL_ID)*

Specifies the identifier of the buffer in which to store the extreme values. This parameter must be given the identifier of an image processing result buffer that was allocated with [`MimAllocResult`](../../Reference/im/MimAllocResult.md) and that has an [`M_EXTREME_LIST`](../../Reference/im/MimAllocResult.md) type. If just the maximum or minimum is calculated, only one entry is needed. If both the minimum and maximum are calculated, the result buffer must have two entries. The minimum value is stored in the first entry and the maximum value is stored in the second.

### `ExtremeType` *(in, AIL_INT64)*

Specifies the type of extreme(s) to find.

*For specifying whether to find the minimum value, maximum value, or both*

To find the actual minimum and/or maximum pixel value(s) in the buffer, specify one or a combination of the values from the following table. For example, to find both the maximum and minimum values, set the [`ExtremeType`](../../Reference/im/MimFindExtreme.md) parameter to [`M_MIN_VALUE`](../../Reference/im/MimFindExtreme.md) + [`M_MAX_VALUE`](../../Reference/im/MimFindExtreme.md).

| Value | Description |
| --- | --- |
| `M_MAX_VALUE` | Finds the maximum value. |
| `M_MIN_VALUE` | Finds the minimum value. |

*For specifying whether to find the minimum absolute value, maximum absolute value, or both*

To find the minimum absolute value, maximum absolute value, or both, specify one or a combination of the values from the following table. For example, to find both the maximum absolute and minimum absolute values, set the [`ExtremeType`](../../Reference/im/MimFindExtreme.md) parameter to [`M_MIN_ABS_VALUE`](../../Reference/im/MimFindExtreme.md) + [`M_MAX_ABS_VALUE`](../../Reference/im/MimFindExtreme.md).

| Value | Description |
| --- | --- |
| `M_MAX_ABS_VALUE` | Finds the maximum value, as an absolute value. |
| `M_MIN_ABS_VALUE` | Finds the minimum value, as an absolute value. |
