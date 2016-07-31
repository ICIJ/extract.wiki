First, [[build Extract|Building]]. An executable that bundles all the Java dependencies will be installed to `target/extract-capsule.x`. We recommend copying or linking this file to a location that makes it available system-wide.

Run `extract -h` to view a list or available commands and `extract -h [command]` for help on a particular command.

## OCR

Remember that text will not be extracted from images (including those embedded in PDFs) unless you have [Tesseract](https://github.com/tesseract-ocr/tesseract) installed.

## Workflows

There are many ways to use Extract, in a distributed, parallel processing setup or with a single instance. See our [[Workflows]] page.