---
doctype: Reference
module: 3dim
function: M3dimGet
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dim / M3dimGet"
json_schema: 1
---

# M3dimGet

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

> Get valid points or other component values from a container's point cloud or depth map, or get values from a depth map image.

## Syntax

```c
AIL_INT M3dimGet(
    AIL_ID       ContainerOrImageBufId,      //in
    AIL_INT64    Component,                  //in
    AIL_INT      ArraySize,                  //in
    AIL_INT64    Options,                    //in
    AIL_DOUBLE * DstCoord1OrPackedArrayPtr,  //out
    AIL_DOUBLE * DstCoord2ArrayPtr,          //out
    AIL_DOUBLE * DstCoord3ArrayPtr           //out
)
```

## Description

This function returns a component's values that correspond to valid points in the source point cloud or depth map container, or it returns valid values in a depth map image, excluding invalid points and points outside a region of interest (if the depth map image buffer is associated with an ROI).

When copying from a floating-point buffer to an integer array, the values are truncated. If the source buffer depth is greater than that of the destination array, the most significant bits are truncated when the data is copied into the destination.

For a depth map image, you can limit this function's results to a region of the depth map image buffer using a region of interest (ROI) set using [`MbufSetRegion`](../../Reference/buf/MbufSetRegion.md). The ROI must be defined in raster format ([`M_RASTER`](../../Reference/buf/MbufInquire.md) or [`M_VECTOR_AND_RASTER`](../../Reference/buf/MbufInquire.md)). An error is generated if the ROI is only in vector format ([`M_VECTOR`](../../Reference/buf/MbufInquire.md)).

To get all the coordinates stored in a component, regardless of the corresponding confidence score, use [`MbufGet`](../../Reference/buf/MbufGet.md).

## Parameters

### `ContainerOrImageBufId` *(in, AIL_ID)*

Specifies the identifier of the source point cloud container, depth map container, or depth map image buffer.

The point cloud or depth map container must have been previously allocated using [`MbufAllocContainer`](../../Reference/buf/MbufAllocContainer.md) with [`M_PROC`](../../Reference/buf/MbufAllocContainer.md).

