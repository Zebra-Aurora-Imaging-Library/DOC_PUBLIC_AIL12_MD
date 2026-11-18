---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_points
section: Locate_points_overview
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_points / Locate points overview"
---

# Locate points overview

This chapter explains how to perform locate points using machine learning with the Aurora Imaging Library Classification module.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | Note that this chapter expands on topics previously discussed in [Machine learning fundamentals](toc.md#Machine_learning_overview_and_fundamental_concepts). It is recommended to review these topics if you have not already done so. |

Locate points lets you detect the position of points that belong to one or more defined classes within an image. For each defined class, the prediction operation returns the location of every point that it finds. This is useful when you must identify specific landmarks or key positions in an image, such as the corners of an object, the tip of a component, or repeated reference points on a part.

Unlike image classification, segmentation, object detection, and anomaly detection, a locate points classifier is not trained in the Aurora Imaging Library. Instead, you train a locate points model in the Aurora Deep Learning Editor (ADLE), and then import the trained model into a locate points classifier context for prediction. For more information about importing a model trained in ADLE, see [Importing a locate points model trained in ADLE](S03_Importing_a_locate_points_model_trained_in_ADLE.md).

To allocate a locate points classifier context, call [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_LOCATE_POINTS`](../../Reference/class/MclassAlloc.md). After you import a trained model, you predict with the classifier, using [`MclassPredict`](../../Reference/class/MclassPredict.md). A locate points classifier cannot be trained with [`MclassTrain`](../../Reference/class/MclassTrain.md).
