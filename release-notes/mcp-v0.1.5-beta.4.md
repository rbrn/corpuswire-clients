MCP 0.1.5-beta.4 re-vendors SDK 0.1.8 and adds:

- File-map outcome (ARC-001, #62): when the server returns `file_map` (engine `RETRIEVAL_FILE_MAP`), search and enhance print one header line, for example `- fileMap: applied (12 file(s) named; 9 of 30 unit(s) picked; 3400 ms)` or `- fileMap: skipped (not_structure_question)`. The private retrieval journal records the status, reason code and counts only. Without the field the output is unchanged.
- The MCP sync tools follow the server's `build_files_enabled` and `pipeline_files_enabled` capabilities, as the CLI does (#60, #61).

Known limit: `refreshSupportedFileCapabilities` still validates server extensions with an over-escaped regex, so the server's extension list is not used (pre-existing, noted in #60).