The point cloud container must be 3D-processable (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_PROCESSABLE`](../../Reference/buf/MbufInquireContainer.md)).

The depth map container must store data in a 3D-processable depth map format (that is, if you call [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md) with [`M_3D_PROCESSABLE_DEPTH_MAP`](../../Reference/buf/MbufInquireContainer.md), the function returns [`M_TRUE`](../../Reference/buf/MbufInquireContainer.md)).

The image buffer must be a 1-band, 8-bit, 16-bit, or 32-bit unsigned buffer, and must contain a fully corrected depth map (that is, if you call [`McalInquire`](../../Reference/cal/McalInquire.md) with [`M_DEPTH_MAP`](../../Reference/cal/McalInquire.md), the function returns [`M_TRUE`](../../Reference/cal/McalInquire.md)). If you specify an image buffer that has an ROI associated with it, the ROI must be in raster format; otherwise, you will get an error.

### `Component` *(in, AIL_INT64)*

Specifies the component from which to get values. The specified component must be of the same size as that of [`M_COMPONENT_RANGE`](../../Reference/3dim/M3dimGet.md), and must be an 8-bit, 16-bit or 32-bit image buffer. If the required component is not the same size, use [`MbufGet`](../../Reference/buf/MbufGet.md) instead.

When [`ContainerOrImageBufId`](../../Reference/3dim/M3dimGet.md) is a depth map image buffer, you must set [`Component`](../../Reference/3dim/M3dimGet.md) to `M_DEFAULT`.

*For specifying a component by its identifier or index*

Use the following settings to specify a component using its identifier or index. An error is generated if there is no component in the container matching the specified identifier or index.

| Value | Description |
| --- | --- |
| `M_COMPONENT_BY_ID` | Specifies the component, in the container, that has the specified buffer identifier. |
| `M_COMPONENT_BY_INDEX` | Specifies the component, in the container, at the specified index. |

*For specifying a component by its component type*

Use the following settings to specify a component by its component type, which identifies what kind of information the component stores.

| Value | Description |
| --- | --- |
| `M_COMPONENT_COORDINATE_MAP_A_AIL` | Specifies that the component stores the A coordinate map provided by the camera. When using [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md) with a projective map, this component can be used instead of the column index of each corresponding pixel and will result in a better representation of the camera's lens model when generating X-coordinates.A coordinate map component is associated with a range component in the same container when there is only one range component and only one type of each coordinate map component in that container.Note that this component is only available if it is provided by the camera. For more information refer to your cameras manual. |
| `M_COMPONENT_COORDINATE_MAP_B_AIL` | Specifies that the component stores the B coordinate map provided by the camera. When using [`MbufConvert3d`](../../Reference/buf/MbufConvert3d.md) with a projective map, this component can be used instead of the row index of each corresponding pixel and will result in a better representation of the camera's lens model when generating Y-coordinates.A coordinate map component is associated with a range component in the same container when there is only one range component and only one type of each coordinate map component in that container.Note that this component is only available if it is provided by the camera. For more information refer to your cameras manual. |
| `M_COMPONENT_CUSTOM + n` | Specifies that the component has a custom component type, identified by _n_, where n can be a value between 0 and 254.You can use custom component types to identify components which store information that does not fit one of the standard component types. In addition, some cameras transmit components with custom component types. Refer to your camera manual to determine what type of information is stored in transmitted components. |
| `M_COMPONENT_DISPARITY` | Specifies that the component stores a disparity map. Each pixel of a disparity map indicates the apparent distance (typically measured in pixel units) between where an object appears in the left and right images captured by a stereoscopic camera. |
| `M_COMPONENT_INFRARED` | Specifies that the component stores an intensity image of infrared light. |
| `M_COMPONENT_INTENSITY` | Specifies that the component stores an intensity image of visible light. |
| `M_COMPONENT_METADATA` | Specifies that the component stores metadata information. Metadata components are used by Aurora Imaging Library internally. Typically, you should ignore metadata components in your application. |
| `M_COMPONENT_MULTISPECTRAL` | Specifies that the component stores an intensity image where each band represents the intensity of a specific wavelength of light. Unlike an intensity component, a multispectral component might include information about non-visible light. |
| `M_COMPONENT_REFLECTANCE` | Specifies that the component stores a reflectance map. Each pixel of a reflectance map indicates how much of the light hitting an object at that location is reflected back. Typically, this is an intensity image of the light spectrum used by a 3D sensor to detect 3D distance/position information. Typically, if the map was generated by a laser profiler, each row indicates the detected intensity of the laser for a single scan. |
| `M_COMPONENT_REGION_AIL` | Specifies that the component stores a region of interest (ROI) for the[`M_COMPONENT_RANGE`](../../Reference/3dim/M3dimGet.md) component of the container. 3D image processing functions will only operate on points inside the ROI. Only depth map containers can have a region component.A region component is associated with a range component in the same container when there is only one range component and no other region components in that container. |
| `M_COMPONENT_SCATTER` | Specifies that the component stores a scatter map. Each pixel of a scatter map indicates how much of the light hitting an object at that location is detected scattering beneath the object's surface. |
| `M_COMPONENT_ULTRAVIOLET` | Specifies that the component stores an intensity image of ultraviolet light. |
| `M_COMPONENT_UNDEFINED` | Specifies that the component stores information of an unknown type. |
| `M_COMPONENT_CONFIDENCE` | Specifies that the component stores confidence information for the[`M_COMPONENT_RANGE`](../../Reference/3dim/M3dimGet.md) component of the container. Coordinates associated with the confidence value 0 are considered invalid data and will not be used by 3D image processing functions. |
| `M_COMPONENT_NORMALS_AIL` | Specifies that the component stores normals information for each point in the [`M_COMPONENT_RANGE`](../../Reference/3dim/M3dimGet.md)component of the container. |
| `M_COMPONENT_RANGE` | Specifies that the component stores 3D position information. This is a 3-band buffer that stores coordinates of 3D points. |

### `ArraySize` *(in, AIL_INT)*

Specifies the maximum number of elements that the arrays can hold.

If the specified [`ArraySize`](../../Reference/3dim/M3dimGet.md) is larger than the number of points written, the rest of the array is left unchanged; if [`ArraySize`](../../Reference/3dim/M3dimGet.md) is less than the number of points available, the points are written up to the specified [`ArraySize`](../../Reference/3dim/M3dimGet.md).

When determining the required size of the arrays for subsequent calls to [`M3dimGet`](../../Reference/3dim/M3dimGet.md), set this parameter to `M_NULL`.

### `Options` *(in, AIL_INT64)*

Specifies additional options.

*For specifying the storage format*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_PLANAR` |
| `M_PACKED` | Specifies to store the component data in a packed format. |
| `M_PLANAR` *(default)* | Specifies to store the component data in a planar format. |

### `DstCoord1OrPackedArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT8` [optionally, in C++: a reference to a `std::vector<AIL_UINT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT16` [optionally, in C++: a reference to a `std::vector<AIL_UINT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT32` [optionally, in C++: a reference to a `std::vector<AIL_UINT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT8` [optionally, in C++: a reference to a `std::vector<AIL_INT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT16` [optionally, in C++: a reference to a `std::vector<AIL_INT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT32` [optionally, in C++: a reference to a `std::vector<AIL_INT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)

Specifies the address of the user array in which to store the retrieved data. This array can hold the values of the specified point cloud or depth map's component, or a packed array of all the data. For instance, a depth map's 3 bands of coordinate data, if packed, is stored in the array in an interleaved manner (for example, XYZ XYZ XYZ...).

When determining the required size of this array for subsequent calls to [`M3dimGet`](../../Reference/3dim/M3dimGet.md), set this parameter to `M_NULL`.

### `DstCoord2ArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT8` [optionally, in C++: a reference to a `std::vector<AIL_UINT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT16` [optionally, in C++: a reference to a `std::vector<AIL_UINT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT32` [optionally, in C++: a reference to a `std::vector<AIL_UINT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT8` [optionally, in C++: a reference to a `std::vector<AIL_INT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT16` [optionally, in C++: a reference to a `std::vector<AIL_INT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT32` [optionally, in C++: a reference to a `std::vector<AIL_INT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)

Specifies the address of the user array in which to store the retrieved data. If the component is 3-band and [`Options`](../../Reference/3dim/M3dimGet.md) is set to [`M_PLANAR`](../../Reference/3dim/M3dimGet.md), the pointer passed to [`DstCoord2ArrayPtr`](../../Reference/3dim/M3dimGet.md) must be valid. If the component is 1-band or [`Options`](../../Reference/3dim/M3dimGet.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimGet.md), set [`DstCoord2ArrayPtr`](../../Reference/3dim/M3dimGet.md) to `M_NULL`.

When determining the required size of this array for subsequent calls to [`M3dimGet`](../../Reference/3dim/M3dimGet.md), set this parameter to [`M_NULL`](../../Reference/3dim/M3dimGet.md).

### `DstCoord3ArrayPtr` *(out, *AIL_DOUBLE)*

Accepts the address of one of the following:

- array of `AIL_DOUBLE` [optionally, in C++: a reference to a `std::vector<AIL_DOUBLE>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_FLOAT` [optionally, in C++: a reference to a `std::vector<AIL_FLOAT>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT8` [optionally, in C++: a reference to a `std::vector<AIL_UINT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT16` [optionally, in C++: a reference to a `std::vector<AIL_UINT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_UINT32` [optionally, in C++: a reference to a `std::vector<AIL_UINT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT8` [optionally, in C++: a reference to a `std::vector<AIL_INT8>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT16` [optionally, in C++: a reference to a `std::vector<AIL_INT16>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)
- array of `AIL_INT32` [optionally, in C++: a reference to a `std::vector<AIL_INT32>`] (and a maximum array rank for C# of 1) — required array size: (`ArraySize`)

Specifies the address of the user array in which to store the retrieved data. If the component is 3-band and [`Options`](../../Reference/3dim/M3dimGet.md) is set to [`M_PLANAR`](../../Reference/3dim/M3dimGet.md), the pointer passed to [`DstCoord3ArrayPtr`](../../Reference/3dim/M3dimGet.md) must be valid. If the component is 1-band or [`Options`](../../Reference/3dim/M3dimGet.md) is set to [`M_PACKED`](../../Reference/3dim/M3dimGet.md), set [`DstCoord3ArrayPtr`](../../Reference/3dim/M3dimGet.md) to `M_NULL`.

When determining the required size of this array for subsequent calls to [`M3dimGet`](../../Reference/3dim/M3dimGet.md), set this parameter to [`M_NULL`](../../Reference/3dim/M3dimGet.md).

## Return Value

**Type:** `AIL_INT`

The returned value is the number of entries written into the array(s). If [`DstCoord1OrPackedArrayPtr`](../../Reference/3dim/M3dimGet.md), [`DstCoord2ArrayPtr`](../../Reference/3dim/M3dimGet.md) and [`DstCoord3ArrayPtr`](../../Reference/3dim/M3dimGet.md) are set to `M_NULL`, [`M3dimGet`](../../Reference/3dim/M3dimGet.md) returns the required size of the array(s) for subsequent calls to the function.

## Type-specific versions of the function when using a C compiler

```c
AIL_INT M3dimGetDouble(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_DOUBLE *DstCoord1OrPackedArrayPtr, AIL_DOUBLE *DstCoord2ArrayPtr, AIL_DOUBLE *DstCoord3ArrayPtr)
AIL_INT M3dimGetFloat(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_FLOAT *DstCoord1OrPackedArrayPtr, AIL_FLOAT *DstCoord2ArrayPtr, AIL_FLOAT *DstCoord3ArrayPtr)
AIL_INT M3dimGetUint32(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_UINT32 *DstCoord1OrPackedArrayPtr, AIL_UINT32 *DstCoord2ArrayPtr, AIL_UINT32 *DstCoord3ArrayPtr)
AIL_INT M3dimGetUint16(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_UINT16 *DstCoord1OrPackedArrayPtr, AIL_UINT16 *DstCoord2ArrayPtr, AIL_UINT16 *DstCoord3ArrayPtr)
AIL_INT M3dimGetUint8(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_UINT8 *DstCoord1OrPackedArrayPtr, AIL_UINT8 *DstCoord2ArrayPtr, AIL_UINT8 *DstCoord3ArrayPtr)
AIL_INT M3dimGetInt32(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_INT32 *DstCoord1OrPackedArrayPtr, AIL_INT32 *DstCoord2ArrayPtr, AIL_INT32 *DstCoord3ArrayPtr)
AIL_INT M3dimGetInt16(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_INT16 *DstCoord1OrPackedArrayPtr, AIL_INT16 *DstCoord2ArrayPtr, AIL_INT16 *DstCoord3ArrayPtr)
AIL_INT M3dimGetInt8(AIL_ID ContainerOrImageBufId, AIL_INT64 Component, AIL_INT ArraySize, AIL_INT64 Options, AIL_INT8 *DstCoord1OrPackedArrayPtr, AIL_INT8 *DstCoord2ArrayPtr, AIL_INT8 *DstCoord3ArrayPtr)
```
