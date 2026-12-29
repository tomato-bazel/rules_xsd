<!-- Generated from //docs:README.md.tmpl. Edit that file, then: bazel run //docs:module_readme.write -->
# rules_xsd

Bazel rules for XSD: offline schema validation + XSD→RDF/OWL vocabulary generation (the rules_xsd seed lifted from uslm).

## Status: v0.0.1 — scaffold

No public surface yet. See `CHANGELOG.md` for what has shipped.

## Install

Add the registry to `.bazelrc`. Bazel asks registries in order, so keep it first:

```
common --registry=https://registry.tbzl.dev/
common --registry=https://bcr.bazel.build/
```

Then in `MODULE.bazel`:

```starlark
bazel_dep(name = "rules_xsd", version = "0.0.1")
```

## API reference

- [`providers.md`](docs/providers.md): `XsdInfo`
- [`defs.md`](docs/defs.md): `xsd_schema`, `xsd_to_vocab`, `xsd_validate_test`
