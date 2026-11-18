---
doctype: Reference
module: cal
function: McalTransformCoordinateList
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalTransformCoordinateList"
json_schema: 1
---

# McalTransformCoordinateList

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

> Convert a list of coordinates between their world and pixel values.

## Syntax

```c
void McalTransformCoordinateList(
    AIL_ID             CalibrationOrImageId,  //in
    AIL_INT64          TransformType,         //in
    AIL_INT            NumPoints,             //in
    const AIL_DOUBLE * SrcCoordXArrayPtr,     //in
    const AIL_DOUBLE * SrcCoordYArrayPtr,     //in
    AIL_DOUBLE *       DstCoordXArrayPtr,     //out
    AIL_DOUBLE *       DstCoordYArrayPtr      //out
)
```

## Description

This function converts a list of coordinates from their pixel value to their world value (or vice versa). The conversion can be performed according to a camera calibration context, calibrated image, or corrected image.

> **Note:** Note that, if you changed the origin and/or orientation of the relative coordinate system (using [`McalRelativeOrigin`](../../Reference/cal/McalRelativeOrigin.md) or [`McalSetCoordinateSystem`](../../Reference/cal/McalSetCoordinateSystem.md)), world coordinates will be returned, or assumed to be given, with respect to this relative coordinate system.

This function converts the coordinates of a point by making a line connecting the center of the camera's lens with the point provided, and then finding the intersection of that line with the required plane. To convert an image pixel to a world point, this function defines a line connecting the center of the camera's lens with the image plane, and then returns the intersection of this line with the world plane.

*[Image: cal_transform_coordinate.png]*

However, if the image plane is not parallel to the relative coordinate system, due to the camera setup or a displacement of the relative coordinate system, not every point in the image plane will have a valid real-world equivalent. Three types of intersections can occur when transforming from the image plane to the world plane. If the specified point in the image plane corresponds to a point in front of the camera and in the relative coordinate system, that point in the relative coordinate system is returned. However, if the line traced through the specified point in the image plane does not intersect the XY (Z=0) plane of the relative coordinate system, **M_INVALID_POINT** is returned since there is no intersection. If the line's intersection with the XY (Z=0) plane of the relative coordinate system is behind the camera, then the mathematically computed value is returned, even though it is not the correct world location of the point specified in the image.

*[Image: cal_transform_coordinate_pixel_to_world.png]*

However, using [`M_NO_POINTS_BEHIND_CAMERA`](../../Reference/cal/McalTransformCoordinateList.md) returns **M_INVALID_POINT** if the returned point is behind the camera.

## Parameters

### `CalibrationOrImageId` *(in, AIL_ID)*

Specifies the identifier of the camera calibration context, calibrated image, or corrected image. When an identifier of an image buffer is specified, the transformation uses the camera calibration information associated with this image. The image buffer must be a 1- or 3-band buffer.

> **Note:** If you are transforming coordinates obtained from an image, pass the identifier of that image. For example, for coordinates originating from a child buffer, pass the child buffer's identifier.

### `TransformType` *(in, AIL_INT64)*

Specifies whether to perform a pixel-to-world or world-to-pixel conversion. This parameter must be set to one of the following values:

*For specifying pixel-to-world or world-to-pixel*

| Value | Description |
| --- | --- |
| `M_PIXEL_TO_WORLD` | Converts from pixel to world. |
| `M_WORLD_TO_PIXEL` | Converts from world to pixel. |

*For specifying coordinates are packed*

> **Usage:** You can add the following value to the above-mentioned values to specify coordinates are packed.

| Value | Description |
| --- | --- |
| `M_PACKED` | Specifies that the source coordinates are passed in a packed format and/or that the result coordinates should be returned in a packed format depending on what you pass to the [`SrcCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) and [`DstCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) parameters.<br/>If [`SrcCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is passed [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md), [`SrcCoordXArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is assumed to be a packed set of X- and Y-coordinates.<br/>If [`DstCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is passed [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md), [`DstCoordXArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is filled with a packed set of X- and Y-coordinates.<br/>If both [`SrcCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) and [`DstCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) are passed [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md), [`SrcCoordXArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is assumed to be a packed set of X- and Y-coordinates, and [`DstCoordXArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is filled with a packed set of X- and Y-coordinates. |

*For specifying to return invalid points*

> **Usage:** You can add one of the following values to the above-mentioned values to set the return values of invalid points.

| Value | Description |
| --- | --- |
| `M_NO_EXTRAPOLATED_POINTS` | Specifies that if a pixel involved in the transformation is not inside the calibrated region, **M_INVALID_POINT** will be returned, instead of a coordinate resulting from the extrapolation. The calibrated region is defined as the image region covered by the camera calibration grid. This can be displayed by calling [`McalDraw`](../../Reference/cal/McalDraw.md) with [`M_DRAW_VALID_REGION`](../../Reference/cal/McalDraw.md).<br/>> **Note:** This value only applies to piecewise linear camera calibrations ([`M_LINEAR_INTERPOLATION`](../../Reference/cal/McalAlloc.md)); if it is set and the image has any other type of camera calibration, it is ignored. |
| `M_NO_POINTS_BEHIND_CAMERA` | Specifies that **M_INVALID_POINT** is returned when a computed point is mathematically valid but physically impossible (behind the camera).<br/>> **Note:** If this value does not apply to the specified transformation type, then it is ignored. |

### `NumPoints` *(in, AIL_INT)*

Specifies the number of points in the coordinate list.

### `SrcCoordXArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`) (when [`SrcCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is not set to [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md))
- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: ((`NumPoints`) * 2) (when [`SrcCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is set to [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md))

Specifies the address of the array of the input X-coordinates.

### `SrcCoordYArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- `M_NULL`

Specifies the address of the array of the input Y-coordinates.

This parameter can be set to `M_NULL` when [`TransformType`](../../Reference/cal/McalTransformCoordinateList.md) is set to [`M_PACKED`](../../Reference/cal/McalTransformCoordinateList.md). See the description of [`M_PACKED`](../../Reference/cal/McalTransformCoordinateList.md) for more details.

### `DstCoordXArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`) (when [`DstCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is not set to [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md))
- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: ((`NumPoints`) * 2) (when [`DstCoordYArrayPtr`](../../Reference/cal/McalTransformCoordinateList.md) is set to [`M_NULL`](../../Reference/cal/McalTransformCoordinateList.md))

Specifies the address of the array in which to place the output X-coordinates.

If [`M_NO_POINTS_BEHIND_CAMERA`](../../Reference/cal/McalTransformCoordinateList.md) is used and one of the source points cannot be converted, the entry in the destination array corresponding to such point is set to **M_INVALID_POINT**.

### `DstCoordYArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- `M_NULL`

Specifies the address of the array in which to place the output Y-coordinates.

This parameter can be set to `M_NULL` when [`TransformType`](../../Reference/cal/McalTransformCoordinateList.md) is set to [`M_PACKED`](../../Reference/cal/McalTransformCoordinateList.md). See the description of [`M_PACKED`](../../Reference/cal/McalTransformCoordinateList.md) for more details.

If [`M_NO_POINTS_BEHIND_CAMERA`](../../Reference/cal/McalTransformCoordinateList.md) is used and one of the source points cannot be converted, the entry in the destination array corresponding to such point is set to **M_INVALID_POINT**.
