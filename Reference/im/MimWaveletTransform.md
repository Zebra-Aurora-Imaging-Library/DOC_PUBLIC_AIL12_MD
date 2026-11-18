---
doctype: Reference
module: im
function: MimWaveletTransform
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimWaveletTransform"
json_schema: 1
---

# MimWaveletTransform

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

> Perform a wavelet transformation.

## Syntax

```c
void MimWaveletTransform(
    AIL_ID    WaveletContextImId,              //in
    AIL_ID    SrcImageBufOrWaveletResultImId,  //in
    AIL_ID    DstImageBufOrWaveletResultImId,  //out
    AIL_INT64 TransformType,                   //in
    AIL_INT   Level,                           //in
    AIL_INT64 ControlFlag                      //in
)
```

## Description

This function performs a forward or reverse wavelet transformation using the specified source buffer and places the results in the specified destination buffer. The source and destination can be an image or wavelet result.

This function supports in-place processing; you can specify the identifier of the same buffer for the source and the destination.

Wavelets refer to mathematical algorithms that process data in both the space and frequency domain, offering a compromise between each. By using wavelets, [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) results can therefore represent space and frequency. This makes [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) especially effective at filtering images. It is typically useful for signal coding, signal denoising, data compression, and pattern recognition.

To specify wavelet controls that can affect [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) results, use [`MimControl`](../../Reference/im/MimControl.md). To perform drawing operations with this function's results, use [`MimDraw`](../../Reference/im/MimDraw.md).

To retrieve information about a specific wavelet result, use [`MimGetResultSingle`](../../Reference/im/MimGetResultSingle.md). A specific wavelet result refers to a transformed rendition of the source, based on either a wavelet coefficient (diagonal, horizontal, or vertical) at a specific level, or on an approximation of the wavelet transformation. For general types of wavelet results, such as the actual number of transformation levels used, call [`MimGetResult`](../../Reference/im/MimGetResult.md).

## Parameters

### `WaveletContextImId` *(in, AIL_ID)*

Specifies the identifier of a wavelet image processing context. The context must have been allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md) or [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md).

The context indicates the filter and mode that this function uses to perform its transformation. For an [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md) context type, you can set a predefined type of wavelet filter, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WAVELET_TYPE`](../../Reference/im/MimControl.md). The default is a Haar wavelet filter type. For an [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md) context type, you must specify custom wavelet filters, using [`MimWaveletSetFilter`](../../Reference/im/MimWaveletSetFilter.md). For either type of context, the default transformation mode is dyadic. To change this (for example, to specify undecimated), use the [`M_TRANSFORMATION_MODE`](../../Reference/im/MimControl.md)control.

To inquire about the information in a wavelet image processing context, call [`MimInquire`](../../Reference/im/MimInquire.md). For example, you can retrieve the identifier of the internal buffer containing the wavelet filter values ([`M_FILTER_..._ID`](../../Reference/im/MimInquire.md)).

### `SrcImageBufOrWaveletResultImId` *(in, AIL_ID)*

Specifies the identifier of the source with which to perform the wavelet transformation. The identifier must be for an image buffer or a wavelet image processing result buffer. The image buffer can be of any type. The wavelet result buffer must have been allocated on the required system using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_WAVELET_TRANSFORM_RESULT`](../../Reference/im/MimAllocResult.md). It must hold [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) results.

If the source is an image buffer, the destination must be a wavelet result buffer. If the source is wavelet result buffer, the destination can be an image or a wavelet result buffer.

If you specify an image buffer, there must not be a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `DstImageBufOrWaveletResultImId` *(out, AIL_ID)*

Specifies the identifier of the destination in which to write the result of the wavelet transformation. The identifier must be for an image buffer or a wavelet image processing result buffer. The image buffer can be of any type. The wavelet result buffer must have been allocated on the required system using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_WAVELET_TRANSFORM_RESULT`](../../Reference/im/MimAllocResult.md).

If the destination is an image buffer, the source must be a wavelet result buffer. If the destination is a wavelet result buffer, the source can be an image or a wavelet result buffer.

If you specify an image buffer, there must not be a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `TransformType` *(in, AIL_INT64)*

Specifies the type of wavelet transformation to perform.

*For specifying the wavelet transformation type*

Set this parameter to one of the following:

| Value | Description |
| --- | --- |
| `M_FORWARD` | Specifies a forward wavelet transformation. This decomposes the source according to the number of levels established. The source can be an image or result. The destination must be a result. |
| `M_REVERSE` | Specifies a reverse wavelet transformation. This recomposes the source according to the number of levels established. The source must be a result. The destination can be an image or a result. |

### `Level` *(in, AIL_INT)*

Specifies the number of transformation levels with which to calculate results. Results are written in the specified destination buffer. The level applies to either an [`M_FORWARD`](../../Reference/im/MimWaveletTransform.md) or [`M_REVERSE`](../../Reference/im/MimWaveletTransform.md) transformation.

*For specifying the transformation level*

Set this parameter to one of the following:

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies a level of 0. Only supported when using [`M_REVERSE`](../../Reference/im/MimWaveletTransform.md) and the destination is an image. In any other case, [`M_DEFAULT`](../../Reference/im/MimWaveletTransform.md)(or 0) causes an error. |
| `Value >= 0` | Specifies the transformation level. Values depend on the transformation, the source, and the destination.<br/>With [`M_FORWARD`](../../Reference/im/MimWaveletTransform.md), the source can be an image or result; the destination must be a result. In all cases, the level must be greater than 0 and less than or equal to the maximum level. If the source is a result, the level must also be greater than the level in the source. If the specified level exceeds the maximum level, Aurora Imaging Library uses the maximum level instead. Aurora Imaging Library establishes the maximum level to be the point at which transformations at subsequent levels do not provide relevant data. This depends on the source and the wavelet image processing context.<br/>With [`M_REVERSE`](../../Reference/im/MimWaveletTransform.md), the source must be a result; the destination can be a result or an image. If the destination is a result, the level must be greater than 0 and less than the level in the source. If the specified level exceeds the level in the source (maximum level), Aurora Imaging Library uses the level in the source instead. If the destination is an image, the level must be 0 (or [`M_DEFAULT`](../../Reference/im/MimWaveletTransform.md)). Setting the level to 0 (or [`M_DEFAULT`](../../Reference/im/MimWaveletTransform.md)) when the destination is a result causes an error.<br/>To determine the level in the source result, use it with [`MimGetResult`](../../Reference/im/MimGetResult.md) and [`M_NUMBER_OF_LEVELS`](../../Reference/im/MimGetResult.md). To determine the level in the destination result, use it with [`M_NUMBER_OF_LEVELS`](../../Reference/im/MimGetResult.md). |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
