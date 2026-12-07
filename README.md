# Final Identity Plan v1 - H Icons Specification

Website: [finalidentityplan.org](https://finalidentityplan.org)

Repository: https://github.com/finalidentityplan/v1-shell-icons-spec

This repository defines the H byte-to-icon mapping:

- H is 128 bytes;
- H[0:64] is one 8×8 row-major icon grid;
- H[64:128] is a second 8×8 row-major icon grid;
- byte N selects `icons/byte_N.svg`.

The repository also contains the 256 CC0 icon assets and their manifest.

## Documents

| Document | Content |
|---|---|
| [01-icons.md](en/01-icons.md) | H split, grid order, icon mapping, manifest |
| [02-vectors.md](en/02-vectors.md) | H vectors and icon sequence checks |

Chinese counterparts:

- [01-icons.md](zh/01-icons.md)
- [02-vectors.md](zh/02-vectors.md)

The H field is defined by the core specification:

https://github.com/finalidentityplan/v1-core-spec

## License

The specification text is licensed under CC BY 4.0; see [LICENSE](LICENSE).

The 256 icon assets under `icons/` are licensed under CC0 1.0; see
[icons/LICENSE](icons/LICENSE).
