---
doctype: Reference
module: 3dim
function: M3dimInquire
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dim / M3dimInquire"
json_schema: 1
---

# M3dimInquire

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

> Inquire about a 3D image processing context or result buffer.

## Syntax

```c
AIL_INT64 M3dimInquire(
    AIL_ID    Context3dimId,  //in
    AIL_INT64 InquireType,    //in
    void *    UserVarPtr      //out
)
```

## Description

This function inquires about a specified setting of a 3D image processing context or lattice 3D image processing result buffer.

## Parameters

### `Context3dimId` *(in, AIL_ID)*

Specifies the identifier of the 3D image processing context or result buffer about which to inquire information.

### `InquireType` *(in, AIL_INT64)*

Specifies the setting to inquire.

### `UserVarPtr` *(out, *void)*

Specifies the address in which to write the requested information. Since the [`M3dimInquire`](../../Reference/3dim/M3dimInquire.md) function also returns the requested information, you can set this parameter to `M_NULL` when the return type is _AIL_INT_.

## Parameter Associations

### For inquiring about a 3D image processing context or result buffer

To inquire about a 3D image processing context or lattice 3D image processing result buffer, set the [`Context3dimId`](../../Reference/3dim/M3dimInquire.md) and [`InquireType`](../../Reference/3dim/M3dimInquire.md) parameters to one of the following.

---

### `Calculate map size context ID`

Specifies a calculate map size 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_CALCULATE_MAP_SIZE_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimCalculateMapSize`](../../Reference/3dim/M3dimCalculateMapSize.md) operations.

#### `M_CALCULATE_MODE`

Inquires whether the source point cloud container is organized.

| Value | Description |
| --- | --- |
| `M_ORGANIZED` | Specifies an organized point cloud. |
| `M_UNORGANIZED` *(default)* | Specifies an unorganized point cloud. |

#### `M_PIXEL_ASPECT_RATIO`

Inquires the pixel aspect ratio of the depth map.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies an aspect ratio for the depth map's pixels. |
| `M_NULL` | Specifies that other data determines the pixel aspect ratio, such as the values set with [`M_PIXEL_SIZE_X`](../../Reference/3dim/M3dimInquire.md) and [`M_PIXEL_SIZE_Y`](../../Reference/3dim/M3dimInquire.md). |

#### `M_PIXEL_SIZE_CONSTRAINT`

Inquires how to calculate the depth map pixel sizes to fit the required pixel aspect ratio ([`M_PIXEL_ASPECT_RATIO`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_INCREASE_PIXEL_SIZE` | Specifies to calculate the pixel sizes such that the pixel size in one dimension is the same as in the source container and the pixel size in the other dimension is increased to fit the required pixel aspect ratio. |
| `M_PRESERVE_WORLD_AREA` *(default)* | Specifies to calculate the pixel sizes such that the area of a pixel is the same as in the source container. |
| `M_REDUCE_PIXEL_SIZE` | Specifies to calculate the pixel sizes such that the pixel size in one dimension is the same as in the source container and the pixel size in the other dimension is decreased to fit the required pixel aspect ratio. |

#### `M_PIXEL_SIZE_X`

Inquires the length in X of one pixel in the depth map.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimCalculateMapSize`](../../Reference/3dim/M3dimCalculateMapSize.md) will compute the pixel size in X. |
| `Value > 0.0` | Specifies the length in X of one pixel in the depth map, in world units. |

#### `M_PIXEL_SIZE_Y`

Inquires the length in Y of one pixel in the depth map.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimCalculateMapSize`](../../Reference/3dim/M3dimCalculateMapSize.md) will compute the pixel size in Y. |
| `Value > 0.0` | Specifies the length in Y of one pixel in the depth map, in world units. |

#### `M_SIZE_X`

Inquires the image size of the depth map along the X dimension.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimCalculateMapSize`](../../Reference/3dim/M3dimCalculateMapSize.md) will compute the image size of the depth map in X. |
| `Value > 0` | Specifies the image size of the depth map in X, in pixel units. |

#### `M_SIZE_Y`

Inquires the image size of the depth map along the Y dimension.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimCalculateMapSize`](../../Reference/3dim/M3dimCalculateMapSize.md) will compute the image size of the depth map in Y. |
| `Value > 0` | Specifies the image size of the depth map in Y, in pixel units. |

---

### `Fill gaps context ID`

Specifies a fill gaps 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_FILL_GAPS_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimFillGaps`](../../Reference/3dim/M3dimFillGaps.md) operations.

#### `M_FILL_BORDER`

Inquires whether to propagate the boundary value across each gap that touches the image border.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to fill gaps that touch the image border. |
| `M_REPLICATE` *(default)* | Specifies to propagate the unique gap boundary value across each gap that touches the image border, replacing gap pixels up to the image border. |

#### `M_FILL_MODE`

Inquires the mode in which to fill gaps in depth maps.

| Value | Description |
| --- | --- |
| `M_X_THEN_Y` *(default)* | Specifies that each depth map row is analyzed so that gap pixels in each row are filled, and then each column is analyzed to fill the remaining gaps. |
| `M_Y_THEN_X` | Specifies that each depth map column is analyzed so that gap pixels in each column are filled, and then each row is analyzed to fill the remaining gaps. |

#### `M_FILL_SHARP_ELEVATION`

Inquires which boundary to use to fill sharp elevation gaps in depth maps.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to fill sharp elevation gaps. |
| `M_MAX` | Specifies to set the destination pixel(s) to the maximum value of the two pixels on either side of the gap. |
| `M_MIN` | Specifies to set the destination pixel(s) to the minimum value of the two pixels on either side of the gap. |

#### `M_FILL_SHARP_ELEVATION_DEPTH`

Inquires the threshold used to differentiate between gradual elevation gaps and sharp elevation gaps in the depth map.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that the threshold is infinite. |
| `Value >= 0.0` | Specifies the threshold, in pixel or world units, depending on the units specified with [`M_INPUT_UNITS`](../../Reference/3dim/M3dimInquire.md). |

#### `M_FILL_THRESHOLD_X`

Inquires the maximum X-size of gaps that will be filled.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies no maximum in the X-direction. |
| `Value >= 0.0` | Specifies the maximum X-size, in pixel or world units, depending on the units specified with [`M_INPUT_UNITS`](../../Reference/3dim/M3dimInquire.md). |

#### `M_FILL_THRESHOLD_Y`

Inquires the maximum Y-size of gaps that will be filled.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies no maximum in the Y-direction. |
| `Value >= 0.0` | Specifies the maximum Y-size, in pixel or world units, depending on the units specified with [`M_INPUT_UNITS`](../../Reference/3dim/M3dimInquire.md). |

#### `M_INPUT_UNITS`

Inquires the units with which to interpret [`M_FILL_SHARP_ELEVATION_DEPTH`](../../Reference/3dim/M3dimInquire.md), [`M_FILL_THRESHOLD_X`](../../Reference/3dim/M3dimInquire.md), and [`M_FILL_THRESHOLD_Y`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `M_PIXEL` | Specifies to interpret the values in pixel units. |
| `M_WORLD` *(default)* | Specifies to interpret the values in world units. |

---

### `Filter context ID`

Specifies a filter 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_FILTER_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimFilter`](../../Reference/3dim/M3dimFilter.md) operations.

