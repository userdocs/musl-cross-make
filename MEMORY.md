# Project Memory: musl-cross-make

This file serves as a persistent context log for AI assistants to understand the current state, recent decisions, and technical constraints of the repository.

## Project State

- **Focus**: Building and releasing Alpine-aligned cross-compilation toolchains (GCC, Binutils, musl, Linux kernel headers, zlib, and `mold`) across supported target triples in `triples.json`, with dynamic host musl linking for LTO plugin support.
- **Current Milestone**: Unified `.agents/` + `AGENTS.md` + `CLAUDE.md` + `GEMINI.md` configuration with Claude & Gemini/Antigravity model routing, MCP efficiency guidance, bounded Phase 0–5 script auditing, and parallel `tools/dev/verify.bash` static lint gates.

## Key Technical Decisions

- **Dual Repository Variants (`[OWNER]/musl-cross-make` vs. `[OWNER]/qbt-musl-cross-make`)**:
  - `musl-cross-make` (this repository) keeps **host musl dynamic with LTO plugin support** (`--enable-shared`, `--enable-lto`, `--enable-plugins`, `--enable-plugin`, no `-static --static` in `LINKER_FLAGS`, `-crt-static` for `mold` in `litecross/Makefile`, and omitting `llvm-libunwind-static` / `zlib-static` on Alpine). Never force `-static`/`--static` onto host `LINKER_FLAGS` or disable LTO/plugins here.
  - `qbt-musl-cross-make` builds a **fully static host toolchain without LTO** (`-static --static` in `LINKER_FLAGS`, `--disable-shared`, `--disable-plugins`, `--disable-lto` in `config.mak`, `+crt-static` for `mold` in `litecross/Makefile`, and `llvm-libunwind-static` + `zlib-static` on Alpine). Static musl host binaries cannot `dlopen` LTO plugins, so never enable LTO or linker plugins there.
- **Static Target Linking**: When building static target binaries (or enforcing static linking through GNU libtool), always pass `--static` (not `-static` alone; or `-Wl,-static` / `--static` through libtool) so POSIX threads and archives link statically. Set `LDFLAGS` only when linking, never when building static libraries.
- **Mindset**: Prioritize build reproducibility, explicit error handling, minimal scoped changes, and preservation of upstream `musl-cross-make` compatibility where not intentionally diverged in `changes-to-mcm.md`.

## Deliberate Decisions

- **Preserve POSIX `#!/bin/sh` in `cowpatch.sh`**: `cowpatch.sh` is an upstream Rich Felker script. Do not convert it to `#!/bin/bash`, reformat it with `shfmt`, or patch its intentional `getopts` passthrough warnings (`SC2213`/`SC2220`); validate it with `sh -n` only.
- **External `help/patch_verify.bash` development & test suite**: Active development and unit/integration tests for `help/patch_verify.bash` live in `[OWNER]/voding` (`musl-cross-make`). Do not scaffold a duplicate test suite in this repository unprompted.
- **Shared model-routing and delegation templates**: `.agents/rules/model-routing.md`, `.agents/skills/script-audit/SKILL.md`, `.claude/agents/{Explore,implementer,reviewer}.md`, `.claude/commands/audit.md`, `.claude/settings.json`, `CLAUDE.md`, `GEMINI.md`, and `tools/dev/verify.bash` are shared across `[OWNER]` repositories and must remain byte-identical; repository-specific customization belongs strictly in `tools/dev/verify.conf.bash` and `.agents/rules/repo-context.md`.
- **Partially static host `mold` (`-crt-static`, `-p mold` for v3.1+)**: `mold` >= 3.1.0 renamed its binary Cargo package from `mold-cli` to `mold`, embeds `mold-wrapper.so` inside the `mold` executable, and bundles `zlib-rs`. Keep `-C target-feature=-crt-static` in `litecross/Makefile` (`cargo rustc ... -p mold --bin mold -- $(MOLD_STATIC_RUSTFLAGS)`) so host musl stays dynamic and `mold` can `dlopen` the LTO linker plugin alongside GCC and binutils.
- **Quiet `tar` extraction in `Makefile`**: Keep `tar zxf` / `jxf` / `Jxf` without `-v`; verbose extraction emits ~310,000 lines per matrix job and causes `gh run view --log-failed` HTTP/2 stream cancellations in `ci-auto-rerun-failed-jobs`.

## Recent Changes (2026-12-25)

- **`mold` 3.1.0 build & CI check fixes**: Updated `litecross/Makefile` from `-p mold-cli` to `-p mold` (preserving `-C target-feature=-crt-static` for dynamic LTO plugin loading), bumped `MOLD_VER` to `3.1.0` (`hashes/mold-3.1.0.tar.gz.sha1`), removed `-v` from `Makefile` tarball extraction, and fixed `./editorconfig-checker` binary invocation + step summaries in `.github/workflows/ci-checks.yml`.
- **Unified Claude + Gemini/Antigravity routing, MCP rules & verification framework**: Synced `.agents/rules/model-routing.md` (`trigger: always_on`, Claude + Gemini/Antigravity tiers, MCP efficiency), `.agents/rules/repo-context.md`, `.agents/skills/script-audit/SKILL.md`, `.claude/agents/{Explore,implementer,reviewer}.md`, `.claude/commands/audit.md`, `.claude/settings.json`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `tools/dev/verify.bash`, `tools/dev/verify.conf.bash`, `.pre-commit-config.yaml`, `.gitignore` (`.superpowers/`), and `MEMORY.md` to match `[OWNER]/qbt-musl-cross-make` while preserving `musl-cross-make`'s dynamic-host LTO configuration.

## Known Gotchas & Constraints

- **I/O**: Never use `echo` in project Bash scripts; use `printf '%s'` for literal strings and `printf '%b'` for escape sequences.
- **Variables**: Use `lowercase` for script-local variables and `UPPERCASE` only for exported environment, Make, or Docker settings.
- **Privacy**: Sanitize all tracked documentation (`MEMORY.md`, rules, comments); use `[OWNER]/[REPO]` placeholders instead of personal paths or tokens.
- **Pre-commit exec bit (Windows)**: New scripts stage as `100644` when `core.fileMode=false`; `.pre-commit-config.yaml` (`make-scripts-executable`) runs `git add --chmod=+x` on `builder-helper.bash`, `cowpatch.sh`, `help/*.{bash,sh}`, and `tools/dev/*.bash`.
- **EditorConfig**: `.md`, `.json`, `.yml`, and `.yaml` use 2-space indentation; shell scripts and Makefiles use tabs (`tab_width = 4`), LF line endings, and final newlines.
- **`git.musl-libc.org/cgit/` Basic Auth**: `https://git.musl-libc.org/cgit/` gates snapshot downloads behind anti-crawler HTTP Basic Auth (`guest:guest`), configured via `https://guest:guest@git.musl-libc.org/cgit/musl/snapshot` in `source_urls.mak` and `.github/workflows/ci-check-new-releases.yml` (always pair `curl` archive downloads with `-f`/`--fail` so HTTP error responses are never hashed into `hashes/*.sha1`).
