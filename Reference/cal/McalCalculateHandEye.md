---
doctype: Reference
module: cal
function: McalCalculateHandEye
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalCalculateHandEye"
json_schema: 1
---

# McalCalculateHandEye

> Calculate the transformations between elements of a robotics setup that uses a precalibrated camera/3D sensor (required for hand-eye calibration).

## Syntax

```c
void McalCalculateHandEye(
    AIL_ID         CalculateHandEyeContextCalId,  //in
    const AIL_ID * HandMatrix3dgeoIdArrayPtr,     //in
    const AIL_ID * Eye3dgeoIdArrayPtr,            //in
    AIL_ID         CalculateHandEyeResultCalId,   //out
    AIL_INT        NumPoses,                      //in
    AIL_INT64      ControlFlag                    //in
)
```

## Description

This function calculates the transformations between elements of a robotics setup that uses a precalibrated camera/3D sensor. You can use this function to calculate the transformations required to perform operations such as robotic hand-eye calibration. The function solves the system of matrices (AX=ZB) for the X and Z transformation matrices (note that X and Z do not refer to the X and Z-axes). You must provide both the A and B transformation matrices. Note that transformation matrix A is typically obtained using the robotic software.

The following are example descriptions for the AX=ZB transformation matrices; the matrices do not have to follow the descriptions listed below.

| *[Image: z_TableSpacer20x20.png]* | Transformation matrix[^one] |
| --- | --- |
| **A** [`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) (Must be provided) | **X** [`CalculateHandEyeResultCalId`](../../Reference/cal/McalCalculateHandEye.md) (Calculated and returned) | **Z** [`CalculateHandEyeResultCalId`](../../Reference/cal/McalCalculateHandEye.md) (Calculated and returned) | **B** [`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) (Must be provided) |
| **Eye-in-hand calibration** Camera attached to robotic arm | Transform points from the tool coordinate system to the robot base coordinate system | Transforms points from the camera coordinate system to the tool coordinate system | Transforms points from the reference object coordinate system to the robot base coordinate system | Transform points from the camera coordinate system to the reference object coordinate system |
| **Eye-to-hand calibration** Camera stationary and robotic arm moves | Transforms points from the robot base coordinate system to the tool coordinate system | Transforms points from the camera coordinate system to the robot base coordinate system | Transforms points from the reference object coordinate system to the tool coordinate system | Transforms points from the camera coordinate system to the reference object coordinate system |

[^one]: In this table, the camera can be a 2D camera calibrated using a 3D camera calibration mode or a precalibrated 3D sensor.

This function is especially useful to establish the transformation to apply to points from a precalibrated 3D sensor, and to get their coordinates relative to the robot base coordinate system. Apply the transformation using[`M3dimMatrixTransformList`](../../Reference/3dim/M3dimMatrixTransformList.md). Note that when using a 2D camera, it is more efficient to calibrate the camera in a robotics mode ([`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_3D_ROBOTICS`](../../Reference/cal/McalAlloc.md) or [`M_3D_ROBOTICS_ZHANG_BASED`](../../Reference/cal/McalAlloc.md)) and use [`McalTransformCoordinate3dList`](../../Reference/cal/McalTransformCoordinate3dList.md) to retrieve their coordinates in the robot base coordinate system.

To accurately calculate the X and Z matrices to calibrate the robotics system, you must pass information about a minimum of 3 poses (each pose consists of an A matrix and a corresponding B matrix) to both [`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) and [`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md), respectively. While you must pass a minimum of 3 poses, more poses improves the accuracy of the calibration. For each pose, you must change the position and orientation of the tool holding the camera or grid with respect to the robot base. More specifically, you must rotate the tool along at least two non-parallel axes.

You can retrieve your X or Z transformation matrix using [`McalCopyResult`](../../Reference/cal/McalCopyResult.md) with [`M_MATRIX_X`](../../Reference/cal/McalCopyResult.md) or [`M_MATRIX_Z`](../../Reference/cal/McalCopyResult.md), respectively.

It is also possible to use a context and result of types [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md) and [`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md) to solve a system where the [`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) parameter accepts points instead of matrices. When using this setup, the function solves a different system: XAZ = B. This hand-eye calibration with only 3 degrees of freedom is usually used to solve a stationary camera setup that looks at a sphere object gripped by the robot.

The following are example descriptions for the 3 degrees of freedom XAZ=B transformation; the descriptions do not have to follow those listed below.

