---
doctype: Reference
module: 3dmeas
function: M3dmeasCopy
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmeas / M3dmeasCopy"
json_schema: 1
---

# M3dmeasCopy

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

> Copy a path or template to or from a 3D measurement context.

## Syntax

```c
void M3dmeasCopy(
    AIL_ID    SrcAilObjectId,  //in
    AIL_INT64 SrcIndex,        //in
    AIL_ID    DstAilObjectId,  //out
    AIL_INT64 DstIndex,        //in
    AIL_INT64 CopyType,        //in
    AIL_INT64 ControlFlag      //in
)
```

## Description

This function copies a path or template between a 3D measurement context and a 3D geometry object. You can copy a path from a path or path corner 3D measurement context or a template from a template 3D measurement context to a 3D geometry object. You can also copy a 3D geometry into a path or path corner 3D measurement context or a template 3D measurement context, replacing the path or template previously defined using [`M3dmeasDefine`](../../Reference/3dmeas/M3dmeasDefine.md). This allows you to update the path or template of a context without deleting it and re-adding it, which would require re-applying control settings.

## Parameters

### `SrcAilObjectId` *(in, AIL_ID)*

Specifies the identifier of the source 3D measurement context or 3D geometry object.

### `SrcIndex` *(in, AIL_INT64)*

Specifies the index of the path or template in the source 3D measurement context.

### `DstAilObjectId` *(out, AIL_ID)*

Specifies the identifier of the destination 3D measurement context or 3D geometry object.

### `DstIndex` *(in, AIL_INT64)*

Specifies the index of the path or template in the destination 3D measurement context.

### `CopyType` *(in, AIL_INT64)*

Specifies the type of copy operation to perform.

### `ControlFlag` *(in, AIL_INT64)*

Reserved for future expansion and must be set to `M_DEFAULT`.

## Parameter Associations

### For specifying the copy type

---

### `M_GEOMETRY_PATH`

Specifies to copy the path to or from the specified path or path corner 3D measurement context.

#### `3D line geometry object ID from which to copy`

Specifies the identifier of a 3D line geometry object from which to copy the path. The 3D geometry object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_GEOMETRY`](../../Reference/3dgeo/M3dgeoAlloc.md) and defined as a line.

| Value | Description |
| --- | --- |
| `M_PATH_INDEX` | Specifies the path. |

#### `Path 3D measurement context ID from which to copy`

Specifies the identifier of a path 3D measurement context from which to copy the path.

| Value | Description |
| --- | --- |
| `M_PATH_INDEX` | Specifies the path. |

#### `Path corner 3D measurement context ID from which to copy`

Specifies the identifier of a path corner 3D measurement context from which to copy the path.

| Value | Description |
| --- | --- |
| `M_PATH_INDEX` | Specifies the path. |

---

### `M_GEOMETRY_TEMPLATE`

Specifies to copy the template to or from the specified template 3D measurement context.

#### `3D line geometry object ID from which to copy`

Specifies the identifier of a 3D line geometry object from which to copy the template. The 3D geometry object must have been previously allocated using [`M3dgeoAlloc`](../../Reference/3dgeo/M3dgeoAlloc.md) with [`M_GEOMETRY`](../../Reference/3dgeo/M3dgeoAlloc.md) and defined as a line.

| Value | Description |
| --- | --- |
| `M_TEMPLATE_INDEX` | Specifies the template. |

#### `Template 3D measurement context ID from which to copy`

Specifies the identifier of a template 3D measurement context from which to copy the template.

| Value | Description |
| --- | --- |
| `M_TEMPLATE_INDEX` | Specifies the template. |
