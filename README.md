<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Grammar, Style & Spell Checking with Auto-Correct in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-grammar/actions/workflows/test.yml"><img src="https://github.com/Query-farm/vgi-grammar/actions/workflows/test.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-grammar/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-grammar?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/grammar/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-grammar</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (Java) that checks **grammar, style, and
spelling** and **auto-corrects** text as DuckDB SQL functions, powered by
[LanguageTool](https://languagetool.org). Catalog name: `grammar`.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/grammar/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'grammar' AS grammar (
  TYPE vgi,
  LOCATION 'oci://ghcr.io/query-farm/vgi-grammar:0.5.0'
);

-- Surface each grammar/spelling issue in a sentence with its rule,
-- category, and suggested fixes.
SELECT rule_id, category, message, suggestions
FROM grammar.main.grammar_check('She go to school every day.')
ORDER BY "offset";

-- Count the writing issues in a piece of text (default en-US).
SELECT grammar.main.grammar_count('I has two dog.') AS issue_count;

-- Test whether text is free of writing issues.
SELECT grammar.main.is_grammatical('The quick brown fox jumps.') AS clean;
```

## Documentation

- **[Orchard: Grammar, Style & Spell Checking with Auto-Correct](https://query.farm/products/orchard/connectors/grammar/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/grammar/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
