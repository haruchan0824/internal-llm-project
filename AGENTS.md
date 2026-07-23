# AGENTS.md

## Project Overview

This repository is a proof-of-concept internal knowledge search system using LLM and RAG.

The project is intended to demonstrate an end-to-end workflow including:

* internal document ingestion
* sensitive information masking
* document chunking
* embedding generation
* vector storage with ChromaDB
* retrieval using similarity search or MMR
* LLM-based answer generation
* structured JSON output
* retrieval evaluation using Hit@k and MRR
* batch evaluation and result reporting

This repository is also used as a technical portfolio for data engineering and machine learning engineering roles.

The priority is not to add as many features as possible. The priority is to keep the implementation:

1. understandable
2. reproducible
3. internally consistent
4. safe to publish
5. explainable in a technical interview

---

## General Working Rules

Before modifying files:

1. Inspect the repository structure.
2. Identify the relevant execution flow.
3. Read the related source files, configuration files, tests, and README.
4. Confirm whether the target code is currently used.
5. Explain the intended changes before making large or destructive modifications.

Do not infer behavior from filenames alone.

Distinguish clearly between:

* confirmed implementation
* partially implemented functionality
* experimental code
* planned functionality
* unknown behavior

Do not describe planned or incomplete functionality as implemented.

---

## Change Scope

Make only changes that are necessary for the requested task.

Do not perform unrelated refactoring.

Do not introduce additional frameworks, services, libraries, architectural layers, or abstractions unless explicitly requested.

Do not change the core RAG methodology, evaluation methodology, LLM provider, embedding model, vector database, or output schema unless explicitly instructed.

Do not optimize for enterprise-scale architecture unless the task specifically requests it.

This repository is a PoC and portfolio project. Prefer a clear and maintainable small-project structure over unnecessary abstraction.

---

## Safety and Confidentiality

This project handles content that may resemble internal company documents.

Never expose or reproduce sensitive values in reports, logs, comments, commits, or generated documentation.

Do not print or copy the contents of:

* API keys
* access tokens
* passwords
* `.env` files
* credentials
* private endpoints
* personal information
* real company-confidential information

When sensitive information is detected, report only:

* the affected file path
* the type of sensitive information
* the estimated risk
* the recommended remediation

Do not include the actual sensitive value.

Before adding or modifying sample data, confirm that it contains no real:

* names
* email addresses
* telephone numbers
* company-confidential text
* customer information
* addresses
* account identifiers

Use synthetic or anonymized data for public examples.

---

## GitHub Publication Rules

Do not commit or intentionally preserve the following unless explicitly required:

* `.env`
* API credentials
* real internal documents
* personal information
* ChromaDB persistence directories containing sensitive data
* generated model or embedding caches
* execution logs containing document content
* temporary files
* notebook checkpoints
* Python cache files
* large generated artifacts
* machine-specific absolute paths
* local IDE settings
* private configuration files

Typical Git exclusions should include appropriate patterns for:

```text
.env
.env.*
__pycache__/
*.pyc
.ipynb_checkpoints/
.pytest_cache/
.mypy_cache/
.venv/
venv/
logs/
tmp/
temp/
chroma_db/
artifacts/
outputs/
```

Do not update `.gitignore` blindly. Confirm whether excluded directories contain source files or intentionally tracked sample outputs.

---

## Repository Structure

Preserve the existing repository structure unless restructuring is explicitly requested.

When restructuring:

* avoid excessive file splitting
* group files by responsibility
* preserve import compatibility
* preserve existing execution commands where reasonable
* update all affected paths
* update tests
* update Docker or configuration files if applicable
* update README only after the implementation is stable

Suggested responsibility boundaries include:

* document loading
* masking
* preprocessing
* chunking
* embedding
* vector database operations
* retrieval
* prompt construction
* LLM invocation
* structured output validation
* evaluation metrics
* batch evaluation
* configuration
* tests
* sample data
* generated outputs

Do not create a separate module for trivial logic merely to increase apparent modularity.

---

## RAG Data Flow

When changing the RAG pipeline, trace the complete data flow:

```text
source documents
→ loading
→ masking
→ preprocessing
→ chunking
→ metadata assignment
→ embedding generation
→ ChromaDB registration
→ query preprocessing
→ retrieval
→ prompt construction
→ LLM generation
→ structured output validation
→ result storage
→ evaluation
```

