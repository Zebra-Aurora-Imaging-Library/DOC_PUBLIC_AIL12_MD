---
doctype: Reference
module: func
function: MfuncFree
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncFree"
json_schema: 1
---

# MfuncFree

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

> Free an Aurora Imaging Library function context.

## Syntax

```c
void MfuncFree(
    AIL_ID ContextFuncId  //in
)
```

## Description

This function frees the function context allocated for a user-defined Aurora Imaging Library function. [`MfuncFree`](../../Reference/func/MfuncFree.md) must be the last Aurora Imaging Library function called in the caller function. Note that you must call [`MfuncFree`](../../Reference/func/MfuncFree.md) from the same thread as [`MfuncAlloc`](../../Reference/func/MfuncAlloc.md) and [`MfuncCall`](../../Reference/func/MfuncCall.md).

All Aurora Imaging Library function contexts allocated on a particular system must be freed before the system can be freed.

## Parameters

### `ContextFuncId` *(in, AIL_ID)*

Specifies the identifier of the user-defined Aurora Imaging Library function whose function context you want to free.
