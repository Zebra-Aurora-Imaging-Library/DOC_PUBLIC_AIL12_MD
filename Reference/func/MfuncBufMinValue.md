---
doctype: Reference
module: func
function: MfuncBufMinValue
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncBufMinValue"
json_schema: 1
---

# MfuncBufMinValue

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

> Return the minimum pixel value possible in the buffer.

## Syntax

```c
AIL_DOUBLE MfuncBufMinValue(
    AIL_BUFFER_INFO BufferInfoHandle  //in
)
```

## Description

This function returns the minimum pixel value possible in the specified buffer.

## Parameters

### `BufferInfoHandle` *(in, AIL_BUFFER_INFO)*

Specifies the handle of the Aurora Imaging Library buffer. The buffer handle must be obtained using [`MfuncInquire`](../../Reference/func/MfuncInquire.md) with [`M_BUFFER_INFO`](../../Reference/func/MfuncInquire.md).

## Return Value

**Type:** `AIL_DOUBLE`

The returned value is the minimum pixel value possible in the specified Aurora Imaging Library buffer.

## Remarks

> This function is equivalent to using [`MbufInquire`](../../Reference/buf/MbufInquire.md) with [`M_MIN`](../../Reference/buf/MbufInquire.md), but provides no parameter checking or error reporting.
