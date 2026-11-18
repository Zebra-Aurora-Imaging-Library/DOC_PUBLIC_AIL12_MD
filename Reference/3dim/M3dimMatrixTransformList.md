---
doctype: Reference
module: 3dim
function: M3dimMatrixTransformList
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dim / M3dimMatrixTransformList"
json_schema: 1
---

# M3dimMatrixTransformList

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

> Transform a list of 3D coordinates using the specified transformation matrix, and store the resulting coordinates in the specified destination arrays.

## Syntax

```c
void M3dimMatrixTransformList(
    AIL_ID             Matrix3dgeoId,      //in
    AIL_INT            NumPoints,          //in
    const AIL_DOUBLE * SrcCoordXArrayPtr,  //in
    const AIL_DOUBLE * SrcCoordYArrayPtr,  //in
    const AIL_DOUBLE * SrcCoordZArrayPtr,  //in
    AIL_DOUBLE *       DstCoordXArrayPtr,  //out
    AIL_DOUBLE *       DstCoordYArrayPtr,  //out
    AIL_DOUBLE *       DstCoordZArrayPtr,  //out
    AIL_INT64          ControlFlag         //in
)
```

## Description

This function transforms a list of 3D coordinates using the specified transformation matrix, and stores the resulting coordinates in the specified destination arrays.

## Parameters

### `Matrix3dgeoId` *(in, AIL_ID)*

Specifies the identifier of the transformation matrix object. The transformation matrix object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md). The transformation matrix must be any valid affine transformation matrix, where the last row is (0,0,0,1). That is, if you call [`M3dgeoInquire`](../../Reference/3dgeo/M3dgeoInquire.md) with [`M_AFFINE`](../../Reference/3dgeo/M3dgeoInquire.md), the function returns [`M_TRUE`](../../Reference/3dgeo/M3dgeoInquire.md).

### `NumPoints` *(in, AIL_INT)*

Specifies the number of points in the arrays.

### `SrcCoordXArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a constant `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array that contains the source X-coordinates, or when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md), the address of the array that contains a packed set of source X-, Y-, and Z-coordinates.

### `SrcCoordYArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a constant `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array that contains the source Y-coordinates.

This parameter can be set to `M_NULL` when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md). See the description of [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) for more details.

### `SrcCoordZArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a constant `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array that contains the source Z-coordinates.

This parameter can be set to `M_NULL` when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md). See the description of [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) for more details.

### `DstCoordXArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array in which to store the destination X-coordinates, or when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md), the address of the array in which to store a packed set of destination X-, Y-, and Z-coordinates.

### `DstCoordYArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array in which to store the destination Y-coordinates.

This parameter can be set to `M_NULL` when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md). See the description of [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) for more details.

### `DstCoordZArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoints`)

Specifies the address of the array in which to store the destination Z-coordinates.

This parameter can be set to `M_NULL` when [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md). See the description of [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) for more details.

### `ControlFlag` *(in, AIL_INT64)*

Specifies whether source or destination points are passed and/or returned in a packed format, or specifies to apply only rotation and scale transformations.

> **Note:** Note that you can combine [`M_ROTATION_AND_SCALE`](../../Reference/3dim/M3dimMatrixTransformList.md) with [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) or [`M_PLANAR`](../../Reference/3dim/M3dimMatrixTransformList.md) (that is, you can set the [`ControlFlag`](../../Reference/3dim/M3dimMatrixTransformList.md) parameter to [`M_ROTATION_AND_SCALE`](../../Reference/3dim/M3dimMatrixTransformList.md) + [`M_PACKED`](../../Reference/3dim/M3dimMatrixTransformList.md) or [`M_ROTATION_AND_SCALE`](../../Reference/3dim/M3dimMatrixTransformList.md) + [`M_PLANAR`](../../Reference/3dim/M3dimMatrixTransformList.md)).

*For specifying the control flag*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_PLANAR` |
| `M_PACKED` | Specifies that the source points are passed in a packed format and/or that the destination points should be returned in a packed format, depending on what you pass to the [`SrcCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), [`SrcCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), [`DstCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), and [`DstCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) parameters.<br/>If both [`SrcCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) and [`SrcCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) are passed [`M_NULL`](../../Reference/3dim/M3dimMatrixTransformList.md), [`SrcCoordXArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) is assumed to be a packed set of X-, Y-, and Z-coordinates.<br/>If both [`DstCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) and [`DstCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) are passed [`M_NULL`](../../Reference/3dim/M3dimMatrixTransformList.md), [`DstCoordXArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) is filled with a packed set of X-, Y-, and Z-coordinates.<br/>If [`SrcCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), [`SrcCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), [`DstCoordYArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md), and [`DstCoordZArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) are passed [`M_NULL`](../../Reference/3dim/M3dimMatrixTransformList.md), [`SrcCoordXArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) is assumed to be a packed set of X-, Y-, and Z-coordinates, and [`DstCoordXArrayPtr`](../../Reference/3dim/M3dimMatrixTransformList.md) is filled with a packed set of X-, Y-, and Z-coordinates. |
| `M_PLANAR` *(default)* | Specifies that the source and destination coordinates are stored in a planar format; that is, the X-, Y-, and Z-coordinate values are stored in 3 separate arrays.<br/>> **Note:** When [`M_PLANAR`](../../Reference/3dim/M3dimMatrixTransformList.md) is specified, no source or destination array pointer parameters can be set to [`M_NULL`](../../Reference/3dim/M3dimMatrixTransformList.md). |
| `M_ROTATION_AND_SCALE` | Specifies to apply only the rotation and scale parts of the transformation to the source points. |
