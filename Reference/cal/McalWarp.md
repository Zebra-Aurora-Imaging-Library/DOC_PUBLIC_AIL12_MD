---
doctype: Reference
module: cal
function: McalWarp
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalWarp"
json_schema: 1
---

# McalWarp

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

> Define the mapping characteristics of a camera calibration context according to an existing camera calibration context.

## Syntax

```c
void McalWarp(
    AIL_ID     SrcImageOrContextCalId,  //in
    AIL_ID     DstImageOrContextCalId,  //out
    AIL_ID     WarpParam1Id,            //in
    AIL_ID     WarpParam2Id,            //in
    AIL_DOUBLE OffsetX,                 //in
    AIL_DOUBLE OffsetY,                 //in
    AIL_DOUBLE SizeX,                   //in
    AIL_DOUBLE SizeY,                   //in
    AIL_INT    RowNumber,               //in
    AIL_INT    ColumnNumber,            //in
    AIL_INT64  TransformationType,      //in
    AIL_INT64  ControlFlag              //in
)
```

## Description

This function defines the mapping of a camera calibration context according to a previously configured camera calibration context. Note that the camera calibration mode of the destination camera calibration context need not necessarily be the same as the camera calibration mode of the source context. The resulting mapping will be an accurate approximation of the source mapping for the specified image or context. This can be used, for example, to approximate a complex camera calibration using a constant pixel size camera calibration, simplifying further calculations.

This function can also be used to generate a new context by warping a previously calibrated context. The resulting context can then be associated with the uncalibrated warped image. This can be used, for example, to calibrate an image that has been warped using [`MimWarp`](../../Reference/im/MimWarp.md). [`MimWarp`](../../Reference/im/MimWarp.md)returns an uncalibrated image which can then be associated (using [`McalAssociate`](../../Reference/cal/McalAssociate.md)) with the newly warped camera calibration context.

To define new mapping that will only apply to a specific region of an image, use the [`OffsetX`](../../Reference/cal/McalWarp.md), [`OffsetY`](../../Reference/cal/McalWarp.md), [`SizeX`](../../Reference/cal/McalWarp.md) and [`SizeY`](../../Reference/cal/McalWarp.md) parameters. The mapping of the new camera calibration context will apply only to this defined area. See the description of these parameters in the Parameters section located below for more information.

## Parameters

### `SrcImageOrContextCalId` *(in, AIL_ID)*

Specifies the identifier of the camera calibration context, calibrated image, or corrected image From which the source mapping is taken.

The image buffer must be a 1- or 3-band buffer.

Note that the underlying source camera calibration context must have been previously configured using a successful call to [`McalGrid`](../../Reference/cal/McalGrid.md),[`McalList`](../../Reference/cal/McalList.md),[`McalUniform`](../../Reference/cal/McalUniform.md), or[`McalWarp`](../../Reference/cal/McalWarp.md).

### `DstImageOrContextCalId` *(out, AIL_ID)*

Specifies the identifier of the destination camera calibration context or image buffer.

When the identifier of a destination camera calibration context is specified, the camera calibration context must have been allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_UNIFORM_TRANSFORMATION`](../../Reference/cal/McalAlloc.md), [`M_LINEAR_INTERPOLATION`](../../Reference/cal/McalAlloc.md), or [`M_PERSPECTIVE_TRANSFORMATION`](../../Reference/cal/McalAlloc.md), that is, the camera calibration mode of the context must be 2D.

When an identifier of an image buffer is specified, the default uniform camera calibration context ([`M_DEFAULT_UNIFORM_CALIBRATION`](../../Reference/cal/McalInquire.md)) will be associated to the image, and the [`M_UNIFORM_TRANSFORMATION`](../../Reference/cal/McalAlloc.md) camera calibration mode will be assumed. Any current camera calibration context associated to the image is ignored. The image buffer must be a 1- or 3-band buffer.

If the operation fails, the image will be uncalibrated. In-place processing is supported, that is, [`DstImageOrContextCalId`](../../Reference/cal/McalWarp.md) can be the same identifier as [`SrcImageOrContextCalId`](../../Reference/cal/McalWarp.md).

### `WarpParam1Id` *(in, AIL_ID)*

Specifies the buffer containing the matrix of coefficients or the LUT buffer from which source X-coordinates are determined.

If specifying a matrix of coefficients, the buffer must be a single-band, 32-bit floating-point buffer that has an [`M_ARRAY`](../../Reference/buf/MbufAlloc2d.md) attribute and that has dimensions 3x2 or 3x3.

If specifying a LUT buffer, then the buffer must be a signed 16- or 32-bit integer buffer and have an [`M_LUT`](../../Reference/buf/MbufAlloc2d.md) attribute.

If no warping of the source camera calibration context is required, set [`WarpParam1Id`](../../Reference/cal/McalWarp.md) to `M_NULL`.

Please refer to [`MimWarp`](../../Reference/im/MimWarp.md) for more information on this parameter.

### `WarpParam2Id` *(in, AIL_ID)*

Specifies the LUT buffer from which source Y-coordinates are determined.

This buffer must be a single-band, signed 16- or 32-bit integer buffer and have an [`M_LUT`](../../Reference/buf/MbufAlloc2d.md) attribute. The buffer must also have the same type and dimensions as [`WarpParam1Id`](../../Reference/cal/McalWarp.md).

If no warping is applied to the source camera calibration context, or if you are not using LUTs to perform the warping, set [`WarpParam2Id`](../../Reference/cal/McalWarp.md) to `M_NULL`.

Please refer to [`MimWarp`](../../Reference/im/MimWarp.md) for more information on this parameter.

### `OffsetX` *(in, AIL_DOUBLE)*

Specifies the X pixel coordinate of the top-left calibration point.

If the camera calibration context has been warped, then it refers to the coordinate in the newly warped object.

### `OffsetY` *(in, AIL_DOUBLE)*

Specifies the Y pixel coordinate of the top-left calibration point.

If the camera calibration context has been warped, then it refers to the coordinate in the newly warped object.

### `SizeX` *(in, AIL_DOUBLE)*

Specifies the width of the grid of calibration points, in pixels.

SizeX must be set to a value > 1.0.

However, if [`TransformationType`](../../Reference/cal/McalWarp.md) is set to [`M_WARP_LUT`](../../Reference/cal/McalWarp.md), [`SizeX`](../../Reference/cal/McalWarp.md) can be set to `M_NULL` to indicate that the width specified by the LUTs should be used. In this case, [`OffsetX`](../../Reference/cal/McalWarp.md), [`OffsetY`](../../Reference/cal/McalWarp.md), [`SizeX`](../../Reference/cal/McalWarp.md) and [`SizeY`](../../Reference/cal/McalWarp.md) must all be set to [`M_NULL`](../../Reference/cal/McalWarp.md).

### `SizeY` *(in, AIL_DOUBLE)*

Specifies the height of the grid of calibration points, in pixels.

SizeY must be set to a value > 1.0.

However, if [`TransformationType`](../../Reference/cal/McalWarp.md) is set to [`M_WARP_LUT`](../../Reference/cal/McalWarp.md), [`SizeY`](../../Reference/cal/McalWarp.md) can be set to `M_NULL` to indicate that the width specified be the LUTs should be used. In this case, [`OffsetX`](../../Reference/cal/McalWarp.md), [`OffsetY`](../../Reference/cal/McalWarp.md), [`SizeX`](../../Reference/cal/McalWarp.md) and [`SizeY`](../../Reference/cal/McalWarp.md) must all be set to [`M_NULL`](../../Reference/cal/McalWarp.md).

### `RowNumber` *(in, AIL_INT)*

Specifies the number of rows of calibration points to be used for camera calibration.

Depending on the camera calibration mode of the destination camera calibration context or image, the operation requires that enough calibration points be present. For camera calibration contexts allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_UNIFORM_TRANSFORMATION`](../../Reference/cal/McalAlloc.md) and [`M_LINEAR_INTERPOLATION`](../../Reference/cal/McalAlloc.md) camera calibration modes, the minimum number of calibration points required is 3. For the [`M_PERSPECTIVE_TRANSFORMATION`](../../Reference/cal/McalAlloc.md) camera calibration mode, the minimum number of calibration points required is 4. Accuracy increases with the number of points.

