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

### `#[ts(export_to = "...")]`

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