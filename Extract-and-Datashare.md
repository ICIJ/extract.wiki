[Datashare](https://datashare.icij.org/) is ICIJ's open source platform for searching and analysing large document sets. Under the hood, Datashare uses Extract — specifically the **`extract-lib`** artifact — as its content-extraction engine. This page explains how the two fit together, because for most people *running Datashare is how they run Extract*.

## Why this matters

The standalone Extract CLI was built for the [Panama Papers](https://en.wikipedia.org/wiki/Panama_Papers) (see [[Home]]), where ICIJ ran a hand-managed cluster spewing into Apache Solr. That model still works, but it asks a lot of the operator.

Datashare packages the same engine behind an installable application with a web UI, named-entity recognition, batch search and access control. Since 2019 it has become the dominant way Extract is used: ICIJ and external users have together indexed **more than half a billion documents** through it. New extraction work should generally go through Datashare unless you specifically need a scriptable, headless step.

## What Datashare reuses from Extract

Datashare depends on `extract-lib` and drives the same classes the CLI does:

 - **`Scanner`** walks the source directory and queues file paths.
 - **`Extractor`** runs Apache Tika (currently **Tika 3.x**) over each file: text extraction, [[format handling|Supported Formats]], embedded-document traversal and OCR via Tesseract.
 - **`DocumentConsumer`** pulls from the queue and feeds the extractor in parallel (one job per CPU by default).
 - **The "spewer" output layer** is where Datashare diverges. Instead of the CLI's file/stdout/Solr spewers, Datashare provides its own:
   - `ElasticsearchSpewer` — writes the extracted document into Elasticsearch.
   - `DatabaseSpewer` — persists document metadata into Datashare's relational schema.

So the parsing, OCR and embedded-extraction behaviour described elsewhere in this wiki is exactly what Datashare runs; only the destination differs.

## The Datashare pipeline

Datashare orchestrates extraction as an ordered set of stages rather than a single command:

 - **`SCAN`** — walk the project's source path and queue file paths. This is the one stage that cannot be distributed.
 - **`INDEX`** — extract text, metadata and OCR with Tika + Tesseract and write the result into Elasticsearch. This stage is idempotent and parallelisable, so multiple workers can pull from the same queue concurrently.
 - **`NLP`** — run a named-entity-recognition pipeline over the indexed documents to extract people, organisations, locations and other entities.

A typical run is invoked as `datashare ... --stages SCAN,INDEX,NLP`. Internally the stages are chained through queues (the queue base name defaults to `extract:queue`), which can be backed by Redis so the work is shared across hosts — the same distributed-queue idea as the CLI's [[distributed workflow|Workflows]], just managed for you.

## Embedded documents and content hashing

A `.zip`, `.pst` or `.docx` is a tree of embedded entries. Datashare addresses each entry by a **content-hash digest** rather than by its position inside the container, so that:

 - a single attachment can be deep-linked in the UI without exposing internal Tika selectors;
 - re-running extraction on the same container yields the same child IDs, avoiding duplicate index entries;
 - children stay cross-referenceable even if the container is later renamed or moved.

This is the same digest-identifier mechanism the CLI exposes through the `--digestAlgorithm` and `--digestProjectName` options (see [[Metadata]] and [[Workflows]]). Because the strategy has evolved over Datashare's history, retrieval tries several digester strategies in sequence so that documents indexed by older versions remain retrievable without re-ingestion.

## OCR

Datashare performs OCR through the same Tesseract integration as the CLI. Tika shells out to the external `tesseract` binary, which means OCR runs behind a killable process boundary with a configurable timeout (`--ocrTimeout` in the library). Tesseract needs one trained data file per language; installers ship a minimal set and users add more language packs as needed. See [[Getting Started]] for the OCR prerequisite and the [Tesseract data files](https://tesseract-ocr.github.io/tessdoc/Data-Files-in-different-versions.html) documentation for language codes.

## When to use which

| Use… | When you… |
|---|---|
| **Datashare** | Want to search, tag and explore documents with a UI, NER and access control. This covers the large majority of users. |
| **`extract-cli`** | Need a scriptable, headless extraction step in a custom pipeline, or are writing to plain files / your own Solr or REST index. |
| **`extract-lib`** | Are building your own JVM application and want to embed the extraction engine directly, as Datashare does. |

## See also

 - [[Home]] — overview and history.
 - [[Workflows]] — the CLI equivalents of what Datashare automates.
 - [[Supported Formats]] — formats, OCR and recursive extraction.
 - [Datashare documentation](https://icij.gitbook.io/datashare/) and [datashare.icij.org](https://datashare.icij.org/).
