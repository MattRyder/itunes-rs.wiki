# HDFM File Format
All sizes are given in bytes

**Attribute Name**|**Offset**|**Length**|**Description**
:-----:|:-----:|:-----:|:-----:
File Signature|0x00|0x04| File Signature (ASCII: "hdfm", Bytes: 104, 100, 102, 109)
HDFM Header Size|0x04|0x04| Size of the HDFM header
Total File Size|0x08|0x04| Total length of the file
Unknown Value 1|0x0C|0x04| Unknown Value 1
Version String Length|0x10|0x01| Length of the Version String (VSLEN)
Version String|0x11| VSLEN| Version of iTunes that authored the file