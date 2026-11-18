---
title: "MimLocateEvent"
description: "This program demonstrates the use of the MimLocateEvent function. The first example uses a dynamic allocation result to show that the benchmark scales well with an increasing number of events. The second example shows how to use MimLocateEvent with M_MAX_VALUE to find the maximum value of a MimMatch operation."
ms.language: "C#"
---

# MimLocateEvent

> This program demonstrates the use of the MimLocateEvent function. The first example uses a dynamic allocation result to show that the benchmark scales well with an increasing number of events. The second example shows how to use MimLocateEvent with M_MAX_VALUE to find the maximum value of a MimMatch operation.

**Language:** C#

**Functions used:** `MappAlloc`, `MappFree`, `MappTimer`, `MbufAlloc2d`, `MbufChild2d`, `MbufClear`, `MbufCopy`, `MbufFree`, `MbufInquire`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraArc`, `MgraControl`, `MgraDots`, `MgraFont`, `MgraRect`, `MgraText`, `MimAlloc`, `MimAllocResult`, `MimAugment`, `MimControl`, `MimLocateEvent`, `MimGetResult`, `MimFree`, `MimInquire`, `MimMatch`, `MimResize`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Packaging, Applications, Finding/Locating, Counting, Modules, Buffer, Display, Graphics, Image Processing, What's New, AIL 12.0

```csharp
﻿///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename    :  MimLocateEvent.cs
//
// Description :  This program demonstrates the use of the MimLocateEvent function.
//                The first example uses a dynamic allocation result and shows that it
//                scales well with an increasing number of events.
//                The second example shows how to use MimLocateEvent with M_MAX_VALUE to
//                find the maximum value of a MimMatch operation.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////


using System;
using System.Collections.Generic;

using Zebra.AuroraImagingLibrary;

namespace MimLocateEvent
{
    class Program
    {
        private const string IMAGE_FILE_1 = AIL.M_IMAGE_PATH + "BaboonMono.mim";
        private const string IMAGE_FILE_2 = AIL.M_IMAGE_PATH + "Board.mim";

        static int Main(string[] args)
        {
            PrintHeader();

            // Allocate objects.
            AIL_ID AilApplication = AIL.M_NULL;
            AIL_ID AilSystem      = AIL.M_NULL;
            AIL_ID AilDisplay     = AIL.M_NULL;

            AIL.MappAlloc(AIL.M_NULL, AIL.M_DEFAULT, ref AilApplication);
            AIL.MsysAlloc(AIL.M_DEFAULT, AIL.M_SYSTEM_HOST, AIL.M_DEFAULT, AIL.M_DEFAULT, ref AilSystem);
            AIL.MdispAlloc(AilSystem, AIL.M_DEFAULT, "M_DEFAULT", AIL.M_WINDOWED, ref AilDisplay);

            LocateSaltPepperNoiseExample(AilSystem, AilDisplay);

            LocateMaxValue(AilSystem, AilDisplay);

            AIL.MdispFree(AilDisplay);
            AIL.MsysFree(AilSystem);
            AIL.MappFree(AilApplication);

            return 0;
        }

        // ///////////////////////////////////////////////////////////////////////////
        // Example description.
        // ///////////////////////////////////////////////////////////////////////////
        static void PrintHeader()
        {
            Console.WriteLine("[EXAMPLE NAME]");
            Console.WriteLine("MimLocateEvent");
            Console.WriteLine();
            Console.WriteLine("[SYNOPSIS]");
            Console.WriteLine("This program demonstrates the use of the MimLocateEvent function.");
            Console.WriteLine();
            Console.WriteLine("[MODULES USED]");
            Console.WriteLine("Modules used: application, buffer, image processing, system.");
            Console.WriteLine();
        }

