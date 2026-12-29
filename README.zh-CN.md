# protobuf

[English](README.md) | 简体中文

纯 Lin（`[pure]`）Protocol Buffers（`proto2` 与 `proto3`）二进制线协议编解码器、`.proto` Schema 解析器与 `std.gen` 代码生成器库。

- **100% 纯 Lin（`[pure]`）**：零第三方依赖、零 FFI（无 `std.ffi` / `@Extern` / `@Link`），仅依赖纯 Lin 包 `lin-community/bytes`（`>=0.3.1`）与 `lin-community/gen-kit`（`>=0.1.0`）。
- **二进制线协议编解码器（`src/wire.lin`、`src/proto_reader.lin`、`src/proto_writer.lin`）**：
  - `ProtoWriter` 与 `ProtoReader` 严格执行 10 字节 / 64 位 varint 溢出检查及可配置的子消息递归深度限制。
  - 支持 ZigZag 编解码（`sint32` / `sint64`）、小端 `fixed32`/`fixed64`/`sfixed32`/`sfixed64`，以及基于 `core.mem.BitCast` 的 IEEE-754 `float`/`double` 精确位重解释（附 `// SAFETY:` 契约）。
  - 支持 UTF-8 校验 `string`、长度前缀 `bytes`、零拷贝有界子消息读取、全部 packed repeated 类型、未知字段跳过（`SkipField`）与原始字段捕获（`ReadRawField`）。
- **`.proto` 词法与 AST 解析器（`src/schema.lin`、`src/schema_parse.lin`、`src/schema_options.lin`、`src/schema_validate.lin`）**：
  - 完整支持 `proto2` 与 `proto3`：`syntax`、`package`、`import`（`public` / `weak`）、`option`（含自定义与 `{ ... }` 聚合选项）、`message`（嵌套消息/枚举、`optional`/`required`/`repeated`、`map<K, V>`、`oneof`、`reserved`、`extensions`、`[packed = true]`、`[default = ...]`）、`enum`（负值与 `allow_alias`）、`service` 与 `rpc`（一元/客户端流/服务端流/双向流）、行/块注释及 `file:line:col` 诊断定位。
- **Lin 代码生成器与 `std.gen` 插件（`src/codegen*.lin`）**：
  - 生成零告警的 Lin `enum`（`FromProto` / `ToProto` / `FromProtoOrDefault`）、`struct`（`New` / `EncodeProto` / `EncodeProtoTo` / `DecodeProto` / `DecodeProtoFrom` / `MergeProtoFrom`）、`oneof` 代数枚举、确定性 `map<K, V>` 编码、packed 与 unpacked 重复字段解码、递归消息装箱、未知字段跳过以及面向纯 Lin gRPC 的 `service` / `rpc` 描述符常量。
  - 通过 `protobuf.RunCli()` 原生集成 `lin.toml` `[[generators]]`（`phase = "pre"`）。

## 近期变更（`0.1.9`）

- 修复绝对路径 `TempDir` 上的 `RelPathFromDir` 处理问题。
- 迁移 `std.gen` 别名，适配 Lin `>=0.22.0` 并清零编译告警。

## 安装

```toml
[dependencies]
"lin-community/protobuf" = "0.1.9"
```

```bash
lin fetch
```

要求 Lin `>=0.22.0`。依赖：`lin-community/bytes >=0.3.1`、`lin-community/gen-kit >=0.1.0`。

## 快速开始

### 1. 底层二进制线协议编解码

```lin
import protobuf

fun DemoWire() -> String ! protobuf.ProtoError {
	var w = protobuf.ProtoWriter.New()
	w.WriteInt32Field(1 as I32, 150 as I32)
	w.WriteStringField(2 as I32, "testing")
	w.WritePackedInt32(4 as I32, [3 as I32, 270 as I32, 86942 as I32])

	var r = protobuf.ProtoReader.New(w.Bytes())
	var text = ""
	for !r.IsEof() {
		let tag = try r.ReadTag()
		match tag.fieldNumber as I64 {
			1 => { _ = try r.ReadInt32() }
			2 => { text = try r.ReadString() }
			4 => { _ = try r.ReadPackedInt32() }
			_ => { _ = try r.SkipField(tag.wireType) }
		}
	}
	.Ok(text)
}
```

### 2. 解析 `.proto` Schema 并生成 Lin 代码

```lin
import protobuf

fun DemoCodegen() -> String ! protobuf.ParseError {
	let schema = """
		syntax = "proto3";
		package demo.v1;

		message User {
			int64 id = 1;
			string name = 2;
			repeated string roles = 3;
		}
		"""
	protobuf.GenerateFromProtoSourceDefault("user.proto", schema)
}
```

### 3. 通过 `lin.toml` `[[generators]]`（`phase = "pre"`）自动生成代码

添加生成器入口文件 `proto_gen.lin`：

```lin
import protobuf

pub fun Main() -> I64 {
	protobuf.RunCli()
}
```

在 `lin.toml` 中注册：

```toml
[dependencies]
"lin-community/protobuf" = "0.1.9"

[[generators]]
name = "pb"
phase = "pre"
entry = "proto_gen.lin"
inputs = ["proto/user.proto"]
output = ".lin/gen/pb"
```

随后在 `src/` 中直接导入并使用生成模块：

```lin
import pb

fun Example() -> pb.User ! protobuf.ProtoError {
	var u = pb.User.New()
	u.id = 42
	u.name = "Alice"
	let wire = u.EncodeProto()
	pb.User.DecodeProto(wire)
}
```

## 历史性能基线

`src/protobuf_bench_test.lin` 提供固定规模的 `@Bench` 基准用例，覆盖线协议编解码、packed repeated 解码、schema 解析与代码生成：

```bash
lin bench --samples 5 --time 200ms
```

历史基线运行环境：**Lin 0.20.0**（`aarch64-macos`，samples=5，time=200ms；1 KiB 载荷 / 64 个 packed int / 示例 `.proto`）：

| 基准 | 中位数 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchWireEncodeBytes1KB` | 14.0 µs | 70.0 MB/s | 2.1 KB | 4 |
| `BenchWireDecodeBytes1KB` | 14.4 µs | 67.8 MB/s | 1.4 KB | 5 |
| `BenchWirePackedInt32_1K` | 79.8 µs | 30.1 MB/s | 4.0 KB | 2 |
| `BenchSchemaParseSampleProto` | 108.2 µs | 2.9 MB/s | 16.1 KB | 86 |
| `BenchCodegenSampleProto` | 645.3 µs | 0.5 MB/s | 59.7 KB | 840 |

## 验证

```bash
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
