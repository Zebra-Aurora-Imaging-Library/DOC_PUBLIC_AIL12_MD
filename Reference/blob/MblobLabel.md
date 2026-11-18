---
doctype: Reference
module: blob
function: MblobLabel
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / blob / MblobLabel"
json_schema: 1
---

# MblobLabel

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

> Draw a labeled image.

## Syntax

```c
void MblobLabel(
    AIL_ID    ResultBlobId,   //in
    AIL_ID    DstImageBufId,  //out
    AIL_INT64 ControlFlag     //in
)
```

## Description

This function draws a labeled image in which each blob existing in the specified result buffer is represented with its own unique label value.

The label values are taken from the blob analysis result buffer. A call to [`MblobCalculate`](../../Reference/blob/MblobCalculate.md) must have been made to generate label values for an image. Blobs that have been deleted from the result buffer are not drawn.

## Parameters

### `ResultBlobId` *(in, AIL_ID)*

Specifies the identifier of the blob analysis result buffer.

### `DstImageBufId` *(out, AIL_ID)*

Specifies the identifier of the destination (labeled) image buffer. This must be a single band, 8-, 16-, or 32-bit unsigned buffer.

Note, this buffer need not be the same size as the original identifier image used to calculate the blobs; however, it must be 16 or 32 bits deep if the maximum label value is between 256 and 65535 inclusively, or 32 bits if the maximum label value exceeds 65535. To determine the maximum label value, call [`MblobGetResult`](../../Reference/blob/MblobGetResult.md) with[`M_MAX_LABEL_VALUE`](../../Reference/blob/MblobGetResult.md). The number of blobs alone does not tell you the maximum label value (label values are not necessarily contiguous).

This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `ControlFlag` *(in, AIL_INT64)*

Specifies whether or not to clear the destination image buffer before drawing the labeled image into it. This parameter can be set to one of the following:

*For the destination image buffer*

| Value | Description |
| --- | --- |
| `M_CLEAR` | Clears the destination image buffer before placing the labeled image into it. |
| `M_NO_CLEAR` | Does not clear the destination image buffer before placing the labeled image into it (background pixels will be unchanged). |
