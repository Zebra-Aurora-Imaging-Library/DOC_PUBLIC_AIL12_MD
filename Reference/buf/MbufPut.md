---
doctype: Reference
module: buf
function: MbufPut
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / buf / MbufPut"
json_schema: 1
---

# MbufPut

> Put data from a user-supplied array into a data buffer.

## Syntax

```c
void MbufPut(
    AIL_ID       DestBufId,    //out
    const void * UserArrayPtr  //in
)
```

## Description

This function copies data from a user-supplied array to a specified Aurora Imaging Library destination buffer. If the destination buffer has multiple bands, Aurora Imaging Library copies the data from the user-supplied array to the destination buffer sequentially. The internal data format of the user-supplied array need not match the data format of the Aurora Imaging Library destination buffer (planar); an internal conversion will be performed if necessary. Note, however, if the formats do match, the operation will be much faster. For more information, refer to [`MbufPutColor`](../../Reference/buf/MbufPutColor.md) with [`M_PLANAR`](../../Reference/buf/MbufPutColor.md).

## Parameters

### `DestBufId` *(out, AIL_ID)*

Specifies the identifier of the destination buffer.

If the specified buffer is an image buffer with an associated region of interest (ROI), an error will occur.

### `UserArrayPtr` *(in, *void)*

Accepts the address of one of the following: array of `buffer` [optionally, in C++: a reference to a constant `std::vector<buffer>`] (and a maximum array rank for C# of 3) — required array size: BufId DestBufId InquireType M_SIZE_X * BufId DestBufId InquireType M_SIZE_Y * BufId DestBufId InquireType M_SIZE_BAND

Specifies the address of the user array from which to put data into the destination buffer. Ensure that user array is large enough to contain the data to be copied to the destination buffer.