| *[Image: z_TableSpacer20x20.png]* | 3 degrees of freedom transformation (XAZ=B)[^two] |
| --- | --- |
| **A** [`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) (Must be provided) | **X** [`CalculateHandEyeResultCalId`](../../Reference/cal/McalCalculateHandEye.md) (Calculated and returned) | **Z** [`CalculateHandEyeResultCalId`](../../Reference/cal/McalCalculateHandEye.md) (Calculated and returned) | **B** [`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) (Must be provided) |
| **Eye-in-hand calibration** Camera attached to robotic arm | Transform points from the robot base coordinate system to the tool coordinate system | Transforms points from tool coordinate system to the camera coordinate system | Position of the reference object (sphere) in the robot base coordinate system | Position of the reference object (sphere) in the camera coordinate system |
| **Eye-to-hand calibration** Camera stationary and robotic arm moves | Transforms points from the tool coordinate system to the robot base coordinate system | Transforms points from robot base coordinate system to the camera coordinate system | Position of the reference object (sphere) in the tool coordinate system | Position of the reference object (sphere) in the camera coordinate system |

[^two]: In this table, the camera can be a 2D camera calibrated using a 3D camera calibration mode or a precalibrated 3D sensor.

This mode could be used to solve a moving camera setup, but due to the nature of the system, good hints ([`M_HINT_MATRIX_X`](../../Reference/cal/McalCopy.md) and [`M_HINT_POINT_Z`](../../Reference/cal/McalCopy.md)) are likely required to get the best solution, and the solution accuracy might not be as good as with a 6 degrees of freedom calibration context. Using an object that can provide 6 degrees of freedom in the moving camera case is preferred.

## Parameters

### `CalculateHandEyeContextCalId` *(in, AIL_ID)*

Specifies the identifier of the calculate hand-eye context. The calculate hand-eye context must be allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_CALCULATE_HAND_EYE_CONTEXT`](../../Reference/cal/McalAlloc.md) or [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md). Alternatively, a pseudo-identifier can be used instead of allocating a context.

*For specifying the calculate hand-eye context*

| Value | Description |
| --- | --- |
| `M_DEFAULT_CONTEXT_3DOF` | Specifies to use a default 3 degrees of freedom calculate hand-eye context, equivalent to allocating a context with [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md). |
| `M_DEFAULT_CONTEXT_6DOF` | Specifies to use a default 6 degrees of freedom calculate hand-eye context, equivalent to allocating a context with [`M_CALCULATE_HAND_EYE_CONTEXT`](../../Reference/cal/McalAlloc.md). |
| `Calculate hand-eye context identifier` | Specifies a valid calculate hand-eye context identifier, previously allocated using [`McalAlloc`](../../Reference/cal/McalAlloc.md) with [`M_CALCULATE_HAND_EYE_CONTEXT`](../../Reference/cal/McalAlloc.md) or [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md). |

### `HandMatrix3dgeoIdArrayPtr` *(in, *AIL_ID)*

Accepts the address of one of the following: array of `AIL_ID` [optionally, in C++: a reference to a constant `std::vector<AIL_ID>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoses`)

Specifies the address of the array containing the identifiers of the transformation matrices that all represent the A transformation matrix in AX = ZB from the various poses.

You must allocate the transformation matrix object(s) using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md).

For a [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md), this is the array of A matrices in the XAZ = B equation. The matrices must also be allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md).

> **Note:** Note that the number of objects in the array passed to [`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) must be the same as[`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md).

### `Eye3dgeoIdArrayPtr` *(in, *AIL_ID)*

Accepts the address of one of the following: array of `AIL_ID` [optionally, in C++: a reference to a constant `std::vector<AIL_ID>`] (and a maximum array rank for C# of 1) — required array size: (`NumPoses`)

Specifies the address of the array containing the identifiers of the transformation matrices that all represent the B transformation matrix in AX = ZB from the various poses.

You must allocate the transformation matrix object(s) using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md).

For a [`M_CALCULATE_HAND_EYE_3DOF_CONTEXT`](../../Reference/cal/McalAlloc.md), this is the array of B points in the XAZ = B equation. The points must be allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_GEOMETRY`](../../Reference/3dgeo/M3dgeoAlloc.md).

> **Note:** Note that the number of objects in the array passed to [`HandMatrix3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md) must be the same as[`Eye3dgeoIdArrayPtr`](../../Reference/cal/McalCalculateHandEye.md).

### `CalculateHandEyeResultCalId` *(out, AIL_ID)*

Specifies the identifier of the calculate hand-eye result buffer in which to write the resulting X and Z transformation matrices. This result buffer must be allocated using [`McalAllocResult`](../../Reference/cal/McalAllocResult.md) with [`M_CALCULATE_HAND_EYE_RESULT`](../../Reference/cal/McalAllocResult.md) or [`M_CALCULATE_HAND_EYE_3DOF_RESULT`](../../Reference/cal/McalAllocResult.md), depending on the context type.

### `NumPoses` *(in, AIL_INT)*

Specifies the number of robot poses provided to calculate the transformations between elements of a robotics setup (hand-eye calibration). The number of poses specifies the number of matrices in the arrays.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
