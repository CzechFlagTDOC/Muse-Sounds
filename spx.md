# `spx` format

## **WARNING:** I strongly recommend that you do not distribute files extracted using this documentation.
While it's probably fine to distribute tools people can use to extract sounds themselves, I think it likely that distributing the extracted files is piracy, even for free sounds.
If you make a tool that allows users to extract these files, you should add a warning along the lines of this one.

**This is not official documentation.** This is a reverse-engineered documentation of the `spx` format used in the Muse Sounds library. The original documentation is not available.

## Structure

The file has three parts:

```
+--------+-------+-------+--------+
| Header |  TOC  |  Key  |  Data  |
+--------+-------+-------+--------+
```

All numbers mentioned below are little-endian encoded.

## Header

1. An `int8` containing the type of this file.
2. Two `00` bytes.
3. The obfuscated header entry count, which is an `int16` if the above type is `0x14`, and an `int8` otherwise.
4. An `int32` of yet-unknown meaning.
5. An `int32` containing the first subtype value.
6. An `int32` containing the second subtype value.

All files I could find use type values `0x12`, `0x13` or `0x14`.

### Formula for translating the obfuscated header entry count to the effective header entry count:

For type `0x14`: f(x) = (0x7D - ((x and 0xFF) xor 0x08)) + (x and 0xFF00)
For type `0x13`: f(x) = (x ^ 0x31) - 2
For type `0x12`: f(x) = (x ^ 0x38) - 2

Note: All subtractions are unsigned 8-bit subtractions, and only one spx file in the entire library has an obfuscated header entry count greater than 0x0100, so take that function with a gain of salt

## Table of Contents

Each entry in the table of contents follows this format:

1. An `int8` of yet-unknown meaning.
2. An `int32` of yet-unknown meaning.

## Key

This field holds the 16-byte encryption key for this file. All following data is encrypted using this key, most likely using public/private key encryption.

## Data

Encrypted data.
