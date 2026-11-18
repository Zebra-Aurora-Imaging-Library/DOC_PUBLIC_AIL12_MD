---
doctype: Reference
module: agm
function: MagmMask
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / agm / MagmMask"
json_schema: 1
---

# MagmMask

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

> Mask regions of a single-definition model.

## Syntax

```c
void MagmMask(
    AIL_ID    ContextAgmId,  //out
    AIL_INT   Index,         //in
    AIL_ID    MaskBufferId,  //in
    AIL_INT64 MaskType,      //in
    AIL_INT64 ControlFlag    //in
)
```

## Description

This function allows you to apply a "flat region" mask to a single-definition model in a find AGM context. If a pixel in the mask image is a non-zero value, the corresponding pixel in the model is set to a "flat region" state. "Flat region" pixels denote a region where no features are expected, other than consistent pixel values with no edges present. AGM will not extract model edges in the "flat region", and only edges outside the masked region will be used to search for occurrences. Note that there must be at least one model in the context before calling this function; otherwise an error will occur.

Each time this function is called, a new set of "flat region" pixels is assigned to the specified model, superseding any existing set. Therefore, multiple calls to this function do not have a cumulative effect. Also, whenever the "flat region" pixels in a model change, the effect of any preprocessing is undone. Therefore, if the "flat region" pixels are changed, call [`MagmPreprocess`](../../Reference/agm/MagmPreprocess.md) before searching for the model.

Note that if you modify the margin of a DXF model's bounding box or the pixel scale after a mask has been applied, the mask will be discarded since it is no longer the same size as the model.

## Parameters

### `ContextAgmId` *(out, AIL_ID)*

Specifies the identifier of the find AGM context containing the model to mask. The find AGM context must have been previously allocated on the required system using [`MagmAlloc`](../../Reference/agm/MagmAlloc.md) with [`M_GLOBAL_EDGE_BASED_FIND`](../../Reference/agm/MagmAlloc.md). It must also contain a single-definition model, added using [`MagmDefine`](../../Reference/agm/MagmDefine.md) with [`M_SINGLE`](../../Reference/agm/MagmDefine.md).

### `Index` *(in, AIL_INT)*

Specifies the individual model for which to create a mask.

*For specifying a model*

| Value | Description |
| --- | --- |
| `M_AGM_MODEL_INDEX` | Specifies the model in the find AGM context for which the mask is being created. |

### `MaskBufferId` *(in, AIL_ID)*

Specifies the identifier of the image buffer used to identify the masked pixels in the model. This buffer must be a 1-band 8-bit unsigned buffer. The buffer must be of the same size as the model. Setting the [`MaskBufferId`](../../Reference/agm/MagmMask.md) parameter to `M_NULL` removes the mask.

This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

Note that because AGM does not support calibration, the image buffer must be uncalibrated.

### `MaskType` *(in, AIL_INT64)*

Specifies which type of mask to apply.

*For specifying the type of mask*

| Value | Description |
| --- | --- |
| `M_FLAT_REGIONS` | Specifies that no features are expected in the masked region (non-zero pixels). Model edges are not extracted from this region; only edges outside the masked region are used to search for occurrences. |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
