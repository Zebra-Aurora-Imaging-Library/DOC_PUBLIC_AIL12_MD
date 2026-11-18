---
doctype: UserGuide
part: "Getting started"
chapter: Building_an_application
section: Compiling_and_linking
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Getting started / building-application / Compiling and linking"
---

# Compiling and linking

To compile an Aurora Imaging Library application program, you must include the _AIL.h_ header file, in addition to the required standard C include files. After you have compiled your application program, you will have to link it with the appropriate libraries or import libraries for your operating system, compiler, and target board. The Aurora Imaging Library LIB files are located in the installed Library directory (for example, _C:\Program Files\Aurora Imaging Library\12\Library\LIB_).

If you are working with .NET, you must first add the Zebra Aurora Imaging Library NuGet package in Visual Studio and then include the library in your code. See [Building a .NET application using Aurora Imaging Library](../C63_Using_AIL_with_NET/S03_Building_a_NET_application_using_AIL.md) for more information.

> **Note:** Note that Aurora Imaging Library functions run at a slower speed during debug mode. Therefore, once you are done debugging your application, you should compile in release mode to achieve maximum processing speed.

The following is a list of Aurora Imaging Library and Aurora Imaging Library Lite files for the Microsoft Windows operating system, which can be included in your program. Note that you must include ail.lib to compile your application program.

| Microsoft Windows library files | Description |
| --- | --- |
| ail.lib | Core library. |
| ailcom.lib | Industrial Communication module library. |
| ailfpga.lib | FPGA module library. |
| ailim.lib | Image Processing module library (only some functionality is supported in Aurora Imaging Library Lite). |
| ail3d.lib | Core 3D library. |

The following is a list of Aurora Imaging Library files for the Microsoft Windows operating system, which can be included in your program. Note that you must include _ail.lib_ to compile your application program.

| Microsoft Windows library files | Description |
| --- | --- |
| ail.lib | Core library. |
| ailagm.lib | Advanced Geometric Matcher module library. |
| ailbead.lib | Bead module library. |
| ailblob.lib | Blob Analysis module library. |
| ailcal.lib | Camera Calibration module library. |
| ailclass.lib | Classification module library. |
| ailcode.lib | Code module library. |
| ailcolor.lib | Color Analysis module library. |
| aildlocr.lib | Deep Learning OCR module library. |
| aildmr.lib | SureDotOCR module library. |
| ailedge.lib | Edge Finder and Analysis module library. |
| ailim.lib | Image Processing module library. |
| ailmeas.lib | Measurement module library. |
| ailmetrol.lib | Metrology module library. |
| ailmod.lib | Geometric Model Finder module library. |
| ailocr.lib | Character Recognition module library. |
| ailpat.lib | NGC Pattern Matching module library. |
| ailreg.lib | Registration module library. |
| ailstr.lib | String Reader module library. |
| ail3dblob.lib | 3D Blob analysis module library. |
| ail3dim.lib | 3D image processing module library. |
| ail3dmap.lib | 3D Reconstruction module library. |
| ail3dmeas.lib | 3D Measurement module library. |
| ail3dmet.lib | 3D Metrology module library. |
| ail3dmod.lib | 3D Model Finder module library. |
| ail3dreg.lib | 3D Registration module library. |

The following is a list of Aurora Imaging Library and Aurora Imaging Library Lite files for the Linux operating system, which can be included in your program. Note that you must include _libail.so_ to compile your application program.

| Linux library files | Description |
| --- | --- |
| libail.so | Core library. |
| libailcom.so | Industrial Communication module library. |
| libailfpga.so | FPGA module library. |
| libailim.so | Image Processing module library (only some functionality is supported in Aurora Imaging Library Lite). |
| libail3d.so | Core 3D library. |

The following is a list of Aurora Imaging Library files for the Linux operating system, which can be included in your program. Note that you must include _libail.so_ to compile your application program.

