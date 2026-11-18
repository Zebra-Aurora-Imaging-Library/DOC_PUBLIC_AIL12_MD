---
title: "MimLocateEvent"
description: "This program demonstrates the use of the MimLocateEvent function. The first example uses a dynamic allocation result to show that the benchmark scales well with an increasing number of events. The second example shows how to use MimLocateEvent with M_MAX_VALUE to find the maximum value of a MimMatch operation."
ms.language: "C++"
---

# MimLocateEvent

> This program demonstrates the use of the MimLocateEvent function. The first example uses a dynamic allocation result to show that the benchmark scales well with an increasing number of events. The second example shows how to use MimLocateEvent with M_MAX_VALUE to find the maximum value of a MimMatch operation.

**Language:** C++

**Functions used:** `MappAlloc`, `MappFree`, `MappTimer`, `MbufAlloc2d`, `MbufChild2d`, `MbufClear`, `MbufCopy`, `MbufFree`, `MbufInquire`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraArc`, `MgraControl`, `MgraDots`, `MgraFont`, `MgraRect`, `MgraText`, `MimAlloc`, `MimAllocResult`, `MimAugment`, `MimControl`, `MimLocateEvent`, `MimGetResult`, `MimFree`, `MimInquire`, `MimMatch`, `MimResize`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Packaging, Applications, Finding/Locating, Counting, Modules, Buffer, Display, Graphics, Image Processing, What's New, AIL 12.0

```cpp
//////////////////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename    :  MimLocateEvent.cpp
//
// Description :  This program demonstrates the use of the MimLocateEvent function.
//                The first example uses a dynamic allocation result to show that the
//                benchmark scales well with an increasing number of events.
//                The second example shows how to use MimLocateEvent with M_MAX_VALUE to
//                find the maximum value of a MimMatch operation.
// 
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
//////////////////////////////////////////////////////////////////////////////////////////
#include <AIL.h>

#define IMAGE_FILE_1    M_IMAGE_PATH AIL_TEXT("BaboonMono.mim")
#define IMAGE_FILE_2    M_IMAGE_PATH AIL_TEXT("Board.mim")

//////////////////////////////////////////////////////////////////////////////////////////
// Prototypes
//////////////////////////////////////////////////////////////////////////////////////////
void LocateSaltPepperNoiseExample(AIL_ID AilSystem, AIL_ID AilDisplay);
void LocateMaxValue(AIL_ID AilSystem, AIL_ID AilDisplay);
void FillImageWithNoise(AIL_ID Image, AIL_ID BenchImage, AIL_ID AugmentContext, AIL_INT NoisePercentile);

//////////////////////////////////////////////////////////////////////////////////////////
// Example description.                                                     
//////////////////////////////////////////////////////////////////////////////////////////
void PrintHeader()
   {
   MosPrintf(AIL_TEXT("[EXAMPLE NAME]\n")
            AIL_TEXT("MimLocateEvent\n\n")
            AIL_TEXT("[SYNOPSIS]\n")
            AIL_TEXT("This program demonstrates the use of the MimLocateEvent function.\n\n")
            AIL_TEXT("[MODULES USED]\n")
            AIL_TEXT("Modules used: application, buffer, image processing, system.\n\n"));
   }

//////////////////////////////////////////////////////////////////////////////////////////
// Main
//////////////////////////////////////////////////////////////////////////////////////////
int MosMain()
   {
   PrintHeader();

   // Allocate objects.
   AIL_UNIQUE_APP_ID    AilApplication;
   AIL_UNIQUE_SYS_ID    AilSystem;
   AIL_UNIQUE_DISP_ID   AilDisplay;

   AilApplication = MappAlloc(M_NULL, M_DEFAULT, M_UNIQUE_ID);
   AilSystem      = MsysAlloc(AilApplication, M_SYSTEM_HOST, M_DEFAULT, M_DEFAULT, M_UNIQUE_ID);
   AilDisplay     = MdispAlloc(AilSystem, M_DEFAULT, AIL_TEXT("M_DEFAULT"), M_WINDOWED, M_UNIQUE_ID);

   LocateSaltPepperNoiseExample(AilSystem, AilDisplay);

   LocateMaxValue(AilSystem, AilDisplay);

   return 0;
   }

