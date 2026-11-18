---
title: "Mpat"
description: "This example demonstrates the usage of the Pattern Matching module."
ms.language: "C++ Object"
---

# Mpat

> This example demonstrates the usage of the Pattern Matching module.

**Language:** C++ Object

**Functions used:** `MappAlloc`, `MappFree`, `MappGetError`, `MappTimer`, `MbufAlloc2d`, `MbufChild2d`, `MbufCopy`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MimRotate`, `MimTranslate`, `MpatAlloc`, `MpatAllocResult`, `MpatControl`, `MpatDefine`, `MpatDraw`, `MpatFind`, `MpatFree`, `MpatGetResult`, `MpatInquire`, `MpatPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Semiconductor, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Pattern Matching, What's New, Older

```cpp
///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MPat.cpp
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

#include <AIOL.h>

#include <cmath>
#include <cstdint>
using namespace Zebra::AuroraImagingObjectLibrary;

class MpatExample
   {
   public:
      MpatExample()
         : _application(App::AllocInitFlags::Default)
         , _system(_application)
         , _display(_system)
         {}

      ~MpatExample() = default;
      void SearchModelExample()
         {
         double x = 0.0, y = 0.0;        // Model position.         
         double ErrX = 0.0, ErrY = 0.0;  // Model error position.   
         double Score = 0.0;             // Model correlation score.
         double Time = 0.0;              // Model search time.
         auto AnnotationColor = Color8::Green; // Drawing color.

         SearchModelData searchModelConfig;

         // Restore source image into an automatically allocated image buffer.
         Buf::Image ailImage(searchModelConfig.FIND_IMAGE_FILE, _system);

         // Display the image buffer.
         _display.Select(ailImage);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);

         // Allocate a normalized pattern matching context.
         Pat::Context patContext(_system);

         // Define a regular model.
         patContext.DefineModel(ailImage, searchModelConfig.FIND_MODEL_X_POS, searchModelConfig.FIND_MODEL_Y_POS,
            searchModelConfig.FIND_MODEL_WIDTH, searchModelConfig.FIND_MODEL_HEIGHT);

         // Set the search accuracy to high.
         patContext.AllModels().Accuracy(Pat::Accuracy::High);

         // Set the search model speed to high.
         patContext.AllModels().Speed(Pat::Speed::High);

         // Preprocess the model.
         patContext.Preprocess(ailImage);

         // Draw a box around the model in the model image.
         Gra::Context::DefaultContext().Color(Color8::Green);

         patContext.Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Original);

         // Pause to show the original image and model position.
         Os::Printf(AilText("\nA %.0fx%.0f model was defined in the source image.\n"),
                    searchModelConfig.FIND_MODEL_WIDTH, searchModelConfig.FIND_MODEL_HEIGHT);
         Os::Printf(AilText("It will be found in an image shifted ")
                    AilText("by %.2f in X and %.2f in Y.\n"), searchModelConfig.FIND_SHIFT_X, searchModelConfig.FIND_SHIFT_Y);
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Clear annotations.
         Gra::Context::DefaultContext().Clear(graphicList);

         // Translate the image on a subpixel level.
         Im::Translate(ailImage, ailImage, searchModelConfig.FIND_SHIFT_X, searchModelConfig.FIND_SHIFT_Y, Im::TranslateInterpolationModes::Default);
         // Allocate result buffer.
         Pat::Result patResult(_system);

         // Dummy first call for bench measure purpose only (bench stabilization,
         // cache effect, etc...). This first call is NOT required by the application.
         patContext.Find(ailImage, patResult);
         _application.Timer.Global.Reset(true);

         // Find the model in the target buffer.
         patContext.Find(ailImage, patResult);

         // Read the time spent in MpatFind.
         Time = _application.Timer.Global.Read(true);

         // If one model was found above the acceptance threshold.
         int64_t numResult = patResult.Number();

         if(numResult == 1)
            {
            // Read results and draw a box around the model occurrence.
            x = patResult.Occurrences[0].PositionX();
            y = patResult.Occurrences[0].PositionY();
            Score = patResult.Occurrences[0].Score();

            Gra::Context::DefaultContext().Color(AnnotationColor);
            patResult.Occurrences[0].Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Default);

            // Calculate the position errors in X and Y and inquire original model position.
            ErrX = std::fabs((searchModelConfig.FIND_MODEL_X_CENTER + searchModelConfig.FIND_SHIFT_X) - x);
            ErrY = std::fabs((searchModelConfig.FIND_MODEL_Y_CENTER + searchModelConfig.FIND_SHIFT_Y) - y);

            double XOrg = patContext.Models[0].OriginalX();
            double YOrg = patContext.Models[0].OriginalY();

            // Print out the search result of the model in the original image.
            Os::Printf(AilText("Search results:\n"));
            Os::Printf(AilText("---------------------------------------------------\n"));
            Os::Printf(AilText("The model is found to be shifted by \tX:%.2f, Y:%.2f.\n"),
                       x - XOrg, y - YOrg);
            Os::Printf(AilText("The model position error is \t\tX:%.2f, Y:%.2f\n"),
                       ErrX, ErrY);
            Os::Printf(AilText("The model match score is \t\t%.1f\n"), Score);
            Os::Printf(AilText("The search time is \t\t\t%.3f ms\n\n"), Time * 1000.0);

            // Verify the results.
            if(
               (searchModelConfig.AbsoluteValue((x - XOrg) - searchModelConfig.FIND_SHIFT_X) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) ||
               (searchModelConfig.AbsoluteValue((y - YOrg) - searchModelConfig.FIND_SHIFT_Y) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) ||
               (Score < searchModelConfig.FIND_MODEL_MIN_MATCH_SCORE)
               )
               Os::Printf(AilText("Results verification error !\n"));
            }
         else
            Os::Printf(AilText("Model not found !\n"));

         // Wait for a key to be pressed.
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Clear annotations.
         Gra::Context::DefaultContext().Clear(graphicList);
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
         int64_t NbFound = 0;           // Number of models found.
         auto AnnotationColor = Color8::Green; // Drawing color.

         SearchModelAngleRangeData searchModelAngleRangeConfig;

         // Load target image into image buffers and display it.
         Buf::Image ailSourceImage(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
         Buf::Image ailTargetImage(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
         Buf::Image ailDisplayImage(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);

         _display.Select(ailDisplayImage);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);

         // Allocate a normalized pattern matching context.
         Pat::Context patContext(_system);

         // Define a regular model.
         patContext.DefineModel(ailSourceImage, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
            searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT, true);
         
         // Set the search model speed.
         patContext.AllModels().Speed(Pat::Speed::Medium);

         // Set the position search accuracy.
         patContext.AllModels().Accuracy(Pat::Accuracy::High);

         // Activate the search model angle mode.
         patContext.AllModels().SearchAngleMode(Pat::SearchAngleMode::Enable);

         // Set the search model range angle.
         patContext.AllModels().SearchAngleDeltaNeg(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_NEG);
         patContext.AllModels().SearchAngleDeltaPos(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_POS);

         // Set the search model angle accuracy.
         patContext.AllModels().SearchAngleAccuracy(searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY);

         // Set the search model angle interpolation mode to bilinear.
         patContext.AllModels().SearchAngleInterpolationMode(Pat::SearchAngleInterpolationMode::Bilinear);

         // Preprocess the model.
         patContext.Preprocess(ailSourceImage);

         // Allocate a result buffer.
         Pat::Result patResult(_system);

         // Draw the original model position.
         patContext.Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Original);

         // Pause to show the original image and model position.
         Os::Printf(AilText("\nA %.0fx%.0f model was defined in the source image.\n"),
                    searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT);
         Os::Printf(AilText("It will be searched in images rotated from %d degree ")
                    AilText("to %d degree.\n"), -(int)searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE,
                    (int)searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE);
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Dummy first call for bench measure purpose only (bench stabilization,
         // cache effect, etc...). This first call is NOT required by the application.
         patContext.Find(ailSourceImage, patResult);

         // If the model was found above the acceptance threshold.
         int64_t numResult = patResult.Number();

         if(numResult == 1)
            {
            // Search for the model in images at different angles.
            RealAngle = searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE;
            while(RealAngle >= -searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE)
               {
               // Rotate the image from the model image to target image.
               Im::RotateImage(ailSourceImage, ailTargetImage, RealAngle, Im::Global::Default, Im::Global::Default, Im::Global::Default,
                               Im::Global::Default, Im::RotateInterpolationModes::Bilinear | Im::RotateInterpolationModes::OverscanClear);

               // Reset the timer.
               _application.Timer.Global.Reset(true);

               // Find the model in the target image.
               patContext.Find(ailTargetImage, patResult);

               // Read the time spent in MpatFind.
               Time = _application.Timer.Global.Read(true);

               // Clear the annotations.
               Gra::Context::DefaultContext().Clear(graphicList);

               // If one model was found above the acceptance threshold.
               numResult = patResult.Number();

               if(numResult == 1)
                  {
                  // Read results and draw a box around the model occurrence.
                  X = patResult.Occurrences[0].PositionX();
                  Y = patResult.Occurrences[0].PositionY();
                  Angle = patResult.Occurrences[0].Angle();
                  Score = patResult.Occurrences[0].Score();

                  Gra::Context::DefaultContext().Color(AnnotationColor);

                  patResult.Occurrences[0].Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Default);

                  Buf::Copy(ailTargetImage, ailDisplayImage);

                  // Calculate the angle error and the position errors for statistics.
                  ErrAngle = searchModelAngleRangeConfig.CalculateAngleDist(Angle, RealAngle);

                  searchModelAngleRangeConfig.RotateModelCenter(ailSourceImage, &RealX, &RealY, RealAngle);
                  ErrX = std::fabs(X - RealX);
                  ErrY = std::fabs(Y - RealY);

                  SumErrAngle += ErrAngle;
                  SumErrX += ErrX;
                  SumErrY += ErrY;
                  SumTime += Time;
                  NbFound++;

                  // Verify the precision for the position and the angle.
                  if((ErrX > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) ||
                     (ErrY > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) ||
                     (ErrAngle > searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY))
                     {
                     Os::Printf(AilText("Model accuracy error at angle %.1f !\n\n"), RealAngle);
                     Os::Printf(AilText("Errors are X:%.3f, Y:%.3f and Angle:%.2f\n\n"),
                                ErrX, ErrY, ErrAngle);
                     Os::Printf(AilText("Press any key to continue.\n\n"));
                     Os::Getch();
                     }
                  }
               else
                  {
                  Os::Printf(AilText("Model was not found at angle %.1f !\n\n"), RealAngle);
                  Os::Printf(AilText("Press any key to continue.\n\n"));
                  Os::Getch();
                  }

               RealAngle -= searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_ANGLE_STEP;
               }

            // Print out the search result statistics
            // of the models found in rotated images.
            Os::Printf(AilText("\nSearch statistics for the model ")
                       AilText("found in the rotated images.\n"));
            Os::Printf(AilText("------------------------------")
                       AilText("------------------------------\n"));
            Os::Printf(AilText("The average position error is \t\tX:%.3f, Y:%.3f\n"),
                       SumErrX / NbFound, SumErrY / NbFound);
            Os::Printf(AilText("The average angle error is \t\t%.3f\n"), SumErrAngle / NbFound);
            Os::Printf(AilText("The average search time is \t\t%.3f ms\n\n"),
                       SumTime * 1000.0 / NbFound);
            }
         else
            {
            Os::Printf(AilText("Model was not found!\n\n"));
            }

         // Wait for a key to be pressed.
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();
         }

      void SearchModelAtAngleExample()
         {
         double Time = 0.0;                      // Model search time.              
         auto AnnotationColor = Color8::Green; // Drawing color.

         SearchModelAngleRangeData searchModelAngleRangeConfig;

         // Load the source image and display it.
         Buf::Image ailSourceImage(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, _system);
         _display.Select(ailSourceImage);

         // Allocate the target image.
         Buf::Image ailTargetImage(_system, 1, ailSourceImage.SizeX(), ailSourceImage.SizeY(), Buf::AllocType::Unsigned8, Buf::AllocAttributes::ProcDispGrab);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);

         // Allocate a normalized grayscale model.
         Pat::Context patContext(_system);

         // Define a regular model.
         patContext.DefineModel(ailSourceImage,
            searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
            searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT);
         // Activate the search model angle mode.
         patContext.AllModels().SearchAngleMode(Pat::SearchAngleMode::Enable);

         // Disable the search model range angle.
         patContext.AllModels().SearchAngleDeltaNeg(0);
         patContext.AllModels().SearchAngleDeltaPos(0);

         // Set a specific angle.
         patContext.AllModels().SearchAngle(searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE);

         // Preprocess the model.
         patContext.Preprocess(ailSourceImage);

         // Allocate a result buffer.
         Pat::Result patResult(_system);

         // Draw the original model position.
         patContext.Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Original);

         // Pause to show the original image and model position.
         Os::Printf(AilText("\nA %.0fx%.0f model was defined in the source image.\n"),
                   searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT);
         Os::Printf(AilText("It will be searched in an image rotated at %d degrees.\n"),
                   -(int)searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE);
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Rotate the source image -10 degrees.
         Im::RotateImage(ailSourceImage, ailTargetImage, searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE, Im::Global::Default, Im::Global::Default, Im::Global::Default,
                         Im::Global::Default, Im::RotateInterpolationModes::Bilinear | Im::RotateInterpolationModes::OverscanClear);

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
         Gra::Context::DefaultContext().Clear(graphicList);

         // If one model was found above the acceptance threshold.
         int64_t numResult = patResult.Number();

         if(numResult == 1)
            {
            Gra::Context::DefaultContext().Color(AnnotationColor);
            patResult.Occurrences[0].Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Default);

            Os::Printf(AilText("A search model at a specific angle has been found in the rotated image.\n"));
            Os::Printf(AilText("The search time is %.3f ms.\n\n"), Time * 1000.0);
            }
         else
            {
            Os::Printf(AilText("Model was not found!\n\n"));
            }

         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Disable the overlay display.
         _display.Overlay.Show(Disp::OverlayShow::Disable);
         }

      void AutoAllocationModelExample()
         {
         int64_t    AllocError;                      // Allocation error variable.  
         int64_t    ImageWidth, ImageHeight;         // Target image dimensions     
         double     OrgX = 0.0, OrgY = 0.0;          // Original center of model.   
         double     x = 0.0, y = 0.0, Score = 0.0;   // Result variables.           
         auto       AnnotationColor = Color8::Green; // Drawing color.

         AutoAllocationModelData autoAllocationModelConfig;
         SearchModelData searchModelConfig;

         // Load model image into an image buffer.
         Buf::Image ailImage(autoAllocationModelConfig.AUTO_MODEL_IMAGE_FILE, _system);

         // Display the image.
         _display.Select(ailImage);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);
         
         // Restrict the region to be processed to the bottom right corner of the image.
         ImageWidth = ailImage.SizeX();
         ImageHeight = ailImage.SizeY();
         Buf::Image ailSubImage = ailImage.Child2d(ImageWidth / 2, ImageHeight / 2, ImageWidth / 2, ImageHeight / 2);
         
         // Add an offset to the drawings so they are aligned with
         // the processed child image.
         //Gra::Context::DefaultContext().graphi
         Gra::Context::DefaultContext().Drawing.OffsetX((double)-(ImageWidth / 2));
         Gra::Context::DefaultContext().Drawing.OffsetY((double)-(ImageHeight / 2));
         
         // Automatically allocate a normalized grayscale type pattern matching context.
         Pat::Context patContext(_system);

         // Define a unique model.
         patContext.DefineAutoModel(ailSubImage, autoAllocationModelConfig.AUTO_MODEL_WIDTH, autoAllocationModelConfig.AUTO_MODEL_HEIGHT);

         // Set the search accuracy to high.
         patContext.AllModels().Accuracy(Pat::Accuracy::High);

         // Check for that model allocation was successful.
         AllocError = _application.Error().Code();

         if(!AllocError)
            {
            // Draw a box around the model.
            Gra::Context::DefaultContext().Color(Color8::Green);

            patContext.Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Original);

            Os::Printf(AilText("A model was automatically defined in the image.\n"));
            Os::Printf(AilText("Press any key to continue.\n\n"));
            Os::Getch();

            // Clear the annotations.
            Gra::Context::DefaultContext().Clear(graphicList);

            // Load target image into an image buffer.
            ailImage.Load(autoAllocationModelConfig.AUTO_MODEL_TARGET_IMAGE_FILE);

            // Allocate result.
            Pat::Result patResult(_system);

            // Preprocess the model.
            patContext.Preprocess(ailSubImage);            

            // Find model.
            patContext.Find(ailSubImage, patResult);            

            // If one model was found above the acceptance threshold set.
            int64_t numResult = patResult.Number();
            if(numResult == 1)
               {
               // Get results.
               x = patResult.Occurrences[0].PositionX();
               y = patResult.Occurrences[0].PositionY();
               Score = patResult.Occurrences[0].Score();

               // Draw a box around the occurrence.
               Gra::Context::DefaultContext().Color(AnnotationColor);
               patResult.Occurrences[0].Draw(Gra::Context::DefaultContext(), graphicList, Pat::DrawOperations::Box | Pat::DrawOperations::Position, Pat::DrawControlFlag::Default);

               // Analyze and print results.
               OrgX = patContext.Models[0].OriginalX();
               OrgY = patContext.Models[0].OriginalY();

               Os::Printf(AilText("An image misaligned by 50 pixels in X and 20 pixels ")
                         AilText("in Y was loaded.\n\n"));
               Os::Printf(AilText("The image is found to be shifted by %.2f in X, ")
                         AilText("and %.2f in Y.\n"), x - OrgX, y - OrgY);
               Os::Printf(AilText("Model match score is %.1f percent.\n"), Score);
               Os::Printf(AilText("Press any key to end.\n\n"));
               Os::Getch();
               }
            else
               {
               Os::Printf(AilText("Error: Pattern not found properly.\n"));
               Os::Printf(AilText("Press any key to end.\n\n"));
               Os::Getch();
               }
            }
         else
            {
            Os::Printf(AilText("Error: Automatic model definition failed.\n"));
            Os::Printf(AilText("Press any key to end.\n\n"));
            Os::Getch();
            }

         // Remove the drawing offset.
         Gra::Context::DefaultContext().Drawing.OffsetX(0.0);
         Gra::Context::DefaultContext().Drawing.OffsetY(0.0);
         }

      void Run()
         {
         Os::Printf(AilText("\nGRAYSCALE PATTERN MATCHING:\n"));
         Os::Printf(AilText("---------------------------\n\n"));

         // Run the search at 0 degree example.
         SearchModelExample();

         // Run the search over 360 degrees example.
         SearchModelAngleRangeExample();

         // Run the search rotated model example.
         SearchModelAtAngleExample();

         // Run the automatic model allocation example.
         AutoAllocationModelExample();
         }

      // Find model in shifted version of the image example.
      class SearchModelData
         {
         public:
            // Source image file name.
            const ailstring FIND_IMAGE_FILE = Paths::Images + AilText("CircuitsBoard.mim");

            // Model position and size.
            const double FIND_MODEL_X_POS = 153;
            const double FIND_MODEL_Y_POS = 132;
            const double FIND_MODEL_WIDTH = 128;
            const double FIND_MODEL_HEIGHT = 128;

            const double FIND_MODEL_X_CENTER = FIND_MODEL_X_POS + (FIND_MODEL_WIDTH - 1) / 2.0;
            const double FIND_MODEL_Y_CENTER = FIND_MODEL_Y_POS + (FIND_MODEL_HEIGHT - 1) / 2.0;

            // Target image shifting values.
            const double FIND_SHIFT_X = 4.5;
            const double FIND_SHIFT_Y = 7.5;

            // Minimum match score to determine acceptability of model (default).
            const double FIND_MODEL_MIN_MATCH_SCORE = 70.0;

            // Minimum accuracy for the search.
            double FIND_MODEL_MIN_ACCURACY = 0.1;

            // Absolute value macro.
            double AbsoluteValue(double x)
               {
               return (((x) < 0.0) ? -(x) : (x));
               }
         };
      class SearchModelAngleRangeData
         {
         public:
            // Source image file name.
            const ailstring ROTATED_FIND_IMAGE_FILE = Paths::Images + AilText("CircuitsBoard.mim");

            // Image rotation values.
            double ROTATED_FIND_ROTATION_DELTA_ANGLE = 10;
            double ROTATED_FIND_ROTATION_ANGLE_STEP = 1;
            double ROTATED_FIND_RAD_PER_DEG = 0.01745329251;

            // Model position and size.
            double ROTATED_FIND_MODEL_X_POS = 153;
            double ROTATED_FIND_MODEL_Y_POS = 132;
            double ROTATED_FIND_MODEL_WIDTH = 128;
            double ROTATED_FIND_MODEL_HEIGHT = 128;

            double ROTATED_FIND_MODEL_X_CENTER = ROTATED_FIND_MODEL_X_POS + (ROTATED_FIND_MODEL_WIDTH - 1) / 2.0;
            double ROTATED_FIND_MODEL_Y_CENTER = ROTATED_FIND_MODEL_Y_POS + (ROTATED_FIND_MODEL_HEIGHT - 1) / 2.0;

            // Minimum accuracy for the search position.
            double ROTATED_FIND_MIN_POSITION_ACCURACY = 0.10;

            // Minimum accuracy for the search angle.
            double ROTATED_FIND_MIN_ANGLE_ACCURACY = 0.25;

            // Angle range to search.
            double ROTATED_FIND_ANGLE_DELTA_POS = ROTATED_FIND_ROTATION_DELTA_ANGLE;
            double ROTATED_FIND_ANGLE_DELTA_NEG = ROTATED_FIND_ROTATION_DELTA_ANGLE;

            // Calculate the rotated center of the model to compare the accuracy with
            // the center of the occurrence found during pattern matching.
            void RotateModelCenter(const Buf::Image& buffer,
                                   double* X,
                                   double* Y,
                                   double Angle)
               {
               int64_t bufSizeX = buffer.SizeX();
               int64_t bufSizeY = buffer.SizeY();

               double RadAngle = Angle * ROTATED_FIND_RAD_PER_DEG;
               double CosAngle = std::cos(RadAngle);
               double SinAngle = std::sin(RadAngle);

               double OffSetX = (bufSizeX - 1) / 2.0;
               double OffSetY = (bufSizeY - 1) / 2.0;

               *X = (ROTATED_FIND_MODEL_X_CENTER - OffSetX) * CosAngle +
                  (ROTATED_FIND_MODEL_Y_CENTER - OffSetY) * SinAngle + OffSetX;
               *Y = (ROTATED_FIND_MODEL_Y_CENTER - OffSetY) * CosAngle -
                  (ROTATED_FIND_MODEL_X_CENTER - OffSetX) * SinAngle + OffSetY;
               }


            // Calculate the absolute difference between the real angle
            // and the angle found.
            double CalculateAngleDist(double angle1, double angle2)
               {
               double dist = std::fabs(angle1 - angle2);

               while(dist >= 360.0)
                  dist -= 360.0;

               if(dist > 180.0)
                  dist = 360.0 - dist;

               return dist;
               }
         };
      class AutoAllocationModelData
         {
         public:
            // Source and target images file specifications.
            const ailstring AUTO_MODEL_IMAGE_FILE = Paths::Images + AilText("Wafer.mim");
            const ailstring AUTO_MODEL_TARGET_IMAGE_FILE = Paths::Images + AilText("WaferShifted.mim");

            // Model width and height.
            double AUTO_MODEL_WIDTH = 64;
            double AUTO_MODEL_HEIGHT = 64;
         };
   private:
      App::Application _application;
      Sys::System _system;
      Disp::Display _display;
   };

int MosMain()
   {
   try
      {
      MpatExample example;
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
