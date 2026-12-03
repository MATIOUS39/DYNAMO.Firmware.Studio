Android TV Box Pack/Unpack Toolkit
About

Tools for unpacking, modifying, and repacking Android TV Box firmware packages (usually .zip or .img files containing system partitions). Supports common box brands like Xiaomi Mi Box, NVIDIA Shield, Amazon Fire TV, and generic ARM64 boxes.

Features
✅ Unpack zip/IMG firmware files
✅ Edit build.prop, dolby_config, audio/visual configs
✅ Add/remove system apps and .apk files
✅ Repack and generate flashable firmware packages
✅ Checksum verification (MD5/SHA1/SHA256)
✅ Partition extraction and recombining
✅ Smali/Baksmali decompilation for Smali mods
Supported Formats:
img (disk/partition images)
Supported Devices:
Xiaomi Mi Box / Android TV
NVIDIA Shield TV
Amazon Fire TV / Fire TV Stick
Generic ARM64/ARM32 boxes
Custom AOSP-based boxes

 WARNING
Modifying firmware can brick your device! Always:

Create a NANDroid backup via recovery
Stock firmware backup is mandatory
Flash at your own risk
Understand the exact box model and firmware version
Prerequisites
Python 3.8+ (or appropriate runtime for your choice)
python3-zipfile, python3-lzma, python3-gzip (or equivalent)
bmaptool / dd for imaging
Box-specific tools (may need fastboot, adb, mkbootimg)
Java for some Smali operations
License
MIT - free for personal and commercial use. See LICENSE for details.
