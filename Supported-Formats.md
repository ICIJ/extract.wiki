Extract is built on top of Apache Tika and supports [the same formats](https://tika.apache.org/3.3.0/formats.html). Extract currently bundles **Tika 3.3.0**, which covers well over a thousand file types — office documents, PDFs, email stores (PST, MBOX), archives, images, audio/video metadata and more.

It also bundles some additional components that let it support formats Tika does not handle when used alone:

 - JBIG2 ImageIO and JAI Image I/O Tools Core for reading JBIG2 and JPEG 2000 (JPX) images embedded in PDF files, [as required by PDFBox](https://pdfbox.apache.org/3.0/dependencies.html).

## OCR

Images and scanned PDFs contain no extractable text layer on their own. Extract runs [Tesseract](https://github.com/tesseract-ocr/tesseract) over them to recover text. OCR is enabled by default and is controlled with the `--ocr`, `--ocrLanguage`, `--ocrTimeout` and `--ocrType` options. See [[Getting Started]] for prerequisites and language packs.

## Recursive Extraction

Text is always extracted recursively, so that text from embedded files is concatenated into the stream of text from the parent document — even when spawning is chosen as the embed-handling mode (`--embedHandling`).

Embedded entries can also be addressed individually by a content-hash digest rather than by their position inside the container, which is how [[Datashare|Extract and Datashare]] deep-links to a single attachment inside a `.zip`, `.pst` or `.docx`. See [[Metadata]] for the digest options.

## Language detection

Tika detects the language of extracted text. Datashare uses this to label documents and to choose the appropriate named-entity-recognition model downstream.
