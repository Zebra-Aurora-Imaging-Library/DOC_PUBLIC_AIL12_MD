---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Detect_features
section: Prediction_for_detect_features
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Detect_features / Prediction for detect features"
---

# Prediction for detect features

[`MclassPredict`](../../Reference/class/MclassPredict.md) uses the imported classifier context to make predictions on a target. For a detect features classifier, your target is an image. The prediction operation predicts the class of each pixel within the target image.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | For more information about prediction, see [Prediction settings, results, and drawings](../C50_ML_Prediction/S03_Prediction_settings_results_and_drawings.md). |

## Prepare for prediction

Allocate a classification result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_DETECT_FEATURES_RESULT`](../../Reference/class/MclassAllocResult.md).

Before predicting, preprocess your imported classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).

You can set the target image size used during prediction, using [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_TARGET_IMAGE_SIZE_X`](../../Reference/class/MclassControl.md) and [`M_TARGET_IMAGE_SIZE_Y`](../../Reference/class/MclassControl.md).

## Predict

Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).

To prevent the prediction process from taking too long, you can set a maximum calculation time for [`MclassPredict`](../../Reference/class/MclassPredict.md), by calling [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_TIMEOUT`](../../Reference/class/MclassControl.md).

## Results

Retrieve the required results from the classification result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). You can retrieve the number of classes ([`M_NUMBER_OF_CLASSES`](../../Reference/class/MclassGetResult.md)), and for each pixel, its best predicted class ([`M_BEST_CLASS_INDEX`](../../Reference/class/MclassGetResult.md)) and its score ([`M_BEST_CLASS_SCORE`](../../Reference/class/MclassGetResult.md)). You can also retrieve the size of the pixel-level prediction results ([`M_PREDICTION_SIZE_...`](../../Reference/class/MclassGetResult.md)).

### Drawing results

To draw prediction results, call [`MclassDraw`](../../Reference/class/MclassDraw.md). To draw an image in which each pixel is set to the index of its best class, specify [`M_DRAW_BEST_INDEX_IMAGE`](../../Reference/class/MclassDraw.md). To draw the contours of the best classes, specify [`M_DRAW_BEST_INDEX_CONTOUR_IMAGE`](../../Reference/class/MclassDraw.md). To draw an image in which each pixel is set to its best score, specify [`M_DRAW_BEST_SCORE_IMAGE`](../../Reference/class/MclassDraw.md). To draw the scores for a specific class, specify [`M_DRAW_CLASS_SCORES`](../../Reference/class/MclassDraw.md).
