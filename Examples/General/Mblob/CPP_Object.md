---
title: "Mblob"
description: "This example uses the Blob module to analyze an image of some nuts and bolts."
ms.language: "C++ Object"
---

# Mblob

> This example uses the Blob module to analyze an image of some nuts and bolts.

**Language:** C++ Object

**Functions used:** `MappAlloc`, `MappFree`, `MblobAlloc`, `MblobAllocResult`, `MblobCalculate`, `MblobControl`, `MblobDraw`, `MblobFree`, `MblobGetResult`, `MblobSelect`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraFree`, `MimBinarize`, `MimClose`, `MimOpen`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Applications, Counting, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Blob Analysis, What's New, Older

```cpp
///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    Mblob.cpp
//
// Description: This program loads an image of some nuts, bolts and washers, 
//              determines the number of each of these, finds and marks
//              their center of gravity using the Blob analysis module.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////

#include <AIOL.h>
using namespace Zebra::AuroraImagingObjectLibrary;

class MblobExample
   {
   public:
      MblobExample()
         : _application(App::AllocInitFlags::Default)
         , _system(_application)
         , _display(_system)
         , _graphicContext(_system)
         {
         }

      ~MblobExample() = default;

      void Run()
         {
          // Restore source image into image buffer. 
         _image = Buf::Image(_image_file, _system);
          
         // Allocate a graphic list to hold the subpixel annotations to draw. 
         _graphicsList.Alloc(_system);

         // Associate the graphic list to the display for annotations. 
         _display.AssociatedGraphicList(_graphicsList);

         // Display the image buffer.
         _display.Select(_image);

         // Allocate a binary image buffer for fast processing. 
         _binImage.Alloc(_system, 1, _image.SizeX(), _image.SizeY(), Buf::AllocType::Unsigned1, Buf::AllocAttributes::Proc);

         // Pause to show the original image.  
         Os::Printf(AilText("\nBLOB ANALYSIS:\n"));
         Os::Printf(AilText("--------------\n\n"));
         Os::Printf(AilText("This program determines the number of bolts, nuts and washers\n"));
         Os::Printf(AilText("in the image and finds their center of gravity.\n"));
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Binarize image. 
         Im::Binarize(_image, _binImage, Im::BinarizeConditionAndThreshModes::Fixed + Im::BinarizeConditionAndThreshModes::GreaterOrEqual, _image_threshold_value, Im::Global::Null);

         // Remove small particles and then remove small holes. 
         Im::Open(_binImage, _binImage, _min_blob_radius, Im::OpenProcMode::Binary);
         Im::Close(_binImage, _binImage, _min_blob_radius, Im::CloseProcMode::Binary);

         // Allocate a context. 
         _blobContext.Alloc(_system);

         // Enable the Center Of Gravity feature calculation. 
         _blobContext.CenterOfGravityBinary(Blob::CenterOfGravity::Enable);
         
         // Allocate a blob result buffer.
         _blobResult.Alloc(_system);

         // Calculate selected features for each blob.  
         _blobContext.Calculate(_binImage, Buf::Image::NullImage(), _blobResult);

         // Exclude blobs whose area is too small.
         _blobResult.Exclude(Blob::SelectionCriterions::Area, Blob::SelectCondition::LessOrEqual, _min_blob_area);
         
         // Get the total number of selected blobs.
         auto totalBlobs = _blobResult.Number();
         Os::Printf(AilText("There are %d objects "), (int)totalBlobs);

         // Read the blob's center of gravity.

         std::vector<double> cogX, cogY;
         _blobResult.Included().CenterOfGravityXBinaries(cogX);
         _blobResult.Included().CenterOfGravityYBinaries(cogY);

         // Print the center of gravity of each blob.
         Os::Printf(AilText("and their centers of gravity are:\n"));
         for (auto n = 0; n < totalBlobs; n++)
             Os::Printf(AilText("Blob #%d: X=%5.1f, Y=%5.1f\n"), (int)n, cogX[n], cogY[n]);

         // Draw a cross at the center of gravity of each blob.  
         _graphicContext.Color(Color8::Red);
         _blobResult.Included().Draw(_graphicContext, _graphicsList, Blob::DrawOperations::CenterOfGravity);

         // Reverse what is considered to be the background so that
         // holes are seen as being blobs. 
         _blobContext.ForegroundValue(Blob::ForegroundValue::Zero);

         // Add a feature to distinguish between types of holes. Since area
         // has already been added to the context, and the processing 
         // mode has been changed, all blobs will be re-included and the area 
         // of holes will be calculated automatically.
         _blobContext.Compactness(Blob::Compactness::Enable);
         
         // Calculate selected features for each blob. 
         _blobContext.Calculate(_binImage, Buf::Image::NullImage(), _blobResult);

         // Exclude small holes and large (the area around objects) holes.
         _blobResult.Exclude(Blob::SelectionCriterions::Area, Blob::SelectCondition::OutRange, _min_blob_area, _max_blob_area);

         // Get the number of blobs with holes. 
         auto blobsWithHoles = _blobResult.Number();

         // Exclude blobs whose holes are compact (i.e. nuts).
         _blobResult.Exclude(Blob::SelectionCriterions::Compactness, Blob::SelectCondition::LessOrEqual, _min_compacteness);

         // Get the number of blobs with holes that are NOT compact. 
         auto blobsWithRoughHoles = _blobResult.Number();

         // Print results. 
         Os::Printf(AilText("\nIdentified objects:\n"));
         Os::Printf(AilText("%d bolts\n"), (int)(totalBlobs - blobsWithHoles));
         Os::Printf(AilText("%d nuts\n"), (int)(blobsWithHoles - blobsWithRoughHoles));
         Os::Printf(AilText("%d washers\n\n"), (int)(blobsWithRoughHoles));
         Os::Printf(AilText("Press any key to end.\n\n"));
         Os::Getch();
         }

   private:
      App::Application _application;
      Sys::System _system;
      Buf::Image _image;
      Buf::Image _binImage;
      Disp::Display _display;
      Gra::Context _graphicContext;
      Blob::Context _blobContext;
      Blob::Result _blobResult;
      Gra::List _graphicsList;

      const ailstring _image_file = Paths::Images + AilText("BoltsNutsWashers.mim");
      const long      _image_threshold_value = 26L;
      const long      _min_blob_area = 50L;
      const long      _max_blob_area = 50000L;
      const long      _min_blob_radius = 3L;
      const double    _min_compacteness = 1.5;
   };


int MosMain()
   {
   try
      {
      MblobExample example;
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
