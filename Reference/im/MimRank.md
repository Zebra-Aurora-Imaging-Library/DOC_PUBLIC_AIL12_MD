---
doctype: Reference
module: im
function: MimRank
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimRank"
json_schema: 1
---

# MimRank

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

> Perform a rank filter on the pixels in an image or depth map container.

## Syntax

```c
void MimRank(
    AIL_ID    SrcContainerOrImageBufId,  //in
    AIL_ID    DstContainerOrImageBufId,  //out
    AIL_ID    StructElemBufId,           //in
    AIL_INT   Rank,                      //in
    AIL_INT64 ProcMode                   //in
)
```

## Description

This function performs a rank filter operation on the specified source buffer. It replaces each pixel with the pixel in its neighborhood whose value is the specified _rankth_ value relative to others. It uses the specified structuring element as a mask. This mask determines the neighborhood size and which pixels in the neighborhood to ignore.

If the source is a depth map container, it is recommended to use [`M_PERCENTILE_VALUE`](../../Reference/im/MimRank.md) since the number of valid source pixels in the neighborhood can vary.

## Parameters

### `SrcContainerOrImageBufId` *(in, AIL_ID)*

Specifies the identifier of the source image buffer or depth map container.

*For specifying the source image buffer or depth map container identifier*

| Value | Description |
| --- | --- |
| `Source depth map container identifier` | Specifies the identifier of the source depth map container.<br/>The depth map container must have been previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md) with [`M_PROC`](../../Reference/buf/MbufAllocContainer.md), and must store data in a 3D-processable depth map format (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE_DEPTH_MAP`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_TRUE`](../../Reference/buf/MbufInquireContainer.md)).<br/>The container must not have a region component. Using a container with a region component will cause an error. |
| `Source image buffer identifier` | Specifies the identifier of the source image buffer.<br/>The image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error. |

### `DstContainerOrImageBufId` *(out, AIL_ID)*

Specifies the identifier of the destination buffer in which to put the result of the operation. If [`SrcContainerOrImageBufId`](../../Reference/im/MimRank.md) is an image buffer, this parameter must be given an image buffer identifier. If [`SrcContainerOrImageBufId`](../../Reference/im/MimRank.md) is a depth map container, this parameter must be given the identifier of a depth map image buffer or depth map container.

*For specifying the destination image buffer, depth map image buffer, or depth map container identifier*

| Value | Description |
| --- | --- |
| `Destination depth map container identifier` | Specifies the identifier of the destination depth map container.<br/>The depth map container must have been previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md) with [`M_PROC`](../../Reference/buf/MbufAllocContainer.md), must store data in a 3D-processable depth map format (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE_DEPTH_MAP`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_TRUE`](../../Reference/buf/MbufInquireContainer.md)), and must not be a child container. |
| `Destination depth map image buffer identifier` | Specifies the identifier of the destination depth map image buffer.<br/>The depth map image buffer must be a 1-band, 8-bit, 16-bit, or 32-bit unsigned image buffer with the same dimensions ([`SizeX`](../../Reference/buf/MbufAlloc2d.md) and [`SizeY`](../../Reference/buf/MbufAlloc2d.md)) as the source depth map container's range component. It must be 3D-corrected (that is, if you call [`McalInquire`](../../Reference/cal/McalInquire.md) with [`M_DEPTH_MAP`](../../Reference/cal/McalInquire.md), the function returns [`M_TRUE`](../../Reference/cal/McalInquire.md)), and must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error. |
| `Destination image buffer identifier` | Specifies the identifier of the destination image buffer.<br/>This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error. |

### `StructElemBufId` *(in, AIL_ID)*

Specifies the identifier of the structuring element buffer to use as a mask. You can either define a custom structuring element as a mask or use a predefined mask buffer.

*For the structuring element buffer*

