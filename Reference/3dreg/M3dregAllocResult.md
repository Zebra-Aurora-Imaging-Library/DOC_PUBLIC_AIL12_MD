---
doctype: Reference
module: 3dreg
function: M3dregAllocResult
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dreg / M3dregAllocResult"
json_schema: 1
---

# M3dregAllocResult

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

> Allocate a 3D registration or 3D integration result buffer.

## Syntax

```c
AIL_ID M3dregAllocResult(
    AIL_ID    SysId,            //in
    AIL_INT64 ResultType,       //in
    AIL_INT64 ControlFlag,      //in
    AIL_ID *  Result3dregIdPtr  //out
)
```

## Description

This function allocates a 3D registration or 3D integration result buffer, on the specified system, to store results obtained from a [`M3dregCalculate`](../../Reference/3dreg/M3dregCalculate.md) or [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md) operation.

When the result buffer is no longer required, release it using[`M3dregFree`](../../Reference/3dreg/M3dregFree.md)unless [`M_UNIQUE_ID`](../../Reference/3dreg/M3dregAllocResult.md) was specified during allocation; if [`M_UNIQUE_ID`](../../Reference/3dreg/M3dregAllocResult.md) was specified, the smart identifier manages the result buffer's lifetime and you must not manually free it.

## Parameters

### `SysId` *(in, AIL_ID)*

Specifies the system on which to allocate the result buffer. This parameter should be set to one of the following values:

*For specifying the system identifier*

| Value | Description |
| --- | --- |
| `M_DEFAULT_HOST` | Specifies the default Host system of the current Aurora Imaging Library application. |
| `System identifier` | Specifies a valid system identifier, previously allocated using [`MsysAlloc`](../../Reference/sys/MsysAlloc.md). |

### `ResultType` *(in, AIL_INT64)*

Specifies the type of result buffer to allocate. Set this parameter to one of the following values:

*For specifying the type of result buffer to allocate*

| Value | Description |
| --- | --- |
| `M_INTEGRATION_RESULT` | Specifies to allocate a 3D integration result buffer to store the result of a 3D point cloud integration of multiple point clouds done with [`M3dregIntegrate`](../../Reference/3dreg/M3dregIntegrate.md). |
| `M_PAIRWISE_REGISTRATION_RESULT` | Specifies to allocate a 3D pairwise registration result buffer to store the result of a 3D point cloud registration calculation on multiple point clouds done with [`M3dregCalculate`](../../Reference/3dreg/M3dregCalculate.md). |

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion. This parameter must be set to `M_DEFAULT`.

### `Result3dregIdPtr` *(out, *AIL_ID)*

Specifies the address of the variable in which to write the 3D registration or 3D integration result buffer identifier or specifies the data type that the function should use to return the result buffer identifier.

*For retrieving the identifier or specifying how to return it*

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that you will use this function's return value to obtain the identifier of the allocated 3D registration or 3D integration result buffer; in this case, a standard Aurora Imaging Library identifier of type _AIL_ID_ is returned. |
| `M_UNIQUE_ID` | Specifies that you will use this function's return value to obtain the identifier of the allocated 3D registration or 3D integration result buffer; in this case, an Aurora Imaging Library smart identifier of type _AIL_UNIQUE_3DREG_ID_is returned instead of a standard Aurora Imaging Library identifier.This setting is only available when using C++11 (or later).An Aurora Imaging Library smart identifier manages the lifespan of the Aurora Imaging Library object it owns (similar to a _std::unique_ptr_). Note, you can use an Aurora Imaging Library smart identifier as though it were a standard Aurora Imaging Library identifier, except that you cannot use it to manually free the 3D registration or 3D integration result buffer (it is freed automatically). For more information, see [Aurora Imaging Library smart identifiers](../../UserGuide/C02_Building_an_application/S16_Custom_data_types_extensions_and_portability_functions.md). |
| `Address in which to write the 3D integration result buffer identifier` | Specifies the address of an _AIL_ID_ in which to write the identifier of the allocated 3D integration result buffer.<br/>If allocation fails, [`M_NULL`](../../Reference/3dreg/M3dregAllocResult.md) is written as the identifier. |
| `Address in which to write the 3D pairwise registration result buffer identifier` | Specifies the address of an _AIL_ID_ in which to write the identifier of the allocated 3D pairwise registration result buffer.<br/>If allocation fails, [`M_NULL`](../../Reference/3dreg/M3dregAllocResult.md) is written as the identifier. |

## Return Value

**Type:** `AIL_ID`

The returned value is the 3D registration or 3D integration result buffer identifier either as a standard identifier (_AIL_ID_) or a smart identifier (_AIL_UNIQUE_3DREG_ID_). If allocation fails, `M_NULL` is returned (or _nullptr_ if[`M_UNIQUE_ID`](../../Reference/3dreg/M3dregAllocResult.md) was specified).
