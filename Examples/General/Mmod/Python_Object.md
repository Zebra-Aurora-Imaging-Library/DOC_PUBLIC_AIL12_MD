---
title: "Mmod"
description: "This example demonstrates the usage of the Geometric Model Finder module."
ms.language: "Python Object"
---

# Mmod

> This example demonstrates the usage of the Geometric Model Finder module.

**Language:** Python Object

**Functions used:** `MappAlloc`, `MappFree`, `MappTimer`, `MbufFree`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraFree`, `MmodAlloc`, `MmodAllocResult`, `MmodControl`, `MmodDefine`, `MmodDraw`, `MmodFind`, `MmodFree`, `MmodGetResult`, `MmodPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Machining, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Geometric Model Finder, What's New, Older

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
##########################################################################
#
# File name: MMod.py
#
# Description: This program uses the Geometric Model Finder module to define geometric 
#              models and searches for these models in a target image. A simple single 
#              model example (1 model, 1 occurrence, good search conditions) is  
#              presented first, followed by a more complex example (multiple models, 
#              multiple occurrences in a complex scene with bad search conditions).
#
# (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
# All Rights Reserved

from ZebraAuroraImagingObjectLibrary12 import *

class MModExample(object):

   def __init__(self):
      self._application = App.Application(App.AllocInitFlags.Default)
      self._system = Sys.System(self._application)
      self._graphicContext = Gra.Context(self._system)
      self._display = Disp.Display(self._system)
       
   def __enter__(self):
      return self

   def Run(self):
      # Run the simple single model example. 
      self.SingleModelExample()

      # Run the complex multiple model example. 
      self.MultipleModelExample()

   def __exit__(self, exc_type, exc_value, tb):
      self._display.Free() if self._display is not None else None
      self._graphicContext.Free() if self._graphicContext is not None else None
      self._system.Free() if self._system is not None else None
      self._application.Free() if self._application is not None else None
      
   class MultipleModelsData:
      # Source image file specifications.  
      MULTI_MODELS_IMAGE = Paths.Images + "MultipleModel.mim"

      # Target image file specifications.  
      MULTI_MODELS_TARGET_IMAGE = Paths.Images + "MultipleTarget.mim"

      # Number of models.  
      MODELS_MAX_OCCURRENCES = 16
      MODELS_ARRAY_SIZE = 3
      NUMBER_OF_MODELS = 3

      # Model 1 specifications.  
      MODEL0_OFFSETX = 34
      MODEL0_OFFSETY = 93
      MODEL0_SIZEX = 214
      MODEL0_SIZEY = 76
      MODEL0_DRAW_COLOR = Color8.Red

      # Model 2 specifications.  
      MODEL1_OFFSETX = 73
      MODEL1_OFFSETY = 232
      MODEL1_SIZEX = 150
      MODEL1_SIZEY = 154
      MODEL1_REFERENCEX = 23
      MODEL1_REFERENCEY = 127
      MODEL1_DRAW_COLOR = Color8.Green

      # Model 3 specifications.  
      MODEL2_OFFSETX = 308
      MODEL2_OFFSETY = 39
      MODEL2_SIZEX = 175
      MODEL2_SIZEY = 357
      MODEL2_REFERENCEX = 62
      MODEL2_REFERENCEY = 150
      MODEL2_DRAW_COLOR = Color8.Blue

      # Models array specifications.  
      MODELS_OFFSETX = [ MODEL0_OFFSETX, MODEL1_OFFSETX, MODEL2_OFFSETX ]
      MODELS_OFFSETY = [ MODEL0_OFFSETY, MODEL1_OFFSETY, MODEL2_OFFSETY ]
      MODELS_SIZEX = [ MODEL0_SIZEX, MODEL1_SIZEX, MODEL2_SIZEX ]
      MODELS_SIZEY = [ MODEL0_SIZEY, MODEL1_SIZEY, MODEL2_SIZEY ]
      MODELS_DRAW_COLOR = [ MODEL0_DRAW_COLOR, MODEL1_DRAW_COLOR, MODEL2_DRAW_COLOR ]  

   class SingleModelData:
      # Source image file specifications.
       SINGLE_MODEL_IMAGE = Paths.Images + "SingleModel.mim"

       # Target image file specifications.
       SINGLE_MODEL_TARGET_IMAGE = Paths.Images + "SingleTarget.mim"

       # Model specifications.
       MODEL_OFFSETX = 176
       MODEL_OFFSETY = 136
       MODEL_SIZEX = 128
       MODEL_SIZEY = 128
       MODEL_MAX_OCCURRENCES = 16

       ModelDrawColor = Color8.Red

   def SingleModelExample(self):
      singleModelConfig = self.SingleModelData()

      # Restore the model image and display it.
      ailImage = Buf.Image(singleModelConfig.SINGLE_MODEL_IMAGE, self._system)
      self._display.Select(ailImage)

      # Allocate a graphic list to hold the subpixel annotations to draw.
      graphicList = Gra.List(self._system)

      # Associate the graphic list to the display for annotations.
      self._display.AssociatedGraphicList = graphicList

      # Allocate a Geometric Model Finder context.
      ailSearchContext = Mod.GeometricContext(self._system)

      # Allocate a result buffer.
      ailResult = Mod.GeometricResult(self._system)

      # Define the model.
      ailSearchContext.Define(ailImage, singleModelConfig.MODEL_OFFSETX,
                  singleModelConfig.MODEL_OFFSETY, singleModelConfig.MODEL_SIZEX, singleModelConfig.MODEL_SIZEY)

      # Set the search speed.
      ailSearchContext.Speed = Mod.Speed.VeryHigh

      # Preprocess the search context.
      ailSearchContext.Preprocess()

      # Draw box and position it in the source image to show the model.
      Gra.Context.DefaultContext.Color = singleModelConfig.ModelDrawColor
      ailSearchContext.Models[0].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition, Mod.DrawControlFlag.Original)

      # Pause to show the model.
      print("\nGEOMETRIC MODEL FINDER:")
      print("-----------------------\n")
      print("A model context was defined with the model in the displayed image.")
      print("Press any key to continue.\n")
      Os.Getch()

      # Clear annotations.
      Gra.Context.DefaultContext.Clear(graphicList)

      # Load the single model target image.
      ailImage.Load(singleModelConfig.SINGLE_MODEL_TARGET_IMAGE)

      # Dummy first call for bench measure purpose only (bench stabilization, 
      # cache effect, etc...). This first call is NOT required by the application.
      ailSearchContext.Find(ailImage, ailResult)

      # Reset the timer.
      self._application.Timer.Global.Reset(synchronous=True)

      # Find the model.
      ailSearchContext.Find(ailImage, ailResult)

      # Read the find time.
      time = self._application.Timer.Global.Read(synchronous=True)

      # Get the number of models found.
      numResults = ailResult.Number

      # If a model was found above the acceptance threshold.
      if ((numResults >= 1) and (numResults <= singleModelConfig.MODEL_MAX_OCCURRENCES)):
         allResults = ailResult.AllOccurrences
         model = allResults.Indexes
         xPosition = allResults.PositionXs
         yPosition = allResults.PositionYs
         angle = allResults.Angles
         scale = allResults.Scales
         score = allResults.Scores

         # Print the results for each model found.
         print("The model was found in the target image:\n")
         print("Result   Model   X Position   Y Position   Angle   Scale   Score\n")

         for i in range(numResults):
            print(f"{i:<9}{model[i]:<8}{xPosition[i]:<13.2f}{yPosition[i]:<13.2f}"
                  f"{angle[i]:<8.2f}{scale[i]:<8.2f}{score[i]:<5.2f}%")
         
         print(f"\nThe search time is {time * 1000.0:.1f} ms\n")

         # Draw edges, position and box over the occurrences that were found.
         for i in range(numResults):
            Gra.Context.DefaultContext.Color = singleModelConfig.ModelDrawColor
            ailResult.Occurrences[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawEdges | Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition, Mod.DrawControlFlag.Default)
            
      else:            
         print("The model was not found or the number of models found is greater than")
         print("the specified maximum number of occurrence !\n")
         
      # Wait for a key to be pressed.
      print("Press any key to continue.\n")
      Os.Getch()

      ailResult.Free()
      ailSearchContext.Free()
      graphicList.Free()
      ailImage.Free()

   def MultipleModelExample(self):
      multipleModelsConfig = self.MultipleModelsData()

      modelsOffsetX   = multipleModelsConfig.MODELS_OFFSETX
      modelsOffsetY   = multipleModelsConfig.MODELS_OFFSETY
      modelsSizeX     = multipleModelsConfig.MODELS_SIZEX
      modelsSizeY     = multipleModelsConfig.MODELS_SIZEY
      modelsDrawColor = multipleModelsConfig.MODELS_DRAW_COLOR

      # Restore the model image and display it.
      ailImage = Buf.Image(multipleModelsConfig.MULTI_MODELS_IMAGE, self._system)
      self._display.Select(ailImage)

      # Allocate a graphic list to hold the subpixel annotations to draw.
      graphicList = Gra.List(self._system)

      # Associate the graphic list to the display for annotations.
      self._display.AssociatedGraphicList = graphicList

      # Allocate a geometric model finder.
      ailSearchContext = Mod.GeometricContext (self._system)

      # Allocate a result buffer.
      ailResult = Mod.GeometricResult(self._system)

      # Define the models.
      for i in range(multipleModelsConfig.NUMBER_OF_MODELS):
         ailSearchContext.Define(ailImage, modelsOffsetX[i], modelsOffsetY[i], modelsSizeX[i], modelsSizeY[i])

      # Set the desired search speed.
      ailSearchContext.Speed = Mod.Speed.VeryHigh

      # Increase the smoothness for the edge extraction in the search context.
      ailSearchContext.Smoothness = 75

      # Modify the acceptance and the certainty for all the models that were defined.
      ailSearchContext.AllModels.Acceptance(40)
      ailSearchContext.AllModels.Certainty(60)

      # Set the number of occurrences to 2 for all the models that were defined.
      ailSearchContext.AllModels.Number(2)

      if (multipleModelsConfig.NUMBER_OF_MODELS > 1):
         # Change the reference point of the second model.
         ailSearchContext.ModelByLabel(1).ReferenceX = multipleModelsConfig.MODEL1_REFERENCEX
         ailSearchContext.ModelByLabel(1).ReferenceY = multipleModelsConfig.MODEL1_REFERENCEY
      
      if (multipleModelsConfig.NUMBER_OF_MODELS > 2):
         # Change the reference point of the third model.
         ailSearchContext.ModelByLabel(2).ReferenceX = multipleModelsConfig.MODEL2_REFERENCEX
         ailSearchContext.ModelByLabel(2).ReferenceY = multipleModelsConfig.MODEL2_REFERENCEY

      # Preprocess the search context.
      ailSearchContext.Preprocess()

      # Draw boxes and positions in the source image to identify the models.
      for i in range(multipleModelsConfig.NUMBER_OF_MODELS):
         Gra.Context.DefaultContext.Color = modelsDrawColor[i]
         ailSearchContext.Models[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawBox | Mod.DrawOperations.DrawPosition, Mod.DrawControlFlag.Original)

      # Pause to show the models.
      print("A model context was defined with the models in the displayed image.")
      print("Press any key to continue.\n")
      Os.Getch()

      # Clear annotations.
      Gra.Context.DefaultContext.Clear(graphicList)

      # Load the complex target image.
      ailImage.Load(multipleModelsConfig.MULTI_MODELS_TARGET_IMAGE)

      # Dummy first call for bench measure purpose only (bench stabilization, 
      # cache effect, etc...). This first call is NOT required by the application.
      ailSearchContext.Find(ailImage, ailResult)

      # Reset the timer.
      self._application.Timer.Global.Reset(synchronous=True)

      # Find the model.
      ailSearchContext.Find(ailImage, ailResult)

      # Read the find time.
      time = self._application.Timer.Global.Read(synchronous=True)

      # Get the number of models found.
      numResults = ailResult.Number

      # If the models were found above the acceptance threshold.
      if ((numResults >= 1) and (numResults <= multipleModelsConfig.MODELS_MAX_OCCURRENCES)):
         # Get the results for each model.
         models = ailResult.AllOccurrences.Indexes
         xPosition = ailResult.AllOccurrences.PositionXs
         yPosition = ailResult.AllOccurrences.PositionYs
         angle = ailResult.AllOccurrences.Angles
         scale = ailResult.AllOccurrences.Scales
         score = ailResult.AllOccurrences.Scores

         # Print information about the target image.
         print("The models were found in the target image although there is:")
         print("   Full rotation\n   Small scale change\n   Contrast variation")
         print("   Specular reflection\n   Occlusion\n   Multiple models")
         print("   Multiple occurrences\n")

         # Print the results for the found models.
         print("Result   Model   X Position   Y Position   Angle   Scale   Score\n")
         for i in range(numResults):
            print(f"{i:<9}{models[i]:<8}{xPosition[i]:<13.2f}{yPosition[i]:<13.2f}"
                     f"{angle[i]:<8.2f}{scale[i]:<8.2f}{score[i]:<5.2f}%")
            
         print(f"\nThe search time is {time * 1000.0:.1f} ms\n")

         # Draw edges and positions over the occurrences that were found.
         for i in range(numResults):
            Gra.Context.DefaultContext.Color = modelsDrawColor[models[i]]
            ailResult.Occurrences[i].Draw(Gra.Context.DefaultContext, graphicList, Mod.DrawOperations.DrawEdges | Mod.DrawOperations.DrawPosition, Mod.DrawControlFlag.Default)
      else:
         print("The models were not found or the number of models found is greater than")
         print("the defined value of maximum occurrences !\n")


      # Wait for a key to be pressed.
      print("Press any key to end.\n")
      Os.Getch()

      ailResult.Free()
      ailSearchContext.Free()
      graphicList.Free()
      ailImage.Free()

if __name__ == "__main__":
   try:
      with MModExample() as example:
         example.Run()
   except AIOLException as exception:
      print("Encountered an exception during the example.")
      print("The function {} threw the following exception:".format(exception.Function))
      print("   {}\n".format(exception.Message))
      print("Press any key to exit.")
      Os.Getch()

```
