---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_points
section: Steps_to_perform_locate_points
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_points / Steps to perform locate points"
---

# Steps to perform locate points

The following steps provide a basic methodology to perform locate points with the Aurora Imaging Library Classification module. A locate points model is trained in the Aurora Deep Learning Editor (ADLE) and imported into the Classification module for prediction:

1. [Perform all required allocations](S02_Steps_to_perform_locate_points.md).
2. [Train your model in ADLE](S02_Steps_to_perform_locate_points.md).
3. [Import your trained model](S02_Steps_to_perform_locate_points.md).
4. [Predict with your classifier](S02_Steps_to_perform_locate_points.md).
5. If necessary, [save your classifier context](S02_Steps_to_perform_locate_points.md).
6. [Free your allocated objects](S02_Steps_to_perform_locate_points.md).

## Perform all required allocations

These allocations are required to perform locate points. In many cases, the classifier context will be imported or restored from previous work, using [`MclassImport`](../../Reference/class/MclassImport.md) or [`MclassRestore`](../../Reference/class/MclassRestore.md).

1. Allocate a locate points classifier context, using [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_LOCATE_POINTS`](../../Reference/class/MclassAlloc.md). This is an empty classifier context into which you import a model trained in ADLE.
2. Allocate a locate points result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_LOCATE_POINTS_RESULT`](../../Reference/class/MclassAllocResult.md).

Object allocation for locate points is summarized in the table below:

| *[Image: MclassObject.png]* | Aurora Imaging Library allocation |
| --- | --- |
| Classifier context | [`M_CLASSIFIER_LOCATE_POINTS`](../../Reference/class/MclassAlloc.md) |
| Prediction result buffer | [`M_PREDICT_LOCATE_POINTS_RESULT`](../../Reference/class/MclassAllocResult.md) |

> **Note:** Locate points does not use an Aurora Imaging Library dataset context or training context. Your data is managed and your model is trained in ADLE.

## Train your model in ADLE

A locate points model is trained in the Aurora Deep Learning Editor (ADLE), which is a separate tool. In ADLE, you collect and label your data, configure the model, and train it. The trained model is saved to an AVDLMODEL file, which you then import into a locate points classifier context. For information about collecting data, labeling, and training a model, refer to the Aurora Deep Learning Editor documentation.

> **Note:** A locate points classifier cannot be trained in the Aurora Imaging Library; that is, you cannot use it with [`MclassTrain`](../../Reference/class/MclassTrain.md). It can only be used for prediction, after a trained model is imported.

## Import your trained model

Import the model that you trained in ADLE into your locate points classifier context, using [`MclassImport`](../../Reference/class/MclassImport.md) with [`M_AVDLMODEL_FILE`](../../Reference/class/MclassImport.md). For more information, see [Importing a locate points model trained in ADLE](S03_Importing_a_locate_points_model_trained_in_ADLE.md).

## Predict with your classifier

To predict with the imported classifier context, perform the following:

1. Optionally, set the global settings used during prediction, using [`MclassControl`](../../Reference/class/MclassControl.md). For example, you can set the minimum score for a point to be returned ([`M_SCORE_THRESHOLD`](../../Reference/class/MclassControl.md)) and the minimum distance ratio between returned points ([`M_MIN_DISTANCE_RATIO`](../../Reference/class/MclassControl.md)). You can inquire the size of the detection region around each point ([`M_POINT_FEATURE_SIZE`](../../Reference/class/MclassInquire.md)), using [`MclassInquire`](../../Reference/class/MclassInquire.md).
2. Preprocess the classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).
3. Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).
4. Retrieve the required results from the prediction result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). You can also draw prediction results, using [`MclassDraw`](../../Reference/class/MclassDraw.md). For more information, see [Prediction for locate points](S04_Prediction_for_locate_points.md).

## Save your classifier context

If necessary, save your classifier context, using [`MclassSave`](../../Reference/class/MclassSave.md) or [`MclassStream`](../../Reference/class/MclassStream.md).

## Free your allocated objects

Free all your allocated objects, using [`MclassFree`](../../Reference/class/MclassFree.md), unless [`M_UNIQUE_ID`](../../Reference/class/MclassAlloc.md) was specified during allocation.
