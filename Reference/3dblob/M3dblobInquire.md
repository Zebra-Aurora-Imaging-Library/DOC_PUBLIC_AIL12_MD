---
doctype: Reference
module: 3dblob
function: M3dblobInquire
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dblob / M3dblobInquire"
json_schema: 1
---

# M3dblobInquire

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

> Inquire about a 3D blob analysis context or result buffer setting.

## Syntax

```c
AIL_INT64 M3dblobInquire(
    AIL_ID    ContextOrResult3dblobId,  //in
    AIL_INT64 LabelOrIndex,             //in
    AIL_INT64 InquireType,              //in
    void *    UserVarPtr                //out
)
```

## Description

This function inquires about a specified setting of a 3D blob analysis context or result buffer.

To inquire about draw 3D blob analysis settings for [`M3dblobDraw3d`](../../Reference/3dblob/M3dblobDraw3d.md), use [`M3dblobInquireDraw`](../../Reference/3dblob/M3dblobInquireDraw.md) instead.

## Parameters

### `ContextOrResult3dblobId` *(in, AIL_ID)*

Specifies the identifier of the 3D blob analysis context or result buffer to inquire.

### `LabelOrIndex` *(in, AIL_INT64)*

Specifies that you are inquiring about a global setting of the 3D blob analysis context or result buffer.

*For specifying what to inquire*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value.<br/>If a 3D blob analysis context is specified, same as [`M_CONTEXT`](../../Reference/3dblob/M3dblobInquire.md).<br/>If a 3D blob analysis result buffer is specified, same as [`M_GENERAL`](../../Reference/3dblob/M3dblobInquire.md). |
| `M_CONTEXT` | Specifies to inquire a general setting of a 3D blob analysis context. |
| `M_GENERAL` | Specifies to inquire a general setting of a 3D blob analysis result buffer. |

### `InquireType` *(in, AIL_INT64)*

Specifies the type of setting about which to inquire.

### `UserVarPtr` *(out, *void)*

Specifies the address in which to write the requested information. Since the [`M3dblobInquire`](../../Reference/3dblob/M3dblobInquire.md) function also returns the requested information, you can set this parameter to `M_NULL`.

## Parameter Associations

### For inquiring a 3D blob analysis context

For the following inquire types, the [`ContextOrResult3dblobId`](../../Reference/3dblob/M3dblobInquire.md) parameter must specify a 3D blob analysis context.

---

### `Calculate 3D blob analysis context ID`

Specifies a calculate 3D blob analysis context. allocated using [`M3dblobAlloc`](../../Reference/3dblob/M3dblobAlloc.md) with [`M_CALCULATE_CONTEXT`](../../Reference/3dblob/M3dblobAlloc.md), and used in [`M3dblobCalculate`](../../Reference/3dblob/M3dblobCalculate.md) operations.

#### `M_BOUNDING_BOX`

Inquires whether to calculate the axis-aligned bounding box and its related Ferets ([`M_FERET_...`](../../Reference/3dblob/M3dblobGetResult.md)).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the axis-aligned bounding box and its related Ferets. |
| `M_ENABLE` | Specifies to calculate the axis-aligned bounding box and its related Ferets. |

#### `M_CENTROID`

Inquires whether to calculate the centroid.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the centroid. |
| `M_ENABLE` | Specifies to calculate the centroid. |

#### `M_FERET_CONTACT_POINTS`

Inquires whether to save the contact points at each Feret; the contact points are the coordinates of the Feret diameter's start and end points.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to save the contact points at each Feret. |
| `M_ENABLE` | Specifies to save the contact points at each Feret. |

#### `M_FERET_GENERAL`

