An info-dump of resources potentially useful for the parser.

Related discussion: [Which parser?](https://github.com/orgs/ledger-rs/discussions/29).

# Existing Rust Ledger Parsers

- dinero uses pest
- ledger-parser, Marek, [crate](https://crates.io/crates/ledger-parser), [repo](https://github.com/marek-g/rust-ledger-parser). Uses nom parser.
- [Grossbuch](https://github.com/antage/grossbuch), @antage. Uses `chumsky` parser.
- Tackler working on Rust implementation. Uses antlr.

# Existing Ledger parsers
Not in Rust.

- Tackler, @35VLG84, [format](https://tackler.e257.fi/docs/journal/format/). See [comment](https://github.com/orgs/ledger-rs/discussions/11#discussioncomment-4479985)

# Parser Libraries

Libraries that can be used to write a parser.

`antlr` (#31), chomp, glue, `plex`, pratt, `tree-sitter`

LL:
- `combine`
- `nom` (#32)

PEG parsers:
- `chumsky`
- `oak`
- `pest` (#30)
- `pom`
- `rust-peg`

LR:
- `grmtools`/`lrpar`
- `lalrpop`
