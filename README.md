<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# yaml

[![CI](https://github.com/nabi-lang/yaml/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/yaml/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/yaml?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/yaml) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

YAML ([1.2.2](https://yaml.org/spec/1.2.2/), core schema) for Nabi: a
`Value` tree, a reader for every document of a stream with `line:col`
errors that say what to write, a block and flow writer, and typed
conversion with `#[derive(Yaml)]`. The API follows the `json` and `toml`
packages: `parse` / `to_str` / `from_str` / `to_value` / `from_value`,
with `ToYaml` / `FromYaml` traits.

## Add it

```sh
nabi add yaml
```

Needs Nabi 0.1.13 or later.

## Usage

```nabi
let v = try! yaml::parse("name: geom\nsizes: [1, 2.5]\nhost: &h {port: 80}\nbackup: *h\n");
println(v.get("name")?.as_str() ?? "");          // geom
assert(v.get("sizes")?.at(1)?.as_f64() == 2.5);
assert(v.get("backup") == v.get("host"));       // an alias is a copy
print(v.to_str());                               // block style
println(v.to_flow());                            // {name: geom, sizes: [1, 2.5], ...}

#[derive(yaml::Yaml, PartialEq, Debug)]
struct Server { host: str; port: u16 = 8080; }

let s = try! yaml::from_str::<Server>("host: a.example\n");
assert(s.port == 8080u16);
assert(yaml::to_str(s) == "host: a.example\nport: 8080\n");
```

Plain scalars resolve by the core schema: `null`, `~`, `true`, `0x1F`,
`0o17`, `1e3`, `.inf` and `.nan` are typed, everything else (`yes`, `on`,
`2001-12-14`) is a string. Integers have no size limit. Mapping keys may
be any value and keep their order; a key given twice is an error.

Tags of the core schema (`!!str`, `!!int`, `!!float`, `!!bool`,
`!!null`, `!!seq`, `!!map`) are applied; other tags are read but not
kept, so a scalar with one is a string. Aliases are expanded as copies,
and `ReadOptions.max_nodes` (a million by default) stops a document that
would expand past it. `<<` is an ordinary key.

## Docs

https://docs.nabi-lang.org/packages/yaml/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option. `tests/valid.txt` and `tests/invalid.txt` are built from
[yaml-test-suite](https://github.com/yaml/yaml-test-suite)
(data-2022-01-17), MIT License, Copyright (c) 2016-2020 Ingy döt Net.
