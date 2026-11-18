---
title: "Mcal"
description: "This example demonstrates the usage of the Calibration module."
ms.language: "C++ Object"
---

# Mcal

> This example demonstrates the usage of the Calibration module.

**Language:** C++ Object

**Functions used:** `MappAlloc`, `MappFree`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `McalAlloc`, `McalAssociate`, `McalControl`, `McalDraw`, `McalFree`, `McalGetCoordinateSystem`, `McalGrid`, `McalInquire`, `McalSetCoordinateSystem`, `McalTransformImage`, `McalUniform`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MgraText`, `MmeasAllocMarker`, `MmeasDraw`, `MmeasFindMarker`, `MmeasFree`, `MmeasGetResult`, `MmeasSetMarker`, `MmeasSetScore`, `MmetAddFeature`, `MmetAlloc`, `MmetAllocResult`, `MmetCalculate`, `MmetDraw`, `MmetFree`, `MmetGetResult`, `MmetSetRegion`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Machining, Applications, Measuring, Modules, Buffer, Display, Graphics, Measurement, Metrology, Calibration, What's New, Older

```cpp
﻿///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MCal.cpp
//
// Description: This program uses the Calibration module to:
//              - Remove distortion and then take measurements in world units using a 2D
//                calibration.
//
//              Printable calibration grids in PDF format can be found in your
//              "Aurora Imaging Library/##/Images/" directory.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////

#include <AIOL.h>

using namespace Zebra::AuroraImagingObjectLibrary;

