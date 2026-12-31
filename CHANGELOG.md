# Changelog

## v0.1.0 — Initial Release
- Complete pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, zero external dependencies) implementation
  of the **SMT-LIB 2.6** standard:
  - `error.blood`: Zero-allocation `@derive(Copy)` `Span`, `Position`, `ErrorKind`, and `ParseError`.
  - `lexer.blood`: 256-byte O(1) `CHAR_CLASS` & `HEX_LUT` lexer covering comments, numerals,
    decimals, `#x` hexadecimals, `#b` binaries, `"..."` strings with `""` escape, simple and
    `|...|` quoted symbols (rejecting `\` and invalid UTF-8), keywords, and all 38 reserved words.
  - `ast.blood`: Flat `@derive(Copy)` arena AST (`AstArena`, `Script`, `ParsedTerm`, `ParsedSort`)
    with built-in scratch stacks for zero per-node allocations.
  - `parser.blood`: Recursive-descent LL(1) parser covering all 30 official SMT-LIB 2.6 commands,
    all 8 term productions, sorts, indexed/qualified identifiers, S-expressions, attributes,
    algebraic datatypes (`par` and mutually recursive), `CommandStream.next_into`, and configurable
    `ParserConfig.max_depth` stack-overflow protection.
  - `visitor.blood`: Zero-allocation `ScriptStats` collector, streaming `validate_script`, and
    keyed SipHash `collect_declared_symbols`.
  - `format.blood`: Canonical SMT-LIB 2.6 round-trip formatter with automatic symbol quoting
    (including reserved words) and `""` string escaping.
  - Exhaustive lexer, parser, round-trip, zero-alloc `@budget`, and `std.Tape` property/fuzz test suite.
