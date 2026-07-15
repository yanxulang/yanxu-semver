# 言版

言版（`yanxu-semver`）是言序生态的纯言序语义版本库，实现 SemVer 2.0.0 的严格解析与优先级比较，并提供常用版本范围匹配。

## 安装

使用言包添加到当前项目：

```sh
yanbao add 言版 --git https://github.com/yanxulang/yanxu-semver.git --version '^0.1'
```

```yanxu
引「包:言版」为 言版；

言 言版.比较（「1.4.0」，「2.0.0」）；
言 言版.满足（「1.4.0」，「^1.2.0」）；
言 言版.最大满足（【「1.2.0」，「1.9.0」，「2.0.0」】，「^1.0.0」）；
```

支持严格版本、构建标识、预发布优先级、比较运算符、空格交集、`||` 并集、`^`、`~`、部分版本与 `x/*` 通配。所有解析错误以 `YANBAN_` 前缀抛出。

```sh
yanxu 查 src/言版.yx
yanxu 试 tests
yanxu 字节 tests/语义版本.yx
```

公共接口见 [docs/API.md](docs/API.md)。本项目采用 MIT 许可证。
