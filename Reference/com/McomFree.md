---
doctype: Reference
module: com
function: McomFree
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / com / McomFree"
json_schema: 1
---

# McomFree

| Board | Supported |
| --- | --- |
| Clarity UHD | No |
| Concord PoE | No |
| GenTL | No |
| GevIQ | No |
| GigE Vision | No |
| Host System | Yes |
| Indio | Yes |
| Octo | No |
| Radient eV-CL | No |
| Rapixo CL | No |
| Rapixo CoF | No |
| Rapixo CXP | No |
| USB3 Vision | No |
| V4L2 | No |

> Free an Industrial Communication context.

## Syntax

```c
void McomFree(
    AIL_ID ComId  //in
)
```

## Description

This function frees an Industrial Communication context.

> **Note:** This function is only available if you have the Aurora Imaging Library Industrial & Robot Communications package, or another relevant update installed.

All Industrial Communication contexts allocated on a particular system must be freed before the system can be freed, unless [`M_UNIQUE_ID`](../../Reference/com/McomAlloc.md) was specified during allocation.

## Parameters

### `ComId` *(in, AIL_ID)*

Specifies the identifier of the Industrial Communication context.
