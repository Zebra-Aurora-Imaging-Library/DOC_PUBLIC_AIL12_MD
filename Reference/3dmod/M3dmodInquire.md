---
doctype: Reference
module: 3dmod
function: M3dmodInquire
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmod / M3dmodInquire"
json_schema: 1
---

# M3dmodInquire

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

> Inquire about a setting of a 3D model finder context.

## Syntax

```c
AIL_INT64 M3dmodInquire(
    AIL_ID    Context3dmodId,  //in
    AIL_INT64 Index,           //in
    AIL_INT64 InquireType,     //in
    void *    UserVarPtr       //out
)
```

## Description

This function inquires about a specified setting of a 3D model finder context.

To inquire about draw 3D model finder context settings, use [`M3dmodInquireDraw`](../../Reference/3dmod/M3dmodInquireDraw.md) instead.

## Parameters

### `Context3dmodId` *(in, AIL_ID)*

Specifies the identifier of the 3D model finder context about which to inquire information. The 3D model finder context must have been previously allocated on the required system using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_..._CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md) or [`M_MERGE_RESULTS_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md).

### `Index` *(in, AIL_INT64)*

Specifies what to inquire. Set this parameter to one of the following values.

*For specifying a general context or individual model*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_CONTEXT` |
| `M_CONTEXT` *(default)* | Specifies to inquire information about the 3D model finder context. |
| `0` | Specifies to inquire the 3D model defined in the context. Note that the model must have been added to the context, using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), prior to calling [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md) with this value. |

### `InquireType` *(in, AIL_INT64)*

Specifies the type of setting about which to inquire.

### `UserVarPtr` *(out, *void)*

Specifies the address in which to write the requested information. Since the [`M3dmodInquire`](../../Reference/3dmod/M3dmodInquire.md) function also returns the requested information, you can set this parameter to `M_NULL`.

## Parameter Associations

### For inquiring a find box, cylinder, rectangular plane, sphere, surface, planar surface, or merge results 3D model finder context

