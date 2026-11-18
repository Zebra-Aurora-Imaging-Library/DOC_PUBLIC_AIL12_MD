---
doctype: Reference
module: edge
function: MedgeFree
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / edge / MedgeFree"
json_schema: 1
---

# MedgeFree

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

> Free an Edge Finder context or an Edge Finder result buffer.

## Syntax

```c
void MedgeFree(
    AIL_ID ObjectId  //in
)
```

## Description

This function deletes the specified Edge Finder context or Edge Finder result buffer identifier, and releases any memory associated with it.

All Edge Finder contexts and all Edge Finder result buffers allocated on a particular system must be freed before the system can be freed, unless [`M_UNIQUE_ID`](../../Reference/edge/MedgeAlloc.md) was specified during allocation.

## Parameters

### `ObjectId` *(in, AIL_ID)*

Specifies the identifier of the Edge Finder context or Edge Finder result buffer to free. These must have been successfully allocated (with [`MedgeAlloc`](../../Reference/edge/MedgeAlloc.md) or [`MedgeAllocResult`](../../Reference/edge/MedgeAllocResult.md)) prior to calling this function.
