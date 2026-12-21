# `sts` format

**This is not official documentation.** This is a reverse-engineered documentation of the `sts` format used in the Muse Sounds library. The original documentation is not available.

**`Muse Drumline` uses a new format which hasn't been decrypted**. It seems that the new format is encrypted to some extent, and I haven't found a way to fully decrypt the new format yet.

From what I can tell, this file format is based on StaffPad's sample file format.

## Structure

The file has three parts:

```
+--------+-------+--------+
| Header |  TOC  |  Data  |
+--------+-------+--------+
```

All numbers mentioned below are little-endian encoded.

### Header

1. An `int32` number containing the length of the following header string.
2. A string of that length, indicating the format of the following data.
3. An `int32` number containing the number of below header entries.
4. If the file is "scrambled", a 16-byte encryption key.

If the format name is the string "StaffPad Sample File", the data is in the format below. If the format name is the string "StaffPad Scrambled Sample File", however, the data is in a pseudo-encrypted format, henceforth referred to as "scrambled".

### TOC (Table of contents)

The structure of each header entry in an unscrambled file looks like this:

1. An `int32` number showing the length of the file name.
2. The potentially scrambled file name.
3. A potentially scrambled `int64` number showing the begin byte of the file (inclusive) in this file.
4. A potentially scrambled `int64` number showing the end byte of the file (exclusive) in this file.

Example extracted from `Piano.sts` (hex):
```
1C 00 00 00 53 74 65 69 6E 77 61 79 5F 4D 69 78
65 64 5F 66 5F 75 70 5F 41 23 30 2E 6F 70 75 73
40 74 00 00 00 00 00 00 85 9D 05 00 00 00 00 00
```

### Data

All files concatenated without a delimiter, scrambled or not depending on the format
