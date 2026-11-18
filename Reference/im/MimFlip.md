---
doctype: Reference
module: im
function: MimFlip
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimFlip"
json_schema: 1
---

# MimFlip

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

> Perform a horizontal or vertical image-flipping operation.

## Syntax

```c
void MimFlip(
    AIL_ID    SrcImageBufId,  //in
    AIL_ID    DstImageBufId,  //out
    AIL_INT64 Operation,      //in
    AIL_INT64 OpFlag          //in
)
```

## Description

This function flips the source image to the destination image according to the specified operation.

## Parameters

### `SrcImageBufId` *(in, AIL_ID)*

Specifies the identifier of the source image buffer.

This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `DstImageBufId` *(out, AIL_ID)*

Specifies the identifier of the destination image buffer.

This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

> **Note:** Note that after performing the operation, the destination image will not be calibrated, even if the source image was calibrated.

### `Operation` *(in, AIL_INT64)*

Specifies the operation to perform. This parameter can be set to one of the following:

*for specifying the operation to perform*

| Value | Description |
| --- | --- |
| `M_FLIP_HORIZONTAL` | Flips the image in a horizontal direction (left to right, along a vertical axis). |
| `M_FLIP_VERTICAL` | Flips the image in a vertical direction (top to bottom, along a horizontal axis). |

### `OpFlag` *(in, AIL_INT64)*

Reserved for future expansion. Must be set to `M_DEFAULT`.
