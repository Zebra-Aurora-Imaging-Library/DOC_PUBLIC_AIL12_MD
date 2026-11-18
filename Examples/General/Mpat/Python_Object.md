---
title: "Mpat"
description: "This example demonstrates the usage of the Pattern Matching module."
ms.language: "Python Object"
---

# Mpat

> This example demonstrates the usage of the Pattern Matching module.

**Language:** Python Object

**Functions used:** `MappAlloc`, `MappFree`, `MappGetError`, `MappTimer`, `MbufAlloc2d`, `MbufChild2d`, `MbufCopy`, `MbufFree`, `MbufInquire`, `MbufLoad`, `MbufRestore`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispSelect`, `MgraAllocList`, `MgraClear`, `MgraControl`, `MgraFree`, `MimRotate`, `MimTranslate`, `MpatAlloc`, `MpatAllocResult`, `MpatControl`, `MpatDefine`, `MpatDraw`, `MpatFind`, `MpatFree`, `MpatGetResult`, `MpatInquire`, `MpatPreprocess`, `MsysAlloc`, `MsysFree`

**Categories:** Overview, General, Industries, Electronics, Semiconductor, Applications, Finding/Locating, Modules, Buffer, Display, Graphics, Image Processing, Pattern Matching, What's New, Older

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
##########################################################################
#
# File name: MPat.py
#
# Description: This program contains 4 examples of the pattern matching module:
#
#              The first example defines a model and then searches for it in a shifted
#              version of the image (without rotation).
#
#              The second example defines a regular model and then searches for it in a
#              rotated version of the image using search angle range.
#
#              The third example defines a rotated model at certain angle and then
#              searches for it in a rotated version of the image.
#
#              The fourth example automatically allocates a model in a wafer image and
#              finds its horizontal and vertical displacement.
#
# (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
# All Rights Reserved

import math

from ZebraAuroraImagingObjectLibrary12 import *


class MPatExample(object):

	def __init__(self):
		self._application = App.Application(App.AllocInitFlags.Default)
		self._system = Sys.System(self._application)
		self._display = Disp.Display(self._system)

	def __enter__(self):
		return self

	def __exit__(self, exc_type, exc_value, tb):
		self._display.Free() if self._display is not None else None
		self._system.Free() if self._system is not None else None
		self._application.Free() if self._application is not None else None

	class SearchModelData:
		# Source image file name.
		FIND_IMAGE_FILE = Paths.Images + "CircuitsBoard.mim"

		# Model position and size.
		FIND_MODEL_X_POS = 153
		FIND_MODEL_Y_POS = 132
		FIND_MODEL_WIDTH = 128
		FIND_MODEL_HEIGHT = 128

		# Target image shifting values.
		FIND_SHIFT_X = 4.5
		FIND_SHIFT_Y = 7.5

		# Minimum match score to determine acceptability of model.
		FIND_MODEL_MIN_MATCH_SCORE = 70.0
		# Minimum accuracy for the search.
		FIND_MODEL_MIN_ACCURACY = 0.1

		@property
		def FIND_MODEL_X_CENTER(self):
			return self.FIND_MODEL_X_POS + (self.FIND_MODEL_WIDTH - 1) / 2.0

		@property
		def FIND_MODEL_Y_CENTER(self):
			return self.FIND_MODEL_Y_POS + (self.FIND_MODEL_HEIGHT - 1) / 2.0

		@staticmethod
		def AbsoluteValue(x):
			return -x if x < 0.0 else x

	class SearchModelAngleRangeData:
		# Source image file name.
		ROTATED_FIND_IMAGE_FILE = Paths.Images + "CircuitsBoard.mim"

		# Image rotation values.
		ROTATED_FIND_ROTATION_DELTA_ANGLE = 10
		ROTATED_FIND_ROTATION_ANGLE_STEP = 1
		ROTATED_FIND_RAD_PER_DEG = 0.01745329251

		# Model position and size.
		ROTATED_FIND_MODEL_X_POS = 153
		ROTATED_FIND_MODEL_Y_POS = 132
		ROTATED_FIND_MODEL_WIDTH = 128
		ROTATED_FIND_MODEL_HEIGHT = 128

		# Minimum accuracy for the search position and angle.
		ROTATED_FIND_MIN_POSITION_ACCURACY = 0.10
		ROTATED_FIND_MIN_ANGLE_ACCURACY = 0.25

		@property
		def ROTATED_FIND_MODEL_X_CENTER(self):
			return self.ROTATED_FIND_MODEL_X_POS + (self.ROTATED_FIND_MODEL_WIDTH - 1) / 2.0

		@property
		def ROTATED_FIND_MODEL_Y_CENTER(self):
			return self.ROTATED_FIND_MODEL_Y_POS + (self.ROTATED_FIND_MODEL_HEIGHT - 1) / 2.0

		@property
		def ROTATED_FIND_ANGLE_DELTA_POS(self):
			return self.ROTATED_FIND_ROTATION_DELTA_ANGLE

		@property
		def ROTATED_FIND_ANGLE_DELTA_NEG(self):
			return self.ROTATED_FIND_ROTATION_DELTA_ANGLE

		def RotateModelCenter(self, buffer, angle):
			# Rotate the model center around the image center to get ground truth position.
			buf_size_x = buffer.SizeX
			buf_size_y = buffer.SizeY

			rad_angle = angle * self.ROTATED_FIND_RAD_PER_DEG
			cos_angle = math.cos(rad_angle)
			sin_angle = math.sin(rad_angle)

			offset_x = (buf_size_x - 1) / 2.0
			offset_y = (buf_size_y - 1) / 2.0

			x = ((self.ROTATED_FIND_MODEL_X_CENTER - offset_x) * cos_angle +
				  (self.ROTATED_FIND_MODEL_Y_CENTER - offset_y) * sin_angle + offset_x)
			y = ((self.ROTATED_FIND_MODEL_Y_CENTER - offset_y) * cos_angle -
				  (self.ROTATED_FIND_MODEL_X_CENTER - offset_x) * sin_angle + offset_y)

			return x, y

		@staticmethod
		def CalculateAngleDist(angle1, angle2):
			# Return the smallest absolute angular distance in degrees.
			dist = abs(angle1 - angle2)
			while dist >= 360.0:
				dist -= 360.0
			if dist > 180.0:
				dist = 360.0 - dist
			return dist

	class AutoAllocationModelData:
		# Source and target images file specifications.
		AUTO_MODEL_IMAGE_FILE = Paths.Images + "Wafer.mim"
		AUTO_MODEL_TARGET_IMAGE_FILE = Paths.Images + "WaferShifted.mim"
		# Model width and height.
		AUTO_MODEL_WIDTH = 64
		AUTO_MODEL_HEIGHT = 64

	def SearchModelExample(self):
		# Result variables.
		X = 0.0
		Y = 0.0
		ErrX = 0.0
		ErrY = 0.0
		Score = 0.0
		AnnotationColor = Color8.Green

		searchModelConfig = self.SearchModelData()

		# Restore source image into an automatically allocated image buffer.
		ailImage = Buf.Image(searchModelConfig.FIND_IMAGE_FILE, self._system)
		# Display the image buffer.
		self._display.Select(ailImage)

		# Allocate a graphic list to hold the subpixel annotations to draw.
		graphicList = Gra.List(self._system)
		# Associate the graphic list to the display for annotations.
		self._display.AssociatedGraphicList = graphicList

		# Allocate a normalized pattern matching context and result buffer.
		patContext = Pat.Context(self._system)
		patResult = Pat.Result(self._system)

		# Define a regular model.
		patContext.DefineModel(ailImage,
								searchModelConfig.FIND_MODEL_X_POS, searchModelConfig.FIND_MODEL_Y_POS,
								searchModelConfig.FIND_MODEL_WIDTH, searchModelConfig.FIND_MODEL_HEIGHT)

		# Set search controls and preprocess the model.
		patContext.AllModels.Accuracy(Pat.Accuracy.High)
		patContext.AllModels.Speed(Pat.Speed.High)
		patContext.Preprocess(ailImage)

		# Draw a box around the model in the source image.
		Gra.Context.DefaultContext.Color = AnnotationColor
		patContext.Draw(Gra.Context.DefaultContext, graphicList,
							 Pat.DrawOperations.Box | Pat.DrawOperations.Position,
							 Pat.DrawControlFlag.Original)

		# Pause to show the original image and model position.
		print(f"\nA {int(searchModelConfig.FIND_MODEL_WIDTH)}x{int(searchModelConfig.FIND_MODEL_HEIGHT)} model was defined in the source image.")
		print(f"It will be found in an image shifted by {searchModelConfig.FIND_SHIFT_X:0.2f} in X and {searchModelConfig.FIND_SHIFT_Y:0.2f} in Y.")
		print("Press any key to continue.\n")
		Os.Getch()

		# Clear annotations.
		Gra.Context.DefaultContext.Clear(graphicList)

		# Translate the image on a subpixel level.
		Im.Translate(ailImage, ailImage, searchModelConfig.FIND_SHIFT_X, searchModelConfig.FIND_SHIFT_Y,
						 Im.TranslateInterpolationModes.Default)

		# Dummy first call for bench measure purpose only.
		patContext.Find(ailImage, patResult)
		self._application.Timer.Global.Reset(synchronous=True)

		# Find the model and read elapsed search time.
		patContext.Find(ailImage, patResult)
		Time = self._application.Timer.Global.Read(synchronous=True)

		# If one model was found above the acceptance threshold.
		numResult = patResult.Number
		if numResult == 1:
			# Read results and draw a box around the model occurrence.
			X = patResult.Occurrences[0].PositionX
			Y = patResult.Occurrences[0].PositionY
			Score = patResult.Occurrences[0].Score

			Gra.Context.DefaultContext.Color = AnnotationColor
			patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList,
								Pat.DrawOperations.Box | Pat.DrawOperations.Position,
								Pat.DrawControlFlag.Default)

			# Calculate the position errors in X and Y and inquire original model position.
			ErrX = abs((searchModelConfig.FIND_MODEL_X_CENTER + searchModelConfig.FIND_SHIFT_X) - X)
			ErrY = abs((searchModelConfig.FIND_MODEL_Y_CENTER + searchModelConfig.FIND_SHIFT_Y) - Y)

			XOrg = patContext.Models[0].OriginalX
			YOrg = patContext.Models[0].OriginalY

			# Print out the search result of the model in the original image.
			print("Search results:")
			print("---------------------------------------------------")
			print(f"The model is found to be shifted by \tX:{(X - XOrg):0.2f}, Y:{(Y - YOrg):0.2f}.")
			print(f"The model position error is \t\tX:{ErrX:0.2f}, Y:{ErrY:0.2f}")
			print(f"The model match score is \t\t{Score:0.1f}")
			print(f"The search time is \t\t\t{(Time * 1000.0):0.3f} ms\n")

			# Verify the results.
			if ((searchModelConfig.AbsoluteValue((X - XOrg) - searchModelConfig.FIND_SHIFT_X) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) or
				 (searchModelConfig.AbsoluteValue((Y - YOrg) - searchModelConfig.FIND_SHIFT_Y) > searchModelConfig.FIND_MODEL_MIN_ACCURACY) or
				 (Score < searchModelConfig.FIND_MODEL_MIN_MATCH_SCORE)):
				print("Results verification error !")
		else:
			print("Model not found !")

		# Wait for a key to be pressed.
		print("Press any key to continue.\n")
		Os.Getch()

		# Clear annotations.
		Gra.Context.DefaultContext.Clear(graphicList)

		# Free allocations.
		patResult.Free()
		patContext.Free()
		graphicList.Free()
		ailImage.Free()

	def SearchModelAngleRangeExample(self):
		# Result/statistics variables.
		RealX = 0.0
		RealY = 0.0
		RealAngle = 0.0
		X = 0.0
		Y = 0.0
		Angle = 0.0
		ErrX = 0.0
		ErrY = 0.0
		ErrAngle = 0.0
		SumErrX = 0.0
		SumErrY = 0.0
		SumErrAngle = 0.0
		SumTime = 0.0
		NbFound = 0
		AnnotationColor = Color8.Green

		searchModelAngleRangeConfig = self.SearchModelAngleRangeData()

		# Load source/target/display images and display the display image buffer.
		ailSourceImage = Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, self._system)
		ailTargetImage = Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, self._system)
		ailDisplayImage = Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, self._system)
		self._display.Select(ailDisplayImage)

		# Allocate a graphic list to hold the subpixel annotations to draw.
		graphicList = Gra.List(self._system)
		# Associate the graphic list to the display for annotations.
		self._display.AssociatedGraphicList = graphicList

		# Allocate a normalized pattern matching context and result buffer.
		patContext = Pat.Context(self._system)
		patResult = Pat.Result(self._system)

		# Define a regular model with circular overscan.
		patContext.DefineModel(ailSourceImage,
						 		searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
								searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT, True)

		# Set search controls and preprocess the model.
		patContext.AllModels.Speed(Pat.Speed.Medium)
		patContext.AllModels.Accuracy(Pat.Accuracy.High)
		patContext.AllModels.SearchAngleMode(Pat.SearchAngleMode.Enable)
		patContext.AllModels.SearchAngleDeltaNeg(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_NEG)
		patContext.AllModels.SearchAngleDeltaPos(searchModelAngleRangeConfig.ROTATED_FIND_ANGLE_DELTA_POS)
		patContext.AllModels.SearchAngleAccuracy(searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY)
		patContext.AllModels.SearchAngleInterpolationMode(Pat.SearchAngleInterpolationMode.Bilinear)

		patContext.Preprocess(ailSourceImage)

		# Draw the original model position.
		patContext.Draw(Gra.Context.DefaultContext, graphicList,
							 Pat.DrawOperations.Box | Pat.DrawOperations.Position,
							 Pat.DrawControlFlag.Original)

		# Pause to show the original image and model position.
		print(f"\nA {int(searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH)}x{int(searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT)} model was defined in the source image.")
		print(f"It will be searched in images rotated from {-searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degree to {searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degree.")
		print("Press any key to continue.\n")
		Os.Getch()

		# Dummy first call for bench measure purpose only.
		patContext.Find(ailSourceImage, patResult)
		numResult = patResult.Number

		# If the model was found above the acceptance threshold.
		if numResult == 1:
			# Search for the model in images at different angles.
			RealAngle = searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE
			while RealAngle >= -searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE:
				# Rotate source image to produce a target image at the current angle.
				Im.RotateImage(ailSourceImage, ailTargetImage, RealAngle,
									Im.Global.Default, Im.Global.Default,
									Im.Global.Default, Im.Global.Default,
									Im.RotateInterpolationModes.Bilinear | Im.RotateInterpolationModes.OverscanClear)

				# Reset timer, find model, and read elapsed time.
				self._application.Timer.Global.Reset(synchronous=True)
				patContext.Find(ailTargetImage, patResult)
				Time = self._application.Timer.Global.Read(synchronous=True)

				# Clear annotations.
				Gra.Context.DefaultContext.Clear(graphicList)
				numResult = patResult.Number

				# If one model was found above the acceptance threshold.
				if numResult == 1:
					# Read results and draw a box around the model occurrence.
					X = patResult.Occurrences[0].PositionX
					Y = patResult.Occurrences[0].PositionY
					Angle = patResult.Occurrences[0].Angle

					Gra.Context.DefaultContext.Color = AnnotationColor
					patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList,
										Pat.DrawOperations.Box | Pat.DrawOperations.Position,
										Pat.DrawControlFlag.Default)

					Buf.Copy(ailTargetImage, ailDisplayImage)

					# Calculate angle/position errors for statistics.
					ErrAngle = searchModelAngleRangeConfig.CalculateAngleDist(Angle, RealAngle)
					RealX, RealY = searchModelAngleRangeConfig.RotateModelCenter(ailSourceImage, RealAngle)
					ErrX = abs(X - RealX)
					ErrY = abs(Y - RealY)

					SumErrAngle += ErrAngle
					SumErrX += ErrX
					SumErrY += ErrY
					SumTime += Time
					NbFound += 1

					# Verify the precision for the position and the angle.
					if ((ErrX > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) or
						 (ErrY > searchModelAngleRangeConfig.ROTATED_FIND_MIN_POSITION_ACCURACY) or
						 (ErrAngle > searchModelAngleRangeConfig.ROTATED_FIND_MIN_ANGLE_ACCURACY)):
						print(f"Model accuracy error at angle {RealAngle:0.1f} !\n")
						print(f"Errors are X:{ErrX:0.3f}, Y:{ErrY:0.3f} and Angle:{ErrAngle:0.2f}\n")
						print("Press any key to continue.\n")
						Os.Getch()
				else:
					print(f"Model was not found at angle {RealAngle} !\n")
					print("Press any key to continue.\n")
					Os.Getch()

				RealAngle -= searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_ANGLE_STEP

			# Print out the search result statistics for found models.
			print("\nSearch statistics for the model found in the rotated images.")
			print("------------------------------------------------------------")
			print(f"The average position error is \t\tX:{(SumErrX / NbFound):0.3f}, Y:{(SumErrY / NbFound):0.3f}")
			print(f"The average angle error is \t\t{(SumErrAngle / NbFound):0.3f}")
			print(f"The average search time is \t\t{(SumTime * 1000.0 / NbFound):0.3f} ms\n")
		else:
			print("Model was not found!\n")

		# Wait for a key to be pressed.
		print("Press any key to continue.\n")
		Os.Getch()

		# Free allocations.
		patResult.Free()
		patContext.Free()
		graphicList.Free()
		ailDisplayImage.Free()
		ailTargetImage.Free()
		ailSourceImage.Free()

	def SearchModelAtAngleExample(self):
		# Drawing color.
		AnnotationColor = Color8.Green

		searchModelAngleRangeConfig = self.SearchModelAngleRangeData()

		# Load the source image and display it.
		ailSourceImage = Buf.Image(searchModelAngleRangeConfig.ROTATED_FIND_IMAGE_FILE, self._system)
		self._display.Select(ailSourceImage)

		# Allocate the target image.
		ailTargetImage = Buf.Image(self._system, 1, ailSourceImage.SizeX, ailSourceImage.SizeY,
											Buf.AllocType.Unsigned8, Buf.AllocAttributes.ProcDispGrab)

		# Allocate a graphic list and associate it to the display.
		graphicList = Gra.List(self._system)
		self._display.AssociatedGraphicList = graphicList

		# Allocate a normalized grayscale model and result buffer.
		patContext = Pat.Context(self._system)
		patResult = Pat.Result(self._system)

		# Define a regular model.
		patContext.DefineModel(ailSourceImage,
								searchModelAngleRangeConfig.ROTATED_FIND_MODEL_X_POS, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_Y_POS,
								searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH, searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT)

		# Activate search angle mode, set specific angle, and preprocess.
		patContext.AllModels.SearchAngleMode(Pat.SearchAngleMode.Enable)
		patContext.AllModels.SearchAngleDeltaNeg(0)
		patContext.AllModels.SearchAngleDeltaPos(0)
		patContext.AllModels.SearchAngle(searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE)
		patContext.Preprocess(ailSourceImage)

		# Draw the original model position.
		patContext.Draw(Gra.Context.DefaultContext, graphicList,
							 Pat.DrawOperations.Box | Pat.DrawOperations.Position,
							 Pat.DrawControlFlag.Original)

		# Pause to show the original image and model position.
		print(f"\nA {int(searchModelAngleRangeConfig.ROTATED_FIND_MODEL_WIDTH)}x{int(searchModelAngleRangeConfig.ROTATED_FIND_MODEL_HEIGHT)} model was defined in the source image.")
		print(f"It will be searched in an image rotated at {-searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE} degrees.")
		print("Press any key to continue.\n")
		Os.Getch()

		# Rotate the source image to the configured target angle.
		Im.RotateImage(ailSourceImage, ailTargetImage, searchModelAngleRangeConfig.ROTATED_FIND_ROTATION_DELTA_ANGLE,
							Im.Global.Default, Im.Global.Default, Im.Global.Default,
							Im.Global.Default,
							Im.RotateInterpolationModes.Bilinear | Im.RotateInterpolationModes.OverscanClear)

		self._display.Select(ailTargetImage)

		# Dummy first call for bench measure purpose only.
		patContext.Find(ailTargetImage, patResult)
		self._application.Timer.Global.Reset(synchronous=True)

		# Find the model and read elapsed search time.
		patContext.Find(ailTargetImage, patResult)
		Time = self._application.Timer.Global.Read(synchronous=True)

		# Clear annotations.
		Gra.Context.DefaultContext.Clear(graphicList)

		# If one model was found above the acceptance threshold.
		numResult = patResult.Number
		if numResult == 1:
			Gra.Context.DefaultContext.Color = AnnotationColor
			patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList,
								Pat.DrawOperations.Box | Pat.DrawOperations.Position,
								Pat.DrawControlFlag.Default)

			print("A search model at a specific angle has been found in the rotated image.")
			print(f"The search time is {(Time * 1000.0):0.3f} ms.\n")
		else:
			print("Model was not found!\n")

		# Wait for a key to be pressed.
		print("Press any key to continue.\n")
		Os.Getch()

		# Disable the overlay display.
		self._display.Overlay.Show = Disp.OverlayShow.Disable

		# Free allocations.
		patResult.Free()
		patContext.Free()
		graphicList.Free()
		ailTargetImage.Free()
		ailSourceImage.Free()

	def AutoAllocationModelExample(self):
		# Result variables.
		AnnotationColor = Color8.Green

		autoAllocationModelConfig = self.AutoAllocationModelData()

		# Load model image into an image buffer and display it.
		ailImage = Buf.Image(autoAllocationModelConfig.AUTO_MODEL_IMAGE_FILE, self._system)
		self._display.Select(ailImage)

		# Allocate a graphic list and associate it to the display.
		graphicList = Gra.List(self._system)
		self._display.AssociatedGraphicList = graphicList

		# Restrict processing to the bottom-right quarter of the image.
		image_width = ailImage.SizeX
		image_height = ailImage.SizeY
		half_width = image_width // 2
		half_height = image_height // 2
		ailSubImage = ailImage.Child2d(half_width, half_height,
							 half_width, half_height)

		# Add a drawing offset so annotations align with the child image.
		Gra.Context.DefaultContext.Drawing.OffsetX = -(image_width / 2)
		Gra.Context.DefaultContext.Drawing.OffsetY = -(image_height / 2)

		# Allocate a normalized grayscale type pattern matching context.
		patContext = Pat.Context(self._system)

		# Define an automatic model.
		patContext.DefineAutoModel(ailSubImage,
								autoAllocationModelConfig.AUTO_MODEL_WIDTH, autoAllocationModelConfig.AUTO_MODEL_HEIGHT)

		# Set search controls.
		patContext.AllModels.Accuracy(Pat.Accuracy.High)

		# Check that model allocation was successful.
		AllocError = self._application.Error.Code
		if AllocError == 0:
			# Draw a box around the model.
			Gra.Context.DefaultContext.Color = AnnotationColor
			patContext.Draw(Gra.Context.DefaultContext, graphicList,
								 Pat.DrawOperations.Box | Pat.DrawOperations.Position,
								 Pat.DrawControlFlag.Original)

			print("A model was automatically defined in the image.")
			print("Press any key to continue.\n")
			Os.Getch()

			# Clear annotations.
			Gra.Context.DefaultContext.Clear(graphicList)

			# Load target image, preprocess model, and find model.
			ailImage.Load(autoAllocationModelConfig.AUTO_MODEL_TARGET_IMAGE_FILE)

			patResult = Pat.Result(self._system)
			patContext.Preprocess(ailSubImage)
			patContext.Find(ailSubImage, patResult)

			# If one model was found above the acceptance threshold.
			numResult = patResult.Number
			if numResult == 1:
				# Get results and draw a box around the occurrence.
				x = patResult.Occurrences[0].PositionX
				y = patResult.Occurrences[0].PositionY
				Score = patResult.Occurrences[0].Score

				Gra.Context.DefaultContext.Color = AnnotationColor
				patResult.Occurrences[0].Draw(Gra.Context.DefaultContext, graphicList,
									Pat.DrawOperations.Box | Pat.DrawOperations.Position,
									Pat.DrawControlFlag.Default)

				# Analyze and print results.
				OrgX = patContext.Models[0].OriginalX
				OrgY = patContext.Models[0].OriginalY

				print("An image misaligned by 50 pixels in X and 20 pixels in Y was loaded.\n")
				print(f"The image is found to be shifted by {(x - OrgX):0.2f} in X, and {(y - OrgY):0.2f} in Y.")
				print(f"Model match score is {Score:0.1f} percent.")
				print("Press any key to end.\n")
				Os.Getch()
			else:
				print("Error: Pattern not found properly.")
				print("Press any key to end.\n")
				Os.Getch()

			patResult.Free()
		else:
			print("Error: Automatic model definition failed.")
			print("Press any key to end.\n")
			Os.Getch()

		# Remove the drawing offset.
		Gra.Context.DefaultContext.Drawing.OffsetX = 0.0
		Gra.Context.DefaultContext.Drawing.OffsetY = 0.0

		# Free allocations.
		patContext.Free()
		graphicList.Free()
		ailSubImage.Free()
		ailImage.Free()

	def Run(self):
		print("\nGRAYSCALE PATTERN MATCHING:")
		print("---------------------------\n")

		# Run the search at 0 degree example.
		self.SearchModelExample()
		# Run the search over 360 degrees example.
		self.SearchModelAngleRangeExample()
		# Run the search rotated model example.
		self.SearchModelAtAngleExample()
		# Run the automatic model allocation example.
		self.AutoAllocationModelExample()


if __name__ == "__main__":
	try:
		with MPatExample() as example:
			example.Run()
	except AIOLException as exception:
		print("Encountered an exception during the example.")
		print("The function {} threw the following exception:".format(exception.Function))
		print("   {}\n".format(exception.Message))
		print("Press any key to exit.")
		Os.Getch()

```
