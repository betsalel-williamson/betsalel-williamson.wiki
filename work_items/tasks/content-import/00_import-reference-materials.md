---
title: "Import Reference Materials into Wiki"
project_name: betsalel-williamson.wiki
epic_name: content-import
task_id: 00_content_import/00_import_reference_materials
labels: content, documentation, import
status: todo
date_created: Fri Jul  4 15:29:10 PDT 2025
date_verified_completed:
touched:
---

## Task

Systematically import relevant information from the `/Users/saul/Documents/Reference` directory into the betsalel-Williamson wiki, categorizing it appropriately and converting it into a maintainable Markdown format where feasible.

## Constraints

* **Public-Facing Wiki**: This wiki is publicly accessible. All imported content must be suitable for public consumption.
* **Copyright & Licensing**: Don't host raw copyrighted materials (for example, PDFs, full articles) directly on the wiki unless explicit permission is granted or the content is open source. Focus on summaries, key takeaways, and links to original sources (if publicly available).
* **Local Access Links**: For personal reference to local files (for example, PDFs on your machine), use `file://` URIs. Clearly indicate that these links are for local access only and won't function for public viewers.

## Acceptance Criteria

* [ ] All relevant textual information from `.webloc` files and other text-based documents is summarized or extracted into new or existing Markdown files within the wiki, adhering to public suitability and copyright constraints.
* [ ] Code snippets are integrated into relevant Markdown files as code blocks.
* [ ] Images are copied to appropriate `attachments` subdirectories and linked from Markdown files, ensuring public suitability.
* [ ] Spreadsheet data is summarized or linked to, with key takeaways captured in Markdown.
* [ ] Each imported piece of information is placed in the most appropriate wiki category (`reference`, `research-and-development`, `tools-and-systems`, or new sub-categories).
* [ ] A clear record of imported files and their new wiki locations is maintained (for example, in a temporary tracking file or a dedicated "Import Log" Markdown page).
* [ ] Files that aren't suitable for direct import (for example, installers, highly specific binary files) are noted, and a decision is made on whether to discard them or simply record their existence.
* [ ] **All newly created or modified Markdown files pass `vale` checks with no errors or warnings.**
* [ ] **All newly created or modified Markdown files pass `markdownlint-cli2` checks with no errors or warnings.**

## Sub-Tasks (Phased Approach)

1. **Initial Scan and Categorization (Manual/Semi-Automated)**:
    * Review the top-level directories in local `/Documents/Reference` and create corresponding new sub-directories in `reference/`, `research-and-development/`, or `tools-and-systems/` as needed (for example, `reference/automotive`, `reference/business`, `tools-and-systems/cron`).
    * For each file, determine its primary wiki category and a suitable sub-category.

2. **Text-Based Content Import (Iterative)**:
    * **Phase 2.1: Markdown and Text Files**: Copy existing `.md` and `.txt` files to their designated wiki locations. Review and adjust content for wiki style, linking, and public suitability.
    * **Phase 2.2: `.webloc` Files**: For each `.webloc` file, fetch the content from the URL (if accessible and relevant), summarize it, and create a new Markdown file. Include the original URL. **Prioritize public URLs; for local files, create `file://` links with clear disclaimers.**
    * **Phase 2.3: Code Snippets**: Copy `.sh`, `.js`, `.ts`, `.tcl`, `.html` files to relevant wiki locations and embed their content as code blocks in new Markdown files. Ensure code is suitable for public exposure.

3. **PDF Content Extraction and Summarization (Iterative)**:
    * For each PDF, assess its relevance and content density. **Don't directly host PDFs.**
    * Use a tool (for example, `pdftotext` or a Python library) to extract text.
    * Summarize key information and create new Markdown files. **Ensure summaries are original and suitable for public consumption.**
    * **Create `file://` links to the original PDF on your local machine, with a clear note that these links are for personal, local access only.**

4. **Image and Spreadsheet Handling**:
    * Copy relevant images to `attachments` folders within their respective wiki sections. **Ensure images are suitable for public display.**
    * For spreadsheets, extract key data points or summaries into Markdown. Note the original file's purpose (for example, "template for X").

5. **Review and Refine**:
    * Periodically review the imported content for consistency, clarity, and proper categorization.
    * Identify any remaining files that weren't imported and decide on their disposition.
    * **Run `vale` and `markdownlint-cli2` against all newly created or modified Markdown files and address any reported issues.**

## Tools/Considerations

* **File System Operations**: `cp`, `mkdir`, `mv` (shell commands).
* **Text Extraction from PDFs**: `pdftotext` (command-line tool) or Python libraries like `PyPDF2`, `pdfminer.six`.
* **Web Content Fetching**: `curl` or Python `requests` library for `.webloc` content.
* **Content Review**: Manual review will be essential for summarization, categorization, and **public suitability vetting**.
* **Tracking**: A simple Markdown file like `import-log.md` could track which files were moved/processed and where they ended up.
* **Linting**: `vale` and `markdownlint-cli2` for quality assurance.
