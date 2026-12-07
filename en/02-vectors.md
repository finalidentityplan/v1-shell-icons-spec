# Final Identity Plan v1: H Icon Test Vectors

Website: [finalidentityplan.org](https://finalidentityplan.org)

This document supplements [01-icons.md](01-icons.md).

## 1. H

Length: 128 B. SHA-256:

```
2e4f6819b1735df451a1693eb485ee84e7091b8a942e7c34c2f018bc3643b624
```

Complete H:

```
5aaf63bd3de8c07fd36a33d61eefbfae436368f44fecf389556961e13defaae4a939dd59
1a446d3e1d14020ccbc838570a3839c28c9a4b48e15d207dbcb88ec3bbfda90c2239f03f
7eccc6da15b8273a3ca92859f7071d30231b09fbf29cd85152a7019ba3cd07baab1416ef
a96e90ba7696caff8061647f89d30914fb8099a6
```

## 2. Two Grids

H1:

```
5aaf63bd3de8c07fd36a33d61eefbfae436368f44fecf389556961e13defaae4a939dd59
1a446d3e1d14020ccbc838570a3839c28c9a4b48e15d207dbcb88ec3
```

H2:

```
bbfda90c2239f03f7eccc6da15b8273a3ca92859f7071d30231b09fbf29cd85152a7019b
a3cd07baab1416efa96e90ba7696caff8061647f89d30914fb8099a6
```

## 3. Icon Sequence

The icon identifier is the byte value. First 16:

```
90, 175, 99, 189, 61, 232, 192, 127, 211, 106, 51, 214, 30, 239, 191, 174
```

Last 16:

```
118, 150, 202, 255, 128, 97, 100, 127, 137, 211, 9, 20, 251, 128, 153, 166
```

Complete 128:

```
90, 175, 99, 189, 61, 232, 192, 127, 211, 106, 51, 214, 30, 239, 191, 174, 67, 99, 104, 244, 79, 236, 243, 137, 85, 105, 97, 225, 61, 239, 170, 228, 169, 57, 221, 89, 26, 68, 109, 62, 29, 20, 2, 12, 203, 200, 56, 87, 10, 56, 57, 194, 140, 154, 75, 72, 225, 93, 32, 125, 188, 184, 142, 195, 187, 253, 169, 12, 34, 57, 240, 63, 126, 204, 198, 218, 21, 184, 39, 58, 60, 169, 40, 89, 247, 7, 29, 48, 35, 27, 9, 251, 242, 156, 216, 81, 82, 167, 1, 155, 163, 205, 7, 186, 171, 20, 22, 239, 169, 110, 144, 186, 118, 150, 202, 255, 128, 97, 100, 127, 137, 211, 9, 20, 251, 128, 153, 166
```

## 4. Asset Manifest

SHA-256 of `icons/index.csv`:

```
c1e50a22364c090305b42c96f61bc821ac96306b20daec5e55dfbf29fe960ad1
```

Assets MUST cover 0..255; each byte maps exactly to `byte_<b>.svg`.

## 5. Checks

An implementation MUST verify:

- H is 128 B;
- H1/H2 order;
- 8×8 row-major order;
- every byte has an asset;
- the icon sequence equals the H byte sequence.
