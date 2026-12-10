# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (2026-12-08)

First release.

- `parse` / `parse_all`: YAML 1.2.2 with the core schema, every document
  of a stream; block and flow collections, all five scalar styles,
  complex keys, anchors and aliases, tags and directives.
- `Value` and `Mapping`: an ordered tree whose keys may be any value;
  integers without a size limit.
- `ReadOptions.max_nodes` against alias bombs, and a nesting limit
  (`MAX_DEPTH`).
- `YamlError` with `line:col` and, for typed decoding, the path of the
  value; messages say what to write.
- Writer (`to_str`, `to_str_all`, `Value::to_flow`): block style, flow
  for empty collections or on request, quotes only where needed,
  literal blocks for text over several lines (`Options`: indent, width,
  flow).
- `#[derive(Yaml)]` with `ToYaml` / `FromYaml`, and `from_str`,
  `to_value`, `from_value`.
- Passes every case of yaml-test-suite. Pure Nabi, every target
  including wasm. Needs Nabi 0.1.13 or later.