The following [`Context3dmodId`](../../Reference/3dmod/M3dmodInquire.md) and [`InquireType`](../../Reference/3dmod/M3dmodInquire.md) parameter settings can be specified for a 3D model finder context when [`Index`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_CONTEXT`](../../Reference/3dmod/M3dmodInquire.md) or [`M_DEFAULT`](../../Reference/3dmod/M3dmodInquire.md).

---

### `Find box 3D model finder context ID`

Specifies a find box 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_BOX_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations.

#### `M_DIRECTION_MODE`

Inquires how to interpret the reference direction ([`M_DIRECTION_REFERENCE_...`](../../Reference/3dmod/M3dmodInquire.md)).  For a find box 3D model finder context, this is only used when [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_AWAY_FROM_POSITION` | Specifies to interpret the reference direction as away from the position specified using [`M_DIRECTION_REFERENCE_...`](../../Reference/3dmod/M3dmodControl.md). |
| `M_TOWARDS_DIRECTION` *(default)* | Specifies to interpret the reference direction as towards the direction specified using[`M_DIRECTION_REFERENCE_...`](../../Reference/3dmod/M3dmodControl.md). |
| `M_TOWARDS_POSITION` | Specifies to interpret the reference direction as towards the position specified using[`M_DIRECTION_REFERENCE_...`](../../Reference/3dmod/M3dmodControl.md). |

#### `M_DIRECTION_REFERENCE_X`

Inquires the X-coordinate of the position, or the X-component of the vector, that determines the reference direction, depending on [`M_DIRECTION_MODE`](../../Reference/3dmod/M3dmodInquire.md).  For a find box 3D model finder context, this is only used when [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-coordinate of the position or the X-component of the vector. |

#### `M_DIRECTION_REFERENCE_Y`

Inquires the Y-coordinate of the position, or the Y-component of the vector, that determines the reference direction, depending on [`M_DIRECTION_MODE`](../../Reference/3dmod/M3dmodInquire.md).  For a find box 3D model finder context, this is only used when [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-coordinate of the position or the Y-component of the vector. |

#### `M_DIRECTION_REFERENCE_Z`

Inquires the Z-coordinate of the position, or the Z-component of the vector, that determines the reference direction, depending on [`M_DIRECTION_MODE`](../../Reference/3dmod/M3dmodInquire.md).  For a find box 3D model finder context, this is only used when [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Z-coordinate of the position or the Z-component of the vector. |

#### `M_FIT_DISTANCE`

Inquires the fit distance when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the fit distance. |

#### `M_FIT_DISTANCE_MODE`

Inquires how Aurora Imaging Library establishes the fit distance, which is used when determining whether points belong to a certain occurrence.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the fit distance. |
| `M_USER_DEFINED` | Specifies to use the value set with[`M_FIT_DISTANCE`](../../Reference/3dmod/M3dmodControl.md)as the fit distance. |

#### `M_FLOOR_DEFINED`

Inquires whether a floor plane has been defined using[`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md) with [`M_FLOOR`](../../Reference/3dmod/M3dmodCopy.md).

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that a floor plane has not been defined. |
| `M_TRUE` | Specifies that a floor plane has been defined. |

#### `M_NUMBER_MODELS`

Inquires the number of models in the context.

| Value | Description |
| --- | --- |
| `Value` | Specifies the number of models. |

#### `M_PREPROCESSED`

Inquires whether the find 3D model finder context is preprocessed. The context must be preprocessed (using [`M3dmodPreprocess`](../../Reference/3dmod/M3dmodPreprocess.md)) before calling [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md). After certain settings of the context are changed using [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md), a model is added or removed using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), or a floor plane is copied to the context using [`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md), this inquire type will indicate that the context is no longer in its preprocessed state.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the context is not preprocessed. |
| `M_TRUE` | Specifies that the context is preprocessed. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_AREA` | Specifies to sort results by the area of the occurrence. |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |
| `M_VOLUME` | Specifies to sort results by the volume of the occurrence. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) to complete the 3D model finder operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

---

### `Find cylinder 3D model finder context ID`

Specifies a find cylinder 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_CYLINDER_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations.

#### `M_FIT_DISTANCE`

Inquires the fit distance when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the fit distance. |

#### `M_FIT_DISTANCE_MODE`

Inquires how Aurora Imaging Library establishes the fit distance, which is used when determining whether points belong to a certain occurrence.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the fit distance. |
| `M_USER_DEFINED` | Specifies to use the value set with[`M_FIT_DISTANCE`](../../Reference/3dmod/M3dmodControl.md)as the fit distance. |

#### `M_FIT_NORMALS_DISTANCE`

Inquires the acceptable deviation between a given point's normal vector and the normal vector of the model at the same point, to decide which points are used when fitting.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the acceptable deviation from the normal vector of the model at the same point, in degrees. |

#### `M_NUMBER_MODELS`

Inquires the number of models in the context.

| Value | Description |
| --- | --- |
| `Value` | Specifies the number of models. |

#### `M_PERSEVERANCE`

Inquires the algorithm's search perseverance when searching for occurrences.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the algorithm's search perseverance, as a percentage. |

#### `M_PREPROCESSED`

Inquires whether the find 3D model finder context is preprocessed. The context must be preprocessed (using [`M3dmodPreprocess`](../../Reference/3dmod/M3dmodPreprocess.md)) before calling [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md). After certain settings of the context are changed using [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md), or a model is added or removed using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), this inquire type will indicate that the context is no longer in its preprocessed state.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the context is not preprocessed. |
| `M_TRUE` | Specifies that the context is preprocessed. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_AREA` | Specifies to sort results by the area of the occurrence. |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |
| `M_VOLUME` | Specifies to sort results by the volume of the occurrence. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) to complete the 3D model finder operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

---

### `Find rectangular plane 3D model finder context ID`

Specifies a find rectangular plane 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_RECTANGULAR_PLANE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations.

#### `M_FIT_DISTANCE`

Inquires the fit distance when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the fit distance. |

#### `M_FIT_DISTANCE_MODE`

Inquires how Aurora Imaging Library establishes the fit distance, which is used when determining whether points belong to a certain occurrence.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the fit distance. |
| `M_USER_DEFINED` | Specifies to use the value set with[`M_FIT_DISTANCE`](../../Reference/3dmod/M3dmodControl.md)as the fit distance. |

#### `M_NUMBER_MODELS`

Inquires the number of models in the context.

| Value | Description |
| --- | --- |
| `Value` | Specifies the number of models. |

#### `M_PREPROCESSED`

Inquires whether the find 3D model finder context is preprocessed. The context must be preprocessed (using [`M3dmodPreprocess`](../../Reference/3dmod/M3dmodPreprocess.md)) before calling [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md). After certain settings of the context are changed using [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md), or a model is added or removed using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), this inquire type will indicate that the context is no longer in its preprocessed state.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the context is not preprocessed. |
| `M_TRUE` | Specifies that the context is preprocessed. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_AREA` | Specifies to sort results by the area of the occurrence. |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) to complete the 3D model finder operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

---

### `Find sphere 3D model finder context ID`

Specifies a find sphere 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_SPHERE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations.

#### `M_FIT_DISTANCE`

Inquires the fit distance when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the fit distance. |

#### `M_FIT_DISTANCE_MODE`

Inquires how Aurora Imaging Library establishes the fit distance, which is used when determining whether points belong to a certain occurrence.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the fit distance. |
| `M_USER_DEFINED` | Specifies to use the value set with[`M_FIT_DISTANCE`](../../Reference/3dmod/M3dmodControl.md)as the fit distance. |

#### `M_FIT_ITERATIONS_MAX`

Inquires the maximum number of fit iterations to perform, when finding a sphere occurrence.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the maximum number of sphere fit iterations. |

#### `M_FIT_NORMALS_DISTANCE`

Inquires the acceptable deviation between a given point's normal vector and the normal vector of the model at the same point, to decide which points are used when fitting.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the acceptable deviation from the normal vector of the model at the same point, in degrees. |

#### `M_NUMBER_MODELS`

Inquires the number of models in the context.

| Value | Description |
| --- | --- |
| `Value` | Specifies the number of models. |

#### `M_PERSEVERANCE`

Inquires the algorithm's search perseverance when searching for occurrences.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the algorithm's search perseverance, as a percentage. |

#### `M_PREPROCESSED`

Inquires whether the find 3D model finder context is preprocessed. The context must be preprocessed (using [`M3dmodPreprocess`](../../Reference/3dmod/M3dmodPreprocess.md)) before calling [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md). After certain settings of the context are changed using [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md), or a model is added or removed using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), this inquire type will indicate that the context is no longer in its preprocessed state.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the context is not preprocessed. |
| `M_TRUE` | Specifies that the context is preprocessed. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_AREA` | Specifies to sort results by the area of the occurrence. |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |
| `M_VOLUME` | Specifies to sort results by the volume of the occurrence. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) to complete the 3D model finder operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

---

### `Find surface or planar surface 3D model finder context ID`

Specifies a find surface or planar surface 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_SURFACE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md) or [`M_FIND_PLANAR_SURFACE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations.

#### `M_CONVERSION_GAMMA`

Inquires whether to remove gamma correction before the match.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to remove gamma correction. |
| `M_ENABLE` | Specifies to remove gamma correction. |

#### `M_DIRECTION_REFERENCE_X`

Inquires the X-component of the vector that determines the reference direction.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-component of the vector. |

#### `M_DIRECTION_REFERENCE_Y`

Inquires the Y-component of the vector that determines the reference direction.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-component of the vector. |

#### `M_DIRECTION_REFERENCE_Z`

Inquires the Z-component of the vector that determines the reference direction.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Z-component of the vector. |

#### `M_EXHAUSTIVE_SEARCH`

Inquires whether to perform very robust but slow exhaustive searching.  Note that this inquire type is not available for find planar surface 3D model finder contexts.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable exhaustive searching. |
| `M_ENABLE` | Specifies to enable exhaustive searching. |

#### `M_FIT_DISTANCE`

Inquires the fit distance when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md).  Note that for a find surface or planar surface 3D model finder context, this is only used when [`M_FIT_DISTANCE_MODE`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dmod/M3dmodInquire.md) and [`M_SAVE_FIT_INFO`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the fit distance. |

#### `M_FIT_DISTANCE_MODE`

Inquires how Aurora Imaging Library establishes the fit distance, which is used when determining whether points belong to a certain occurrence.  > **Note:** Note that for a find surface or planar surface 3D model finder context, this is only used when [`M_SAVE_FIT_INFO`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the fit distance. |
| `M_USER_DEFINED` | Specifies to use the value set with[`M_FIT_DISTANCE`](../../Reference/3dmod/M3dmodControl.md)as the fit distance. |

#### `M_FLOOR_DEFINED`

Inquires whether a floor plane has been defined using[`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md) with [`M_FLOOR`](../../Reference/3dmod/M3dmodCopy.md).

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that a floor plane has not been defined. |
| `M_TRUE` | Specifies that a floor plane has been defined. |

