# eider-json: reference

The [README](../README.md) has the introduction and complete examples.

- `json.parse(bytes)` returns a `Doc` or an `Error` (`error_text` formats it); nodes are
  `u32` ids into the arena: `kind`, `as_bool`, `as_int`, `num_text`, `as_str`, `len`, `at`,
  `get`, `field`, `path`.
- `new_doc`, `new_null`, `new_int`, `new_string`, `new_array`, `new_object`, ... build a
  document (children before parents); `write` prints one, `quote` one JSON string (invalid
  UTF-8 becomes U+FFFD, so the output is always valid JSON).
- Numbers keep their exact text; integers that fit in i64 are also values.

- Typed values: JSON is the format for `std/serialization` (eider-lang 0.6). A type that is
  `Serialize` / `Deserialize` goes to JSON with `json.to_bytes(x)` / `json.to_string(x)` and comes
  back with `json.from_bytes(src)` / `json.from_string(s)` (the type to read is the expected
  one). Your records and enums opt in with `@[derive(Serialize, Deserialize)]`;
  `@[serialization(...)]` shapes them for every format and `@[json(...)]` for JSON only:

  ```eider
  import std.serialization
  import json

  @[derive(Serialize, Deserialize), serialization(rename_all = "camelCase")]
  type User = { @[serialization(name = "id")] user_id: u64, display_name: String, @[serialization(default)] score: i32 }

  // let r: Result[User, serialization.Error] = json.from_string(text)
  // json.to_string(user)
  ```

  Write `impl serialization.Serialize for User { ... }` to replace the derived one. The format itself
  is `json.Serializer` and `json.Deserializer` (`json.deserializer(doc, id)` reads part of a
  document that is parsed already).

  `from_bytes` parses within `limits()` (size, depth, string and container limits, no
  repeated keys), rejects members no field takes unless the type says
  `@[json(unknown = "ignore")]`, and names the place of every error (`items[3].qty`).

The module documentation (`//!` at the top of [json.ei](../json.ei)) has the details and limits.

Used by: eider-lang (eider-doc), eider-http, eider-rpc, eider-openapi, eider-analyzer, eider-profiler.