#### `M_DISTANCE_WEIGHT`

Inquires the amount of smoothing. A larger value applies more smoothing than a smaller value.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the amount of smoothing. |

#### `M_FILTER_MODE`

Inquires the type of smoothing operation to perform.

| Value | Description |
| --- | --- |
| `M_SMOOTH_BILATERAL` *(default)* | Specifies to smooth the point cloud using a bilateral filter. |
| `M_SMOOTH_MLS` | Specifies to smooth the point cloud using a moving least squares (MLS) filter. |

#### `M_NORMALS_CONTEXT_ID`

Inquires the identifier of the internal normals context. The internal context is used to set the neighborhood of a point, and, if normals are computed, it specifies the normals' orientation.

| Value | Description |
| --- | --- |
| `Normals context identifier` | Specifies the identifier of the internal normals context. |

#### `M_NORMALS_WEIGHT_FACTOR`

Inquires how well edges are preserved for an [`M_SMOOTH_BILATERAL`](../../Reference/3dim/M3dimInquire.md) operation. A smaller value results in more edge preservation.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies how well edges are preserved for a bilateral smoothing operation. |

#### `M_USE_SOURCE_NORMALS`

Inquires whether to use the source point cloud's normals information, stored in the source container's [`M_COMPONENT_NORMALS_AIL`](../../Reference/buf/MbufAllocComponent.md) component.

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies not to use source normals information. |
| `M_TRUE` *(default)* | Specifies to use source normals information. |

#### `M_WEIGHT_MODE`

Inquires how the Gaussian weights are determined in the smoothing calculation set with [`M_FILTER_MODE`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `M_ABSOLUTE` | Specifies to use the distance Gaussian weight directly, without applying a multiplying factor. |
| `M_RELATIVE` *(default)* | Specifies to compute and apply a multiplying factor to the distance Gaussian weight. |

---

### `Lattice context ID`

Specifies a lattice 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_LATTICE_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimLattice`](../../Reference/3dim/M3dimLattice.md) operations.

#### `M_FRACTION_OF_POINTS`

Inquires the ratio of the total number of required (non-empty) cells to the total number of valid points in the point cloud.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 1.0` *(default)* | Specifies the ratio of required (non-empty) cells to the total number of valid points. |

#### `M_FRACTION_OF_POINTS_TOLERANCE`

Inquires the tolerance to use for [`M_FRACTION_OF_POINTS`](../../Reference/3dim/M3dimInquire.md) when calculating the lattice.

| Value | Description |
| --- | --- |
| `0.0 < Value < 1.0` *(default)* | Specifies the tolerance for the number of required (non-empty) cells. |

#### `M_LATTICE_MODE`

Inquires the mode with which to calculate the lattice.

| Value | Description |
| --- | --- |
| `M_FRACTION_OF_POINTS` *(default)* | Specifies to calculate a lattice that divides points into cells based on the required ratio of non-empty cells to the number of valid points in the point cloud. |
| `M_SPARSITY_CHANGE` | Specifies to calculate a lattice that divides points into cells based on a plateau of sparsity changes as the grid size increases. |

#### `M_RELATIVE_CELL_SIZE_X`

Inquires the proportion of the cell size along the X dimension relative to the cell sizes along the Y and Z dimensions.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along X. |
| `Value > 0.0` *(default)* | Specifies the relative cell size along X. |

#### `M_RELATIVE_CELL_SIZE_Y`

Inquires the proportion of the cell size along the Y dimension relative to the cell sizes along the X and Z dimensions.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along Y. |
| `Value > 0.0` *(default)* | Specifies the relative cell size along Y. |

#### `M_RELATIVE_CELL_SIZE_Z`

Inquires the proportion of the cell size along the Z dimension relative to the cell sizes along the X and Y dimensions.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along Z. |
| `Value > 0.0` *(default)* | Specifies the relative cell size along Z. |

#### `M_SPARSITY_DIMENSION_TOLERANCE`

Inquires the minimum difference in dimensionality between consecutive grid sizes when calculating the lattice.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum allowable difference in dimensionality between consecutive grid sizes used in the lattice calculation. |

---

### `Lattice result buffer ID`

Specifies a lattice 3D image processing result buffer, allocated using [`M3dimAllocResult`](../../Reference/3dim/M3dimAllocResult.md) with [`M_LATTICE_RESULT`](../../Reference/3dim/M3dimAllocResult.md), and used to store [`M3dimLattice`](../../Reference/3dim/M3dimLattice.md) results.

#### `M_GRID_SIZE_INDEX`

Inquires the grid size for which to return all lattice results.

| Value | Description |
| --- | --- |
| `M_FIRST` *(default)* | Specifies to use the first grid size. |
| `M_LAST` | Specifies to use the last grid size. |
| `Value >= 0` | Specifies the index of the grid size to use. |

---

### `Mesh context ID`

Specifies a mesh 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_MESH_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimMesh`](../../Reference/3dim/M3dimMesh.md) operations.

#### `M_MAX_DISTANCE`

Inquires the maximum distance at which to connect 2 neighboring points.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies no distance constraint. |
| `Value` | Specifies the maximum distance. |

#### `M_MAXIMUM_NUMBER_NEIGHBORS`

Inquires the maximum number of neighbors to consider when computing a local plane at each point.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the maximum number of neighbor points. |

#### `M_MESH_MODE`

Inquires the surface reconstruction mode to use for mesh generation.

| Value | Description |
| --- | --- |
| `M_MESH_LOCAL_PLANE` | Specifies to generate the mesh from local planes that are fit to neighboring points. |
| `M_MESH_ORGANIZED` | Specifies to generate the mesh from an organized point cloud or depth map. |
| `M_MESH_SMOOTHED` *(default)* | Specifies to generate a mesh with a smoothed surface. |

#### `M_MESH_STEP_X`

Inquires the step interval between points, along the X-axis of the range component, in pixels.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the step interval in the X direction, in pixel units. |

#### `M_MESH_STEP_Y`

Inquires the step interval between points, along the Y-axis of the range component, in pixels.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the step interval in the Y direction, in pixel units. |

#### `M_MESH_TRIMMING_LEVEL`

Inquires the trimming level for a mesh.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calculate the trimming level. |
| `Value >= 0.0` | Specifies the trimming level. |

#### `M_NEIGHBOR_SEARCH_MODE`

Inquires the search mode for finding the neighbors of a point.

| Value | Description |
| --- | --- |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the neighbors of a point. |
| `M_TREE` *(default)* | Specifies to use a KD tree search mode to determine a point's neighbors. |

#### `M_NEIGHBORHOOD_DISTANCE`

Inquires the distance that defines the neighborhood of a point; only points within this distance are considered when calculating the local plane of the point.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies no distance constraint. |
| `Value > 0.0` | Specifies the neighborhood distance limit, in world units. |

#### `M_NEIGHBORHOOD_ORGANIZED_SIZE`

Inquires the neighborhood size when finding the neighbors of a point in an organized point cloud.

| Value | Description |
| --- | --- |
| `Value >= 3` *(default)* | Specifies the organized neighborhood size, in number of pixels; the specified value must be an odd number. |

#### `M_NUMBER_POINTS_PER_CELL`

Inquires the number of points within a single octree cell at which the cell will not be split further.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the number of points, within a single octree cell, at which the cell will not be split further. |

#### `M_SURFACE_ANGLE_MAX`

Inquires the maximum acceptable angle, in degrees, between the normal of a point and that of a neighboring point for the neighbor to be considered for triangulation.

| Value | Description |
| --- | --- |
| `0.0 < Value < 180.0` *(default)* | Specifies the maximum angle, in degrees. |

#### `M_TREE_MAX_DEPTH`

Inquires the maximum allowed depth of the octree.

| Value | Description |
| --- | --- |
| `5 <= Value <= 12` *(default)* | Specifies the maximum octree depth. |

#### `M_TRIANGLE_ANGLE_MAX`

Inquires the maximum interior angle, in degrees, for each mesh triangle.

| Value | Description |
| --- | --- |
| `0.0 < Value < 180.0` *(default)* | Specifies the maximum angle, in degrees. |

#### `M_TRIANGLE_ANGLE_MIN`

Inquires the minimum interior angle, in degrees, for each mesh triangle.

| Value | Description |
| --- | --- |
| `0.0 < Value < 180.0` *(default)* | Specifies the minimum angle, in degrees. |

---

### `Normals context ID`

Specifies a normals 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_NORMALS_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimNormals`](../../Reference/3dim/M3dimNormals.md) operations.

