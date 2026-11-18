---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_objects_2
section: Prediction_for_locate_objects_2
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_objects_2 / Prediction for locate objects 2"
---

# Prediction for locate objects 2

[`MclassPredict`](../../Reference/class/MclassPredict.md) uses the imported classifier context to make predictions on a target. For a locate objects 2 classifier, your target is an image. The prediction operation detects the position and orientation of each object within the image.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | For more information about prediction, see [Prediction settings, results, and drawings](../C50_ML_Prediction/S03_Prediction_settings_results_and_drawings.md). |

## Prepare for prediction

Allocate a classification result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_LOCATE_OBJECTS_2_RESULT`](../../Reference/class/MclassAllocResult.md).

Before predicting, preprocess your imported classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).

You can adjust the values used by the non-maximum suppression algorithm, which determines how overlapping detections are reduced to a single result, using [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_NMS_IOU_THRESHOLD`](../../Reference/class/MclassControl.md), [`M_NMS_POST_K`](../../Reference/class/MclassControl.md), and [`M_NMS_TOP_K`](../../Reference/class/MclassControl.md). You can also set the minimum score for a detection to be kept ([`M_SCORE_THRESHOLD`](../../Reference/class/MclassControl.md)).

## Predict

Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).

To prevent the prediction process from taking too long, you can set a maximum calculation time for [`MclassPredict`](../../Reference/class/MclassPredict.md), by calling [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_TIMEOUT`](../../Reference/class/MclassControl.md).

## Results

Retrieve the required results from the classification result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). You can retrieve the number of detected objects ([`M_NUMBER_OF_INSTANCES`](../../Reference/class/MclassGetResult.md)), and for each detected object, its best predicted class ([`M_BEST_CLASS_INDEX`](../../Reference/class/MclassGetResult.md)), its score ([`M_BEST_CLASS_SCORE`](../../Reference/class/MclassGetResult.md)), and the coordinates and shape of its bounding box ([`M_BOX_4_CORNERS`](../../Reference/class/MclassGetResult.md), [`M_CENTER_...`](../../Reference/class/MclassGetResult.md), [`M_HEIGHT`](../../Reference/class/MclassGetResult.md), or [`M_WIDTH`](../../Reference/class/MclassGetResult.md)).

### Drawing results

To draw prediction results, call [`MclassDraw`](../../Reference/class/MclassDraw.md). To draw a box around each detected object, specify [`M_DRAW_BOX`](../../Reference/class/MclassDraw.md). To draw the center of each box, specify [`M_DRAW_BOX_CENTER`](../../Reference/class/MclassDraw.md). To annotate each box with the name of its class, specify [`M_DRAW_BOX_NAME`](../../Reference/class/MclassDraw.md), and to annotate each box with its score, specify [`M_DRAW_BOX_SCORE`](../../Reference/class/MclassDraw.md).

To draw the orientation of each detected object, specify [`M_DRAW_BOX_ORIENTATION`](../../Reference/class/MclassDraw.md). This is specific to locate objects 2, which returns the orientation of each object in addition to its bounding box.
