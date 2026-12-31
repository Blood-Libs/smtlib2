# `smtlib2` — Pure Blood SMT-LIB 2.6 Parser, Arena AST, Streaming Visitor & Formatter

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

## License & Credits
Licensed under the **MIT License** (see [LICENSE](LICENSE)). Informed by studying the SMT-LIB 2.6
specification and `facebookincubator/smt2utils` (`smt2parser` v0.6.1, MIT OR Apache-2.0) — see
[NOTICE.md](NOTICE.md).
