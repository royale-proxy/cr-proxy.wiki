## Reversing CR Assets

## CSV Files
CSV files are unchanged from CoC
[Csv Files](https://github.com/clugh/cocdp/wiki/Csv%20Files)

## SC Files
SC are lzma compressed like CSV. Skip the first 26 bytes of the SC file then add 4 0x00 to offset 9. This is much like CSV.