# Final Identity Plan v1: H Icon Mapping

Website: [finalidentityplan.org](https://finalidentityplan.org)

The H field is defined by the core specification:

https://github.com/finalidentityplan/v1-core-spec

## 1. Input

The input is the 128-byte H field of a certificate:

```
H = H[0] || H[1] || ... || H[127]
```

H is a certificate index, not a signature and not an authentication tag.

## 2. Two Grids

```
H1 = H[0:64]
H2 = H[64:128]
```

- `H1` is rendered as the first 8×8 icon grid;
- `H2` is rendered as the second 8×8 icon grid;
- both grids are required and their order MUST NOT be swapped.

## 3. Grid Order

Each 64-byte half is row-major:

```
index = row * 8 + col
row   = 0..7
col   = 0..7
```

That is:

```
H[0]  H[1]  ... H[7]
H[8]  H[9]  ... H[15]
...
H[56] H[57] ... H[63]
```

`H2` uses the same order.

## 4. Byte-to-Icon Mapping

For byte value `b`:

```
icon(b) = icons/byte_<b>.svg
b = 0..255
```

- no permutation;
- no hash truncation;
- no glyph substitution;
- no two bytes map to the same icon;
- the assets MUST cover all 256 values.

The icon identifier for byte `b` is `b` itself.

## 5. Asset Manifest

`icons/index.csv` records the file for each byte:

```
byte,file,material,icon,status
```

- `byte` is 0..255;
- `file` is `byte_<byte>.svg`;
- each byte appears exactly once.

Manifest SHA-256:

```
c1e50a22364c090305b42c96f61bc821ac96306b20daec5e55dfbf29fe960ad1
```

## 6. Security Semantics

- icons are only for out-of-band comparison of H;
- matching icons only mean both sides see the same H;
- icons are not signatures and do not make a certificate trusted;
- icons add no security strength to H;
- icon shape, stroke width, spacing, and layout margins are visual properties,
  not part of this byte mapping.

## 7. Conformance

An implementation MUST verify:

- H is exactly 128 bytes;
- both 64-byte halves are present;
- every byte has an asset;
- grid order is row-major;
- the H1/H2 and icon sequence match the vectors.
