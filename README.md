# protobuf

English | [简体中文](README.zh-CN.md)

Pure-Lin Protocol Buffers (`proto2` & `proto3`) binary wire format codec, `.proto` schema parser, and `std.gen` source code generator.

- **100% Pure Lin (`[pure]`)**: Zero third-party dependencies, zero FFI (`std.ffi` / `@Extern` / `@Link`); depends only on pure-Lin packages `lin-community/bytes` (`>=0.3.1`) and `lin-community/gen-kit` (`>=0.1.0`).
- **Binary Wire Format Codec (`src/wire.lin`, `src/proto_reader.lin`, `src/proto_writer.lin`)**:
  - `ProtoWriter` & `ProtoReader` with strict 10-byte / 64-bit varint overflow checks and configurable submessage recursion limits.
  - ZigZag encoding/decoding (`sint32` / `sint64`), little-endian `fixed32`/`fixed64`/`sfixed32`/`sfixed64`, and bit-exact IEEE-754 `float`/`double` via `core.mem.BitCast`.
  - UTF-8 validated `string`, length-delimited `bytes`, zero-copy bounded submessage readers, all packed repeated types, and unknown field skipping (`SkipField`) & raw capture (`ReadRawField`).
- **`.proto` Lexer & Schema AST Parser (`src/schema.lin`, `src/schema_parse.lin`, `src/schema_options.lin`, `src/schema_validate.lin`)**:
  - Full `proto2` & `proto3` support: `syntax`, `package`, `import` (`public` / `weak`), `option` (including custom & aggregate `{ ... }` options), `message` (nested messages, nested enums, `optional` / `required` / `repeated`, `map<K, V>`, `oneof`, `reserved`, `extensions`, field options like `[packed = true]` & `[default = ...]`), `enum` (negative values & `allow_alias`), `service` & `rpc` (unary, client-streaming, server-streaming, bidi-streaming), line/block comments, and `file:line:col` parse diagnostics.
- **Lin Code Generator & `std.gen` Plugin (`src/codegen*.lin`)**:
  - Generates idiomatic, warning-free Lin `enum`s (`FromProto` / `ToProto` / `FromProtoOrDefault`), `struct`s (`New` / `EncodeProto` / `EncodeProtoTo` / `DecodeProto` / `DecodeProtoFrom` / `MergeProtoFrom`), `oneof` algebraic enums, deterministic `map<K, V>` encoding, packed & unpacked repeated decoding, recursive message boxing, unknown field skipping, and `service` / `rpc` descriptor metadata constants ready for pure-Lin gRPC.
  - Native `lin.toml` `[[generators]]` (`phase = "pre"`) integration via `protobuf.RunCli()`.

## Recent Changes (`0.1.9`)

- Fixed `RelPathFromDir` handling on absolute `TempDir` paths.
- Migrated `std.gen` aliases, upgraded compatibility to Lin `>=0.22.0`, and cleared compiler warnings.

## Installation

```toml
[dependencies]
"lin-community/protobuf" = "0.1.9"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`. Dependencies: `lin-community/bytes >=0.3.1`, `lin-community/gen-kit >=0.1.0`.

## Quick Start

### 1. Low-Level Binary Wire Codec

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

### 2. Parsing `.proto` Schemas & Generating Lin Code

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

### 3. Automatic Code Generation via `lin.toml` `[[generators]]` (`phase = "pre"`)

Add a tiny generator entry file `proto_gen.lin` to your project:

```lin
import protobuf

pub fun Main() -> I64 {
	protobuf.RunCli()
}
```

Register it in `lin.toml`:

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

Then import and use the generated module directly in `src/`:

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

## Historical Performance Baseline

`src/protobuf_bench_test.lin` provides fixed-size `@Bench` benchmarks for wire encode/decode, packed repeated decoding, schema parsing, and code generation:

```bash
lin bench --samples 5 --time 200ms
```

Historical baseline run (**Lin 0.20.0**, `aarch64-macos`, samples=5, time=200ms; 1 KiB payload / 64 packed ints / sample `.proto`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchWireEncodeBytes1KB` | 14.0 µs | 70.0 MB/s | 2.1 KB | 4 |
| `BenchWireDecodeBytes1KB` | 14.4 µs | 67.8 MB/s | 1.4 KB | 5 |
| `BenchWirePackedInt32_1K` | 79.8 µs | 30.1 MB/s | 4.0 KB | 2 |
| `BenchSchemaParseSampleProto` | 108.2 µs | 2.9 MB/s | 16.1 KB | 86 |
| `BenchCodegenSampleProto` | 645.3 µs | 0.5 MB/s | 59.7 KB | 840 |

## License

Apache-2.0 — see [LICENSE](LICENSE).
