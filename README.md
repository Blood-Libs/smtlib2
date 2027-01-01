# `smtlib2` — Pure Blood SMT-LIB 2.6 Parser, Arena AST, Streaming Visitor & Formatter

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/smtlib2/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/smtlib2/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/smtlib2@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/smtlib2/](https://blood-libs.github.io/smtlib2/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.023 ms | 7.903 ms | **Blood 7.72× faster** |
| WASM32 `Oz` gz | 21.0 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 216.5 KiB / 2168 KiB | 504.1 KiB / 3512 KiB | -57% ELF |
| LLVM Tests | 29/29 passed (1.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A complete, zero-dependency, pure Blood (`v0.0.26`) implementation of the **SMT-LIB 2.6**
language specification (used by Z3, CVC5, Bitwuzla, Verus, Kani, Boogie, and Dafny):

- **Purity:** `caps: []`, `0 unsafe`, `0 extern service`, `std` only — 100% compatible with
  native LLVM, the BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **256-byte LUT Lexer (`lexer.blood`):** O(1) ASCII character classification (`CHAR_CLASS`, `HEX_LUT`),
  zero-copy spans `(start, end, line, col)`, lazy newline-only line tracking, fast length-indexed
  reserved-word classifier (no FST or hash map), UTF-8 validation on quoted symbols/strings.
- **Flat Copyable Arena AST (`ast.blood`):** Every AST node (`Command`, `Term`, `Sort`,
  `QualIdentifier`, `Identifier`, `SExpr`, `Attribute`, `Constant`, `DatatypeDec`, `FunctionDec`)
  is `@derive(Copy, Eq, Hash, Show)` inside contiguous `AstArena` vectors — zero per-node `Box`/`Vec`/`String`
  allocations.
- **Scratch-Stack LL(1) Parser (`parser.blood`):** Supports all **30 official SMT-LIB 2.6 commands**,
  all 8 term forms, simple/parameterized sorts, indexed/qualified identifiers, S-expressions,
  algebraic datatypes (`declare-datatype`, `declare-datatypes` with `par`), recursive definitions
  (`define-fun-rec`, `define-funs-rec`), and configurable recursion guard (`ParserConfig.max_depth`).
- **Command-at-a-Time Streaming (`CommandStream`):** `CommandStream.next_into(mut arena)` reuses
  a single `AstArena` across an entire script with **zero heap allocations** after warmup
  (verified with `@budget(max_heap_allocs: 0)`).
- **Zero-Alloc Visitor & Analyzer (`visitor.blood`):** `collect_script_stats`, `collect_command_stats`,
  `validate_script`, and keyed SipHash `collect_declared_symbols`.
- **Canonical Round-Trip Formatter (`format.blood`):** Emits valid SMT-LIB 2.6 with automatic `|...|`
  quoting (including reserved words, digit-prefixed symbols, and empty symbols), `""` string escaping,
  and exact lexical preservation of numerals, decimals, `#x`, and `#b` literals.

## Quick Example

```blood
namespace example

pub fn demo() -> str fails { smtlib2.ParseError } {
    let src: str = """
(set-logic QF_BV)
(declare-const x (_ BitVec 32))
(assert (= ((_ extract 7 0) (bvadd x #x00000001)) #b10101010))
(check-sat)
"""
    let script: smtlib2.Script = smtlib2.parse_script(src)?
    let stats: smtlib2.ScriptStats = smtlib2.collect_script_stats(script)
    assert stats.commands == 4u64
    assert stats.asserts == 1u64
    smtlib2.format_script(script)
}
```

### Bounded-Memory Streaming Over Large Scripts

```blood
pub fn count_asserts(raw: [u8]) -> u64 fails { smtlib2.ParseError } {
    let stream: smtlib2.CommandStream = smtlib2.CommandStream.new(raw)
    let arena: smtlib2.AstArena = smtlib2.AstArena.with_capacity(256u64)
    let asserts: u64 = 0u64
    loop {
        match stream.next_into(mut arena)? {
            .Some(.Assert { .. }) => asserts += 1u64,
            .Some(_) => (),
            .None => break,
        }
    }
    asserts
}
```

## SMT-LIB 2.6 Coverage & Parity vs `smt2parser 0.6.1`

| Feature | `smtlib2` v0.1.0 (Blood) | `smt2parser` 0.6.1 (Rust) |
|---|---|---|
| Lexical tokens (`;`, numerals, decimals, `#x`, `#b`, `"..."` with `""`, simple & `\|...\|` symbols, `:keyword`) | Full SMT-LIB 2.6 §3.1 (forbids `\` in `\|...\|`) | Full (accepts `\` in `\|...\|`) |
| All 30 SMT-LIB 2.6 §3.9 commands | Full standard grammar | 28 exact; `define-funs-rec` & `get-value` omit spec parens |
| Terms (`Constant`, `QualId`, `Application`, `Let`, `Forall`, `Exists`, `Match`, `Attributes`) | Full | Full |
| Sorts & Identifiers (`Simple`, `Indexed`, `Parameterized`, `(as id sort)`) | Full | Full |
| Datatypes (`declare-datatype`, `declare-datatypes`, `par`) | Full | Full |
| Decimal lexical fidelity (`0.05`, `12.0030`) | Exact lexical slice | `BigRational` (`Display` drops leading frac zeros) |
| Canonical formatter (`define-fun-rec`, `get-option`, quoted reserved words) | Standard-compliant round-trip | Prints `define-fun` / `get-info` typos; misses reserved quotes |
| Configurable recursion depth limit (`max_depth`) | Yes (default `256`) | No |
| Zero-alloc streaming command reuse | Yes (`CommandStream.next_into`) | Allocates `Box`/`Vec`/`String` per node |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Blocked by unconditional `rand 0.8` / `getrandom 0.2` |

## Limitations (Honest Scope)
- **Syntax & AST layer only:** `smtlib2` is a parser, AST, structural visitor, and formatter; it
  does **not** implement sort-checking, symbol scoping/alpha-renaming (`SymbolNormalizer`), or an
  SMT solver backend (those belong in higher-level layers built on top of `AstArena`).
- **Arbitrary-precision numeric evaluation:** Numerals and decimals are validated strictly per
  SMT-LIB 2.6 syntax and preserved losslessly as exact zero-copy ASCII slices (`TextRef`) rather
  than converted to heap-allocated `BigUint`/`BigRational` objects during parsing.
- **32-bit arena offsets:** `Span`, `TextRef`, and arena node IDs use `u32` offsets/indices,
  capping single-script input size at 4 GiB (`ErrorKind.InputTooLarge`).
- **SMT-LIB 2.6 responses:** Only script commands (§3.9) and standalone terms/sorts are parsed;
  solver response grammars (`get-model` / `get-value` output payloads) are not yet included in v0.1.0.

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `smt2parser` 0.6.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`10296315470584269659`), ABBA interleaving, and `5×` liveness gates. Full harness and all 140 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 139-smtlib2 Benchmark Workload (SMT-LIB 2.6 Full Parse-to-AST & Recursive AST Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.023 ms/call | 7.903 ms/call | **Blood 7.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2168 KiB | 3512 KiB | -38% |
| **Native ELF binary** (stripped release) | 216.5 KiB | 504.1 KiB | -57% |
| **Release build time** (cold) | 2.6s | 14.1s | 5.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.172 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 105.3 KiB / **28.3 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 58.7 KiB / **21.0 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (1.04s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 7.72× faster natively** (`1.023 ms` vs `7.903 ms`) and Blood runs **100% freestanding in WASM32** (`1.172 ms`, `21.0 KiB` `Oz` gz, `0` host imports), whereas `smt2parser` 0.6.1 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -57% native ELF, and -38% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits
Licensed under the **MIT License** (see [LICENSE](LICENSE)). Informed by studying the SMT-LIB 2.6
specification and `facebookincubator/smt2utils` (`smt2parser` v0.6.1, MIT OR Apache-2.0) — see
[NOTICE.md](NOTICE.md).