Confirm the corresponding file and function for each affected stage.

Changes to an upstream stage must be checked for downstream effects.

Examples:

* changes to chunk IDs may break retrieval evaluation
* changes to metadata may break source attribution
* changes to chunk size may invalidate prior evaluation results
* changes to collection names may make existing databases unreadable
* changes to output fields may break batch aggregation
* changes to masking order may expose sensitive information to external APIs

---

## Document Processing Rules

When modifying document ingestion or preprocessing:

* preserve source-document traceability
* preserve stable document and chunk identifiers where possible
* document supported file formats
* handle text encoding explicitly
* avoid silent data loss
* avoid duplicate registration
* define behavior for updated or deleted documents
* confirm whether masking occurs before external API transmission
* confirm whether masking occurs before ChromaDB storage

Do not silently change:

* chunk size
* chunk overlap
* separators
* metadata fields
* document IDs
* chunk IDs

If these values must change, explain the expected effect on retrieval and evaluation.

---

## Masking Rules

Masking must be treated as a safety feature with known limitations, not as complete anonymization.

When modifying masking logic:

* identify the data types being masked
* preserve testable input-output behavior
* document possible false positives
* document possible false negatives
* confirm the position of masking in the pipeline
* check logs and generated artifacts for unmasked content
* check whether external embedding or LLM APIs receive unmasked text

Do not claim that data is fully anonymized unless the implementation supports that claim.

At minimum, review handling of:

* email addresses
* telephone numbers
* company names
* personal names
* addresses
* identifiers

---

## Embedding and ChromaDB Rules

Do not change the embedding model or ChromaDB configuration unless explicitly requested.

When modifying vector database logic, verify:

* embedding model name
* model configuration
* collection name
* persistence path
* similarity metric
* document IDs
* metadata
* duplicate registration behavior
* rebuild behavior
* compatibility with existing stored data

Do not assume that an existing ChromaDB directory is safe to publish.

Do not commit vector database contents containing source documents or embeddings derived from confidential documents.

---

## Retrieval Rules

The project may support both similarity-based Top-k retrieval and MMR retrieval.

Preserve the ability to identify which retrieval method was used.

When modifying retrieval:

* keep Top-k and MMR behavior distinguishable
* preserve relevant configuration values
* record `k`
* record MMR-specific parameters where applicable
* preserve retrieval result ordering
* preserve document or chunk identifiers
* define behavior when no results are found
* avoid silently filtering failed evaluation cases

Do not claim that MMR improves performance unless supported by recorded evaluation results.

---

## Prompt and LLM Rules

Do not rewrite prompts extensively unless explicitly requested.

Preserve important behavior such as:

* using retrieved context as evidence
* avoiding unsupported speculation
* returning an explicit unknown or insufficient-information response
* following the intended output format
* preserving source attribution where implemented

Prompt instructions alone are not considered validation.

When structured output is required, verify whether the code also performs:

* JSON parsing
* required-field checks
* type validation
* schema validation
* invalid-output handling
* retry behavior

Do not describe the system as using strict structured output if it only asks the model to return JSON in a prompt.

---

## Structured JSON Output Rules

Before changing JSON output, identify all consumers of the schema.

Check:

* required fields
* optional fields
* field types
* allowed values
* null handling
* parsing logic
* schema validation
* output files
* batch aggregation
* tests
* README examples

Do not rename or remove fields without updating all dependent code.

Do not silently repair invalid model output in a way that hides errors from evaluation.

When invalid output is repaired or retried, preserve enough information to distinguish:

* valid first-pass output
* repaired output
* retried output
* failed output

---

## Evaluation Rules

Retrieval evaluation and answer-generation evaluation must be treated separately.

### Retrieval Evaluation

The repository may use:

* Hit@k
* MRR

When modifying these metrics, verify:

* the exact mathematical definition
* document-level versus chunk-level correctness
* handling of multiple relevant items
* rank indexing
* handling of empty results
* handling of fewer than `k` results
* inclusion or exclusion of failed queries
* averaging method
* evaluation sample count

Do not change metric definitions merely to improve reported scores.

Do not exclude failure cases without making the exclusion explicit.

### Answer Evaluation

Do not infer that Hit@k or MRR measures answer correctness.

If answer-quality evaluation exists, keep it separate from retrieval evaluation.

