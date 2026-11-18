---
doctype: UserGuide
part: "Getting started"
chapter: Building_an_application
section: Going_from_AIL_10.7_to_AIL_12
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Getting started / building-application / Going from AIL 10.7 to AIL 12"
---

# Going from Aurora Imaging Library 10.7 to Aurora Imaging Library 12

If you are going from Aurora Imaging Library 10.7 to 12, you should be aware that a rebranding occurred between versions 10.7 and 11. As a result, you will need to update your source code to reflect these changes. The following summarizes what changed:

- Most tools have been renamed. For example, Aurora Imaging Control Center, Aurora Imaging Capture Works, Aurora Imaging Configurator, Aurora Imaging CoPilot, Aurora Imaging Example Launcher, Aurora Imaging Gecho Viewer, Aurora Imaging Intellicam, and Aurora Imaging Profiler.
- You must upgrade your source code to use Aurora Imaging Library 12.
- A code conversion utility, sourceconverter, is provided to help transition source code from 10.7 to 12.

> **Note:** Note, Aurora Imaging Library releases might be referred to using either decimals or roman numerals throughout the Help. For example, the names Aurora Imaging Library X and Aurora Imaging Library 10 are used interchangeably.

## Converting your source code

Source code written for Aurora Imaging Library 10.7 will not compile with Aurora Imaging Library 12 as-is. This is due to updates, such as the replacement of certain patterns in constants, defines, header files, the assembly name in C#, the import statement in Python, and the command used to activate Python. If you have an Aurora Imaging Library 10.7 application and you want to use Aurora Imaging Library 12, you must transition your code.

Manually upgrading your Aurora Imaging Library 10.7 code to 12 can be time-consuming and prone to errors. We have provided a code conversion utility, sourceconverter, with Aurora Imaging Library 12 to automate this process. To use it, open a command prompt and enter the following:

```
sourceconverter <path>
```

Replace `&lt;path>` with the path to the folder containing your source code. Note, you can alternatively provide a file path to update a specific file.

The utility will search for and replace all patterns in the provided files that have been updated in Aurora Imaging Library 12. This includes renaming constants, header files, and updating all other affected parts of your code. Note that the sourceconverter utility only works for files in UTF-8 or ASCII format. If your files are in another format, you will need to convert them before using the utility. It is recommended to create a backup of your files before running the utility.

## Licensing

If you activated a license using a software license-key for Aurora Imaging Library X or 11, you can use the same license with Aurora Imaging Library 12. The associated hardware-component must be supported by the Aurora Imaging Library version and installed during setup for the license to work. Note that licenses activated for Aurora Imaging Library 11 or 12 are not backwards-compatible with previous versions.

If you are using a dongle to activate your license, the same dongle can be used with Aurora Imaging Library X, 11, and 12.

For network licensing, once you configure a client to connect to a license server for one version of the library, you don't need to repeat the configuration process for each version. The same server can handle requests for all versions.

For more information on licensing, see [Aurora Imaging Library and Aurora Imaging Library Lite licenses](../C72_Distribution_and_licensing/S06_Licenses.md).