        // ///////////////////////////////////////////////////////////////////////////
        // LocateSaltPepperNoiseExample, benchmark MimLocateEvent with different numbers
        // of salt and pepper noise pixels to show how it scales.
        // ///////////////////////////////////////////////////////////////////////////
        static void LocateSaltPepperNoiseExample(AIL_ID AilSystem, AIL_ID AilDisplay)
        {
            Console.WriteLine("In this first example, we add an increasing number of noise pixels and");
            Console.WriteLine("locate them. We show that the dynamically allocated result benchmark");
            Console.WriteLine("scales well with the increasing number of events.");
            Console.WriteLine();
            Console.WriteLine("Press any key to continue.");
            Console.WriteLine();
            Console.ReadKey(true);

            AIL_INT AilBenchImageSizeX = 1024;
            AIL_INT AilBenchImageSizeY = 1024;

            // Restore the source image.
            AIL_ID AilImage = AIL.M_NULL;
            AIL.MbufRestore(IMAGE_FILE_1, AilSystem, ref AilImage);

            // Allocate a benchmark image of the same type.
            AIL_INT AilImageType = 0;
            AIL.MbufInquire(AilImage, AIL.M_TYPE, ref AilImageType);
            AIL_ID AilBenchImage = AIL.M_NULL;
            AIL.MbufAlloc2d(AilSystem, AilBenchImageSizeX, AilBenchImageSizeY, AilImageType,
                            AIL.M_IMAGE + AIL.M_PROC + AIL.M_DISP, ref AilBenchImage);

            AIL.MbufClear(AilBenchImage, 0);

            // Display benchmark source image.
            AIL.MdispSelect(AilDisplay, AilBenchImage);

            // Initialize overlay, to avoid affecting the first benchmark.
            AIL.MdispControl(AilDisplay, AIL.M_OVERLAY_CLEAR, AIL.M_DEFAULT);

            // Get overlay for drawing events.
            AIL_ID AilOverlayId = AIL.M_NULL;
            AIL.MdispInquire(AilDisplay, AIL.M_OVERLAY_ID, ref AilOverlayId);
            AIL.MgraControl(AIL.M_DEFAULT, AIL.M_COLOR, AIL.M_COLOR_RED);

            // Allocate an augmentation context that will be used to add salt and pepper noise.
            AIL_ID AilAugmentContext = AIL.M_NULL;
            AIL.MimAlloc(AilSystem, AIL.M_AUGMENTATION_CONTEXT, AIL.M_DEFAULT, ref AilAugmentContext);
            AIL.MimControl(AilAugmentContext, AIL.M_AUG_SEED_MODE, AIL.M_RNG_INIT_VALUE);
            AIL.MimControl(AilAugmentContext, AIL.M_AUG_RNG_INIT_VALUE, 42);
            AIL.MimControl(AilAugmentContext, AIL.M_AUG_NOISE_SALT_PEPPER_OP, AIL.M_ENABLE);
            AIL.MimControl(AilAugmentContext, AIL.M_AUG_NOISE_SALT_PEPPER_OP_DENSITY_DELTA, 0);

            // Allocate a locate event result, with dynamic size allocation.
            AIL_ID AilLocateEventResult = AIL.M_NULL;
            AIL.MimAllocResult(AilSystem, AIL.M_DEFAULT, AIL.M_LOCATE_EVENT_RESULT, ref AilLocateEventResult);

            Console.WriteLine("The display shows the source image with increasing noise.");
            Console.WriteLine("Found events are displayed in red on the image.");
            Console.WriteLine();

            AIL_INT StartPercentage     = 5;
            AIL_INT EndPercentage       = 50;
            AIL_INT PercentageStep      = 5;
            AIL_INT BenchmarkIterations = 500;

            List<AIL_INT>   NbEventList = new List<AIL_INT>();
            List<double>    TimeList    = new List<double>();

            double  RefTime = 0.0;

            for (AIL_INT NoisePercentile = StartPercentage; NoisePercentile <= EndPercentage; NoisePercentile += PercentageStep)
            {
                // Prepare image with noise.
                FillImageWithNoise(AilImage, AilBenchImage, AilAugmentContext, NoisePercentile);

                // Update display window title with noise percentage.
                AIL.MdispControl(AilDisplay, AIL.M_TITLE, $"Noise: {NoisePercentile}%");

                // Clear previous overlay.
                AIL.MdispControl(AilDisplay, AIL.M_OVERLAY_CLEAR, AIL.M_DEFAULT);

                // Make a first call to MimLocateEvent to load code and get the number of events.
                AIL_INT NbEvent = 0;
                AIL.MimLocateEvent(AilBenchImage, AilLocateEventResult, AIL.M_OUT_RANGE, 3, 252);
                AIL.MimGetResult(AilLocateEventResult, AIL.M_NB_EVENT + AIL.M_TYPE_AIL_INT, ref NbEvent);
                NbEventList.Add(NbEvent);

                // Get event positions to display them.
                AIL_INT[] PosX = new AIL_INT[NbEvent];
                AIL_INT[] PosY = new AIL_INT[NbEvent];
                AIL.MimGetResult(AilLocateEventResult, AIL.M_POSITION_X + AIL.M_TYPE_AIL_INT, PosX);
                AIL.MimGetResult(AilLocateEventResult, AIL.M_POSITION_Y + AIL.M_TYPE_AIL_INT, PosY);

                // Draw events on overlay.
                AIL.MgraDots(AIL.M_DEFAULT, AilOverlayId, NbEvent, PosX, PosY, AIL.M_DEFAULT);

                // Benchmark loop to find a more stable time.
                double  MinTime   = double.MaxValue;
                double  TimerRead = 0.0;
                for (AIL_INT i = 0; i < BenchmarkIterations; i++)
                {
                    AIL.MappTimer(AIL.M_DEFAULT, AIL.M_TIMER_RESET, ref TimerRead);
                    AIL.MimLocateEvent(AilBenchImage, AilLocateEventResult, AIL.M_OUT_RANGE, 3, 252);
                    AIL.MappTimer(AIL.M_DEFAULT, AIL.M_TIMER_READ, ref TimerRead);
                    if (TimerRead < MinTime)
                        {
                        MinTime = TimerRead;
                        }
                }

                TimeList.Add(MinTime);

                // Display processing time as text overlay on the image.
                AIL.MgraControl(AIL.M_DEFAULT, AIL.M_COLOR, AIL.M_COLOR_YELLOW);
                AIL.MgraFont(AIL.M_DEFAULT, AIL.M_FONT_DEFAULT_LARGE);
                AIL.MgraControl(AIL.M_DEFAULT, AIL.M_BACKGROUND_MODE, AIL.M_TRANSPARENT);
                AIL.MgraText(AIL.M_DEFAULT, AilOverlayId, 10, 10,
                             $"MimLocateEvent: {MinTime * 1E6:F2} us");
                AIL.MgraControl(AIL.M_DEFAULT, AIL.M_COLOR, AIL.M_COLOR_RED);

                // Keep the first time, with 5% of noise pixels as reference.
                if (NoisePercentile == StartPercentage)
                    {
                    RefTime = MinTime;
                    }

                if (NoisePercentile != EndPercentage)
                    Console.WriteLine("Press any key to proceed to the next noise increment.");
                else
                    Console.WriteLine("Press any key to continue.");
                Console.ReadKey(true);
            }

            Console.WriteLine();
            Console.WriteLine("The ratio is compared to the time for 5% of event pixels.");
            Console.WriteLine();
            Console.WriteLine("Percentage  NbEvent   Time (us)  Ratio");
            Console.WriteLine("----------  --------  ---------  -------");

            for (int i = 0; i < NbEventList.Count; i++)
            {
                Console.WriteLine($"{StartPercentage + i * PercentageStep,10}  {NbEventList[i],8}  {TimeList[i] * 1E6,9:F2}  {TimeList[i] / RefTime,7:F3}");
            }

            Console.WriteLine();
            Console.WriteLine("Press any key to go to the next example.");
            Console.WriteLine();
            Console.ReadKey(true);

            // Clear the overlay.
            AIL.MdispControl(AilDisplay, AIL.M_OVERLAY_CLEAR, AIL.M_DEFAULT);

            // Free allocations.
            AIL.MimFree(AilLocateEventResult);
            AIL.MimFree(AilAugmentContext);
            AIL.MbufFree(AilBenchImage);
            AIL.MbufFree(AilImage);
        }

