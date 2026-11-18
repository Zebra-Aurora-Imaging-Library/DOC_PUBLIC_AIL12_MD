---
title: "Mmod"
description: "This example demonstrates the usage of the Geometric Model Finder module."
ms.language: "C++ Object"
---

# Mmod

> This example demonstrates the usage of the Geometric Model Finder module.

**Language:** C++ Object

**Functions used:** `MappAlloc`, `MappFree`, `MappTimer`, `MbufFree`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraFree`, `MmodAlloc`, `MmodAllocResult`, `MmodControl`, `MmodDefine`, `MmodDraw`, `MmodFind`, `MmodFree`, `MmodGetResult`, `MmodPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Machining, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Geometric Model Finder, What's New, Older

```cpp
///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MMod.cpp
//
// Description: This program uses the Geometric Model Finder module to define geometric 
//              models and searches for these models in a target image. A simple single 
//              model example (1 model, 1 occurrence, good search conditions) is  
//              presented first, followed by a more complex example (multiple models, 
//              multiple occurrences in a complex scene with bad search conditions).
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////
#include <AIOL.h>

using namespace Zebra::AuroraImagingObjectLibrary;

class MmodExample
   {
   public:
      MmodExample()
         : _application(App::AllocInitFlags::Default)
         , _system(_application)
         , _display(_system)
         , _graphicContext(_system)
         {}

      ~MmodExample() = default;

      void Run()
         {
         SingleModelExample();
         MultipleModelsExample();
         }
      class SingleModelData
         {
         public:
            // Source image file specifications.
            const ailstring SINGLE_MODEL_IMAGE = Paths::Images + AilText("SingleModel.mim");
            
            // Target image file specifications.
            const ailstring SINGLE_MODEL_TARGET_IMAGE = Paths::Images + AilText("SingleTarget.mim");

            // Model specifications.
            const double MODEL_OFFSETX = 176;
            const double MODEL_OFFSETY = 136;
            const double MODEL_SIZEX = 128;
            const double MODEL_SIZEY = 128;
            const int MODEL_MAX_OCCURRENCES = 16;
            
            const int ModelDrawColor = Color8::Red;
         };
      class MultipleModelsData
         {
         public: 
            // Source image file specifications.
            const ailstring MULTI_MODELS_IMAGE = Paths::Images + AilText("MultipleModel.mim");
            
            // Target image file specifications.
            const ailstring MULTI_MODELS_TARGET_IMAGE = Paths::Images + AilText("MultipleTarget.mim");

            // Number of models.
            const int MODELS_MAX_OCCURRENCES = 16;
            const int MODELS_ARRAY_SIZE = 3;
            const int NUMBER_OF_MODELS = 3;

            // Model 1 specifications.
            const int MODEL0_OFFSETX = 34;
            const int MODEL0_OFFSETY = 93;
            const int MODEL0_SIZEX = 214;
            const int MODEL0_SIZEY = 76;
            const double MODEL0_DRAW_COLOR = Color8::Red;
            
            // Model 2 specifications.
            const int  MODEL1_OFFSETX = 73;
            const int  MODEL1_OFFSETY = 232;
            const int  MODEL1_SIZEX = 150;
            const int  MODEL1_SIZEY = 154;
            const int  MODEL1_REFERENCEX = 23;
            const int  MODEL1_REFERENCEY = 127;
            const double  MODEL1_DRAW_COLOR = Color8::Green;
            
            // Model 3 specifications.
            const int  MODEL2_OFFSETX = 308;
            const int  MODEL2_OFFSETY = 39;
            const int  MODEL2_SIZEX = 175;
            const int  MODEL2_SIZEY = 357;
            const int  MODEL2_REFERENCEX = 62;
            const int  MODEL2_REFERENCEY = 150;
            const double  MODEL2_DRAW_COLOR = Color8::Blue;
            
            // Models array specifications.
            std::vector<int64_t> MODELS_OFFSETX = {MODEL0_OFFSETX, MODEL1_OFFSETX, MODEL2_OFFSETX};
            std::vector<int64_t> MODELS_OFFSETY{MODEL0_OFFSETY, MODEL1_OFFSETY, MODEL2_OFFSETY};
            std::vector<int64_t> MODELS_SIZEX{MODEL0_SIZEX, MODEL1_SIZEX, MODEL2_SIZEX};
            std::vector<int64_t> MODELS_SIZEY{MODEL0_SIZEY, MODEL1_SIZEY, MODEL2_SIZEY};
            std::vector<double> MODELS_DRAW_COLOR{MODEL0_DRAW_COLOR, MODEL1_DRAW_COLOR, MODEL2_DRAW_COLOR};
         };
   private:
      App::Application _application;
      Sys::System _system;
      Buf::Image _image;
      Disp::Display _display;
      Gra::Context _graphicContext;
           
      void SingleModelExample()
         {
         SingleModelData singleModelConfig;         

         // Restore the model image and display it.
         Buf::Image ailImage(singleModelConfig.SINGLE_MODEL_IMAGE, _system);
         _display.Select(ailImage);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List  graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);

         // Allocate a Geometric Model Finder context.
         Mod::GeometricContext ailSearchContext(_system);

         // Allocate a result buffer.
         Mod::GeometricResult ailResult(_system);

         // Define the model.
         ailSearchContext.Define(ailImage, singleModelConfig.MODEL_OFFSETX,
                   singleModelConfig.MODEL_OFFSETY, singleModelConfig.MODEL_SIZEX, singleModelConfig.MODEL_SIZEY);

         // Set the search speed.
         ailSearchContext.Speed(Mod::Speed::VeryHigh);

         // Preprocess the search context.
         ailSearchContext.Preprocess();

         // Draw box and position it in the source image to show the model.
         Gra::Context::DefaultContext().Color(singleModelConfig.ModelDrawColor);
         ailSearchContext.Models[0].Draw(Gra::Context::DefaultContext(), graphicList, Mod::DrawOperations::DrawBox + Mod::DrawOperations::DrawPosition, Mod::DrawControlFlag::Original);

         // Pause to show the model.
         Os::Printf(AilText("\nGEOMETRIC MODEL FINDER:\n"));
         Os::Printf(AilText("-----------------------\n\n"));
         Os::Printf(AilText("A model context was defined with "));
         Os::Printf(AilText("the model in the displayed image.\n"));
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Clear annotations.
         Gra::Context::DefaultContext().Clear(graphicList);

         // Load the single model target image.
         ailImage.Load(singleModelConfig.SINGLE_MODEL_TARGET_IMAGE);

         // Dummy first call for bench measure purpose only (bench stabilization, 
         // cache effect, etc...). This first call is NOT required by the application.
         ailSearchContext.Find(ailImage, ailResult);

         // Reset the timer.
         _application.Timer.Global.Reset(true);

         // Find the model.
         ailSearchContext.Find(ailImage, ailResult);

         // Read the find time.
         double Time = _application.Timer.Global.Read(true);

         // Get the number of models found.
         int64_t numResults = ailResult.Number();

         // If a model was found above the acceptance threshold.
         if((numResults >= 1) && (numResults <= singleModelConfig.MODEL_MAX_OCCURRENCES))
            {
            // Get the results of the single model.
            std::vector<int64_t> model;
            std::vector<double> xPosition;
            std::vector<double> yPosition;
            std::vector<double> angle;
            std::vector<double> scale;
            std::vector<double> score;

            auto allResults = ailResult.AllOccurrences();
            allResults.Indexes(model);
            allResults.PositionXs(xPosition);
            allResults.PositionYs(yPosition);
            allResults.Angles(angle);
            allResults.Scales(scale);
            allResults.Scores(score);

            // Print the results for each model found.
            Os::Printf(AilText("The model was found in the target image:\n\n"));
            Os::Printf(AilText("Result   Model   X Position   Y Position   ")
               AilText("Angle   Scale   Score\n\n"));
            for(auto i = 0; i < numResults; i++)
               {
               Os::Printf(AilText("%-9d%-8d%-13.2f%-13.2f%-8.2f%-8.2f%-5.2f%%\n"),
                  i, (int)model[i], xPosition[i], yPosition[i],
                  angle[i], scale[i], score[i]);
               }
            Os::Printf(AilText("\nThe search time is %.1f ms\n\n"), Time * 1000.0);

            // Draw edges, position and box over the occurrences that were found.
            for(auto i = 0; i < numResults; i++)
               {
               Gra::Context::DefaultContext().Color(singleModelConfig.ModelDrawColor);
               ailResult.Occurrences[i].Draw(Gra::Context::DefaultContext(), graphicList, Mod::DrawOperations::DrawEdges + Mod::DrawOperations::DrawBox + Mod::DrawOperations::DrawPosition,
                  Mod::DrawControlFlag::Default);
               }
            }
         else
            {
            Os::Printf(AilText("The model was not found or the number of models ")
               AilText("found is greater than\n"));
            Os::Printf(AilText("the specified maximum number of occurrence !\n\n"));
            }

         // Wait for a key to be pressed.
         MosPrintf(AIL_TEXT("Press any key to continue.\n\n"));
         MosGetch();
         }

      void MultipleModelsExample()
         {
         MultipleModelsData multipleModelsConfig;
         std::vector<int64_t>  models(multipleModelsConfig.MODELS_MAX_OCCURRENCES);         // Model indices.
         std::vector<int64_t>  modelsOffsetX(multipleModelsConfig.MODELS_ARRAY_SIZE);       // Model X offsets array.   
         std::vector<int64_t>  modelsOffsetY(multipleModelsConfig.MODELS_ARRAY_SIZE);       // Model Y offsets array.   
         std::vector<int64_t>  modelsSizeX(multipleModelsConfig.MODELS_ARRAY_SIZE);         // Model X sizes array.     
         std::vector<int64_t>  modelsSizeY(multipleModelsConfig.MODELS_ARRAY_SIZE);         // Model Y sizes array.     
         std::vector<double>   score(multipleModelsConfig.MODELS_MAX_OCCURRENCES);          // Model correlation scores.
         std::vector<double>   xPosition(multipleModelsConfig.MODELS_MAX_OCCURRENCES);      // Model X positions.
         std::vector<double>   yPosition(multipleModelsConfig.MODELS_MAX_OCCURRENCES);      // Model X positions.
         std::vector<double>   angle(multipleModelsConfig.MODELS_MAX_OCCURRENCES);          // Model occurrence angles. 
         std::vector<double>   scale(multipleModelsConfig.MODELS_MAX_OCCURRENCES);          // Model occurrence scales.

         std::vector<double> modelsDrawColor(multipleModelsConfig.MODELS_ARRAY_SIZE); // Model drawing colors.

         modelsOffsetX = multipleModelsConfig.MODELS_OFFSETX;
         modelsOffsetY = multipleModelsConfig.MODELS_OFFSETY;
         modelsSizeX = multipleModelsConfig.MODELS_SIZEX;
         modelsSizeY = multipleModelsConfig.MODELS_SIZEY;
         modelsDrawColor = multipleModelsConfig.MODELS_DRAW_COLOR;

         // Restore the model image and display it.
         Buf::Image ailImage(multipleModelsConfig.MULTI_MODELS_IMAGE, _system);
         _display.Select(ailImage);

         // Allocate a graphic list to hold the subpixel annotations to draw.
         Gra::List graphicList(_system);

         // Associate the graphic list to the display for annotations.
         _display.AssociatedGraphicList(graphicList);

         // Allocate a geometric model finder.
         Mod::GeometricContext ailSearchContext(_system);

         // Allocate a result buffer.
         Mod::GeometricResult ailResult(_system);

         // Define the models.
         for(auto i = 0; i< multipleModelsConfig.NUMBER_OF_MODELS; i++)
            {
            ailSearchContext.Define(ailImage, (double)modelsOffsetX[i], (double)modelsOffsetY[i],
               (double)modelsSizeX[i], (double)modelsSizeY[i]);
            }

         // Set the desired search speed.
         ailSearchContext.Speed(Mod::Speed::VeryHigh);

         // Increase the smoothness for the edge extraction in the search context.
         ailSearchContext.Smoothness(75);

         // Modify the acceptance and the certainty for all the models that were defined.
         ailSearchContext.AllModels().Acceptance(40);
         ailSearchContext.AllModels().Certainty(60);

         // Set the number of occurrences to 2 for all the models that were defined.
         ailSearchContext.AllModels().Number(2);

         if(multipleModelsConfig.NUMBER_OF_MODELS > 1)
            {
            // Change the reference point of the second model.
            ailSearchContext.ModelByLabel(1).ReferenceX(multipleModelsConfig.MODEL1_REFERENCEX);
            ailSearchContext.ModelByLabel(1).ReferenceY(multipleModelsConfig.MODEL1_REFERENCEY);
            }
         if(multipleModelsConfig.NUMBER_OF_MODELS > 2)
            {
            // Change the reference point of the third model.
            ailSearchContext.ModelByLabel(2).ReferenceX(multipleModelsConfig.MODEL2_REFERENCEX);
            ailSearchContext.ModelByLabel(2).ReferenceY(multipleModelsConfig.MODEL2_REFERENCEY);
            }

         // Preprocess the search context.
         ailSearchContext.Preprocess();

         // Draw boxes and positions in the source image to identify the models.
         for(auto i = 0; i < multipleModelsConfig.NUMBER_OF_MODELS; i++)
            {
            Gra::Context::DefaultContext().Color(modelsDrawColor[i]);
            ailSearchContext.Models[i].Draw(Gra::Context::DefaultContext(), graphicList, Mod::DrawOperations::DrawBox + Mod::DrawOperations::DrawPosition,
               Mod::DrawControlFlag::Original);
            }

         // Pause to show the models.
         Os::Printf(AilText("A model context was defined with the ")
            AilText("models in the displayed image.\n"));
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         // Clear annotations.
         Gra::Context::DefaultContext().Clear(graphicList);

         // Load the complex target image.
         ailImage.Load(multipleModelsConfig.MULTI_MODELS_TARGET_IMAGE);
         
         // Dummy first call for bench measure purpose only (bench stabilization, 
         // cache effect, etc...). This first call is NOT required by the application.
         ailSearchContext.Find(ailImage, ailResult);

         // Reset the timer.// Reset the timer.
         _application.Timer.Global.Reset(true);

         // Find the model.
         ailSearchContext.Find(ailImage, ailResult);

         // Read the find time.
         double Time = _application.Timer.Global.Read(true);

         // Get the number of models found.
         int64_t numResults = ailResult.Number();

         // If the models were found above the acceptance threshold.
         if((numResults >= 1) && (numResults <= multipleModelsConfig.MODELS_MAX_OCCURRENCES))
            {
            // Get the results for each model.
            auto allResults = ailResult.AllOccurrences();
            allResults .Indexes(models);
            allResults .PositionXs(xPosition);
            allResults .PositionYs(yPosition);
            allResults .Angles(angle);
            allResults .Scales(scale);
            allResults .Scores(score);

            // Print information about the target image.
            Os::Printf(AilText("The models were found in the target "));
            Os::Printf(AilText("image although there is:\n   "));
            Os::Printf(AilText("Full rotation\n   Small scale change\n   "));
            Os::Printf(AilText("Contrast variation\n   Specular reflection\n   "));
            Os::Printf(AilText("Occlusion\n   Multiple models\n"));
            Os::Printf(AilText("   Multiple occurrences\n\n"));

            // Print the results for the found models.
            Os::Printf(AilText("Result   Model   X Position   Y Position   ")
               AIL_TEXT("Angle   Scale   Score\n\n"));
            for(auto i = 0; i < numResults; i++)
               {
               Os::Printf(AilText("%-9d%-8d%-13.2f%-13.2f%-8.2f%-8.2f%-5.2f%%\n"),
                  i, (int)models[i], xPosition[i], yPosition[i],
                  angle[i], scale[i], score[i]);
               }
            Os::Printf(AilText("\nThe search time is %.1f ms\n\n"), Time * 1000.0);

            // Draw edges and positions over the occurrences that were found.
            for(auto i = 0; i < numResults; i++)
               {
               Gra::Context::DefaultContext().Color(modelsDrawColor[models[i]]);
               ailResult.Occurrences[i].Draw(Gra::Context::DefaultContext(), graphicList, Mod::DrawOperations::DrawEdges + Mod::DrawOperations::DrawPosition,
                  Mod::DrawControlFlag::Default);
               }
            }
         else
            {
            Os::Printf(AilText("The models were not found or the number of ")
               AilText("models found is greater than\n"));
            Os::Printf(AilText("the defined value of maximum occurrences !\n\n"));
            }

         // Wait for a key to be pressed.
         Os::Printf(AilText("Press any key to end.\n\n"));
         Os::Getch();
         }
   };

int MosMain()
   {
   try
      {
      MmodExample example;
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
