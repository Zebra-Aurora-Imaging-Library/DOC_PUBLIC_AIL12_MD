---
doctype: Reference
module: im
function: MimLocateEvent
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimLocateEvent"
json_schema: 1
---

# MimLocateEvent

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

> Find pixel coordinates or values that satisfy a specified condition.

## Syntax

```c
AIL_INT MimLocateEvent(
    AIL_ID     SrcImageBufId,    //in
    AIL_ID     EventResultImId,  //out
    AIL_INT64  Condition,        //in
    AIL_DOUBLE CondLow,          //in
    AIL_DOUBLE CondHigh          //in
)
```

## Description

This function finds the coordinates and value of the pixels that satisfy the specified condition in the specified source image. Results are stored in the specified event result buffer.

You can retrieve the values, X- or Y-coordinates, and the number of pixels that satisfy the condition, using [`MimGetResult`](../../Reference/im/MimGetResult.md) or [`MimGetResult1d`](../../Reference/im/MimGetResult1d.md). If the result buffer does not have the required number of entries to hold the total number of events that satisfy the condition, the number returned will be limited to the number of entries in the result buffer.

The result buffer can be allocated as either an [`M_EVENT_LIST`](../../Reference/im/MimAllocResult.md) or an [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) type. The [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) type offers two key advantages: it can be allocated with [`M_DEFAULT`](../../Reference/im/MimAllocResult.md) as the number of entries (eliminating the need to predetermine buffer size), and it is significantly more efficient when used with multi-processing.

You can limit this function's results to a region of the source image buffer using a region of interest (ROI) set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md).

## Parameters

### `SrcImageBufId` *(in, AIL_ID)*

Specifies the identifier of the source image for the operation. This parameter must be given the identifier of a 1-band buffer.

This image buffer can have an ROI set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md). The ROI must be defined in raster format ([`M_RASTER`](../../Reference/buf/MbufInquire.md) or [`M_VECTOR_AND_RASTER`](../../Reference/buf/MbufInquire.md)). An error is generated if the ROI is only in vector format ([`M_VECTOR`](../../Reference/buf/MbufInquire.md)).

### `EventResultImId` *(out, AIL_ID)*

Specifies the identifier of the buffer in which to store the event results. This parameter must be given the identifier of an image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with an [`M_EVENT_LIST`](../../Reference/im/MimAllocResult.md), or [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) type.

For image processing result buffers allocated with the [`M_EVENT_LIST`](../../Reference/im/MimAllocResult.md) type, the buffer must have enough entries to hold the expected number of events. If the number of pixels found is less than the number of event result buffer entries, the remaining result buffer entries are set to **M_INVALID**. If the number of events is greater than the number of allocated result buffer entries, the operation stops once the buffer is full and the remaining events are discarded; when using multi-processing, the events kept might not be the first events in the source image, and results might vary from one run to another. To determine the number of events so that you can allocate an appropriate result buffer, call [`MimLocateEvent`](../../Reference/im/MimLocateEvent.md) with [`EventResultImId`](../../Reference/im/MimLocateEvent.md) set to `M_NULL`. The returned value is the number of pixels that satisfy the condition. Use this value to allocate a result buffer of the correct size. You then call this function a second time, specifying a result buffer with the correct size.

For image processing result buffers allocated with the [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) type, the buffer automatically adjusts its size to fit the number of events found. However, if a maximum number of entries was specified at allocation (that is, the [`NbEntries`](../../Reference/im/MimAllocResult.md) parameter of [`MimAllocResult`](../../Reference/im/MimAllocResult.md) was not set to [`M_DEFAULT`](../../Reference/im/MimAllocResult.md)), the operation stops once this maximum is reached and the remaining events are discarded; when using multi-processing, the events kept might not be the first events in the source image, and results might vary from one run to another.

### `Condition` *(in, AIL_INT64)*

Specifies the condition under which pixel values are considered an event. This parameter must be set to one of the values below.

*For conditions that use two limits*

For conditions that use two limits, set the [`Condition`](../../Reference/im/MimLocateEvent.md) parameter to one of the values below.

| Value | Description |
| --- | --- |
| `M_IN_RANGE` | Specifies that pixels with values between [`CondLow`](../../Reference/im/MimLocateEvent.md) and [`CondHigh`](../../Reference/im/MimLocateEvent.md), inclusive, are considered events. |
| `M_OUT_RANGE` | Specifies that pixels with values less than [`CondLow`](../../Reference/im/MimLocateEvent.md), or greater than [`CondHigh`](../../Reference/im/MimLocateEvent.md), are considered events. |

*For conditions that use one limit*

For conditions that use one limit, set the [`Condition`](../../Reference/im/MimLocateEvent.md) parameter to one of the values below.

