---
title: "Mcal"
description: "This example demonstrates the usage of the Calibration module."
ms.language: "Python Object"
---

# Mcal

> This example demonstrates the usage of the Calibration module.

**Language:** Python Object

**Functions used:** `MappAlloc`, `MappFree`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `McalAlloc`, `McalAssociate`, `McalControl`, `McalDraw`, `McalFree`, `McalGetCoordinateSystem`, `McalGrid`, `McalInquire`, `McalSetCoordinateSystem`, `McalTransformImage`, `McalUniform`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MgraText`, `MmeasAllocMarker`, `MmeasDraw`, `MmeasFindMarker`, `MmeasFree`, `MmeasGetResult`, `MmeasSetMarker`, `MmeasSetScore`, `MmetAddFeature`, `MmetAlloc`, `MmetAllocResult`, `MmetCalculate`, `MmetDraw`, `MmetFree`, `MmetGetResult`, `MmetSetRegion`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Machining, Applications, Measuring, Modules, Buffer, Display, Graphics, Measurement, Metrology, Calibration, What's New, Older

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
#*****************************************************************************
#
# File name: MCal.py
#
# Synopsis:  This program uses the Calibration module to:
#              - Remove distortion and then take measurements in world units using a 2D
#                calibration.
#
# Printable calibration grids in PDF format can be found in your
# "Aurora Imaging Library/##/Images/" directory.
#
# (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
# All Rights Reserved

from ZebraAuroraImagingObjectLibrary12 import *

class MCalExample(object):

   def __init__(self):
      self._application = App.Application(App.AllocInitFlags.Default)
      self._system = Sys.System(self._application)
      self._graphicContext = Gra.Context(self._system)
      self._display = Disp.Display(self._system)
      self._image = Buf.Image()
      self._binImage = Buf.Image()
      self._graphicsList = Gra.List()

      # Definition of the parameters for the drawing of the grid info
      self.LINE_HEIGHT = 16

      # Grid offset specifications.
      self.GRID_OFFSET_X = 0
      self.GRID_OFFSET_Y = 0
      self.GRID_OFFSET_Z = 0

      # ****************************************************************************
      #  Linear interpolation example.
      # ****************************************************************************

      #  Source image files specification.
      self.GRID_IMAGE_FILE = Paths.Images + "CalGrid.mim"
      self.BOARD_IMAGE_FILE = Paths.Images + "CalBoard.mim"

      # World description of the calibration grid.
      self.GRID_ROW_SPACING = 1
      self.GRID_COLUMN_SPACING = 1
      self.GRID_ROW_NUMBER = 18
      self.GRID_COLUMN_NUMBER = 25

      # Measurement boxes specification.
      self.MEAS_BOX_POS_X1 = 55
      self.MEAS_BOX_POS_Y1 = 24
      self.MEAS_BOX_WIDTH1 = 7
      self.MEAS_BOX_HEIGHT1 = 425

      self.MEAS_BOX_POS_X2 = 225
      self.MEAS_BOX_POS_Y2 = 11
      self.MEAS_BOX_WIDTH2 = 7
      self.MEAS_BOX_HEIGHT2 = 450

      # Specification of the stripes' constraints.
      self.WIDTH_APPROXIMATION = 410
      self.WIDTH_VARIATION = 25
      self.MIN_EDGE_VALUE = 5

      self._image_file = Paths.Images + "BoltsNutsWashers.mim";
      self._image_threshold_value = 26
      self._min_blob_area = 50
      self._max_blob_area = 50000
      self._min_blob_radius = 3
      self._min_compacteness = 1.5
   def __enter__(self):
      return self

   def Run(self):
      print("CALIBRATION MODULE:")
      print("-------------------\n")

      self.LinearInterpolationCalibration()

      # Wait for a key press
      print("Press any key to end.")
      Os.Getch()

   def LinearInterpolationCalibration(self):
      # Clear the display
      self._display.Overlay.Clear(Color8.Transparent)

      # Restore source image into an automatically allocated image buffer.
      ailImage = Buf.Image(self.GRID_IMAGE_FILE, self._system)

      # Display the image buffer.
      self._display.Select(ailImage);

      # Prepare for overlay annotation.
      overlayImage = self._display.Overlay.Image;

      print("\nLINEAR INTERPOLATION CALIBRATION:")
      print("---------------------------------\n")
      print("The displayed grid has been grabbed with a high distortion")
      print("camera and will be used to calibrate the camera.")
      print("Press any key to continue.\n")
      Os.Getch()

      # Allocate a camera calibration context.
      ailCalibration = Cal.LinearCalibration(self._system)
      ailCalibration.CalibrateFromGrid(ailImage, self.GRID_OFFSET_X, self.GRID_OFFSET_Y, self.GRID_OFFSET_Z, self.GRID_ROW_NUMBER, self.GRID_COLUMN_NUMBER, self.GRID_ROW_SPACING, self.GRID_COLUMN_SPACING)

      calibrationStatus = ailCalibration.CalibrationStatus;

      if (calibrationStatus == Cal.CalibrationStatus.Calibrated):
         # Perform a first image transformation with the calibration grid.
         ailCalibration.TransformImage(ailImage, ailImage, Cal.InterpolationModes.Bilinear | Cal.InterpolationModes.OverscanClear, Cal.TransformImageFillModes.Fit)

         # Pause to show the corrected image of the grid.
         print("The camera has been calibrated and the image of the grid")
         print("has been transformed to remove its distortions.")
         print("Press any key to continue.\n")
         Os.Getch()

         # Read the image of the board and associate the calibration to the image.
         ailImage.Load(self.BOARD_IMAGE_FILE)
         ailCalibration.AssociateTo(ailImage)

         #Measurement part will be done in Classic AIL until it has been translated
         # Allocate the measurement markers.
         MeasMarker1 = AIL.MmeasAllocMarker(self._system.Id, AIL.M_STRIPE, AIL.M_DEFAULT)
         MeasMarker2 = AIL.MmeasAllocMarker(self._system.Id, AIL.M_STRIPE, AIL.M_DEFAULT)

         # Set the markers' measurement search region.
         AIL.MmeasSetMarker(MeasMarker1, AIL.M_BOX_ORIGIN, self.MEAS_BOX_POS_X1, self.MEAS_BOX_POS_Y1)
         AIL.MmeasSetMarker(MeasMarker1, AIL.M_BOX_SIZE, self.MEAS_BOX_WIDTH1, self.MEAS_BOX_HEIGHT1)
         AIL.MmeasSetMarker(MeasMarker2, AIL.M_BOX_ORIGIN, self.MEAS_BOX_POS_X2, self.MEAS_BOX_POS_Y2)
         AIL.MmeasSetMarker(MeasMarker2, AIL.M_BOX_SIZE, self.MEAS_BOX_WIDTH2, self.MEAS_BOX_HEIGHT2)

         # Set markers' orientation.
         AIL.MmeasSetMarker(MeasMarker1, AIL.M_ORIENTATION, AIL.M_HORIZONTAL, AIL.M_NULL)
         AIL.MmeasSetMarker(MeasMarker2, AIL.M_ORIENTATION, AIL.M_HORIZONTAL, AIL.M_NULL)

         # Set markers' settings to locate the largest stripe within the range
         #   [WIDTH_APPROXIMATION - WIDTH_VARIATION,
         #    WIDTH_APPROXIMATION + WIDTH_VARIATION],
         #   and with an edge strength over MIN_EDGE_VALUE.
         AIL.MmeasSetMarker(MeasMarker1, AIL.M_EDGEVALUE_MIN, self.MIN_EDGE_VALUE, AIL.M_NULL)

         # Remove the default strength characteristic score AIL.Mapping.
         AIL.MmeasSetScore(MeasMarker1, AIL.M_STRENGTH_SCORE,
                                    0.0,
                                    0.0,
                                    AIL.M_MAX_POSSIBLE_VALUE,
                                    AIL.M_MAX_POSSIBLE_VALUE,
                                    AIL.M_DEFAULT,
                                    AIL.M_DEFAULT,
                                    AIL.M_DEFAULT)

         # Add a width characteristic score AIL.Mapping (increasing ramp)
         # to find the largest stripe within a given range.

         # Width score AIL.Mapping to find the largest stripe within a given
         # width range ]Wmin, Wmax]:

         #    Score
         #       ^
         #       |         /|
         #       |       /  |
         #       |     /    |
         #       +---------------> Width
         #           Wmin  Wmax

         AIL.MmeasSetScore(MeasMarker1, AIL.M_STRIPE_WIDTH_SCORE,
                                    self.WIDTH_APPROXIMATION - self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    AIL.M_DEFAULT,
                                    AIL.M_PIXEL,
                                    AIL.M_DEFAULT)

         # Set the same settings for the second marker.
         AIL.MmeasSetMarker(MeasMarker2, AIL.M_EDGEVALUE_MIN, self.MIN_EDGE_VALUE, AIL.M_NULL)

         AIL.MmeasSetScore(MeasMarker2, AIL.M_STRENGTH_SCORE,
                                    0.0,
                                    0.0,
                                    AIL.M_MAX_POSSIBLE_VALUE,
                                    AIL.M_MAX_POSSIBLE_VALUE,
                                    AIL.M_DEFAULT,
                                    AIL.M_DEFAULT,
                                    AIL.M_DEFAULT)

         AIL.MmeasSetScore(MeasMarker2, AIL.M_STRIPE_WIDTH_SCORE,
                                    self.WIDTH_APPROXIMATION - self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    self.WIDTH_APPROXIMATION + self.WIDTH_VARIATION,
                                    AIL.M_DEFAULT,
                                    AIL.M_PIXEL,
                                    AIL.M_DEFAULT)

         # Find and measure the position and width of the board.
         AIL.MmeasFindMarker(AIL.M_DEFAULT, ailImage.Id, MeasMarker1, AIL.M_STRIPE_WIDTH+AIL.M_POSITION)
         AIL.MmeasFindMarker(AIL.M_DEFAULT, ailImage.Id, MeasMarker2, AIL.M_STRIPE_WIDTH+AIL.M_POSITION)

         # Get the world width of the two markers.
         WorldDistance1 = AIL.MmeasGetResult(MeasMarker1, AIL.M_STRIPE_WIDTH, None, AIL.M_NULL)
         WorldDistance2 = AIL.MmeasGetResult(MeasMarker2, AIL.M_STRIPE_WIDTH, None, AIL.M_NULL)

         # Get the pixel width of the two markers.
         AIL.MmeasSetMarker(MeasMarker1, AIL.M_RESULT_OUTPUT_UNITS, AIL.M_PIXEL, AIL.M_NULL)
         AIL.MmeasSetMarker(MeasMarker2, AIL.M_RESULT_OUTPUT_UNITS, AIL.M_PIXEL, AIL.M_NULL)
         PixelDistance1 = AIL.MmeasGetResult(MeasMarker1, AIL.M_STRIPE_WIDTH, None, AIL.M_NULL)
         PixelDistance2 = AIL.MmeasGetResult(MeasMarker2, AIL.M_STRIPE_WIDTH, None, AIL.M_NULL)

         # Get the edges position in pixel to draw the annotations.
         PosX1, PosY1 = AIL.MmeasGetResult(MeasMarker1, AIL.M_POSITION+AIL.M_EDGE_FIRST)
         PosX2, PosY2 = AIL.MmeasGetResult(MeasMarker1, AIL.M_POSITION+AIL.M_EDGE_SECOND)
         PosX3, PosY3 = AIL.MmeasGetResult(MeasMarker2, AIL.M_POSITION+AIL.M_EDGE_FIRST)
         PosX4, PosY4 = AIL.MmeasGetResult(MeasMarker2, AIL.M_POSITION+AIL.M_EDGE_SECOND)

         # Draw the measurement indicators on the image.
         Gra.Context.DefaultContext.Color = Color8.Yellow
         AIL.MmeasDraw(AIL.M_DEFAULT, MeasMarker1, overlayImage.Id, AIL.M_DRAW_WIDTH, AIL.M_DEFAULT, AIL.M_RESULT)
         AIL.MmeasDraw(AIL.M_DEFAULT, MeasMarker2, overlayImage.Id, AIL.M_DRAW_WIDTH, AIL.M_DEFAULT, AIL.M_RESULT)

         Gra.Context.DefaultContext.Backcolor = Color8.Black
         Gra.Context.DefaultContext.DrawString(overlayImage, int(PosX1[0]+0.5-40), int((PosY1[0]+0.5)+((PosY2[0] - PosY1[0])/2.0)), " Distance 1 ")
         Gra.Context.DefaultContext.DrawString(overlayImage, int(PosX3[0]+0.5-40), int((PosY3[0]+0.5)+((PosY4[0] - PosY3[0])/2.0)), " Distance 2 ")

         # Pause to show the original image and the measurement results.
         print("A distorted image grabbed with the same camera was loaded and")
         print("calibrated measurements were done to evaluate the board dimensions.\n")
         print("========================================================")
         print("                      Distance 1          Distance 2 ")
         print("--------------------------------------------------------")
         print(f" Calibrated unit:   {WorldDistance1[0]:8.2f} cm           {WorldDistance2[0]:6.2f} cm    ")
         print(f" Uncalibrated unit: {PixelDistance1[0]:8.2f} pixels       {PixelDistance2[0]:6.2f} pixels")
         print("========================================================\n")
         print("Press any key to continue.\n")
         Os.Getch()

         # Clear the display overlay.
         self._display.Overlay.Clear(Color8.Transparent)

         # Read the image of the PCB.
         ailImage.Load(self.BOARD_IMAGE_FILE)

         # Transform the image of the board.
         ailCalibration.TransformImage(ailImage, ailImage, Cal.InterpolationModes.Bilinear | Cal.InterpolationModes.OverscanClear, Cal.TransformImageFillModes.Fit)

         # show the transformed image of the board.
         print("The image was corrected to remove its distortions.")

         # Free measurement markers.
         AIL.MmeasFree(MeasMarker1)
         AIL.MmeasFree(MeasMarker2)
         ailImage.Free()
         ailCalibration.Free()
      else:
         print("Calibration generated an exception.")
         print("See User Guide to resolve the situation.\n")

   def __exit__(self, exc_type, exc_value, tb):
      self._display.Free() if self._display is not None else None
      self._graphicContext.Free() if self._graphicContext is not None else None
      self._image.Free() if self._image is not None else None
      self._binImage.Free() if self._binImage is not None else None
      self._graphicsList.Free() if self._graphicsList is not None else None
      self._system.Free() if self._system is not None else None
      self._application.Free() if self._application is not None else None

   # Draw an information of the grid.
   def DrawGridInfo(self, AilGraList, InfoTag, Value, LineOffsetY, Units):
      Info = f"{InfoTag}: {Value:.3g} {Units}"
      Gra.Context.DefaultContext.DrawString(AilGraList, 0 ,LineOffsetY * self.LINE_HEIGHT, Info)

if __name__ == "__main__":
   try:
      with MCalExample() as example:
         example.Run()

   except AIOLException as exception:
      print("Encountered an exception during the example.")
      print(f"The function {exception.Function} threw the following exception:")
      print(f"   {exception.Message}\n")
      print("Press any key to exit. ")
      Os.Getch()

```
