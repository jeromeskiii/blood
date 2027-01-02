# clh (Blood)

Native Blood port of the **CL4R1T4S** harness domain layer (`cl-corpus` from [cl4r1t4s-harness](https://github.com/jeromeskiii/cl4r1t4s-harness)).

## Status

- **Done:** pure corpus analysis (`parse_corpus_path`, `analyze_text`, `scan_secrets`, `compare_texts`, `build_manifest`, …) with Node parity tests in `corpus_tests.blood`.
- **Done:** confined `Workspace` FS seam and `cl_*` tools (`cl_vendors`, `cl_list`, `cl_show`, `cl_search`, `cl_analyze`, `cl_tool_defs_*`, `cl_compare`, `cl_similarity`, `cl_secrets`, `cl_manifest`, `cl_gate`, `cl_export`) with mini-corpus and truncation tests in `tools_tests.blood`.
- **Done:** session JSONL (`SessionLog` create/open/append/seal), versioned `derive_messages` / `validate_replay`, crash-safe `repair_tool_pairing`, and retention/scrub with fingerprint rehash (`session_tests.blood`).
- **Done:** tool registry (schema validation, frozen sorted definitions), builtin `fs_*` / `process_exec` / `cl_*` tools including a single `cl_tool_defs`, confined glob/edit/grep, local process allowlist, and permission policy (`registry_tests.blood`).
- **Done:** LLM seam — typed errors and classification, jittered retry, JSONL fixture load/replay/record, scripted mock adapter, and OpenAI/Anthropic adapters over injected HTTP replies or live `http.Client` POSTs (`llm_tests.blood`).
- **Done:** turn loop and runtime — config/secrets redaction, compaction, hooks (permission gate, spill, verify), `run_turn`, and `create_runtime` including resume repair and week1 fixture replay (`loop_tests.blood`).
- **Done:** CLI — `run`, `chat`, `replay`, `validate`, `scrub`, `tools`, and `smoke`, with `--json` NDJSON, approval flags, and exit codes (`cli_tests.blood`).
- **Done:** live HTTPS — OpenAI and Anthropic POST through `pkg/http` when no scripted replies are injected. `clh smoke` calls the live OpenAI provider and checks the returned nonce. Blood TLS is unaudited and not for production. Host tests stay offline with `http.Client.Stub`.
- **Done:** Docker sandbox — `--sandbox docker` runs allowlisted argv in a read-only container with the workspace mounted at `/workspace`, network `none`, and dropped capabilities. Image and binary come from `CLH_DOCKER_IMAGE` / `CLH_DOCKER_BIN` (defaults `node:24-alpine` and `docker`). Host tests use a fake docker binary.
- **Done:** RTK rewrite — local `process_exec` asks `rtk rewrite` after the allowlist check and fails open to the original argv. Docker stays unrewritten. Mode, binary, and timeout come from `--rtk`, `--rtk-bin`, `--rtk-timeout-ms`, `CLH_RTK`, and `CLH_RTK_BIN`. Host tests use a fake `rtk` binary.
- **Done:** remaining runtime parity — timeout kills the whole local process group; `load_config` collects env values whose names end with `KEY`, `TOKEN`, `SECRET`, `PASSWORD`, or `PASS`; turn tests cover spill, write denial, process failure, `finishReason: length`, and `cl_export`; a live CLI child killed mid-tool resumes with a synthesized aborted result.

## Commands

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test apps/cl4r1t4s-harness/
blood run clh.main -- --help
blood run clh.main -- replay --fixture apps/cl4r1t4s-harness/fixtures/week1-hello.jsonl --workspace /tmp/clh-week1 --session /tmp/clh-week1/session.jsonl --yes
# Live smoke needs CLH_API_KEY or OPENAI_API_KEY. TLS is unaudited.
# blood run clh.main -- smoke
```
