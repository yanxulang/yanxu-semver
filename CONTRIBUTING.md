# 参与贡献

## 开发环境

- 言序 1.1.6 或更高的 1.x 稳定版。
- Git。
- 不需要第三方包、数据库或网络服务。

## 验证

在仓库根目录执行：

```sh
yanxu 包 .
find src tests examples benchmarks -type f -name '*.yx' -print | while IFS= read -r file; do
  yanxu 格 "$file" | cmp - "$file"
  yanxu 查 "$file"
done
yanxu 试 tests --json
for file in tests/*.yx; do yanxu 字节 "$file"; done
yanxu 字节 examples/选择版本.yx
yanxu 字节 examples/安全解析.yx
yanxu 编 . -o /tmp/yanxu-semver.yxb --release
```

## 变更要求

- 解析与优先级改动必须对照 SemVer 2.0.0 规则添加正常、边界和无效输入规格。
- 范围语法改动必须同时覆盖下界、上界、零主版和预发布语义。
- 新增抛出路径必须使用稳定 `YANBAN_` 代码，并为无异常入口添加对照测试。
- 不得扩大宿主权限；确有必要时必须单独设计、记录威胁模型并进行版本评审。
- 更新公共 API 后重新生成 `docs/API.md`，并同步 README、指南和更新记录。

## 提交粒度

每个提交聚焦一个可验证步骤。不要把格式化、大范围重构和无关文档混入同一个功能提交。
