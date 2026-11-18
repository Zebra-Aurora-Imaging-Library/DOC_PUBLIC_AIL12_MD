---
title: "Mpat"
description: "This example demonstrates the usage of the Pattern Matching module."
ms.language: "C# Object"
---

# Mpat

> This example demonstrates the usage of the Pattern Matching module.

**Language:** C# Object

**Functions used:** `MappAlloc`, `MappFree`, `MappGetError`, `MappTimer`, `MbufAlloc2d`, `MbufChild2d`, `MbufCopy`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MimRotate`, `MimTranslate`, `MpatAlloc`, `MpatAllocResult`, `MpatControl`, `MpatDefine`, `MpatDraw`, `MpatFind`, `MpatFree`, `MpatGetResult`, `MpatInquire`, `MpatPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Semiconductor, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Pattern Matching, What's New, Older

```csharp
﻿///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MPat.cs
//
// Description: This program contains 4 examples of the pattern matching module:
//
//              The first example defines a model and then searches for it in a shifted
//              version of the image (without rotation).
//           
//              The second example defines a regular model and then searches for it in a
//              rotated version of the image using search angle range.
//           
//              The third example defines a rotated model at certain angle and then
//              searches for it in a rotated version of the image.
//           
//              The fourth example automatically allocates a model in a wafer image and 
//              finds its horizontal and vertical displacement.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////

using System;
using Zebra.AuroraImagingObjectLibrary;

namespace MPat
    {
    class MPatExample : IDisposable
        {
        private readonly App.Application _application;
        private readonly Sys.System _system;
        private readonly Disp.Display _display;

        public MPatExample()
            {
            _application = new App.Application(App.AllocInitFlags.Default);
            _system = new Sys.System(_application);
            _display = new Disp.Display(_system);
            }

        void SearchModelExample()
            {
            double x = 0.0, y = 0.0;        // Model position.         
            double ErrX = 0.0, ErrY = 0.0;  // Model error position.   
            double Score = 0.0;             // Model correlation score.
            double Time = 0.0;              // Model search time.
            double AnnotationColor = Color8.Green; // Drawing color.

            SearchModelData searchModelConfig = new SearchModelData();

            // Restore source image into an automatically allocated image buffer.
            Buf.Image ailImage = new Buf.Image(searchModelConfig.FIND_IMAGE_FILE, _system);

            // Display the image buffer.
            _display.Select(ailImage);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            Gra.List graphicList = new Gra.List (_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Allocate a normalized pattern matching context.
            Pat.Context patContext = new Pat.Context(_system);

            // Define a regular model.
            patContext.DefineModel(ailImage,searchModelConfig.FIND_MODEL_X_POS, searchModelConfig.FIND_MODEL_Y_POS,
                                 searchModelConfig.FIND_MODEL_WIDTH, searchModelConfig.FIND_MODEL_HEIGHT);

            // Set the search accuracy to high.
            patContext.AllModels.Accuracy(Pat.Accuracy.High);

            // Set the search model speed to high.
            patContext.AllModels.Speed(Pat.Speed.High);

            // Preprocess the model.
            patContext.Preprocess(ailImage);

            // Draw a box around the model in the model image.
            Gra.Context.DefaultContext.Color = Color8.Green;

            patContext.Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Original);

            // Pause to show the original image and model position.
            Console.Write($"\nA {(int)searchModelConfig.FIND_MODEL_WIDTH}x{(int)searchModelConfig.FIND_MODEL_HEIGHT} model was defined in the source image.\n");
            Console.Write("It will be found in an image shifted by {0:0.00} in X and {1:0.00} in Y.\n", searchModelConfig.FIND_SHIFT_X, searchModelConfig.FIND_SHIFT_Y);
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Clear annotations.
            Gra.Context.DefaultContext.Clear(graphicList);

            // Translate the image on a subpixel level.
            Im.Translate(ailImage, ailImage, searchModelConfig.FIND_SHIFT_X, searchModelConfig.FIND_SHIFT_Y, Im.TranslateInterpolationModes.Default);

            // Allocate result buffer.
            Pat.Result patResult = new Pat.Result(_system);

            // Dummy first call for bench measure purpose only (bench stabilization,
            // cache effect, etc...). This first call is NOT required by the application.
            patContext.Find(ailImage, patResult);
            _application.Timer.Global.Reset(true);

            // Find the model in the target buffer.
            patContext.Find(ailImage, patResult);

            // Read the time spent in MpatFind.
            Time = _application.Timer.Global.Read(true);

            // If one model was found above the acceptance threshold.
            long numResult = patResult.Number;

            if (numResult == 1)
                {
                // Read results and draw a box around the model occurrence.
                x = patResult.Occurrences[0].PositionX;
                y = patResult.Occurrences[0].PositionY;
                Score = patResult.Occurrences[0].Score;

                Gra.Context.DefaultContext.Color = AnnotationColor;
                patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Default);

                // Calculate the position errors in X and Y and inquire original model position.
                ErrX = Math.Abs((searchModelConfig.FIND_MODEL_X_CENTER + searchModelConfig.FIND_SHIFT_X) - x);
                ErrY = Math.Abs((searchModelConfig.FIND_MODEL_Y_CENTER + searchModelConfig.FIND_SHIFT_Y) - y);

                double xOrg = patContext.Models[0].OriginalX;
                double yOrg = patContext.Models[0].OriginalY;

                // Print out the search result of the model in the original image.
                Console.Write("Search results:\n");
                Console.Write("---------------------------------------------------\n");
                Console.Write("The model is found to be shifted by \tX:{0:0.00}, Y:{1:0.00}.\n", x - xOrg, y - yOrg);
                Console.Write("The model position error is \t\tX:{0:0.00}, Y:{1:0.00}\n", ErrX, ErrY);
                Console.Write("The model match score is \t\t{0:0.0}\n", Score);
                Console.Write("The search time is \t\t\t{0:0.000} ms\n\n", Time * 1000.0);

                // Verify the results.
                if ((searchModelConfig.AbsoluteValue((x - xOrg) - searchModelConfig.FIND_SHIFT_X) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) ||
                   (searchModelConfig.AbsoluteValue((y - yOrg) - searchModelConfig.FIND_SHIFT_Y) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) ||
                   (Score < searchModelConfig.FIND_MODEL_MIN_MATCH_SCORE))
                    {
                    Console.Write("Results verification error !\n");
                    }
                }
            else
                {
                Console.Write("Model not found !\n");
                }

            // Wait for a key to be pressed.
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Clear annotations.
            Gra.Context.DefaultContext.Clear(graphicList);

            // Free allocations.
            patResult.Free();
            patContext.Free();
            graphicList.Free();
            ailImage.Free();
            }

        void SearchModelAngleRangeExample()
            {
            double  RealX = 0.0,           // Model real position in x.        
                 RealY = 0.0,           // Model real position in y.        
                 RealAngle = 0.0,       // Model real angle.                
                 X = 0.0,               // Model position in x found.       
                 Y = 0.0,               // Model position in y found.       
                 Angle = 0.0,           // Model angle found.               
                 Score = 0.0,           // Model correlation score.         
                 Time = 0.0,            // Model search time.               
                 ErrX = 0.0,            // Model error position in x.       
                 ErrY = 0.0,            // Model error position in y.       
                 ErrAngle = 0.0,        // Model error angle.               
                 SumErrX = 0.0,         // Model total error position in x. 
                 SumErrY = 0.0,         // Model total error position in y. 
                 SumErrAngle = 0.0,     // Model total error angle.         
                 SumTime = 0.0;         // Model total search time.
            long NbFound = 0;           // Number of models found.
            double AnnotationColor = Color8.Green; // Drawing color.

            SearchModelAngleRangeData searchModelAngleRangeConfig = new SearchModelAngleRangeData();

            // Load target image into image buffers and display it.
            Buf.Image ailSourceImage = new Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
            Buf.Image ailTargetImage = new Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
            Buf.Image ailDisplayImage = new Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);

            _display.Select(ailDisplayImage);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            Gra.List graphicList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Allocate a normalized pattern matching context.
            Pat.Context patContext = new Pat.Context(_system);

            // Define a regular model.
            patContext.DefineModel(ailSourceImage,
                               searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
                               searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT, true);
            // Set the search model speed.
            patContext.AllModels.Speed(Pat.Speed.Medium);

            // Set the position search accuracy.
            patContext.AllModels.Accuracy(Pat.Accuracy.High);

            // Activate the search model angle mode.
            patContext.AllModels.SearchAngleMode(Pat.SearchAngleMode.Enable);

            // Set the search model range angle.
            patContext.AllModels.SearchAngleDeltaNeg(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_NEG);
            patContext.AllModels.SearchAngleDeltaPos(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_POS);

            // Set the search model angle accuracy.
            patContext.AllModels.SearchAngleAccuracy(searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY);

            // Set the search model angle interpolation mode to bilinear.
            patContext.AllModels.SearchAngleInterpolationMode(Pat.SearchAngleInterpolationMode.Bilinear);

            // Preprocess the model.
            patContext.Preprocess(ailSourceImage);

            // Allocate a result buffer.
            Pat.Result patResult = new Pat.Result(_system);

            // Draw the original model position.
            patContext.Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Original);

            // Pause to show the original image and model position.
            Console.Write($"\nA {(int)searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH}x{(int)searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT} model was defined in the source image.\n");
            Console.Write($"It will be searched in images rotated from {-searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degree to {searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degree.\n");
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Dummy first call for bench measure purpose only (bench stabilization,
            // cache effect, etc...). This first call is NOT required by the application.
            patContext.Find(ailSourceImage, patResult);

            // If the model was found above the acceptance threshold.
            long numResult = patResult.Number;

            if (numResult == 1)
                {
                // Search for the model in images at different angles.
                RealAngle = searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE;
                while (RealAngle >= -searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE)
                    {
                    // Rotate the image from the model image to target image.
                    Im.RotateImage(ailSourceImage, ailTargetImage, RealAngle, Im.Global.Default, Im.Global.Default, Im.Global.Default,
                                    Im.Global.Default, Im.RotateInterpolationModes.Bilinear | Im.RotateInterpolationModes.OverscanClear);

                    // Reset the timer.
                    _application.Timer.Global.Reset(true);

                    // Find the model in the target image.
                    patContext.Find(ailTargetImage, patResult);

                    // Read the time spent in MpatFind.
                    Time = _application.Timer.Global.Read(true);

                    // Clear the annotations.
                    Gra.Context.DefaultContext.Clear(graphicList);

                    // If one model was found above the acceptance threshold.
                    numResult = patResult.Number;

                    if (numResult == 1)
                        {
                        // Read results and draw a box around the model occurrence.
                        X = patResult.Occurrences[0].PositionX;
                        Y = patResult.Occurrences[0].PositionY;
                        Angle = patResult.Occurrences[0].Angle;
                        Score = patResult.Occurrences[0].Score;

                        Gra.Context.DefaultContext.Color = AnnotationColor;

                        patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Default);

                        Buf.Copy(ailTargetImage, ailDisplayImage);

                        // Calculate the angle error and the position errors for statistics.
                        ErrAngle = searchModelAngleRangeConfig.CalculateAngleDist(Angle, RealAngle);

                        searchModelAngleRangeConfig.RotateModelCenter(ailSourceImage, ref RealX, ref RealY, RealAngle);
                        ErrX = Math.Abs(X - RealX);
                        ErrY = Math.Abs(Y - RealY);

                        SumErrAngle += ErrAngle;
                        SumErrX += ErrX;
                        SumErrY += ErrY;
                        SumTime += Time;
                        NbFound++;

                        // Verify the precision for the position and the angle.
                        if ((ErrX > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) ||
                           (ErrY > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) ||
                           (ErrAngle > searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY))
                            {
                            Console.Write("Model accuracy error at angle {0:0.0} !\n\n", RealAngle);
                            Console.Write("Errors are X:{0:0.000}, Y:{1:0.000} and Angle:{2:0.00}\n\n", ErrX, ErrY, ErrAngle);
                            Console.Write("Press any key to continue.\n\n");
                            Console.ReadKey(true);
                            }
                        }
                    else
                        {
                        Console.Write($"Model was not found at angle {RealAngle} !\n\n");
                        Console.Write("Press any key to continue.\n\n");
                        Console.ReadKey(true);
                        }

                    RealAngle -= searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_ANGLE_STEP;
                    }

                // Print out the search result statistics
                // of the models found in rotated images.
                Console.Write("\nSearch statistics for the model found in the rotated images.\n");
                Console.Write("------------------------------------------------------------\n");
                Console.Write("The average position error is \t\tX:{0:0.000}, Y:{1:0.000}\n", SumErrX / NbFound, SumErrY / NbFound);
                Console.Write("The average angle error is \t\t{0:0.000}\n", SumErrAngle / NbFound);
                Console.Write("The average search time is \t\t{0:0.000} ms\n\n", SumTime * 1000.0 / NbFound);
                }
            else
                {
                Console.Write("Model was not found!\n\n");
                }

            // Wait for a key to be pressed.
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Free allocations.
            patResult.Free();
            patContext.Free();
            graphicList.Free();
            ailDisplayImage.Free();
            ailTargetImage.Free();
            ailSourceImage.Free();
            }

        void SearchModelAtAngleExample()
            {
            double Time = 0.0;                      // Model search time.              
            double AnnotationColor = Color8.Green; // Drawing color.

            SearchModelAngleRangeData searchModelAngleRangeConfig = new SearchModelAngleRangeData();

            // Load the source image and display it.
            Buf.Image ailSourceImage = new Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
            _display.Select(ailSourceImage);

            // Allocate the target image.            
            Buf.Image ailTargetImage = new Buf.Image (_system, 1, ailSourceImage.SizeX, ailSourceImage.SizeY, Buf.AllocType.Unsigned8, Buf.AllocAttributes.ProcDispGrab);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            Gra.List graphicList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Allocate a normalized grayscale model.
            Pat.Context patContext = new Pat.Context (_system);

            // Define a regular model.
            patContext.DefineModel(ailSourceImage, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
                                 searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT);
            // Activate the search model angle mode.
            patContext.AllModels.SearchAngleMode(Pat.SearchAngleMode.Enable);

            // Disable the search model range angle.
            patContext.AllModels.SearchAngleDeltaNeg(0);
            patContext.AllModels.SearchAngleDeltaPos(0);

            // Set a specific angle.
            patContext.AllModels.SearchAngle(searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE);

            // Preprocess the model.
            patContext.Preprocess(ailSourceImage);

            // Allocate a result buffer.
            Pat.Result patResult = new Pat.Result(_system);

            // Draw the original model position.
            patContext.Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Original);

            // Pause to show the original image and model position.
            Console.Write($"\nA {(int)searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH}x{(int)searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT} model was defined in the source image.\n");
            Console.Write($"It will be searched in an image rotated at {-searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degrees.\n");
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Rotate the source image -10 degrees.
            Im.RotateImage(ailSourceImage, ailTargetImage, searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE, Im.Global.Default, Im.Global.Default, Im.Global.Default,
                            Im.Global.Default, Im.RotateInterpolationModes.Bilinear | Im.RotateInterpolationModes.OverscanClear);

            _display.Select(ailTargetImage);

            // Dummy first call for bench measure purpose only (bench stabilization, 
            // cache effect, etc...). This first call is NOT required by the application.
            patContext.Find(ailTargetImage, patResult);

            // Reset the timer.
            _application.Timer.Global.Reset(true);

            // Find the model in the target image.
            patContext.Find(ailTargetImage, patResult);

            // Read the time spent in MpatFind.
            Time = _application.Timer.Global.Read(true);

            // Clear the annotations.
            Gra.Context.DefaultContext.Clear(graphicList);

            // If one model was found above the acceptance threshold.
            long numResult = patResult.Number;

            if (numResult == 1)
                {
                Gra.Context.DefaultContext.Color = AnnotationColor;
                patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Default);

                Console.Write("A search model at a specific angle has been found in the rotated image.\n");
                Console.Write($"The search time is {(Time * 1000.0):0.000} ms.\n\n");
                }
            else
                {
                Console.Write("Model was not found!\n\n");
                }

            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Disable the overlay display.
            _display.Overlay.Show = Disp.OverlayShow.Disable;

            //Free allocations.
            patResult.Free();
            patContext.Free();
            graphicList.Free();    
            ailTargetImage.Free();
            ailSourceImage.Free();
            }

        void AutoAllocationModelExample()
            {
            long    AllocError;                      // Allocation error variable.  
            long    ImageWidth, ImageHeight;         // Target image dimensions     
            double  OrgX = 0.0, OrgY = 0.0;          // Original center of model.   
            double  x = 0.0, y = 0.0, Score = 0.0;   // Result variables.           
            double  AnnotationColor = Color8.Green;  // Drawing color.

            AutoAllocationModelData autoAllocationModelConfig = new AutoAllocationModelData();
            SearchModelData searchModelConfig = new SearchModelData();

            // Load model image into an image buffer.
            Buf.Image ailImage = new Buf.Image(autoAllocationModelConfig.AUTO_MODEL_IMAGE_FILE, _system);

            // Display the image.
            _display.Select(ailImage);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            Gra.List graphicList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Restrict the region to be processed to the bottom right corner of the image.
            ImageWidth = ailImage.SizeX;
            ImageHeight = ailImage.SizeY;
            Buf.Image ailSubImage = ailImage.Child2d(ImageWidth / 2, ImageHeight / 2, ImageWidth / 2, ImageHeight / 2);

            // Add an offset to the drawings so they are aligned with
            // the processed child image.
            //Gra.Context.DefaultContext.graphi
            Gra.Context.DefaultContext.Drawing.OffsetX = ((double) - (ImageWidth / 2));
            Gra.Context.DefaultContext.Drawing.OffsetY = ((double) - (ImageHeight / 2));

            // Automatically allocate a normalized grayscale type pattern matching context.
            Pat.Context patContext = new Pat.Context(_system);

            // Define a unique model.
            patContext.DefineAutoModel(ailSubImage, autoAllocationModelConfig.AUTO_MODEL_WIDTH, autoAllocationModelConfig.AUTO_MODEL_HEIGHT);

            // Set the search accuracy to high.
            patContext.AllModels.Accuracy(Pat.Accuracy.High);

            // Check for that model allocation was successful.
            AllocError = _application.Error.Code;

            if (AllocError == 0)
                {
                // Draw a box around the model.
                Gra.Context.DefaultContext.Color = Color8.Green;

                patContext.Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Original);

                Console.Write("A model was automatically defined in the image.\n");
                Console.Write("Press any key to continue.\n\n");
                Console.ReadKey(true);

                // Clear the annotations.
                Gra.Context.DefaultContext.Clear(graphicList);

                // Load target image into an image buffer.
                ailImage.Load(autoAllocationModelConfig.AUTO_MODEL_TARGET_IMAGE_FILE);

                // Allocate result.
                Pat.Result patResult = new Pat.Result(_system);

                // Preprocess the model.
                patContext.Preprocess(ailSubImage);

                // Find model.
                patContext.Find(ailSubImage, patResult);

                // If one model was found above the acceptance threshold set.
                long numResult = patResult.Number;
                if (numResult == 1)
                    {
                    // Get results.
                    x = patResult.Occurrences[0].PositionX;
                    y = patResult.Occurrences[0].PositionY;
                    Score = patResult.Occurrences[0].Score;

                    // Draw a box around the occurrence.
                    Gra.Context.DefaultContext.Color = AnnotationColor;
                    patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList, Pat.DrawOperations.Box | Pat.DrawOperations.Position, Pat.DrawControlFlag.Default);

                    // Analyze and print results.
                    OrgX = patContext.Models[0].OriginalX;
                    OrgY = patContext.Models[0].OriginalY;

                    Console.Write("An image misaligned by 50 pixels in X and 20 pixels in Y was loaded.\n\n");
                    Console.Write("The image is found to be shifted by {0:0.00} in X, and {1:0.00} in Y.\n", x - OrgX, y - OrgY);
                    Console.Write("Model match score is {0:0.0} percent.\n", Score);
                    Console.Write("Press any key to end.\n\n");
                    Console.ReadKey(true);
                    }
                else
                    {
                    Console.Write("Error: Pattern not found properly.\n");
                    Console.Write("Press any key to end.\n\n");
                    Console.ReadKey(true);
                    }
                patResult.Free();
                }
            else
                {
                Console.Write("Error: Automatic model definition failed.\n");
                Console.Write("Press any key to end.\n\n");
                Console.ReadKey(true);
                }

            // Remove the drawing offset.
            Gra.Context.DefaultContext.Drawing.OffsetX = 0.0;
            Gra.Context.DefaultContext.Drawing.OffsetY = 0.0;

            // Free allocations.
            patContext.Free();
            graphicList.Free();
            ailSubImage.Free();
            ailImage.Free();
            }

        public void Run()
            {
            Console.Write("\nGRAYSCALE PATTERN MATCHING:\n");
            Console.Write("---------------------------\n\n");

            // Run the search at 0 degree example.
            SearchModelExample();

            // Run the search over 360 degrees example.
            SearchModelAngleRangeExample();

            // Run the search rotated model example.
            SearchModelAtAngleExample();

            // Run the automatic model allocation example.
            AutoAllocationModelExample();
            }

        public void Dispose()
            {
            _display?.Free();
            _system?.Free();
            _application?.Free();
            }

        // Find model in shifted version of the image example.
        class SearchModelData
            {
            // Source image file name.
            public string FIND_IMAGE_FILE = Paths.Images + "CircuitsBoard.mim";

            // Model position and size.
            public double FIND_MODEL_X_POS = 153;
            public double FIND_MODEL_Y_POS = 132;
            public double FIND_MODEL_WIDTH = 128;
            public double FIND_MODEL_HEIGHT = 128;

            public double FIND_MODEL_X_CENTER { get { return FIND_MODEL_X_POS + (FIND_MODEL_WIDTH - 1) / 2.0; } }
            public double FIND_MODEL_Y_CENTER { get { return FIND_MODEL_Y_POS + (FIND_MODEL_HEIGHT - 1) / 2.0; } }

            // Target image shifting values.
            public double FIND_SHIFT_X = 4.5;
            public double FIND_SHIFT_Y = 7.5;

            // Minimum match score to determine acceptability of model (default).
            public double FIND_MODEL_MIN_MATCH_SCORE = 70.0;

            // Minimum accuracy for the search.
            public double FIND_MODEL_MIN_ACCURACY = 0.1;

            // Absolute value macro.
            public double AbsoluteValue(double x)
                {
                return (((x) < 0.0) ? -(x) : (x));
                }
            };
        
        class AutoAllocationModelData
            {
            // Source and target images file specifications.
            public string AUTO_MODEL_IMAGE_FILE = Paths.Images + "Wafer.mim";

            public string AUTO_MODEL_TARGET_IMAGE_FILE = Paths.Images + "WaferShifted.mim";

            // Model width and height.
            public double AUTO_MODEL_WIDTH = 64;
            public double AUTO_MODEL_HEIGHT = 64;
            };
        class SearchModelAngleRangeData
            {
            // Source image file name.  
            public string ROTATED_FIND_IMAGE_FILE = Paths.Images + "CircuitsBoard.mim";

            // Image rotation values.  
            public double ROTATED_FIND_ROTATION_DELTA_ANGLE = 10;
            public double ROTATED_FIND_ROTATION_ANGLE_STEP = 1;
            public double ROTATED_FIND_RAD_PER_DEG = 0.01745329251;

            // Model position and size.  
            public double ROTATED_FIND_MODEL_X_POS = 153;
            public double ROTATED_FIND_MODEL_Y_POS = 132;
            public double ROTATED_FIND_MODEL_WIDTH = 128;
            public double ROTATED_FIND_MODEL_HEIGHT = 128;

            // Model center values.  
            public double ROTATED_FIND_MODEL_X_CENTER { get { return ROTATED_FIND_MODEL_X_POS + (ROTATED_FIND_MODEL_WIDTH - 1) / 2.0; } }
            public double ROTATED_FIND_MODEL_Y_CENTER { get { return ROTATED_FIND_MODEL_Y_POS + (ROTATED_FIND_MODEL_HEIGHT - 1) / 2.0; } }

            // Minimum accuracy for the search position.  
            public double ROTATED_FIND_MIN_POSITION_ACCURACY = 0.10;

            // Minimum accuracy for the search angle.  
            public double ROTATED_FIND_MIN_ANGLE_ACCURACY = 0.25;

            // Angle range to search.  
            public double ROTATED_FIND_ANGLE_DELTA_POS { get { return ROTATED_FIND_ROTATION_DELTA_ANGLE; } }
            public double ROTATED_FIND_ANGLE_DELTA_NEG { get { return ROTATED_FIND_ROTATION_DELTA_ANGLE; } }

            // Calculate the rotated center of the model to compare the accuracy with  
            // the center of the occurrence found during pattern matching.  
            public void RotateModelCenter(Buf.Image buffer, ref double x, ref double y, double angle)
                {
                var BufSizeX = buffer.SizeX;
                var BufSizeY = buffer.SizeY;

                double RadAngle = angle * ROTATED_FIND_RAD_PER_DEG;
                double CosAngle = Math.Cos(RadAngle);
                double SinAngle = Math.Sin(RadAngle);

                double OffSetX = (BufSizeX - 1) / 2.0;
                double OffSetY = (BufSizeY - 1) / 2.0;

                x = (ROTATED_FIND_MODEL_X_CENTER - OffSetX) * CosAngle + (ROTATED_FIND_MODEL_Y_CENTER - OffSetY) * SinAngle + OffSetX;
                y = (ROTATED_FIND_MODEL_Y_CENTER - OffSetY) * CosAngle - (ROTATED_FIND_MODEL_X_CENTER - OffSetX) * SinAngle + OffSetY;
                }

            // Calculate the absolute difference between the real angle  
            // and the angle found.  
            public double CalculateAngleDist(double angle1, double angle2)
                {
                double dist = Math.Abs(angle1 - angle2);

                while (dist >= 360.0)
                    {
                    dist -= 360.0;
                    }

                if (dist > 180.0)
                    {
                    dist = 360.0 - dist;
                    }

                return dist;
                }
            };
        }

    class Program
        {
        static void Main(string[] args)
            {
            try
                {
                using (var example = new MPatExample())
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
