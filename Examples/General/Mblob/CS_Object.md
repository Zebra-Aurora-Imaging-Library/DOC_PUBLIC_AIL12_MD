---
title: "Mblob"
description: "This example uses the Blob module to analyze an image of some nuts and bolts."
ms.language: "C# Object"
---

# Mblob

> This example uses the Blob module to analyze an image of some nuts and bolts.

**Language:** C# Object

**Functions used:** `MappAlloc`, `MappFree`, `MblobAlloc`, `MblobAllocResult`, `MblobCalculate`, `MblobControl`, `MblobDraw`, `MblobFree`, `MblobGetResult`, `MblobSelect`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraFree`, `MimBinarize`, `MimClose`, `MimOpen`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Applications, Counting, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Blob Analysis, What's New, Older

```csharp
﻿///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    Mblob.cs
//
// Description: This program loads an image of some nuts, bolts and washers, 
//              determines the number of each of these, finds and marks
//              their center of gravity using the Blob analysis module.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////

using System;
using System.Collections.Generic;
using Zebra.AuroraImagingObjectLibrary;
using Zebra.AuroraImagingLibrary;

namespace MBlobExample
    {
    class MBlobExample : IDisposable
        {
        public MBlobExample()
            {
            _application = new App.Application(App.AllocInitFlags.Default);
            _system = new Sys.System(_application);
            _graphicContext = new Gra.Context(_system);
            _display = new Disp.Display(_system);
            }
        public void Run()
            {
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

            // Pause to show the original image.  
            Console.Write("\nBLOB ANALYSIS:\n");
            Console.Write("--------------\n\n");
            Console.Write("This program determines the number of bolts, nuts and washers\n");
            Console.Write("in the image and finds their center of gravity.\n");
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Binarize image. 
            Im.Binarize(_image, _binImage, Im.BinarizeConditionAndThreshModes.Fixed | Im.BinarizeConditionAndThreshModes.GreaterOrEqual, _image_threshold_value, Im.Global.Null);

            // Remove small particles and then remove small holes. 
            Im.Open(_binImage, _binImage, _min_blob_radius, Im.OpenProcMode.Binary);
            Im.Close(_binImage, _binImage, _min_blob_radius, Im.CloseProcMode.Binary);

            // Allocate a context. 
            _blobContext = new Blob.Context(_system);

            // Enable the Center Of Gravity feature calculation. 
            _blobContext.CenterOfGravityBinary = Blob.CenterOfGravity.Enable;

            // Allocate a blob result buffer.
            _blobResult = new Blob.Result(_system);

            // Calculate selected features for each blob. 
            _blobContext.Calculate(_binImage, Buf.Image.NullImage, _blobResult);

            // Exclude blobs whose area is too small.
            _blobResult.Exclude(Blob.SelectionCriterions.Area, Blob.SelectCondition.LessOrEqual, _min_blob_area);

            // Get the total number of selected blobs.
            long totalBlobs = _blobResult.Number;
            Console.Write($"There are {totalBlobs} objects ");

            // Read the blob's center of gravity.
            IList<double> cogX = _blobResult.Included().CenterOfGravityXBinaries;
            IList<double> cogY =_blobResult.Included().CenterOfGravityYBinaries;

           
            // Print the center of gravity of each blob.
            Console.Write("and their centers of gravity are:\n");
            for (int n = 0; n < totalBlobs; n++)
                {
                Console.Write($"Blob #{n}: X={cogX[n],5:F1}, Y={cogY[n],5:F1}\n");
                }

            // Draw a cross at the center of gravity of each blob.  
            _graphicContext.Color = Color8.Red;
            _blobResult.Included().Draw(_graphicContext, _graphicsList, Blob.DrawOperations.CenterOfGravity);

            // Reverse what is considered to be the background so that
            // holes are seen as being blobs. 
            _blobContext.ForegroundValue = Blob.ForegroundValue.Zero;

            // Add a feature to distinguish between types of holes. Since area
            // has already been added to the context, and the processing 
            // mode has been changed, all blobs will be re-included and the area 
            // of holes will be calculated automatically.
            _blobContext.Compactness = Blob.Compactness.Enable;

            // Calculate selected features for each blob. 
            _blobContext.Calculate(_binImage, Buf.Image.NullImage, _blobResult);

            // Exclude small holes and large (the area around objects) holes. 
            _blobResult.Exclude(Blob.SelectionCriterions.Area, Blob.SelectCondition.OutRange, _min_blob_area, _max_blob_area);

            // Get the number of blobs with holes. 
            long blobsWithHoles = _blobResult.Number;

            // Exclude blobs whose holes are compact (i.e. nuts). 
            _blobResult.Exclude(Blob.SelectionCriterions.Compactness, Blob.SelectCondition.LessOrEqual, _min_compacteness);

            // Get the number of blobs with holes that are NOT compact. 
            long blobsWithRoughHoles = _blobResult.Number;

            // Print results. 
            Console.Write("\nIdentified objects:\n");
            Console.Write($"{totalBlobs - blobsWithHoles} bolts\n");
            Console.Write($"{blobsWithHoles - blobsWithRoughHoles} nuts\n");
            Console.Write($"{blobsWithRoughHoles} washers\n\n");
            Console.Write("Press any key to end.\n\n");
            Console.ReadKey(true);
            }

        public void Dispose()
            {
            _display?.Free();
            _graphicContext?.Free();
            _image?.Free();
            _binImage?.Free();
            _blobContext?.Free();
            _binImage?.Free();
            _blobResult?.Free();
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
        private Blob.Context _blobContext;
        private Blob.Result _blobResult;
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
                using (var example = new MBlobExample())
                    {
                    example.Run();
                    }
                }
            catch (AIOLException exception)
                {
                Console.WriteLine("Encountered an exception during the example.");
                Console.WriteLine($"The function {exception.Function} threw the following exception:");
                Console.WriteLine($"   {exception.Message}\n");
                Console.WriteLine("Press any key to exit.");
                Console.ReadKey(true);
                }
            }
        }
    }

```
