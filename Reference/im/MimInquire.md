---
doctype: Reference
module: im
function: MimInquire
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / im / MimInquire"
json_schema: 1
---

# MimInquire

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

> Inquire about an image processing context or result buffer setting.

## Syntax

```c
AIL_INT MimInquire(
    AIL_ID    ContextOrResultImId,  //in
    AIL_INT64 InquireType,          //in
    void *    UserVarPtr            //out
)
```

## Description

This function inquires information about an image processing context or result buffer setting. The image processing context or result buffer must have been allocated with [`MimAlloc`](../../Reference/im/MimAlloc.md) or [`MimAllocResult`](../../Reference/im/MimAllocResult.md), respectively.

## Parameters

### `ContextOrResultImId` *(in, AIL_ID)*

Specifies the identifier of the image processing context or result buffer about which to inquire information.

### `InquireType` *(in, AIL_INT64)*

Specifies the type of information about which to inquire.

### `UserVarPtr` *(out, *void)*

Specifies the address of the variable in which to write the requested information. Since the [`MimInquire`](../../Reference/im/MimInquire.md) function also returns the requested information, you can set this parameter to `M_NULL`.

## Parameter Associations

### For inquiring about any image processing result buffer

For any image processing result buffer, the [`ContextOrResultImId`](../../Reference/im/MimInquire.md) and [`InquireType`](../../Reference/im/MimInquire.md) parameters can be set to one of the following.

---

### `Image processing result buffer ID`

Specifies an image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md).

#### `M_ALLOCATED_TYPE`

Inquires the image processing result buffer's data type, as was set using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) upon allocation.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image processing result buffer's data-type cannot be determined. Note that any result buffer that does not support allocation with a combination value from the [`data`](../../Reference/im/MimAllocResult.md) table will return this value. |
| `M_TYPE_AIL_FLOAT` | Specifies that the image processing result buffer was allocated with an _AIL_FLOAT_ data-type. |
| `M_TYPE_AIL_INT` | Specifies that the image processing result buffer was allocated with an _AIL_INT_ data-type. |

#### `M_MODIFICATION_COUNT`

Inquires the number of modifications made to the result buffer since it was allocated.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the number of modifications. |

#### `M_OWNER_SYSTEM`

Inquires the identifier of the system on which the result buffer is allocated.

| Value | Description |
| --- | --- |
| `M_DEFAULT_HOST` | Specifies the default Host system of the current Aurora Imaging Library application. |
| `System identifier` | Specifies a valid system identifier, previously allocated using [`MsysAlloc`](../../Reference/sys/MsysAlloc.md). |

#### `M_RESULT_SIZE`

Inquires the number of entries in the result buffer.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies that Aurora Imaging Library automatically establishes the size of the result buffer. |
| `Value > 0` | Specifies the number of buffer entries. |

#### `M_RESULT_TYPE`

Inquires the attribute or nature of the result buffer.

| Value | Description |
| --- | --- |
| `M_AUGMENTATION_RESULT` | Specifies that the buffer can hold [`MimAugment`](../../Reference/im/MimAugment.md) results. |
| `M_COUNT_LIST` | Specifies that the buffer can hold [`MimCountDifference`](../../Reference/im/MimCountDifference.md) results. |
| `M_EVENT_LIST` | Specifies that the buffer can hold [`MimLocateEvent`](../../Reference/im/MimLocateEvent.md) results. |
| `M_EXTREME_LIST` | Specifies that the buffer can hold [`MimFindExtreme`](../../Reference/im/MimFindExtreme.md) results. |
| `M_FIND_ORIENTATION_LIST` | Specifies that the buffer can hold [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md) results. |
| `M_HIST_LIST` | Specifies that the buffer can hold [`MimHistogram`](../../Reference/im/MimHistogram.md) results. |
| `M_LOCATE_DIFFERENCE_RESULT` | Specifies that the buffer can hold [`MimLocateDifference`](../../Reference/im/MimLocateDifference.md) results. |
| `M_LOCATE_EVENT_RESULT` | Specifies that the buffer can hold [`MimLocateEvent`](../../Reference/im/MimLocateEvent.md) results. |
| `M_LOCATE_PEAK_1D_RESULT` | Specifies that the buffer can hold [`MimLocatePeak1d`](../../Reference/im/MimLocatePeak1d.md) results. |
| `M_PROJ_LIST` | Specifies that the buffer can hold [`MimProjection`](../../Reference/im/MimProjection.md) results. |
| `M_STATISTICS_RESULT` | Specifies that the buffer can hold [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md) results. |
| `M_WAVELET_TRANSFORM_RESULT` | Specifies that the buffer can hold results from [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) and [`MimWaveletDenoise`](../../Reference/im/MimWaveletDenoise.md). |

### For inquiring about any image processing context

For any image processing context, the [`ContextOrResultImId`](../../Reference/im/MimInquire.md) and [`InquireType`](../../Reference/im/MimInquire.md) parameters can be set to the following:

---

### `Image processing context ID`

Specifies an image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md).

#### `M_CONTEXT_TYPE`

Inquires the type of the image processing context.

| Value | Description |
| --- | --- |
| `M_AUGMENTATION_CONTEXT` | Specifies an image processing context that can be used with [`MimAugment`](../../Reference/im/MimAugment.md). |
| `M_BINARIZE_ADAPTIVE_CONTEXT` | Specifies an image processing context that can be used with [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) to perform an adaptive binarization. |
| `M_BINARIZE_ADAPTIVE_CORE_CONTEXT` | Specifies an image processing context that can be used with [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) to perform a more efficient adaptive binarization. |
| `M_BINARIZE_ADAPTIVE_FROM_SEED_CONTEXT` | Specifies an image processing context that can be used with [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) to perform an adaptive binarization using seeds. |
| `M_DEAD_PIXEL_CONTEXT` | Specifies an image processing context that can be used with [`MimDeadPixelCorrection`](../../Reference/im/MimDeadPixelCorrection.md). |
| `M_DEINTERLACE_CONTEXT` | Specifies an image processing context that can be used with [`MimDeinterlace`](../../Reference/im/MimDeinterlace.md). |
| `M_DEVIATION_FILTER_CONTEXT` | Specifies an image processing context that can be used to perform a deviation filter operation with [`MimConvolve`](../../Reference/im/MimConvolve.md). |
| `M_FILTER_MAJORITY_CONTEXT` | Specifies an image processing context that can be used with [`MimFilterMajority`](../../Reference/im/MimFilterMajority.md). |
| `M_FIND_ORIENTATION_CONTEXT` | Specifies an image processing context that can be used with [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md). |
| `M_FLAT_FIELD_CONTEXT` | Specifies an image processing context that can be used with [`MimFlatField`](../../Reference/im/MimFlatField.md). |
| `M_HISTOGRAM_EQUALIZE_ADAPTIVE_CONTEXT` | Specifies an image processing context that can be used with [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md). |
| `M_IM_REMAP_CONTEXT` | Specifies an image processing context that can be used with [`MimRemap`](../../Reference/im/MimRemap.md). |
| `M_LINEAR_FILTER_IIR_CONTEXT` | Specifies an image processing context that can be used with [`MimConvolve`](../../Reference/im/MimConvolve.md) or [`MimDifferential`](../../Reference/im/MimDifferential.md). |
| `M_LOCATE_PEAK_1D_CONTEXT` | Specifies an image processing context that can be used with [`MimLocatePeak1d`](../../Reference/im/MimLocatePeak1d.md). |
| `M_MATCH_CONTEXT` | Specifies an image processing context that can be used with [`MimMatch`](../../Reference/im/MimMatch.md). |
| `M_MEAN_FILTER_CONTEXT` | Specifies an image processing context that can be used to perform a mean filter operation with [`MimConvolve`](../../Reference/im/MimConvolve.md). |
| `M_REARRANGE_CONTEXT` | Specifies an image processing context that can be used with [`MimRearrange`](../../Reference/im/MimRearrange.md). |
| `M_STATISTICS_CONTEXT` | Specifies an image processing context that can be used with [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md). |
| `M_STATISTICS_CUMULATIVE_CONTEXT` | Specifies an image processing context that can be used with [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md) when calculating statistics from multiple images. |
| `M_UNWARP_ALONG_PATH_CONTEXT` | Specifies an image processing context that can be used with [`MimUnwarpAlongPath`](../../Reference/im/MimUnwarpAlongPath.md). |
| `M_WAVELET_TRANSFORM_CONTEXT` | Specifies an image processing context that can be used with [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) and [`MimWaveletDenoise`](../../Reference/im/MimWaveletDenoise.md). |
| `M_WAVELET_TRANSFORM_CUSTOM_CONTEXT` | Specifies a custom image processing context that can be used with [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) and [`MimWaveletDenoise`](../../Reference/im/MimWaveletDenoise.md). |

### For inquiring about a specific type of image processing context

For an image processing context of a specific type, the [`ContextOrResultImId`](../../Reference/im/MimInquire.md) and [`InquireType`](../../Reference/im/MimInquire.md) parameters can be set to one of the following:

---

### `Adaptive binarize context ID`

Specifies an adaptive binarize context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_BINARIZE_ADAPTIVE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) operations.

#### `M_AVERAGE_MODE`

Inquires how Aurora Imaging Library establishes average pixel values.

| Value | Description |
| --- | --- |
| `M_GAUSSIAN` | Specifies a Gaussian type average. |
| `M_UNIFORM` *(default)* | Specifies a uniform type average. |

#### `M_FOREGROUND_VALUE`

Inquires whether the objects to binarize are lighter or darker than the background.

| Value | Description |
| --- | --- |
| `M_FOREGROUND_BLACK` | Specifies that the objects to binarize are darker than the background. |
| `M_FOREGROUND_WHITE` *(default)* | Specifies that the objects to binarize are lighter than the background. |

#### `M_GLOBAL_MAX`

Inquires the maximum threshold value.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies that there is no maximum threshold value restriction imposed by [`M_GLOBAL_MAX`](../../Reference/im/MimInquire.md). |
| `Value` | Specifies the maximum threshold value. |
| `M_UNKNOWN` | Specifies that there is no maximum threshold value restriction. |

#### `M_GLOBAL_MIN`

Inquires the minimum threshold value.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies that there is no minimum threshold value restriction imposed by [`M_GLOBAL_MIN`](../../Reference/im/MimInquire.md). |
| `Value` | Specifies the minimum threshold value. |
| `M_UNKNOWN` | Specifies that there is no minimum threshold value restriction. |

#### `M_GLOBAL_OFFSET`

Inquires the offset to add to each established threshold value.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the offset. |

#### `M_GLOBAL_OFFSET_SECOND_PASS`

Inquires the offset to apply to the threshold values for the second pass of a hysteresis adaptive binarization.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the offset. |

#### `M_LOCAL_DIMENSION`

Inquires the size of the neighborhood that the threshold mode uses to establish threshold values.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the size of the neighborhood, in pixels. |

#### `M_MINIMUM_CONTRAST`

Inquires the minimum contrast between background and foreground pixels.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum contrast. |

#### `M_NIBLACK_BIAS`

Inquires the bias for Niblack's binarization mode.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the bias. |

#### `M_NIBLACK_BIAS_SECOND_PASS`

Inquires the bias for the second pass of a Niblack adaptive binarization that uses a hysteresis process.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the bias. |

#### `M_THRESHOLD_MODE`

Inquires how Aurora Imaging Library establishes the threshold values with which to binarize the source image.

| Value | Description |
| --- | --- |
| `M_BERNSEN` | Specifies that threshold values are established using Bernsen's adaptive threshold algorithm. |
| `M_LOCAL_MEAN` | Specifies that threshold values are established using adaptive local mean calculations. |
| `M_NIBLACK` *(default)* | Specifies that threshold values are established using Niblack's adaptive threshold algorithm. |
| `M_PSEUDOMEDIAN` | Specifies that threshold values are established using adaptive pseudomedian calculations. |

#### `M_THRESHOLD_TYPE`

Inquires the threshold type used for the adaptive binarization.

| Value | Description |
| --- | --- |
| `M_HYSTERESIS` | Specifies that the adaptive binarization uses a hysteresis process. |
| `M_IN_RANGE` | Specifies to use the values inside the range defined by the two passes as the foreground. |
| `M_OUT_RANGE` | Specifies to use the values outside the range defined by the two passes as the foreground. |
| `M_SINGLE` *(default)* | Specifies to use a single pass of the specified threshold. |

---

### `Adaptive binarize core context ID`

Specifies an adaptive binarize core context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_BINARIZE_ADAPTIVE_CORE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) operations.

#### `M_CONDITION`

Inquires the condition that determines the behavior of the adaptive binarization operation.

