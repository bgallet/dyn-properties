# dyn-properties-derive

Internal derive macro for [`dyn-properties`](https://crates.io/crates/dyn-properties).

Don't depend on this crate directly — add `dyn-properties` and use its
re-exported `dyn_properties::DynProperties` derive. This crate's generated code
is tied to the exact matching `dyn-properties` version and has no stability
guarantees of its own.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option.
