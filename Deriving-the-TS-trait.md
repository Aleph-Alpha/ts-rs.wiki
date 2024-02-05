# `#[derive(TS)]`
The `TS` trait can be easily derived through its `#[derive(TS)]` macro,
which will automatically handle mapping a Rust type into TypeScript type
definitions.

The `#[derive(TS)]` macro provides an attribute helper macro called `#[ts(...)]`
which can help you control how the types will be generated

# `#[ts(...)]` attributes

## Container attributes
These are attributes that can be used both with structs and enums

### `#[ts(export)]`
This attribute causes the generation of a test which will create a ts file
containing the TypeScript declaration for your type

### `#[ts(export_to = "...")]`
Allows you to change where your TypeScript file will be generated (default is
`./bindings/TypeName.ts`).

This must be either:
 - An absolute path
 - A path relative to your crate's `Cargo.toml`

The given path will be treated as a directory if it ends with a `/`
character, in which case a file called `TypeName.ts` will be created
within the given directory, otherwise the path will be treated as a
file (even without an extension).

### `#[ts(rename = "...")]`

### `#[ts(rename_all = "...")]`

## Struct attributes

## Struct field attributes

### `#[ts(inline)]`

### `#[ts(flatten)]`

### `#[ts(as = "...")]`

### `#[ts(type = "...")]`

### `#[ts(optional)]`

### `#[ts(optional = nullable)]`

### `#[ts(skip)]`

### `#[ts(rename = "...")]`

## Enum attributes

## Enum variant attributes

### `#[ts(inline)]`

### `#[ts(skip)]`

### `#[ts(rename = "...")]`

### `#[ts(rename_all = "...")]`