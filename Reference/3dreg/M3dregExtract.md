---
doctype: Reference
module: 3dreg
function: M3dregExtract
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dreg / M3dregExtract"
json_schema: 1
---

# M3dregExtract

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

> Extract a point cloud into a container from a 3D integration result.

## Syntax

```c
void M3dregExtract(
    AIL_ID    ExtractionContext3dregId,  //in
    AIL_ID    IntegrationResult3dregId,  //in
    AIL_ID    DstContainerBufId,         //in
    AIL_INT64 ControlFlag                //in
)
```

## Description

This function extracts an integrated, averaged, and merged point cloud from a 3D integration result into a destination container. The 3D integration result must have been previously initialized and have at least one point cloud integrated into it using [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md).

The 3D extraction context controls how the point cloud is extracted (for example, the minimum voxel weight, and which optional components to extract). To use only default extraction settings, you can set [`ExtractionContext3dregId`](../../Reference/3dreg/M3dregExtract.md) to [`M_DEFAULT`](../../Reference/3dreg/M3dregExtract.md).

## Parameters

### `ExtractionContext3dregId` *(in, AIL_ID)*

Specifies the identifier of the 3D extraction context, previously allocated using [`M3dregAlloc`](../../Reference/3dreg/M3dregAlloc.md) with [`M_EXTRACTION_CONTEXT`](../../Reference/3dreg/M3dregAlloc.md). This parameter can also be set to the value below:

*For specifying the 3D extraction context identifier*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies to perform the extraction using all default extraction settings. |
| `3D extraction context identifier` | Specifies a valid 3D extraction context identifier. |

### `IntegrationResult3dregId` *(in, AIL_ID)*

Specifies the identifier of the 3D integration result buffer from which to extract the point cloud, previously allocated using [`M3dregAllocResult`](../../Reference/3dreg/M3dregAllocResult.md) with [`M_INTEGRATION_RESULT`](../../Reference/3dreg/M3dregAllocResult.md). The 3D integration result buffer must have been initialized by integrating at least one point cloud using [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md) with [`M_INITIALIZE`](../../Reference/3dreg/M3dregIntegrate.md), and the integration must have completed successfully; otherwise, an error is generated.

### `DstContainerBufId` *(in, AIL_ID)*

Specifies the identifier of the destination container in which to store the extracted point cloud information.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
