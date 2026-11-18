---
doctype: Reference
module: buf
function: index
product: Aurora-Imaging-Library-reference
version: 1200
path: "Reference / buf"
json_schema: 1
---

# buf

> The functions prefixed with Mbuf make up the Buffer module. The Buffer module allows you to allocate and control data buffers (storage areas) and containers (Aurora Imaging Library objects that hold buffers and other containers) that are typically operated on by functions of several Aurora Imaging Library modules. Examples of buffers include image buffers and lookup table (LUT) buffers. The module allows you to isolate regions of a buffer using child buffers or regions of interest, copy regions or bit-planes of a buffer to another buffer, and convert images grabbed from a camera with a Bayer filter into 3-band color images. The module can archive and retrieve buffer data in common storage formats (such as TIFF, JPEG, and AVI). The module also allows you to compress and decompress images and sequences, lossily or losslessly.

## Mbuf functions

- [MbufAlloc1d](MbufAlloc1d.md)
- [MbufAlloc2d](MbufAlloc2d.md)
- [MbufAllocColor](MbufAllocColor.md)
- [MbufAllocComponent](MbufAllocComponent.md)
- [MbufAllocContainer](MbufAllocContainer.md)
- [MbufAllocDefault](MbufAllocDefault.md)
- [MbufBayer](MbufBayer.md)
- [MbufChild1d](MbufChild1d.md)
- [MbufChild2d](MbufChild2d.md)
- [MbufChildColor2d](MbufChildColor2d.md)
- [MbufChildColor2dClip](MbufChildColor2dClip.md)
- [MbufChildColor](MbufChildColor.md)
- [MbufChildContainer](MbufChildContainer.md)
- [MbufChildMove](MbufChildMove.md)
- [MbufClear](MbufClear.md)
- [MbufClearCond](MbufClearCond.md)
- [MbufClone](MbufClone.md)
- [MbufControl](MbufControl.md)
- [MbufControlArea](MbufControlArea.md)
- [MbufControlContainer](MbufControlContainer.md)
- [MbufControlFeature](MbufControlFeature.md)
- [MbufConvert3d](MbufConvert3d.md)
- [MbufCopy](MbufCopy.md)
- [MbufCopyClip](MbufCopyClip.md)
- [MbufCopyColor2d](MbufCopyColor2d.md)
- [MbufCopyColor](MbufCopyColor.md)
- [MbufCopyComponent](MbufCopyComponent.md)
- [MbufCopyCond](MbufCopyCond.md)
- [MbufCopyMask](MbufCopyMask.md)
- [MbufCreate2d](MbufCreate2d.md)
- [MbufCreateColor](MbufCreateColor.md)
- [MbufCreateComponent](MbufCreateComponent.md)
- [MbufDiskInquire](MbufDiskInquire.md)
- [MbufExport](MbufExport.md)
- [MbufExportSequence](MbufExportSequence.md)
- [MbufFree](MbufFree.md)
- [MbufFreeComponent](MbufFreeComponent.md)
- [MbufGet1d](MbufGet1d.md)
- [MbufGet2d](MbufGet2d.md)
- [MbufGet](MbufGet.md)
- [MbufGetArc](MbufGetArc.md)
- [MbufGetColor2d](MbufGetColor2d.md)
- [MbufGetColor](MbufGetColor.md)
- [MbufGetHookInfo](MbufGetHookInfo.md)
- [MbufGetLine](MbufGetLine.md)
- [MbufGetList](MbufGetList.md)
- [MbufHookFunction](MbufHookFunction.md)
- [MbufImport](MbufImport.md)
- [MbufImportSequence](MbufImportSequence.md)
- [MbufInquire](MbufInquire.md)
- [MbufInquireContainer](MbufInquireContainer.md)
- [MbufInquireFeature](MbufInquireFeature.md)
- [MbufLink](MbufLink.md)
- [MbufLoad](MbufLoad.md)
- [MbufPut1d](MbufPut1d.md)
- [MbufPut2d](MbufPut2d.md)
- [MbufPut](MbufPut.md)
- [MbufPutColor2d](MbufPutColor2d.md)
- [MbufPutColor](MbufPutColor.md)
- [MbufPutLine](MbufPutLine.md)
- [MbufPutList](MbufPutList.md)
- [MbufRestore](MbufRestore.md)
- [MbufSave](MbufSave.md)
- [MbufStream](MbufStream.md)
- [MbufSetRegion](MbufSetRegion.md)
- [MbufTransfer](MbufTransfer.md)

