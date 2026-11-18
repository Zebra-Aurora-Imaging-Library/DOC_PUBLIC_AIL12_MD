---
doctype: Reference
module: im
function: MimHistogram
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimHistogram"
json_schema: 1
---

# MimHistogram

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

> Generate the intensity histogram of an image.

## Syntax

```c
void MimHistogram(
    AIL_ID SrcImageBufId,  //in
    AIL_ID HistResultImId  //out
)
```

## Description

This function calculates the histogram (or pixel intensity distribution) of the specified source image and stores the results in the specified result buffer.

You can control the bin size of the calculated histogram, and the number of smoothing iterations to perform on it, by calling [`MimControl`](../../Reference/im/MimControl.md) with [`M_HIST_BIN_SIZE_MODE`](../../Reference/im/MimControl.md) and [`M_HIST_SMOOTHING_ITERATIONS`](../../Reference/im/MimControl.md). By default, a histogram has 1 value per bin, and has not been smoothed.

To read the resulting histogram values from the result buffer, use [`MimGetResult1d`](../../Reference/im/MimGetResult1d.md) or [`MimGetResult`](../../Reference/im/MimGetResult.md), and specify [`M_CUMULATIVE_VALUE`](../../Reference/im/MimGetResult.md), [`M_HIST_...`](../../Reference/im/MimGetResult.md), [`M_PERCENTILE_VALUE`](../../Reference/im/MimGetResult.md), or [`M_VALUE`](../../Reference/im/MimGetResult.md) as the result type.

You can limit this function's results to a region of an image buffer using a region of interest (ROI) set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md). The ROI must be defined in raster format ([`M_RASTER`](../../Reference/buf/MbufInquire.md) or [`M_VECTOR_AND_RASTER`](../../Reference/buf/MbufInquire.md)). An error is generated if the ROI is only in vector format ([`M_VECTOR`](../../Reference/buf/MbufInquire.md)).

## Parameters

### `SrcImageBufId` *(in, AIL_ID)*

Specifies the identifier of the source image buffer. The image buffer must be 1-band.

Buffer data will be treated as unsigned, if [`MimControl`](../../Reference/im/MimControl.md) with [`M_HIST_BIN_SIZE_MODE`](../../Reference/im/MimControl.md) is set to [`M_DEFAULT`](../../Reference/im/MimControl.md) or [`M_REGULAR`](../../Reference/im/MimControl.md). That is, floating-point values will be cast to _AIL_UINT_ values before generating the histogram. In this case, unexpected results can occur if a floating-point value exceeds the _AIL_UINT_ range.

Signed buffers are remapped in the result such that the minimum value is 0, if you set [`M_HIST_BIN_SIZE_MODE`](../../Reference/im/MimControl.md) to [`M_FIT_SRC_DATA`](../../Reference/im/MimControl.md), [`M_FIT_SRC_RANGE`](../../Reference/im/MimControl.md), or [`M_FREEDMAN`](../../Reference/im/MimControl.md).

8-, 16-, and 32-bit source image buffers are supported, unless you set [`M_HIST_BIN_SIZE_MODE`](../../Reference/im/MimControl.md) to [`M_FREEDMAN`](../../Reference/im/MimControl.md). In this case, 8- and 16-bit source image buffers are supported.

If you specify an image buffer that has an ROI associated with it, the ROI must be in raster format; otherwise, you will get an error.

### `HistResultImId` *(out, AIL_ID)*

Specifies the identifier of the destination for the histogram results. This parameter must be given the identifier of an image processing result buffer that was allocated with [`MimAllocResult`](../../Reference/im/MimAllocResult.md) and has an [`M_HIST_LIST`](../../Reference/im/MimAllocResult.md) type.

If the result buffer has fewer entries than the full range of source values, the pixel values that are out of range will not be included in the histogram. If, however, the result buffer has more entries than the full range of source values, the entries that are out of range will have an undetermined value.
