# ts-constgen

Constant generator for tree-sitter grammars.

This is currently a shell script, although may be rewritten in Rust at some
point to allow for flexibility. It will generate constant files to add to
bindings for the name of nodes and fields.

Note, this repository has a `mise.toml` file, if you use
[mise](https://mise.jdx.dev) run `mise install` oherwise you will need to
manually ensure [jq](https://jqlang.org) is available for the script to read the
`grammar.json` file.

## License

This repository is licensed under the Apache-2.0 license as described in
the local [LICENSE](./LICENSE) file.