Possible answer-quality dimensions include:

* factual correctness
* faithfulness to retrieved context
* answer relevance
* required-field completion
* JSON validity
* refusal when information is unavailable
* source attribution

Do not describe unimplemented answer-quality evaluation as completed.

---

## Evaluation Artifacts

The repository may generate files such as:

* `summary.json`
* `eval.json`
* `proposal_support.json`
* `batch_eval_summary.md`

Before changing or deleting these files, identify:

* which code creates them
* whether they are source data or generated output
* whether they are reproducible
* whether README refers to them
* whether they contain old or sensitive information
* whether their schema is still current

Generated evaluation artifacts should record relevant conditions where practical, such as:

* model name
* embedding model
* retrieval method
* `k`
* MMR parameters
* chunk size
* chunk overlap
* temperature
* evaluation dataset version
* execution timestamp
* Git commit identifier

Do not fabricate missing metadata for older results.

---

## Configuration Rules

Prefer centralized, explicit configuration over duplicated hard-coded values.

Configuration may include:

* LLM model name
* embedding model name
* ChromaDB path
* collection name
* chunk size
* chunk overlap
* retrieval method
* Top-k
* MMR parameters
* temperature
* input paths
* output paths

Before consolidating configuration, locate all current definitions and usages.

Do not move secrets into tracked configuration files.

Secrets must remain in environment variables or another untracked secret-management mechanism.

Provide `.env.example` only with placeholder values.

---

## Dependency Rules

Before adding, removing, or updating dependencies:

* inspect all import statements
* inspect dependency files
* identify Python version requirements
* identify notebook-only dependencies
* identify test-only dependencies
* consider compatibility with ChromaDB and LLM SDK versions
* avoid unnecessary dependency upgrades

Do not perform broad package upgrades as part of unrelated cleanup.

Do not remove a dependency solely because static search finds no import if it may be used by notebooks, scripts, plugins, or command-line execution.

---

## Testing and Validation

After modifying code, run the narrowest relevant checks first, then broader checks when possible.

Preferred validation order:

1. syntax and import checks
2. unit tests
3. evaluation-metric tests
4. masking tests
5. JSON validation tests
6. retrieval smoke tests
7. end-to-end smoke tests
8. README command verification

Avoid unnecessary calls to paid external LLM or embedding APIs.

Use mocks, fixtures, sample data, or dry-run modes when available.

Do not make external API calls unless:

* the requested task requires them
* credentials are already appropriately configured
* the expected cost and side effects are reasonable

Never claim a test passed if it was not executed.

When reporting validation, distinguish:

* passed
* failed
* skipped
* not executable in the current environment

---

## Minimum Important Tests

When tests exist or are added by explicit request, prioritize:

* masking behavior
* chunk ID generation
* duplicate document handling
* Top-k retrieval selection
* MMR selection
* Hit@k calculation
* MRR calculation
* empty retrieval results
* multiple relevant documents
* JSON parsing
* required JSON fields
* invalid model output
* unavailable-context response behavior
* configuration loading
* output file generation

Tests for evaluation metrics should use small deterministic examples with manually verifiable expected results.

---

## Generated Files

Do not manually edit generated outputs unless the task explicitly requires it.

Prefer regenerating files using the responsible script.

When changing output schemas, update:

* producing code
* consuming code
* tests
* example outputs
* README
* aggregation scripts

Do not overwrite historical evaluation results without explicit instruction.

Prefer separate output directories or filenames that preserve experiment conditions.

---

## README Rules

README must describe the actual current implementation.

Do not update README before code and execution paths are stable.

README should not claim:

* unimplemented features
* unverified performance
* production readiness
* complete security
* complete anonymization
* answer-quality evaluation that does not exist
* strict schema enforcement if only prompt-based JSON is used

README should make clear:

* project purpose
* system architecture
* RAG data flow
* setup instructions
* execution commands
* sample data usage
* retrieval methods
* evaluation metrics
* evaluation results
* design decisions
* limitations
* future improvements

All commands in README should match actual files and entry points.

Where real internal data cannot be published, README should explain how to run the project using synthetic sample data.

---

## Code Quality Rules

Prefer clarity over cleverness.

Follow the existing coding style unless a style change is explicitly requested.

Avoid:

