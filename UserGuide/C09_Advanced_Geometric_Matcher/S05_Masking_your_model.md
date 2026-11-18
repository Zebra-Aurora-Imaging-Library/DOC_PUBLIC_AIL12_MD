---
doctype: UserGuide
part: "2D processing and analysis"
chapter: Advanced_Geometric_Matcher
section: Masking_your_model
module_tag: agm
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / 2D processing and analysis / advanced-geometric-matcher / Masking your model"
---

# Masking your model

Once you have added a single-definition model to a find AGM context, you can then mask any featureless areas of your model, using [`MagmMask`](../../Reference/agm/MagmMask.md) with [`M_FLAT_REGIONS`](../../Reference/agm/MagmMask.md). You cannot mask composite-definition models.

When you apply a "flat region" mask to your model, AGM excludes the masked region from the edge extraction and model matching. The masked region is ignored when searching for occurrences of the model in the target, and only the edges outside the masked region are used to calculate the scores.

The image buffer used to create the mask must be of the same size as the model. Note that if you modify the margin of a DXF model's bounding box or the pixel scale after a mask has been applied, the mask will be discarded since it is no longer the same size as the model. You must then re-apply a mask that is of the same size as the new model box.

The buffer must be a 1-band 8-bit unsigned buffer, where any non-zero pixel value is considered a masked pixel. Note that because AGM does not support calibration, the buffer must be uncalibrated.

If you want to verify the mask that has been applied to a model, you can use [`MagmDraw`](../../Reference/agm/MagmDraw.md) with [`M_DRAW_FLAT_REGIONS`](../../Reference/agm/MagmDraw.md) to draw the model's mask. If necessary, you can clear a model's current mask by setting the mask to [`M_NULL`](../../Reference/agm/MagmMask.md).

Finally, when you change the masked pixels of a model, you must preprocess the model again.
