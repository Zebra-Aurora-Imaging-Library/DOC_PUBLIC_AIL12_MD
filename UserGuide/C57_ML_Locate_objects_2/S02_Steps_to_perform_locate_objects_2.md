---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_objects_2
section: Steps_to_perform_locate_objects_2
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_objects_2 / Steps to perform locate objects 2"
---

# Steps to perform locate objects 2

The following steps provide a basic methodology to perform locate objects 2 with the Aurora Imaging Library Classification module. A locate objects 2 model is trained in the Aurora Deep Learning Editor (ADLE) and imported into the Classification module for prediction:

1. [Perform all required allocations](S02_Steps_to_perform_locate_objects_2.md).
2. [Train your model in ADLE](S02_Steps_to_perform_locate_objects_2.md).
3. [Import your trained model](S02_Steps_to_perform_locate_objects_2.md).
4. [Predict with your classifier](S02_Steps_to_perform_locate_objects_2.md).
5. If necessary, [save your classifier context](S02_Steps_to_perform_locate_objects_2.md).
6. [Free your allocated objects](S02_Steps_to_perform_locate_objects_2.md).

## Perform all required allocations

These allocations are required to perform locate objects 2. In many cases, the classifier context will be imported or restored from previous work, using [`MclassImport`](../../Reference/class/MclassImport.md) or [`MclassRestore`](../../Reference/class/MclassRestore.md).

1. Allocate a locate objects 2 classifier context, using [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_LOCATE_OBJECTS_2`](../../Reference/class/MclassAlloc.md). This is an empty classifier context into which you import a model trained in ADLE.
2. Allocate a locate objects 2 result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_LOCATE_OBJECTS_2_RESULT`](../../Reference/class/MclassAllocResult.md).

Object allocation for locate objects 2 is summarized in the table below:

| *[Image: MclassObject.png]* | Aurora Imaging Library allocation |
| --- | --- |
| Classifier context | [`M_CLASSIFIER_LOCATE_OBJECTS_2`](../../Reference/class/MclassAlloc.md) |
| Prediction result buffer | [`M_PREDICT_LOCATE_OBJECTS_2_RESULT`](../../Reference/class/MclassAllocResult.md) |

> **Note:** Locate objects 2 does not use an Aurora Imaging Library dataset context or training context. Your data is managed and your model is trained in ADLE.

## Train your model in ADLE

A locate objects 2 model is trained in the Aurora Deep Learning Editor (ADLE), which is a separate tool. In ADLE, you collect and label your data, configure the model, and train it. The trained model is saved to an AVDLMODEL file, which you then import into a locate objects 2 classifier context. For information about collecting data, labeling, and training a model, refer to the Aurora Deep Learning Editor documentation.

> **Note:** A locate objects 2 classifier cannot be trained in the Aurora Imaging Library; that is, you cannot use it with [`MclassTrain`](../../Reference/class/MclassTrain.md). It can only be used for prediction, after a trained model is imported.

## Import your trained model

Import the model that you trained in ADLE into your locate objects 2 classifier context, using [`MclassImport`](../../Reference/class/MclassImport.md) with [`M_AVDLMODEL_FILE`](../../Reference/class/MclassImport.md). For more information, see [Importing a locate objects 2 model trained in ADLE](S03_Importing_a_locate_objects_2_model_trained_in_ADLE.md).

## Predict with your classifier

To predict with the imported classifier context, perform the following:

1. Optionally, set the values used by the non-maximum suppression algorithm ([`M_NMS_IOU_THRESHOLD`](../../Reference/class/MclassControl.md), [`M_NMS_POST_K`](../../Reference/class/MclassControl.md), [`M_NMS_TOP_K`](../../Reference/class/MclassControl.md)) and the minimum score for a detection to be kept ([`M_SCORE_THRESHOLD`](../../Reference/class/MclassControl.md)), using [`MclassControl`](../../Reference/class/MclassControl.md).
2. Preprocess the classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).
3. Perform the prediction operation with the imported classifier context and the target image that you want to classify, using [`MclassPredict`](../../Reference/class/MclassPredict.md).
4. Retrieve the required results from the prediction result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md). You can also draw prediction results, using [`MclassDraw`](../../Reference/class/MclassDraw.md). For more information, see [Prediction for locate objects 2](S04_Prediction_for_locate_objects_2.md).

## Save your classifier context

If necessary, save your classifier context, using [`MclassSave`](../../Reference/class/MclassSave.md) or [`MclassStream`](../../Reference/class/MclassStream.md).

## Free your allocated objects

Free all your allocated objects, using [`MclassFree`](../../Reference/class/MclassFree.md), unless [`M_UNIQUE_ID`](../../Reference/class/MclassAlloc.md) was specified during allocation.