*For specifying the number of rows:*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value; the default value is 15. |
| `Value >= 2` | Specifies the number of rows of calibration points to be used for camera calibration. |

### `ColumnNumber` *(in, AIL_INT)*

Specifies the number of columns of calibration points to be used for camera calibration.

Depending on the camera calibration mode of the destination camera calibration context or image, the operation requires that enough calibration points be present. For camera calibration contexts allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_UNIFORM_TRANSFORMATION`](../../Reference/cal/McalAlloc.md) and [`M_LINEAR_INTERPOLATION`](../../Reference/cal/McalAlloc.md) camera calibration modes, the minimum number of calibration points required is 3. For the [`M_PERSPECTIVE_TRANSFORMATION`](../../Reference/cal/McalAlloc.md) camera calibration mode, the minimum number of calibration points required is 4. Accuracy increases with the number of points.

*For specifying the number of columns:*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value; the default value is 15. |
| `Value >= 2` | Specifies the number of columns of calibration points to be used for camera calibration. |

### `TransformationType` *(in, AIL_INT64)*

Specifies the type of transformation. This parameter must be set to one of the following values.

*For specifying the type of transformation:*

| Value | Description |
| --- | --- |
| `M_IDENTITY` | No transformation is performed. This is used when [`McalWarp`](../../Reference/cal/McalWarp.md) approximates a new camera calibration context based on a source camera calibration context. In such cases, [`WarpParam1Id`](../../Reference/cal/McalWarp.md) and [`WarpParam2Id`](../../Reference/cal/McalWarp.md) must be set to [`M_NULL`](../../Reference/cal/McalWarp.md). |
| `M_WARP_LUT` | Performs the warping through LUTs. In such cases, [`WarpParam1Id`](../../Reference/cal/McalWarp.md) and [`WarpParam2Id`](../../Reference/cal/McalWarp.md) must be buffers allocated with the [`M_LUT`](../../Reference/buf/MbufAlloc2d.md) attribute. |
| `M_WARP_POLYNOMIAL` | Performs the warping using a 3x3 coefficient matrix. This includes first-order polynomial warping or perspective polynomial warping. In such cases, [`WarpParam1Id`](../../Reference/cal/McalWarp.md) must indicate a buffer having the [`M_ARRAY`](../../Reference/buf/MbufAlloc2d.md) attribute and [`WarpParam2Id`](../../Reference/cal/McalWarp.md) must be set to[`M_NULL`](../../Reference/cal/McalWarp.md). |

*For specifying fractional bits*

> **Usage:** You can add the following value to the above-mentioned value to specify the number of fractional bits in the coordinates of the source point.

| Value | Description |
| --- | --- |
| `M_FIXED_POINT + n` | Specifies the number of fractional bits for source coordinates. To do so, add the define [`M_FIXED_POINT + n`](../../Reference/cal/McalWarp.md) to [`M_WARP_LUT`](../../Reference/cal/McalWarp.md) where _n_ >= 0. If nothing is added to [`M_WARP_LUT`](../../Reference/cal/McalWarp.md), it is assumed that there are no fractional bits in the coordinates of the source point. |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