//////////////////////////////////////////////////////////////////////////////////////////
// LocateSaltPepperNoiseExample, benchmark MimLocateEvent with different numbers of salt
// and pepper noise pixels to show how it scales.
//////////////////////////////////////////////////////////////////////////////////////////
void LocateSaltPepperNoiseExample(AIL_ID AilSystem, AIL_ID AilDisplay)
   {
   MosPrintf(AIL_TEXT("In this first example, we add an increasing number of noise pixels and\n")
             AIL_TEXT("locate them. We show that the dynamically allocated result benchmark\n")
             AIL_TEXT("scales well with the increasing number of events.\n\n"));

   MosPrintf(AIL_TEXT("Press any key to continue.\n\n"));
   MosGetch();

   const AIL_INT  AilBenchImageSizeX   = 1024;
   const AIL_INT  AilBenchImageSizeY   = 1024;

   // Restore the source image.
   AIL_UNIQUE_BUF_ID AilImage    = MbufRestore(IMAGE_FILE_1, AilSystem, M_UNIQUE_ID);

   // Allocate a benchmark image of the same type.
   AIL_INT  AilImageType   = MbufInquire(AilImage, M_TYPE, nullptr);
   AIL_UNIQUE_BUF_ID AilBenchImage  = MbufAlloc2d(AilSystem, AilBenchImageSizeX, AilBenchImageSizeY, AilImageType, M_IMAGE+M_PROC+M_DISP, M_UNIQUE_ID);

   MbufClear(AilBenchImage, 0);

   // Display benchmark source image.
   MdispSelect(AilDisplay, AilBenchImage);

   // Initialize overlay, to avoid affecting the first benchmark.
   MdispControl(AilDisplay, M_OVERLAY_CLEAR, M_DEFAULT);

   // Get overlay for drawing events.
   AIL_ID   AilOverlayId   = MdispInquire(AilDisplay, M_OVERLAY_ID, nullptr);
   MgraControl(M_DEFAULT, M_COLOR, M_COLOR_RED);

   // Allocate an augmentation context that will be used to add salt and pepper noise.
   AIL_UNIQUE_IM_ID  AilAugmentContext = MimAlloc(AilSystem, M_AUGMENTATION_CONTEXT, M_DEFAULT, M_UNIQUE_ID);
   MimControl(AilAugmentContext, M_AUG_SEED_MODE, M_RNG_INIT_VALUE);
   MimControl(AilAugmentContext, M_AUG_RNG_INIT_VALUE, 42);
   MimControl(AilAugmentContext, M_AUG_NOISE_SALT_PEPPER_OP, M_ENABLE);
   MimControl(AilAugmentContext, M_AUG_NOISE_SALT_PEPPER_OP_DENSITY_DELTA, 0);

   // Allocate a locate event result, with dynamic size allocation.
   AIL_UNIQUE_IM_ID  AilLocateEventResult = MimAllocResult(AilSystem, M_DEFAULT, M_LOCATE_EVENT_RESULT, M_UNIQUE_ID);

   MosPrintf(AIL_TEXT("The display shows the source image with increasing noise.\n"));
   MosPrintf(AIL_TEXT("Found events are displayed in red on the image.\n\n"));

   const AIL_INT  StartPercentage     = 5;
   const AIL_INT  EndPercentage       = 50;
   const AIL_INT  PercentageStep      = 5;
   const AIL_INT  BenchmarkIterations = 500;

   std::vector< AIL_INT >     NbEventVector;
   std::vector< AIL_DOUBLE >  TimeVector;

   AIL_DOUBLE  RefTime  = 0;
   for(AIL_INT NoisePercentile = StartPercentage; NoisePercentile <= EndPercentage; NoisePercentile += PercentageStep)
      {
      // Prepare image with noise.
      FillImageWithNoise(AilImage, AilBenchImage, AilAugmentContext, NoisePercentile);

      // Update display window title with noise percentage.
      AIL_STRING_STREAM  Title;
      Title << AIL_TEXT("Noise: ") << NoisePercentile << AIL_TEXT("%");
      MdispControl(AilDisplay, M_TITLE, Title.str().c_str());

      // Clear previous overlay.
      MdispControl(AilDisplay, M_OVERLAY_CLEAR, M_DEFAULT);


      // Make a first call to MimLocateEvent to load code and get the number of
      // events.
      AIL_INT  NbEvent;
      MimLocateEvent(AilBenchImage, AilLocateEventResult, M_OUT_RANGE, 3, 252);
      MimGetResult(AilLocateEventResult, M_NB_EVENT, &NbEvent);
      NbEventVector.push_back(NbEvent);

      // Get event positions to display them.
      std::vector< AIL_INT >  PosX(NbEvent);
      std::vector< AIL_INT >  PosY(NbEvent);
      MimGetResult(AilLocateEventResult, M_POSITION_X, PosX);
      MimGetResult(AilLocateEventResult, M_POSITION_Y, PosY);

      // Draw events on overlay.
      MgraDots(M_DEFAULT, AilOverlayId, NbEvent, PosX, PosY, M_DEFAULT);

      // Benchmark loop to find a more stable time.
      AIL_DOUBLE  MinTime  = AIL_DOUBLE_MAX;
      for(AIL_INT i = 0; i < BenchmarkIterations; i++)
         {
         MappTimer(M_TIMER_RESET, nullptr);
         MimLocateEvent(AilBenchImage, AilLocateEventResult, M_OUT_RANGE, 3, 252);
         AIL_DOUBLE  Time  = MappTimer(M_TIMER_READ, nullptr);
         if(Time < MinTime)
            MinTime  = Time;
         }

      TimeVector.push_back(MinTime);

      // Display processing time as text overlay on the image.
      MgraControl(M_DEFAULT, M_COLOR, M_COLOR_YELLOW);
      MgraFont(M_DEFAULT, M_FONT_DEFAULT_LARGE);
      MgraControl(M_DEFAULT, M_BACKGROUND_MODE, M_TRANSPARENT);
      AIL_STRING_STREAM  TimeText;
      TimeText << AIL_TEXT("MimLocateEvent: ") << MinTime * 1E6 << AIL_TEXT(" us");
      MgraText(M_DEFAULT, AilOverlayId, 10, 10, TimeText.str().c_str());
      MgraControl(M_DEFAULT, M_COLOR, M_COLOR_RED);

      // Keep the first time, with 5% of noise pixels as reference.
      if(NoisePercentile == StartPercentage)
         RefTime  = MinTime;

      if(NoisePercentile != EndPercentage)
         MosPrintf(AIL_TEXT("Press any key to proceed to the next noise increment.\n"));
      else
         MosPrintf(AIL_TEXT("Press any key to continue.\n"));
      MosGetch();
      }

   MosPrintf(AIL_TEXT("\nThe ratio is compared to the time for 5%% of event pixels.\n\n"));
   MosPrintf(AIL_TEXT("Percentage  NbEvent   Time (us)  Ratio\n"));
   MosPrintf(AIL_TEXT("----------  --------  ---------  -------\n"));

   for(AIL_UINT i = 0; i < NbEventVector.size(); i++)
      {
      MosPrintf(AIL_TEXT("%10d  %8d  %9.2f  %7.3f\n"), StartPercentage + i * PercentageStep, NbEventVector[i], TimeVector[i] * 1E6, TimeVector[i] / RefTime);
      }

   MosPrintf(AIL_TEXT("\nPress any key to go to the next example.\n\n"));
   MosGetch();

   // Clear the overlay.
   MdispControl(AilDisplay, M_OVERLAY_CLEAR, M_DEFAULT);
   }


