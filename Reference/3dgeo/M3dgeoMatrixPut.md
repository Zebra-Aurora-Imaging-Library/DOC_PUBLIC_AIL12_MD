---
doctype: Reference
module: 3dgeo
function: M3dgeoMatrixPut
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dgeo / M3dgeoMatrixPut"
json_schema: 1
---

# M3dgeoMatrixPut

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

> Put data from a user-supplied array into a transformation matrix object.

## Syntax

```c
void M3dgeoMatrixPut(
    AIL_ID             Matrix3dgeoId,  //out
    AIL_INT64          PutType,        //in
    const AIL_DOUBLE * UserArrayPtr    //in
)
```

## Description

This function copies an array of values into a specified transformation matrix object.

## Parameters

### `Matrix3dgeoId` *(out, AIL_ID)*

Specifies the identifier of the transformation matrix object. The transformation matrix object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_TRANSFORMATION_MATRIX`](../../Reference/3dgeo/M3dgeoAlloc.md).

### `PutType` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.

### `UserArrayPtr` *(in, *AIL_DOUBLE)*

Accepts the address of one of the following: array of `AIL_DOUBLE` [optionally, in C++: a reference to a constant `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (16)

Specifies the address of the user array from which to copy the data into the transformation matrix object. Ensure that user array is large enough to contain the data to be copied to the destination object. Transformation matrices are 4x4 matrices, so the array must be of size 16.

## Type-specific versions of the function when using a C compiler

```c
void M3dgeoMatrixPutDouble(AIL_ID Matrix3dgeoId, AIL_INT64 PutType, const AIL_DOUBLE *UserArrayPtr)
void M3dgeoMatrixPutFloat(AIL_ID Matrix3dgeoId, AIL_INT64 PutType, const AIL_FLOAT *UserArrayPtr)
```
