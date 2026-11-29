# Rust Naming and Casing

Follow repository vocabulary and public compatibility first. For new names,
use Rust's standard casing and choose words that reveal the domain role rather
than the implementation mechanism. Renaming a public item, package, feature,
serialized field, environment variable, or command-line flag can be a breaking
change; do not perform broad naming cleanup without reviewing that contract.

## Casing by Item Kind

| Item | Convention | Examples |
| --- | --- | --- |
| Modules and module source files | `snake_case` | `request_parser`, `request_parser.rs` |
| Structs, enums, unions, type aliases, and traits | `UpperCamelCase` | `HttpClient`, `ParseError` |
| Enum variants | `UpperCamelCase` | `NotFound`, `ReadOnly` |
| Functions, methods, and free constructors | `snake_case` | `parse_header`, `with_capacity` |
| Local variables, parameters, and struct fields | `snake_case` | `retry_count`, `request_body` |
| Function-like and attribute macros | `snake_case` | `assert_matches!`, `#[route]` |
| Custom derive macros | `UpperCamelCase` | `#[derive(Serialize)]` |
| Constants and immutable statics | `SCREAMING_SNAKE_CASE` | `DEFAULT_PORT`, `MAX_RETRIES` |
| Mutable statics | `SCREAMING_SNAKE_CASE` | `PROCESS_STATE` |
| Generic type parameters | concise `UpperCamelCase` | `T`, `E`, `Request`, `Response` |
| Lifetimes | short lowercase | `'a`, `'de`, `'src` |
| Cargo features | lowercase, descriptive, normally additive | `std`, `serde`, `tracing` |

Use digits where they are part of the established term, but do not invent
mixed casing to preserve branding. In `UpperCamelCase`, treat an acronym as one
word: `HttpClient`, `Uuid`, `TcpStream`, and `JsonValue`, not `HTTPClient`,
`UUID`, or `JSONValue`. The corresponding value-level names are `http_client`,
`uuid`, `tcp_stream`, and `json_value`.

Let rustfmt handle layout and enable the standard rustc naming lints rather than
manually policing casing. Treat lint exceptions as narrow interoperability or
compatibility decisions, not a project-wide alternative style.

## Variables and Bindings

Name a binding for what the value means at that point in the program. Prefer
`request_timeout`, `encoded_payload`, or `remaining_attempts` over `data`,
`value`, `item`, `temp`, or a type-stamped name such as `duration_value`.

- Do not use single-character variables except for established mathematical
  notation in a small arithmetic scope. Loop indices deserve a domain name such
  as `row_index` when their meaning is more specific than the formula itself.
- Conventional generic parameters (`T`, `E`, `K`, `V`) and lifetimes (`'a`,
  `'de`) are not ordinary variables. Use semantic generic names such as
  `Request`, `Transport`, or `Output` once several parameters or nonlocal bounds
  make letters hard to follow.
- Use plural nouns for collections and singular nouns for their elements:
  `for request in requests`. Name maps and sets by their semantic contents, not
  merely `map` or `set`.
- Boolean names should read naturally at the use site. Prefer predicates such as
  `is_ready`, `has_capacity`, `can_retry`, or `should_flush`; avoid misleading
  negatives and double negatives.
- Shadowing is useful for a short, linear refinement such as parsing a string
  into the same conceptual value. Do not shadow an unrelated value or obscure a
  meaningful type, ownership, or mutability transition.
- A leading underscore means intentionally unused. Use `_` when the value must
  not be bound, and `_name` only when a binding is needed but intentionally not
  read. Do not add underscores merely to silence a warning that exposed dead or
  unfinished behavior.

## Functions, Methods, and Types

Use nouns for types and values, and verbs or verb phrases for operations. A
function name should explain its observable action rather than its internal
algorithm: `load_configuration` is usually better than `read_toml_file` if the
file format is an implementation detail.

- Use `new` for the primary unsurprising constructor and `with_*`, `from_*`, or
  a domain name for meaningful alternatives. Do not force every type to have a
  `new` method.
- Keep paired operations symmetric: `encode`/`decode`, `subscribe`/`unsubscribe`,
  `start`/`stop`. Use consistent word order across a family, such as
  `ParseHeaderError` and `ParseAddressError`.
- Suffix error types with `Error` when they represent an error category. Use
  established suffixes such as `Builder`, `Guard`, `Iter`, and `IterMut` only
  when the type has that role.
