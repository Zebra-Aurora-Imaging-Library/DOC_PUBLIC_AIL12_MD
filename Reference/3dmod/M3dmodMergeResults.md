---
doctype: Reference
module: 3dmod
function: M3dmodMergeResults
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmod / M3dmodMergeResults"
json_schema: 1
---

# M3dmodMergeResults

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

> Merge the results of multiple surface or planar surface 3D model finder result buffers.

## Syntax

```c
void M3dmodMergeResults(
    AIL_ID         MergeResultsContext3dmodId,  //in
    const AIL_ID * Results3dmodIdArrayPtr,      //in
    AIL_INT        NumFinders,                  //in
    AIL_ID         MergeResultsResult3dmodId,   //out
    AIL_INT64      ControlFlag                  //in
)
```

## Description

This function merges the results from multiple surface or planar surface 3D model finder result buffers into a single merge results 3D model finder result buffer. Each result buffer must have been populated by a preceding [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) call on the same scene. The results are stored in the specified merge results 3D model finder result buffer, which can be queried using [`M3dmodGetResult`](../../Reference/3dmod/M3dmodGetResult.md).

This function is useful when searching for multiple distinct surface models in a single scene. You can define one find 3D model finder context per model, run [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) for each context on the same scene, then call [`M3dmodMergeResults`](../../Reference/3dmod/M3dmodMergeResults.md) to aggregate all findings into one result. This simplifies downstream operations such as drawing.

When similar-looking surface models are found in overlapping locations in the scene, this function can resolve conflicts among occurrences from different finders that claim the same reserved points if [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md) with [`M_HANDLE_OVERLAPS`](../../Reference/3dmod/M3dmodControl.md) is enabled (the default).

After calling this function, you can modify or delete individual occurrences from the merged results in-place using [`M3dmodModifyResult`](../../Reference/3dmod/M3dmodModifyResult.md), or copy results using [`M3dmodCopyResult`](../../Reference/3dmod/M3dmodCopyResult.md).

Note that the merge results 3D model finder result buffer points to the underlying result buffers rather than having a copy. For this reason, the surface or planar surface 3D model finder result buffers passed to this function must remain in scope and unchanged for any subsequent function calls (such as [`M3dmodGetResult`](../../Reference/3dmod/M3dmodGetResult.md)) performed on the merge results 3D model finder result buffer. If the underlying result buffers are modified directly (using their own identifiers), a new call to [`M3dmodMergeResults`](../../Reference/3dmod/M3dmodMergeResults.md) is required before calling [`M3dmodGetResult`](../../Reference/3dmod/M3dmodGetResult.md) on the merge results 3D model finder result buffer.

## Parameters

### `MergeResultsContext3dmodId` *(in, AIL_ID)*

Specifies the identifier of the merge results 3D model finder context, which holds the settings used when merging. The context must have been previously allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_MERGE_RESULTS_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md).

### `Results3dmodIdArrayPtr` *(in, *AIL_ID)*

Accepts the address of one of the following: array of `AIL_ID` [optionally, in C++: a reference to a constant `std::vector<AIL_ID>`] (and a maximum array rank for C# of 1) — required array size: (`NumFinders`)

Specifies the address of the array of 3D model finder result buffer identifiers to merge. Each result buffer must have been previously allocated using [`M3dmodAllocResult`](../../Reference/3dmod/M3dmodAllocResult.md) with [`M_FIND_SURFACE_RESULT`](../../Reference/3dmod/M3dmodAllocResult.md) or [`M_FIND_PLANAR_SURFACE_RESULT`](../../Reference/3dmod/M3dmodAllocResult.md), and must have been populated by a call to [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) on the same scene.

### `NumFinders` *(in, AIL_INT)*

Specifies the number of result buffer identifiers in the array passed to [`Results3dmodIdArrayPtr`](../../Reference/3dmod/M3dmodMergeResults.md).

### `MergeResultsResult3dmodId` *(out, AIL_ID)*

Specifies the identifier of the merge results 3D model finder result buffer in which to store the merged results. The buffer must have been previously allocated using [`M3dmodAllocResult`](../../Reference/3dmod/M3dmodAllocResult.md) with [`M_MERGE_RESULTS_RESULT`](../../Reference/3dmod/M3dmodAllocResult.md).

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
