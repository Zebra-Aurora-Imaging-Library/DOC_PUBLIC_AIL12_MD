---
doctype: Reference
module: func
function: MfuncParamValue
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / func / MfuncParamValue"
json_schema: 1
---

# MfuncParamValue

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

> Read the value of the specified Aurora Imaging Library function parameter.

## Syntax

```c
void MfuncParamValue(
    AIL_ID  ContextFuncId,  //in
    AIL_INT ParamIndex,     //in
    void *  ParamValuePtr   //out
)
```

## Description

This function allows you to read the value of a parameter registered in the caller function of your user-defined Aurora Imaging Library function, from the callee function. The requested value is written to the address specified by the [`ParamValuePtr`](../../Reference/func/MfuncParamValue.md) parameter.

## Parameters

### `ContextFuncId` *(in, AIL_ID)*

Specifies the identifier of the user-defined Aurora Imaging Library function.

### `ParamIndex` *(in, AIL_INT)*

Specifies the index of the parameter within the user-defined Aurora Imaging Library function's parameter list. The index of the first parameter is considered to be one.

### `ParamValuePtr` *(out, *void)*

Specifies the address of the variable in which to write the value of the specified parameter. The type of the variable depends on the type of the parameter registered in the caller function.

## Return Value

**Type:** `void`

Returns the value of the specified parameter.

## Type-specific versions of the function

```c
void MfuncParamValueArrayAilDouble(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_DOUBLE **ParamValuePtr)
void MfuncParamValueArrayAilId(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_ID **ParamValuePtr)
void MfuncParamValueArrayAilInt(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT **ParamValuePtr)
void MfuncParamValueArrayAilInt32(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT32 **ParamValuePtr)
void MfuncParamValueArrayAilInt64(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT64 **ParamValuePtr)
void MfuncParamValueArrayAilUint(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT **ParamValuePtr)
void MfuncParamValueArrayAilUint32(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT32 **ParamValuePtr)
void MfuncParamValueArrayAilUint64(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT64 **ParamValuePtr)
void MfuncParamValueConstArrayAilDouble(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_DOUBLE **ParamValuePtr)
void MfuncParamValueConstArrayAilId(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_ID **ParamValuePtr)
void MfuncParamValueConstArrayAilInt(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_INT **ParamValuePtr)
void MfuncParamValueConstArrayAilInt32(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_INT32 **ParamValuePtr)
void MfuncParamValueConstArrayAilInt64(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_INT64 **ParamValuePtr)
void MfuncParamValueConstArrayAilUint(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_UINT **ParamValuePtr)
void MfuncParamValueConstArrayAilUint32(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_UINT32 **ParamValuePtr)
void MfuncParamValueConstArrayAilUint64(AIL_ID ContextFuncId, AIL_INT ParamIndex, const AIL_UINT64 **ParamValuePtr)
void MfuncParamValueConstAilText(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_CONST_TEXT_PTR *ParamValuePtr)
void MfuncParamValueFilename(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_CONST_TEXT_PTR *ParamValuePtr)
void MfuncParamValueAilDouble(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_DOUBLE *ParamValuePtr)
void MfuncParamValueAilId(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_ID *ParamValuePtr)
void MfuncParamValueAilInt(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT *ParamValuePtr)
void MfuncParamValueAilInt32(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT32 *ParamValuePtr)
void MfuncParamValueAilInt64(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_INT64 *ParamValuePtr)
void MfuncParamValueAilText(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_TEXT_PTR *ParamValuePtr)
void MfuncParamValueAilUint(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT *ParamValuePtr)
void MfuncParamValueAilUint32(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT32 *ParamValuePtr)
void MfuncParamValueAilUint64(AIL_ID ContextFuncId, AIL_INT ParamIndex, AIL_UINT64 *ParamValuePtr)
```
