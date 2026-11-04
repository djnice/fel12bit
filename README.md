# P7 FEL 12-bit gray test

Measurements of Dolby Vision profile 7 FEL precision on the Oppo, the Amlogic S922X and the Amlogic S928X
(CoreELEC FEL composition), from lossless HDMI tunnel captures of a 12-bit gray test pattern.

- `index.html`: Can you see the last two bits? Measured errors against the eye's visibility threshold.

Published at https://djnice.github.io/fel12bit/

## Test files
- Set 2 (12-bit FEL gray with "12 bit" text and a 2000–4000 nit gradient, the same as 10-bit profile 8.1, an
  RGB FEL file and the near-black set): [P7_FEL_12bit_set2.zip](https://github.com/djnice/fel12bit/releases/download/set2/P7_FEL_12bit_set2.zip)
  ([release notes](https://github.com/djnice/fel12bit/releases/tag/set2))
- Set 1 (the first gray test file): the fixed IPT reference is on the same release page
  (set1_P7_FEL_12bit_gray_test_reference_IPT422p12_lossless.mkv).

## Licence
- **Code** (the scripts and the IPT tools, source and Windows builds): MIT.
- **Everything else** (test videos, IPT and YUV references, CSV files, README files, the measurement page):
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

This covers every test set published here (set 1, set 2 and the near-black set). Credit as
**djnice – https://github.com/djnice/fel12bit**. Details in [LICENSE](LICENSE).

## Credits
- The RPU in the test videos is derived from a profile 7 FEL sample by
  [R3S3t9999](https://github.com/R3S3t9999); we changed the NLQ threshold and the DM metadata.
- The device measurements (Oppo, S922X, S928X) come from HDMI captures by
  [DMDreview](https://www.youtube.com/@dmdreview).