| Value | Description |
| --- | --- |
| `M_GREATER` *(default)* | Specifies that pixels greater than the calculated threshold value will become white pixels. |
| `M_GREATER_OR_EQUAL` | Specifies that pixels greater than or equal to the calculated threshold value will become white pixels. |
| `M_LESS` | Specifies that pixels less than the calculated threshold value will become white pixels. |
| `M_LESS_OR_EQUAL` | Specifies that pixels less than or equal to the calculated threshold value will become white pixels. |

#### `M_DEVIATION_MULTIPLIER`

Inquires the multiplier that modulates the contribution of the standard deviation in the calculated threshold values.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the multiplier. |

#### `M_GLOBAL_MAX`

Inquires the maximum threshold value.

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies to use the maximum of the range of the threshold buffer. |
| `Value` | Specifies the maximum threshold value. |

#### `M_GLOBAL_MIN`

Inquires the minimum threshold value.

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies to use the minimum of the range of the threshold buffer. |
| `Value` | Specifies the minimum threshold value. |

#### `M_GLOBAL_OFFSET`

Inquires the offset to add to each established threshold value.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the offset. |

#### `M_LOW_CONTRAST_VALUE`

Inquires the backup threshold value to use when the contrast of a given neighborhood is too low.

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies to use the middle of the range of the threshold image buffer. |
| `Value` | Specifies the threshold value. |

#### `M_MINIMUM_CONTRAST`

Inquires the minimum contrast between background and foreground pixels.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum contrast. |

#### `M_NEIGHBORHOOD_SIZE`

Inquires the size of the neighborhood to use for the calculation of the threshold values.

| Value | Description |
| --- | --- |
| `0 < Value <= 181` *(default)* | Specifies the size of the neighborhood. |

#### `M_THRESHOLD_MODE`

Inquires how Aurora Imaging Library establishes the threshold values with which to binarize the source image.

| Value | Description |
| --- | --- |
| `M_LOCAL_MEAN` | Specifies that threshold values are established using adaptive local mean calculations. |
| `M_NIBLACK` *(default)* | Specifies that threshold values are established using Niblack's adaptive threshold algorithm. |

---

### `Adaptive binarize from seed context ID`

Specifies an adaptive binarize context that uses seeds, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_BINARIZE_ADAPTIVE_FROM_SEED_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimBinarizeAdaptive`](../../Reference/im/MimBinarizeAdaptive.md) operations.

#### `M_FOREGROUND_VALUE`

Inquires whether the objects to binarize are lighter or darker than the background.

| Value | Description |
| --- | --- |
| `M_FOREGROUND_BLACK` | Specifies that the objects to binarize are darker than the background. |
| `M_FOREGROUND_WHITE` *(default)* | Specifies that the objects to binarize are lighter than the background. |

#### `M_GLOBAL_OFFSET`

Inquires the offset to add to each established threshold value.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the offset. |

#### `M_NB_ITERATIONS`

Inquires the number of times to perform the adaptive threshold process specified with [`M_THRESHOLD_MODE`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_TO_IDEMPOTENCE` *(default)* | Specifies that the threshold process iterates until idempotence is reached. |
| `Value > 0` | Specifies the number of iterations. |

#### `M_NB_SEED_ITERATIONS`

Inquires the number of iterations with which to internally establish seeds.

| Value | Description |
| --- | --- |
| `Value > 0` *(default)* | Specifies the number of iterations. |

#### `M_THRESHOLD_MODE`

Inquires how Aurora Imaging Library uses seeds to establish the threshold values with which to binarize the source image.

| Value | Description |
| --- | --- |
| `M_LEVEL` | Specifies that threshold values are established using an adaptive leveling. |
| `M_RECONSTRUCT` *(default)* | Specifies that threshold values are established using an adaptive geodesic reconstruction. |
| `M_TOGGLE` | Specifies that threshold values are established as one of two possibilities, defined by the seeds. |

---

### `Augmentation context ID`

Specifies an augmentation context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_AUGMENTATION_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimAugment`](../../Reference/im/MimAugment.md) operations.

#### `M_AUG_ASPECT_RATIO_OP`

Inquires whether to enable the aspect ratio operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_ASPECT_RATIO_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_ASPECT_RATIO_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_ASPECT_RATIO_OP_MAX`