#### `M_DIRECTION_MODE`

Inquires the orientation of the normal vectors.

| Value | Description |
| --- | --- |
| `M_AWAY_FROM_POSITION` | Specifies to choose, for each point, the normal vector that points away from the reference point specified with coordinates [`M_DIRECTION_REFERENCE_X`](../../Reference/3dim/M3dimInquire.md), [`M_DIRECTION_REFERENCE_Y`](../../Reference/3dim/M3dimInquire.md), and [`M_DIRECTION_REFERENCE_Z`](../../Reference/3dim/M3dimInquire.md). |
| `M_TOWARDS_DIRECTION` *(default)* | Specifies to choose, for each point, the normal vector that most closely aligns with the reference vector specified with vector components [`M_DIRECTION_REFERENCE_X`](../../Reference/3dim/M3dimInquire.md), [`M_DIRECTION_REFERENCE_Y`](../../Reference/3dim/M3dimInquire.md), and [`M_DIRECTION_REFERENCE_Z`](../../Reference/3dim/M3dimInquire.md). |
| `M_TOWARDS_POSITION` | Specifies to choose, for each point, the normal vector that points towards the reference point specified with coordinates [`M_DIRECTION_REFERENCE_X`](../../Reference/3dim/M3dimInquire.md), [`M_DIRECTION_REFERENCE_Y`](../../Reference/3dim/M3dimInquire.md), and [`M_DIRECTION_REFERENCE_Z`](../../Reference/3dim/M3dimInquire.md). |

#### `M_DIRECTION_REFERENCE_X`

Inquires the X-coordinate or vector component along X for the reference point or vector (respectively) that determines normal vector orientation.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-coordinate or vector component along X. |

#### `M_DIRECTION_REFERENCE_Y`

Inquires the Y-coordinate or vector component along Y for the reference point or vector (respectively) that determines normal vector orientation.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-coordinate or vector component along Y. |

#### `M_DIRECTION_REFERENCE_Z`

Inquires the Z-coordinate or vector component along Z for the reference point or vector (respectively) that determines normal vector orientation.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Z-coordinate or vector component along Z. |

#### `M_ENFORCE_CONTINUITY`

Inquires whether to maintain the general direction of the normals, which prevents large, discontinuous jumps between normal vectors.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to not enforce continuity of normal vectors. |
| `M_ENABLE` | Specifies to enforce continuity of normal vectors. |

#### `M_MAXIMUM_NUMBER_NEIGHBORS`

Inquires the maximum number of neighbors to consider when computing a point's normal vector.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of neighbor points. |

#### `M_NEIGHBOR_SEARCH_MODE`

Inquires the search mode for finding the neighbors of a point, when calculating a point's surface normal vector.

| Value | Description |
| --- | --- |
| `M_MESH` | Specifies to use the point cloud's mesh component to determine the neighbors of a point. |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the neighbors of a point. |
| `M_TREE` *(default)* | Specifies to use a KD tree search mode to determine a point's neighbors. |

#### `M_NEIGHBORHOOD_DISTANCE`

Inquires the distance that defines the neighborhood of a point; only points within this distance are considered for normal vector calculations.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies no distance constraint. |
| `Value >= 0.0` | Specifies the neighborhood distance limit, in world units. |

#### `M_NEIGHBORHOOD_ORGANIZED_SIZE`

Inquires the neighborhood size when finding the neighbors of a point in an organized point cloud.

| Value | Description |
| --- | --- |
| `Value >= 3` *(default)* | Specifies the organized neighborhood size, in number of pixels; the specified value must be an odd number. |

---

### `Outliers context ID`

Specifies an outliers 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_OUTLIERS_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimOutliers`](../../Reference/3dim/M3dimOutliers.md) operations.

#### `M_DISTANCE_THRESHOLD_MODE`

Inquires the threshold mode for a local distance operation.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_LOCAL_DISTANCE`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `M_ROBUST_STD_DEVIATION` *(default)* | Specifies to determine outliers using a threshold based on the median and the mean absolute deviation (MAD) of the local average distance distribution of points in the point cloud. |
| `M_STD_DEVIATION` | Specifies to determine outliers using a threshold based on the mean and the standard deviation of the local average distance distribution. |

#### `M_MINIMUM_NUMBER_NEIGHBORS`

