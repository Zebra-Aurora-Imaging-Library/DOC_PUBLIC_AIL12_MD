---
doctype: Reference
module: 3dmod
function: M3dmodSave
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmod / M3dmodSave"
json_schema: 1
---

# M3dmodSave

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

> Save a 3D model finder context to a file.

## Syntax

```c
void M3dmodSave(
    AIL_CONST_TEXT_PTR FileName,        //in
    AIL_ID             Context3dmodId,  //in
    AIL_INT64          ControlFlag      //in
)
```

## Description

This function saves all the information about a previously allocated draw, find, or merge results 3D model finder context to disk.

To load a saved context, use either [`M3dmodRestore`](../../Reference/3dmod/M3dmodRestore.md) or [`M3dmodStream`](../../Reference/3dmod/M3dmodStream.md).

## Parameters

### `FileName` *(in, AIL_CONST_TEXT_PTR)*

Specifies the name and path of the file in which to save the 3D model finder context; it is recommended that you use the M3DMOD file extension for easier use with other Aurora Imaging software products. The function internally handles the opening and closing of this file. If this file already exists, it will be overwritten.

This parameter can be set to one of the following values:

*For specifying the file name and path*

| Value | Description |
| --- | --- |
| `M_INTERACTIVE` | Opens the **File Save As** dialog box from which you can interactively specify the drive, directory, and name of the file. |
| `"FileName"` | Specifies the drive, directory, and name of the file (for example, _"C:\mydirectory\myfile"_). The recommended extension is M3DMOD.<br/>To specify a file on a remote computer (under Distributed Aurora Imaging Library), prefix the specified file name string with `"remote:///"` (for example, `"remote:///C:\mydirectory\myfile"`). |

### `Context3dmodId` *(in, AIL_ID)*

Specifies the identifier of the 3D model finder context to save. The context must have been successfully allocated (using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md)) prior to calling this function.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.