| Linux library files | Description |
| --- | --- |
| libail.so | Core library. |
| libailagm.so | Advanced Geometric Matcher module library. |
| libailbead.so | Bead module library. |
| libailblob.so | Blob Analysis module library. |
| libailcal.so | Camera Calibration module library. |
| libailclass.so | Classification module library. |
| libailcode.so | Code module library. |
| libailcolor.so | Color Analysis module library. |
| libaildlocr.so | Deep Learning OCR module library. |
| libaildmr.so | SureDotOCR module library. |
| libailedge.so | Edge Finder and Analysis module library. |
| libailim.so | Image Processing module library. |
| libailmeas.so | Measurement module library. |
| libailmetrol.so | Metrology module library. |
| libailmod.so | Geometric Model Finder module library. |
| libailocr.so | Character Recognition module library. |
| libailpat.so | NGC Pattern Matching module library. |
| libailreg.so | Registration module library. |
| libailstr.so | String Reader module library. |
| libail3dblob.so | 3D Blob analysis module library. |
| libail3dim.so | 3D Image Processing module library. |
| libail3dmap.so | 3D Reconstruction module library. |
| libail3dmeas.so | 3D Measurement module library. |
| libail3dmet.so | 3D Metrology module library. |
| libail3dmod.so | 3D Model Finder module library. |
| libail3dreg.so | 3D Registration module library. |

After installing Aurora Imaging Library 12, you must upgrade your source code and recompile. For details, see [Converting your source code](S03_Going_from_AIL_10.7_to_AIL_12.md).

## Compiler warnings for deprecated constants and functions

If you recompile an Aurora Imaging Library application that uses deprecated constants and functions, compiler warnings will typically be generated. Deprecated constants and functions should no longer be used since they could be removed in a future Aurora Imaging Library release or update. All code that produces warnings about deprecated features should be updated to the code's current equivalent. For information on what has been deprecated, see the Aurora Imaging Library release notes, accessible from the Downloads tab of the product support page ([zebra.com/ail-info](https://www.zebra.com/ail-info)).

> **Note:** Note that an Aurora Imaging Library 10.7 application (or prior) will not compile with Aurora Imaging Library 12 without first updating your source code. For more information, see [Converting your source code](S03_Going_from_AIL_10.7_to_AIL_12.md).

Deprecated constants typically require that you replace them with the current equivalent constant. For example, **M_SETUP** is a deprecated constant for [`MappAllocDefault`](../../Reference/app/MappAllocDefault.md) and is equivalent to the current [`M_DEFAULT`](../../Reference/app/MappAllocDefault.md) constant; so all cases of [`MappAllocDefault`](../../Reference/app/MappAllocDefault.md) with **M_SETUP** must be replaced with [`MappAllocDefault`](../../Reference/app/MappAllocDefault.md) with [`M_DEFAULT`](../../Reference/app/MappAllocDefault.md). You can establish what the equivalent for a deprecated constant is by searching for it in the _AIL.h_ file or by referring to the Aurora Imaging Library release notes.

Deprecated functions require that you replace them with either an equivalent function or a combination of an equivalent function with a specific constant. For example,**MbufControlRegion()** should be replaced with [`MbufControlArea`](../../Reference/buf/MbufControlArea.md), while **MdigLut()** should be replaced with [`MdigControl`](../../Reference/dig/MdigControl.md) with [`M_LUT_ID`](../../Reference/dig/MdigControl.md). You can verify what the equivalent for a deprecated function is by referring to the Aurora Imaging Library release notes.

When building an application in C/C++, you can disable warnings about deprecated features using the **M_AIL_WARN_ON_DEPRECATED** extension. To disable warnings, include the following statement before the `#include &lt;AIL.h>` statement in your application's code:

```
#define M_AIL_WARN_ON_DEPRECATED 0 
```

Note, however, that code with deprecated features might not compile with a future release, or update to, Aurora Imaging Library if you disable warnings and do not replace the code with the current equivalent.

When building an application in the  .NET environment, the process to disable compiler warnings is different and not specific to Aurora Imaging Library. For more information, see [Compiler warnings](../C63_Using_AIL_with_NET/S03_Building_a_NET_application_using_AIL.md).