class McalExample
   {
   public:
      McalExample()
         : _application(App::AllocInitFlags::Default)
         , _system(_application)
         , _graContext(_system)
         , _display(_system)
         {}

      ~McalExample() = default;

      void Run()
         {
         Os::Printf(AilText("CALIBRATION MODULE:\n"));
         Os::Printf(AilText("-------------------\n\n"));

         LinearInterpolationCalibration();

         // Wait for a key press.
         Os::Printf(AilText("Press any key to end.\n"));
         Os::Getch();
         }

      // Linear interpolation example.
      void LinearInterpolationCalibration()
         {
         // Clear the display
         _display.Overlay.Clear(Color8::Transparent);

         // Restore source image into an automatically allocated image buffer.
         Buf::Image ailImage(GRID_IMAGE_FILE, _system);

         // Display the image buffer.
         _display.Select(ailImage);

         // Prepare for overlay annotation.
         Buf::Image overlayImage = _display.Overlay.Image();

         Os::Printf(AilText("\nLINEAR INTERPOLATION CALIBRATION:\n"));
         Os::Printf(AilText("---------------------------------\n\n"));
         Os::Printf(AilText("The displayed grid has been grabbed with a high distortion\n"));
         Os::Printf(AilText("camera and will be used to calibrate the camera.\n"));
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Allocate a camera calibration context.
         Cal::LinearCalibration ailCalibration(_system);
         ailCalibration.CalibrateFromGrid(ailImage, GRID_OFFSET_X, GRID_OFFSET_Y, GRID_OFFSET_Z, GRID_ROW_NUMBER, GRID_COLUMN_NUMBER, GRID_ROW_SPACING, GRID_COLUMN_SPACING);

         Cal::CalibrationStatus calibrationStatus = ailCalibration.CalibrationStatus();
         if(calibrationStatus == Cal::CalibrationStatus::Calibrated)
            {
            // Perform a first image transformation with the calibration grid.
            ailCalibration.TransformImage(ailImage, ailImage, Cal::InterpolationModes::Bilinear + Cal::InterpolationModes::OverscanClear, Cal::TransformImageFillModes::Fit);

            // Pause to show the corrected image of the grid.
            Os::Printf(AilText("The camera has been calibrated and the image of the grid\n"));
            Os::Printf(AilText("has been transformed to remove its distortions.\n"));
            Os::Printf(AilText("Press any key to continue.\n\n"));
            Os::Getch();

            // Read the image of the board and associate the calibration to the image.
            ailImage.Load(BOARD_IMAGE_FILE);
            ailCalibration.AssociateTo(ailImage);

            //Measurement part will be done in Classic AIL until it has been translated
            // Allocate the measurement markers.
            AIL_ID MeasMarker1(M_NULL);
            AIL_ID MeasMarker2(M_NULL);
            AIL_DOUBLE  WorldDistance1, WorldDistance2;
            AIL_DOUBLE  PixelDistance1, PixelDistance2;
            AIL_DOUBLE  PosX1, PosY1, PosX2, PosY2, PosX3, PosY3, PosX4, PosY4;

            MmeasAllocMarker(_system.Id(), M_STRIPE, M_DEFAULT, &MeasMarker1);
            MmeasAllocMarker(_system.Id(), M_STRIPE, M_DEFAULT, &MeasMarker2);

            // Set the markers' measurement search region.
            MmeasSetMarker(MeasMarker1, M_BOX_ORIGIN, MEAS_BOX_POS_X1, MEAS_BOX_POS_Y1);
            MmeasSetMarker(MeasMarker1, M_BOX_SIZE, MEAS_BOX_WIDTH1, MEAS_BOX_HEIGHT1);
            MmeasSetMarker(MeasMarker2, M_BOX_ORIGIN, MEAS_BOX_POS_X2, MEAS_BOX_POS_Y2);
            MmeasSetMarker(MeasMarker2, M_BOX_SIZE, MEAS_BOX_WIDTH2, MEAS_BOX_HEIGHT2);

            // Set markers' orientation.
            MmeasSetMarker(MeasMarker1, M_ORIENTATION, M_HORIZONTAL, M_NULL);
            MmeasSetMarker(MeasMarker2, M_ORIENTATION, M_HORIZONTAL, M_NULL);

            // Set markers' settings to locate the largest stripe within the range
            // [WIDTH_APPROXIMATION - WIDTH_VARIATION,
            //  WIDTH_APPROXIMATION + WIDTH_VARIATION],
            // and with an edge strength over MIN_EDGE_VALUE.
            MmeasSetMarker(MeasMarker1, M_EDGEVALUE_MIN, MIN_EDGE_VALUE, M_NULL);

            // Remove the default strength characteristic score mapping.
            MmeasSetScore(MeasMarker1, M_STRENGTH_SCORE,
               0.0,
               0.0,
               M_MAX_POSSIBLE_VALUE,
               M_MAX_POSSIBLE_VALUE,
               M_DEFAULT,
               M_DEFAULT,
               M_DEFAULT);

            // Add a width characteristic score mapping (increasing ramp)
            // to find the largest stripe within a given range.
            //
            // Width score mapping to find the largest stripe within a given
            // width range ]Wmin, Wmax]:
            //
            //    Score
            //       ^
            //       |         /|
            //       |       /  |
            //       |     /    |
            //       +---------------> Width
            //           Wmin  Wmax

            MmeasSetScore(MeasMarker1, M_STRIPE_WIDTH_SCORE,
               WIDTH_APPROXIMATION - WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               M_DEFAULT,
               M_PIXEL,
               M_DEFAULT);

            // Set the same settings for the second marker.
            MmeasSetMarker(MeasMarker2, M_EDGEVALUE_MIN, MIN_EDGE_VALUE, M_NULL);

            MmeasSetScore(MeasMarker2, M_STRENGTH_SCORE,
               0.0,
               0.0,
               M_MAX_POSSIBLE_VALUE,
               M_MAX_POSSIBLE_VALUE,
               M_DEFAULT,
               M_DEFAULT,
               M_DEFAULT);

            MmeasSetScore(MeasMarker2, M_STRIPE_WIDTH_SCORE,
               WIDTH_APPROXIMATION - WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               WIDTH_APPROXIMATION + WIDTH_VARIATION,
               M_DEFAULT,
               M_PIXEL,
               M_DEFAULT);

            // Find and measure the position and width of the board.
            MmeasFindMarker(M_DEFAULT, ailImage.Id(), MeasMarker1, M_STRIPE_WIDTH + M_POSITION);
            MmeasFindMarker(M_DEFAULT, ailImage.Id(), MeasMarker2, M_STRIPE_WIDTH + M_POSITION);

            // Get the world width of the two markers.
            MmeasGetResult(MeasMarker1, M_STRIPE_WIDTH, &WorldDistance1, M_NULL);
            MmeasGetResult(MeasMarker2, M_STRIPE_WIDTH, &WorldDistance2, M_NULL);

            // Get the pixel width of the two markers.
            MmeasSetMarker(MeasMarker1, M_RESULT_OUTPUT_UNITS, M_PIXEL, M_NULL);
            MmeasSetMarker(MeasMarker2, M_RESULT_OUTPUT_UNITS, M_PIXEL, M_NULL);
            MmeasGetResult(MeasMarker1, M_STRIPE_WIDTH, &PixelDistance1, M_NULL);
            MmeasGetResult(MeasMarker2, M_STRIPE_WIDTH, &PixelDistance2, M_NULL);

            // Get the edges position in pixel to draw the annotations.
            MmeasGetResult(MeasMarker1, M_POSITION + M_EDGE_FIRST, &PosX1, &PosY1);
            MmeasGetResult(MeasMarker1, M_POSITION + M_EDGE_SECOND, &PosX2, &PosY2);
            MmeasGetResult(MeasMarker2, M_POSITION + M_EDGE_FIRST, &PosX3, &PosY3);
            MmeasGetResult(MeasMarker2, M_POSITION + M_EDGE_SECOND, &PosX4, &PosY4);

            // Draw the measurement indicators on the image.
            Gra::Context::DefaultContext().Color(Color8::Yellow);
            MmeasDraw(M_DEFAULT, MeasMarker1, overlayImage.Id(), M_DRAW_WIDTH, M_DEFAULT, M_RESULT);
            MmeasDraw(M_DEFAULT, MeasMarker2, overlayImage.Id(), M_DRAW_WIDTH, M_DEFAULT, M_RESULT);

            Gra::Context::DefaultContext().Backcolor(Color8::Black);
            Gra::Context::DefaultContext().DrawString(overlayImage, (PosX1 + 0.5 - 40), (PosY1 + 0.5) + ((PosY2 - PosY1) / 2.0), AilText(" Distance 1 "));
            Gra::Context::DefaultContext().DrawString(overlayImage, (PosX3 + 0.5 - 40), (PosY3 + 0.5) + ((PosY4 - PosY3) / 2.0), AilText(" Distance 2 "));

            // Pause to show the original image and the measurement results.
            Os::Printf(AilText("A distorted image grabbed with the same camera was loaded and\n"));
            Os::Printf(AilText("calibrated measurements were done to evaluate the board dimensions.\n"));
            Os::Printf(AilText("\n========================================================\n"));
            Os::Printf(AilText("                      Distance 1          Distance 2 \n"));
            Os::Printf(AilText("--------------------------------------------------------\n"));
            Os::Printf(AilText(" Calibrated unit:   %8.2lf cm           %6.2lf cm    \n"), WorldDistance1, WorldDistance2);
            Os::Printf(AilText(" Uncalibrated unit: %8.2lf pixels       %6.2lf pixels\n"), PixelDistance1, PixelDistance2);
            Os::Printf(AilText("========================================================\n\n"));
            Os::Printf(AilText("Press any key to continue.\n\n"));
            Os::Getch();

            // Clear the display overlay.
            _display.Overlay.Clear(Color8::Transparent);

            // Read the image of the PCB.
            ailImage.Load(BOARD_IMAGE_FILE);

            // Transform the image of the board.
            ailCalibration.TransformImage(ailImage, ailImage, Cal::InterpolationModes::Bilinear + Cal::InterpolationModes::OverscanClear, Cal::TransformImageFillModes::Fit);

            // show the transformed image of the board.
            Os::Printf(AilText("The image was corrected to remove its distortions.\n"));

            // Free measurement markers.
            MmeasFree(MeasMarker1);
            MmeasFree(MeasMarker2);
            }
         }

   private:
      App::Application _application;
      Sys::System _system;
      Gra::Context _graContext;
      Buf::Image _imageDisp;
      Disp::Display _display;

      // Grid offset specifications.
      const double GRID_OFFSET_X = 0.0;
      const double GRID_OFFSET_Y = 0.0;
      const double GRID_OFFSET_Z = 0.0;

      //*****************************************************************************
      // Linear interpolation example.
      //*****************************************************************************
      // Source image files specification.
      const ailstring GRID_IMAGE_FILE = M_IMAGE_PATH AilText("CalGrid.mim");
      const ailstring BOARD_IMAGE_FILE = M_IMAGE_PATH AilText("CalBoard.mim");

      // World description of the calibration grid.
      const int GRID_ROW_SPACING      =     1;
      const int GRID_COLUMN_SPACING   =     1;
      const int GRID_ROW_NUMBER       =    18;
      const int GRID_COLUMN_NUMBER    =    25;

      // Measurement boxes specification.
      const AIL_INT MEAS_BOX_POS_X1   =    55;
      const AIL_INT MEAS_BOX_POS_Y1   =    24;
      const AIL_INT MEAS_BOX_WIDTH1   =     7;
      const AIL_INT MEAS_BOX_HEIGHT1  =   425;

      const AIL_INT MEAS_BOX_POS_X2   =   225;
      const AIL_INT MEAS_BOX_POS_Y2   =    11;
      const AIL_INT MEAS_BOX_WIDTH2   =     7;
      const AIL_INT MEAS_BOX_HEIGHT2  =   450;

      // Specification of the stripes' constraints.
      const double WIDTH_APPROXIMATION = 410;
      const double WIDTH_VARIATION     =  25;
      const AIL_INT MIN_EDGE_VALUE     =   5;
   };


int MosMain()
   {
   try
      {
      McalExample example;
      example.Run();
      }
   catch(const AIOLException& exception)
      {
      Os::Printf(AilText("Encountered an exception during the example.\n"));
      Os::Printf(AilText("The function %s threw the following exception:\n"), exception.Function().c_str());
      Os::Printf(AilText("   %s\n\n"), exception.Message().c_str());
      Os::Printf(AilText("Press any key to exit. \n"));
      Os::Getch();
      }
   return 0;
   }

```
