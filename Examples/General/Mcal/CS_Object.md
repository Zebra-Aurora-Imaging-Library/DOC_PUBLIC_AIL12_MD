---
title: "Mcal"
description: "This example demonstrates the usage of the Calibration module."
ms.language: "C# Object"
---

# Mcal

> This example demonstrates the usage of the Calibration module.

**Language:** C# Object

**Functions used:** `MappAlloc`, `MappFree`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `McalAlloc`, `McalAssociate`, `McalControl`, `McalDraw`, `McalFree`, `McalGetCoordinateSystem`, `McalGrid`, `McalInquire`, `McalSetCoordinateSystem`, `McalTransformImage`, `McalUniform`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MgraText`, `MmeasAllocMarker`, `MmeasDraw`, `MmeasFindMarker`, `MmeasFree`, `MmeasGetResult`, `MmeasSetMarker`, `MmeasSetScore`, `MmetAddFeature`, `MmetAlloc`, `MmetAllocResult`, `MmetCalculate`, `MmetDraw`, `MmetFree`, `MmetGetResult`, `MmetSetRegion`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Machining, Applications, Measuring, Modules, Buffer, Display, Graphics, Measurement, Metrology, Calibration, What's New, Older

```csharp
﻿///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MCal.cs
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

using System;
using System.Collections.Generic;
using Zebra.AuroraImagingObjectLibrary;
using Zebra.AuroraImagingLibrary;
using System.Text;
using static Zebra.AuroraImagingObjectLibrary.Sys;
using System.IO;

