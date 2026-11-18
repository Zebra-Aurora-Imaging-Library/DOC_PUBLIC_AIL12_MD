---
doctype: Reference
module: cal
function: McalCopy
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalCopy"
json_schema: 1
---

# McalCopy

> Copy selected data into or from a calculate hand-eye 3 degrees of freedom context.

## Syntax

```c
void McalCopy(
    AIL_ID    SrcId,       //in
    AIL_INT64 SrcIndex,    //in
    AIL_ID    DstId,       //out
    AIL_INT64 DstIndex,    //in
    AIL_INT64 CopyType,    //in
    AIL_INT64 ControlFlag  //in
)
```

## Description

This function copies selected data into or from a calculate hand-eye 3 degrees of freedom context. You can use this function to provide hint data (such as a hint matrix X or a hint point Z) to help solve the XAZ=B system when using [`McalCalculateHandEye`](../../Reference/cal/McalCalculateHandEye.md) with a context allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md).

## Parameters

### `SrcId` *(in, AIL_ID)*

Specifies the identifier of the source object from which to copy the data. This can be a calculate hand-eye 3 degrees of freedom context, 3D geometry object, or transformation matrix object.

### `SrcIndex` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.

### `DstId` *(out, AIL_ID)*

Specifies the identifier of the destination object into which to copy the data. This can be a calculate hand-eye 3 degrees of freedom context or a 3D geometry object.

### `DstIndex` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.

### `CopyType` *(in, AIL_INT64)*

Specifies the type of data to copy to or from the calculate hand-eye 3 degrees of freedom context.

*For specifying the type of copy operation*

| Value | Description |
| --- | --- |
| `M_HINT_MATRIX_X` | Specifies to copy a hint matrix X to help solve the XAZ=B system. The transformation matrix object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md). |
| `M_HINT_POINT_Z` | Specifies to copy a hint point Z to help solve the XAZ=B system. The 3D geometry object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_GEOMETRY`](../../Reference/3dgeo/M3dgeoAlloc.md), and defined as a point. |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