- Avoid repeating a module name in every contained type when the qualified path
  already supplies the context, but retain the word when it prevents ambiguity
  in imports or re-exports. Judge `http::Client` versus `http::HttpClient` by the
  intended public paths, not by a blanket repetition lint.
- Follow the API-specific conversion, getter, and iterator conventions in
  [public-api-design.md](public-api-design.md).

## Modules and Files

A module name should state the cohesive capability, domain, or invariant it
owns. Use `authentication`, `protocol`, or `request_queue` instead of generic
containers such as `utils`, `helpers`, `common`, `misc`, `types`, or `manager`.
Those generic names are acceptable only when they are the real, bounded domain
concept rather than a place for unrelated leftovers.

Module source paths must support Rust identifiers, so use ASCII `snake_case`
filenames for ordinary module files and matching directory names. Preserve the
repository's `foo.rs` plus `foo/` or `foo/mod.rs` layout convention; naming does
not justify structural churn.

Keep public module paths concise and stable. Re-export an item only when the new
path is the intentional consumer-facing location; avoid several equivalent
public paths whose names drift independently.

## Packages, Crates, and Targets

A Cargo package is the unit described by one `Cargo.toml`; a crate is a compiled
library or binary target. Do not use the terms interchangeably when explaining
structure or configuration.

- Follow the repository or ecosystem's established lowercase package pattern.
  For a new multiword package, prefer a readable lowercase name with one
  separator style, commonly `kebab-case`; Cargo exposes a library package such
  as `request-client` in Rust paths as `request_client`.
- Choose package names for identity and discoverability, then check registry
  availability and confusing hyphen/underscore or case variants before
  publishing. A published name is costly or impossible to replace seamlessly.
- Do not add `rust-` or `-rust`/`-rs` merely to announce the implementation
  language. Add qualifiers that communicate a real role, such as `-core`,
  `-cli`, `-macros`, `-ffi`, or `-sys`, only when that role exists.
- Give workspace packages a coherent family of names without making every path
  verbose. Avoid collisions between package, library, and binary target names
  that make Cargo commands or diagnostics ambiguous.
- Name user-facing binary targets as the command should appear. Cargo permits a
  hyphenated executable name; Rust crate paths use underscores where an
  identifier is required.

## Features, Tests, and Interoperability

- Name features for the capability or integration they enable: `serde`,
  `tracing`, or `postgres`. Avoid placeholder prefixes such as `use-` and
  `with-`, and avoid negative names such as `no-std`; the conventional feature
  for standard-library support is `std`.
- Name tests for the behavior and condition being established, for example
  `rejects_expired_token` or `retry_stops_after_limit`. Do not encode a ticket
  number or implementation function as the only explanation of the behavior.
- Prefer ASCII identifiers for public APIs, module paths, macros, FFI symbols,
  and broadly maintained code even though Rust supports many Unicode
  identifiers. This avoids lookalike and tooling problems. Domain-local Unicode
  mathematical notation requires an explicit project convention.
- When a keyword is the clearest interoperable name, use a raw identifier such
  as `r#type`; otherwise a clear synonym or trailing underscore may be easier to
  use. Never misspell a word merely to avoid a keyword.
- Preserve externally dictated spellings at serialization, protocol, database,
  FFI, and command-line boundaries with explicit rename attributes or adapters;
  keep the internal Rust identifier idiomatic.

## Naming Review

For every new or changed name, ask:

1. Does its casing match the Rust item kind and acronym rules?
2. Does it describe domain meaning at the call site or qualified path?
3. Is it consistent with sibling operations, errors, packages, and features?
4. Does it hide ownership, cost, mutation, units, or a boolean's polarity?
5. Is the spelling already a public, serialized, registry, CLI, or protocol
   contract that requires compatibility handling?

## Authoritative Sources

Use the current Rust
[style guidance for names](https://doc.rust-lang.org/stable/style-guide/advice.html#names),
[identifier rules](https://doc.rust-lang.org/stable/reference/identifiers.html),
[API naming guidelines](https://rust-lang.github.io/api-guidelines/naming.html),
and Cargo documentation for
[package names](https://doc.rust-lang.org/cargo/reference/manifest.html#the-name-field)
and [target names](https://doc.rust-lang.org/cargo/reference/cargo-targets.html#the-name-field)
as the baseline. Where Cargo or the API guidelines leave package naming open,
prefer repository consistency and the smallest unsurprising public spelling.
