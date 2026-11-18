---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Detect_features
section: Detect_features_overview
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Detect_features / Detect features overview"
---

# Detect features overview

This chapter explains how to perform detect features using machine learning with the Aurora Imaging Library Classification module.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | Note that this chapter expands on topics previously discussed in [Machine learning fundamentals](toc.md#Machine_learning_overview_and_fundamental_concepts). It is recommended to review these topics if you have not already done so. |

Detect features lets you classify regions of an image on a pixel level. The prediction operation predicts the class of each pixel within the target image, which lets you identify the features (regions) that the classifier was trained to recognize. Like segmentation, detect features returns a class for every pixel; you can then use this information to perform post-processing operations, such as a type of blob extraction.

Unlike image classification, segmentation, object detection, and anomaly detection, a detect features classifier is not trained in the Aurora Imaging Library. Instead, you train a detect features model in the Aurora Deep Learning Editor (ADLE), and then import the trained model into a detect features classifier context for prediction. For more information about importing a model trained in ADLE, see [Importing a detect features model trained in ADLE](S03_Importing_a_detect_features_model_trained_in_ADLE.md).

To allocate a detect features classifier context, call [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_DETECT_FEATURES`](../../Reference/class/MclassAlloc.md). After you import a trained model, you predict with the classifier, using [`MclassPredict`](../../Reference/class/MclassPredict.md). A detect features classifier cannot be trained with [`MclassTrain`](../../Reference/class/MclassTrain.md).

> **Note:** In general, it is recommended that the input image width and height be multiples of 16.