* unrelated rewrites
* excessive abstraction
* long multi-purpose functions
* duplicated business logic
* hidden global state
* hard-coded absolute paths
* broad exception handling
* silently ignored errors
* import-time execution
* unnecessary side effects
* misleading comments

Add type hints and docstrings where they materially improve understanding.

Do not add comments that merely restate obvious code.

---

## Error Handling

Errors should be explicit and actionable.

Do not silently continue after failures that invalidate evaluation or output.

Important failures include:

* source document loading failure
* masking failure
* embedding failure
* ChromaDB registration failure
* retrieval failure
* invalid JSON output
* missing required output fields
* empty evaluation data
* identifier mismatch
* output write failure

When continuing after a recoverable failure, record that the case failed and ensure it is not silently excluded from summary metrics.

---

## Logging Rules

Logs must not expose:

* raw confidential documents
* unmasked personal information
* API keys
* full prompts containing confidential context
* full LLM responses containing sensitive data

Prefer structured and concise logs.

Log identifiers and processing status rather than full document content.

Do not introduce a complex logging framework unless the project requires it.

---

## Refactoring Rules

For repository cleanup or refactoring:

1. Create an inventory of relevant files.
2. Identify active and inactive execution paths.
3. Produce a proposed change plan.
4. Separate safe cleanup from structural changes.
5. Preserve functionality.
6. Update imports and paths.
7. Run relevant tests.
8. Review the diff.
9. Update documentation last.

Classify deletion candidates as:

* Safe
* Review required
* Keep
* Unknown

Do not delete files classified as Review required or Unknown without explicit approval.

---

## Refactoring Phases

Prefer performing repository cleanup in small phases.

### Phase 0: Safety

* identify secrets
* identify private data
* verify public-release safety
* create a working branch
* preserve the current state

### Phase 1: Generated and Temporary Files

* caches
* logs
* stale generated outputs
* notebook outputs
* ChromaDB persistence
* `.gitignore`

### Phase 2: Entry Points and Configuration

* execution commands
* environment variables
* paths
* duplicated configuration
* output directories

### Phase 3: Source Structure

* document processing
* masking
* retrieval
* LLM invocation
* output validation
* evaluation

### Phase 4: Tests and Evaluation

* masking tests
* JSON tests
* Hit@k tests
* MRR tests
* retrieval smoke tests

### Phase 5: Reproducibility

* synthetic sample documents
* sample evaluation data
* end-to-end commands

### Phase 6: Documentation

* README
* architecture explanation
* evaluation results
* limitations

Create separate commits for logically independent phases where possible.

---

## Reporting Changes

After making changes, report:

1. files changed
2. files created
3. files deleted
4. behavior changed
5. behavior intentionally preserved
6. tests executed
7. test results
8. checks not executed
9. remaining risks
10. recommended next step

For each deleted file, explain why deletion was safe.

For each renamed or moved file, identify affected imports, paths, commands, tests, and documentation.

---

## Commit Guidance

Use focused commits with descriptive messages.

Examples:

```text
chore: remove generated repository artifacts
refactor: centralize RAG configuration
refactor: separate retrieval and evaluation logic
test: add deterministic retrieval metric tests
docs: align README with current RAG implementation
```

Do not combine major refactoring, dependency upgrades, evaluation changes, and README rewriting into one commit.

---

## Commands

Use the actual repository commands after confirming them from the codebase.

Common command categories may include:

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest

# Build or rebuild the vector database
python <confirmed-ingestion-command>

# Run a query
python <confirmed-query-command>

# Run retrieval evaluation
python <confirmed-evaluation-command>

# Run batch evaluation
python <confirmed-batch-evaluation-command>
```

Do not assume these commands are valid until the corresponding files and arguments have been inspected.

When this file is first introduced, replace placeholders with confirmed repository-specific commands.

---

## Definition of Done

A task is complete only when:

* the requested scope has been addressed
* no unrelated functionality was changed
* secrets and private information were not exposed
* affected imports and paths were checked
* relevant tests were run where possible
* failures and unexecuted checks were reported
* README remains consistent with implementation
* generated files are handled intentionally
* the resulting code is understandable by another engineer
* the resulting implementation can be explained in a technical interview

For repository completion work, the final target is:

* a clear repository structure
* a traceable RAG data flow
* reproducible sample execution
* correct retrieval evaluation
* explicit limitations
* safe GitHub publication
* documentation consistent with the code