namespace McalExample
    {
    class McalExample : IDisposable
        {
        // Grid offset specifications.
        private const double GRID_OFFSET_X = 0.0;
        private const double GRID_OFFSET_Y = 0.0;
        private const double GRID_OFFSET_Z = 0.0;

        //****************************************************************************
        // Linear interpolation example.
        //****************************************************************************

        // Source image files specification.
        private const string GRID_IMAGE_FILE = Paths.Images + "CalGrid.mim";
        private const string BOARD_IMAGE_FILE = Paths.Images + "CalBoard.mim";

        // World description of the calibration grid.
        private const int GRID_ROW_SPACING = 1;
        private const int GRID_COLUMN_SPACING = 1;
        private const int GRID_ROW_NUMBER = 18;
        private const int GRID_COLUMN_NUMBER = 25;

        // Measurement boxes specification.
        private const int MEAS_BOX_POS_X1 = 55;
        private const int MEAS_BOX_POS_Y1 = 24;
        private const int MEAS_BOX_WIDTH1 = 7;
        private const int MEAS_BOX_HEIGHT1 = 425;

        private const int MEAS_BOX_POS_X2 = 225;
        private const int MEAS_BOX_POS_Y2 = 11;
        private const int MEAS_BOX_WIDTH2 = 7;
        private const int MEAS_BOX_HEIGHT2 = 450;

        // Specification of the stripes' constraints.
        private const int WIDTH_APPROXIMATION = 410;
        private const int WIDTH_VARIATION = 25;
        private const int MIN_EDGE_VALUE = 5;

        public McalExample()
            {
            _application = new App.Application(App.AllocInitFlags.Default);
            _system = new Sys.System(_application);
            _graphicContext = new Gra.Context(_system);
            _display = new Disp.Display(_system);

            // Restore source image into image buffer.
            _image = new Buf.Image(_image_file, _system);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            _graphicsList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = _graphicsList;

            // Display the image buffer.
            _display.Select(_image);

            // Allocate a binary image buffer for fast processing.
            _binImage = new Buf.Image(_system, 1, _image.SizeX, _image.SizeY, Buf.AllocType.Unsigned1, Buf.AllocAttributes.Proc);
            }
        public void LinearInterpolationCalibration()
            {
            // Clear the display
            _display.Overlay.Clear(Color8.Transparent);

            // Restore source image into an automatically allocated image buffer.
            var ailImage = new Buf.Image(GRID_IMAGE_FILE, _system);

            // Display the image buffer.
            _display.Select(ailImage);

            // Prepare for overlay annotation.
            Buf.Image overlayImage = _display.Overlay.Image;

            Console.WriteLine();
            Console.WriteLine("LINEAR INTERPOLATION CALIBRATION:");
            Console.WriteLine("---------------------------------");
            Console.WriteLine();
            Console.WriteLine("The displayed grid has been grabbed with a high distortion");
            Console.WriteLine("camera and will be used to calibrate the camera.");
            Console.WriteLine("Press any key to continue.");
            Console.WriteLine();
            Console.ReadKey(true);

            // Allocate a camera calibration context.
            var ailCalibration = new Cal.LinearCalibration(_system);
            ailCalibration.CalibrateFromGrid(ailImage, GRID_OFFSET_X, GRID_OFFSET_Y, GRID_OFFSET_Z, GRID_ROW_NUMBER, GRID_COLUMN_NUMBER, GRID_ROW_SPACING, GRID_COLUMN_SPACING);

            Cal.CalibrationStatus calibrationStatus = ailCalibration.CalibrationStatus;
            if (calibrationStatus == Cal.CalibrationStatus.Calibrated)
                {
                // Perform a first image transformation with the calibration grid.
                ailCalibration.TransformImage(ailImage, ailImage, Cal.InterpolationModes.Bilinear | Cal.InterpolationModes.OverscanClear, Cal.TransformImageFillModes.Fit);

                // Pause to show the corrected image of the grid.
                Console.WriteLine("The camera has been calibrated and the image of the grid");
                Console.WriteLine("has been transformed to remove its distortions.");
                Console.WriteLine("Press any key to continue.");
                Console.WriteLine();
                Console.ReadKey(true);

                // Read the image of the board and associate the calibration to the image.
                ailImage.Load(BOARD_IMAGE_FILE);
                ailCalibration.AssociateTo(ailImage);

                //Measurement part will be done in Classic AIL until it has been translated
                // Allocate the measurement markers.
                AIL_ID MeasMarker1 = AIL.M_NULL;       // Measurement marker identifier.
                AIL_ID MeasMarker2 = AIL.M_NULL;       // Measurement marker identifier.
                double WorldDistance1 = 0.0;
                double WorldDistance2 = 0.0;
                double PixelDistance1 = 0.0;
                double PixelDistance2 = 0.0;
                double PosX1 = 0.0;
                double PosY1 = 0.0;
                double PosX2 = 0.0;
                double PosY2 = 0.0;
                double PosX3 = 0.0;
                double PosY3 = 0.0;
                double PosX4 = 0.0;
                double PosY4 = 0.0;

                AIL.MmeasAllocMarker(_system.Id, AIL.M_STRIPE, AIL.M_DEFAULT, ref MeasMarker1);
                AIL.MmeasAllocMarker(_system.Id, AIL.M_STRIPE, AIL.M_DEFAULT, ref MeasMarker2);

                // Set the markers' measurement search region.
                AIL.MmeasSetMarker(MeasMarker1, AIL.M_BOX_ORIGIN, MEAS_BOX_POS_X1, MEAS_BOX_POS_Y1);
                AIL.MmeasSetMarker(MeasMarker1, AIL.M_BOX_SIZE, MEAS_BOX_WIDTH1, MEAS_BOX_HEIGHT1);
                AIL.MmeasSetMarker(MeasMarker2, AIL.M_BOX_ORIGIN, MEAS_BOX_POS_X2, MEAS_BOX_POS_Y2);
                AIL.MmeasSetMarker(MeasMarker2, AIL.M_BOX_SIZE, MEAS_BOX_WIDTH2, MEAS_BOX_HEIGHT2);

                // Set markers' orientation.
                AIL.MmeasSetMarker(MeasMarker1, AIL.M_ORIENTATION, AIL.M_HORIZONTAL, AIL.M_NULL);
                AIL.MmeasSetMarker(MeasMarker2, AIL.M_ORIENTATION, AIL.M_HORIZONTAL, AIL.M_NULL);

                // Set markers' settings to locate the largest stripe within the range
                // [WIDTH_APPROXIMATION - WIDTH_VARIATION,
                //  WIDTH_APPROXIMATION + WIDTH_VARIATION],
                // and with an edge strength over MIN_EDGE_VALUE.
                AIL.MmeasSetMarker(MeasMarker1, AIL.M_EDGEVALUE_MIN, MIN_EDGE_VALUE, AIL.M_NULL);

                // Remove the default strength characteristic score mapping.
                AIL.MmeasSetScore(MeasMarker1, AIL.M_STRENGTH_SCORE,
                                           0.0,
                                           0.0,
                                           AIL.M_MAX_POSSIBLE_VALUE,
                                           AIL.M_MAX_POSSIBLE_VALUE,
                                           AIL.M_DEFAULT,
                                           AIL.M_DEFAULT,
                                           AIL.M_DEFAULT);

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
                //
                AIL.MmeasSetScore(MeasMarker1, AIL.M_STRIPE_WIDTH_SCORE,
                                           WIDTH_APPROXIMATION - WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           AIL.M_DEFAULT,
                                           AIL.M_PIXEL,
                                           AIL.M_DEFAULT);

                // Set the same settings for the second marker.
                AIL.MmeasSetMarker(MeasMarker2, AIL.M_EDGEVALUE_MIN, MIN_EDGE_VALUE, AIL.M_NULL);

                AIL.MmeasSetScore(MeasMarker2, AIL.M_STRENGTH_SCORE,
                                           0.0,
                                           0.0,
                                           AIL.M_MAX_POSSIBLE_VALUE,
                                           AIL.M_MAX_POSSIBLE_VALUE,
                                           AIL.M_DEFAULT,
                                           AIL.M_DEFAULT,
                                           AIL.M_DEFAULT);

                AIL.MmeasSetScore(MeasMarker2, AIL.M_STRIPE_WIDTH_SCORE,
                                           WIDTH_APPROXIMATION - WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           WIDTH_APPROXIMATION + WIDTH_VARIATION,
                                           AIL.M_DEFAULT,
                                           AIL.M_PIXEL,
                                           AIL.M_DEFAULT);

                // Find and measure the position and width of the board.
                AIL.MmeasFindMarker(AIL.M_DEFAULT, ailImage.Id, MeasMarker1, AIL.M_STRIPE_WIDTH + AIL.M_POSITION);
                AIL.MmeasFindMarker(AIL.M_DEFAULT, ailImage.Id, MeasMarker2, AIL.M_STRIPE_WIDTH + AIL.M_POSITION);

                // Get the world width of the two markers.
                AIL.MmeasGetResult(MeasMarker1, AIL.M_STRIPE_WIDTH, ref WorldDistance1);
                AIL.MmeasGetResult(MeasMarker2, AIL.M_STRIPE_WIDTH, ref WorldDistance2);

                // Get the pixel width of the two markers.
                AIL.MmeasSetMarker(MeasMarker1, AIL.M_RESULT_OUTPUT_UNITS, AIL.M_PIXEL, AIL.M_NULL);
                AIL.MmeasSetMarker(MeasMarker2, AIL.M_RESULT_OUTPUT_UNITS, AIL.M_PIXEL, AIL.M_NULL);
                AIL.MmeasGetResult(MeasMarker1, AIL.M_STRIPE_WIDTH, ref PixelDistance1);
                AIL.MmeasGetResult(MeasMarker2, AIL.M_STRIPE_WIDTH, ref PixelDistance2);

                // Get the edges position in pixel to draw the annotations.
                AIL.MmeasGetResult(MeasMarker1, AIL.M_POSITION + AIL.M_EDGE_FIRST, ref PosX1, ref PosY1);
                AIL.MmeasGetResult(MeasMarker1, AIL.M_POSITION + AIL.M_EDGE_SECOND, ref PosX2, ref PosY2);
                AIL.MmeasGetResult(MeasMarker2, AIL.M_POSITION + AIL.M_EDGE_FIRST, ref PosX3, ref PosY3);
                AIL.MmeasGetResult(MeasMarker2, AIL.M_POSITION + AIL.M_EDGE_SECOND, ref PosX4, ref PosY4);

                // Draw the measurement indicators on the image.
                Gra.Context.DefaultContext.Color = Color8.Yellow;
                AIL.MmeasDraw(AIL.M_DEFAULT, MeasMarker1, overlayImage.Id, AIL.M_DRAW_WIDTH, AIL.M_DEFAULT, AIL.M_RESULT);
                AIL.MmeasDraw(AIL.M_DEFAULT, MeasMarker2, overlayImage.Id, AIL.M_DRAW_WIDTH, AIL.M_DEFAULT, AIL.M_RESULT);

                Gra.Context.DefaultContext.Backcolor = Color8.Black;
                Gra.Context.DefaultContext.DrawString(overlayImage, (PosX1 + 0.5 - 40), (PosY1 + 0.5) + ((PosY2 - PosY1) / 2.0), " Distance 1 ");
                Gra.Context.DefaultContext.DrawString(overlayImage, (PosX3 + 0.5 - 40), (PosY3 + 0.5) + ((PosY4 - PosY3) / 2.0), " Distance 2 ");

                //// Pause to show the original image and the measurement results.
                Console.WriteLine("A distorted image grabbed with the same camera was loaded and");
                Console.WriteLine("calibrated measurements were done to evaluate the board dimensions.");
                Console.WriteLine();
                Console.WriteLine("========================================================");
                Console.WriteLine("                      Distance 1          Distance 2 ");
                Console.WriteLine("--------------------------------------------------------");
                Console.WriteLine(" Calibrated unit:   {0,8:0.00} cm           {1,6:0.00} cm    ", WorldDistance1, WorldDistance2);
                Console.WriteLine(" Uncalibrated unit: {0,8:0.00} pixels       {1,6:0.00} pixels", PixelDistance1, PixelDistance2);
                Console.WriteLine("========================================================");
                Console.WriteLine();
                Console.WriteLine("Press any key to continue.");
                Console.WriteLine();
                Console.ReadKey(true);

                // Clear the display overlay.
                _display.Overlay.Clear(Color8.Transparent);

                // Read the image of the PCB.
                ailImage.Load(BOARD_IMAGE_FILE);

                // Transform the image of the board.
                ailCalibration.TransformImage(ailImage, ailImage, Cal.InterpolationModes.Bilinear | Cal.InterpolationModes.OverscanClear, Cal.TransformImageFillModes.Fit);

                // show the transformed image of the board.
                Console.WriteLine("The image was corrected to remove its distortions.");

                ailCalibration.Free();
                ailImage.Free();

                // Free measurement markers.
                AIL.MmeasFree(MeasMarker1);
                AIL.MmeasFree(MeasMarker2);
                }
            }

        public void Run()
            {
            Console.Write("CALIBRATION MODULE:\n");
            Console.Write("-------------------\n\n");

            LinearInterpolationCalibration();

            // Wait for a key press.
            Console.WriteLine("Press any key to end.");
            Console.ReadKey(true);
            }

        public void Dispose()
            {
            _display?.Free();
            _graphicContext?.Free();
            _image?.Free();
            _binImage?.Free();
            _graphicsList?.Free();
            _system?.Free();
            _application?.Free();
            }

        private readonly App.Application _application;
        private readonly Sys.System _system;
        private readonly Disp.Display _display;
        private readonly Gra.Context _graphicContext;

        private Buf.Image _image;
        private Buf.Image _binImage;
        private Gra.List _graphicsList;

        const string _image_file = Paths.Images + "BoltsNutsWashers.mim";
        const long   _image_threshold_value = 26L;
        const long   _min_blob_area = 50L;
        const long   _max_blob_area = 50000L;
        const long   _min_blob_radius = 3L;
        const double _min_compacteness = 1.5;
        };

    class Program
        {
        static void Main(string[] args)
            {
            try
                {
                using (var example = new McalExample())
                    {
                    example.Run();
                    }
                }
            catch (AIOLException exception)
                {
                Console.WriteLine("Encountered an exception during the example.");
                Console.WriteLine($"The function {exception.Function} threw the following exception:");
                Console.WriteLine($"   {exception.Message}");
                Console.WriteLine();
                Console.WriteLine("Press any key to exit. ");
                Console.ReadKey(true);
                }
            }
        }
    }

```
