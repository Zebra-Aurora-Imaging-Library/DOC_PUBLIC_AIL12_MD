---
doctype: Reference
module: func
function: MfuncBufPhysicalAddressBand
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncBufPhysicalAddressBand"
json_schema: 1
---

# MfuncBufPhysicalAddressBand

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

> Returns the physical address of a band of the buffer.

## Syntax

```c
AIL_UINT64 MfuncBufPhysicalAddressBand(
    AIL_BUFFER_INFO BufferInfoHandle,  //in
    AIL_INT         Band               //in
)
```

## Description

This function returns the physical address of a band of the specified Aurora Imaging Library buffer, if the buffer is a planar 3-band buffer.

## Parameters

### `BufferInfoHandle` *(in, AIL_BUFFER_INFO)*

Specifies the handle of the Aurora Imaging Library buffer. The buffer handle must be obtained using [`MfuncInquire`](../../Reference/func/MfuncInquire.md) with [`M_BUFFER_INFO`](../../Reference/func/MfuncInquire.md).

### `Band` *(in, AIL_INT)*

Specifies which band's address to return.

## Return Value

**Type:** `AIL_UINT64`

The returned value is the physical address of a band of the specified Aurora Imaging Library buffer.

## Remarks

> This function provides no parameter checking or error reporting.
