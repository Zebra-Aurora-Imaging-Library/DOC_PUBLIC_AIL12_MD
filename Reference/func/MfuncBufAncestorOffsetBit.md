---
doctype: Reference
module: func
function: MfuncBufAncestorOffsetBit
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncBufAncestorOffsetBit"
json_schema: 1
---

# MfuncBufAncestorOffsetBit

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

> Return the bit offset relative to the ancestor buffer.

## Syntax

```c
AIL_INT MfuncBufAncestorOffsetBit(
    AIL_BUFFER_INFO BufferInfoHandle  //in
)
```

## Description

This function returns the bit offset of the specified Aurora Imaging Library buffer relative its ancestor buffer.

## Parameters

### `BufferInfoHandle` *(in, AIL_BUFFER_INFO)*

Specifies the handle of the Aurora Imaging Library buffer. The buffer handle must be obtained using [`MfuncInquire`](../../Reference/func/MfuncInquire.md) with [`M_BUFFER_INFO`](../../Reference/func/MfuncInquire.md).

## Return Value

**Type:** `AIL_INT`

The returned value is the bit offset of the specified Aurora Imaging Library buffer relative its ancestor buffer.

## Remarks

> This function is equivalent to using [`MbufInquire`](../../Reference/buf/MbufInquire.md) with [`M_ANCESTOR_OFFSET_BIT`](../../Reference/buf/MbufInquire.md), but provides no parameter checking or error reporting.