//////////////////////////////////////////////////////////////////////////////////////////
// LocateMaxValue, shows how to use MimLocateEvent to locate the maximum value in an image.
//////////////////////////////////////////////////////////////////////////////////////////
void LocateMaxValue(AIL_ID AilSystem, AIL_ID AilDisplay)
   {
   MosPrintf(AIL_TEXT("In the second example, we use MimLocateEvent with M_MAX_VALUE to locate\n")
             AIL_TEXT("the best result for a MimMatch operation.\n\n"));

   AIL_STRING_STREAM  Title;
   Title << AIL_TEXT("Locate best match");
   MdispControl(AilDisplay, M_TITLE, Title.str().c_str());

   const AIL_INT  ModelStartX = 289;
   const AIL_INT  ModelStartY = 107;
   const AIL_INT  ModelSizeX  = 113;
   const AIL_INT  ModelSizeY  = 139;

   // Dimensions and type of the source image.
   AIL_INT  SrcSizeX = MbufDiskInquire(IMAGE_FILE_2, M_SIZE_X, nullptr);
   AIL_INT  SrcSizeY = MbufDiskInquire(IMAGE_FILE_2, M_SIZE_Y, nullptr);
   AIL_INT  SrcType  = MbufDiskInquire(IMAGE_FILE_2, M_TYPE, nullptr);

   // Allocate a destination buffer, the size of which depends on the source and model size.
   AIL_INT  DstSizeX = SrcSizeX - ModelSizeX + 1;
   AIL_INT  DstSizeY = SrcSizeY - ModelSizeY + 1;

   // Allocate source buffers.
   const AIL_INT  Spacing        = 5;
   const AIL_INT  ModelOffsetX   = SrcSizeX + Spacing;
   const AIL_INT  DstOffsetX     = SrcSizeX + Spacing;

   AIL_UNIQUE_BUF_ID AilDispAncestor   = MbufAlloc2d(AilSystem, SrcSizeX + Spacing + DstSizeX, SrcSizeY, SrcType, M_IMAGE+M_PROC+M_DISP, M_UNIQUE_ID);

   // Clear the display buffer, since not all of it will be written.
   MbufClear(AilDispAncestor, 0);

   // Allocate child buffers in the display buffer.
   AIL_UNIQUE_BUF_ID AilDispSrc     = MbufChild2d(AilDispAncestor, 0           , 0, SrcSizeX  , SrcSizeY  , M_UNIQUE_ID);
   AIL_UNIQUE_BUF_ID AilDispModel   = MbufChild2d(AilDispAncestor, ModelOffsetX, 0, ModelSizeX, ModelSizeY, M_UNIQUE_ID);

   // Load the source image.
   MbufLoad(IMAGE_FILE_2, AilDispSrc);

   // Allocate a child in the source that will be used to initialize the model.
   AIL_UNIQUE_BUF_ID AilModel = MbufChild2d(AilDispSrc, ModelStartX, ModelStartY, ModelSizeX, ModelSizeY, M_UNIQUE_ID);
   MbufCopy(AilModel, AilDispModel);

   // Display source image, model and destination image.
   MdispSelect(AilDisplay, AilDispAncestor);

   MgraControl(M_DEFAULT, M_LINE_THICKNESS, 3);
   MgraFont(M_DEFAULT, M_FONT_DEFAULT_MEDIUM);

   // Get source image overlay.
   AIL_ID   AilOverlayId   = MdispInquire(AilDisplay, M_OVERLAY_ID, nullptr);
   MgraControl(M_DEFAULT, M_COLOR, M_COLOR_GREEN);
   MgraText(M_DEFAULT, AilOverlayId, 0           , 0, AIL_TEXT("Source image"));
   MgraText(M_DEFAULT, AilOverlayId, ModelOffsetX, 0, AIL_TEXT("Model"));

   MosPrintf(AIL_TEXT("This section illustrates how to use MimMatch with the correlation mode to find occurrences of\n"));
   MosPrintf(AIL_TEXT("the model in the target image. Then we will locate them with MimLocateEvent.\n"));
   MosPrintf(AIL_TEXT("Press any key to continue.\n\n"));
   MosGetch();

   AIL_UNIQUE_BUF_ID AilDispDst  = MbufChild2d(AilDispAncestor, DstOffsetX  , 0, DstSizeX  , DstSizeY  , M_UNIQUE_ID);
   MbufClear(AilDispDst, 0);

   // Allocate and initialize match context.
   AIL_UNIQUE_IM_ID  AilMatchContext   = MimAlloc(AilSystem, M_MATCH_CONTEXT, M_DEFAULT, M_UNIQUE_ID);
   MimControl(AilMatchContext, M_MODEL_IMAGE, AilModel);

   // Map correlation result in the range of the source buffer.
   MimControl(AilMatchContext, M_MAX_SCORE, 255);

   AIL_UNIQUE_BUF_ID AilDst   = MbufAlloc2d(AilSystem, DstSizeX, DstSizeY, M_SIGNED+16, M_IMAGE+M_PROC, M_UNIQUE_ID);

   MimMatch(AilMatchContext, AilDispSrc, AilDst, M_DEFAULT);

   MdispControl(AilDisplay, M_OVERLAY_CLEAR, M_DEFAULT);

   MbufCopy(AilDst, AilDispDst);

   MgraText(M_DEFAULT, AilOverlayId, 0           , 0, AIL_TEXT("Source image"));
   MgraText(M_DEFAULT, AilOverlayId, DstOffsetX  , 0, AIL_TEXT("Correlation image"));

   MosPrintf(AIL_TEXT("We first generate the correlation image using MimMatch().\n"));
   MosPrintf(AIL_TEXT("Press any key to continue.\n\n"));
   MosGetch();

   // We can use MimLocateEvent, with M_LOCAL_MAX_NOT_STRICT (or M_LOCAL_MIN_NOT_STRICT)
   // to locate the peaks, depending on the mode we used. Let's search the correlation
   // result.
   MosPrintf(AIL_TEXT("We now find the best occurrence of the model (strongest peak in the correlation buffer) using\n"));
   MosPrintf(AIL_TEXT("MimLocateEvent on the correlation result, with M_MAX_VALUE condition.\n"));
   
   // First we will find the number of events.
   AIL_UNIQUE_IM_ID  AilEventResult = MimAllocResult(AilSystem, M_DEFAULT, M_LOCATE_EVENT_RESULT, M_UNIQUE_ID);
   MimLocateEvent(AilDispDst, AilEventResult, M_MAX_VALUE, 0, 0);
   AIL_INT  NbEvent  = 0;
   MimGetResult(AilEventResult, M_NB_EVENT, &NbEvent);

   std::vector< AIL_INT >  PosX(NbEvent);
   std::vector< AIL_INT >  PosY(NbEvent);
   std::vector< AIL_INT >  Value(NbEvent);
   MimGetResult(AilEventResult, M_POSITION_X, PosX);
   MimGetResult(AilEventResult, M_POSITION_Y, PosY);
   MimGetResult(AilEventResult, M_VALUE, Value);

   MgraControl(M_DEFAULT, M_COLOR, M_COLOR_RED);

   MosPrintf(AIL_TEXT("The peak found and the corresponding model position in the source are shown in\n"));
   MosPrintf(AIL_TEXT("red in the destination and source images.\n"));
   for(AIL_INT i = 0; i < NbEvent; i++)
      {
      MgraRect(M_DEFAULT, AilOverlayId, PosX[i], PosY[i], PosX[i]+ModelSizeX-1, PosY[i]+ModelSizeY-1);
      MgraArc(M_DEFAULT, AilOverlayId, DstOffsetX + PosX[i], PosY[i], 3, 3, 0, 360);
      MosPrintf(AIL_TEXT("(%d, %d) : %d\n"), PosX[i], PosY[i], Value[i]);
      }

   MosPrintf(AIL_TEXT("Press any key to end.\n\n"));
   MosGetch();
   }

//////////////////////////////////////////////////////////////////////////////////////////
// Resize image and add salt and pepper noise to a percentage of pixels.
//////////////////////////////////////////////////////////////////////////////////////////
void FillImageWithNoise(AIL_ID Image, AIL_ID BenchImage, AIL_ID AugmentContext, AIL_INT NoisePercentile)
   {
   MimResize(Image, BenchImage, M_FILL_DESTINATION, M_FILL_DESTINATION, M_BILINEAR);

   MimControl(AugmentContext, M_AUG_NOISE_SALT_PEPPER_OP_DENSITY, NoisePercentile / 100.0);

   MimAugment(AugmentContext, BenchImage, BenchImage, M_DEFAULT, M_DEFAULT);
   }

```
