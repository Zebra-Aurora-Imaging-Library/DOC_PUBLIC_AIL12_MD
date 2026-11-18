---
doctype: Reference
module: meas
function: index
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / meas"
json_schema: 1
---

# meas

> The functions prefixed with Mmeas make up the Measurement module. The Measurement module allows you to find markers (for example, edges) in an image, based on differences in pixel intensities. Upon finding a marker, the module returns the marker's spatial reference position and measures features such as its width and angle. You can calculate measurements between two markers, such as the equation of the line that joins them. You can also use the Measurement module to specify explicit points, which you can use as a reference position. The Measurement module can operate on 8-bit or 16-bit unsigned grayscale images. Measurements are made and results are returned with subpixel accuracy.

## Mmeas functions

- [MmeasAllocContext](MmeasAllocContext.md)
- [MmeasAllocMarker](MmeasAllocMarker.md)
- [MmeasAllocResult](MmeasAllocResult.md)
- [MmeasCalculate](MmeasCalculate.md)
- [MmeasControl](MmeasControl.md)
- [MmeasDraw](MmeasDraw.md)
- [MmeasFindMarker](MmeasFindMarker.md)
- [MmeasFree](MmeasFree.md)
- [MmeasGetResult](MmeasGetResult.md)
- [MmeasGetResultSingle](MmeasGetResultSingle.md)
- [MmeasGetScore](MmeasGetScore.md)
- [MmeasInquire](MmeasInquire.md)
- [MmeasRestoreMarker](MmeasRestoreMarker.md)
- [MmeasSaveMarker](MmeasSaveMarker.md)
- [MmeasSetMarker](MmeasSetMarker.md)
- [MmeasSetScore](MmeasSetScore.md)
- [MmeasStream](MmeasStream.md)

