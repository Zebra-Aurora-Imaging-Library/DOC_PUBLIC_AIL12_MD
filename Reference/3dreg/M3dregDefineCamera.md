---
doctype: Reference
module: 3dreg
function: M3dregDefineCamera
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dreg / M3dregDefineCamera"
json_schema: 1
---

# M3dregDefineCamera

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

> Define a new camera model in a 3D integration context, replace an existing one, or delete one or more existing camera models.

## Syntax

```c
void M3dregDefineCamera(
    AIL_ID    IntegrationContext3dregId,  //in
    AIL_INT   Operation,                  //in
    AIL_ID    ContainerBufId,             //in
    AIL_INT64 LabelOrIndex,               //in
    AIL_INT64 ControlFlag                 //in
)
```

## Description

This function adds, replaces, or removes camera models in a 3D integration context. Camera models must be defined before integrating point clouds with [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md), since each integrated point cloud is associated with a previously defined camera.

A camera model is typically derived from a container that is the result of an acquisition with an SFNC compliant 3D camera. The container provides the camera's projection geometry by way of its [`M_PROJECTED_Z`](../../Reference/buf/MbufControlContainer.md) range component and its associated 3D scan controls.

## Parameters

### `IntegrationContext3dregId` *(in, AIL_ID)*

Specifies the identifier of the 3D integration context, previously allocated using [`M3dregAlloc`](../../Reference/3dreg/M3dregAlloc.md) with [`M_INTEGRATION_CONTEXT`](../../Reference/3dreg/M3dregAlloc.md).

### `Operation` *(in, AIL_INT)*

Specifies the operation to perform on the camera model.

### `ContainerBufId` *(in, AIL_ID)*

Specifies the identifier of the container that defines the camera model. See the [`Operation`](../../Reference/3dreg/M3dregDefineCamera.md) parameter associations for valid values.

### `LabelOrIndex` *(in, AIL_INT64)*

Specifies the label or index of the camera. See the [`Operation`](../../Reference/3dreg/M3dregDefineCamera.md) parameter associations for valid values.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.

## Parameter Associations

### For specifying the camera model operation

The [`Operation`](../../Reference/3dreg/M3dregDefineCamera.md) parameter, together with the [`ContainerBufId`](../../Reference/3dreg/M3dregDefineCamera.md) and [`LabelOrIndex`](../../Reference/3dreg/M3dregDefineCamera.md) parameters, defines the camera model operation to perform.

---

### `M_ADD`

Specifies to add a new camera model to the 3D integration context. The camera is appended at the end of the list of cameras (its index is set to [`M_NUMBER_OF_CAMERAS`](../../Reference/3dreg/M3dregInquire.md) minus 1).

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Assigns a unique label to the new camera. |
| `M_CAMERA_LABEL` | Sets the label of the new camera. An error is generated if the label already exists. |

---

### `M_DELETE`

Specifies to remove one or more camera models from the 3D integration context.

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that no container is required. |
| `M_CAMERA_LABEL` | Specifies the label of the camera to delete. |
| `M_ALL` | Specifies to delete all camera models from the 3D integration context. |
| `0 <= Value < M_NUMBER_OF_CAMERAS` | Specifies the index of the camera to delete. |

---

### `M_REPLACE`

Specifies to replace an existing camera model in the 3D integration context.

| Value | Description |
| --- | --- |
| `M_CAMERA_LABEL` | Specifies the label of the camera to replace. |
| `0 <= Value < M_NUMBER_OF_CAMERAS` | Specifies the index of the camera to replace. |
