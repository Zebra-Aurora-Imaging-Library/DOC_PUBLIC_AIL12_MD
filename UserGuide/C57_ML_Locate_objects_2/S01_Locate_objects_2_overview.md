---
doctype: UserGuide
part: "Machine learning tasks"
chapter: ML_Locate_objects_2
section: Locate_objects_2_overview
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Machine learning tasks / ML_Locate_objects_2 / Locate objects 2 overview"
---

# Locate objects 2 overview

This chapter explains how to perform locate objects 2 using machine learning with the Aurora Imaging Library Classification module.

|   |   |
| --- | --- |
| *[Image: MclassIconNote.png]* | Note that this chapter expands on topics previously discussed in [Machine learning fundamentals](toc.md#Machine_learning_overview_and_fundamental_concepts). It is recommended to review these topics if you have not already done so. |

Locate objects 2 lets you detect the position and orientation of objects within an image. For each object that it finds, the prediction operation returns the object's class, a bounding box, and the object's orientation. This is useful when you must locate instances of objects that can appear at different angles, such as parts on a conveyor or components to be picked by a robot.

Like object detection, locate objects 2 classifies instances of objects (regions) within an image and returns a bounding box for each instance. In addition, locate objects 2 returns the orientation of each object.

Unlike image classification, segmentation, object detection, and anomaly detection, a locate objects 2 classifier is not trained in the Aurora Imaging Library. Instead, you train a locate objects 2 model in the Aurora Deep Learning Editor (ADLE), and then import the trained model into a locate objects 2 classifier context for prediction. For more information about importing a model trained in ADLE, see [Importing a locate objects 2 model trained in ADLE](S03_Importing_a_locate_objects_2_model_trained_in_ADLE.md).

To allocate a locate objects 2 classifier context, call [`MclassAlloc`](../../Reference/class/MclassAlloc.md) with [`M_CLASSIFIER_LOCATE_OBJECTS_2`](../../Reference/class/MclassAlloc.md). After you import a trained model, you predict with the classifier, using [`MclassPredict`](../../Reference/class/MclassPredict.md). A locate objects 2 classifier cannot be trained with [`MclassTrain`](../../Reference/class/MclassTrain.md).
