---
doctype: Reference
module: cal
function: McalFree
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / cal / McalFree"
json_schema: 1
---

# McalFree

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

> Free a camera calibration context, a fixturing offset object, or a calibration result buffer.

## Syntax

```c
void McalFree(
    AIL_ID CalibrationId  //in
)
```

## Description

This function frees a camera calibration context, a fixturing offset object, or a calibration result buffer.

All camera calibration contexts allocated on a particular system must be freed before the system can be freed, unless [`M_UNIQUE_ID`](../../Reference/cal/McalAlloc.md) was specified during allocation.

## Parameters

### `CalibrationId` *(in, AIL_ID)*

Specifies the identifier of the camera calibration context, fixturing offset object or calibration result buffer.
