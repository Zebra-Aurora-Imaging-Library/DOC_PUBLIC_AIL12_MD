---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_points
section: Prediction_for_locate_points
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_points / Prediction for locate points"
---

# Prediction for locate points

[`MclassPredict`](../../Reference/class/MclassPredict.md) uses the imported classifier context to make predictions on a target. For a locate points classifier, your target is an image. The prediction operation detects the position of all located points of each class within the image.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | For more information about prediction, see [Prediction settings, results, and drawings](../C50_ML_Prediction/S03_Prediction_settings_results_and_drawings.md). |

## Prepare for prediction

Allocate a classification result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_LOCATE_POINTS_RESULT`](../../Reference/class/MclassAllocResult.md).

Before predicting, preprocess your imported classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).

You can adjust the global settings that affect the points that are returned, using [`MclassControl`](../../Reference/class/MclassControl.md). For example, you can set the minimum score for a point to be returned ([`M_SCORE_THRESHOLD`](../../Reference/class/MclassControl.md)) and the minimum distance ratio between two returned points ([`M_MIN_DISTANCE_RATIO`](../../Reference/class/MclassControl.md)). You can inquire the diameter of the detection region around each point ([`M_POINT_FEATURE_SIZE`](../../Reference/class/MclassInquire.md)), using [`MclassInquire`](../../Reference/class/MclassInquire.md).

## Predict

Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).

To prevent the prediction process from taking too long, you can set a maximum calculation time for [`MclassPredict`](../../Reference/class/MclassPredict.md), by calling [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_TIMEOUT`](../../Reference/class/MclassControl.md).

## Results

Retrieve the required results from the classification result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). For each located point, you can retrieve its best predicted class ([`M_BEST_CLASS_INDEX`](../../Reference/class/MclassGetResult.md)) and its score ([`M_BEST_CLASS_SCORE`](../../Reference/class/MclassGetResult.md)). For the complete list of available results, see [`MclassGetResult`](../../Reference/class/MclassGetResult.md) in the Aurora Imaging Library Reference.

### Drawing results

To draw prediction results, call [`MclassDraw`](../../Reference/class/MclassDraw.md). To draw the position of each located point, specify [`M_DRAW_POINT`](../../Reference/class/MclassDraw.md). To annotate each point with the name of its class, specify [`M_DRAW_POINT_NAME`](../../Reference/class/MclassDraw.md), and to annotate each point with its score, specify [`M_DRAW_POINT_SCORE`](../../Reference/class/MclassDraw.md).

The color used to draw a point is taken from the color of its class definition, which you can set using [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_CLASS_DRAW_COLOR`](../../Reference/class/MclassControl.md).
