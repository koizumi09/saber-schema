# Saber Foundry shared schema

Language-neutral schema shared by the Saber Foundry compiler and IDE repositories.

## Type system

`type-system.json` is the source of truth for canonical Saber pin types, resources,
containers, Rust type mappings, and type-picker metadata. Both the Python compiler
and the TypeScript IDE load this file directly so those definitions cannot drift.

## Catalog node identity fields

`.saber` catalog node entries separate identity from implementation:

- The node key under `nodes` is the canonical node name used by graph instances,
  `.tests` suites, wire validation, and runtime traces.
- `displayName` is an optional human-facing label (spaces allowed). It is purely
  presentational and falls back to the node name.
- `function` is an optional top-level script function name for script nodes. It
  defaults to the node key and decouples the graph-facing node name from the
  function declaration in `script`. Runtime invocation and signature checks use
  the resolved function name; Rust function identifiers/keywords are validated
  against `function`, not the node key.
- `script` / `graph` keep pointing at the implementation file. Renaming a node
  therefore only changes the node key and references unless the user explicitly
  renames the script function or implementation file.

## Intrinsics (floor primitives)

`intrinsics.json` is the source of truth for the language-neutral built-in
intrinsic catalog (Frozen Semantics 1.1/1.2). Each entry carries the canonical
contract (`intrinsic`, `exec`, `inputs`, `outputs`, optional `typeParams`,
`typeConstraints`, `partial`). The compiler uses it to validate project
`kind: "primitive"` catalog entries and to expose the built-in catalog to the
IDE; the runtime binds intrinsic IDs to host implementations.

The type system and intrinsics documents are versioned independently from the
`.saber` catalog schema, the worker protocol, and the CLI JSON report.

## Versioning notes

- `type-system.json` version 3: adds `dynamicPinType` (`dynamic`), the
  runtime-typed Python script pin marker distinct from the dynamic canonical
  value type `Value` (`dynamicType`). `dynamic` is only valid as a top-level
  pin on Python script nodes and is validated at Python-to-Python boundaries.
- `type-system.json` version 2: `any` is retired; dynamic data is `Value`
  (prelude enum). Canonical types/resources carry `valueClass`
  (`copy`, `immutable`, `shared`, `affine`, `linear`). `preludeTypes` lists the
  prelude nominal types (`Value`, `Result`, `Error`).
- `intrinsics.json` schema version 1, semantics version 1.
