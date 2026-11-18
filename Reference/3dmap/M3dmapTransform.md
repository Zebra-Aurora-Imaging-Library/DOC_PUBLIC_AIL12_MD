---
doctype: Reference
module: 3dmap
function: M3dmapTransform
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmap / M3dmapTransform"
json_schema: 1
---

# M3dmapTransform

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

> Apply the transformation that aligns and corrects the 3D points of a point cloud acquired from a rotational-stage 3D profile sensor setup.

## Syntax

```c
void M3dmapTransform(
    AIL_ID     AlignResult3dmapId,  //in
    AIL_ID     SrcContainerBufId,   //in
    AIL_ID     DstContainerBufId,   //out
    AIL_DOUBLE Param,               //in
    AIL_INT64  ControlFlag          //in
)
```

## Description

This function applies the nonlinear transformation, calculated by [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md), to the 3D points of a point cloud. The transformation aligns and, if applicable, fixtures the 3D points of the specified source container, writing the corrected result to the destination container.

This function is the required method for applying the alignment correction when using a rotational-stage setup ([`M_ALIGN_ROTATIONAL_CONTEXT`](../../Reference/3dmap/M3dmapAlloc.md)). Unlike linear-stage alignment, the nonlinear nature of the rotational transformation means that it cannot be represented by a single transformation matrix; therefore, [`M3dimMatrixTransform`](../../Reference/3dim/M3dimMatrixTransform.md) and [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md) are not supported for applying the rotational alignment correction.

Before calling this function, [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md) must have been successfully called with the specified alignment result buffer. The status retrieved using [`M3dmapGetResult`](../../Reference/3dmap/M3dmapGetResult.md) with [`M_STATUS`](../../Reference/3dmap/M3dmapGetResult.md) must be [`M_COMPLETE`](../../Reference/3dmap/M3dmapGetResult.md), [`M_CHAMFER_NOT_FOUND`](../../Reference/3dmap/M3dmapGetResult.md), or [`M_MAYBE_IMPRECISE`](../../Reference/3dmap/M3dmapGetResult.md); an error is thrown otherwise.

If an [`M_COMPONENT_NORMALS_AIL`](../../Reference/buf/MbufAllocComponent.md) component exists in the source container, it is not copied to the destination container. All other source components are copied to the destination container. Any previously existing components in the destination container are removed before copying.

## Parameters

### `AlignResult3dmapId` *(in, AIL_ID)*

Specifies the identifier of the 3D rotational alignment result buffer that contains the transformation calculated by [`M3dmapAlignScan`](../../Reference/3dmap/M3dmapAlignScan.md). The result buffer must have been previously allocated using [`M3dmapAllocResult`](../../Reference/3dmap/M3dmapAllocResult.md) with [`M_ALIGN_ROTATIONAL_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md).

### `SrcContainerBufId` *(in, AIL_ID)*

Specifies the identifier of the source point cloud container whose 3D points are to be transformed.

The container must have been previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md) with [`M_PROC`](../../Reference/buf/MbufAllocContainer.md), and must be 3D-processable (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md)).

### `DstContainerBufId` *(out, AIL_ID)*

Specifies the identifier of the destination container in which to write the transformed 3D points.

The container must have been previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md) with [`M_PROC`](../../Reference/buf/MbufAllocContainer.md) and must not be a child container.

### `Param` *(in, AIL_DOUBLE)*

Reserved for future expansion and must be set to `M_DEFAULT`.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
