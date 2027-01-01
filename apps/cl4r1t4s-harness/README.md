# clh (Blood)

Native Blood port of the **CL4R1T4S** harness domain layer (`cl-corpus` from [cl4r1t4s-harness](https://github.com/jeromeskiii/cl4r1t4s-harness)).

## Status

- **Done:** pure corpus analysis (`parse_corpus_path`, `analyze_text`, `scan_secrets`, `compare_texts`, `build_manifest`, …) with Node parity tests in `corpus_tests.blood`.
- **Next:** `cl_*` tool wrappers + FS seam, then session/LLM/loop/runtime/CLI (mirror Node `src/` layout).

## Commands

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test apps/cl4r1t4s-harness/corpus_tests.blood
blood run clh.main   # stub banner until CLI lands
```