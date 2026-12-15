# Transaction QA Evidence

A compact transaction quality work sample. It evaluates one synthetic transaction across six QA dimensions, records a failure trace, and turns the evidence into a manager-readable recommendation.

## Read

The published site is generated from `docs/` with MkDocs.

## What it shows

- Validation rigor: six dimensions evaluated individually instead of one pass or fail line.
- Financial consistency separated from operational consistency.
- A classification table with severity, reproducibility, blast radius and release recommendation.
- A failure trace and QA matrix that reference the same transaction ID.

## Files

- `docs/qa_matrix.md`: six dimensions and regression test design.
- `docs/sample_failure_trace.md`: raw trace and classification.
- `docs/index.md`: landing page.

## Limits

The transaction, numbers and trace are synthetic. This is a QA discipline sample, not a claim about a production payments system.

## License

MIT. See `LICENSE`.
