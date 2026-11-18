---
title: "MdispOverlay"
description: "This program shows how to display an image while creating text and graphics annotations on top of it using AIL graphic functions and windows GDI drawing under Windows. If the target system supports grabbing, the annotations are done on top of live video."
ms.language: "C++ Object"
---

# MdispOverlay

> This program shows how to display an image while creating text and graphics annotations on top of it using AIL graphic functions and windows GDI drawing under Windows. If the target system supports grabbing, the annotations are done on top of live video.

**Language:** C++ Object

**Functions used:** `MbufClear`, `MappAlloc`, `MappControl`, `MappFree`, `MbufAllocColor`, `MbufControl`, `MbufFree`, `MbufRestore`, `MbufInquire`, `MdigAlloc`, `MdigFree`, `MdigGrabContinuous`, `MdigHalt`, `MdigInquire`, `MdispAlloc`, `MdispControl`, `MdispFree`, `MdispInquire`, `MdispSelect`, `MgraControl`, `MgraText`, `MsysAlloc`, `MsysFree`, `MsysInquire`

**Categories:** Overview, General, Industries, Applications, Modules, Buffer, Display, Graphics, Digitizer, What's New, Older

```cpp
///////////////////////////////////////////////////////////////////////////////
// Aurora Imaging Library
// Filename:    MDispOverlay.cpp
//
// Description: This program shows how to display an image while creating
//              textand graphics annotations on top of it using AIL
//              graphic functionsand windows GDI drawing under Windows
//              or cairo drawing under Linux.
//              If the target system supports grabbing, the annotations
//              are done on top of a continuous grab.
//
// (C) 1992-2026 Zebra Technologies Corp. and/or its affiliates
// All Rights Reserved
///////////////////////////////////////////////////////////////////////////////

#include <AIOL.h>
#if M_AIL_USE_WINDOWS
#include <windows.h>
#else
#include <stdlib.h>
#include <cairo.h>
#endif
using namespace Zebra::AuroraImagingObjectLibrary;

// Structure to hold text extent information.
struct TextExtent
{
   int width;
   int height;
};

class MdispOverlayExample
   {
   private:

      // This function returns the text extent based on the current graphic font settings.
      TextExtent GetGraTextExtent(const ailstring& text)
         {
         int FontCharExtentX, FontCharExtentY;

         auto Font = Gra::Context::DefaultContext().Font.Selected();

         switch (Font.Value())
            {
            case M_FONT_DEFAULT_LARGE:
               // With a large bitmap font, each character is drawn in a 16x32 pixel area.
               FontCharExtentX = 16;
               FontCharExtentY = 32;
               break;
            case M_FONT_DEFAULT_MEDIUM:
               // With a medium  bitmap font, each character is drawn in a 12x24 pixel area.
               FontCharExtentX = 12;
               FontCharExtentY = 24;
               break;
            case M_FONT_DEFAULT_SMALL:
               // With a small bitmap font, each character is drawn in an 8x16 pixel area.
               FontCharExtentX = 8;
               FontCharExtentY = 16;
               break;
            default:
               FontCharExtentX = 8;
               FontCharExtentY = 16;
            }

         return { (int)(text.length() * FontCharExtentX), FontCharExtentY };
         }

      void OverlayDraw(Disp::Display& display, Gra::Context& graphicContext)
         {
         // Prepare overlay buffer.
         //////////////////////////

         // Enable the display of overlay annotations.
         display.Overlay.Enabled(Disp::Overlay::Enable);

         // Clear the overlay to transparent.
         display.Overlay.Clear(Color8::Transparent);

         // Disable the overlay display update to accelerate annotations.
         display.Overlay.Show(Disp::OverlayShow::Disable);

         // Inquire overlay image
         auto oImage = display.Overlay.Image();

         // Inquire overlay size.
         auto oWidth = (int)oImage.SizeX();
         auto oHeight = (int)oImage.SizeY();

         // Draw overlay annotations.
         ////////////////////////////////

         // Set the graphic text background to transparent.
         graphicContext.BackgroundMode(Gra::BackgroundMode::Transparent);

         // Prepare text annotations.
         const ailstring OverlayTextBorder = AIL_TEXT(" -------------------- ");
         const ailstring OverlayText = AIL_TEXT(" -   Overlay Text   - ");

         // Inquire the text size to calculate the text position in the overlay.
         TextExtent textSize = GetGraTextExtent(OverlayTextBorder);
         int positionX = static_cast<int>(oWidth / static_cast<double>(4) - textSize.width / static_cast<double>(2));
         int positionY = static_cast<int>(oHeight / static_cast<double>(4) - textSize.height / static_cast<double>(2));

         // Print a white string in the overlay image buffer.
         graphicContext.Color(Color8::White);
         graphicContext.DrawString(oImage, positionX, positionY, OverlayTextBorder);
         graphicContext.DrawString(oImage, positionX, positionY + 25, OverlayText);
         graphicContext.DrawString(oImage, positionX, positionY + 50, OverlayTextBorder);

         // Calculate the text position for the second string.
         positionX = static_cast<int>(oWidth * static_cast<double>(3) / 4 - textSize.width / static_cast<double>(2));

         // Print a green string in the overlay image buffer.
         graphicContext.Color(Color8::Green);
         graphicContext.DrawString(oImage, positionX, positionY, OverlayTextBorder);
         graphicContext.DrawString(oImage, positionX, positionY + 25, OverlayText);
         graphicContext.DrawString(oImage, positionX, positionY + 50, OverlayTextBorder);

         // Re-enable the overlay display after all annotations are done.
         display.Overlay.Show(Disp::OverlayShow::Enable);

         // Draw GDI color overlay annotation.
         /////////////////////////////////////

         _application.ErrorGlobalMode(App::ErrorMode::PrintDisable);
#if M_AIL_USE_WINDOWS
         HDC            hCustomDC;
         HGDIOBJ        hpen, hpenOld;
         // Create a device context to draw in the overlay buffer with GDI.
         oImage.DcAlloc();

         // Inquire the device context.
         hCustomDC = ((HDC)oImage.DcHandle());

         // Re-enable error printing
         _application.ErrorGlobalMode(App::ErrorMode::PrintEnable);

         // Perform operation if GDI drawing is supported.
         if(hCustomDC)
            {
            POINT hor[2];
            POINT ver[2];
            SIZE  TextSize;

            // Draw a blue cross.
            hpen = CreatePen(PS_SOLID, 1, RGB(0, 0, 255));
            hpenOld = SelectObject(hCustomDC, hpen);

            hor[0].x = (long)0;
            hor[0].y = (long)(oHeight / 2);
            hor[1].x = (long)oWidth;
            hor[1].y = (long)(oHeight / 2);
            Polyline(hCustomDC, hor, 2);

            ver[0].x = (long)(oWidth / 2);
            ver[0].y = (long)0;
            ver[1].x = (long)(oWidth / 2);
            ver[1].y = (long)oHeight;
            Polyline(hCustomDC, ver, 2);

            SelectObject(hCustomDC, hpenOld);
            DeleteObject(hpen);

            // Prepare transparent text annotations.
            SetBkMode(hCustomDC, TRANSPARENT);
            ailstring chText = AilText("GDI Overlay Text");
            GetTextExtentPoint(hCustomDC, chText.c_str(), (int)chText.size(), &TextSize);

            // Write red text. 
            SetTextColor(hCustomDC, RGB(255, 0, 0));
            TextOut(hCustomDC,
               (long)(oWidth / 4 - TextSize.cx / 2),
               (long)(oHeight * 3 / 4 - TextSize.cy / 2),
               chText.c_str(),
               (int)chText.size());

            // Write yellow text. 
            SetTextColor(hCustomDC, RGB(255, 255, 0));
            TextOut(hCustomDC,
               (long)(oWidth * 3 / 4 - TextSize.cx / 2),
               (long)(oHeight * 3 / 4 - TextSize.cy / 2),
               chText.c_str(),
               (int)chText.size());


            // Delete device context.
            oImage.DcFree();

            // Signal that the overlay buffer was modified.
            oImage.Modified();
            }
#else
         cairo_surface_t * surface = nullptr;

         // Create a device context to draw in the overlay buffer with Cairo.
         oImage.SurfaceAlloc();

         // Inquire the device context.
         surface = (cairo_surface_t *)oImage.SurfaceHandle();

         // Re-enable error printing
         _application.ErrorGlobalMode(App::ErrorMode::PrintEnable);

         // Perform operation if Cairo drawing supported.
         if(surface)
            {
            cairo_t *cr;
            cr = cairo_create (surface);

            cairo_set_source_rgb (cr, 0, 0, 1);
            // Draw a blue cross in the overlay buffer.
            cairo_move_to (cr, 0, oHeight/2);
            cairo_line_to (cr, oWidth, oHeight/2);
            cairo_stroke (cr);
            cairo_move_to (cr, oWidth/2, 0);
            cairo_line_to (cr, oWidth/2, oHeight);
            cairo_stroke (cr);

            // Write Red text in the overlay buffer.
            ailstring chText ="Cairo Overlay Text ";
            cairo_select_font_face (cr, "monospace", CAIRO_FONT_SLANT_NORMAL, CAIRO_FONT_WEIGHT_NORMAL);
            cairo_set_source_rgb (cr, 1, 0, 0);
            cairo_set_font_size(cr, 13);
            cairo_move_to(cr, oWidth*3/18, oHeight*4/6);
            cairo_show_text(cr, chText.c_str());

            // Write Yellow text in the overlay buffer.
            cairo_set_source_rgb (cr, 1, 1, 0);
            cairo_set_font_size(cr, 13);
            cairo_move_to(cr,  oWidth*12/18,oHeight*4/6);
            cairo_show_text(cr, chText.c_str());

            cairo_surface_flush(surface);
            cairo_destroy(cr);

            // Delete device context.
            oImage.SurfaceFree();

            // Signal that the overlay buffer was modified.
            oImage.Modified();
            }
#endif
         }

   public:

      void Run()
         {
         // Draw text and graphics annotations in the display overlay.
         OverlayDraw(_display, _graphicContext);

         // If the system supports it, grab continuously in the displayed image.
         if(_digitizer.IsAllocated())
            _digitizer.GrabContinuous(_imageDisp);

         // Pause to show the image.
         Os::Printf(AilText("\nOVERLAY ANNOTATIONS:\n"));
         Os::Printf(AilText("--------------------\n\n"));
         Os::Printf(AilText("Displaying an image with overlay annotations.\n"));
         Os::Printf(AilText("Press any key to continue.\n\n"));
         Os::Getch();

         if(_digitizer.IsAllocated())
            {
            _digitizer.Halt();

            // Pause to show the result.
            Os::Printf(AilText("Displaying the last grabbed image.\n"));
            Os::Printf(AilText("Press any key to end.\n\n"));
            Os::Getch();
            }
         }

      MdispOverlayExample()
         : _application(App::AllocInitFlags::Default)
         , _system(_application)
         , _display(_system)
         , _graphicContext(_system)
         {
         if(_system.DigitizerNum() > 0)
            {
            _digitizer = Dig::Digitizer(_system);
            _imageDisp = Buf::Image(_system, 3, _digitizer.SizeX(), _digitizer.SizeY(), Buf::AllocType::Unsigned8, Buf::AllocAttributes::ProcDispGrab);
            _imageDisp.Clear(Color8::Black);
            }
         else
            {
            _imageDisp.Restore(_imageFile, _system);
            }
         _display.Title(_windowTitle);
         _display.Select(_imageDisp);
         }

      ~MdispOverlayExample() = default;

   private:

      App::Application _application;
      Sys::System _system;
      Dig::Digitizer _digitizer;
      Buf::Image _imageDisp;
      Disp::Display _display;
      Gra::Context _graphicContext;

      // Target image.
      const ailstring _imageFile = Paths::Images + AilText("Board.mim");

      // Title for the display window.
      const ailstring _windowTitle = AilText("Custom Title");
   };


int MosMain()
   {
   try
      {
      MdispOverlayExample example;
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