Inquires the minimum number of neighbors that a point must have to be considered an inlier, within the distance that defines the neighborhood.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_NUMBER_WITHIN_DISTANCE`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the minimum number of neighbors. |

#### `M_NEIGHBOR_SEARCH_MODE`

Inquires the search mode for finding the neighbors of a point.

| Value | Description |
| --- | --- |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the neighbors of a point. |
| `M_TREE` *(default)* | Specifies to use a KD tree search mode to determine a point's neighbors. |

#### `M_NEIGHBORHOOD_DISTANCE`

Inquires the distance from a point within which other points are considered its neighbors.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_NUMBER_WITHIN_DISTANCE`](../../Reference/3dim/M3dimInquire.md) and [`M_NEIGHBORHOOD_DISTANCE_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the distance. |

#### `M_NEIGHBORHOOD_DISTANCE_METRIC`

Inquires how to establish the neighborhood of a point, either as a spherical volume around the point ([`M_EUCLIDEAN`](../../Reference/3dim/M3dimInquire.md)), or as a distance in the Z-direction ([`M_DIRECTION_Z`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_DIRECTION_Z` | Specifies to use a distance in the Z-direction. |
| `M_EUCLIDEAN` *(default)* | Specifies to use a Euclidean distance. |

#### `M_NEIGHBORHOOD_DISTANCE_MODE`

Inquires the mode for computing a point's neighborhood distance.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_NUMBER_WITHIN_DISTANCE`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically compute the neighborhood distance. |
| `M_USER_DEFINED` | Specifies to use the distance set with [`M_NEIGHBORHOOD_DISTANCE`](../../Reference/3dim/M3dimInquire.md). |

#### `M_NEIGHBORHOOD_ORGANIZED_SIZE`

Inquires the neighborhood size when finding the neighbors of a point in an organized point cloud.  > **Note:** This inquire type is supported only when using an organized point cloud and only if [`M_NEIGHBOR_SEARCH_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_ORGANIZED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 3` | Specifies the organized neighborhood size, in number of pixels; the specified value must be an odd number. |

#### `M_NUMBER_NEIGHBORS`

Inquires the number of neighboring points used to calculate a point's local average distance distribution.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_LOCAL_DENSITY_PROBABILITY`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the number of neighbors. |

#### `M_OUTLIER_MODE`

Inquires the mode for determining whether a point is an outlier.

| Value | Description |
| --- | --- |
| `M_LOCAL_DENSITY_PROBABILITY` | Specifies to use the density of neighboring points and a probability calculation to determine whether a point is an outlier. |
| `M_LOCAL_DISTANCE` *(default)* | Specifies to use a statistical calculation that considers the average distance of a point to other points in its neighborhood to determine whether the point is an outlier. |
| `M_NUMBER_WITHIN_DISTANCE` | Specifies to use the number of points within a defined neighborhood to determine whether a point is an outlier. |

#### `M_PROBABILITY_THRESHOLD_FACTOR`

Inquires the scale factor to use in the probability calculation that determines whether a point is an outlier, when working in the [`M_LOCAL_DENSITY_PROBABILITY`](../../Reference/3dim/M3dimInquire.md) outlier mode.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_LOCAL_DENSITY_PROBABILITY`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the scale factor. |

#### `M_STD_DEVIATION_FACTOR`

Inquires the scale factor to use when calculating the local outlier threshold, when working in the [`M_LOCAL_DISTANCE`](../../Reference/3dim/M3dimInquire.md) outlier mode. When [`M_DISTANCE_THRESHOLD_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_STD_DEVIATION`](../../Reference/3dim/M3dimInquire.md), it is the factor multiplying the standard deviation of the local average distance distribution. When [`M_DISTANCE_THRESHOLD_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_ROBUST_STD_DEVIATION`](../../Reference/3dim/M3dimInquire.md), it is the factor multiplying the mean absolute deviation (MAD) of the local average distance distribution.  > **Note:** This inquire type is supported only when [`M_OUTLIER_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_LOCAL_DISTANCE`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the scale factor. |

---

### `Profile context ID`

Specifies a profile 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_PROFILE_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimProfileEx`](../../Reference/3dim/M3dimProfileEx.md) operations.

#### `M_PROFILE_ACCUMULATE_TYPE`

Inquires how points in a given sample are accumulated to create a single profile point when there are multiple points within the thickness of the profile line.

| Value | Description |
| --- | --- |
| `M_MAX` | Specifies to use the largest value of all the points in the sample. |
| `M_MEAN` *(default)* | Specifies to use the mean value of all the points in the sample. |
| `M_MIN` | Specifies to use the smallest value of all the points in the sample. |

#### `M_PROFILE_INTERPOLATION_AVERAGE_FRACTION`

Inquires the fraction of the sampling distance to use when taking a weighted average of the area surrounding the profile point.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 1.0` *(default)* | Specifies the fraction. |

#### `M_PROFILE_INTERPOLATION_MODE`

Inquires the interpolation mode used to calculate the value for each point in the sample that will be used to create the profile point.

| Value | Description |
| --- | --- |
| `M_AVERAGE` | Specifies averaging interpolation. |
| `M_BILINEAR` *(default)* | Specifies bilinear interpolation. |
| `M_NEAREST_NEIGHBOR` | Specifies nearest neighbor interpolation. |

#### `M_PROFILE_MIN_VALID_PERCENTAGE`

Inquires the minimum percentage of points in a given sample that must be valid to set the corresponding profile point to a valid value.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the percentage of points in the sample. |

#### `M_PROFILE_SAMPLE_SIZE`

Inquires the sampling distance between two consecutive points along the profile line.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the distance. |

#### `M_PROFILE_SAMPLE_SIZE_MODE`

Inquires how to interpret the specified sampling distance ([`M_PROFILE_SAMPLE_SIZE`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_RELATIVE_TO_PIXEL_SIZE_MAX` | Specifies to multiply the sampling distance by the pixel size in X or in Y, depending on which is bigger. |
| `M_RELATIVE_TO_PIXEL_SIZE_MIN` *(default)* | Specifies to multiply the sampling distance by the pixel size in X or in Y, depending on which is smaller. |
| `M_RELATIVE_TO_PIXEL_SIZE_X` | Specifies to multiply the sampling distance by the pixel size in X. |
| `M_RELATIVE_TO_PIXEL_SIZE_Y` | Specifies to multiply the sampling distance by the pixel size in Y. |
| `M_WORLD` | Specifies that the sampling distance be interpreted in world units. |

#### `M_PROFILE_THICKNESS`

Inquires the thickness of the profile line (slicing plane).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the thickness. |

#### `M_PROFILE_THICKNESS_MODE`

Inquires how to interpret the specified thickness value ([`M_PROFILE_THICKNESS`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_RELATIVE_TO_PIXEL_SIZE_MAX` | Specifies to multiply the thickness value by the pixel size in X or in Y, depending on which is bigger. |
| `M_RELATIVE_TO_PIXEL_SIZE_MIN` *(default)* | Specifies to multiply the thickness value by the pixel size in X or in Y, depending on which is smaller. |
| `M_RELATIVE_TO_PIXEL_SIZE_X` | Specifies to multiply the thickness value by the pixel size in X. |
| `M_RELATIVE_TO_PIXEL_SIZE_Y` | Specifies to multiply the thickness value by the pixel size in Y. |
| `M_WORLD` | Specifies that the thickness value be interpreted in world units. |

---

### `Project context ID`

Specifies a project 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_PROJECT_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimProjectEx`](../../Reference/3dim/M3dimProjectEx.md) operations.

#### `M_CALCULATE_SIZE_MODE`

Inquires whether the source point cloud container is organized.

| Value | Description |
| --- | --- |
| `M_ORGANIZED` | Specifies an organized point cloud. |
| `M_UNORGANIZED` *(default)* | Specifies an unorganized point cloud. |

#### `M_CALIBRATION_ALIGNMENT`

Inquires where to place valid values in the depth map.

| Value | Description |
| --- | --- |
| `M_CENTER` | Specifies to project the data such that it is centered horizontally or vertically in the buffer. |
| `M_TOP_LEFT` *(default)* | Specifies to project the data such that it aligns to the top left of the buffer, and the data extends at least the breadth of one dimension, leaving space at the bottom or right. |

#### `M_DEPTH_MAP_TYPE`

Inquires the data type and depth required for the destination container's range component.

| Value | Description |
| --- | --- |
| `M_UNSIGNED + 8` | Specifies 8-bit unsigned data. |
| `M_UNSIGNED + 16` *(default)* | Specifies 16-bit unsigned data. |
| `M_UNSIGNED + 32` | Specifies 32-bit unsigned data. |

#### `M_OVERLAP_MODE`

Inquires the overlap mode, which determines a pixel's gray level when multiple points correspond to the same destination depth map pixel.

| Value | Description |
| --- | --- |
| `M_AVERAGE` | Specifies to use the average gray level of all the 3D points projected on a single depth map pixel for custom components. |
| `M_MAX_INTENSITY` | Specifies to use the gray level of the 3D point with the highest intensity. |
| `M_MAX_Z` *(default)* | Specifies to use the gray level of the 3D point with the largest Z-value, of all the 3D points projected on a single depth map pixel. |
| `M_MIN_Z` | Specifies to use the gray level of the 3D point with the smallest Z-value, of all the 3D points projected on a single depth map pixel. |
| `M_MOST_FREQUENT` | Specifies to use the most frequent gray level for custom components of type[`M_UNSIGNED`](../../Reference/buf/MbufAlloc2d.md) or [`M_SIGNED`](../../Reference/buf/MbufAlloc2d.md), or the average gray level for custom components of type [`M_FLOAT`](../../Reference/buf/MbufAlloc2d.md), of all the 3D points projected on a single depth map pixel. |
| `M_OVERWRITE` | Specifies to use the last gray level of all the 3D points projected on a single depth map pixel. |

#### `M_PIXEL_ASPECT_RATIO`

Inquires the pixel aspect ratio of the depth map.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies an aspect ratio for the depth map's pixels. |
| `M_NULL` | Specifies that other data determines the pixel aspect ratio, such as the values set with [`M_PIXEL_SIZE_X`](../../Reference/3dim/M3dimInquire.md) and [`M_PIXEL_SIZE_Y`](../../Reference/3dim/M3dimInquire.md). |

#### `M_PIXEL_SIZE_X`

Inquires the length in X of one pixel in the depth map.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimProjectEx`](../../Reference/3dim/M3dimProjectEx.md) will compute the pixel size in X. |
| `Value > 0.0` | Specifies the length in X of one pixel in the depth map, in world units. |

#### `M_PIXEL_SIZE_Y`

Inquires the length in Y of one pixel in the depth map.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimProjectEx`](../../Reference/3dim/M3dimProjectEx.md) will compute the pixel size in Y. |
| `Value > 0.0` | Specifies the length in Y of one pixel in the depth map, in world units. |

#### `M_PROJECTED_COMPONENTS`

Inquires which components to project into the destination depth map.

| Value | Description |
| --- | --- |
| `M_COMPONENT_ALL` | Specifies to project all components that have the same dimensions as the source container's range component. |
| `M_COMPONENT_RANGE` *(default)* | Specifies to project the range component. |
| `M_COMPONENT_RANGE_AND_REFLECTANCE` | Specifies to project the range component and the reflectance or intensity component. |

#### `M_PROJECTION_MODE`

Inquires the projection mode.

| Value | Description |
| --- | --- |
| `M_MESH_BASED` | Specifies to consider the source container's mesh component when extracting 3D points for projection into the depth map. |
| `M_POINT_BASED` *(default)* | Specifies to project the 3D points directly into the depth map. |

#### `M_SATURATION`

Inquires whether to saturate pixels.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to saturate pixels. |
| `M_ENABLE` | Specifies to saturate pixels. |

#### `M_SIGN_Z`

Inquires the sign of the Z-scale in the destination depth map.

| Value | Description |
| --- | --- |
| `M_NEGATIVE` | Specifies a negative value for the Z-scale. |
| `M_POSITIVE` *(default)* | Specifies a positive value for the Z-scale. |

#### `M_SIZE_X`

Inquires the size of the depth map along the X dimension.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimProjectEx`](../../Reference/3dim/M3dimProjectEx.md) will compute the size of the depth map in X. |
| `Value > 0` | Specifies the size of the depth map in X, in pixel units. |

#### `M_SIZE_Y`

Inquires the size of the depth map along the Y dimension.

| Value | Description |
| --- | --- |
| `M_NULL` *(default)* | Specifies that [`M3dimProjectEx`](../../Reference/3dim/M3dimProjectEx.md) will compute the size of the depth map in Y. |
| `Value > 0` | Specifies the size of the depth map in Y, in pixel units. |

---

### `Remap context ID`

Specifies a remap 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_REMAP_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimRemapDepthMap`](../../Reference/3dim/M3dimRemapDepthMap.md) operations.

