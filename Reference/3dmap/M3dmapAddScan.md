---
doctype: Reference
module: 3dmap
function: M3dmapAddScan
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / 3dmap / M3dmapAddScan"
json_schema: 1
---

# M3dmapAddScan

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

> Extract laser line data from an image and store this data in a 3D reconstruction result buffer.

## Syntax

```c
void M3dmapAddScan(
    AIL_ID    LaserContext3dmapId,        //in
    AIL_ID    Result3dmapId,              //out
    AIL_ID    LaserOrDepthMapImageBufId,  //in
    AIL_ID    IntensityImageBufId,        //in
    AIL_ID    ExtraInfoArrayId,           //in
    AIL_INT   PointCloudLabel,            //in
    AIL_INT64 ControlFlag                 //in
)
```

## Description

This function stores laser line data extracted from grabbed images into the specified result buffer.

If the specified result buffer is of type [`M_LASER_CALIBRATION_DATA`](../../Reference/3dmap/M3dmapAllocResult.md), you can use this data to calibrate a laser reconstruction setup using [`M3dmapCalibrate`](../../Reference/3dmap/M3dmapCalibrate.md) or [`M3dmapCalibrateMultiple`](../../Reference/3dmap/M3dmapCalibrateMultiple.md). If your camera has integrated hardware capable of extracting the laser line data, call [`M3dmapAddScan`](../../Reference/3dmap/M3dmapAddScan.md) with [`M_LINE_ALREADY_EXTRACTED`](../../Reference/3dmap/M3dmapAddScan.md) to skip the extraction process and store laser line data in the result buffer.

If the number of extracted laser lines is greater than the maximum number of lines that can be stored in the result buffer, specified using [`M3dmapControl`](../../Reference/3dmap/M3dmapControl.md) with [`M_MAX_FRAMES`](../../Reference/3dmap/M3dmapControl.md), the result buffer's oldest values are overwritten with the new ones.

When specifying a 3D reconstruction result buffer allocated using [`M_POINT_CLOUD_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md), calls to [`M3dmapAddScan`](../../Reference/3dmap/M3dmapAddScan.md) either create a new point cloud in the result buffer and add laser line data to it, or just add laser line data to the specified point cloud in the result buffer. To create a new point cloud, specify a point cloud label that does not currently exist in the specified 3D reconstruction result buffer.

Between each set of scans for different objects or for cumulative extraction mode, you can clear the content of the result buffer using [`M3dmapClear`](../../Reference/3dmap/M3dmapClear.md).

> **Note:** Note that the size and depth of the source image buffer containing the laser lines must not change when making multiple calls to [`M3dmapAddScan`](../../Reference/3dmap/M3dmapAddScan.md) with the same destination result buffer.

> **Note:** Unlike most other functions that modify an Aurora Imaging Library object, you can call this function concurrently from multiple threads on the same [`M_POINT_CLOUD_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md) result buffer ([`Result3dmapId`](../../Reference/3dmap/M3dmapAddScan.md)) without using an [`M_MUTEX`](../../Reference/thr/MthrAlloc.md) object. This is valid as long as the [`PointCloudLabel`](../../Reference/3dmap/M3dmapAddScan.md) parameter of the concurrent calls is set to a different index.

## Parameters

### `LaserContext3dmapId` *(in, AIL_ID)*

Specifies the identifier of the 3D reconstruction context. The 3D reconstruction context must have been previously allocated on the required system using [`M3dmapAlloc`](../../Reference/3dmap/M3dmapAlloc.md) with [`M_LASER`](../../Reference/3dmap/M3dmapAlloc.md).

### `Result3dmapId` *(out, AIL_ID)*

Specifies the identifier of the 3D reconstruction result buffer in which to store the laser line data. The 3D reconstruction result buffer must have been previously allocated using [`M3dmapAllocResult`](../../Reference/3dmap/M3dmapAllocResult.md) with [`M_LASER_CALIBRATION_DATA`](../../Reference/3dmap/M3dmapAllocResult.md), [`M_POINT_CLOUD_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md), or [`M_DEPTH_CORRECTED_DATA`](../../Reference/3dmap/M3dmapAllocResult.md).

> **Note:** You can call this function concurrently in multiple threads for the same [`M_POINT_CLOUD_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md) result buffer, so long as the [`PointCloudLabel`](../../Reference/3dmap/M3dmapAddScan.md)is distinct between concurrent calls and all other parameters do not share data between concurrent calls.

### `LaserOrDepthMapImageBufId` *(in, AIL_ID)*

Specifies the identifier of the image buffer containing the grabbed image of the laser line.

If [`ControlFlag`](../../Reference/3dmap/M3dmapAddScan.md) is set to [`M_LINE_ALREADY_EXTRACTED`](../../Reference/3dmap/M3dmapAddScan.md), the image buffer must contain an uncorrected depth map that follows the following format:

- If the [`M_SCAN_LANE_DIRECTION`](../../Reference/im/MimControl.md)control type is set to [`M_HORIZONTAL`](../../Reference/im/MimControl.md), the uncorrected depth map must contain _M_ rows and _N_ columns, where:
  - _M_ is the number of frames containing the laser line. One frame generates one row of data, where frame _m_ corresponds to row _m_ in the uncorrected depth map `(0 &lt;= _m_ &lt;= _M_ - 1)`.
  - _N_ is the width, in pixels, of the laser line image. One pixel corresponds to one column of data, where the pixel distance of the laser line in column _n_ of the laser line image corresponds to the pixel in column _n_ in the uncorrected depth map `(0 &lt;= _n_ &lt;= _N_ - 1)`.
  - Each entry (_m_, _n_) in the uncorrected depth map must contain a value _d_, which is the vertical distance of the laser line in column _n_ of the laser line image _m_.
