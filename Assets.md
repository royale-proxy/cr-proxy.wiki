## Reversing CR Assets

## CSV Files
CSV files are unchanged from CoC
[Csv Files](https://github.com/clugh/cocdp/wiki/Csv%20Files)

## SC Files
SC are lzma compressed like CSV. Skip the first 26 bytes of the SC file then add 4 0x00 to offset 9. This is much like CSV format. After decompression the header is the same as CoC [SC files](https://github.com/clugh/cocdp/wiki/Sc%20Files), except 5 byte record header has different types.
For more info read https://github.com/umop-aplsdn/sc_decode/wiki