| Value | Description |
| --- | --- |
| `M_EQUAL` | Specifies that only pixels with values equal to [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |
| `M_GREATER` | Specifies that only pixels with values greater than [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |
| `M_GREATER_OR_EQUAL` | Specifies that only pixels with values greater than or equal to the [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |
| `M_LESS` | Specifies that only pixels with values less than [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |
| `M_LESS_OR_EQUAL` | Specifies that only pixels with values less than or equal to [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |
| `M_NOT_EQUAL` | Specifies that only pixels with values not equal to [`CondLow`](../../Reference/im/MimLocateEvent.md) will be considered an event. |

*For conditions that use no limit*

For conditions that use no limit, set the [`Condition`](../../Reference/im/MimLocateEvent.md) parameter to one of the values below.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies that all pixels satisfying the local maxima or local minima condition will be considered an event. If you do not specify a local maxima or local minima condition, [`M_ALL`](../../Reference/im/MimLocateEvent.md) results in the coordinates and value of all the source pixels. |
| `M_MAX_VALUE` | Specifies that only pixels with the maximum value will be considered an event.<br/>This condition can only be used with a [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) result buffer. |
| `M_MIN_VALUE` | Specifies that only pixels with the minimum value will be considered an event.<br/>This condition can only be used with a [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md) result buffer. |

*For specifying a local maxima or local minima as part of the condition*

> **Usage:** You can add one of the following values to the above-mentioned values to specify a local maxima or local minima as part of the condition under which pixel values are considered an event.

The local maxima or local minima condition only applies to pixels that meet the initial condition (for example, [`M_IN_RANGE`](../../Reference/im/MimLocateEvent.md)).

| Value | Description |
| --- | --- |
| `M_LOCAL_MAX_NOT_STRICT` | Specifies that within a 3x3 neighborhood of a pixel, the pixel must be equal to or greater than all of its neighbors for it to be considered an event.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| =&lt; \| =&lt; \| =&lt; \|<br/>\| =&lt; \| X \| =&lt; \|<br/>\| =&lt; \| =&lt; \| =&lt; \|<br/>The following is an example that shows a pixel, at the center of its 3x3 neighborhood, that satisfies the [`M_LOCAL_MAX_NOT_STRICT`](../../Reference/im/MimLocateEvent.md) condition.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| 5 \| 5 \| 5 \|<br/>\| 5 \| 5 \| 5 \|<br/>\| 5 \| 5 \| 5 \| |
| `M_LOCAL_MAX_STRICT_MEDIUM` | Specifies that within a 3x3 neighborhood of a pixel, the pixel must be equal to or greater than all of its neighbors, and it must also be greater than the pixels on its left and the pixel below, for it to be considered an event.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| &lt; \| =&lt; \| =&lt; \|<br/>\| &lt; \| X \| =&lt; \|<br/>\| &lt; \| &lt; \| =&lt; \|<br/>The following is an example that shows a pixel, at the center of its 3x3 neighborhood, that satisfies the [`M_LOCAL_MAX_STRICT_MEDIUM`](../../Reference/im/MimLocateEvent.md) condition.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| 4 \| 5 \| 5 \|<br/>\| 4 \| 5 \| 5 \|<br/>\| 4 \| 4 \| 5 \| |
| `M_LOCAL_MIN_NOT_STRICT` | Specifies that within a 3x3 neighborhood of a pixel, the pixel must be equal to or less than all of its neighbors for it to be considered an event.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| => \| => \| => \|<br/>\| => \| X \| => \|<br/>\| => \| => \| => \|<br/>The following is an example that shows a pixel, at the center of its 3x3 neighborhood, that satisfies the [`M_LOCAL_MIN_NOT_STRICT`](../../Reference/im/MimLocateEvent.md) condition.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| 4 \| 4 \| 4 \|<br/>\| 4 \| 4 \| 4 \|<br/>\| 4 \| 4 \| 4 \| |
| `M_LOCAL_MIN_STRICT_MEDIUM` | Specifies that within a 3x3 neighborhood of a pixel, the pixel must be equal to or less than all of its neighbors, and it must also be less than the pixels on its left and the pixel below, for it to be considered an event.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| > \| => \| => \|<br/>\| > \| X \| => \|<br/>\| > \| > \| => \|<br/>The following is an example that shows a pixel, at the center of its 3x3 neighborhood, that satisfies the [`M_LOCAL_MIN_STRICT_MEDIUM`](../../Reference/im/MimLocateEvent.md) condition.<br/>\|   \|   \|   \|<br/>\| --- \| --- \| --- \|<br/>\| 5 \| 4 \| 4 \|<br/>\| 5 \| 4 \| 4 \|<br/>\| 5 \| 5 \| 4 \| |

### `CondLow` *(in, AIL_DOUBLE)*

Specifies the lower limit of the selected condition.

*For specifying the lower limit*

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that no lower limit is required. This setting should be selected for conditions that use [`M_ALL`](../../Reference/im/MimLocateEvent.md). |
| `Value` | Specifies the lower limit. |

### `CondHigh` *(in, AIL_DOUBLE)*

Specifies the upper limit of the selected condition.

*For specifying the upper limit*

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that no upper limit is required. This setting should be selected for conditions that use one limit or [`M_ALL`](../../Reference/im/MimLocateEvent.md). |
| `Value` | Specifies the upper limit. |

## Return Value

**Type:** `AIL_INT`

If [`EventResultImId`](../../Reference/im/MimLocateEvent.md) is `M_NULL`, the returned value is the number of pixels that satisfy the specified condition in the specified source image. If [`EventResultImId`](../../Reference/im/MimLocateEvent.md) is not `M_NULL`, the returned value is `M_INVALID`. In that case, use either [`MimGetResult`](../../Reference/im/MimGetResult.md) or [`MimGetResult1d`](../../Reference/im/MimGetResult1d.md), with [`M_NB_EVENT`](../../Reference/im/MimGetResult.md) as the result type, to retrieve the number of pixels that satisfy the specified condition.
