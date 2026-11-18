---
doctype: Reference
module: 3dmap
function: M3dmapAlignScan
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmap / M3dmapAlignScan"
json_schema: 1
---

# M3dmapAlignScan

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

> Calculates the transformations and information necessary to calibrate a 3D profile sensor.

## Syntax

```c
void M3dmapAlignScan(
    AIL_ID    AlignContext3dmapId,  //in
    AIL_ID    ContainerBufId,       //in
    AIL_ID    AlignResult3dmapId,   //out
    AIL_INT64 ControlFlag           //in
)
```

## Description

This function calculates the transformations necessary to calibrate your 3D profile sensor using an alignment object. It supports two types of 3D alignment contexts, each corresponding to a different physical setup:

- A linear-stage setup ([`M_ALIGN_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), where an object moves linearly under the 3D profile sensor on a conveyor or linear stage.
- A rotational-stage setup ([`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), where an object rotates on a stage while being scanned by the 3D profile sensor.

In both cases, this function uses the point cloud of a physical alignment object to establish the transformations necessary to correct the data from the 3D sensor. The required alignment object type and the method for applying the correction differ depending on the context type used, as described below.

For a linear-stage setup ([`M_ALIGN_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), you must use [`M3dmapControl`](../../Reference/3dmap/M3dmapControl.md) with [`M_OBJECT_SHAPE`](../../Reference/3dmap/M3dmapControl.md) set to [`M_PYRAMID`](../../Reference/3dmap/M3dmapControl.md), [`M_DISK`](../../Reference/3dmap/M3dmapControl.md), or [`M_FLAT_SURFACE`](../../Reference/3dmap/M3dmapControl.md) prior to calling this function. When using an alignment pyramid or disk, certain constraints must be met. You must also specify the dimensions of your alignment object before calling [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md).

- For an alignment disk ([`M_DISK`](../../Reference/3dmap/M3dmapControl.md)):
  - You must specify the dimensions of[`M_HEIGHT`](../../Reference/3dmap/M3dmapControl.md) and [`M_DIAMETER`](../../Reference/3dmap/M3dmapControl.md) using [`M3dmapControl`](../../Reference/3dmap/M3dmapControl.md) before calling [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md).
  - For information on the alignment disk constraints, see [Alignment disk constraints and requirements](../../UserGuide/C42_Grabbing_from_3D_sensors/S08_Alignment_object_requirements.md).
- For an alignment pyramid ([`M_PYRAMID`](../../Reference/3dmap/M3dmapControl.md)):
  - You must specify the dimensions of[`M_HEIGHT`](../../Reference/3dmap/M3dmapControl.md), [`M_PYRAMID_BASE_LENGTH`](../../Reference/3dmap/M3dmapControl.md), and [`M_PYRAMID_TOP_FACE_LENGTH`](../../Reference/3dmap/M3dmapControl.md) using [`M3dmapControl`](../../Reference/3dmap/M3dmapControl.md) before calling [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md).
  - For information on the alignment pyramid constraints, see [Alignment pyramid constraints and requirements](../../UserGuide/C42_Grabbing_from_3D_sensors/S08_Alignment_object_requirements.md).

For a rotational-stage setup ([`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), the alignment object is a step pyramid, specifically designed for rotating-stage setups.

For a linear-stage setup ([`M_ALIGN_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), the following are the different ways to calibrate a 3D profile sensor with the calculated sensor data.

- You can use [`M3dimMatrixTransform`](../../Reference/3dim/M3dimMatrixTransform.md) to apply the calculated transformation matrix ([`M3dmapCopyResult`](../../Reference/3dmap/M3dmapCopyResult.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dmap/M3dmapCopyResult.md)) to point clouds acquired by the 3D profile sensor.
- You can use [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md) when converting the 3D sensor data to a format that is 3D-processable. To do so, prior to calling [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md), set [`MbufControl`](../../Reference/buf/MbufControl.md) with [`M_3D_SHEAR_X`](../../Reference/buf/MbufControl.md), [`M_3D_SCALE_Y`](../../Reference/buf/MbufControl.md), [`M_3D_SHEAR_Z`](../../Reference/buf/MbufControl.md) to the values retrieved using [`M3dmapGetResult`](../../Reference/3dmap/M3dmapGetResult.md) with [`M_3D_SHEAR_X`](../../Reference/3dmap/M3dmapGetResult.md), [`M_3D_SCALE_Y`](../../Reference/3dmap/M3dmapGetResult.md), [`M_3D_SHEAR_Z`](../../Reference/3dmap/M3dmapGetResult.md), respectively.
- You can pass the calculated results (such as pitch, yaw, and shear values) to a compatible 3D profile sensor (such as Zebra AltiZ) using [`MdigControlFeature`](../../Reference/dig/MdigControlFeature.md). In this case, the 3D profile sensor will directly output calibrated scan lines.

For a rotational-stage setup ([`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)), you must use [`M3dmapTransform`](../../Reference/3dmap/M3dmapTransform.md) to apply the nonlinear transformation to point clouds acquired by the 3D profile sensor. The transformation matrix approach using [`M3dimMatrixTransform`](../../Reference/3dim/M3dimMatrixTransform.md) or [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md) is not supported for rotational-stage alignment.

## Parameters

### `AlignContext3dmapId` *(in, AIL_ID)*

Specifies the identifier of the 3D alignment context to use for the alignment operation. The context must have been previously allocated using [`M3dmapAlloc`](../../Reference/3dmap/M3dmapAlloc.md) with [`M_ALIGN_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md) or [`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md). Note that the context type and result buffer type must be compatible. For example, if the context is of type [`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md), the result buffer must be of type [`M_ALIGN_ROTATIONAL_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md), and vice versa. An error is thrown if incompatible types are used.

### `ContainerBufId` *(in, AIL_ID)*

Specifies the identifier of the 3D-processable point cloud container that stores the point cloud of the alignment object.

The container must be 3D-processable (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md)).

### `AlignResult3dmapId` *(out, AIL_ID)*

Specifies the identifier of the 3D alignment result buffer in which to store results. The result buffer must have been previously allocated using [`M3dmapAllocResult`](../../Reference/3dmap/M3dmapAllocResult.md) with [`M_ALIGN_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md) or [`M_ALIGN_ROTATIONAL_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md). Note that the context type and result buffer type must be compatible. For example, if the context is of type [`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md), the result buffer must be of type [`M_ALIGN_ROTATIONAL_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md), and vice versa. An error is thrown if incompatible types are used.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
