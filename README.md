# tree-sitter-streamdevice-proto

[![CI](https://github.com/grammar-grove/tree-sitter-streamdevice-proto/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-streamdevice-proto/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for StreamDevice protocol files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[minijackson/tree-sitter-streamdevice-proto](https://github.com/minijackson/tree-sitter-streamdevice-proto) at commit
`997886c014a253aca44314d0a4749fa9a8d08ca3`. Upstream history holds an example file from StreamDevice (LGPL), so it
was not carried over, and the tests here were written anew. The repository is not a fork: do not merge upstream into
it.

## Known limitations

See the [open issues](https://github.com/grammar-grove/tree-sitter-streamdevice-proto/issues) for input that does not
parse yet. The `.proto` file type is shared with Protocol Buffers, so an editor has to choose by content or location.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE). The copyright lines cover the upstream grammar (Rémi NICOLE), the `regex_pattern` rule taken from
[tree-sitter-javascript](https://github.com/tree-sitter/tree-sitter-javascript) (Max Brunsfeld) and the changes made
here.
