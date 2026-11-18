---
doctype: Reference
module: func
function: MfuncBufFormat
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncBufFormat"
json_schema: 1
---

# MfuncBufFormat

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

> Return the actual format of the specified buffer.

## Syntax

```c
AIL_INT64 MfuncBufFormat(
    AIL_BUFFER_INFO BufferInfoHandle  //in
)
```

## Description

This function returns the requested format of the specified buffer as set using [`MbufAlloc...`](../../Reference/buf/MbufAlloc1d.md) with Attribute.

## Parameters

### `BufferInfoHandle` *(in, AIL_BUFFER_INFO)*

Specifies the handle of the Aurora Imaging Library buffer. The buffer handle must be obtained using [`MfuncInquire`](../../Reference/func/MfuncInquire.md) with [`M_BUFFER_INFO`](../../Reference/func/MfuncInquire.md).

## Return Value

**Type:** `AIL_INT64`

The returned value is a bit-encoded value that specifies the buffer's current formatting.

## Remarks

> This function is equivalent to using [`MbufInquire`](../../Reference/buf/MbufInquire.md) with [`M_EXTENDED_FORMAT`](../../Reference/buf/MbufInquire.md), but provides no parameter checking or error reporting.
