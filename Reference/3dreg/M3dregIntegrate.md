---
doctype: Reference
module: 3dreg
function: M3dregIntegrate
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dreg / M3dregIntegrate"
json_schema: 1
---

# M3dregIntegrate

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

> Integrate a point cloud, viewed according to the provided matrix, into a 3D integration result.

## Syntax

```c
void M3dregIntegrate(
    AIL_ID    IntegrationContext3dregId,  //in
    AIL_ID    ContainerBufId,             //in
    AIL_ID    CameraMatrix3dgeoId,        //in
    AIL_INT64 CameraIndexOrLabel,         //in
    AIL_ID    IntegrationResult3dregId,   //in
    AIL_INT64 ControlFlag                 //in
)
```

## Description

This function integrates the point cloud stored in the specified container into a 3D integration result, according to the position of the camera or scene given by the specified transformation matrix. By repeatedly calling [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md) with point clouds taken from different points of view of the same scene or object, you accumulate the observations into the 3D integration result. An integrated, averaged, and merged point cloud can then be extracted from the 3D integration result using [`M3dregExtract`](../../Reference/3dreg/M3dregExtract.md).

The cameras used to acquire the point clouds must have been previously defined in the 3D integration context using [`M3dregDefineCamera`](../../Reference/3dreg/M3dregDefineCamera.md).

## Parameters

### `IntegrationContext3dregId` *(in, AIL_ID)*

Specifies the identifier of the 3D integration context, previously allocated using [`M3dregAlloc`](../../Reference/3dreg/M3dregAlloc.md) with [`M_INTEGRATION_CONTEXT`](../../Reference/3dreg/M3dregAlloc.md).

### `ContainerBufId` *(in, AIL_ID)*

Specifies the identifier of the point cloud container to integrate. The point cloud container's range component must be of type [`M_PROJECTED_Z`](../../Reference/buf/MbufControlContainer.md). This parameter can also be set to [`M_NULL`](../../Reference/3dreg/M3dregIntegrate.md) when [`ControlFlag`](../../Reference/3dreg/M3dregIntegrate.md) is set to [`M_RESET`](../../Reference/3dreg/M3dregIntegrate.md) or [`M_CLEAR`](../../Reference/3dreg/M3dregIntegrate.md).

*For specifying the point cloud container identifier*

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that no input point cloud is required. This value is allowed only when [`ControlFlag`](../../Reference/3dreg/M3dregIntegrate.md) is set to [`M_RESET`](../../Reference/3dreg/M3dregIntegrate.md) or [`M_CLEAR`](../../Reference/3dreg/M3dregIntegrate.md). |
| `Container buffer identifier` | Specifies a valid container buffer identifier, previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md). |

### `CameraMatrix3dgeoId` *(in, AIL_ID)*

Specifies the identifier of the transformation matrix that positions the camera or scene. The interpretation of the matrix depends on the value of [`M_COORDINATE_SYSTEM`](../../Reference/3dreg/M3dregControl.md) in the 3D integration context.

*For specifying the transformation matrix identifier*

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that no transformation matrix is required. This value is allowed only when [`ControlFlag`](../../Reference/3dreg/M3dregIntegrate.md) is set to [`M_INITIALIZE`](../../Reference/3dreg/M3dregIntegrate.md), [`M_RESET`](../../Reference/3dreg/M3dregIntegrate.md), or [`M_CLEAR`](../../Reference/3dreg/M3dregIntegrate.md). |
| `M_IDENTITY_MATRIX` | Specifies to use the identity matrix. |
| `Transformation matrix identifier` | Specifies a valid transformation matrix identifier, previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md). |

### `CameraIndexOrLabel` *(in, AIL_INT64)*

Specifies the index or label of the camera from which the point cloud was acquired. The camera must have been previously defined using [`M3dregDefineCamera`](../../Reference/3dreg/M3dregDefineCamera.md).

*For specifying the camera index or label*

| Value | Description |
| --- | --- |
| `M_CAMERA_LABEL` | Specifies the label of the camera, where the label was assigned to the camera when it was defined using [`M3dregDefineCamera`](../../Reference/3dreg/M3dregDefineCamera.md). |
| `0 <= Value < M_NUMBER_OF_CAMERAS` | Specifies the index of the camera in the 3D integration context. |

### `IntegrationResult3dregId` *(in, AIL_ID)*

Specifies the identifier of the 3D integration result buffer in which to accumulate the integration. The 3D integration result buffer must have been previously allocated using [`M3dregAllocResult`](../../Reference/3dreg/M3dregAllocResult.md) with [`M_INTEGRATION_RESULT`](../../Reference/3dreg/M3dregAllocResult.md).

### `ControlFlag` *(in, AIL_INT64)*

Specifies the operation to perform on the 3D integration result buffer. Set this parameter to one of the following values:

*For specifying the integration operation*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as [`M_ACCUMULATE`](../../Reference/3dreg/M3dregIntegrate.md). |
| `M_ACCUMULATE` | Specifies to accumulate the new point cloud container in the 3D integration result buffer. The 3D integration result buffer must have already been initialized. |
| `M_CLEAR` | Specifies to clear all integrated point clouds from the 3D integration result buffer, but does not return it to an uninitialized state. [`ContainerBufId`](../../Reference/3dreg/M3dregIntegrate.md) and [`CameraMatrix3dgeoId`](../../Reference/3dreg/M3dregIntegrate.md) must be set to [`M_NULL`](../../Reference/3dreg/M3dregIntegrate.md). |
| `M_INITIALIZE` | Specifies to initialize the 3D integration result buffer using the first point cloud container, and to integrate it. Subsequent integrations and extractions will reuse some settings from the first container. [`CameraMatrix3dgeoId`](../../Reference/3dreg/M3dregIntegrate.md) can be set to [`M_NULL`](../../Reference/3dreg/M3dregIntegrate.md) or to a transformation matrix identifier.<br/>Calling [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md) with [`M_INITIALIZE`](../../Reference/3dreg/M3dregIntegrate.md) more than once without an intervening [`M_RESET`](../../Reference/3dreg/M3dregIntegrate.md) will cause an error. |
| `M_RESET` | Specifies to reset the 3D integration result buffer to a non-initialized state. [`ContainerBufId`](../../Reference/3dreg/M3dregIntegrate.md) and [`CameraMatrix3dgeoId`](../../Reference/3dreg/M3dregIntegrate.md) must be set to [`M_NULL`](../../Reference/3dreg/M3dregIntegrate.md). |
