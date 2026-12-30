# eider-json

**JSON for [Eider](https://github.com/eider-lang/eider-lang) programs: read and write your own types, or work with any document as a tree.**

[Reference](docs/reference.md) · [Development](docs/development.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has had no outside security audit.
> For untrusted input use `from_bytes`, `from_string` or `parse_with`: plain `json.parse` has no size limit.

- **Your types, no mapping code.** Derive `Serialize` and `Deserialize` on a record or an enum and it goes to JSON and back.
- **Errors that say where.** A wrong value is reported by its place (`items[1].qty`), a syntax error by line, column and byte.
- **Strict.** It reads RFC 8259 JSON and nothing looser: no comments, no trailing commas. A member that your type does not have is an
  error unless you allow it.
- **Limits by default.** Reading into a type stops at 8 MiB, 64 levels of nesting and 100,000 items per container, and refuses repeated keys.
- **Numbers stay exact.** A document keeps the text of every number, so nothing is rounded on the way through.
- **No capabilities.** It is pure Eider: it can't open a file or a socket.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.12. In a project (`eider new app` makes one):

```sh
eider add json --git https://github.com/eider-lang/eider-json.git --version 0.12.0
```

The package uses nothing, so it needs no grants in `eider.toml`. Then `import json`.

## Examples

### Read and write a type

```rust
import std.serialization
import std.utf8
import json

@[derive(Serialize, Deserialize), serialization(rename_all = "camelCase")]
type User = {
    @[serialization(name = "id")] user_id: u64,
    display_name: String,
    @[serialization(default)] score: i32,
    email: Option[String],
}

fn main() uses io {
    let r: Result[User, serialization.Error] = json.from_string(r#"{"id": 7, "displayName": "Ada"}"#.to_string())
    match r {
        Ok(user) => {
            print("{user.display_name} has {user.score} points")
            print(json.to_string(user).unwrap())
        }
        Err(e) => print(utf8.lossy(serialization.error_text(e)))
    }
}
```

```text
Ada has 0 points
{"id":7,"displayName":"Ada","score":0,"email":null}
```

### An error names its place

```rust
import std.serialization
import std.utf8
import json

@[derive(Serialize, Deserialize)]
type Item = { sku: String, qty: u32 }

@[derive(Serialize, Deserialize)]
type Order = { items: List[Item] }

fn main() uses io {
    let text = r#"{"items": [{"sku": "a", "qty": 1}, {"sku": "b", "qty": -5}]}"#
    let r: Result[Order, serialization.Error] = json.from_bytes(text.bytes())
    match r {
        Ok(order) => print("{order.items.len()} items")
        Err(e) => print(utf8.lossy(serialization.error_text(e)))
    }
}
```

```text
items[1].qty: expected a u32, the number is out of range
```

### Work with a document as a tree

```rust
import std.utf8
import json

fn main() uses io {
    match json.parse_with(r#"{"user": {"name": "Ada", "langs": ["en", "fr"]}}"#.bytes(), json.limits()) {
        Ok(doc) => {
            let langs = json.path(doc, doc.root, List["user".bytes(), "langs".bytes()]).unwrap()
            print("{json.len(doc, langs)} languages")
            print(utf8.lossy(json.write(doc, langs)))
        }
        Err(e) => print(utf8.lossy(json.error_text(e)))
    }
    match json.parse("[1, 2,]".bytes()) {
        Ok(_) => print("ok")
        Err(e) => print(utf8.lossy(json.error_text(e)))
    }
}
```

```text
2 languages
["en","fr"]
trailing comma in an array at line 1, column 7 (byte 6)
```

## What is in the box

| Part | What it does |
|---|---|
| `from_string`, `from_bytes`, `to_string`, `to_bytes` | Typed values, shaped by `@[serialization(...)]` and `@[json(...)]` |
| `parse`, `parse_with`, `path`, `field`, `at`, `as_str`, `as_int` | Read a document as a tree |
| `new_doc`, `new_object`, `new_array`, `write`, `quote` | Build a document and write it |
| `Serializer`, `Deserializer` | The JSON format for `std/serialization`, for your own implementations |

The [reference](docs/reference.md) has more, and the comment at the top of [json.ei](json.ei) has every detail and limit.

It is used by eider-lang (eider-doc), [eider-http](https://github.com/eider-lang/eider-http), [eider-rpc](https://github.com/eider-lang/eider-rpc), [eider-openapi](https://github.com/eider-lang/eider-openapi),
[eider-analyzer](https://github.com/eider-lang/eider-analyzer) and [eider-profiler](https://github.com/eider-lang/eider-profiler).

## Limits

- `json.parse` is lenient about size and repeated keys: it has no size limit and allows a key twice. `parse_with(src, json.limits())` does not.
- In a tree, only integers that fit in `i64` are also available as values. Other numbers are available as their text.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run the tests
```

[docs/development.md](docs/development.md) says how the scripts choose a toolchain and how versions work.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
