---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Detect_features
section: Steps_to_perform_detect_features
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Detect_features / Steps to perform detect features"
---

# Steps to perform detect features

The following steps provide a basic methodology to perform detect features with the Aurora Imaging Library Classification module. A detect features model is trained in the Aurora Deep Learning Editor (ADLE) and imported into the Classification module for prediction:

1. [Perform all required allocations](S02_Steps_to_perform_detect_features.md).
2. [Train your model in ADLE](S02_Steps_to_perform_detect_features.md).
3. [Import your trained model](S02_Steps_to_perform_detect_features.md).
4. [Predict with your classifier](S02_Steps_to_perform_detect_features.md).
5. If necessary, [save your classifier context](S02_Steps_to_perform_detect_features.md).
6. [Free your allocated objects](S02_Steps_to_perform_detect_features.md).

## Perform all required allocations

These allocations are required to perform detect features. In many cases, the classifier context will be imported or restored from previous work, using [`MclassImport`](../../Reference/class/MclassImport.md) or [`MclassRestore`](../../Reference/class/MclassRestore.md).

1. Allocate a detect features classifier context, using [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_DETECT_FEATURES`](../../Reference/class/MclassAlloc.md). This is an empty classifier context into which you import a model trained in ADLE.
2. Allocate a detect features result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_DETECT_FEATURES_RESULT`](../../Reference/class/MclassAllocResult.md).

Object allocation for detect features is summarized in the table below:

| *[Image: MclassObject.png]* | Aurora Imaging Library allocation |
| --- | --- |
| Classifier context | [`M_CLASSIFIER_DETECT_FEATURES`](../../Reference/class/MclassAlloc.md) |
| Prediction result buffer | [`M_PREDICT_DETECT_FEATURES_RESULT`](../../Reference/class/MclassAllocResult.md) |

> **Note:** Detect features does not use an Aurora Imaging Library dataset context or training context. Your data is managed and your model is trained in ADLE.

## Train your model in ADLE

A detect features model is trained in the Aurora Deep Learning Editor (ADLE), which is a separate tool. In ADLE, you collect and label your data, configure the model, and train it. The trained model is saved to an AVDLMODEL file, which you then import into a detect features classifier context. For information about collecting data, labeling, and training a model, refer to the Aurora Deep Learning Editor documentation.

> **Note:** A detect features classifier cannot be trained in the Aurora Imaging Library; that is, you cannot use it with [`MclassTrain`](../../Reference/class/MclassTrain.md). It can only be used for prediction, after a trained model is imported.

## Import your trained model

Import the model that you trained in ADLE into your detect features classifier context, using [`MclassImport`](../../Reference/class/MclassImport.md) with [`M_AVDLMODEL_FILE`](../../Reference/class/MclassImport.md). For more information, see [Importing a detect features model trained in ADLE](S03_Importing_a_detect_features_model_trained_in_ADLE.md).

## Predict with your classifier

To predict with the imported classifier context, perform the following:

1. Optionally, set the target image size used during prediction, using [`MclassControl`](../../Reference/class/MclassControl.md) with [`M_TARGET_IMAGE_SIZE_X`](../../Reference/class/MclassControl.md) and [`M_TARGET_IMAGE_SIZE_Y`](../../Reference/class/MclassControl.md).
2. Preprocess the classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).
3. Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).
4. Retrieve the required results from the prediction result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). You can also draw prediction results, using [`MclassDraw`](../../Reference/class/MclassDraw.md). For more information, see [Prediction for detect features](S04_Prediction_for_detect_features.md).

## Save your classifier context

If necessary, save your classifier context, using [`MclassSave`](../../Reference/class/MclassSave.md) or [`MclassStream`](../../Reference/class/MclassStream.md).

## Free your allocated objects

Free all your allocated objects, using [`MclassFree`](../../Reference/class/MclassFree.md), unless [`M_UNIQUE_ID`](../../Reference/class/MclassAlloc.md) was specified during allocation.
