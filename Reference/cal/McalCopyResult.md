---
doctype: Reference
module: cal
function: McalCopyResult
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalCopyResult"
json_schema: 1
---

# McalCopyResult

> Copy a group of results from a calculate hand-eye result buffer into a transformation matrix or geometry object.

## Syntax

```c
void McalCopyResult(
    AIL_ID    CalculateHandEyeResultCalId,  //in
    AIL_INT64 ResultIndex,                  //in
    AIL_ID    Object3dgeoId,                //out
    AIL_INT64 CopyType,                     //in
    AIL_INT64 ControlFlag                   //in
)
```

## Description

This function copies a group of results from a calculate hand-eye result buffer into a transformation matrix or geometry object.

You can only copy calculate hand-eye results after calling [`McalCalculateHandEye`](../../Reference/cal/McalCalculateHandEye.md).

## Parameters

### `CalculateHandEyeResultCalId` *(in, AIL_ID)*

Specifies the identifier of the source calculate hand-eye result buffer from which to copy. The calculate hand-eye result buffer must have been allocated using [`McalAllocResult`](../../Reference/cal/McalAllocResult.md) with [`M_CALCULATE_HAND_EYE_RESULT`](../../Reference/cal/McalAllocResult.md) or [`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md), and must contain the results of a call to [`McalCalculateHandEye`](../../Reference/cal/McalCalculateHandEye.md).

### `ResultIndex` *(in, AIL_INT64)*

Specifies a pose or an average of all poses from the source calculate hand-eye result buffer that the transformation matrix object will correspond to.

For a result buffer allocated with [`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md), this parameter must be set to [`M_DEFAULT`](../../Reference/cal/McalCopyResult.md).

*For specifying the pose*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_MEAN` |
| `M_LAST` | Specifies to use the last pose from the source calculate hand-eye result buffer. |
| `M_MEAN` *(default)* | Specifies the use the average of all the poses from the source calculate hand-eye result buffer. |
| `0 <= Value < Num poses` | Specifies to use a specific pose from the source calculate hand-eye result buffer. |

### `Object3dgeoId` *(out, AIL_ID)*

Specifies the identifier of a transformation matrix or geometry object in which to copy. The object must have been allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md) or [`M_GEOMETRY`](../../Reference/3dgeo/M3dgeoAlloc.md), respectively. The type of result that is copied depends on the copy operation ([`CopyType`](../../Reference/cal/McalCopyResult.md)).

### `CopyType` *(in, AIL_INT64)*

Specifies the type of copy operation to perform.

*Specifies the type of copy operation*

| Value | Description |
| --- | --- |
| `M_MATRIX_X` | Specifies to copy the transformation matrix X into the transformation matrix object. What this transformation matrix can be used for depends on what was passed as matrices to A ([`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md)) and B ([`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md)) for the system of matrices AX = ZB when [`McalCalculateHandEye`](../../Reference/cal/McalCalculateHandEye.md)was called. For example, if the matrix that transforms points from the tool coordinate system to the robot base coordinate system was passed as A, and the matrix that transforms points from the camera coordinate system to the reference object coordinate system was passed as B, then matrix X would transform points from the camera coordinate system to the tool coordinate system.<br/>For a calculate 3 degrees of freedom result buffer ([`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md)), this is the X-matrix in the XAZ = B system.<br/>> **Note:** Note that X and Z in this equation do not relate to the X and Z-axes. |
| `M_MATRIX_Z` | Specifies to copy the transformation matrix Z into the transformation matrix object. What this transformation matrix can be used for depends on what was passed as matrices to A ([`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md)) and B ([`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md)) for the system of matrices AX = ZB when [`McalCalculateHandEye`](../../Reference/cal/McalCalculateHandEye.md)was called. For example, if the matrix that transforms points from the tool coordinate system to the robot base coordinate system was passed as A, and the matrix that transforms points from the camera coordinate system to the reference object coordinate system was passed as B, then matrix Z would transform points from the reference object coordinate system to the robot base coordinate system.<br/>For a calculate 3 degrees of freedom result buffer ([`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md)), this is the Z-matrix in the XAZ = B system.<br/>> **Note:** Note that X and Z in this equation do not relate to the X and Z-axes. |
| `M_POINT_Z` | Specifies to copy the Z point into the geometry object. This copy type is only valid when the result buffer was allocated with [`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md). The Z point is the Z in the XAZ = B system.<br/>> **Note:** Note that X and Z in this equation do not relate to the X and Z-axes. |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