Inquires whether to calculate the Feret along a custom direction specified with [`M_FERET_GENERAL`](../../Reference/3dblob/M3dblobInquire.md) + [`M_FERET_DIRECTION_...`](../../Reference/3dblob/M3dblobInquire.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the Feret along a custom direction. |
| `M_ENABLE` | Specifies to calculate the Feret along a custom direction. |

#### `M_FERET_MAX_DIAMETER`

Inquires whether to calculate the longest Feret.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the longest Feret. |
| `M_ENABLE` | Specifies to calculate the longest Feret. |

#### `M_FERET_MIN_DIAMETER`

Inquires whether to calculate the shortest Feret.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the shortest Feret. |
| `M_ENABLE` | Specifies to calculate the shortest Feret. |

#### `M_FERET_PRECISION`

Inquires the accuracy when calculating the minimum and maximum Feret directions.

| Value | Description |
| --- | --- |
| `0.0 < Value < 90.0` *(default)* | Specifies the precision (in degrees). |

#### `M_LINEARITY`

Inquires whether to calculate the degree to which the blobs are linear.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the linearity. |
| `M_ENABLE` | Specifies to calculate the linearity. |

#### `M_MOMENT_ORDER`

Inquires the order up to which moments are calculated.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the moment order. |

#### `M_MOMENTS`

Inquires whether to calculate all moments up to [`M_MOMENT_ORDER`](../../Reference/3dblob/M3dblobInquire.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the moments. |
| `M_ENABLE` | Specifies to calculate the moments. |

#### `M_NEAREST_BLOB`

Inquires whether to calculate features related to the nearest blob.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate features related to the nearest blob. |
| `M_ENABLE` | Specifies to calculate features related to the nearest blob. |

#### `M_PCA`

Inquires whether to calculate the principal components, which are used in a principal component analysis (PCA) or when calculating [`M_PCA_BOX`](../../Reference/3dblob/M3dblobInquire.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the principal components. |
| `M_ENABLE` | Specifies to calculate the principal components. |

#### `M_PCA_BOX`

Inquires whether to calculate the PCA-aligned bounding box and its related Ferets.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the PCA-aligned bounding box and its related Ferets. |
| `M_ENABLE` | Specifies to calculate the PCA-aligned bounding box and its related Ferets. |

#### `M_PLANARITY`

Inquires whether to calculate the degree to which the blobs are planar.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the planarity. |
| `M_ENABLE` | Specifies to calculate the planarity. |

#### `M_SEMI_ORIENTED_BOX`

Inquires whether to calculate the semi-oriented bounding box and its related Ferets.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the semi-oriented bounding box and its related Ferets. |
| `M_ENABLE` | Specifies to calculate the semi-oriented bounding box and its related Ferets. |

#### `M_SEMI_ORIENTED_BOX_ROTATION_AXIS`

Inquires the axis with which to align the semi-oriented bounding box, when [`M_SEMI_ORIENTED_BOX`](../../Reference/3dblob/M3dblobInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_AXIS_X` | Specifies to align the semi-oriented bounding box with the X-axis. |
| `M_AXIS_Y` | Specifies to align the semi-oriented bounding box with the Y-axis. |
| `M_AXIS_Z` *(default)* | Specifies to align the semi-oriented bounding box with the Z-axis. |
| `M_PRINCIPAL_AXIS_1` | Specifies to align the semi-oriented bounding box with the first principal axis. |
| `M_PRINCIPAL_AXIS_2` | Specifies to align the semi-oriented bounding box with the second principal axis. |
| `M_PRINCIPAL_AXIS_3` | Specifies to align the semi-oriented bounding box with the third principal axis. |

---

### `Segmentation 3D blob analysis context ID`

Specifies a segmentation 3D blob analysis context. allocated using [`M3dblobAlloc`](../../Reference/3dblob/M3dblobAlloc.md) with [`M_SEGMENTATION_CONTEXT`](../../Reference/3dblob/M3dblobAlloc.md), and used in [`M3dblobSegment`](../../Reference/3dblob/M3dblobSegment.md) operations.

#### `M_COLOR_DISTANCE_MAX`

Inquires the maximum difference between the color of two points for them to be considered neighbors.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies not to consider the color. |
| `Value > 0.0` | Specifies the maximum color difference. |

#### `M_COLOR_DISTANCE_MODE`

Inquires how to calculate the difference in color between two points.

| Value | Description |
| --- | --- |
| `M_EUCLIDEAN` *(default)* | Specifies to use the Euclidean distance to calculate the color difference. |
| `M_MANHATTAN` | Specifies to use the Manhattan distance to calculate the color difference. |

#### `M_CUSTOM_DISTANCE_COMPONENT`

Inquires whether to use an extra component during the segmentation.

| Value | Description |
| --- | --- |
| `M_COMPONENT_CONFIDENCE` | Specifies that the component stores confidence information for the[`M_COMPONENT_RANGE`](../../Reference/3dblob/M3dblobControl.md)or [`M_COMPONENT_DISPARITY`](../../Reference/3dblob/M3dblobControl.md)component of the container. |
| `M_COMPONENT_COORDINATE_MAP_A_AIL` | Specifies that the component stores the A coordinate map provided by the camera. |
| `M_COMPONENT_COORDINATE_MAP_B_AIL` | Specifies that the component stores the B coordinate map provided by the camera. |
| `M_COMPONENT_CUSTOM + n` | Specifies that the component has a custom component type, identified by _n_, where n can be a value between 0 and 254. |
| `M_COMPONENT_DISPARITY` | Specifies that the component stores a disparity map. |
| `M_COMPONENT_INFRARED` | Specifies that the component stores an intensity image of infrared light. |
| `M_COMPONENT_INTENSITY` | Specifies that the component stores an intensity image of visible light. |
| `M_COMPONENT_METADATA` | Specifies that the component stores metadata information. |
| `M_COMPONENT_MULTISPECTRAL` | Specifies that the component stores an intensity image where each band represents the intensity of a specific wavelength of light. |
| `M_COMPONENT_RANGE` | Specifies that the component stores 3D distance/position information. |
| `M_COMPONENT_REFLECTANCE` | Specifies that the component stores a reflectance map. |
| `M_COMPONENT_REGION_AIL` | Specifies that the component stores a region of interest (ROI) for the[`M_COMPONENT_RANGE`](../../Reference/3dblob/M3dblobControl.md) component of the container. |
| `M_COMPONENT_SCATTER` | Specifies that the component stores a scatter map. |
| `M_COMPONENT_ULTRAVIOLET` | Specifies that the component stores an intensity image of ultraviolet light. |
| `M_COMPONENT_UNDEFINED` | Specifies that the component stores information of an unknown type. |
| `M_NULL` *(default)* | Specifies that there is no custom component. |
| `Bit-encoded value that represents the component` | Specifies an encoded value that represents the component type, or, if a macro was used, the macro used and the component's index or Aurora Imaging Library identifier.  You can use the **M_COMPONENT_EXTRACT_VALUE** macro to retrieve the component type, or, if a macro was used, the component's index or Aurora Imaging Library identifier.  To retrieve the type of macro that was used to pass the component, use the **M_COMPONENT_EXTRACT_FLAG** macro, which returns **M_COMPONENT_BY_ID_FLAG** or **M_COMPONENT_BY_INDEX_FLAG**; 0 is returned if no macro was used.  Note that the encoded value can be passed wherever the component can be expressed using its type or using a macro (for example, [`Component`](../../Reference/buf/MbufInquireContainer.md) parameter of [`MbufInquireContainer`](../../Reference/buf/MbufInquireContainer.md)). |

#### `M_CUSTOM_DISTANCE_MAX`

Inquires the maximum difference within which two points are considered neighbors in the custom component.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that there is no custom component. |
| `Value > 0.0` | Specifies the maximum difference between points in the custom component. |

#### `M_GLOBAL_NORMAL_DISTANCE_MAX`

Inquires the maximum angle between the normal of a point and a blob's average normal, for the point to be added to the blob.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies not to consider the angle. |
| `0.0 < Value <= 180.0` | Specifies the maximum angle, in degrees. |

#### `M_GLOBAL_PLANE_DISTANCE_MAX`

Inquires the maximum distance between a point and a blob's average plane, for the point to be added to the blob.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies not to consider the distance. |
| `Value > 0.0` | Specifies the maximum distance. |

#### `M_MAX_DISTANCE`

Inquires the maximum distance within which two points are considered neighbors.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that there is no maximum distance. |
| `Value > 0.0` | Specifies the maximum distance. |

#### `M_MAX_DISTANCE_MODE`

Inquires whether to use, for the maximum distance between points, the value set with [`M_MAX_DISTANCE`](../../Reference/3dblob/M3dblobInquire.md) or an automatic threshold.

| Value | Description |
| --- | --- |
| `M_AUTO` | Specifies to automatically calculate the maximum distance. |
| `M_USER_DEFINED` *(default)* | Specifies to use the value set with [`M_MAX_DISTANCE`](../../Reference/3dblob/M3dblobInquire.md). |

#### `M_MAXIMUM_NUMBER_NEIGHBORS`

Inquires the maximum number of neighbors to consider at each point.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the maximum number of neighbor points. |

#### `M_NEIGHBOR_SEARCH_MODE`

Inquires the search mode for finding the neighbors of a point.

| Value | Description |
| --- | --- |
| `M_MESH` | Specifies to use the point cloud's mesh component to determine the neighbors of a point. |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the neighbors of a point. |
| `M_TREE` *(default)* | Specifies to use a KD tree search mode to determine a point's neighbors. |

#### `M_NEIGHBORHOOD_ORGANIZED_SIZE`

Inquires the neighborhood size, when finding the neighbors of a point in an organized point cloud.  This inquire type is supported only when using an organized point cloud and only if [`M_NEIGHBOR_SEARCH_MODE`](../../Reference/3dblob/M3dblobInquire.md) is set to [`M_ORGANIZED`](../../Reference/3dblob/M3dblobInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 3` | Specifies the organized neighborhood size, in number of pixels; the specified value must be an odd number. |

#### `M_NORMAL_DISTANCE_MAX`

Inquires the maximum angle between normal vectors within which two points are considered neighbors.  This inquire type is available when an [`M_COMPONENT_NORMALS_AIL`](../../Reference/buf/MbufAllocComponent.md) component exists in the source container.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies not to consider the normals. |
| `0.0 < Value <= 180.0` | Specifies the maximum angle, in degrees. |

#### `M_NORMAL_DISTANCE_MAX_MODE`

Inquires whether to use, for the maximum angle between normal vectors, the value set with [`M_NORMAL_DISTANCE_MAX`](../../Reference/3dblob/M3dblobInquire.md) or an automatic threshold.

| Value | Description |
| --- | --- |
| `M_AUTO` | Specifies to automatically calculate the maximum angle. |
| `M_USER_DEFINED` *(default)* | Specifies to use the value set with [`M_NORMAL_DISTANCE_MAX`](../../Reference/3dblob/M3dblobInquire.md). |

#### `M_NORMAL_DISTANCE_MODE`

Inquires how to calculate the angle difference between the normal vectors of two points.

| Value | Description |
| --- | --- |
| `M_DIRECTION` *(default)* | Specifies to calculate the angle from 0 to 180 degrees. |
| `M_ORIENTATION` | Specifies to calculate the angle from 0 to 90 degrees; when specified, this control value considers flipped normals to be the same. |

#### `M_NUMBER_OF_POINTS_MAX`

Inquires the maximum number of points for a blob to be considered valid.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that there is no maximum number of points. |
| `Value > 0` | Specifies the maximum number of points. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points for a blob to be considered valid.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points. |

#### `M_RELABEL_CONSECUTIVE`

Inquires whether to force the labels to be consecutive from 1 to [`M_MAX_LABEL_VALUE`](../../Reference/3dblob/M3dblobGetResult.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to force the labels to be consecutive. |
| `M_ENABLE` | Specifies to force the labels to be consecutive. |

#### `M_SEGMENTATION_MODE`

Inquires the type of segmentation to perform.

| Value | Description |
| --- | --- |
| `M_EUCLIDEAN` *(default)* | Specifies to segment the point cloud based on the (Euclidean) distance between points. |
| `M_LABEL_IMAGE` | Specifies to copy a label image into the specified result buffer ([`M3dblobSegment`](../../Reference/3dblob/M3dblobSegment.md)). |
| `M_WHOLE_IMAGE` | Specifies to group all valid points into a single blob, which allows you to perform calculations on the entire point cloud. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dblobSegment`](../../Reference/3dblob/M3dblobSegment.md) to complete the blob segmentation operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

### For inquiring a 3D blob analysis result buffer

For the following inquire type, the [`ContextOrResult3dblobId`](../../Reference/3dblob/M3dblobInquire.md) parameter must specify a 3D blob analysis result buffer.

---

### `Segmentation 3D blob analysis result ID, for general results`

Specifies a segmentation 3D blob analysis result buffer, allocated using [`M3dblobAllocResult`](../../Reference/3dblob/M3dblobAllocResult.md) with [`M_SEGMENTATION_RESULT`](../../Reference/3dblob/M3dblobAllocResult.md), and used to store [`M3dblobSegment`](../../Reference/3dblob/M3dblobSegment.md) results.

#### `M_INDEX_MODE`

Inquires how to interpret the [`LabelOrIndex`](../../Reference/blob/MblobGetResult.md) parameter in all functions (including this function and, for example, [`M3dblobGetResult`](../../Reference/3dblob/M3dblobGetResult.md)) that use the 3D blob analysis result buffer.

| Value | Description |
| --- | --- |
| `M_INDEX` | Specifies that the index will be passed directly to the function's [`LabelOrIndex`](../../Reference/blob/MblobGetResult.md) parameter, without any macros. |
| `M_LABEL` | Specifies that the label will be passed directly to the function's [`LabelOrIndex`](../../Reference/blob/MblobGetResult.md) parameter, without any macros. |
| `M_USE_MACRO` | Specifies that the values passed to the [`LabelOrIndex`](../../Reference/blob/MblobGetResult.md) parameter of the function can be the macros [`M_BLOB_INDEX()`](../../Reference/3dblob/M3dblobControl.md) or [`M_BLOB_LABEL()`](../../Reference/3dblob/M3dblobControl.md). |

### Combination Constants — For specifying the maximum distance to the nearest blob

> *Optional.*

> **Usage:** You can add the following value to the above-mentioned value to get the maximum distance to the nearest blob.

#### `M_MAX_DISTANCE`

Inquires the maximum distance within which Aurora Imaging Library considers a nearby blob to be the closest.

### Combination Constants — For specifying the Feret direction

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned value to get the direction along which to calculate [`M_FERET_GENERAL`](../../Reference/3dblob/M3dblobInquire.md).

#### `M_FERET_DIRECTION_X`

Inquires the X-component of the direction vector.

#### `M_FERET_DIRECTION_Y`

Inquires the Y-component of the direction vector.

#### `M_FERET_DIRECTION_Z`

Inquires the Z-component of the direction vector.

### Combination Constants — For inquiring about the default value

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to get information about the default value of an inquire type, regardless of the current value of the inquire type.

#### `M_DEFAULT`

Inquires the default value of the specified inquire type.

#### `M_IS_SET_TO_DEFAULT`

Inquires whether the specified inquire type is set to its default value.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the inquire type is not set to its default value. |
| `M_TRUE` | Specifies that the inquire type is set to its default value. |

### Combination Constants — For inquiring whether an inquire type has a default value or whether it is supported

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to determine whether an inquire type has a default value or whether it is supported.

#### `M_HAS_DEFAULT`

Inquires whether the specified inquire type has a default value.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the inquire type does not have a default value. |
| `M_TRUE` | Specifies that the inquire type has a default value. |

#### `M_SUPPORTED`

Inquires whether the specified inquire type is supported.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the inquire type is not supported. |
| `M_TRUE` | Specifies that the inquire type is supported. |

### Combination Constants — For specifying the data type

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to cast the requested information to the required data type.

#### `M_TYPE_AIL_DOUBLE`

Casts the requested information to an _AIL_DOUBLE_.

#### `M_TYPE_AIL_FLOAT`

Casts the requested information to an _AIL_FLOAT_.

#### `M_TYPE_AIL_INT`

Casts the requested information to an _AIL_INT_.

#### `M_TYPE_AIL_INT32`

Casts the requested information to an _AIL_INT32_.

#### `M_TYPE_AIL_INT64`

Casts the requested information to an _AIL_INT64_.

## Return Value

**Type:** `AIL_INT64`

The returned value is the requested information, cast to an _AIL_INT64_. If the requested information does not fit into an _AIL_INT64_, this function will return `M_NULL` or truncate the information.

In this case, you must set [`LabelOrIndex`](../../Reference/3dblob/M3dblobInquire.md) to [`M_CONTEXT`](../../Reference/3dblob/M3dblobInquire.md) or [`M_DEFAULT`](../../Reference/3dblob/M3dblobInquire.md).