| Value | Description |
| --- | --- |
| `M_3X3_CROSS` | Applies a cross (+) mask and sets the neighborhood size to 3x3 pixels. In this case, there are 5 valid neighborhood pixels; the cross mask makes the function ignore the pixels located at the four corners of the neighborhood. |
| `M_3X3_RECT` | Applies no mask and sets the neighborhood size to 3x3 pixels. In this case, there are 9 valid neighborhood pixels. |
| `M_5X5_RECT` | Applies no mask and sets the neighborhood size to 5x5 pixels. In this case, there are 25 valid neighborhood pixels. |
| `Structuring element buffer identifier` | Applies a mask specified by the custom structuring element, having been previously allocated with [`MbufAlloc...`](../../Reference/buf/MbufAlloc1d.md) with an [`M_STRUCT_ELEMENT`](../../Reference/buf/MbufAlloc2d.md) attribute. This structuring element is to be loaded with structuring-element values, using [`MbufPut`](../../Reference/buf/MbufPut.md). The structuring element buffer dimensions are used as the neighborhood size. Values in the structuring element set to **M_DONT_CARE** represent neighborhood pixels not to be considered in the ranking operation. All other values in the structuring element must be set to 1, representing neighborhood pixels to be considered in the ranking operation. |

*For specifying the overscan setting*

> **Usage:** You can add one of the following values to the above-mentioned values to specify the overscan settings to use for the operation.

| Value | Description |
| --- | --- |
| `M_OVERSCAN_DISABLE` | Specifies to disable overscanning for this operation. You should disable overscanning to accelerate the operation for applications in which the overscan data is not important in the resulting buffer. |
| `M_OVERSCAN_ENABLE` *(default)* | Specifies to enable overscanning for this operation. The overscan uses pixels from the ancestor of the source buffer. If the source buffer is not a child buffer, or if the point falls outside the ancestor buffer, a mirror type overscan is used. A mirror overscan specifies that the overscan pixels will be a mirror copy of the source buffer's border pixels. |
| `M_OVERSCAN_FAST` | Specifies that Aurora Imaging Library will automatically select the overscan that optimizes speed, according to the specified operation and the target system. The overscan could be hardware-specific thereby having a different behavior than the other supported overscan modes.<br/>Note that when using [`M_OVERSCAN_FAST`](../../Reference/im/MimWarp.md), the destination pixels in the overscan area are undefined. The pixels can therefore contain different values from one function call to the next, even if the function's parameter values are the same. |

### `Rank` *(in, AIL_INT)*

Specifies which of the pixel values to select after valid neighborhood values are sorted in increasing order; valid neighborhood pixel values are those that are not masked-out.

*For specifying which pixel to select*

| Value | Description |
| --- | --- |
| `M_MEDIAN` | Specifies that [`MimRank`](../../Reference/im/MimRank.md) performs a median filter (that is, each pixel is replaced with the median neighborhood value). |
| `0 <= Value <= 100` | Specifies the rank as a percentile of the valid pixels in the neighborhood. This value is used when [`M_PERCENTILE_VALUE`](../../Reference/im/MimRank.md) is added to [`ProcMode`](../../Reference/im/MimRank.md). |
| `0 < Value <= number of valid neighborhood pixels` | Specifies the rank of the pixel value to select. If the number of valid pixels is less than the given rank, the number of valid pixels is used as the rank. |

### `ProcMode` *(in, AIL_INT64)*

Specifies the processing mode to use. This parameter can be set to one of the following:

*For specifying the processing mode to use*

| Value | Description |
| --- | --- |
| `M_BINARY` | Treats non-zero pixels as ones (1) during processing. The resulting non-zero pixels will have all bits set to one. |
| `M_GRAYSCALE` | Uses the source buffer's gray values for processing. The resulting buffer will also contain gray values. Performance between this and [`M_GRAYSCALE_BIG_STRUCT_ELEMENT`](../../Reference/im/MimRank.md) should be analyzed on your own applications. |
| `M_GRAYSCALE_BIG_STRUCT_ELEMENT` | Uses the source buffer's gray values for processing. The resulting buffer will also contain gray values. This processing mode is specially designed for large structuring elements. Performance between this and [`M_GRAYSCALE`](../../Reference/im/MimRank.md) should be analyzed on your own applications and system. The performance can vary according to buffer type, structuring element content, and system. |

*For specifying the ProcMode setting*

> **Usage:** You can add the following value to the above-mentioned values to specify the ProcMode settings to use for the operation.

| Value | Description |
| --- | --- |
| `M_PERCENTILE_VALUE` | Specifies that the rank is specified as a percentile of the valid pixels in the neighborhood. When using this combination value, the [`Rank`](../../Reference/im/MimRank.md) parameter must be set to a value between 0 and 100, inclusive. |