#### `M_DIRECTION_Z`

Inquires the sign of the Z-scale in the destination depth map.

| Value | Description |
| --- | --- |
| `M_NEGATIVE` | Specifies a negative value for the Z-scale. |
| `M_POSITIVE` | Specifies a positive value for the Z-scale. |
| `M_REVERSE` | Specifies that the sign of the Z-scale is opposite that of the source depth map. |
| `M_SAME` *(default)* | Specifies that the sign of the Z-scale is the same as that of the source depth map. |

#### `M_MAX_Z`

Inquires the maximum Z-value for the destination depth map when [`M_REMAP_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the maximum Z-value. |

#### `M_MIN_Z`

Inquires the minimum Z-value for the destination depth map when [`M_REMAP_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the minimum Z-value. |

#### `M_REMAP_MODE`

Inquires how to determine the Z-range of the destination depth map.

| Value | Description |
| --- | --- |
| `M_BUFFER_LIMITS` *(default)* | Specifies to remap the source depth map using its [`M_MIN`](../../Reference/buf/MbufControl.md) and [`M_MAX`](../../Reference/buf/MbufControl.md) settings as the values to define the destination's Z-range. |
| `M_DATA_EXTREMES` | Specifies to remap the source depth map using its maximum and minimum pixel values to define the destination's Z-range. |
| `M_GAUSSIAN` | Specifies to remap the source depth map using a specified number of standard deviations from the mean Z-value to define the destination's Z-range. |
| `M_USE_DESTINATION_CALIBRATION` | Specifies to remap the source depth map using the destination image buffer's calibration information to define the destination's Z-range. |
| `M_USER_DEFINED` | Specifies to remap the source depth map using custom values to define the destination's Z range; use [`M_MAX_Z`](../../Reference/3dim/M3dimInquire.md) and [`M_MIN_Z`](../../Reference/3dim/M3dimInquire.md) to set the range. |

#### `M_STANDARD_DEVIATION_FACTOR`

Inquires the standard deviation factor, for when [`M_REMAP_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_GAUSSIAN`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the standard deviation factor. |

---

### `Statistics context ID`

Specifies a statistics 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_STATISTICS_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimStat`](../../Reference/3dim/M3dimStat.md) operations.

#### `M_BOUNDING_BOX`

Inquires whether to enable bounding box statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable bounding box calculations. |
| `M_ENABLE` | Specifies to enable bounding box calculations. |

#### `M_BOUNDING_BOX_ALGORITHM`

Inquires the algorithm to use when bounding box calculations have been enabled ([`M_BOUNDING_BOX`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_ALL_POINTS` *(default)* | Specifies to compute the axis-aligned bounding box that contains all the valid points. |
| `M_ROBUST` | Specifies to compute an axis-aligned box that contains most of the points, but rejects outliers. |

#### `M_BOUNDING_BOX_OUTLIER_RATIO_X`

Inquires the fraction of points to exclude from the bounding box, based on X-coordinates. A point is excluded when its X-coordinate places the point in an outlier position, and therefore outside the bounding box.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 1.0` *(default)* | Specifies the fraction. |

#### `M_BOUNDING_BOX_OUTLIER_RATIO_Y`

Inquires the fraction of points to exclude from the bounding box, based on Y-coordinates. A point is excluded when its Y-coordinate places the point in an outlier position, and therefore outside the bounding box.

| Value | Description |
| --- | --- |
| *(see [`M_BOUNDING_BOX_OUTLIER_RATIO_Y`](Reference/3dim/M3dimControl.md))* |  |

#### `M_BOUNDING_BOX_OUTLIER_RATIO_Z`

Inquires the fraction of points to exclude from the bounding box, based on Z-coordinates. A point is excluded when its Z-coordinate places the point in an outlier position, and therefore outside the bounding box.

| Value | Description |
| --- | --- |
| `0.0 <= Value < 1.0` *(default)* | Specifies the fraction. |

#### `M_BOX_ORIENTATION`

Inquires whether to compute an axis-aligned or semi-oriented bounding box.

| Value | Description |
| --- | --- |
| `M_AXIS_ALIGNED` *(default)* | Specifies to compute the minimum volume axis-aligned bounding box. |
| `M_SEMI_ORIENTED` | Specifies to compute the minimum volume bounding box that is, by default, axis-aligned in Z but not in X and Y. |

#### `M_BOX_SEMI_ORIENTED_ROTATION_AXIS`

Inquires the axis with which to align the semi-oriented bounding box, when [`M_BOX_ORIENTATION`](../../Reference/3dim/M3dimInquire.md) is set to [`M_SEMI_ORIENTED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `M_AXIS_X` | Specifies to align the semi-oriented bounding box with the X-axis. |
| `M_AXIS_Y` | Specifies to align the semi-oriented bounding box with the Y-axis. |
| `M_AXIS_Z` *(default)* | Specifies to align the semi-oriented bounding box with the Z-axis. |
| `M_PRINCIPAL_AXIS_1` | Specifies to align the semi-oriented bounding box with the first principal axis. |
| `M_PRINCIPAL_AXIS_2` | Specifies to align the semi-oriented bounding box with the second principal axis. |
| `M_PRINCIPAL_AXIS_3` | Specifies to align the semi-oriented bounding box with the third principal axis. |

#### `M_CALCULATE_AVERAGE`

Inquires whether to calculate the average value for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to calculate the average value. |
| `M_ENABLE` *(default)* | Specifies to calculate the average value. |

#### `M_CALCULATE_MAX`

Inquires whether to calculate the maximum value for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to calculate the maximum value. |
| `M_ENABLE` *(default)* | Specifies to calculate the maximum value. |

#### `M_CALCULATE_MEDIAN`

Inquires whether to calculate the median value for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the median. |
| `M_ENABLE` | Specifies to calculate the median. |

#### `M_CALCULATE_MIN`

Inquires whether to calculate the minimum value for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to calculate the minimum value. |
| `M_ENABLE` *(default)* | Specifies to calculate the minimum value. |

#### `M_CALCULATE_ROBUST_STDEV`

Inquires whether to calculate the robust standard deviation for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations. This is computed using the median absolute deviation (MAD) and a scale factor of 1.4826.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to calculate the robust standard deviation. |
| `M_ENABLE` | Specifies to calculate the robust standard deviation. |

#### `M_CALCULATE_STDEV`

Inquires whether to calculate the standard deviation for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to calculate the standard deviation. |
| `M_ENABLE` *(default)* | Specifies to calculate the standard deviation. |

#### `M_CENTROID`

Inquires whether to enable centroid statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable centroid calculations. |
| `M_ENABLE` | Specifies to enable centroid calculations. |

#### `M_COMPONENT_OF_INTEREST`

Inquires the component for which to calculate statistics.

| Value | Description |
| --- | --- |
| `M_COMPONENT_NORMALS_AIL` | Specifies to calculate the statistics on the normals component. |
| `M_COMPONENT_RANGE` *(default)* | Specifies to calculate the statistics on the range component. |

#### `M_DISTANCE_TO_NEAREST_NEIGHBOR`

Inquires whether to enable distance-to-nearest-neighbor statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable distance-to-nearest-neighbor calculations. |
| `M_ENABLE` | Specifies to enable distance-to-nearest-neighbor calculations. |

#### `M_MAX_DISTANCE`

Inquires the maximum distance used to find neighbors when calculating distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors statistics.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies that there is no maximum distance. |
| `Value > 0.0` | Specifies the maximum distance. |

#### `M_MAXIMUM_NUMBER_NEIGHBORS`

Inquires the maximum number of neighbors to consider when calculating distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors statistics.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the maximum number of neighbors. |

#### `M_MOMENT_ORDER`

Inquires the order up to which moments are calculated.

| Value | Description |
| --- | --- |
| `0 <= Value <= 15` *(default)* | Specifies the moment order. |

#### `M_MOMENTS`

Inquires whether to enable moments statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable moments calculations. |
| `M_ENABLE` | Specifies to enable moments calculations. |

#### `M_NEIGHBOR_SEARCH_MODE`

Inquires the search mode for finding the neighbors of a point when calculating distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors statistics.

| Value | Description |
| --- | --- |
| `M_AUTO` | Specifies to automatically set the search mode based on the point cloud's organization, either [`M_ORGANIZED`](../../Reference/3dim/M3dimInquire.md) if organized or [`M_TREE`](../../Reference/3dim/M3dimInquire.md) if unorganized. |
| `M_ORGANIZED` | Specifies to use the point cloud's organizational structure to determine the neighbors of a point. |
| `M_TREE` *(default)* | Specifies to use a KD tree search mode to determine a point's neighbors. |

#### `M_NEIGHBORHOOD_ASPECT_RATIO`

Inquires whether to enable local aspect ratio statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable local aspect ratio calculations. |
| `M_ENABLE` | Specifies to enable local aspect ratio calculations. |

#### `M_NEIGHBORHOOD_ASPECT_RATIO_CLIPPING_VALUE`

Inquires the maximum value of the neighborhood aspect ratio, to avoid skewed statistics.

| Value | Description |
| --- | --- |
| `Value > 1.0` | Specifies the maximum value. |

#### `M_NEIGHBORHOOD_HEALTHY_THRESHOLD`

Inquires the minimum number of neighbors that constitute a healthy neighborhood for the [`M_NEIGHBORHOOD_HEALTHY_PERCENTAGE`](../../Reference/3dim/M3dimGetResult.md) result type ([`M3dimGetResult`](../../Reference/3dim/M3dimGetResult.md)).

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the number of neighbors. |

#### `M_NEIGHBORHOOD_ORGANIZED_SIZE`

Inquires the kernel size to use when using organized search mode for distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors calculations.

| Value | Description |
| --- | --- |
| `Value >= 3` | Specifies the organized neighborhood size, in number of pixels; the specified value must be an odd number. |

#### `M_NORMALIZATION_MODE`

Inquires whether the normalization matrix should transform the point cloud to fit a signed or unsigned unit box.

| Value | Description |
| --- | --- |
| `M_NORMALIZE_SIGNED` | Specifies to transform the point cloud or 3D geometry to fit a signed unit box. |
| `M_NORMALIZE_UNSIGNED` *(default)* | Specifies to transform the point cloud or 3D geometry to fit an unsigned unit box. |

#### `M_NORMALIZATION_SCALE`

Inquires how to apply scale values when transforming the point cloud or 3D geometry to fit a unit box. If set to [`M_UNIFORM`](../../Reference/3dim/M3dimInquire.md), each dimension is scaled using the same value such that the largest dimension fits a unit box, and the remaining dimensions will have the same or smaller lengths. If set to [`M_NON_UNIFORM`](../../Reference/3dim/M3dimInquire.md), scale values are applied such that all dimensions have the same length and fit a unit cube.

| Value | Description |
| --- | --- |
| `M_NON_UNIFORM` | Applies scale values so that the transformed point cloud or 3D geometry occupies a unit cube. |
| `M_UNIFORM` *(default)* | Applies the same scale value to all dimensions. |

#### `M_NUMBER_OF_POINTS`

Inquires whether to enable number-of-points statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable number-of-points calculations. |
| `M_ENABLE` | Specifies to enable number-of-points calculations. |

#### `M_NUMBER_OF_SAMPLES`

Inquires the number of sample points to use when calculating distance-to-nearest-neighbor, surface variation, aspect ratio, and number-of-valid-neighbors statistics.

| Value | Description |
| --- | --- |
| `M_INFINITE` *(default)* | Specifies to use all points when calculating distance-to-nearest-neighbor and surface variation statistics. |
| `Value > 0` | Specifies the number of sample points to use when calculating distance-to-nearest-neighbor and surface variation statistics. |

#### `M_NUMBER_OF_VALID_NEIGHBORS`

Inquires whether to enable number-of-valid-neighbors statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable number-of-valid-neighbors calculations. |
| `M_ENABLE` | Specifies to enable number-of-valid-neighbors calculations. |

#### `M_PCA`

Inquires whether to enable principal component analysis (PCA) statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable PCA calculations. |
| `M_ENABLE` | Specifies to enable PCA calculations. |

#### `M_PCA_MODE`

Inquires whether to calculate the principal component analysis (PCA) around the origin ([`M_ORDINARY`](../../Reference/3dim/M3dimInquire.md)) or around the centroid ([`M_CENTRAL`](../../Reference/3dim/M3dimInquire.md)).

| Value | Description |
| --- | --- |
| `M_CENTRAL` *(default)* | Specifies to calculate the PCA around the centroid. |
| `M_ORDINARY` | Specifies to calculate the PCA around the origin. |

#### `M_SURFACE_AREA`

Inquires whether to calculate the surface area of the mesh.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable surface area statistics calculations. |
| `M_ENABLE` | Specifies to enable surface area statistics calculations. |

#### `M_SURFACE_VARIATION`

Inquires whether to enable surface variation statistics calculations.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable surface variation statistics calculations. |
| `M_ENABLE` | Specifies to enable surface variation statistics calculations. |

---

### `Stitch context ID`

Specifies a stitch 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_STITCH_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimMerge`](../../Reference/3dim/M3dimMerge.md) operations.

#### `M_CALIBRATION_MODE`

Inquires the calibration mode with which to map depth map pixel coordinates to real-world coordinates.

| Value | Description |
| --- | --- |
| `M_AUTO` *(default)* | Specifies to automatically calibrate the depth maps so that the destination depth map includes all the source depth maps. |
| `M_USER_DEFINED` | Specifies to calibrate the depth maps using the values set with [`M_OFFSET_X`](../../Reference/3dim/M3dimInquire.md) and [`M_OFFSET_Y`](../../Reference/3dim/M3dimInquire.md). |

#### `M_INTERPOLATION_FALLBACK_MODE`

Inquires the type of interpolation to use when stitching the depth maps and there are invalid pixels in the neighborhood of a point.

| Value | Description |
| --- | --- |
| `M_INTERPOLATION` *(default)* | Specifies interpolated resizing. |
| `M_NEAREST_NEIGHBOR` | Specifies nearest neighbor interpolation. |

#### `M_OFFSET_X`

Inquires the X-coordinate of the top-left corner of the destination depth map.  > **Note:** This inquire type is only used when [`M_CALIBRATION_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the X-coordinate, in world units. |

#### `M_OFFSET_Y`

Inquires the Y-coordinate of the top-left corner of the destination depth map.  > **Note:** This inquire type is only used when [`M_CALIBRATION_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_USER_DEFINED`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the Y-coordinate, in world units. |

#### `M_OVERLAP_MODE`

Inquires how to determine the pixel value when two or more depth maps overlap.

| Value | Description |
| --- | --- |
| `M_AVERAGE` *(default)* | Specifies to use the average value of the pixels in the overlapping region. |
| `M_MAX` | Specifies to use the maximum value of the pixels in the overlapping region. |
| `M_MIN` | Specifies to use the minimum value of the pixels in the overlapping region. |

#### `M_SIZE_X`

Inquires the size of the stitched destination depth map along the X dimension.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the size of the depth map in X, in world units. |

#### `M_SIZE_Y`

Inquires the size of the stitched destination depth map along the Y dimension.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the size of the depth map in Y, in world units. |

#### `M_STATIC_INDEX`

Inquires the source depth map to which all other depth map pixels will be stitched.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to use the first depth map in the array. |
| `Value > 0` | Specifies the index of the depth map to use. |

#### `M_STITCH_DIRECTION`

Inquires the direction in which to stitch the point clouds' component values.

| Value | Description |
| --- | --- |
| `M_DIRECTION_X` | Specifies to stitch the component values of each successive point cloud to the right of the previous point cloud's component values. |
| `M_DIRECTION_Y` *(default)* | Specifies to stitch the component values of each successive point cloud below the previous point cloud's component values. |

#### `M_STITCH_MODE`

Inquires the algorithm to use for stitching depth maps.

| Value | Description |
| --- | --- |
| `M_FAST` *(default)* | Specifies that the depth maps will be stitched quickly, but less accurately. |
| `M_PRECISE` | Specifies that the depth maps will be accurately stitched. |

---

### `Subsample context ID`

Specifies a subsample 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_SUBSAMPLE_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimSample`](../../Reference/3dim/M3dimSample.md) subsampling operations.

#### `M_DISTINCT_ANGLE_DIFFERENCE`

Inquires the minimum angle difference between the normal vector of a point and that of its neighbors, for the point to be kept in the subsample.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 180.0` *(default)* | Specifies the minimum angle difference, in degrees. |

#### `M_FRACTION_OF_POINTS`

Inquires the fraction of all valid points to select from the source point cloud.  This only applies when [`M_SUBSAMPLE_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_SUBSAMPLE_RANDOM`](../../Reference/3dim/M3dimInquire.md) or [`M_SUBSAMPLE_GEOMETRIC`](../../Reference/3dim/M3dimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 < Value < 1.0` *(default)* | Specifies the fraction of all valid points to select randomly from the source point cloud. |

#### `M_GRID_SIZE_X`

Inquires the cell size in the X-direction.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along X. |
| `Value > 0.0` *(default)* | Specifies the cell size along X, in world units. |

#### `M_GRID_SIZE_Y`

Inquires the cell size in the Y-direction.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along Y. |
| `Value > 0.0` *(default)* | Specifies the cell size along Y, in world units. |

#### `M_GRID_SIZE_Z`

Inquires the cell size in the Z-direction.

| Value | Description |
| --- | --- |
| `M_INFINITE` | Specifies an infinite cell size along Z. |
| `Value > 0.0` *(default)* | Specifies the cell size along Z, in world units. |

#### `M_NEIGHBORHOOD_DISTANCE`

Inquires the distance that defines the neighborhood of a point; for a point to be kept in the subsample, it must be distinct in this neighborhood.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the neighborhood distance, in world units. |

#### `M_ORGANIZATION_TYPE`

Inquires the resulting subsampled point cloud's organizational type.

| Value | Description |
| --- | --- |
| `M_ORGANIZED` | Specifies an organized resulting subsampled point cloud. |
| `M_UNORGANIZED` *(default)* | Specifies an unorganized resulting subsampled point cloud. |

#### `M_POINT_SELECTED`

Inquires which point to choose when multiple points occupy the same cell.

| Value | Description |
| --- | --- |
| `M_CENTER` | Specifies to select the point closest to the center of each 2D cell, as if the point cloud is collapsed onto the plane formed by the 2 non-infinite dimensions. |
| `M_MAX` | Specifies to select the highest point along the [`M_INFINITE`](../../Reference/3dim/M3dimInquire.md) axis, for each cell. This is the default setting for an [`M_ORGANIZED`](../../Reference/3dim/M3dimInquire.md) destination point cloud. |
| `M_MIN` | Specifies to select the lowest point along the [`M_INFINITE`](../../Reference/3dim/M3dimInquire.md) axis, for each cell. |

#### `M_SEED_VALUE`

Inquires the seed for the random selection of points, for an [`M_SUBSAMPLE_RANDOM`](../../Reference/3dim/M3dimInquire.md) operation.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the seed for the random selection of points. |

#### `M_STEP_SIZE_X`

Inquires the step interval between points, along the X dimension.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the step interval value. |

#### `M_STEP_SIZE_Y`

Inquires the step interval between points, along the Y dimension.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the step interval value. |

#### `M_SUBSAMPLE_MODE`

Inquires the type of subsampling operation to perform.

| Value | Description |
| --- | --- |
| `M_SUBSAMPLE_DECIMATE` *(default)* | Specifies to subsample using a decimation operation, which selects points at regular intervals. |
| `M_SUBSAMPLE_GEOMETRIC` | Specifies to perform a geometrically stable subsampling, which selects points that help 3D registration converge faster and avoid local minima. |
| `M_SUBSAMPLE_GRID` | Specifies to subsample using a grid operation, which divides the 3D space into cells and, for each subgroup of points, selects a single point per cell. |
| `M_SUBSAMPLE_NORMAL` | Specifies to subsample based on normal vector angles and a neighborhood distance. |
| `M_SUBSAMPLE_RANDOM` | Specifies to subsample using an operation that randomly selects a specified fraction of points from the source point cloud. |

#### `M_SUBSAMPLE_NORMAL_MODE`

Inquires the algorithm to use for subsampling based on normals.

| Value | Description |
| --- | --- |
| `M_FAST` *(default)* | Specifies faster but approximate subsampling based on normals. |
| `M_PRECISE` | Specifies exact subsampling based on normals. |

---

### `Surface sample context ID`

Specifies a surface sample 3D image processing context, allocated using [`M3dimAlloc`](../../Reference/3dim/M3dimAlloc.md) with [`M_SURFACE_SAMPLE_CONTEXT`](../../Reference/3dim/M3dimAlloc.md), and used in [`M3dimSample`](../../Reference/3dim/M3dimSample.md) surface sampling operations.

#### `M_RESOLUTION`

Inquires the resolution at which to sample the mesh or 3D geometry. This represents the distance between neighboring points on the surface; the smaller the resolution, the more points generated.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the distance between newly added points on the surface, in world units. |

#### `M_SAMPLE_MODE`

Inquires the mode of the surface sampling operation. The mode establishes whether the destination point cloud will have a mesh structure.

| Value | Description |
| --- | --- |
| `M_SURFACE_GRID` *(default)* | Specifies that surface sampling invalidates the mesh component and the destination container will contain a denser non-meshed point cloud. |
| `M_TESSELLATION` | Specifies that surface sampling preserves the mesh component and the destination container will contain a denser meshed point cloud. |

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

### Combination Constants — For inquiring whether an inquire type is supported

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to determine whether an inquire type is supported.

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

> **Note:** This inquire type is available only when [`M_MESH_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_MESH_LOCAL_PLANE`](../../Reference/3dim/M3dimInquire.md).

> **Note:** This inquire type is only available when [`M_MESH_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_MESH_ORGANIZED`](../../Reference/3dim/M3dimInquire.md).

> **Note:** This inquire type is only available when [`M_MESH_MODE`](../../Reference/3dim/M3dimInquire.md) is set to [`M_MESH_SMOOTHED`](../../Reference/3dim/M3dimInquire.md).
