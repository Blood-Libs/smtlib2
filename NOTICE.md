# Third-Party Notices & Attribution

`smtlib2` is an independent, clean-room pure Blood (`v0.0.26`) implementation of
the **SMT-LIB 2.6** language specification (Clark Barrett, Pascal Fontaine,
Cesare Tinelli — *The SMT-LIB Standard: Version 2.6*), informed by studying the
design and test coverage of the Rust `smt2parser` library in `smt2utils`:

- **Reference Upstream:** `facebookincubator/smt2utils` (`smt2parser` v0.6.1)
- **Repository:** https://github.com/facebookincubator/smt2utils
- **Studied Commit SHA:** `dc24b2ba983b657af7c1641d15cecc75cf739f3c`
- **Original Authors / Copyright:** Copyright (c) Facebook, Inc. and its affiliates (Mathieu Baudet)
- **Original License:** Dual-licensed under **MIT OR Apache-2.0**

This Blood package is licensed under the **MIT License** (see `LICENSE`), which
is compatible with the upstream `MIT OR Apache-2.0` licensing.

## Architectural Notes
- Implemented from scratch in pure Blood (`caps: []`, `0 unsafe`, `std` only)
  with a 256-byte LUT lexer, flat copyable arena AST (`AstArena`), scratch-stack
  zero-per-node-allocation recursive-descent parser, streaming `CommandStream`,
  zero-alloc stats/walker, and canonical SMT-LIB 2.6 round-trip formatter.
- Follows the official SMT-LIB 2.6 grammar strictly, including standard
  parenthesization for `(define-funs-rec ((<function_dec>)+) (<term>+))` and
  `(get-value (<term>+))`, exact decimal lexical preservation, and canonical
  formatter output for `define-fun-rec`, `get-option`, and reserved quoted symbols.
