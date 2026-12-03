# TwinCAT Knowledge MCP

A local, read-only knowledge interface for Beckhoff and TwinCAT documentation. It gives agents access to a validated topic package without requiring a TwinCAT installation, a PLC connection, or access to an engineering project.

**Published software: [0.1.3](https://github.com/Auda29/twincat-knowledge-mcp/releases/tag/v0.1.3).** Tag `v0.1.3` identifies source commit `8c494a8d73f695cc751c8d1a5146ed55c696b2a1`. The MIT-licensed release contains an installable Python CLI, nine read-only MCP tools over stdio, and the local InfoSys topic-ingestion and snapshot pipeline. Five tools extract typed documentation records from supported source structures. Real-document extraction acceptance remains open; synthetic tests do not establish coverage of an operator corpus. The full 15-tool plan remains incomplete.

No Beckhoff documentation or ready-to-use knowledge corpus is bundled. You must supply local source material that you are authorized to process and an approved topic package before the server can answer documentation queries.

Use the versioned GitHub Release assets with their exact SHA-256 pins. See
[released-software setup](docs/setup.md) for wheel/sdist, runtime requirements,
schema and receipt verification, and the [release notes](docs/releases/v0.1.3.md)
for the published scope. PyPI availability and GitHub's repository-level release
immutability setting are not asserted. The integrity guarantee comes from
checking the pinned bytes, including after a download URL is reused.

## What is available

| Component | Current implementation |
| --- | --- |
| Source inspection | Read selected local InfoSys content and report metadata; inspection does not import or activate a corpus. |
| InfoSys ingest | Operator CLI that discovers a locally installed InfoSys `.mshc` archive (or takes an explicit path) and builds a validated topic package from selected libraries and one language. |
| Topic pipeline | Python APIs for reading and normalizing topics, exporting JSONL, building a SQLite/FTS5 index, and assembling topic packages. |
| Package integrity | Validate the package manifest, artifact hashes, and topic consistency against an operator-supplied manifest SHA-256. |
| Snapshot management | Operator CLI commands to activate a package, inspect the selected snapshot state, and roll back to the stored previous snapshot. |
| Query service | Topic retrieval, full-text search, bounded responses, and cursor-based pagination. |
| Hierarchy | Extraction, graph validation, and domain-level topic browsing, exposed as the `tc_browse_topics` MCP tool. |
| MCP server | A fixed catalog of nine read-only tools over stdio. |

### Available MCP tools

| Tool | Purpose |
| --- | --- |
| `tc_browse_topics` | Browse content-tree roots or one level of children with breadcrumbs. |
| `tc_get_corpus_status` | Report the selected corpus's availability and coverage within the implemented topic scope. |
| `tc_get_topic` | Retrieve a topic or selected sections by identifier. |
| `tc_search` | Search the loaded topic package. Unsupported knowledge categories are not implemented. |
| `tc_find_symbols` | Find explicitly documented symbol declarations with namespace and version filters. |
| `tc_get_symbol` | Retrieve a documented symbol by its evidence-bound identifier. |
| `tc_find_libraries` | Find explicitly documented libraries; documented versions are not installed versions. |
| `tc_get_library` | Retrieve a documented library by identifier. |
| `tc_lookup_error` | Look up an exact documented error code, optionally restricted to its domain. |

See the [typed documentation contract](docs/implementation/typed-entities.md) for extraction rules, missing-data behavior, and rollout limits. Knowledge results cannot establish live editor contents, dirty state, installed libraries, or compiled PLC state.

Results retain source/snapshot citations, missing fields and ambiguity across
libraries, namespaces, documented versions and error domains. Unlabeled or
title-mismatched declarations, arbitrary prose, unknown metadata formats and
unsupported error-code syntax do not become guessed entities. A typed index is
built on the first typed query for a validated generation. That defers work; it
does not establish that the large-corpus cold-start or first-query latency goal
has been met. Those measurements remain part of real-corpus acceptance.

The adapter uses the pinned MCP Python SDK `mcp==2.2.0` and the MCP `2026-07-28` protocol profile. Client compatibility must be checked against that profile; compatibility with every MCP host is not claimed. See the [adapter contract](docs/implementation/topic-mcp-adapter.md) for schemas, protocol metadata, response limits, and SDK coupling.

## Install the published release

Follow [released-software setup](docs/setup.md) to download `v0.1.3`, verify the
wheel, requirements, schemas and receipt, and install into a separate environment
with `--require-hashes`. No source checkout or TwinCAT installation is required
for the documentation server. You still supply authorized documentation before
queries can return knowledge.

## Develop from source

Requirements:

- Git and [uv](https://docs.astral.sh/uv/getting-started/installation/).
- Python 3.12 or newer. CI explicitly tests Python **3.12.10** and **3.13.12** on Ubuntu 24.04 and Windows Server 2022.
- SQLite with FTS5 support in the selected Python runtime.
- Repository access if the repository is private.

The following creates a local development environment using the checked-in dependency lock:

```sh
git clone https://github.com/Auda29/twincat-knowledge-mcp.git
cd twincat-knowledge-mcp
uv sync --frozen --dev --python 3.12.10
uv run --frozen twincat-knowledge --version
uv run --frozen twincat-knowledge --help
```

The distribution and console command are named `twincat-knowledge`; the Python import package is `twincat_knowledge`. These instructions install from the checkout and do not assume a published PyPI release. The operator walkthrough below uses checkout commands; for an installed release, replace `uv run --frozen twincat-knowledge` with the absolute installed console entry point described in [setup](docs/setup.md).

## Start the MCP server

From the checkout:

```sh
uv run --frozen twincat-knowledge serve --transport stdio
```

This is a protocol process, not an interactive chat or an HTTP endpoint. A compatible MCP client must launch it and exchange JSON-RPC messages through stdin/stdout. Without configured snapshot paths, tool discovery works, but knowledge calls report `not_available`. No corpus is downloaded or created. Existing `TCK_STATE_DIR` or `TCK_CACHE_DIR` environment variables still apply; unset them if you want an unconfigured first start.

For client launch settings, use the absolute path to the installed console entry point:

- Linux: `/absolute/path/to/twincat-knowledge-mcp/.venv/bin/twincat-knowledge`
- Windows: `C:\absolute\path\to\twincat-knowledge-mcp\.venv\Scripts\twincat-knowledge.exe`

Pass `serve`, `--transport`, and `stdio` as separate arguments. For a configured corpus, also pass `--config` and the absolute path to your TOML file. For Claude Code and the Codex CLI, `config print-client --client <claude|codex> [--config ./config.toml]` prints the exact server block to adopt; see the [client config contract](docs/implementation/client-config-cli.md). Other client-specific configuration formats vary.

The server loads and pins the selected package at startup. After activation or rollback, restart the server to load the new selection. See [stdio serving](docs/implementation/stdio-serving-cli.md) for startup behavior and failure conditions.

## Configure and select a topic package

### 1. Create an operator configuration

```sh
uv run --frozen twincat-knowledge init --config ./config.toml
```

`init` refuses to overwrite an existing file. Edit its snapshot paths, for example:

```toml
[paths]
state = "./state"
cache = "./cache"
```

Create both directories yourself before using them. Keep the state and private cache directories outside the topic package directory. Relative TOML paths resolve against the configuration file's directory. `init` does not create these directories.

Snapshot path precedence is explicit CLI flags, then `TCK_STATE_DIR` / `TCK_CACHE_DIR`, then TOML. The legacy `paths.corpus` setting is not a fallback for snapshot selection.

### 2. Build a package from your local InfoSys installation

A topic package contains `manifest.json`, `topics.jsonl`, and `topics.sqlite`. It is distinct from the Python software wheel or source archive.

If the official Beckhoff offline documentation (`TC3-InfoSys.exe`) is installed locally, `ingest` discovers its Help Library archive and builds a package:

```sh
uv run --frozen twincat-knowledge ingest --format infosys-mshc --language en --output "PATH_TO_NEW_PACKAGE_DIR" --rights-reference "YOUR_RIGHTS_DECISION_REFERENCE" --json
```

Use `--source` for an explicit `.mshc` path, `--library` (repeatable) to restrict the selection, and `--catalog-root` for a custom Help Library location. One run imports one archive and one language; the report prints the manifest SHA-256 needed below. The mandatory `--rights-reference` records your own usage-rights decision; it does not establish vendor authenticity, licensing, or source approval. See the [ingest contract](docs/implementation/infosys-ingest-cli.md).

If you prepare packages elsewhere, obtain the expected SHA-256 of `manifest.json` through your trusted package preparation process. A hash checks integrity; it does not establish vendor authenticity, licensing, or source approval. The `inspect-infosys` command remains metadata-only and cannot create a package for serving.

### 3. Validate, activate, and serve

Replace `PATH_TO_PACKAGE` and `EXPECTED_MANIFEST_SHA256` below with your package directory and its expected 64-character lowercase hexadecimal manifest hash. These examples assume `config.toml`, `state`, and `cache` are in the repository root; run the commands there:

```sh
uv run --frozen twincat-knowledge corpus validate "PATH_TO_PACKAGE" --expected-manifest-sha256 "EXPECTED_MANIFEST_SHA256" --cache-dir ./cache --json
uv run --frozen twincat-knowledge corpus activate "PATH_TO_PACKAGE" --expected-manifest-sha256 "EXPECTED_MANIFEST_SHA256" --config ./config.toml --json
uv run --frozen twincat-knowledge corpus list --config ./config.toml --json
uv run --frozen twincat-knowledge serve --transport stdio --config ./config.toml
```

`corpus list` reports stored snapshot references, not a fresh package validation or a full readiness check. To restore a previously activated snapshot:

```sh
uv run --frozen twincat-knowledge corpus rollback --config ./config.toml --json
```

Rollback requires a stored previous selection; it does not choose an arbitrary package. The separate `doctor --config ./config.toml --json` command checks the runtime and legacy corpus configuration. A `not_ready` result is not, by itself, a failure of stdio discovery or proof that snapshot activation failed. See the [snapshot CLI](docs/implementation/snapshot-cli.md) and [validation CLI](docs/implementation/corpus-validation-cli.md) for the exact contracts.

## Development and verification

Run from the repository root after installing the locked development dependencies:

```sh
uv run --frozen ruff check src tests
uv run --frozen ruff format --check src tests
uv run --frozen mypy
uv pip check
uv run --frozen python -m pytest -q tests
uv build
```

The suite includes synthetic source and package fixtures, security regressions, real wheel and sdist installation in fresh environments, execution outside the source checkout, and stdio/snapshot lifecycle tests. Native CI runs the Python matrix on Linux and Windows, plus the PowerShell InfoSys probe tests. Passing synthetic tests does not establish real InfoSys coverage or full-product readiness.

Normal push/PR CI builds and verifies the software without uploading artifacts. Explicit package upload is opt-in through `workflow_dispatch` with `upload_packages: true` and remains subject to storage quota. CI runner minutes are a separate limit. See [merge policy](docs/MERGE_POLICY.md).

## Not implemented

- The six remaining planned tools: `tc_compare_symbols`, `tc_find_devices`, `tc_get_device`, `tc_search_examples`, `tc_get_example`, and `tc_get_related`.
- Complete real-document extraction coverage or a measured large-corpus cold-start guarantee.
- Streamable HTTP, remote authentication, and host-specific deployment support.
- Semantic search or a ready-to-use licensed corpus.
- A universal response-size guarantee for every SDK-generated protocol error or arbitrary request metadata.

These are roadmap items or documented limitations, not features enabled by configuration. See the [implementation plan](docs/PLAN.md) and [current status](docs/STATUS.md).

## Safety, content rights, and licensing

MCP tools are read-only. They do not control PLCs, open ADS connections, modify engineering projects, or execute code from retrieved content. Package activation and rollback are separate operator commands that change local snapshot state; they are not agent tools.

Only process sources you are entitled to use. Beckhoff documentation is not redistributed with this repository. Source acquisition, indexing, and use rights must be resolved before ingestion. Package checksums do not replace those decisions.

This is an independent project, not an official Beckhoff product. TwinCAT Knowledge MCP is licensed under the [MIT License](LICENSE); third-party dependencies retain their respective licenses. Do not infer rights to vendor documentation from repository access, the software license, or a release download.

## Documentation

Start with the [documentation index](docs/README.md), [published setup](docs/setup.md)
and current status. Some planning and dated evidence remain in German. Historical
three-/four-tool checkpoints and the private development candidate describe
their recorded stages, not the current nine-tool release.

- [Current status and verification evidence](docs/STATUS.md)
- [Published 0.1.3 setup and artifact pins](docs/setup.md)
- [Typed documentation contracts and extraction limits](docs/implementation/typed-entities.md)
- [Merge policy](docs/MERGE_POLICY.md)
- [Implementation plan and planned tool contracts](docs/PLAN.md)
- [Primary sources](docs/SOURCES.md)
- [MCP adapter contract](docs/implementation/topic-mcp-adapter.md)
- [Stdio serving and client launch behavior](docs/implementation/stdio-serving-cli.md)
- [Snapshot activation, listing, and rollback](docs/implementation/snapshot-cli.md)
- [Topic package construction](docs/implementation/topic-package-build.md)
