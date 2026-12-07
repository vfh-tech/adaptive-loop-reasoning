# Validation record

Performed locally during packaging:
- PASS: YAML front matter parsed; skill name, folder name, version and description checked.
- PASS: referenced Markdown files exist; main skill below 500 lines.
- PASS: Draft 2020-12 JSON Schema validity and illustrative state validation.
- PASS: negative fixtures rejected (attempts above cap, standard cap above 2, more than two recent summaries).
- PASS: ZIP archive member list and CRC integrity checked.

Not performed: live agent execution, cross-model benchmarks, real application tests, or runtime enforcement. The example state is fictional.
