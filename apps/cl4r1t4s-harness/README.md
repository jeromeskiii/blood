# clh (Blood)

Native Blood port of the **CL4R1T4S** harness domain layer (`cl-corpus` from [cl4r1t4s-harness](https://github.com/jeromeskiii/cl4r1t4s-harness)).

## Status

- **Done:** pure corpus analysis (`parse_corpus_path`, `analyze_text`, `scan_secrets`, `compare_texts`, `build_manifest`, …) with Node parity tests in `corpus_tests.blood`.
- **Done:** confined `Workspace` FS seam and `cl_*` tools (`cl_vendors`, `cl_list`, `cl_show`, `cl_search`, `cl_analyze`, `cl_tool_defs_*`, `cl_compare`, `cl_similarity`, `cl_secrets`, `cl_manifest`, `cl_gate`, `cl_export`) with mini-corpus and truncation tests in `tools_tests.blood`.
- **Done:** session JSONL (`SessionLog` create/open/append/seal), versioned `derive_messages` / `validate_replay`, crash-safe `repair_tool_pairing`, and retention/scrub with fingerprint rehash (`session_tests.blood`).
- **Done:** tool registry (schema validation, frozen sorted definitions), builtin `fs_*` / `process_exec` / `cl_*` tools including a single `cl_tool_defs`, confined glob/edit/grep, local process allowlist, and permission policy (`registry_tests.blood`).
- **Done:** LLM seam — typed errors and classification, jittered retry, JSONL fixture load/replay/record, scripted mock adapter, and OpenAI/Anthropic adapters over injected HTTP replies (`llm_tests.blood`). Live TLS is not wired in this slice.
- **Done:** turn loop and runtime — config/secrets redaction, compaction, hooks (permission gate, spill, verify), `run_turn`, and `create_runtime` including resume repair and week1 fixture replay (`loop_tests.blood`). Docker sandbox and RTK rewrite are later.
- **Next:** CLI (`run`, `replay`, `validate`, `scrub`).

## Commands

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test apps/cl4r1t4s-harness/
blood run clh.main   # stub banner until CLI lands
```
