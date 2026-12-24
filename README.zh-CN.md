# protobuf

纯 Lin（`[pure]`）Protocol Buffers v3 线协议、Schema 解析器与代码生成器库。

## 特性

- **零 FFI、全文件 `<= 540L`**（按语义拆分为 `wire` / `proto_reader` / `proto_writer` / `schema` / `schema_parse` / `schema_options` / `schema_validate` / `codegen` / `codegen_encode` / `codegen_emit` / `codegen_cli`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。
- **安全注释完备**：4 处 `mem.BitCast` 均附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/protobuf
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