Inquires the maximum aspect ratio to apply for [`M_AUG_ASPECT_RATIO_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 16.0` *(default)* | Specifies the maximum aspect ratio. |

#### `M_AUG_ASPECT_RATIO_OP_MIN`

Inquires the minimum aspect ratio to apply for [`M_AUG_ASPECT_RATIO_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 16.0` *(default)* | Specifies the minimum aspect ratio. |

#### `M_AUG_ASPECT_RATIO_OP_MODE`

Inquires the aspect ratio mode to apply for [`M_AUG_ASPECT_RATIO_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_BOTH` *(default)* | Specifies that Aurora Imaging Library sets the aspect ratio mode. |
| `M_INVERT` | Specifies to apply the aspect ratio as height/width. |
| `M_NORMAL` | Specifies to apply the aspect ratio as width/height. |

#### `M_AUG_BLUR_MOTION_OP`

Inquires whether to enable the operation that applies a motion blur kernel with random direction and kernel size.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_BLUR_MOTION_OP_ANGLE_MAX`

Inquires the maximum value for the motion blur angle's random distribution [min, max], to apply for [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the maximum value for the motion blur angle's random distribution [min, max]. |

#### `M_AUG_BLUR_MOTION_OP_ANGLE_MIN`

Inquires the minimum value for the motion blur angle's random distribution [min, max], to apply for [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the minimum value for the motion blur angle's random distribution [min, max]. |

#### `M_AUG_BLUR_MOTION_OP_SIZE_MAX`

Inquires the maximum value for the kernel size's random distribution [min, max], to apply for [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `5 <= Value <= 15` *(default)* | Specifies the maximum value for the kernel size's random distribution. |

#### `M_AUG_BLUR_MOTION_OP_SIZE_MIN`

Inquires the minimum value for the kernel size's random distribution [min, max], to apply for [`M_AUG_BLUR_MOTION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `5 <= Value <= 15` *(default)* | Specifies the min value for the kernel size's random distribution. |

#### `M_AUG_CROP_OP`

Inquires whether to enable the crop operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_CROP_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_CROP_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_CROP_OP_FACTOR_X`

Inquires the crop width factor, to apply for [`M_AUG_CROP_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the width factor. |

#### `M_AUG_CROP_OP_FACTOR_Y`

Inquires the crop height factor, to apply for[`M_AUG_CROP_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the height factor. |

#### `M_AUG_CROP_OP_RESIZE`

Inquires the crop rese option, to apply for [`M_AUG_CROP_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_FALSE` *(default)* | Specifies to not resize. |
| `M_TRUE` | Specifies to resize the crop dimensions according to the destination buffer size ([`MimAugment`](../../Reference/im/MimAugment.md)). |

#### `M_AUG_DILATION_ASYM_OP`

Inquires whether to enable the asymmetrical dilation operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_DILATION_ASYM_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_DILATION_ASYM_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_DILATION_ASYM_OP_NB_ITERATIONS_MAX`

Inquires the maximum number of iterations for dilation, to apply for [`M_AUG_DILATION_ASYM_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of iterations. |

#### `M_AUG_DILATION_OP`

Inquires whether the dilation operation was enabled.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_DILATION_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_DILATION_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_DILATION_OP_NB_ITERATIONS_MAX`

Inquires the maximum number of iterations, to apply for [`M_AUG_DILATION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of iterations. |

#### `M_AUG_EROSION_ASYM_OP`

Inquires whether to enable the asymmetrical erosion operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_EROSION_ASYM_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_EROSION_ASYM_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_EROSION_ASYM_OP_NB_ITERATIONS_MAX`

Inquires the maximum number of iterations for dilation, to apply for [`M_AUG_EROSION_ASYM_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of iterations. |

#### `M_AUG_EROSION_OP`

Inquires whether to enable the erosion operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_EROSION_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_EROSION_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_EROSION_OP_NB_ITERATIONS_MAX`

Inquires the maximum number of iterations, to apply for [`M_AUG_EROSION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of iterations. |

#### `M_AUG_FLIP_OP`

Inquires whether to enable the flip operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_FLIP_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_FLIP_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_FLIP_OP_DIRECTION`

Inquires the maximum number of iterations, to apply for [`M_AUG_EROSION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the maximum number of iterations. |

#### `M_AUG_GAMMA_OP`

Inquires whether to enable the gamma correction operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_GAMMA_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_GAMMA_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_GAMMA_OP_DELTA`

Inquires the range for the random distribution of gamma values [gamma - delta, gamma + delta], to apply for [`M_AUG_GAMMA_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 10.0` *(default)* | Specifies the range for the random distribution of gamma values. |

#### `M_AUG_GAMMA_OP_MODE`

Inquires the gamma correction mode, to apply for [`M_AUG_GAMMA_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_ALL_BANDS` *(default)* | Specifies to apply the same gamma correction to each band. |
| `M_PER_BAND` | Specifies to apply a different random gamma correction to each band. |

#### `M_AUG_GAMMA_OP_VALUE`

Inquires the gamma value, to apply for [`M_AUG_GAMMA_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 10.0` *(default)* | Specifies the gamma value. |

#### `M_AUG_HSV_VALUE_GAIN_OP`

Inquires whether to enable the operation that multiplies (gain) the color image's value band (HSV) by a random factor.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_HSV_VALUE_GAIN_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_HSV_VALUE_GAIN_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_HSV_VALUE_GAIN_OP_MAX`

Inquires the maximum value for the random value factor's distribution [min, max], to use for [`M_AUG_HSV_VALUE_GAIN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum value for the random value factor's distribution. |

#### `M_AUG_HSV_VALUE_GAIN_OP_MIN`

Inquires the minimum value for the random value factor's distribution [min, max], to use for [`M_AUG_HSV_VALUE_GAIN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum value for the random value factor's distribution. |

#### `M_AUG_HUE_OFFSET_OP`

Inquires whether to enable the operation that adds a random hue angle to hue values.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_HUE_OFFSET_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_HUE_OFFSET_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_HUE_OFFSET_OP_MAX`

Inquires the maximum value for the random hue angles' distribution [min, max], to use for [`M_AUG_HUE_OFFSET_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the maximum value for the random hue angles' distribution [min, max]. |

#### `M_AUG_HUE_OFFSET_OP_MIN`

Inquires the minimum value for the random hue angles' distribution [min, max], to use for [`M_AUG_HUE_OFFSET_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the minimum value for the random hue angles' distribution [min, max]. |

#### `M_AUG_INTENSITY_ADD_OP`

Inquires whether to enable the intensity addition (offset) operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_INTENSITY_ADD_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_INTENSITY_ADD_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_INTENSITY_ADD_OP_DELTA`

Inquires the range for the random distribution of intensity addition (offset) values [offset - delta, offset + delta], to apply for [`M_AUG_INTENSITY_ADD_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the data type and data depth of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `Value >= 0.0` | Specifies the range for the random distribution of intensity addition (offset) values. |

#### `M_AUG_INTENSITY_ADD_OP_MODE`

Inquires the intensity addition value (offset) mode, to apply for [`M_AUG_INTENSITY_ADD_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_ALL_BANDS` | Specifies to apply the intensity addition value (offset) to each band. |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the number of bands of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `M_LUMINANCE` | Specifies to apply the intensity addition value (offset) to the luminance band only. |

#### `M_AUG_INTENSITY_ADD_OP_VALUE`

Inquires the intensity addition value (offset), to apply for [`M_AUG_INTENSITY_ADD_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the intensity addition value (offset). |

#### `M_AUG_INTENSITY_MULTIPLY_OP`

Inquires whether to enable the intensity multiplication (gain) operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_INTENSITY_MULTIPLY_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_INTENSITY_MULTIPLY_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_INTENSITY_MULTIPLY_OP_DELTA`

Inquires the range for the random distribution of the intensity multiplication (gain) values [gain - delta, gain + delta], to apply for [`M_AUG_INTENSITY_MULTIPLY_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the range for the random distribution of the intensity multiplication (gain) values. |

#### `M_AUG_INTENSITY_MULTIPLY_OP_MODE`

Inquires the multiplication value (gain) mode, to apply for [`M_AUG_INTENSITY_MULTIPLY_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_ALL_BANDS` | Specifies to apply the multiplication value (gain) to each band. |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the number of bands of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `M_LUMINANCE` | Specifies to apply the multiplication value (gain) to the luminance band only. |

#### `M_AUG_INTENSITY_MULTIPLY_OP_VALUE`

Inquires the intensity multiplication value (gain), to apply for [`M_AUG_INTENSITY_MULTIPLY_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the intensity multiplication value (gain). |

#### `M_AUG_LIGHTING_DIRECTIONAL_OP`

Inquires whether to enable the directional lighting (add ramp) operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_LIGHTING_DIRECTIONAL_OP_ANGLE_MAX`

Inquires an illumination to add to the image at a random angle (ramp), to apply for [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the maximum angle (ramp) with which to add the illumination, in degrees. |

#### `M_AUG_LIGHTING_DIRECTIONAL_OP_INTENSITY_MAX`

Inquires the maximum light intensity, to use for [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum light intensity. |

#### `M_AUG_LIGHTING_DIRECTIONAL_OP_INTENSITY_MIN`

Inquires the minimum light intensity, to use for [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum light intensity. |

#### `M_AUG_LIGHTING_DIRECTIONAL_OP_MODE`

Inquires the directional lighting operation mode, to apply for [`M_AUG_LIGHTING_DIRECTIONAL_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_ALL_BANDS` | Specifies to apply the directional lighting to each band. |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the number of bands of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `M_LUMINANCE` | Specifies to apply the directional lighting to the luminance band only. |

#### `M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP`

Inquires whether to enable the operation that applies a Gaussian additive noise with the option of a random noise standard deviation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP_STDDEV`

Inquires standard deviation for noise, to apply for [`M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the data type and data depth of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `Value >= 0.0` | Specifies the standard deviation for noise. |

#### `M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP_STDDEV_DELTA`

Inquires the range for the random distribution of noise standard deviation values [stddev - delta, stddev + delta], to apply for [`M_AUG_NOISE_GAUSSIAN_ADDITIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_AUTO_VALUE` *(default)* | Specifies a value that is automatically established according to the data type and data depth of the source image buffer with which to perform [`MimAugment`](../../Reference/im/MimAugment.md). |
| `Value >= 0.0` | Specifies the range for the random distribution of noise standard deviation values. |

#### `M_AUG_NOISE_MULTIPLICATIVE_OP`

Inquires whether to enable the operation that applies a multiplicative noise with option of a random noise standard deviation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_NOISE_MULTIPLICATIVE_OP_DISTRIBUTION`

Inquires the uniform distribution for noise generation, to apply for [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_GAUSSIAN` | Specifies a Gaussian distribution for noise generation. |
| `M_UNIFORM` *(default)* | Specifies a uniform distribution for noise generation. |

#### `M_AUG_NOISE_MULTIPLICATIVE_OP_INTENSITY_MIN`

Inquires an optional minimum noise intensity value (white noise threshold), to apply for [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies an optional minimum noise intensity value (white noise threshold). |

#### `M_AUG_NOISE_MULTIPLICATIVE_OP_STDDEV`

Inquires the standard deviation for noise, to apply for [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the standard deviation for noise. |

#### `M_AUG_NOISE_MULTIPLICATIVE_OP_STDDEV_DELTA`

Inquires the range for the random distribution of noise standard deviation values [stddev - delta, stddev + delta], to apply for [`M_AUG_NOISE_MULTIPLICATIVE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the range for the random distribution of noise standard deviation values. |

#### `M_AUG_NOISE_SALT_PEPPER_OP`

Inquires whether to enable salt and pepper noise with the option of random density.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_NOISE_SALT_PEPPER_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_NOISE_SALT_PEPPER_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_NOISE_SALT_PEPPER_OP_DENSITY`

Inquires the density value for salt and pepper noise, to use for [`M_AUG_NOISE_SALT_PEPPER_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the density value for salt and pepper noise. |

#### `M_AUG_NOISE_SALT_PEPPER_OP_DENSITY_DELTA`

Inquires the range for the random distribution of noise density values [density - delta, density + delta], to use for [`M_AUG_NOISE_SALT_PEPPER_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the range for the random distribution of noise density values. |

#### `M_AUG_REDUCE_OP`

Inquires whether to enable the reduce operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_REDUCE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_REDUCE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_REDUCE_OP_BACKGROUND_COLOR`

Inquires the background color to use for [`M_AUG_REDUCE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_RGB888` | Specifies the RGB value to use as the background color. |
| `M_COLOR_BLACK` *(default)* | Specifies the color black. |
| `M_COLOR_BLUE` | Specifies the color blue. |
| `M_COLOR_BRIGHT_GRAY` | Specifies the color bright gray. |
| `M_COLOR_CYAN` | Specifies the color cyan. |
| `M_COLOR_DARK_BLUE` | Specifies the color dark blue. |
| `M_COLOR_DARK_CYAN` | Specifies the color dark cyan. |
| `M_COLOR_DARK_GREEN` | Specifies the color dark green. |
| `M_COLOR_DARK_MAGENTA` | Specifies the color dark magenta. |
| `M_COLOR_DARK_RED` | Specifies the color dark red. |
| `M_COLOR_DARK_YELLOW` | Specifies the color dark yellow. |
| `M_COLOR_DONT_CARE_CLASS` | Specifies the color (255, 255, 255). |
| `M_COLOR_GRAY` | Specifies the color gray. |
| `M_COLOR_GREEN` | Specifies the color green. |
| `M_COLOR_LIGHT_BLUE` | Specifies the color light blue. |
| `M_COLOR_LIGHT_GRAY` | Specifies the color light gray. |
| `M_COLOR_LIGHT_GREEN` | Specifies the color light green. |
| `M_COLOR_LIGHT_WHITE` | Specifies the color light white. |
| `M_COLOR_MAGENTA` | Specifies the color magenta. |
| `M_COLOR_RED` | Specifies the color red. |
| `M_COLOR_WHITE` | Specifies the color white. |
| `M_COLOR_YELLOW` | Specifies the color yellow. |
| `Value` | Specifies a grayscale value. |
| `Byte-encoded RGB value` | Specifies an encoded RGB value. To verify if the value is a byte-encoded RGB value, use the **M_IS_RGB888** macro. To retrieve the R, G, and B bands, use the **M_RGB888_R**, **M_RGB888_G**, and **M_RGB888_B** macros. |

#### `M_AUG_REDUCE_OP_FACTOR_MAX`

Inquires the maximum scale factor by which to reduce the image for [`M_AUG_REDUCE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value; the default value is 0.9. |
| `0.0 < Value <= 1.0` | Specifies the maximum scale factor. |

#### `M_AUG_REDUCE_OP_FACTOR_MIN`

Inquires the minimum scale factor by which to reduce the image for [`M_AUG_REDUCE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default value; the default value is 0.5. |
| `0.0 < Value <= 1.0` | Specifies the minimum scale factor. |

#### `M_AUG_RNG_INIT_VALUE`

Inquires the initialization value for the internal random number generator, when [`M_AUG_SEED_MODE`](../../Reference/im/MimControl.md) is set to [`M_RNG_AUTO`](../../Reference/im/MimControl.md) or [`M_RNG_INIT_VALUE`](../../Reference/im/MimControl.md). If you specified [`M_RNG_AUTO`](../../Reference/im/MimControl.md), you must preprocess the augmentation context before inquiring the initialization value.

| Value | Description |
| --- | --- |
| `0 <= Value < AIL_INT32_MAX` *(default)* | Specifies the explicit initialization value for the internal random number generator. |

#### `M_AUG_ROTATION_OP`

Inquires whether to enable the rotation operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_ROTATION_OP_ANGLE_DELTA`

Inquires the delta angle, to apply for[`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the delta angle, in degrees. |

#### `M_AUG_ROTATION_OP_ANGLE_MAX`

Inquires the maximum rotation angle, to apply for [`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the maximum rotation angle, in degrees. |

#### `M_AUG_ROTATION_OP_ANGLE_MIN`

Inquires the minimum rotation angle, to apply for [`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the minimum rotation angle, in degrees. |

#### `M_AUG_ROTATION_OP_ANGLE_REF`

Inquires the reference angle. All other angles for[`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md)will be calculated relative to this angle.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the reference angle, in degrees. |

#### `M_AUG_ROTATION_OP_ANGLE_STEP`

Inquires the step size, to apply for[`M_AUG_ROTATION_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 360.0` *(default)* | Specifies the reference angle, in degrees. |

#### `M_AUG_SATURATION_GAIN_OP`

Inquires whether to enable the multiplication (gain) of saturation band (HSV) operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SATURATION_GAIN_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SATURATION_GAIN_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SATURATION_GAIN_OP_MAX`

Inquires the maximum value for the random saturation factor's distribution [min, max], to use for [`M_AUG_SATURATION_GAIN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum value for the random saturation factor's distribution. |

#### `M_AUG_SATURATION_GAIN_OP_MIN`

Inquires the minimum value for the random saturation factor's distribution [min, max], to use for [`M_AUG_SATURATION_GAIN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum value for the random saturation factor's distribution. |

#### `M_AUG_SCALE_OP`

Inquires whether to enable the scale operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SCALE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SCALE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SCALE_OP_FACTOR_MAX`

Inquires the maximum scale factor, to apply for [`M_AUG_SCALE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 16.0` *(default)* | Specifies the maximum scale factor. |

#### `M_AUG_SCALE_OP_FACTOR_MIN`

Inquires the minimum scale factor, to apply for [`M_AUG_SCALE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 16.0` *(default)* | Specifies the minimum scale factor. |

#### `M_AUG_SEED_MODE`

Inquires the mode with which to initialize seeds.

| Value | Description |
| --- | --- |
| `M_RNG_AUTO` *(default)* | Specifies that the initialization value of the internal random number generator is chosen at random. |
| `M_RNG_INIT_VALUE` | Specifies an explicit initialization value for the internal random number generator, using [`M_AUG_RNG_INIT_VALUE`](../../Reference/im/MimInquire.md). |
| `M_USER_DEFINED_SEED` | Specifies a user-defined value for the seeds, using [`MimAugment`](../../Reference/im/MimAugment.md) with the [`SeedValue`](../../Reference/im/MimAugment.md) parameter. |

#### `M_AUG_SHARPEN_DERICHE_OP`

Inquires whether to enable the operation that applies a Deriche sharpening filter with a random filter smoothness value.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SHARPEN_DERICHE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SHARPEN_DERICHE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SHARPEN_DERICHE_OP_FACTOR_MAX`

Inquires the maximum value for the sharpen filter smoothness value's random distribution [min, max], to apply for [`M_AUG_SHARPEN_DERICHE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the maximum value for the sharpen filter smoothness value's random distribution [min, max]. |

#### `M_AUG_SHARPEN_DERICHE_OP_FACTOR_MIN`

Inquires the minimum value for the sharpen filter smoothness value's random distribution [min, max], to apply for [`M_AUG_SHARPEN_DERICHE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the minimum value for the sharpen filter smoothness value's random distribution [min, max]. |

#### `M_AUG_SHEAR_X_OP`

Inquires whether to enable the X-direction shear operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SHEAR_X_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SHEAR_X_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SHEAR_X_OP_MAX`

Inquires the maximum value for the X-coefficient's random distribution [min, max], to use for [`M_AUG_SHEAR_X_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the maximum value for the X-coefficient's random distribution [min, max]. |

#### `M_AUG_SHEAR_X_OP_MIN`

Inquires the minimum value for the X-coefficient's random distribution [min, max], to use for [`M_AUG_SHEAR_X_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the minimum value for the X-coefficient's random distribution [min, max]. |

#### `M_AUG_SHEAR_Y_OP`

Inquires whether to enable the Y-direction shear operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SHEAR_Y_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SHEAR_Y_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SHEAR_Y_OP_MAX`

Inquires the maximum value for the Y-coefficient's random distribution [min, max], to use for [`M_AUG_SHEAR_Y_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the maximum value for the Y-coefficient's random distribution [min, max]. |

#### `M_AUG_SHEAR_Y_OP_MIN`

Inquires the minimum value for the Y-coefficient's random distribution [min, max], to use for [`M_AUG_SHEAR_Y_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 1.0` *(default)* | Specifies the minimum value for the Y-coefficient's random distribution [min, max]. |

#### `M_AUG_SMOOTH_DERICHE_OP`

Inquires whether to enable the operation that performs a Deriche filter smoothing with random filter smoothness value.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SMOOTH_DERICHE_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SMOOTH_DERICHE_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SMOOTH_DERICHE_OP_FACTOR_MAX`

Inquires the maximum value for the Deriche smoothness value's random distribution [min, max], to use for [`M_AUG_SMOOTH_DERICHE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the maximum value for the Deriche smoothness value's random distribution [min, max]. |

#### `M_AUG_SMOOTH_DERICHE_OP_FACTOR_MIN`

Inquires the minimum value for the Deriche smoothness value's random distribution [min, max], to use for [`M_AUG_SMOOTH_DERICHE_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the minimum value for the Deriche smoothness value's random distribution [min, max]. |

#### `M_AUG_SMOOTH_GAUSSIAN_OP`

Inquires whether to enable the operation that performs a blurring of the image with a Gaussian blurring kernel calculated using a Gaussian function with a random standard deviation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_SMOOTH_GAUSSIAN_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_SMOOTH_GAUSSIAN_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_SMOOTH_GAUSSIAN_OP_STDDEV_MAX`

Inquires the maximum value for the Gaussian standard deviation's random distribution [min, max], to apply for [`M_AUG_SMOOTH_GAUSSIAN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum value for the Gaussian standard deviation's random distribution [min, max]. |

#### `M_AUG_SMOOTH_GAUSSIAN_OP_STDDEV_MIN`

Inquires the minimum value for the Gaussian standard deviation's random distribution [min, max], to apply for [`M_AUG_SMOOTH_GAUSSIAN_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the minimum value for the Gaussian standard deviation's random distribution [min, max]. |

#### `M_AUG_TRANSLATION_X_OP`

Inquires whether to enable the X-direction translation operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_TRANSLATION_X_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_TRANSLATION_X_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_TRANSLATION_X_OP_MAX`

Inquires the maximum translation in the X-direction, to apply for [`M_AUG_TRANSLATION_X_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum translation in the X-direction. |

#### `M_AUG_TRANSLATION_Y_OP`

Inquires whether to enable the Y-direction translation operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to disable [`M_AUG_TRANSLATION_Y_OP`](../../Reference/im/MimInquire.md). |
| `M_ENABLE` | Specifies to enable [`M_AUG_TRANSLATION_Y_OP`](../../Reference/im/MimInquire.md). |

#### `M_AUG_TRANSLATION_Y_OP_MAX`

Inquires the maximum translation in the Y-direction, to apply for [`M_AUG_TRANSLATION_Y_OP`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the maximum translation in the Y-direction. |

#### `M_PREPROCESSED`

Inquires whether the augmentation context was preprocessed (that is, whether [`MimAugment`](../../Reference/im/MimAugment.md)was called with [`M_PREPROCESS`](../../Reference/im/MimAugment.md)).

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the augmentation context was not preprocessed. |
| `M_TRUE` | Specifies that the augmentation context was preprocessed. |

---

### `Cumulative statistics image processing context ID`

Specifies a cumulative statistics image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_STATISTICS_CUMULATIVE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md) operations.

#### `M_PREPROCESSED`

Inquires whether the cumulative statistics image processing context was preprocessed (that is, whether [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md)was called).

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the cumulative statistics image processing context was not preprocessed. |
| `M_TRUE` | Specifies that the cumulative statistics image processing context was preprocessed. |

#### `M_SOURCE_SIZE_X`

Inquires the width of a typical source image.

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the width of a typical source image, in pixels. |
| `M_INVALID` | Specifies that the width has not been set. |

#### `M_SOURCE_SIZE_Y`

Inquires the height of a typical source image.

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the height of a typical source image, in pixels. |
| `M_INVALID` | Specifies that the height has not been set. |

#### `M_STAT_MAX`

Inquires whether to calculate the maximum pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MAX_ABS`

Inquires whether to calculate the maximum absolute pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MEAN`

Inquires whether to calculate the mean value of the pixels as the statistical operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MIN`

Inquires whether to calculate the minimum pixel value as the statistical operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MIN_ABS`

Inquires whether to calculate the minimum absolute pixel value as the statistical operation.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_NUMBER`

Inquires whether to keep track of the number of source images.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to keep track. |
| `M_ENABLE` | Specifies to keep track. |

#### `M_STAT_STANDARD_DEVIATION`

Inquires whether to calculate the standard deviation from the value of each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM`

Inquires whether to calculate the sum of the pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM_ABS`

Inquires whether to calculate the sum of the absolute pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM_OF_SQUARES`

Inquires whether to calculate the sum of the squared pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

---

### `Dead pixel correction image processing context ID`

Specifies a dead pixel correction image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_DEAD_PIXEL_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimDeadPixelCorrection`](../../Reference/im/MimDeadPixelCorrection.md) operations.

#### `M_DEAD_PIXELS_IMAGE_ATTRIBUTE`

Inquires the attribute of the dead pixels image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that dead pixels have not been specified using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DEAD_PIXELS`](../../Reference/im/MimControl.md) or using [`MimPut`](../../Reference/im/MimPut.md) with [`M_XY_DEAD_PIXELS`](../../Reference/im/MimPut.md). |
| `Value` | Specifies a bit-encoded value that indicates the image buffer's attributes, set at allocation. |

#### `M_DEAD_PIXELS_IMAGE_HEIGHT`

Inquires the height of the dead pixels image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that dead pixels have not been specified using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DEAD_PIXELS`](../../Reference/im/MimControl.md) or using [`MimPut`](../../Reference/im/MimPut.md) with [`M_XY_DEAD_PIXELS`](../../Reference/im/MimPut.md). |
| `Value` | Specifies the height, in pixels. |

#### `M_DEAD_PIXELS_IMAGE_NB_BANDS`

Inquires the number of bands of the dead pixels image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that dead pixels have not been specified using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DEAD_PIXELS`](../../Reference/im/MimControl.md) or using [`MimPut`](../../Reference/im/MimPut.md) with [`M_XY_DEAD_PIXELS`](../../Reference/im/MimPut.md). |
| `Value` | Specifies the number of bands. |

#### `M_DEAD_PIXELS_IMAGE_TYPE`

Inquires the bit depth and data type of the dead pixels image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that dead pixels have not been specified using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DEAD_PIXELS`](../../Reference/im/MimControl.md) or using [`MimPut`](../../Reference/im/MimPut.md) with [`M_XY_DEAD_PIXELS`](../../Reference/im/MimPut.md). |
| `depth value + M_FLOAT` | Specifies the data depth and that the data type is floating-point. |
| `depth value + M_SIGNED` | Specifies the data depth and that the data type is signed. |
| `depth value + M_UNSIGNED` | Specifies the data depth and that the data type is unsigned. |

#### `M_DEAD_PIXELS_IMAGE_WIDTH`

Inquires the width of the dead pixels image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that dead pixels have not been specified using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DEAD_PIXELS`](../../Reference/im/MimControl.md) or using [`MimPut`](../../Reference/im/MimPut.md) with [`M_XY_DEAD_PIXELS`](../../Reference/im/MimPut.md). |
| `Value` | Specifies the width, in pixels. |

#### `M_INTERPOLATION_MODE`

Inquires the interpolation mode used to establish the new value for dead pixels.

| Value | Description |
| --- | --- |
| `M_AVERAGE` *(default)* | Specifies to overwrite a dead pixel with an interpolation performed using a weighted average of all its neighboring pixels in the source image. |

#### `M_XY_DEAD_PIXELS_ARRAY_SIZE`

Inquires the number of elements in the arrays containing the X- and Y-coordinates of the dead pixels.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the number of elements in the arrays. |

---

### `Deinterlacing image processing context ID`

Specifies a deinterlacing image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_DEINTERLACE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimDeinterlace`](../../Reference/im/MimDeinterlace.md) operations.

#### `M_DEINTERLACE_TYPE`

Inquires the deinterlacing algorithm.

| Value | Description |
| --- | --- |
| `M_ADAPTIVE_AVERAGE` | Specifies that the average algorithm is applied to the pixels that are considered to be part of a moving object and leaves the background pixels unchanged. |
| `M_ADAPTIVE_BOB` | Specifies that the bob algorithm is applied to the pixels that are considered to be part of a moving object and leaves the background pixels unchanged. |
| `M_ADAPTIVE_DISCARD` | Specifies that the discard algorithm is applied to the pixels that are considered to be part of a moving object and leaves the background pixels unchanged. |
| `M_AVERAGE` | Specifies the averaging algorithm. |
| `M_BOB` | Specifies the bob algorithm. |
| `M_DISCARD` *(default)* | Specifies the discard algorithm. |

#### `M_DISCARD_FIELD`

Inquires the field that is discarded when [`M_DEINTERLACE_TYPE`](../../Reference/im/MimControl.md) is set to [`M_DISCARD`](../../Reference/im/MimControl.md) or [`M_ADAPTIVE_DISCARD`](../../Reference/im/MimControl.md).

| Value | Description |
| --- | --- |
| `M_EVEN_FIELD` *(default)* | Specifies that the even field is discarded. |
| `M_ODD_FIELD` | Specifies that the odd field is discarded. |

#### `M_FIRST_FIELD`

Inquires the field that is processed first when [`M_DEINTERLACE_TYPE`](../../Reference/im/MimControl.md) is set to [`M_BOB`](../../Reference/im/MimControl.md) or [`M_ADAPTIVE_BOB`](../../Reference/im/MimControl.md).

| Value | Description |
| --- | --- |
| `M_EVEN_FIELD` *(default)* | Specifies that the even field is processed first. |
| `M_ODD_FIELD` | Specifies that the odd field is processed first. |

#### `M_MOTION_DETECT_NUM_FRAMES`

Inquires the number of frames to use to perform the motion detection.

| Value | Description |
| --- | --- |
| `Value > 1` *(default)* | Specifies the number of frames. |

#### `M_MOTION_DETECT_OUTPUT`

Inquires whether the output images will be the deinterlaced images or images indicating which pixels are considered to be part of an object in motion (the internal motion detection mask).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that the output images are the deinterlaced images. |
| `M_ENABLE` | Specifies that the output images indicate the background pixels and the pixels that are considered to be part of the object in motion. |

#### `M_MOTION_DETECT_REFERENCE_FRAME`

Inquires the index of the frame to use for deinterlacing within the group of frames that are used for motion detection.

| Value | Description |
| --- | --- |
| `M_CENTER_FRAME` *(default)* | Specifies that the center frame in the group is used as the reference frame. |
| `M_FIRST_FRAME` | Specifies that the first frame in the group is used as the reference frame. |
| `M_LAST_FRAME` | Specifies that the last frame in the group is used as the reference frame. |
| `0 <= Value < M_MOTION_DETECT_NUM_FRAMES` | Specifies the index of the frame relative to the first frame of the group. |

#### `M_MOTION_DETECT_THRESHOLD`

Inquires the threshold value used for motion detection.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the threshold. |

#### `M_SOURCE_FIRST_IMAGE`

Inquires the index of the input image used to generate the first deinterlaced image.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the index of the image in the source image array. |

---

### `Deviation filter image processing context ID`

Specifies a deviation filter image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_DEVIATION_FILTER_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimConvolve`](../../Reference/im/MimConvolve.md) operations.

#### `M_CONSTANT`

Inquires the optional output multiplier.

| Value | Description |
| --- | --- |
| `Value > 0.0` *(default)* | Specifies the multiplier value. |

#### `M_OVERSCAN`

Inquires the type of overscan used to handle the border pixels.

| Value | Description |
| --- | --- |
| `M_MIRROR` | Specifies that the overscan pixels will be a mirror copy of the source buffer's border pixels. |
| `M_TRANSPARENT` *(default)* | Specifies to use transparent overscan pixel values. |

#### `M_SIZE_X`

Inquires the width of the neighborhood.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the width, in pixels. |

#### `M_SIZE_Y`

Inquires the height of the neighborhood.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the height, in pixels. |

---

### `Filter majority image processing context ID`

Specifies a filter majority image processing context identifier, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_FILTER_MAJORITY_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimFilterMajority`](../../Reference/im/MimFilterMajority.md)operations.

#### `M_IGNORED_VALUE`

Inquires the pixel value to ignore. If a pixel value in the neighborhood matches the ignored value, it will not be counted; the pixel is essentially excluded from the neighborhood. This value is only ignored if [`M_USE_IGNORED_VALUE`](../../Reference/im/MimInquire.md)is enabled.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the pixel value to ignore. |

#### `M_TIE_BREAKER_MODE`

Inquires the method used to break a tie in the neighborhood.

| Value | Description |
| --- | --- |
| `M_MAX` | Specifies to replace the central pixel value with the greatest value present among the tied values. |
| `M_MEDIAN` | Specifies to replace the central pixel value with the median value present among the tied values. |
| `M_MIN` *(default)* | Specifies to replace the central pixel value with the smallest value present that appears among the tied values. |

#### `M_USE_FREQUENCY_TIE_BREAKER`

Inquires whether the control type [`M_TIE_BREAKER_MODE`](../../Reference/im/MimControl.md) should break a tie in the neighborhood using the values present or, if weights are specified, using the non-weighted frequency at which the tied values appear.

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies to choose the value with which to replace the central pixel by comparing the values present in the neighborhood. |
| `M_ENABLE` | Specifies to choose the value with which to replace the central pixel by comparing the non-weighted frequency at which the values are found in the neighborhood. |

#### `M_USE_IGNORED_VALUE`

Inquires if Aurora Imaging Library should ignore the value in the source image set by [`M_IGNORED_VALUE`](../../Reference/im/MimControl.md) when calling [`MimFilterMajority`](../../Reference/im/MimFilterMajority.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies not to ignore any value when calling [`MimFilterMajority`](../../Reference/im/MimFilterMajority.md). |
| `M_ENABLE` | Specifies to ignore the pixels in the source image whose values match the ignored value when calling [`MimFilterMajority`](../../Reference/im/MimFilterMajority.md). |

#### `M_WEIGHT_IMAGE_ATTRIBUTE`

Inquires the attributes of the weight image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the weight image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WEIGHT_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies a bit-encoded value that indicates the image buffer's attributes, set at allocation. |

#### `M_WEIGHT_IMAGE_HEIGHT`

Inquires the height of the weight image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the weight image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WEIGHT_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the height of the weight image, in pixels. |

#### `M_WEIGHT_IMAGE_NB_BANDS`

Inquires the number of bands of the weight image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the weight image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WEIGHT_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the number of bands. |

#### `M_WEIGHT_IMAGE_TYPE`

Inquires the bit depth and date type of the weight image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the weight image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WEIGHT_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the bit depth and data type. |

#### `M_WEIGHT_IMAGE_WIDTH`

Inquires the width of the weight image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the weight image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_WEIGHT_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the width of the weight image, in pixels. |

---

### `Find orientation image processing context ID`

Specifies a find orientation image processing context identifier, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_FIND_ORIENTATION_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md) operations.

#### `M_BORDER_ATTENUATION`

Inquires whether [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md) must process the image's borders, or if the operation can ignore noise occurring close to the ends of the image buffer.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies that [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md) cannot ignore the image's borders. |
| `M_ENABLE` *(default)* | Specifies that [`MimFindOrientation`](../../Reference/im/MimFindOrientation.md) can ignore the image's borders. |

#### `M_FREQUENCY_CUTOFF_RATIO_HIGH`

Inquires the upper limit of frequencies in which to look for dominant orientations, as a percentage of the maximum frequency. Larger images will have higher maximum frequencies. Frequencies higher than this percentage will be ignored during computation. This can be useful for discarding noise in the image.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the upper limit of frequencies in which to look for dominant orientations, as a percentage of the maximum frequency. |

#### `M_FREQUENCY_CUTOFF_RATIO_LOW`

Inquires the lower limit of frequencies in which to look for dominant orientations, as a percentage of the maximum frequency. Larger images will have higher maximum frequencies. Frequencies lower than this percentage will be ignored during computation. This can be useful for discarding noise in the image.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` *(default)* | Specifies the lower limit of frequencies in which to look for dominant orientations, as a percentage of the maximum frequency. |

#### `M_INTERPOLATION_MODE`

Inquires the interpolation mode for the resizing used if the source image is of an inappropriate size. This will only be used if the source image has dimensions that are not a power of 2 (X-size and Y-size).

| Value | Description |
| --- | --- |
| `M_AVERAGE` *(default)* | Specifies averaging interpolation. |
| `M_BICUBIC` | Specifies bicubic interpolation. |
| `M_BILINEAR` | Specifies bilinear interpolation. |
| `M_INTERPOLATE` | Specifies interpolated resizing. |
| `M_MAX` | Specifies an interpolation based on the maximum pixel value in the source image area. |
| `M_MIN` | Specifies an interpolation based on the minimum pixel value in the source image area. |
| `M_NEAREST_NEIGHBOR` | Specifies nearest neighbor interpolation. |

#### `M_MODE`

Inquires the resizing mode used if the source image is of an inappropriate size. Resizing will only occur if the source image has dimensions that are not a power of 2 (X-size and Y-size). The find orientation operation is then performed on the resized image, which is stored in a temporary image buffer. The original image is not altered.

| Value | Description |
| --- | --- |
| `M_CLIP_CENTER` *(default)* | Specifies to perform the find orientation operation using the largest centered portion of the image with dimensions that are a power of 2 (X-size and Y-size). |
| `M_RESIZE_DOWN` | Specifies to perform the find orientation operation on a subsampled version of the image with the closest possible dimensions that are a power of 2 (X-size and Y-size). |
| `M_RESIZE_UP` | Specifies to perform the find orientation operation on a zoomed version of the image with the closest possible dimensions that are a power of 2 (X-size and Y-size). |

---

### `Flat-field image processing context ID`

Specifies a flat-field image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_FLAT_FIELD_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimFlatField`](../../Reference/im/MimFlatField.md) operations.

#### `M_DARK_CONST`

Inquires the dark constant value. This is used to remove thermal agitation recorded in the grabbed image (from the CCD) and to remove the darkest possible shade of black when removing uneven lighting from grabbed images.

| Value | Description |
| --- | --- |
| `0 <= Value <= 65535` | Specifies the constant. |
| `M_INVALID_CONST` | Specifies that the constant has not been set. |

#### `M_DARK_IMAGE_HEIGHT`

Inquires the height of the dark image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the dark image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DARK_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_DARK_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the height, in pixels. |

#### `M_DARK_IMAGE_NB_BANDS`

Inquires the number of bands of the dark image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DARK_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_DARK_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the number of bands. |

#### `M_DARK_IMAGE_TYPE`

Inquires a combination of two values: data type and data depth of the dark image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DARK_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_DARK_CONST`](../../Reference/im/MimControl.md) is set. |
| `M_UNSIGNED + 8` | Specifies 8-bit unsigned data. |
| `M_UNSIGNED + 16` | Specifies 16-bit unsigned data. |

#### `M_DARK_IMAGE_WIDTH`

Inquires the width of the dark image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_DARK_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_DARK_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the width, in pixels. |

#### `M_EFFECTIVE_GAIN_CONST`

Inquires the gain factor used during the last call to [`MimFlatField`](../../Reference/im/MimFlatField.md) (when [`M_GAIN_CONST`](../../Reference/im/MimControl.md) set to [`M_AUTOMATIC`](../../Reference/im/MimControl.md)). If the gain factor was set manually, inquire the value using [`M_GAIN_CONST`](../../Reference/im/MimInquire.md).

| Value | Description |
| --- | --- |
| `M_INVALID_CONST` | Specifies that the gain factor has not been set. |
| `Value > 0` | Specifies the automatically calculated gain factor. |

#### `M_FLAT_CONST`

Inquires the flat constant value. This is used to remove the variations of CCD sensitivity recorded in the grabbed image (from the CCD) and to reduce the gray in the grabbed image when removing uneven lighting.

| Value | Description |
| --- | --- |
| `0 <= Value <= 65535` | Specifies the constant. |
| `M_INVALID_CONST` | Specifies that the constant has not been set. |

#### `M_FLAT_IMAGE_HEIGHT`

Inquires the height of the flat image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_FLAT_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_FLAT_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the height, in pixels. |

#### `M_FLAT_IMAGE_NB_BANDS`

Inquires the number of bands in the flat image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_FLAT_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_FLAT_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the number of bands. |

#### `M_FLAT_IMAGE_TYPE`

Inquires the identifier of the flat image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_FLAT_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_FLAT_CONST`](../../Reference/im/MimControl.md) is set. |
| `M_UNSIGNED + 8` | Specifies 8-bit unsigned data. |
| `M_UNSIGNED + 16` | Specifies 16-bit unsigned data. |

#### `M_FLAT_IMAGE_WIDTH`

Inquires the width of the flat image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_FLAT_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_FLAT_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the width, in pixels. |

#### `M_GAIN_CONST`

Inquires the gain factor used to normalize (or scale) the result of the flat field calculation back to the full dynamic range of the destination image.

| Value | Description |
| --- | --- |
| `Value > 0.0` | Specifies the gain factor. |
| `M_AUTOMATIC` | Specifies that the gain factor has been set to be automatically calculated. To inquire the automatically calculated value, use [`M_EFFECTIVE_GAIN_CONST`](../../Reference/im/MimInquire.md). |
| `M_INVALID_CONST` | Specifies that the gain factor has not been set. |

#### `M_OFFSET_CONST`

Inquires the offset constant value. This is used to remove the electrical bias recorded in the grabbed image (from the CCD) and to reduce the black in the flat image when removing uneven lighting.

| Value | Description |
| --- | --- |
| `0 <= Value <= 65535` | Specifies the constant. |
| `M_INVALID_CONST` | Specifies that the constant has not been set. |

#### `M_OFFSET_IMAGE_HEIGHT`

Inquires the height of the offset image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_OFFSET_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_OFFSET_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the height, in pixels. |

#### `M_OFFSET_IMAGE_NB_BANDS`

Inquires the number of bands in the offset image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_OFFSET_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_OFFSET_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the number of bands. |

#### `M_OFFSET_IMAGE_TYPE`

Inquires a combination of two values: data type and data depth of the offset image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_OFFSET_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_OFFSET_CONST`](../../Reference/im/MimControl.md) is set. |
| `M_UNSIGNED + 8` | Specifies 8-bit unsigned data. |
| `M_UNSIGNED + 16` | Specifies 16-bit unsigned data. |

#### `M_OFFSET_IMAGE_WIDTH`

Inquires the width of the offset image buffer.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_OFFSET_IMAGE`](../../Reference/im/MimControl.md). This value is also returned when [`M_OFFSET_CONST`](../../Reference/im/MimControl.md) is set. |
| `Value` | Specifies the width, in pixels. |

---

### `Histogram equalization adaptive context ID`

Specifies a histogram equalization adaptive context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_HISTOGRAM_EQUALIZE_ADAPTIVE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md) operations.

#### `M_ALPHA_VALUE`

Inquires the adjustment factor for [`M_EXPONENTIAL`](../../Reference/im/MimInquire.md) and [`M_RAYLEIGH`](../../Reference/im/MimInquire.md) operations.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the adjustment factor. |

#### `M_CLIP_LIMIT`

Inquires the maximum percentage of values that a tile's histogram bin can represent.

| Value | Description |
| --- | --- |
| `0.0 < Value <= 100.0` *(default)* | Specifies the maximum percentage. |

#### `M_HIST_SIZE`

Inquires the number of bins for each tile's histogram.

| Value | Description |
| --- | --- |
| `M_ACCORDING_TO_SOURCE` *(default)* | Specifies that [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md) automatically determines the number of bins for each tile's histogram, according to the number of intensities that are possible in the specified image buffer. |
| `Value >= 2` | Specifies the number of bins for each tile's histogram. |

#### `M_NUMBER_OF_TILES_X`

Inquires the number of tiles along the X-direction of the source image specified with [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md).

| Value | Description |
| --- | --- |
| `Value >= 2` *(default)* | Specifies the number of tiles. |

#### `M_NUMBER_OF_TILES_Y`

Inquires the number of tiles along the Y-direction of the source image specified with [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md).

| Value | Description |
| --- | --- |
| `Value >= 2` *(default)* | Specifies the number of tiles. |

#### `M_OPERATION`

Inquires the equalization operation that [`MimHistogramEqualizeAdaptive`](../../Reference/im/MimHistogramEqualizeAdaptive.md) uses.

| Value | Description |
| --- | --- |
| `M_EXPONENTIAL` | Specifies an equalization density function which generates an Exponential distribution. |
| `M_HYPER_CUBE_ROOT` | Specifies an equalization density function which generates a Hyperbolic Cube Root distribution. |
| `M_HYPER_LOG` | Specifies an equalization density function which generates a Hyperbolic Logarithmic distribution. |
| `M_RAYLEIGH` | Specifies an equalization density function which generates a Rayleigh distribution. |
| `M_UNIFORM` *(default)* | Specifies an equalization density function which generates a Uniform distribution. |

---

### `Linear IIR filter image processing context ID`

Specifies a linear IIR filter image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_LINEAR_FILTER_IIR_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimConvolve`](../../Reference/im/MimConvolve.md) and [`MimDifferential`](../../Reference/im/MimDifferential.md) operations.

#### `M_FILTER_DEFAULT_SHARPEN_PARAM`

Inquires the default sharpening operation value established by Aurora Imaging Library ([`MimDifferential`](../../Reference/im/MimDifferential.md)).

| Value | Description |
| --- | --- |
| `Value > 0.0` | Specifies the sharpening value. |

#### `M_FILTER_OPERATION`

Inquires the linear filter operation to perform ([`MimConvolve`](../../Reference/im/MimConvolve.md)).

| Value | Description |
| --- | --- |
| `M_FIRST_DERIVATIVE_X` | Specifies to compute the first derivative of the image, with respect to X, using the specified filter type. |
| `M_FIRST_DERIVATIVE_Y` | Specifies to compute the first derivative of the image, with respect to Y, using the specified filter type. |
| `M_SECOND_DERIVATIVE_X` | Specifies to compute the second derivative of the image, with respect to X, using the specified filter type. |
| `M_SECOND_DERIVATIVE_XY` | Specifies to compute the second derivative of the image, with respect to X and Y, using the specified filter type. |
| `M_SECOND_DERIVATIVE_Y` | Specifies to compute the second derivative of the image, with respect to Y, using the specified filter type. |
| `M_SMOOTH` *(default)* | Performs a smoothing operation on the image using the specified filter type. |

#### `M_FILTER_RESPONSE_TYPE`

Inquires the filter response type ([`MimConvolve`](../../Reference/im/MimConvolve.md)).

| Value | Description |
| --- | --- |
| `M_SLOPE` *(default)* | Specifies a response that is normalized according to the input slope. |
| `M_STEP` | Specifies a response that is normalized according to a step input. |

#### `M_FILTER_SMOOTHNESS`

Inquires the degree of smoothness (strength of the denoising) to apply, according to the filter smoothness type ([`MimConvolve`](../../Reference/im/MimConvolve.md)).

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies a default smoothness value that is mid-range. |
| `Value >= 0.0` | Specifies the smoothness value. |

#### `M_FILTER_SMOOTHNESS_TYPE`

Inquires the filter smoothness type ([`MimConvolve`](../../Reference/im/MimConvolve.md)).

| Value | Description |
| --- | --- |
| `M_NATIVE` | Specifies to control the alpha (*[Image: Deriche_Alpha.png]* ), beta (*[Image: Shen_Beta.png]* ), or sigma (*[Image: Vliet_Sigma.png]* ) value in the Deriche, Shen-Castan, or Vliet weighting function, depending on the filter type specified with [`M_FILTER_TYPE`](../../Reference/im/MimInquire.md). |
| `M_NORMALIZED` *(default)* | Specifies to use a normalized smoothness value that is between 0 and 100. |
| `M_SIZE` | Specifies to use a smoothness value driven by a spatial size. |

#### `M_FILTER_STEP_RESPONSE_MAPPING`

Inquires how to remap a derivative result.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Same as `M_ACCORDING_TO_SOURCE` |
| `M_ACCORDING_TO_DEST` | Specifies to remap to the range of the destination buffer. |
| `M_ACCORDING_TO_SOURCE` *(default)* | Specifies to remap to a signed (floating-point) result that has the same bit-depth as the source buffer. |

#### `M_FILTER_TYPE`

Inquires the type of predefined IIR filter to use for the convolution operation ([`MimConvolve`](../../Reference/im/MimConvolve.md)).

| Value | Description |
| --- | --- |
| `M_DERICHE` *(default)* | Specifies a Deriche infinite support filter. |
| `M_SHEN` | Specifies a Shen-Castan infinite support exponential filter. |
| `M_VLIET` | Specifies a Vliet infinite support filter. |

---

### `Locate difference image processing result ID`

Specifies a locate difference image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_LOCATE_DIFFERENCE_RESULT`](../../Reference/im/MimAllocResult.md), and used in [`MimLocateDifference`](../../Reference/im/MimLocateDifference.md) operations.

#### `M_RESULT_OUTPUT_UNITS`

Inquires whether results are returned in pixel or world units.

| Value | Description |
| --- | --- |
| `M_ACCORDING_TO_CALIBRATION` *(default)* | Specifies that results are returned in world units if the result was calculated on an image associated with a camera calibration context; otherwise, specifies that results are returned in pixel units. |
| `M_PIXEL` | Specifies that results are returned in pixel units, with respect to the pixel coordinate system. |
| `M_WORLD` | Specifies that results are returned in world units, with respect to the relative coordinate system. |

---

### `Locate event image processing result ID`

Specifies a locate event image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_LOCATE_EVENT_RESULT`](../../Reference/im/MimAllocResult.md), and used in [`MimLocateEvent`](../../Reference/im/MimLocateEvent.md) operations.

#### `M_RESULT_OUTPUT_UNITS`

Inquires whether results are returned in pixel or world units.

| Value | Description |
| --- | --- |
| `M_ACCORDING_TO_CALIBRATION` *(default)* | Specifies that results are returned in world units if the result was calculated on an image associated with a camera calibration context; otherwise, specifies that results are returned in pixel units. |
| `M_PIXEL` | Specifies that results are returned in pixel units, with respect to the pixel coordinate system. |
| `M_WORLD` | Specifies that results are returned in world units, with respect to the relative coordinate system. |

---

### `Locate peak 1D image processing context ID`

Specifies a 1D locate peak image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_LOCATE_PEAK_1D_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimLocatePeak1d`](../../Reference/im/MimLocatePeak1d.md) operations.

#### `M_FRAME_SIZE`

Inquires the Y-size of the frames.

| Value | Description |
| --- | --- |
| `M_FULL_SIZE` *(default)* | Specifies to use the buffer as a single frame. |
| `Value >= 1` | Specifies the Y-size of the frames. |

#### `M_MINIMUM_CONTRAST`

Inquires the minimum contrast.

| Value | Description |
| --- | --- |
| `0 <= Value <= 255` *(default)* | Specifies the minimum contrast. |

#### `M_NUMBER_OF_FRAMES`

Inquires the total number of frames for which peaks can be extracted.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the number of frames. |

#### `M_NUMBER_OF_PEAKS`

Inquires the maximum number of peaks to find along a given lane. If more than the specified number of peaks are found, the highest peaks are kept.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the number of peaks. |

#### `M_PEAK_INTENSITY_RANGE`

Inquires the number of pixels used to calculate the average peak intensity.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the number of pixels. |

#### `M_PEAK_WIDTH_DELTA`

Inquires the peak width delta.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the number of pixels. |

#### `M_PEAK_WIDTH_NOMINAL`

Inquires the peak width nominal.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the number of pixels. |

#### `M_SCAN_LANE_DIRECTION`

Inquires the direction in which to detect peaks.

| Value | Description |
| --- | --- |
| `M_HORIZONTAL` | Detects peaks along the image's X-axis. |
| `M_VERTICAL` *(default)* | Detects peaks along the image's Y-axis. |

---

### `Match image processing context ID`

Specifies a match image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_MATCH_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimMatch`](../../Reference/im/MimMatch.md) operations.

#### `M_MASK_IMAGE_ATTRIBUTE`

Inquires the attribute of the mask image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the mask image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MASK_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies a bit-encoded value that indicates the image buffer's attributes, set at allocation. |

#### `M_MASK_IMAGE_HEIGHT`

Inquires the height of the mask image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the mask image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MASK_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the height, in pixels. |

#### `M_MASK_IMAGE_NB_BANDS`

Inquires the number of bands of the mask image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the mask image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MASK_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the number of bands. |

#### `M_MASK_IMAGE_TYPE`

Inquires the bit depth and data type of the mask image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the mask image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MASK_IMAGE`](../../Reference/im/MimControl.md). |
| `depth value + M_FLOAT` | Specifies the data depth and that the data type is floating-point. |
| `depth value + M_SIGNED` | Specifies the data depth and that the data type is signed. |
| `depth value + M_UNSIGNED` | Specifies the data depth and that the data type is unsigned. |

#### `M_MASK_IMAGE_WIDTH`

Inquires the width of the mask image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the mask image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MASK_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the width, in pixels. |

#### `M_MAX_SCORE`

Inquires the specified maximum score used to remap normalized correlation.

| Value | Description |
| --- | --- |
| `M_MAX_DEPTH` *(default)* | Specifies to establish the maximum score based on the pixel depth of the destination buffer (for example, when dealing with a 16-bit signed buffer, the maximum value would be 32, 767). |
| `Value` | Specifies the maximum score. |

#### `M_MODE`

Inquires the type of algorithm used when performing the match.

| Value | Description |
| --- | --- |
| `M_CORRELATE` | Specifies a grayscale correlation. |
| `M_CORRELATE_NORMALIZED` *(default)* | Specifies a normalized grayscale correlation. |
| `M_MEAN_OF_ABS_DIFFERENCES` | Specifies the sum of absolute differences divided by the number of pixels used to compute it, resulting in a 8-bit range result. |
| `M_SUM_OF_ABS_DIFFERENCES` | Specifies sum of the absolute differences. |

#### `M_MODEL_IMAGE_ATTRIBUTE`

Inquires the attributes of the internal buffer of the model image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the model image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MODEL_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies a bit-encoded value that indicates the image buffer's attributes, set at allocation. |

#### `M_MODEL_IMAGE_HEIGHT`

Inquires the height of the model image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the model image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MODEL_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the height, in pixels. |

#### `M_MODEL_IMAGE_NB_BANDS`

Inquires the number of bands of the model image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the model image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MODEL_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the number of bands. |

#### `M_MODEL_IMAGE_TYPE`

Inquires the bit depth and data type of the model image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the model image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MODEL_IMAGE`](../../Reference/im/MimControl.md). |
| `M_UNSIGNED + 8` | Specifies 8-bit unsigned data. |
| `M_UNSIGNED + 16` | Specifies 16-bit unsigned data. |

#### `M_MODEL_IMAGE_WIDTH`

Inquires the width of the model image.

| Value | Description |
| --- | --- |
| `M_INVALID` | Specifies that the model image buffer has not been set, using [`MimControl`](../../Reference/im/MimControl.md) with [`M_MODEL_IMAGE`](../../Reference/im/MimControl.md). |
| `Value` | Specifies the width, in pixels. |

#### `M_MODEL_STEP`

Inquires whether every pixel or every other pixel in the model image is used when matching the source image to the model image.

| Value | Description |
| --- | --- |
| `1` *(default)* | Specifies to take every pixel (on both axes) to compute the match. |
| `2` | Specifies to take every other pixel (on both axes) to compute the match. |

#### `M_SCORE_TYPE`

Inquires how the final correlation score is computed.

| Value | Description |
| --- | --- |
| `M_NORM` | Specifies to use normalized grayscale correlation to compute the final match score. |
| `M_NORM_CLIP` | Specifies to clip the results from a normalized grayscale correlation when computing the final correlation score. |
| `M_NORM_CLIP_SQR` *(default)* | Specifies to clip the results from the square of the normalized grayscale correlation when computing the final correlation score. |
| `M_SQR_NORM` | Specifies to use the square of the normalized grayscale correlation to compute the final correlation score. |

---

### `Mean filter image processing context ID`

Specifies a mean filter image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_MEAN_FILTER_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimConvolve`](../../Reference/im/MimConvolve.md) operations.

#### `M_OVERSCAN`

Inquires the type of overscan used to handle the border pixels.

| Value | Description |
| --- | --- |
| `M_MIRROR` | Specifies that the overscan pixels will be a mirror copy of the source buffer's border pixels. |
| `M_TRANSPARENT` *(default)* | Specifies to use transparent overscan pixel values. |

#### `M_SIZE_X`

Inquires the width of the neighborhood.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the width, in pixels. |

#### `M_SIZE_Y`

Inquires the height of the neighborhood.

| Value | Description |
| --- | --- |
| `Value >= 1` *(default)* | Specifies the height, in pixels. |

---

### `Rearrangement image processing context ID`

Specifies a rearrangement image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with[`M_REARRANGE_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimRearrange`](../../Reference/im/MimRearrange.md) operations.

#### `M_MODE`

Inquires the processing mode.

| Value | Description |
| --- | --- |
| `M_LINES` | Specifies that each area to be rearranged is a single horizontal line. |
| `M_RECTS` | Specifies that each area to be rearranged is a single rectangle. |
| `M_INVALID` | Specifies that the processing mode has not been set. |

#### `M_XY_DESTINATION_ARRAY_SIZE`

Inquires the size of the arrays containing the X- and Y-offsets of the areas in the destination image buffer in which to copy the source areas.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the arrays. |

#### `M_XY_SIZE_ARRAY_SIZE`

Inquires the size of the arrays containing the width and height of the areas to copy.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the arrays. |

#### `M_XY_SOURCE_ARRAY_SIZE`

Inquires the size of the arrays containing the X- and Y-offsets of the areas to copy from the source image buffer into the destination image buffer.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the arrays. |

---

### `Remap image processing context ID`

Specifies a remap image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_IM_REMAP_CONTEXT`](../../Reference/im/MimAlloc.md), and used in[`MimRemap`](../../Reference/im/MimRemap.md) operations.

#### `M_DST_END_VALUE`

Inquires the end pixel value used to compute the destination range.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the end pixel value. |

#### `M_DST_RANGE`

Inquires whether to use the destination image buffer or the remap image processing context to determine the destination range.

| Value | Description |
| --- | --- |
| `M_USE_BUFFER` | Specifies to use the minimum and maximum pixel values of the destination image buffer. |
| `M_USE_CONTEXT` *(default)* | Specifies to use the context's destination start and end values specified with [`M_DST_START_VALUE`](../../Reference/im/MimInquire.md) and [`M_DST_END_VALUE`](../../Reference/im/MimInquire.md). |

#### `M_DST_START_VALUE`

Inquires the start pixel value used to compute the destination range.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the start pixel value. |

#### `M_REMAP_FUNCTION`

Inquires the function used to map the source image buffer to the destination image buffer.

| Value | Description |
| --- | --- |
| `M_UNIFORM` *(default)* | Specifies to perform a uniform linear mapping. |

#### `M_SRC_END_VALUE`

Inquires the end pixel value used to compute the source range.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the end pixel value. |

#### `M_SRC_RANGE`

Inquires whether to use the source image buffer or the remap image processing context to determine the source range.

| Value | Description |
| --- | --- |
| `M_USE_BUFFER` | Specifies to use the minimum and maximum pixel values of the source image buffer. |
| `M_USE_CONTEXT` *(default)* | Specifies to use the context's source start and end values specified with [`M_SRC_START_VALUE`](../../Reference/im/MimInquire.md) and [`M_SRC_END_VALUE`](../../Reference/im/MimInquire.md). |

#### `M_SRC_START_VALUE`

Inquires the start pixel value used to compute the source range.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the start pixel value. |

---

### `Statistics image processing context ID`

Specifies a statistics image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_STATISTICS_CONTEXT`](../../Reference/im/MimAlloc.md), and used by[`MimStatCalculate`](../../Reference/im/MimStatCalculate.md) as the operation to perform.

#### `M_COND_HIGH`

Inquires the upper limit of the selected condition (inquired using [`M_CONDITION`](../../Reference/im/MimInquire.md)) that establishes which pixels to include in the statistical operation(s).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no upper limit. |
| `Value` | Specifies the upper limit. |

#### `M_COND_LOW`

Inquires the lower limit of the selected condition (inquired using [`M_CONDITION`](../../Reference/im/MimInquire.md)) that establishes which pixels to include in the statistical operation(s).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that there is no lower limit. |
| `Value` | Specifies the lower limit. |

#### `M_CONDITION`

Inquires the condition for the statistical computation that establishes which pixels to include in the statistical operation(s).

| Value | Description |
| --- | --- |
| `M_DISABLE` *(default)* | Specifies that no condition is set. |
| `M_EQUAL` | Specifies that only pixels with values equal to [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be used for statistical calculations. |
| `M_GREATER` | Specifies that only pixels with values greater than [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be used for statistical calculations. |
| `M_GREATER_OR_EQUAL` | Specifies that only pixels with values greater than or equal to [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be used for statistical calculations. |
| `M_IN_RANGE` | Specifies that pixels with values between [`M_COND_LOW`](../../Reference/im/MimInquire.md) and [`M_COND_HIGH`](../../Reference/im/MimInquire.md), inclusive, will be used for statistical calculations. |
| `M_LESS` | Specifies that only pixels with values less than [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be used for statistical calculations. |
| `M_LESS_OR_EQUAL` | Specifies that only pixels with values less than or equal to [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be used for statistical calculations. |
| `M_NOT_EQUAL` | Specifies that pixels with values equal to [`M_COND_LOW`](../../Reference/im/MimInquire.md) will be not used for statistical calculations. |
| `M_OUT_RANGE` | Specifies that pixels with values less than [`M_COND_LOW`](../../Reference/im/MimInquire.md), or greater than [`M_COND_HIGH`](../../Reference/im/MimInquire.md), will be used for statistical calculations. |

#### `M_GLCM_PAIR_OFFSET_X`

Inquires the displacement in X between pixel pairs used to generate the co-occurrence matrix.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the displacement in X. |

#### `M_GLCM_PAIR_OFFSET_Y`

Inquires the displacement in Y between pixel pairs used to generate the co-occurrence matrix.

| Value | Description |
| --- | --- |
| `Value` *(default)* | Specifies the displacement in Y. |

#### `M_GLCM_QUANTIFICATION`

Inquires the depth of the gray level of the co-occurrence matrix.

| Value | Description |
| --- | --- |
| `1 <= Value <= 10` *(default)* | Specifies the depth. |

#### `M_PREPROCESSED`

Inquires whether the statistics image processing context was preprocessed (that is, whether [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md)was called).

| Value | Description |
| --- | --- |
| `M_FALSE` | Specifies that the statistics image processing context was not preprocessed. |
| `M_TRUE` | Specifies that the statistics image processing context was preprocessed. |

#### `M_SOURCE_SIZE_X`

Inquires the width of a typical source image.

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the width of a typical source image, in pixels. |
| `M_INVALID` | Specifies that the width has not been set. |

#### `M_SOURCE_SIZE_Y`

Inquires the height of a typical source image.

| Value | Description |
| --- | --- |
| `Value > 0` | Specifies the height of a typical source image, in pixels. |
| `M_INVALID` | Specifies that the height has not been set. |

#### `M_STAT_ANGULAR_DATA_COHERENCE`

Inquires whether to calculate the coherence of the angular data.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_ANGULAR_DATA_MEAN`

Inquires whether to calculate the dominant direction of the unit vectors.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_CONTRAST`

Inquires whether to calculate the contrast of all the grayscale pixel values within a specified neighborhood in relation to the normalized co-occurrence probability of each pixel.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_CORRELATION`

Inquires whether to calculate the correlation within the normalized co-occurrence probability in a specified neighborhood.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_DISSIMILARITY`

Inquires whether to calculate the dissimilarity between the normalized co-occurrence probability and the gray level co-occurrence matrix of a specified neighborhood.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_ENERGY`

Inquires whether to calculate the energy between two points in the gray level co-occurrence matrix of a given neighborhood.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_ENTROPY`

Inquires whether to calculate the inverse of the energy between two points in the normalized co-occurrence probability of a specified neighborhood.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_GLCM_HOMOGENEITY`

Inquires whether to calculate the similarity between the normalized co-occurrence probability and the gray level co-occurrence matrix of a given neighborhood.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MAX`

Inquires whether to calculate the maximum pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MAX_ABS`

Inquires whether to calculate the maximum absolute pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MEAN`

Inquires whether to calculate the mean value of the pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MIN`

Inquires whether to calculate the minimum pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_MIN_ABS`

Inquires whether to calculate the minimum absolute pixel value from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_NUMBER`

Inquires whether to keep track of the number of pixels, from the source image, that satisfied the condition specified when calling [`MimStatCalculate`](../../Reference/im/MimStatCalculate.md).

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to keep track. |
| `M_ENABLE` | Specifies to keep track. |

#### `M_STAT_ORIENTATION_DATA_COHERENCE`

Inquires whether to calculate the coherence of the orientation data.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_ORIENTATION_DATA_MEAN`

Inquires whether to calculate the dominant orientation of the unit vectors.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_STANDARD_DEVIATION`

Inquires whether to calculate the standard deviation from the value of each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM`

Inquires whether to calculate the sum of the pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM_ABS`

Inquires whether to calculate the sum of the absolute pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STAT_SUM_OF_SQUARES`

Inquires whether to calculate the sum of the squared pixel values from each pixel location across the source image.

| Value | Description |
| --- | --- |
| `M_DISABLE` | Specifies not to perform this statistical operation. |
| `M_ENABLE` | Specifies to perform this statistical operation. |

#### `M_STEP_SIZE_X`

Inquires the distance between the neighborhood along the X-axis in which to evaluate the specified statistic.

| Value | Description |
| --- | --- |
| `Width` *(default)* | Specifies the width of the neighborhood, in pixels. |

#### `M_STEP_SIZE_Y`

Inquires the distance between the neighborhood along the Y-axis in which to evaluate the specified statistic.

| Value | Description |
| --- | --- |
| `Height` *(default)* | Specifies the height of the neighborhood, in pixels. |

#### `M_TILE_SIZE_X`

Inquires the X-size (width) of the neighborhood in which to evaluate the specified statistic.

| Value | Description |
| --- | --- |
| `Width` | Specifies the width of the neighborhood. |
| `M_INVALID_CONST` | Specifies that the constant ([`M_TILE_SIZE_X`](../../Reference/im/MimControl.md)) has not been set. |

#### `M_TILE_SIZE_Y`

Inquires the Y-size (height) of the neighborhood in which to evaluate the specified statistic.

| Value | Description |
| --- | --- |
| `Height` | Specifies the height of the neighborhood. |
| `M_INVALID_CONST` | Specifies that the constant ([`M_TILE_SIZE_Y`](../../Reference/im/MimControl.md)) has not been set. |

---

### `Unwarp along path image processing context ID`

Specifies an unwarp along image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_UNWARP_ALONG_PATH_CONTEXT`](../../Reference/im/MimAlloc.md), and used by[`MimUnwarpAlongPath`](../../Reference/im/MimUnwarpAlongPath.md) as the operation to perform.

#### `M_DESTINATION_SIZE_X`

Inquires the width of the destination buffer if one was specified when calling [`MimUnwarpAlongPath`](../../Reference/im/MimUnwarpAlongPath.md) with [`M_PREPROCESS`](../../Reference/im/MimUnwarpAlongPath.md). If a destination buffer was not specified, this is the length (X-size) of the path, rounded up to the nearest integer.

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the width of the destination buffer. |

#### `M_DESTINATION_SIZE_Y`

Inquires the height of the destination buffer if one was specified when calling [`MimUnwarpAlongPath`](../../Reference/im/MimUnwarpAlongPath.md) with [`M_PREPROCESS`](../../Reference/im/MimUnwarpAlongPath.md). If a destination buffer was not specified, this is the width (Y-size) of the path, rounded up to the nearest integer, set using [`MimControl`](../../Reference/im/MimControl.md) with [`M_SINGLE_WIDTH`](../../Reference/im/MimControl.md).

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the height of the destination buffer. |

#### `M_INTERPOLATION_MODE`

Inquires the interpolation mode used when unwarping along the path.

| Value | Description |
| --- | --- |
| `M_BICUBIC` | Specifies bicubic interpolation. |
| `M_BILINEAR` | Specifies bilinear interpolation. |
| `M_NEAREST_NEIGHBOR` *(default)* | Specifies nearest neighbor interpolation. |

#### `M_MODE`

Inquires the type of path. This path must be set using [`MimPut`](../../Reference/im/MimPut.md).

| Value | Description |
| --- | --- |
| `M_POLYLINE` *(default)* | Specifies that the path is defined by a polyline. |

#### `M_OVERSCAN`

Inquires how to handle pixels that map outside of the source image buffer.

| Value | Description |
| --- | --- |
| `M_OVERSCAN_CLEAR` | Specifies to set the destination pixel to 0 if the corresponding point falls outside of the source buffer. |
| `M_OVERSCAN_DISABLE` | Specifies to leave the destination pixels as is. |
| `M_OVERSCAN_ENABLE` *(default)* | Specifies to use pixels from the source buffer's ancestor buffer. |

#### `M_PATH_ARRAY_SIZE`

Inquires the required array size to store the values retrieved using [`MimGet`](../../Reference/im/MimGet.md) with [`M_XY_PATH`](../../Reference/im/MimGet.md).

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the array. |

#### `M_SINGLE_WIDTH`

Inquires the single width for all points along the path.

| Value | Description |
| --- | --- |
| `Value >= 0.0` *(default)* | Specifies the width of the path, in pixels. |

#### `M_UNWARP_SAMPLING_MODE`

Inquires which algorithm to use for the unwarp along path operation.

| Value | Description |
| --- | --- |
| `M_ADAPTIVE_ALONG_PATH` | Specifies to spread the deformation over the entire path. |
| `M_ADAPTIVE_AT_JUNCTION` *(default)* | Specifies to deform only at the junction of each path segment. |

#### `M_WORK_PATH_ARRAY_SIZE`

Inquires the required array size to store the values retrieved using [`MimGet`](../../Reference/im/MimGet.md) with [`M_XY_WORK_PATH`](../../Reference/im/MimGet.md), [`M_XY_WORK_TOP_PATH`](../../Reference/im/MimGet.md), and [`M_XY_WORK_BOTTOM_PATH`](../../Reference/im/MimGet.md).

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the array. |

---

### `Wavelet image processing context ID`

Specifies a wavelet image processing context, allocated using [`MimAlloc`](../../Reference/im/MimAlloc.md) with [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md) or [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimWaveletTransform`](../../Reference/im/MimWaveletTransform.md) and [`MimWaveletDenoise`](../../Reference/im/MimWaveletDenoise.md) operations. Unless otherwise specified, inquire types apply to both [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md) and [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md) context types.

#### `M_FILTER_FORWARD_HIGH_PASS_ID`

Inquires the identifier of the internal buffer containing the values used for the high-pass filter of a forward transformation.

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that there is no information to inquire about. |
| `Kernel Buffer ID` | Specifies the identifier of the kernel buffer containing the filter values. |

#### `M_FILTER_FORWARD_LOW_PASS_ID`

Inquires the identifier of the internal buffer containing the values used for the low-pass filter of a forward transformation.

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that there is no information to inquire about. |
| `Kernel Buffer ID` | Specifies the identifier of the kernel buffer containing the filter values. |

#### `M_FILTER_REVERSE_HIGH_PASS_ID`

Inquires the identifier of the internal buffer containing the values used for the high-pass filter of a reverse transformation.

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that there is no information to inquire about. |
| `Kernel Buffer ID` | Specifies the identifier of the kernel buffer containing the filter values. |

#### `M_FILTER_REVERSE_LOW_PASS_ID`

Inquires the identifier of the internal buffer containing the values used for the low-pass filter of a reverse transformation.

| Value | Description |
| --- | --- |
| `M_NULL` | Specifies that there is no information to inquire about. |
| `Kernel Buffer ID` | Specifies the identifier of the kernel buffer containing the filter values. |

#### `M_TRANSFORMATION_DOMAIN`

Inquires whether the mathematical domain of the filter specified to perform the wavelet transformation consists of complex numbers or only real numbers. Complex numbers have an imaginary part (imaginary numbers), in addition to a real part (real numbers).

| Value | Description |
| --- | --- |
| `M_COMPLEX` | Specifies that the mathematical domain of the filter consists of real and imaginary numbers. Such transformations use a complex type of wavelet filter ([`MimControl`](../../Reference/im/MimControl.md) with [`M_WAVELET_TYPE`](../../Reference/im/MimControl.md)), or a custom wavelet filter containing real and imaginary numbers ([`MimWaveletSetFilter`](../../Reference/im/MimWaveletSetFilter.md)). |
| `M_REAL` | Specifies that the mathematical domain of the filter consists of only real numbers. Such transformations use a non-complex type of wavelet filter ([`MimControl`](../../Reference/im/MimControl.md) with [`M_WAVELET_TYPE`](../../Reference/im/MimControl.md)), or a custom wavelet filter containing real numbers only ([`MimWaveletSetFilter`](../../Reference/im/MimWaveletSetFilter.md)). |

#### `M_TRANSFORMATION_MODE`

Inquires the wavelet transformation mode.

| Value | Description |
| --- | --- |
| `M_DYADIC` *(default)* | Specifies a dyadic wavelet transformation. |
| `M_UNDECIMATED` | Specifies an undecimated wavelet transformation. |

#### `M_WAVELET_CONTEXT_TYPE`

Inquires the type of wavelet transformation context allocated.

| Value | Description |
| --- | --- |
| `M_CUSTOM` | Specifies that the wavelet context was allocated using[`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md). |
| `M_PREDEFINED` | Specifies that the wavelet context was allocated using [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md). |

#### `M_WAVELET_SIZE`

Inquires the size of the wavelet defined in the context. If the context type is [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md), the size depends on the specified [`M_WAVELET_TYPE`](../../Reference/im/MimControl.md) control. If the context type is [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md), the size depends on the filters specified with [`MimWaveletSetFilter`](../../Reference/im/MimWaveletSetFilter.md).

| Value | Description |
| --- | --- |
| `Value >= 0` | Specifies the size of the wavelet. |

#### `M_WAVELET_TYPE`

Inquires the type of wavelet filter used by the wavelet transformation context. This setting is only available for an [`M_WAVELET_TRANSFORM_CONTEXT`](../../Reference/im/MimAlloc.md) context type.

| Value | Description |
| --- | --- |
| `M_DAUBECHIES_1` | Specifies a Daubechies wavelet filter that uses 1 vanishing moment and real coefficients. |
| `M_DAUBECHIES_2` | Specifies a Daubechies wavelet filter that uses 2 vanishing moments and real coefficients. |
| `M_DAUBECHIES_3` | Specifies a Daubechies wavelet filter that uses 3 vanishing moments and real coefficients. |
| `M_DAUBECHIES_3_COMPLEX` | Specifies a Daubechies wavelet filter that uses 3 vanishing moments and complex coefficients. |
| `M_DAUBECHIES_4` | Specifies a Daubechies wavelet filter that uses 4 vanishing moments and real coefficients. |
| `M_DAUBECHIES_5` | Specifies a Daubechies wavelet filter that uses 5 vanishing moments and real coefficients. |
| `M_DAUBECHIES_5_COMPLEX` | Specifies a Daubechies wavelet filter that uses 5 vanishing moments and complex coefficients. |
| `M_DAUBECHIES_6` | Specifies a Daubechies wavelet filter that uses 6 vanishing moments and real coefficients. |
| `M_DAUBECHIES_7` | Specifies a Daubechies wavelet filter that uses 7 vanishing moments and real coefficients. |
| `M_DAUBECHIES_7_COMPLEX` | Specifies a Daubechies wavelet filter that uses 7 vanishing moments and complex coefficients. |
| `M_DAUBECHIES_8` | Specifies a Daubechies wavelet filter that uses 8 vanishing moments and real coefficients. |
| `M_HAAR` *(default)* | Specifies a Haar wavelet filter. |
| `M_SYMLET_1` | Specifies a Symlet wavelet filter that uses 1 vanishing moment and real coefficients. |
| `M_SYMLET_2` | Specifies a Symlet wavelet filter that uses 2 vanishing moments and real coefficients. |
| `M_SYMLET_3` | Specifies a Symlet wavelet filter that uses 3 vanishing moments and real coefficients. |
| `M_SYMLET_4` | Specifies a Symlet wavelet filter that uses 4 vanishing moments and real coefficients. |
| `M_SYMLET_5` | Specifies a Symlet wavelet filter that uses 5 vanishing moments and real coefficients. |
| `M_SYMLET_6` | Specifies a Symlet wavelet filter that uses 6 vanishing moments and real coefficients. |
| `M_SYMLET_7` | Specifies a Symlet wavelet filter that uses 7 vanishing moments and real coefficients. |
| `M_SYMLET_8` | Specifies a Symlet wavelet filter that uses 8 vanishing moments and real coefficients. |
| `M_CUSTOM` | Specifies a custom wavelet filter. This indicates that you are using an [`M_WAVELET_TRANSFORM_CUSTOM_CONTEXT`](../../Reference/im/MimAlloc.md) context type. Custom wavelet filters are set with [`MimWaveletSetFilter`](../../Reference/im/MimWaveletSetFilter.md). |

### Combination Constants — For inquiring the priority (order) with which

> *Optional.*

> **Usage:** You can add the following value to the above-mentioned values to determine the priority (order) with which [`MimAugment`](../../Reference/im/MimAugment.md) performs the corresponding operation.

#### `M_PRIORITY`

Inquires the priority with which [`MimAugment`](../../Reference/im/MimAugment.md) performs the corresponding operation.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the priority (order). |

### Combination Constants — For inquiring the probability that

> *Optional.*

> **Usage:** You can add the following value to the above-mentioned values to determine the probability that [`MimAugment`](../../Reference/im/MimAugment.md) performs the corresponding operation.

#### `M_PROBABILITY`

Inquires the probability that [`MimAugment`](../../Reference/im/MimAugment.md) performs the corresponding operation.

| Value | Description |
| --- | --- |
| `0.0 <= Value <= 100.0` | Specifies the probability, as a percentage. |

### Combination Constants — For specifying whether undecimated wavelet transformations are centered

> *Optional.*

> **Usage:** You can add the following value to the above-mentioned value to specify undecimated wavelet transformations that are centered.

| Value | Description |
| --- | --- |
| `M_CENTER` | Specifies undecimated wavelet transformations that are centered. |

### Combination Constants — For specifying which internal buffer to inquire about (real or imaginary numbers)

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to specify which internal buffer to inquire about (real or imaginary numbers).

| Value | Description |
| --- | --- |
| `M_IMAGINARY_PART` | Inquires about the internal buffer containing the imaginary part of the values used by the wavelet filter. |
| `M_REAL_PART` *(default)* | Inquires about the internal buffer containing the real part of the values used by the wavelet filter. |

### For inquiring about a specific type of image processing result buffer

For a specific type of image processing result buffer, the [`ContextOrResultImId`](../../Reference/im/MimInquire.md) and [`InquireType`](../../Reference/im/MimInquire.md) parameters can be set to one of the following:

---

### `Event list image processing result ID`

Specifies an event list image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_EVENT_LIST`](../../Reference/im/MimAllocResult.md), and used in [`MimLocateEvent`](../../Reference/im/MimLocateEvent.md) operations.

#### `M_RESULT_OUTPUT_UNITS`

Inquires whether results are returned in pixel or world units.

| Value | Description |
| --- | --- |
| `M_ACCORDING_TO_CALIBRATION` *(default)* | Specifies that results are returned in world units if the result was calculated on an image associated with a camera calibration context; otherwise, specifies that results are returned in pixel units. |
| `M_PIXEL` | Specifies that results are returned in pixel units, with respect to the pixel coordinate system. |
| `M_WORLD` | Specifies that results are returned in world units, with respect to the relative coordinate system. |

---

### `Intensity histogram image processing result ID`

Specifies an intensity histogram image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_HIST_LIST`](../../Reference/im/MimAllocResult.md), and used in [`MimHistogram`](../../Reference/im/MimHistogram.md) operations.

#### `M_HIST_BIN_SIZE_MODE`

Inquires the number of values each histogram bin can hold.

| Value | Description |
| --- | --- |
| `M_FIT_SRC_DATA` | Specifies that [`MimHistogram`](../../Reference/im/MimHistogram.md) determines the resulting bin size according to the source image's minimum and maximum intensity values, and the total number of bins. |
| `M_FIT_SRC_RANGE` | Specifies that [`MimHistogram`](../../Reference/im/MimHistogram.md) determines the resulting bin size according to the full range of possible values in the source buffer, and the total number of bins. |
| `M_FREEDMAN` | Specifies that [`MimHistogram`](../../Reference/im/MimHistogram.md) determines the resulting bin size according to the Freedman–Diaconis rule. |
| `M_REGULAR` *(default)* | Specifies that each histogram bin can hold 1 value. |

#### `M_HIST_SMOOTHING_ITERATIONS`

Inquires the number of smoothing iterations to perform on the histogram after it has been generated.

| Value | Description |
| --- | --- |
| `Value >= 0` *(default)* | Specifies the number of smoothing iterations. |

---

### `Locate peak 1D image processing result ID`

Specifies a 1D locate peak image processing result buffer, allocated using [`MimAllocResult`](../../Reference/im/MimAllocResult.md) with [`M_LOCATE_PEAK_1D_CONTEXT`](../../Reference/im/MimAlloc.md), and used in [`MimLocatePeak1d`](../../Reference/im/MimLocatePeak1d.md) operations.

#### `M_PEAK_INTENSITY_INVALID_VALUE`

Inquires the intensity value to use for missing peaks.

| Value | Description |
| --- | --- |
| `M_INVALID` *(default)* | Specifies the value -1. |
| `Value` | Specifies any integer value, for applications with specific needs. |

#### `M_SORT_CRITERION`

Inquires the characteristic with which to sort peaks.

| Value | Description |
| --- | --- |
| `M_DEFAULT` | Specifies the default; the default is [`M_PEAK_INTENSITY`](../../Reference/im/MimInquire.md) + [`M_SORT_DOWN`](../../Reference/im/MimInquire.md). |
| `M_PEAK_INTENSITY` | Orders peaks according to their intensity. |
| `M_PEAK_POSITION` | Orders peaks according to their position. |

### Combination Constants — For specifying the order to sort peaks

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned value to specify the order to sort peaks.

| Value | Description |
| --- | --- |
| `M_SORT_DOWN` | Sorts peaks in descending order. |
| `M_SORT_UP` | Sorts peaks in ascending order. |

### Combination Constants — For specifying the data type

> *Optional.*

> **Usage:** You can add one of the following values to the above-mentioned values to cast the requested information to a required data type.

#### `M_TYPE_AIL_DOUBLE`

Casts the requested information to an _AIL_DOUBLE_.

#### `M_TYPE_AIL_ID`

Casts the requested information to an _AIL_ID_. Note that [`M_TYPE_AIL_ID`](../../Reference/im/MimInquire.md) should only be used with [`M_OWNER_SYSTEM`](../../Reference/im/MimInquire.md).

#### `M_TYPE_AIL_INT`

Casts the requested information to an _AIL_INT_.

#### `M_TYPE_AIL_INT32`

Casts the requested information to an _AIL_INT32_.

#### `M_TYPE_AIL_INT64`

Casts the requested information to an _AIL_INT64_.

## Return Value

**Type:** `AIL_INT`

The returned value is the requested information, if it is an_AIL_INT_. If the requested information is an _AIL_DOUBLE_ or if it is an_AIL_INT64_ on a 32-bit system, this function will return `M_NULL`.

## Remarks

> Note that some of the values listed above are not available in Aurora Imaging Library Lite. See the value's corresponding operation function for Aurora Imaging Library Lite availability.
