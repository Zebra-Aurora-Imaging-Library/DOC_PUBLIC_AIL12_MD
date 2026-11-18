---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Detect_features
section: Importing_a_detect_features_model_trained_in_ADLE
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Detect_features / Importing a detect features model trained in ADLE"
---

# Importing a detect features model trained in ADLE

A detect features classifier is trained in the Aurora Deep Learning Editor (ADLE), which is a separate tool. ADLE lets you collect and label data, configure a deep learning model, and train it. Once trained, the model is saved to an AVDLMODEL file that you import into a detect features classifier context and use for prediction. The imported model is already trained; no further training is performed in the Aurora Imaging Library. For information about training a model, refer to the Aurora Deep Learning Editor documentation.

The following steps provide a basic methodology for using a detect features model trained in ADLE:

1. Allocate a detect features classifier context, using [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_DETECT_FEATURES`](../../Reference/class/MclassAlloc.md).
2. Import the model that you trained in ADLE into the detect features classifier context, using [`MclassImport`](../../Reference/class/MclassImport.md) with [`M_AVDLMODEL_FILE`](../../Reference/class/MclassImport.md). An AVDLMODEL file is a model file trained in ADLE.
3. Optionally, modify the classifier's global settings, using [`MclassControl`](../../Reference/class/MclassControl.md).
4. Preprocess the classifier context, using [`MclassPreprocess`](../../Reference/class/MclassPreprocess.md).
5. Allocate a detect features result buffer to hold the prediction results, using [`MclassAllocResult`](../../Reference/class/MclassAllocResult.md) with [`M_PREDICT_DETECT_FEATURES_RESULT`](../../Reference/class/MclassAllocResult.md).
6. Perform the prediction operation on the specified target image, using [`MclassPredict`](../../Reference/class/MclassPredict.md).
7. Retrieve the required results from the prediction result buffer, using [`MclassGetResult`](../../Reference/class/MclassGetResult.md).
8. Free all your allocated objects, using [`MclassFree`](../../Reference/class/MclassFree.md), unless [`M_UNIQUE_ID`](../../Reference/class/MclassAlloc.md) was specified during allocation.

After you import a model, the classifier context is in an imported-from-ADLE state. You can verify this state, using [`MclassInquire`](../../Reference/class/MclassInquire.md) with [`M_CLASSIFIER_STATUS`](../../Reference/class/MclassInquire.md), which returns [`M_IMPORTED_ADLE`](../../Reference/class/MclassInquire.md). A classifier in this state can be used for prediction, but not for training.

> **Note:** For a complete description of all import requirements, refer to [`M_AVDLMODEL_FILE`](../../Reference/class/MclassImport.md) in the Aurora Imaging Library Reference.
