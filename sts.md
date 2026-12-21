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

If the format name is the string "StaffPad Sample File", the data is in the format below. If the format name is the string "StaffPad Scrambled Sample File", however, the data is in a pseudo-encrypted format, henceforth referred to as "scrambled".

### TOC (Table of contents)

The structure of each header entry in an unscrambled file looks like this:

1. An `int32` number showing the length of the file name.
2. File name, without a delimiter
3. An `int64` number showing the begin byte of the file (inclusive) in this sts file
4. An `int64` number showing the end byte of the file (exclusive) in this sts file

Example extracted from `Piano.sts` (hex):
```
1C 00 00 00 53 74 65 69 6E 77 61 79 5F 4D 69 78
65 64 5F 66 5F 75 70 5F 41 23 30 2E 6F 70 75 73
40 74 00 00 00 00 00 00 85 9D 05 00 00 00 00 00
```

In a scrambled file, however, each header entry looks like this:

1. A scrambled `int64` containing the start offset of the archived data
2. A scrambled `int64` containing either the end offset or size of the archived data
3. An unscrambled `int64` containing the length of the following name
4. The scrambled file name

Example extracted from `Tenors.sts` (hex):
```
93 E7 6D FB 05 39 B8 4B 50 BB 57 E4 29 59 9C 92
50 00 00 00 44 3B B7 FD 7B 65 1A 11 3E 1E 6A 2D
27 10 61 CF CC 13 16 2A 31 EF E0 B6 C6 C1 77 11
07 04 F0 66 71 9C C4 57 C8 AF 23 6C 03 07 57 3A
E5 AA B8 A0 FD AF 05 02 A1 2A C1 23 F8 F5 81 68
A4 96 4B D4 E1 B5 CA 8D 01 69 F9 8F 1D 7C BC F6
DD 27 DD DF
```

### Data

All files concatenated without a delimiter, scrambled or not depending on the format
