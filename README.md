# Saber Foundry shared schema

Language-neutral schema shared by the Saber Foundry compiler and IDE repositories.

## Type system

`type-system.json` is the source of truth for canonical Saber pin types, resources,
containers, Rust type mappings, and type-picker metadata. Both the Python compiler
and the TypeScript IDE load this file directly so those definitions cannot drift.
