# vazag design notes

These design notes explain why vazag keeps its flow report report sorted, small and free of runtime dependencies.

Covers flow report for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