#### `M_MERGE_RESULTS_COMPATIBLE`

Inquires whether to save the necessary data in preparation for a call to [`M3dmodMergeResults`](../../Reference/3dmod/M3dmodMergeResults.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to save the data. |
| `M_ENABLE` | Specifies to save the data. |

#### `M_MODEL_NORMAL_SEARCH_MODE`

Inquires the search mode for calculating model normals when the defined model has no normals component ([`M_COMPONENT_NORMALS_AIL`](../../Reference/buf/MbufAllocComponent.md)).

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value. |
| `M_AUTO` | Specifies to automatically set the search mode based on the point cloud's organization; either [`M_ORGANIZED`](../../Reference/3dmod/M3dmodInquire.md) if organized or [`M_TREE`](../../Reference/3dmod/M3dmodInquire.md) if unorganized. |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the model normals. |
| `M_TREE` | Specifies to use a KD tree search mode to determine the model normals. |

#### `M_NUMBER_MODELS`

Inquires the number of models in the context.

| Value | Description |
| --- | --- |
| `Value` | Specifies the number of models. |

#### `M_PERSEVERANCE`

Inquires the algorithm's search perseverance when searching for occurrences.  Note that this inquire type is not available for find planar surface 3D model finder contexts.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the algorithm's search perseverance, as a percentage. |

#### `M_PREPROCESSED`

Inquires whether the find 3D model finder context is preprocessed. The context must be preprocessed (using [`M3dmodPreprocess`](../../Reference/3dmod/M3dmodPreprocess.md)) before calling [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md). After certain settings of the context are changed using [`M3dmodControl`](../../Reference/3dmod/M3dmodControl.md), a model is added or removed using [`M3dmodDefine`](../../Reference/3dmod/M3dmodDefine.md), or a floor plane or resting plane is copied to the context using [`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md), this inquire type will indicate that the context is no longer in its preprocessed state.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the context is not preprocessed. |
| `M_TRUE` | Specifies that the context is preprocessed. |

#### `M_REFINE_REGISTRATION`

Inquires whether and how to perform refine registration of each occurrence found.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable refine registration. |
| `M_FIND_SURFACE_REFINEMENT_FAST` | Specifies to use a predefined registration context that prioritizes performance to fine-tune results. |
| `M_FIND_SURFACE_REFINEMENT_PRECISE` | Specifies to use a predefined registration context that prioritizes accuracy to fine-tune results. |
| `M_USER_DEFINED_REGISTRATION` | Specifies to use a custom registration context. |

#### `M_REMOVE_BACKGROUND`

Inquires whether to remove background points from the target point cloud before performing the match.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to remove background points. |
| `M_ENABLE` | Specifies to remove background points. |

#### `M_REMOVE_BACKGROUND_SEARCH_MODE`

Inquires the search mode for finding the background points when [`M_REMOVE_BACKGROUND`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically set the search mode based on the organization of the point clouds; either [`M_ORGANIZED`](../../Reference/3dmod/M3dmodInquire.md) if organized or [`M_TREE`](../../Reference/3dmod/M3dmodInquire.md) if unorganized. |
| `M_ORGANIZED` | Specifies to use the organizational structure of the point clouds to determine the background points. |
| `M_TREE` | Specifies to use a KD tree search mode to determine the background points. |

#### `M_REMOVE_FLOOR`

Inquires whether to remove floor points from the target point cloud before performing the match.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to remove floor points. |
| `M_ENABLE` | Specifies to remove floor points. |

#### `M_REMOVE_FLOOR_DIRECTION`

Inquires the direction, relative to the defined floor plane, in which to remove points when [`M_REMOVE_FLOOR`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_ABOVE` | Specifies to remove points above the floor plane. |
| `M_AUTO` *(default)* | Specifies to remove points in the direction with the least number of valid points. |
| `M_BELOW` | Specifies to remove points below the floor plane. |

#### `M_REMOVE_FLOOR_EXPECTED_PERCENTAGE`

Inquires the percentage of total points in the target point cloud that are expected to be floor points when [`M_REMOVE_FLOOR`](../../Reference/3dmod/M3dmodInquire.md) is enabled and [`M_REMOVE_FLOOR_OFFSET`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_AUTO_VALUE`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `5.0 <= Value < 100.0` *(default)* | Specifies the expected floor points, as a percentage. |

#### `M_REMOVE_FLOOR_OFFSET`

Inquires the offset, relative to the defined floor plane, within which to remove points when [`M_REMOVE_FLOOR`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies to automatically determine the offset within which to remove points. |
| `Value >= 0.0` | Specifies the offset within which to remove points. |

#### `M_REUSE_RESULT`

Inquires whether to reuse the result of the previous search at the beginning of the current search.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to reuse the previous result. |
| `M_ENABLE` | Specifies to reuse the previous result. |

#### `M_SAVE_FIT_INFO`

Inquires whether to enable the calculation of the root-mean square (RMS) error and the fit score.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable the calculation of the root-mean square (RMS) error and the fit score. |
| `M_ENABLE` | Specifies to enable the calculation of the root-mean square (RMS) error and the fit score. |

#### `M_SCENE_COMPLEXITY`

Inquires the complexity of the scene.  Note that this inquire type is not available for find planar surface 3D model finder contexts.

| Value | Description |
| --- | --- |
| `M_HIGH` | Specifies that the scene has a high complexity. |
| `M_LOW` | Specifies that the scene has a low complexity. |
| `M_MEDIUM` *(default)* | Specifies that the scene has a medium complexity. |

#### `M_SCENE_PROJECTION`

Inquires whether to apply occlusion handling to the model, which discards points of the model that are not visible to the 3D sensor at the position of the occurrence.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable occlusion handling. |
| `M_ENABLE` | Specifies to enable occlusion handling. |

#### `M_SCORE_MODE`

Inquires the mode with which to associate model and target points for score calculations.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value. |
| `M_FLEXIBLE` | Specifies to use the flexible mode when calculating the scores. |
| `M_STRICT` | Specifies to use the strict mode when calculating the scores. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NO_SORT` | Specifies not to sort the results; found occurrences are returned in an arbitrary order. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_COLOR` | Specifies to sort results by the color score. |
| `M_SCORE_FIT` | Specifies to sort results by the fit score. |
| `M_SCORE_GRIP_BEST` | Specifies to sort results by the best grip score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

#### `M_TIMEOUT`

Inquires the maximum amount of time for [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) to complete the 3D model finder operation before generating a time-out error.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no timeout value. |
| `Value > 0.0` | Specifies the timeout value, in msec. |

#### `M_USE_COLOR`

Inquires whether to use the color information of the model and scene when searching for surface occurrences.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to use the color information. |
| `M_ENABLE` | Specifies to use the color information. |

#### `M_USER_DEFINED_REGISTRATION_CONTEXT_ID`

Inquires the identifier of the internal registration context to use for fine tuning when [`M_REFINE_REGISTRATION`](../../Reference/3dmod/M3dmodControl.md)is set to[`M_USER_DEFINED_REGISTRATION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Registration context identifier` | Specifies the identifier of the internal registration context. Configure it using M3dregControl. |

---

### `Merge results 3D model finder context ID`

Specifies a merge results 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_MERGE_RESULTS_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodMergeResults`](../../Reference/3dmod/M3dmodMergeResults.md) operations.

#### `M_HANDLE_OVERLAPS`

Sets whether to detect and resolve occurrences from different finders that claim the same reserved points in the scene.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to detect or resolve overlapping occurrences. |
| `M_ENABLE` *(default)* | Specifies to detect and resolve overlapping occurrences from different finders. |

#### `M_SORT`

Inquires the sorting key for result retrieval.

| Value | Description |
| --- | --- |
| `M_CENTER_X` | Specifies to sort the results by the X-coordinate of the occurrence's center point. |
| `M_CENTER_Y` | Specifies to sort the results by the Y-coordinate of the occurrence's center point. |
| `M_CENTER_Z` | Specifies to sort the results by the Z-coordinate of the occurrence's center point. |
| `M_MAX_X` | Specifies to sort the results by the maximum X-coordinate of the occurrence. |
| `M_MAX_Y` | Specifies to sort the results by the maximum Y-coordinate of the occurrence. |
| `M_MAX_Z` | Specifies to sort the results by the maximum Z-coordinate of the occurrence. |
| `M_MIN_X` | Specifies to sort the results by the minimum X-coordinate of the occurrence. |
| `M_MIN_Y` | Specifies to sort the results by the minimum Y-coordinate of the occurrence. |
| `M_MIN_Z` | Specifies to sort the results by the minimum Z-coordinate of the occurrence. |
| `M_NO_SORT` | Specifies not to sort the results; found occurrences are returned in an arbitrary order. |
| `M_NUMBER_OF_POINTS` | Specifies to sort the results by the number of points in the occurrence. |
| `M_SCORE` *(default)* | Specifies to sort the results by the score. |
| `M_SCORE_COLOR` | Specifies to sort results by the color score. |
| `M_SCORE_FIT` | Specifies to sort results by the fit score. |
| `M_SCORE_GRIP_BEST` | Specifies to sort results by the best grip score. |
| `M_SCORE_TARGET` | Specifies to sort results by the target score. |

#### `M_SORT_DIRECTION`

Inquires whether results are sorted in ascending or descending order.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` *(default)* | Specifies to sort the results in descending order. |
| `M_SORT_UP` | Specifies to sort the results in ascending order. |

### For inquiring the type of model in a find 3D model finder context

The following [`Context3dmodId`](../../Reference/3dmod/M3dmodInquire.md) and [`InquireType`](../../Reference/3dmod/M3dmodInquire.md) parameter settings can be specified for a model in a 3D model finder context when [`Index`](../../Reference/3dmod/M3dmodInquire.md) is set to [`0`](../../Reference/3dmod/M3dmodInquire.md).

---

### `Find 3D model finder context ID with a model`

Specifies a find box, cylinder, rectangular plane, sphere, surface, or planar surface 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_..._CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a model.

#### `M_MODEL_TYPE`

Inquires the type of model in the find 3D model finder context.

| Value | Description |
| --- | --- |
| `M_BOX` | Specifies that the model is a nominal box model. |
| `M_BOX_RANGE` | Specifies that the model is a range-type box model. |
| `M_CYLINDER` | Specifies that the model is a nominal cylinder model. |
| `M_CYLINDER_RANGE` | Specifies that the model is a range-type cylinder model. |
| `M_RECTANGLE` | Specifies that the model is a nominal rectangular plane model. |
| `M_RECTANGLE_RANGE` | Specifies that the model is a range-type rectangular-plane model. |
| `M_SPHERE` | Specifies that the model is a nominal sphere model. |
| `M_SPHERE_RANGE` | Specifies that the model is a range-type sphere model. |
| `M_SURFACE` | Specifies that the model is a surface model, defined by a point cloud. |

### For inquiring a box, cylinder, rectangular plane, sphere, or surface 3D model

The following [`Context3dmodId`](../../Reference/3dmod/M3dmodInquire.md) and [`InquireType`](../../Reference/3dmod/M3dmodInquire.md) parameter settings can be specified for a box, cylinder, rectangular plane, sphere, or surface 3D model when [`Index`](../../Reference/3dmod/M3dmodInquire.md) is set to [`0`](../../Reference/3dmod/M3dmodInquire.md).

---

### `Find box 3D model finder context ID with a box model`

Specifies a find box 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_BOX_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a box model.

#### `M_ACCEPTANCE`

Inquires the acceptance level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies an acceptable score, as a percentage. |

#### `M_BOX_FACE_PARALLELISM_THRESHOLD`

Inquires the maximum shear angle allowed between adjacent rectangles for them to count as the same box.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 45.0` *(default)* | Specifies the maximum angle, in degrees. |

#### `M_BOX_FACE_PERPENDICULARITY_THRESHOLD`

Inquires the maximum deviation from 90 degrees allowed between adjacent rectangles for them to count as the same box.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the maximum angle, in degrees. |

#### `M_CERTAINTY`

Inquires the certainty level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the certainty level for the score, as a percentage. |

#### `M_COMPLETION_ANGLE_TOLERANCE`

Inquires the completion angular tolerance, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the completion angular tolerance, when only one box face (plane) is found. |

#### `M_COMPLETION_SIZE_X`

Inquires the length along X to use to establish the missing dimension, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_SAME_AS_NOMINAL` *(default)* | Specifies that the length along X, to use to establish the missing dimension, is the same as the nominal length in X of a nominal model. When searching for a range-type model, this corresponds to the middle of the specified size range ([`M_SIZE_X_MAX`](../../Reference/3dmod/M3dmodInquire.md) - [`M_SIZE_X_MIN`](../../Reference/3dmod/M3dmodInquire.md)). |
| `Value > 0.0` | Specifies the length along X to use to establish the missing dimension. |

#### `M_COMPLETION_SIZE_Y`

Inquires the length along Y to use to establish the missing dimension, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_SAME_AS_NOMINAL` *(default)* | Specifies that the length along Y, to use to establish the missing dimension, is the same as the nominal length in Y of a nominal model. When searching for a range-type model, this corresponds to the middle of the specified size range ([`M_SIZE_Y_MAX`](../../Reference/3dmod/M3dmodInquire.md) - [`M_SIZE_Y_MIN`](../../Reference/3dmod/M3dmodInquire.md)). |
| `Value > 0.0` | Specifies the length along Y to use to establish the missing dimension. |

#### `M_COMPLETION_SIZE_Z`

Inquires the length along Z to use to establish the missing dimension, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_SAME_AS_NOMINAL` *(default)* | Specifies that the length along Z, to use to establish the missing dimension, is the same as the nominal length in Z of a nominal model. When searching for a range-type model, this corresponds to the middle of the specified size range ([`M_SIZE_Z_MAX`](../../Reference/3dmod/M3dmodInquire.md) - [`M_SIZE_Z_MIN`](../../Reference/3dmod/M3dmodInquire.md)). |
| `Value > 0.0` | Specifies the length along Z to use to establish the missing dimension. |

#### `M_COMPLETION_TO_BACKGROUND`

Inquires whether the visible face could be extruded to a background plane to complete the box, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to complete the box using a background plane. |
| `M_ENABLE` *(default)* | Specifies to attempt to complete the box using a background plane. |

#### `M_COMPLETION_TO_STAIRCASE`

Inquires whether the visible face could be extruded to an edge of a staircase plane to complete the box, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to complete the box using a staircase plane. |
| `M_ENABLE` *(default)* | Specifies to attempt to complete the box using a staircase plane. |

#### `M_COMPLETION_TO_USER_SIZE`

Inquires whether the visible face could be extruded to the specified completion size to complete the box, when only one box face (plane) is found.  Note that the corresponding control type has no effect unless [`M_NUMBER_OF_VISIBLE_FACES_MIN`](../../Reference/3dmod/M3dmodInquire.md) is set to 1.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to complete the box using the completion size. |
| `M_ENABLE` *(default)* | Specifies to complete the box using the completion size. |

#### `M_COVERAGE_MAX`

Inquires the maximum expected model coverage.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum expected model coverage, as a percentage. |

#### `M_ELONGATION_MAX`

Inquires the maximum elongation of the box occurrence. The elongation is defined as the maximum side/minimum side.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that the box occurrence has no maximum elongation. |
| `Value > 1.0` | Specifies the box occurrence's maximum elongation, defined as maximum side / minimum side. |

#### `M_ELONGATION_MIN`

Inquires the minimum elongation of the box occurrence. The elongation is defined as the maximum side/minimum side.

| Value | Description |
| --- | --- |
| `Value >= 1.0` *(default)* | Specifies the box occurrence's minimum elongation, defined as maximum side / minimum side. |

#### `M_NORMAL_ANGLE_TOLERANCE`

Inquires the angular tolerance to use for [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md), when searching for box occurrences.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the normal angular tolerance, in degrees. |

#### `M_NORMAL_CONDITION`

Inquires whether to find only box occurrences that satisfy the specified condition, relative to the vector [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), or to find any box occurrence.

| Value | Description |
| --- | --- |
| `M_PARALLEL` | Specifies that the normal of one of the faces must be parallel to [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), within the specified angular tolerance. |
| `M_UNCONDITIONAL` *(default)* | Specifies that there is no constraint on the normal. |
| `M_VISIBLE_FACE_PARALLEL` | Specifies that the normal of one of the visible faces must be parallel to [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), within the specified angular tolerance. |

#### `M_NORMAL_X`

Inquires the X-component of the vector against which to compare box occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-component of the vector. |

#### `M_NORMAL_Y`

Inquires the Y-component of the vector against which to compare box occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-component of the vector. |

#### `M_NORMAL_Z`

Inquires the Z-component of the vector against which to compare box occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Z-component of the vector. |

#### `M_NUMBER`

Inquires the maximum number of occurrences for which to search.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies to find all occurrences. |
| `Value > 0` *(default)* | Specifies the number of occurrences for which to search. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points per occurrence found.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points per occurrence found. |

#### `M_NUMBER_OF_VISIBLE_FACES_MAX`

Inquires the maximum number of visible faces (planes) required for a box occurrence to be accepted.

| Value | Description |
| --- | --- |
| `1 <= Value <= 6` *(default)* | Specifies the maximum number of visible faces (planes) required for a box occurrence to be accepted. |

#### `M_NUMBER_OF_VISIBLE_FACES_MIN`

Inquires the minimum number of visible faces (planes) required for a box occurrence to be accepted. If set to 1, a box can be extruded from a single plane according to the completion constraints ([`M_COMPLETION_...`](../../Reference/3dmod/M3dmodInquire.md)) and the reference direction ([`M_DIRECTION_REFERENCE_...`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `1 <= Value <= 6` *(default)* | Specifies the maximum number of visible faces (planes) required for a box occurrence to be accepted. |

#### `M_PLANE_ACCEPTANCE`

Inquires the acceptance level used for individual faces of the box occurrence.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the acceptance level used for individual faces of the box occurrence. |

#### `M_PLANE_CERTAINTY`

Inquires the certainty level for individual faces of the box occurrence.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the certainty value for individual faces of the box occurrence. |

#### `M_PLANE_MAX_COVERAGE`

Inquires the maximum expected coverage for individual faces of the box occurrence.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum coverage for individual faces of the box occurrence. |

#### `M_POLARITY`

Inquires whether the normals should point inside or outside the box occurrence.

| Value | Description |
| --- | --- |
| `M_ANY` | Specifies that the normals can point inside or outside. |
| `M_INSIDE` | Specifies that the normals must point inside. |
| `M_OUTSIDE` | Specifies that the normals must point outside. |
| `M_SAME` *(default)* | Specifies that the normals can point either inside or outside, but the direction must be consistent for all faces. |

#### `M_SIZE_X`

Inquires the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected size along the X-axis. |

#### `M_SIZE_X_MAX`

Inquires the maximum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum size along the X-axis. |
| `Value > 0.0` | Specifies the maximum size along the X-axis. |

#### `M_SIZE_X_MIN`

Inquires the minimum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum size along the X-axis. |

#### `M_SIZE_Y`

Inquires the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis, changing its originally defined size.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected size along the Y-axis. |

#### `M_SIZE_Y_MAX`

Inquires the maximum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum size along the Y-axis. |
| `Value > 0.0` | Specifies the maximum size along the Y-axis. |

#### `M_SIZE_Y_MIN`

Inquires the minimum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum size along the Y-axis. |

#### `M_SIZE_Z`

Inquires the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its Z-axis, changing its originally defined size.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected size along the Z-axis. |

#### `M_SIZE_Z_MAX`

Inquires the maximum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Z-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum size along the Z-axis. |
| `Value > 0.0` | Specifies the maximum size along the Z-axis. |

#### `M_SIZE_Z_MIN`

Inquires the minimum size of a range-type box model ([`M_BOX_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Z-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum size along the Z-axis. |

#### `M_TOLERANCE_X`

Inquires the tolerance for the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the size along the X-axis. |
| `Value >= 0.0` | Specifies the tolerance for the size along the X-axis. |

#### `M_TOLERANCE_Y`

Inquires the tolerance for the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the size along the Y-axis. |
| `Value >= 0.0` | Specifies the tolerance for the size along the Y-axis. |

#### `M_TOLERANCE_Z`

Inquires the tolerance for the size of a nominal box model ([`M_BOX`](../../Reference/3dmod/M3dmodInquire.md)) along its Z-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the size along the Z-axis. |
| `Value >= 0.0` | Specifies the tolerance for the size along the Z-axis. |

---

### `Find cylinder 3D model finder context ID with a cylinder model`

Specifies a find cylinder 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_CYLINDER_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a cylinder model.

#### `M_ACCEPTANCE`

Inquires the acceptance level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies an acceptable score, as a percentage. |

#### `M_BASES`

Inquires whether the cylinder model includes bases.

| Value | Description |
| --- | --- |
| `M_WITH_BASES` | Specifies that the cylinder model includes bases. |
| `M_WITHOUT_BASES` | Specifies that the cylinder model does not include bases. |

#### `M_CERTAINTY`

Inquires the certainty level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the certainty level for the score, as a percentage. |

#### `M_COVERAGE_MAX`

Inquires the maximum expected model coverage.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum expected model coverage, as a percentage. |

#### `M_LENGTH`

Inquires the length of a nominal cylinder model ([`M_CYLINDER`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the length. |

#### `M_LENGTH_MAX`

Inquires the maximum length of a range-type cylinder model ([`M_CYLINDER_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum length. |
| `Value > 0.0` | Specifies the maximum length. |

#### `M_LENGTH_MIN`

Inquires the minimum length of a range-type cylinder model ([`M_CYLINDER_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum length. |

#### `M_MIN_SEPARATION_DISTANCE`

Inquires the minimum gap distance along the length of a cylinder before considering the cylinder as two separate occurrences of the cylinder model.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to split cylinders. |
| `Value > 0.0` | Specifies the minimum gap distance. |

#### `M_NUMBER`

Inquires the maximum number of occurrences for which to search.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies to find all occurrences. |
| `Value > 0` *(default)* | Specifies the number of occurrences for which to search. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points per occurrence found.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points per occurrence found. |

#### `M_RADIUS`

Inquires the radius of a nominal cylinder model ([`M_CYLINDER`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the radius of the model. |

#### `M_RADIUS_MAX`

Inquires the maximum radius of a range-type cylinder model ([`M_CYLINDER_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum radius. |
| `Value > 0.0` | Specifies the maximum radius. |

#### `M_RADIUS_MIN`

Inquires the minimum radius of a range-type cylinder model ([`M_CYLINDER_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum radius. |

#### `M_RESERVED_POINTS_DISTANCE`

Inquires the reserved distance around the occurrence, defined as a percentage of the radius. Points found in this area are not considered in the fit, and cannot be considered for other occurrences.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies the reserved points distance for the model, as a percentage of its radius. |

#### `M_TOLERANCE_LENGTH`

Inquires the tolerance for the length of a nominal cylinder model ([`M_CYLINDER`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the length. |
| `Value >= 0.0` | Specifies the tolerance for the length. |

#### `M_TOLERANCE_RADIUS`

Inquires the tolerance for the radius of a nominal cylinder model ([`M_CYLINDER`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the radius. |
| `Value >= 0.0` | Specifies the tolerance for the radius. |

---

### `Find rectangular plane 3D model finder context ID with a rectangular plane model`

Specifies a find rectangular plane 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_RECTANGULAR_PLANE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a rectangular plane model.

#### `M_ACCEPTANCE`

Inquires the acceptance level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies an acceptable score, as a percentage. |

#### `M_CERTAINTY`

Inquires the certainty level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the certainty level for the score, as a percentage. |

#### `M_COVERAGE_MAX`

Inquires the maximum expected model coverage.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum expected model coverage, as a percentage. |

#### `M_ELONGATION_MAX`

Inquires the maximum elongation of the rectangular plane occurrence. The elongation is defined as the maximum side/minimum side.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that the rectangular plane occurrence has no maximum elongation. |
| `Value > 1.0` | Specifies the rectangular plane occurrence's maximum elongation, defined as maximum side / minimum side. |

#### `M_ELONGATION_MIN`

Inquires the minimum elongation of the rectangular plane occurrence. The elongation is defined as the maximum side/minimum side.

| Value | Description |
| --- | --- |
| `Value >= 1.0` *(default)* | Specifies the rectangular plane occurrence's minimum elongation, defined as maximum side / minimum side. |

#### `M_NORMAL_ANGLE_TOLERANCE`

Inquires the angular tolerance to use for [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md), when searching for rectangular plane occurrences.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 90.0` *(default)* | Specifies the normal angular tolerance, in degrees. |

#### `M_NORMAL_CONDITION`

Inquires whether to find only rectangular plane occurrences that satisfy the specified condition, relative to the vector [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), or to find any rectangular plane occurrence.

| Value | Description |
| --- | --- |
| `M_PARALLEL` | Specifies that the normal of the rectangular plane must be parallel to the vector specified using [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), within the specified angular tolerance. |
| `M_PARALLEL_OR_PERPENDICULAR` | Specifies that the normal of the rectangular plane must be either parallel or perpendicular to the vector specified using [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), within the specified angular tolerance. |
| `M_PERPENDICULAR` | Specifies that the normal of the rectangular plane must be perpendicular to the vector specified using [`M_NORMAL_...`](../../Reference/3dmod/M3dmodInquire.md), within the specified angular tolerance. |
| `M_UNCONDITIONAL` *(default)* | Specifies that there is no constraint on the normal of the rectangular plane. |

#### `M_NORMAL_X`

Inquires the X-component of the vector against which to compare rectangular plane occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-component of the vector. |

#### `M_NORMAL_Y`

Inquires the Y-component of the vector against which to compare rectangular plane occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-component of the vector. |

#### `M_NORMAL_Z`

Inquires the Z-component of the vector against which to compare rectangular plane occurrences, as specified using [`M_NORMAL_CONDITION`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Z-component of the vector. |

#### `M_NUMBER`

Inquires the maximum number of occurrences for which to search.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies to find all occurrences. |
| `Value > 0` *(default)* | Specifies the number of occurrences for which to search. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points per occurrence found.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points per occurrence found. |

#### `M_SIZE_X`

Inquires the size of a nominal rectangular plane model ([`M_RECTANGLE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected size along the X-axis. |

#### `M_SIZE_X_MAX`

Inquires the maximum size of a range-type rectangular plane model ([`M_RECTANGLE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum size along the X-axis. |
| `Value > 0.0` | Specifies the maximum size along the X-axis. |

#### `M_SIZE_X_MIN`

Inquires the minimum size of a range-type rectangular plane model ([`M_RECTANGLE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum size along the X-axis. |

#### `M_SIZE_Y`

Inquires the size of a nominal rectangular plane model ([`M_RECTANGLE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected size along the Y-axis. |

#### `M_SIZE_Y_MAX`

Inquires the maximum size of a range-type rectangular plane model ([`M_RECTANGLE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum size along the Y-axis. |
| `Value > 0.0` | Specifies the maximum size along the Y-axis. |

#### `M_SIZE_Y_MIN`

Inquires the minimum size of a range-type rectangular plane model ([`M_RECTANGLE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum size along the Y-axis. |

#### `M_TOLERANCE_X`

Inquires the tolerance for the size of a nominal rectangular plane model ([`M_RECTANGLE`](../../Reference/3dmod/M3dmodInquire.md)) along its X-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the size along the X-axis. |
| `Value >= 0.0` | Specifies the tolerance for the size along the X-axis. |

#### `M_TOLERANCE_Y`

Inquires the tolerance for the size of a nominal rectangular plane model ([`M_RECTANGLE`](../../Reference/3dmod/M3dmodInquire.md)) along its Y-axis.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the size along the Y-axis. |
| `Value >= 0.0` | Specifies the tolerance for the size along the Y-axis. |

---

### `Find sphere 3D model finder context ID with a sphere model`

Specifies a find sphere 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_SPHERE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a sphere model.

#### `M_ACCEPTANCE`

Inquires the acceptance level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies an acceptable score, as a percentage. |

#### `M_CERTAINTY`

Inquires the certainty level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies the certainty level for the score, as a percentage. |

#### `M_COVERAGE_MAX`

Inquires the maximum expected model coverage.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum expected model coverage, as a percentage. |

#### `M_NUMBER`

Inquires the maximum number of occurrences for which to search.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies to find all occurrences. |
| `Value > 0` *(default)* | Specifies the number of occurrences for which to search. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points per occurrence found.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points per occurrence found. |

#### `M_RADIUS`

Inquires the radius of a nominal sphere model ([`M_SPHERE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the expected radius. |

#### `M_RADIUS_MAX`

Inquires the maximum radius of a range-type sphere model ([`M_SPHERE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the maximum radius. |
| `Value > 0.0` | Specifies the maximum radius. |

#### `M_RADIUS_MIN`

Inquires the minimum radius of a range-type sphere model ([`M_SPHERE_RANGE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `Value >= 0.0` | Specifies the minimum radius. |

#### `M_RESERVED_POINTS_DISTANCE`

Inquires the reserved distance around the occurrence, defined as a percentage of the radius. Points found in this area are not considered in the fit, and cannot be considered for other occurrences.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies the reserved points distance for the model, as a percentage of its radius. |

#### `M_TOLERANCE_RADIUS`

Inquires the tolerance for the radius of a nominal sphere model ([`M_SPHERE`](../../Reference/3dmod/M3dmodInquire.md)).

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies no constraint on the radius. |
| `Value >= 0.0` | Specifies the tolerance for the radius. |

---

### `Find surface or planar surface 3D model finder context ID with a surface model`

Specifies a find surface or planar surface 3D model finder context, allocated using [`M3dmodAlloc`](../../Reference/3dmod/M3dmodAlloc.md) with [`M_FIND_SURFACE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md) or [`M_FIND_PLANAR_SURFACE_CONTEXT`](../../Reference/3dmod/M3dmodAlloc.md), and used in [`M3dmodFind`](../../Reference/3dmod/M3dmodFind.md) operations. It must contain a surface model.

#### `M_ACCEPTANCE`

Inquires the acceptance level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies an acceptable score, as a percentage. |

#### `M_ACCEPTANCE_COLOR`

Inquires the acceptance level for the color score.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the acceptance level for the color score, as a percentage. |

#### `M_ACCEPTANCE_TARGET`

Inquires the acceptance level for the target score.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies the acceptance level for the target score, as a percentage. |

#### `M_CERTAINTY`

Inquires the certainty level for the score.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 100.0` *(default)* | Specifies the certainty level for the score, as a percentage. |

#### `M_COVERAGE_MAX`

Inquires the maximum expected model coverage.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum expected model coverage, as a percentage. |

#### `M_COVERAGE_MODEL_PROJECTION_MIN`

Inquires the minimum coverage of the complete model by the projected and self-occluded model at the position of an occurrence.  Note that this inquire type is only available for find surface 3D model finder contexts and only when [`M_SCENE_PROJECTION`](../../Reference/3dmod/M3dmodInquire.md) is set to [`M_ENABLE`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the minimum coverage of the complete model by the projected and self-occluded model at the position of an occurrence. |

#### `M_FIT_SCORE_MIN`

Inquires the minimum expected occurrence fit score. Note that the corresponding control type has no effect unless [`M_SAVE_FIT_INFO`](../../Reference/3dmod/M3dmodInquire.md)is set to[`M_ENABLE`](../../Reference/3dmod/M3dmodInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the minimum expected fit score. |

#### `M_MODEL_PLANES_OCCLUSION_MODE`

Inquires the occlusion level of the planar regions of the model in the scene.  Note that this inquire type is only available for find planar surface 3D model finder contexts.

| Value | Description |
| --- | --- |
| `M_HIGH` | Specifies a high model plane occlusion. |
| `M_LOW` *(default)* | Specifies a low model plane occlusion. |
| `M_MEDIUM` | Specifies a medium model plane occlusion. |
| `M_VERY_HIGH` | Specifies a very high model plane occlusion. |

#### `M_MODEL_RANGE_SIZE_X`

Inquires the size in X of the range component of the model point cloud.  Note that you can use this value to allocate an image buffer of an appropriate size to pass to [`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md) with [`M_GRIP_LABEL_IMAGE`](../../Reference/3dmod/M3dmodCopy.md) or [`M_WEIGHT_IMAGE`](../../Reference/3dmod/M3dmodCopy.md).

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the X-size, in pixels. |

#### `M_MODEL_RANGE_SIZE_Y`

Inquires the size in Y of the range component of the model point cloud.  Note that you can use this value to allocate an image buffer of an appropriate size to pass to [`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md) with [`M_GRIP_LABEL_IMAGE`](../../Reference/3dmod/M3dmodCopy.md) or [`M_WEIGHT_IMAGE`](../../Reference/3dmod/M3dmodCopy.md).

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the Y-size, in pixels. |

#### `M_MODEL_RESOLUTION`

Inquires the resolution of the model when it was originally defined (before preprocessing); the resolution is expressed as the average distance between points.

| Value | Description |
| --- | --- |
| `Value > 0.0` | Specifies the resolution of the defined model, where the resolution is expressed as the average distance between points. |

#### `M_NUMBER`

Inquires the maximum number of occurrences for which to search.

| Value | Description |
| --- | --- |
| `M_ALL` | Specifies to find all occurrences. |
| `Value > 0` *(default)* | Specifies the number of occurrences for which to search. |

#### `M_NUMBER_OF_POINTS_MIN`

Inquires the minimum number of points per occurrence found.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of points per occurrence found. |

#### `M_NUMBER_RESTING_PLANE`

Inquires the number of resting planes defined using [`M3dmodCopy`](../../Reference/3dmod/M3dmodCopy.md) with [`M_RESTING_PLANE`](../../Reference/3dmod/M3dmodCopy.md).

| Value | Description |
| --- | --- |
| `0 <= Value <= 1` | Specifies the number of resting planes. |

#### `M_REMOVE_OUTLIERS`

Inquires whether to perform outlier removal on the model.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform outlier removal on the model. |
| `M_ENABLE` | Specifies to perform outlier removal on the model. |

#### `M_REMOVE_OUTLIERS_SEARCH_MODE`

Inquires the search mode for finding outliers when [`M_REMOVE_OUTLIERS`](../../Reference/3dmod/M3dmodInquire.md) is enabled.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically set the search mode based on the point cloud's organization; either [`M_ORGANIZED`](../../Reference/3dmod/M3dmodInquire.md) if organized or [`M_TREE`](../../Reference/3dmod/M3dmodInquire.md) if unorganized. |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the outliers. |
| `M_TREE` | Specifies to use a KD tree search mode to determine the outliers. |

#### `M_RESTING_PLANE_ANGLE_TOLERANCE`

Inquires the angular tolerance for the resting plane constraint.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 180.0` *(default)* | Specifies the angular tolerance, in degrees. |

#### `M_SEARCH_POINT_RESOLUTION`

Inquires the resolution of the target point cloud (scene), where the resolution is expressed as the average distance between points.

| Value | Description |
| --- | --- |
| `M_SAME_AS_MODEL` *(default)* | Specifies that the target point cloud (scene) has the same resolution as the model. |
| `Value > 0` | Specifies the expected resolution of the target point cloud (scene), where the resolution is expressed as the average distance between points. |

#### `M_TARGET_PLANES_OCCLUSION_MODE`

Inquires the target occlusion level when a planar region of the model is a portion of a planar region of an object in the scene.  Note that this inquire type is only available for find planar surface 3D model finder contexts.

| Value | Description |
| --- | --- |
| `M_HIGH` | Specifies a high target plane occlusion. |
| `M_LOW` *(default)* | Specifies a low target plane occlusion. |
| `M_MEDIUM` | Specifies a medium target plane occlusion. |
| `M_VERY_HIGH` | Specifies a very high target plane occlusion. |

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
