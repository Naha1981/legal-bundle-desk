# Bundle Desk — legal clause search with citations

A single-page search and citation layer over a law firm's document index. Every answer is a clause lifted from the firm's own bundle, shown word for word with its document, page and clause number, and a plain refusal when the bundle does not contain it. Nothing is generated, so nothing can be invented.

## Four questions it answers

1. What is the indemnity cap in our shareholders agreement, and which clause sets it?
2. How long is the restraint, and where does it apply?
3. Which documents deal with FICA and rates clearance, and on which pages?
4. What happens when the bundle does not contain the answer?

Plus a box to ask your own question in plain words.

## Input

`document_index.csv` — doc_id, workspace, filename, page, clause, text, extraction_quality

One row per clause or page chunk, as produced by Docling from the firm's PDFs. Load your own file with "Load your own index". It is read with the browser's FileReader and never uploaded anywhere.

## How the answers are worked out

- An answer is a clause from the index, quoted with its citation. There is no summary and no generated text.
- A clause is offered only when at least half the words in the question appear in it and the match clears a fixed score of 2.0. Below that the page refuses.
- Rare words count for more than common ones.
- A page with no extracted text is listed and counted, never treated as an empty answer.
- A clause with no page number or no clause number can be found but cannot be cited properly, and the page says which ones those are.

## What this does not do

Parsing the PDFs into the index needs Docling on a server, and answering in full sentences needs a language model on the firm's own infrastructure or in a South African region. Neither runs on free static hosting, so this page is the search and citation layer over the index Docling produces.

## Deployment

Static HTML, one file. `index.html` is the whole app. Served from GitHub Pages; no build step, no dependencies.

Built by NahaLabs from the AnythingLLM + Docling legal build spec. The six sample documents are fictional and contain no real client information.
