# Research papers: Vocalysis literature review

The papers behind the Vocalysis pipeline, with a detailed summary of each.

```
research_papers/
  hume_ai/                         24 publications from hume.ai/publications (read Dec 2026)
    *.pdf                          19 of 24 PDFs (H3, H14, H15, H19, H21 still missing)
    report/
      literature_review.html       full literature review: synthesis, index, all 36 summaries
      H01_... .md to H24_... .md   one summary per Hume paper
  voice_biomarkers_background/     12 voice-biomarker papers from earlier reading (May-Aug 2026)
    B01_... .pdf to B12_... .pdf
    report/
      B01_... .md to B12_... .md   one summary per background paper
```

Each summary covers the citation, source access, aim, data, method, key findings, limitations,
and relevance to Vocalysis.

## Source access

Some publishers block automated downloads, so summaries are labelled by how much of the paper they
are based on: **Full text**, **Partial text**, **Abstract only**, or **Not retrieved**. Numbers in
the summaries come only from the text that was read.

5 Hume papers still need to be downloaded by hand (H3, H14, H15, H19, H21). The links and file names are in the
"Papers to download manually" appendix of `hume_ai/report/literature_review.html`. When you add a
PDF, expand its "Abstract only" summary from the full text.

## Note on git

The PDFs are copyrighted, so `.gitignore` keeps `research_papers/**/*.pdf` out of the repository.
The summaries and this readme can be committed.

`cap12-external-code-lists_0.pdf` from Downloads was an X12 billing-code policy document, not a
research paper, so it was left out. The original is still in Downloads.