- If the [`M_SCAN_LANE_DIRECTION`](../../Reference/im/MimControl.md)control type is set to [`M_VERTICAL`](../../Reference/im/MimControl.md), the uncorrected depth map must contain _M_ rows and _N_ columns, where:
  - _M_ is the number of frames containing the laser line. One frame generates one row of data, where frame _m_ corresponds to row _m_ in the uncorrected depth map `(0 &lt;= _m_ &lt;= _M_ - 1)`.
  - _N_ is the height, in pixels, of the laser line image. One pixel corresponds to one row of data, where the pixel distance of the laser line in row _n_ of the laser line image corresponds to the pixel in column _n_ in the uncorrected depth map `(0 &lt;= _n_ &lt;= _N_ - 1)`.
  - Each entry (_m_, _n_) in the uncorrected depth map must contain a value _d_, which is the horizontal distance of the laser line at row _n_ in the laser line image _m_.

For more information on the required image buffer format in [`M_LINE_ALREADY_EXTRACTED`](../../Reference/3dmap/M3dmapAddScan.md) mode, consult [Using 3D cameras that output uncorrected depth maps](../../UserGuide/C46_3D_reconstruction_using_laser_line_profiling/S08_Using_3D_cameras_that_perform_laser_line_extraction.md).

If you supply [`M3dmapAddScan`](../../Reference/3dmap/M3dmapAddScan.md) with a child buffer so that it processes only a subset of the grabbed laser line image, and you will be generating a fully corrected depth map, you must specify the X- and Y-offsets of that child buffer, relative to the top-left pixel of the image buffer used during camera calibration. To do so, use [`M3dmapControl`](../../Reference/3dmap/M3dmapControl.md) with [`M_EXTRACTION_CHILD_OFFSET_X`](../../Reference/3dmap/M3dmapControl.md) and [`M_EXTRACTION_CHILD_OFFSET_Y`](../../Reference/3dmap/M3dmapControl.md). If you know, for example, that the laser line will appear only at certain heights in the grabbed laser line image, using a child buffer can be useful to narrow down the search region and reduce processing time.

This buffer must have been previously allocated with [`MbufAlloc2d`](../../Reference/buf/MbufAlloc2d.md). The image must be a 1-band, 8-bit or 16-bit, unsigned buffer and its size must not exceed 65535 pixels by 65535 pixels.

This image buffer must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `IntensityImageBufId` *(in, AIL_ID)*

Specifies the identifier of the image buffer containing the intensity map, if using a 3D camera. If you are not using a 3D camera, set this parameter to `M_NULL`. If you use a 3D camera that does not provide intensity map data (or if you want to exclude it), you should also set this parameter to [`M_NULL`](../../Reference/3dmap/M3dmapAddScan.md).

If the [`M_SCAN_LANE_DIRECTION`](../../Reference/im/MimControl.md) control type of the 3D reconstruction context is set to [`M_VERTICAL`](../../Reference/im/MimControl.md), the gray level of the uncorrected intensity map for coordinate (_X_,_Y_) corresponds to the Y-position of the laser line at column _X_.

If the [`M_SCAN_LANE_DIRECTION`](../../Reference/im/MimControl.md) control type of the 3D reconstruction context is set to [`M_HORIZONTAL`](../../Reference/im/MimControl.md), the gray level of the uncorrected intensity map at coordinate (_X_,_Y_) corresponds to the X-position of the laser line at row _Y_.

This image buffer must be a 1-band buffer and must not have a region of interest (ROI) associated with it. Using an image buffer with an ROI will cause an error.

### `ExtraInfoArrayId` *(in, AIL_ID)*

Reserved for future expansion. This parameter must be set to `M_NULL`.

### `PointCloudLabel` *(in, AIL_INT)*

Specifies the label of the point cloud in the result buffer in which to add the laser line data, if the result buffer has been allocated using [`M3dmapAllocResult`](../../Reference/3dmap/M3dmapAllocResult.md) with [`M_POINT_CLOUD_RESULT`](../../Reference/3dmap/M3dmapAllocResult.md). For all other types of 3D reconstruction result buffers, set this parameter to `M_DEFAULT`.

*For specifying the label of a point cloud*

| Value | Description |
| --- | --- |
| `M_POINT_CLOUD_LABEL` | Specifies the label of the point cloud.<br/>If the result buffer does not contain a point cloud with the specified label, a new point cloud is created in the result buffer. |

### `ControlFlag` *(in, AIL_INT64)*

Specifies the function's control flag. This parameter must be set to one of the following values:

*To specify the function's control flag*

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_EXTRACT_LINE` |
| `M_EXTRACT_LINE` *(default)* | Extracts the laser line data from the input image, corrects the data if the 3D reconstruction context is calibrated, and stores it in the result buffer. |
| `M_LINE_ALREADY_EXTRACTED` | Specifies that the uncorrected depth map and intensity map are given as input. Specify this control flag only if the 3D Reconstruction module should not perform the laser line extraction, as is the case for 3D cameras that perform laser line extraction. |
