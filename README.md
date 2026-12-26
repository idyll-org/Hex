# Hex

Encode bytes as hexadecimal text and decode it back, for
[Idyll](https://github.com/idyll-org/Idyll).

This package is a port of Rust's [`hex`](https://github.com/KokaKiwi/rust-hex)
0.4.3, with the same error messages.

## AI disclosure

Hex is written with AI coding agents: Anthropic's Claude, through Claude Code.
Most of the code, the tests, the documentation and the commit messages in this
repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
Hex = { git = "https://github.com/idyll-org/Hex", branch = "main" }
```

## Use

```idris
use Std.Bytes (bytesToString)
use Hex (encodeString, decode, errorMessage)

example : (String, String)
example =
  ( encodeString "kiwi",               -- "6b697769"
    case decode "6b69776g" of
      Ok bytes -> bytesToString bytes
      Err e -> errorMessage e          -- "Invalid character 'g' at position 7"
  )
```

| function | |
|---|---|
| `encode bytes`, `encodeUpper bytes`, `encodeString s` | hex text |
| `decode text`, `decodeBytes bytes` | `Ok bytes`, or `Err` with a `FromHexError` (`InvalidHexCharacter`, `OddLength` or `InvalidStringLength`) |
| `decodeToSlice bytes size`, `encodeToSlice bytes size` | the same, but the output must be exactly `size` bytes long, as with the crate's slice functions |
| `errorMessage e` | the crate's error text, with the offending character quoted the way Rust's `{:?}` quotes it |

Bytes are `Array UInt8`.

## How it's made

`src/Hex.idl` is a hand translation of the crate. `src/Tables.idl` (how Rust
quotes each byte taken as a character) and **`src/Cases.idl`** are generated:
the cases are 400 encodings and 5,000 decodings of damaged and undamaged
input, each also run through the slice functions, and every expected result
comes from calling the crate. `src/Tests.idl` checks the package against all
of them. Run `scripts/generate.sh` to regenerate; it needs a Rust toolchain.

## Licence

Dual-licensed under [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your
option, like the crate. See [COPYRIGHT](COPYRIGHT).
