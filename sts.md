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
2. The file name.
3. An `int64` number showing the begin byte of the file (inclusive) in this file.
4. An `int64` number showing the end byte of the file (exclusive) in this file.

The structure of each header entry in a scrambled file looks like this:

3. A scrambled `int64` number showing the begin byte of the file (inclusive) in this file.
4. A scrambled `int64` number showing the end byte of the file (exclusive) in this file.
1. An `int32` number showing the length of the file name.
2. The file name.

### Data

All files concatenated without a delimiter, scrambled or not depending on the format
