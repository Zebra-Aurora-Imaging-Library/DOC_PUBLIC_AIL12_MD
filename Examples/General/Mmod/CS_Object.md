---
title: "Mmod"
description: "This example demonstrates the usage of the Geometric Model Finder module."
ms.language: "C# Object"
---

# Mmod

> This example demonstrates the usage of the Geometric Model Finder module.

**Language:** C# Object

**Functions used:** `MappAlloc`, `MappFree`, `MappTimer`, `MbufFree`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraFree`, `MmodAlloc`, `MmodAllocResult`, `MmodControl`, `MmodDefine`, `MmodDraw`, `MmodFind`, `MmodFree`, `MmodGetResult`, `MmodPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Machining, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Geometric Model Finder, What's New, Older

```csharp
///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MMod.cs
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

using System;
using System.Collections.Generic;
using System.Data.SqlTypes;
using System.Text;

using Zebra.AuroraImagingObjectLibrary;

namespace MModExample
    {
    class MModExample : IDisposable
        {
        public MModExample()
            {
            _application = new App.Application(App.AllocInitFlags.Default);
            _system = new Sys.System(_application);
            _graphicContext = new Gra.Context(_system);
            _display = new Disp.Display(_system);
            }
        public void SingleModelExample()
            {
            // Restore the model image and display it.
            var ailImage = new Buf.Image(SingleModelData.SINGLE_MODEL_IMAGE, _system);
            _display.Select(ailImage);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            var graphicList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Allocate a Geometric Model Finder context.
            var ailSearchContext = new Mod.GeometricContext(_system);

            // Allocate a result buffer.
            var ailResult = new Mod.GeometricResult(_system);

            // Define the model.
            ailSearchContext.Define(ailImage, SingleModelData.MODEL_OFFSETX,
                      SingleModelData.MODEL_OFFSETY, SingleModelData.MODEL_SIZEX, SingleModelData.MODEL_SIZEY);

            // Set the search speed.
            ailSearchContext.Speed = Mod.Speed.VeryHigh;

            // Preprocess the search context.
            ailSearchContext.Preprocess();

            // Draw box and position it in the source image to show the model.
            Gra.Context.DefaultContext.Color = SingleModelData.ModelDrawColor;
            ailSearchContext.Models[0].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition, Mod.DrawControlFlag.Original);

            // Pause to show the model.
            Console.WriteLine("\nGEOMETRIC MODEL FINDER:");
            Console.WriteLine("-----------------------\n");
            Console.WriteLine("A model context was defined with the model in the displayed image.");
            Console.WriteLine("Press any key to continue.\n");
            Console.ReadKey(true);

            // Clear annotations.
            Gra.Context.DefaultContext.Clear(graphicList);

            // Load the single model target image.
            ailImage.Load(SingleModelData.SINGLE_MODEL_TARGET_IMAGE);

            // Dummy first call for bench measure purpose only (bench stabilization, 
            // cache effect, etc...). This first call is NOT required by the application.
            ailSearchContext.Find(ailImage, ailResult);

            // Reset the timer.
            _application.Timer.Global.Reset(synchronous:true);

            // Find the model.
            ailSearchContext.Find(ailImage, ailResult);

            // Read the find time.
            double time = _application.Timer.Global.Read(synchronous:true);

            // Get the number of models found.
            long numResults = ailResult.Number;

            // If a model was found above the acceptance threshold.
            if ((numResults >= 1) && (numResults <= SingleModelData.MODEL_MAX_OCCURRENCES))
                {
                var allResults = ailResult.AllOccurrences;
                var model = allResults.Indexes;
                var xPosition = allResults.PositionXs;
                var yPosition = allResults.PositionYs;
                var angle = allResults.Angles;
                var scale = allResults.Scales;
                var score = allResults.Scores;

                // Print the results for each model found.
                Console.WriteLine("The model was found in the target image:\n");
                Console.Write("Result   Model   X Position   Y Position   Angle   Scale   Score\n\n");

                for (var i = 0; i < numResults; i++)
                    {
                    Console.Write("{0,-9}{1,-8}{2,-13:0.00}{3,-13:0.00}{4,-8:0.00}{5,-8:0.00}{6,-5:0.00}%\n", i, model[i], xPosition[i], yPosition[i], angle[i], scale[i], score[i]);
                    }
                Console.Write("\nThe search time is {0:0.0} ms\n\n", time * 1000.0);

                // Draw edges, position and box over the occurrences that were found.
                for (var i = 0; i < numResults; i++)
                    {
                    Gra.Context.DefaultContext.Color = SingleModelData.ModelDrawColor;
                    ailResult.Occurrences[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawEdges | Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition,
                       Mod.DrawControlFlag.Default);
                    }
                }
            else
                {
                Console.Write("The model was not found or the number of models found is greater than\n");
                Console.Write("the specified maximum number of occurrence !\n\n");
                }

            // Wait for a key to be pressed.
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            ailResult?.Free();
            ailSearchContext?.Free();
            graphicList?.Free();
            ailImage?.Free();
            }
        public void MultipleModelExample()
            {
            var multipleModelsConfig = new MultipleModelsData();
            var modelsOffsetX   = multipleModelsConfig.MODELS_OFFSETX;
            var modelsOffsetY   = multipleModelsConfig.MODELS_OFFSETY;
            var modelsSizeX     = multipleModelsConfig.MODELS_SIZEX;
            var modelsSizeY     = multipleModelsConfig.MODELS_SIZEY;
            var modelsDrawColor = multipleModelsConfig.MODELS_DRAW_COLOR;

            // Restore the model image and display it.
            var ailImage = new Buf.Image(MultipleModelsData.MULTI_MODELS_IMAGE, _system);
            _display.Select(ailImage);

            // Allocate a graphic list to hold the subpixel annotations to draw.
            var graphicList = new Gra.List(_system);

            // Associate the graphic list to the display for annotations.
            _display.AssociatedGraphicList = graphicList;

            // Allocate a geometric model finder.
            var ailSearchContext = new Mod.GeometricContext (_system);

            // Allocate a result buffer.
            var ailResult = new Mod.GeometricResult(_system);

            // Define the models.
            for (var i = 0; i < MultipleModelsData.NUMBER_OF_MODELS; i++)
                {
                ailSearchContext.Define(ailImage, (double)modelsOffsetX[i], (double)modelsOffsetY[i],
                   (double)modelsSizeX[i], (double)modelsSizeY[i]);
                }

            // Set the desired search speed.
            ailSearchContext.Speed = Mod.Speed.VeryHigh;

            // Increase the smoothness for the edge extraction in the search context.
            ailSearchContext.Smoothness = 75;

            // Modify the acceptance and the certainty for all the models that were defined.
            ailSearchContext.AllModels.Acceptance(40);
            ailSearchContext.AllModels.Certainty(60);

            // Set the number of occurrences to 2 for all the models that were defined.
            ailSearchContext.AllModels.Number(2);

            if (MultipleModelsData.NUMBER_OF_MODELS > 1)
                {
                // Change the reference point of the second model.
                ailSearchContext.ModelByLabel(1).ReferenceX = MultipleModelsData.MODEL1_REFERENCEX;
                ailSearchContext.ModelByLabel(1).ReferenceY = MultipleModelsData.MODEL1_REFERENCEY;
                }
            if (MultipleModelsData.NUMBER_OF_MODELS > 2)
                {
                // Change the reference point of the third model.
                ailSearchContext.ModelByLabel(2).ReferenceX = MultipleModelsData.MODEL2_REFERENCEX;
                ailSearchContext.ModelByLabel(2).ReferenceY = MultipleModelsData.MODEL2_REFERENCEY;
                }

            // Preprocess the search context.
            ailSearchContext.Preprocess();

            // Draw boxes and positions in the source image to identify the models.
            for (var i = 0; i < MultipleModelsData.NUMBER_OF_MODELS; i++)
                {
                Gra.Context.DefaultContext.Color = modelsDrawColor[i];
                ailSearchContext.Models[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition,
                   Mod.DrawControlFlag.Original);
                }

            // Pause to show the models.
            Console.Write("A model context was defined with the models in the displayed image.\n");
            Console.Write("Press any key to continue.\n\n");
            Console.ReadKey(true);

            // Clear annotations.
            Gra.Context.DefaultContext.Clear(graphicList);

            // Load the complex target image.
            ailImage.Load(MultipleModelsData.MULTI_MODELS_TARGET_IMAGE);

            // Dummy first call for bench measure purpose only (bench stabilization, 
            // cache effect, etc...). This first call is NOT required by the application.
            ailSearchContext.Find(ailImage, ailResult);

            // Reset the timer.// Reset the timer.
            _application.Timer.Global.Reset(synchronous:true);

            // Find the model.
            ailSearchContext.Find(ailImage, ailResult);

            // Read the find time.
            double time = _application.Timer.Global.Read(synchronous:true);

            // Get the number of models found.
            var numResults = ailResult.Number;

            // If the models were found above the acceptance threshold.
            if ((numResults >= 1) && (numResults <= MultipleModelsData.MODELS_MAX_OCCURRENCES))
                {
                // Get the results for each model.
                var models = ailResult.AllOccurrences.Indexes;
                var xPosition = ailResult.AllOccurrences.PositionXs;
                var yPosition = ailResult.AllOccurrences.PositionYs;
                var angle = ailResult.AllOccurrences.Angles;
                var scale = ailResult.AllOccurrences.Scales;
                var score = ailResult.AllOccurrences.Scores;

                // Print information about the target image.
                Console.Write("The models were found in the target image although there is:\n");
                Console.Write("   Full rotation\n   Small scale change\n   Contrast variation\n");
                Console.Write("   Specular reflection\n   Occlusion\n   Multiple models\n");
                Console.Write("   Multiple occurrences\n\n");

                // Print the results for the found models.
                Console.Write("Result   Model   X Position   Y Position   Angle   Scale   Score\n\n");
                for (var i = 0; i < numResults; i++)
                    {
                    Console.Write("{0,-9}{1,-8}{2,-13:0.00}{3,-13:#.00}{4,-8:0.00}{5,-8:0.00}{6,-5:0.00}%\n", i, models[i], xPosition[i], yPosition[i], angle[i], scale[i], score[i]);
                    }
                Console.Write("\nThe search time is {0:0.0} ms\n\n", time * 1000.0);

                // Draw edges and positions over the occurrences that were found.
                for (var i = 0; i < numResults; i++)
                    {
                    Gra.Context.DefaultContext.Color = modelsDrawColor[(int)models[i]];
                    ailResult.Occurrences[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawEdges | Mod.DrawOperations.DrawPosition,
                       Mod.DrawControlFlag.Default);
                    }
                }
            else
                {
                Console.Write("The models were not found or the number of models found is greater than\n");
                Console.Write("the defined value of maximum occurrences !\n\n");
                }

            // Wait for a key to be pressed.
            Console.Write("Press any key to end.\n\n");
            Console.ReadKey(true);

            ailResult?.Free();
            ailSearchContext?.Free();
            graphicList?.Free();
            ailImage?.Free();
            }
        public void Run()
            {
            // Run the simple single model example. 
            SingleModelExample();
            // Run the complex multiple model example. 
            MultipleModelExample();
            }
        public void Dispose()
            {
            _display?.Free();
            _graphicContext?.Free();
            _system?.Free();
            _application?.Free();
            }
        public class SingleModelData
            {
            // Source image file specifications.
            public const string SINGLE_MODEL_IMAGE = Paths.Images + "SingleModel.mim";

            // Target image file specifications.
            public const string SINGLE_MODEL_TARGET_IMAGE = Paths.Images + "SingleTarget.mim";

            // Model specifications.
            public const double MODEL_OFFSETX = 176;
            public const double MODEL_OFFSETY = 136;
            public const double MODEL_SIZEX = 128;
            public const double MODEL_SIZEY = 128;
            public const int MODEL_MAX_OCCURRENCES = 16;

            public const int ModelDrawColor = Color8.Red;
            }
      public class MultipleModelsData
         {
         // Source image file specifications.  
         public const string MULTI_MODELS_IMAGE = Paths.Images + "MultipleModel.mim";

         // Target image file specifications.  
         public const string MULTI_MODELS_TARGET_IMAGE = Paths.Images + "MultipleTarget.mim";

         // Number of models.  
         public const int MODELS_MAX_OCCURRENCES = 16;
         public const int MODELS_ARRAY_SIZE = 3;
         public const int NUMBER_OF_MODELS = 3;

         // Model 1 specifications.  
         public const int MODEL0_OFFSETX = 34;
         public const int MODEL0_OFFSETY = 93;
         public const int MODEL0_SIZEX = 214;
         public const int MODEL0_SIZEY = 76;
         public const double MODEL0_DRAW_COLOR = Color8.Red;

         // Model 2 specifications.  
         public const int MODEL1_OFFSETX = 73;
         public const int MODEL1_OFFSETY = 232;
         public const int MODEL1_SIZEX = 150;
         public const int MODEL1_SIZEY = 154;
         public const int MODEL1_REFERENCEX = 23;
         public const int MODEL1_REFERENCEY = 127;
         public const double MODEL1_DRAW_COLOR = Color8.Green;

         // Model 3 specifications.  
         public const int MODEL2_OFFSETX = 308;
         public const int MODEL2_OFFSETY = 39;
         public const int MODEL2_SIZEX = 175;
         public const int MODEL2_SIZEY = 357;
         public const int MODEL2_REFERENCEX = 62;
         public const int MODEL2_REFERENCEY = 150;
         public const double MODEL2_DRAW_COLOR = Color8.Blue;

         // Models array specifications.  
         public List<int> MODELS_OFFSETX { get; } = new List<int> { MODEL0_OFFSETX, MODEL1_OFFSETX, MODEL2_OFFSETX };
         public List<int> MODELS_OFFSETY { get; } = new List<int> { MODEL0_OFFSETY, MODEL1_OFFSETY, MODEL2_OFFSETY };
         public List<int> MODELS_SIZEX { get; } = new List<int> { MODEL0_SIZEX, MODEL1_SIZEX, MODEL2_SIZEX };
         public List<int> MODELS_SIZEY { get; } = new List<int> { MODEL0_SIZEY, MODEL1_SIZEY, MODEL2_SIZEY };
         public List<double> MODELS_DRAW_COLOR { get; } = new List<double> { MODEL0_DRAW_COLOR, MODEL1_DRAW_COLOR, MODEL2_DRAW_COLOR };
         }
        private readonly App.Application _application;
        private readonly Sys.System _system;
        private readonly Disp.Display _display;
        private readonly Gra.Context _graphicContext;        
        }
    
    class Program
        {
        static void Main(string[] args)
            {
            try
                {
                using (var example = new MModExample())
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
