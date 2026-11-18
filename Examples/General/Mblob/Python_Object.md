---
title: "Mblob"
description: "This example uses the Blob module to analyze an image of some nuts and bolts."
ms.language: "Python Object"
---

# Mblob

> This example uses the Blob module to analyze an image of some nuts and bolts.

**Language:** Python Object

**Functions used:** `MappAlloc`, `MappFree`, `MblobAlloc`, `MblobAllocResult`, `MblobCalculate`, `MblobControl`, `MblobDraw`, `MblobFree`, `MblobGetResult`, `MblobSelect`, `MbufAlloc2d`, `MbufFree`, `MbufInquire`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraFree`, `MimBinarize`, `MimClose`, `MimOpen`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Applications, Counting, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Blob Analysis, What's New, Older

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
##########################################################################
#
# File name: Mblob.py
#
# Synopsis:  This program loads an image of some nuts, bolts and washers,
#            determines the number of each of these, finds and marks
#            their center of gravity using the Blob analysis module.
#
# (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
# All Rights Reserved

from ZebraAuroraImagingObjectLibrary12 import *


class MblobExample(object):

   def __init__(self):
      self._application = App.Application(App.AllocInitFlags.Default)
      self._system = Sys.System(self._application)
      self._graphicContext = Gra.Context(self._system)
      self._display = Disp.Display(self._system)
      self._imageFile = Paths.Images + "BoltsNutsWashers.mim"  
      self._imageThresholdValue = 26
      self._minBlobArea = 50
      self._maxBlobArea = 50000
      self._minBlobRadius = 3
      self._minCompacteness = 1.5
      self._image = Buf.Image()
      self._binImage = Buf.Image()
      self._blobContext = Blob.Context()
      self._blobResult = Blob.Result()
      self._graphicsList = Gra.List()
       
   def __enter__(self):
      return self

   def Run(self):
      # Restore source image into image buffer. 
      self._image.Restore(self._imageFile, self._system)

      # Allocate a graphic list to hold the subpixel annotations to draw. 
      self._graphicsList.Alloc(self._system)
      
      # Associate the graphic list to the display for annotations. 
      self._display.AssociatedGraphicList = self._graphicsList
      
      # Display the image buffer.
      self._display.Select(self._image)

      # Allocate a binary image buffer for fast processing. 
      self._binImage.Alloc(self._system, 1, self._image.SizeX, self._image.SizeY, Buf.AllocType.Unsigned1, Buf.AllocAttributes.Proc)

      # Pause to show the original image.
      print("\nBLOB ANALYSIS:")
      print("--------------\n")
      print("This program determines the number of bolts, nuts and washers")
      print("in the image and finds their center of gravity.")
      print("Press any key to continue.\n")
      
      Os.Getch()

      # Binarize image. 
      Im.Binarize(self._image, self._binImage, Im.BinarizeConditionAndThreshModes.Fixed + Im.BinarizeConditionAndThreshModes.GreaterOrEqual, self._imageThresholdValue, 0)
 
      # Remove small particles and then remove small holes. 
      Im.Open(self._binImage, self._binImage, self._minBlobRadius, Im.OpenProcMode.Binary)
      Im.Close(self._binImage, self._binImage, self._minBlobRadius, Im.CloseProcMode.Binary)
  

      # Allocate a context.
      self._blobContext.Alloc(self._system)
      
      # Enable the Center Of Gravity feature calculation. 
      self._blobContext.CenterOfGravityBinary = Blob.CenterOfGravity.Enable
      
      # Allocate a blob result buffer.
      self._blobResult.Alloc(self._system)
      
      # Calculate selected features for each blob.  
      self._blobContext.Calculate(self._binImage, Buf.Image.NullImage, self._blobResult)
      
      # Exclude blobs whose area is too small.  
      self._blobResult.Exclude(Blob.SelectionCriterions.Area, Blob.SelectCondition.LessOrEqual, self._minBlobArea)
         
      # Get the total number of selected blobs.
      totalBlobs = self._blobResult.Number
      print("There are {} objects and their centers of gravity are:".format(totalBlobs)) 

      # Read the blob's center of gravity.
      cogX = self._blobResult.Included().CenterOfGravityXBinaries
      cogY = self._blobResult.Included().CenterOfGravityYBinaries
      
      # Print the center of gravity of each blob.
      for n in range(totalBlobs):
         print(f"Blob #{int(n)}: X={cogX[n]:5.1f}, Y={cogY[n]:5.1f}")

      # Draw a cross at the center of gravity of each blob.  
      self._graphicContext.Color = Color8.Red
      self._blobResult.Included().Draw(self._graphicContext, self._graphicsList, Blob.DrawOperations.CenterOfGravity)
      
      # Reverse what is considered to be the background so that
      # holes are seen as being blobs. 
      self._blobContext.ForegroundValue = Blob.ForegroundValue.Zero

      # Add a feature to distinguish between types of holes. Since area
      # has already been added to the context, and the processing 
      # mode has been changed, all blobs will be re-included and the area 
      # of holes will be calculated automatically.
      self._blobContext.Compactness = Blob.Compactness.Enable
      
      # Calculate selected features for each blob. 
      self._blobContext.Calculate(self._binImage, Buf.Image.NullImage, self._blobResult)

      # Exclude small holes and large (the area around objects) holes. 
      self._blobResult.Exclude(Blob.SelectionCriterions.Area, Blob.SelectCondition.OutRange, self._minBlobArea, self._maxBlobArea)

      # Get the number of blobs with holes. 
      blobsWithHoles =  self._blobResult.Number

      # Exclude blobs whose holes are compact (i.e. nuts). 
      self._blobResult.Exclude(Blob.SelectionCriterions.Compactness, Blob.SelectCondition.LessOrEqual, self._minCompacteness)

      # Get the number of blobs with holes that are NOT compact. 
      blobsWithRoughHoles = self._blobResult.Number

      # Print results. 
      print("\nIdentified objects:")
      print(f"{int(totalBlobs - blobsWithHoles)} bolts")
      print(f"{int(blobsWithHoles - blobsWithRoughHoles)} nuts")
      print(f"{int(blobsWithRoughHoles)} washers\n")
      print("Press any key to end.\n")
      Os.Getch()

   def __exit__(self, exc_type, exc_value, tb):
      self._display.Free() if self._display is not None else None
      self._graphicContext.Free() if self._graphicContext is not None else None
      self._image.Free() if self._image is not None else None
      self._binImage.Free() if self._binImage is not None else None
      self._blobContext.Free() if self._blobContext is not None else None
      self._blobResult.Free() if self._blobResult is not None else None
      self._graphicsList.Free() if self._graphicsList is not None else None
      self._system.Free() if self._system is not None else None
      self._application.Free() if self._application is not None else None

if __name__ == "__main__":
   try:
      with MblobExample() as example:
         example.Run()
   except AIOLException as exception:
      print("Encountered an exception during the example.")
      print("The function {} threw the following exception:".format(exception.Function))
      print("   {}\n".format(exception.Message))
      print("Press any key to exit.")
      Os.Getch()

```
