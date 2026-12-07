# 最终身份计划 v1：H 图标规范

官网：[finalidentityplan.org](https://finalidentityplan.org)

仓库：https://github.com/finalidentityplan/v1-shell-icons-spec

本仓库定义 H 字节到图标的映射：

- H 为 128 字节；
- H[0:64] 是一个 8×8 行优先图标阵列；
- H[64:128] 是第二个 8×8 行优先图标阵列；
- 字节 N 选择 `icons/byte_N.svg`。

本仓库同时包含 256 个 CC0 图标资产和清单。

## 文档

| 文档 | 内容 |
|---|---|
| [01-icons.md](zh/01-icons.md) | H 分半、阵列顺序、图标映射、清单 |
| [02-vectors.md](zh/02-vectors.md) | H 向量和图标序列校验 |

英文对应版本：

- [01-icons.md](en/01-icons.md)
- [02-vectors.md](en/02-vectors.md)

H 字段由 core 规范定义：

https://github.com/finalidentityplan/v1-core-spec

## 许可证

规范文本采用 CC BY 4.0；见 [LICENSE](LICENSE)。

`icons/` 下的 256 个图标资产采用 CC0 1.0；见
[icons/LICENSE](icons/LICENSE)。