        // ///////////////////////////////////////////////////////////////////////////
        // LocateMaxValue, shows how to use MimLocateEvent to locate the maximum value
        // in a correlation image.
        // ///////////////////////////////////////////////////////////////////////////
        static void LocateMaxValue(AIL_ID AilSystem, AIL_ID AilDisplay)
        {
            Console.WriteLine("In the second example, we use MimLocateEvent with M_MAX_VALUE to locate");
            Console.WriteLine("the best result for a MimMatch operation.");
            Console.WriteLine();

            AIL.MdispControl(AilDisplay, AIL.M_TITLE, "Locate best match");

            AIL_INT ModelStartX = 289;
            AIL_INT ModelStartY = 107;
            AIL_INT ModelSizeX  = 113;
            AIL_INT ModelSizeY  = 139;

            // Dimensions and type of the source image.
            AIL_INT SrcSizeX = 0;
            AIL_INT SrcSizeY = 0;
            AIL_INT SrcType  = 0;
            AIL.MbufDiskInquire(IMAGE_FILE_2, AIL.M_SIZE_X, ref SrcSizeX);
            AIL.MbufDiskInquire(IMAGE_FILE_2, AIL.M_SIZE_Y, ref SrcSizeY);
            AIL.MbufDiskInquire(IMAGE_FILE_2, AIL.M_TYPE,   ref SrcType);

            // Allocate a destination buffer; its size depends on source and model size.
            AIL_INT DstSizeX = SrcSizeX - ModelSizeX + 1;
            AIL_INT DstSizeY = SrcSizeY - ModelSizeY + 1;

            // Layout offsets.
            AIL_INT Spacing      = 5;
            AIL_INT ModelOffsetX = SrcSizeX + Spacing;
            AIL_INT DstOffsetX   = SrcSizeX + Spacing;

            // Allocate ancestor display buffer.
            AIL_ID AilDispAncestor = AIL.M_NULL;
            AIL.MbufAlloc2d(AilSystem, SrcSizeX + Spacing + DstSizeX, SrcSizeY, SrcType,
                            AIL.M_IMAGE + AIL.M_PROC + AIL.M_DISP, ref AilDispAncestor);

            // Clear the display buffer, since not all of it will be written.
            AIL.MbufClear(AilDispAncestor, 0);

            // Allocate child buffers in the display buffer.
            AIL_ID AilDispSrc   = AIL.M_NULL;
            AIL_ID AilDispModel = AIL.M_NULL;
            AIL.MbufChild2d(AilDispAncestor, 0,            0, SrcSizeX,   SrcSizeY,   ref AilDispSrc);
            AIL.MbufChild2d(AilDispAncestor, ModelOffsetX, 0, ModelSizeX, ModelSizeY, ref AilDispModel);

            // Load the source image.
            AIL.MbufLoad(IMAGE_FILE_2, AilDispSrc);

            // Allocate a child in the source to initialize the model.
            AIL_ID AilModel = AIL.M_NULL;
            AIL.MbufChild2d(AilDispSrc, ModelStartX, ModelStartY, ModelSizeX, ModelSizeY, ref AilModel);
            AIL.MbufCopy(AilModel, AilDispModel);

            // Display source image, model and destination image.
            AIL.MdispSelect(AilDisplay, AilDispAncestor);

            AIL.MgraControl(AIL.M_DEFAULT, AIL.M_LINE_THICKNESS, 3);
            AIL.MgraFont(AIL.M_DEFAULT, AIL.M_FONT_DEFAULT_MEDIUM);

            // Get overlay and add labels.
            AIL_ID AilOverlayId = AIL.M_NULL;
            AIL.MdispInquire(AilDisplay, AIL.M_OVERLAY_ID, ref AilOverlayId);
            AIL.MgraControl(AIL.M_DEFAULT, AIL.M_COLOR, AIL.M_COLOR_GREEN);
            AIL.MgraText(AIL.M_DEFAULT, AilOverlayId, 0,            0, "Source image");
            AIL.MgraText(AIL.M_DEFAULT, AilOverlayId, ModelOffsetX, 0, "Model");

            Console.WriteLine("This section illustrates how to use MimMatch with the correlation mode to find occurrences of");
            Console.WriteLine("the model in the target image. Then we will locate them with MimLocateEvent.");
            Console.WriteLine("Press any key to continue.");
            Console.WriteLine();
            Console.ReadKey(true);

            // Allocate destination child buffer and clear it.
            AIL_ID AilDispDst = AIL.M_NULL;
            AIL.MbufChild2d(AilDispAncestor, DstOffsetX, 0, DstSizeX, DstSizeY, ref AilDispDst);
            AIL.MbufClear(AilDispDst, 0);

            // Allocate and initialize match context.
            AIL_ID AilMatchContext = AIL.M_NULL;
            AIL.MimAlloc(AilSystem, AIL.M_MATCH_CONTEXT, AIL.M_DEFAULT, ref AilMatchContext);
            AIL.MimControl(AilMatchContext, AIL.M_MODEL_IMAGE, AilModel);

            // Map correlation result in the range of the source buffer.
            AIL.MimControl(AilMatchContext, AIL.M_MAX_SCORE, 255);

            AIL_ID AilDst = AIL.M_NULL;
            AIL.MbufAlloc2d(AilSystem, DstSizeX, DstSizeY, AIL.M_SIGNED + 16,
                            AIL.M_IMAGE + AIL.M_PROC, ref AilDst);

            AIL.MimMatch(AilMatchContext, AilDispSrc, AilDst, AIL.M_DEFAULT);

            AIL.MdispControl(AilDisplay, AIL.M_OVERLAY_CLEAR, AIL.M_DEFAULT);

            AIL.MbufCopy(AilDst, AilDispDst);

            AIL.MgraText(AIL.M_DEFAULT, AilOverlayId, 0,          0, "Source image");
            AIL.MgraText(AIL.M_DEFAULT, AilOverlayId, DstOffsetX, 0, "Correlation image");

            Console.WriteLine("We first generate the correlation image using MimMatch().");
            Console.WriteLine("Press any key to continue.");
            Console.WriteLine();
            Console.ReadKey(true);

            // We can use MimLocateEvent with M_MAX_VALUE to locate the strongest peaks
            // in the correlation result.
            Console.WriteLine("We now find the best occurrence of the model (strongest peak in the correlation buffer) using");
            Console.WriteLine("MimLocateEvent on the correlation result, with M_MAX_VALUE condition.");

            // Allocate result and locate events.
            AIL_ID AilEventResult = AIL.M_NULL;
            AIL.MimAllocResult(AilSystem, AIL.M_DEFAULT, AIL.M_LOCATE_EVENT_RESULT, ref AilEventResult);
            AIL.MimLocateEvent(AilDispDst, AilEventResult, AIL.M_MAX_VALUE, 0, 0);

            AIL_INT NbEvent = 0;
            AIL.MimGetResult(AilEventResult, AIL.M_NB_EVENT + AIL.M_TYPE_AIL_INT, ref NbEvent);

            AIL_INT[] PosX  = new AIL_INT[NbEvent];
            AIL_INT[] PosY  = new AIL_INT[NbEvent];
            AIL_INT[] Value = new AIL_INT[NbEvent];
            AIL.MimGetResult(AilEventResult, AIL.M_POSITION_X + AIL.M_TYPE_AIL_INT, PosX);
            AIL.MimGetResult(AilEventResult, AIL.M_POSITION_Y + AIL.M_TYPE_AIL_INT, PosY);
            AIL.MimGetResult(AilEventResult, AIL.M_VALUE      + AIL.M_TYPE_AIL_INT, Value);

            AIL.MgraControl(AIL.M_DEFAULT, AIL.M_COLOR, AIL.M_COLOR_RED);

            Console.WriteLine("The peak found and the corresponding model position in the source are shown in");
            Console.WriteLine("red in the destination and source images.");

            for (AIL_INT i = 0; i < NbEvent; i++)
            {
                AIL.MgraRect(AIL.M_DEFAULT, AilOverlayId,
                             PosX[i], PosY[i],
                             PosX[i] + ModelSizeX - 1, PosY[i] + ModelSizeY - 1);
                AIL.MgraArc(AIL.M_DEFAULT, AilOverlayId,
                            DstOffsetX + PosX[i], PosY[i], 3, 3, 0, 360);
                Console.WriteLine($"({PosX[i]}, {PosY[i]}) : {Value[i]}");
            }

            Console.WriteLine("Press any key to end.");
            Console.WriteLine();
            Console.ReadKey(true);

            // Free allocations.
            AIL.MimFree(AilEventResult);
            AIL.MimFree(AilMatchContext);
            AIL.MbufFree(AilDst);
            AIL.MbufFree(AilDispDst);
            AIL.MbufFree(AilModel);
            AIL.MbufFree(AilDispModel);
            AIL.MbufFree(AilDispSrc);
            AIL.MbufFree(AilDispAncestor);
        }

        // ///////////////////////////////////////////////////////////////////////////
        // Resize image and add salt and pepper noise to a percentage of pixels.
        // ///////////////////////////////////////////////////////////////////////////
        static void FillImageWithNoise(AIL_ID Image, AIL_ID BenchImage, AIL_ID AugmentContext, AIL_INT NoisePercentile)
        {
            AIL.MimResize(Image, BenchImage, AIL.M_FILL_DESTINATION, AIL.M_FILL_DESTINATION, AIL.M_BILINEAR);

            AIL.MimControl(AugmentContext, AIL.M_AUG_NOISE_SALT_PEPPER_OP_DENSITY, NoisePercentile / 100.0);

            AIL.MimAugment(AugmentContext, BenchImage, BenchImage, AIL.M_DEFAULT, AIL.M_DEFAULT);
        }
    }
}

```
