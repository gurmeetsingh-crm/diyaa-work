LaTeX bundle for: Lifecycle-Aware Provenance Architecture for Real-Time 3D Digital Assets
==========================================================================================

Files
-----
manuscript.tex          Complete standalone LaTeX source (article class, A4, 11pt)
figures/                All 13 figures referenced by the source
manuscript_compiled.pdf Reference output compiled with Tectonic (XeLaTeX engine)

How to compile
--------------
Overleaf:   upload this folder as a project and set the compiler to XeLaTeX or LuaLaTeX
            (Menu -> Settings -> Compiler). pdfLaTeX also works, as all symbols use
            standard packages (amsmath, amssymb, pifont, longtable, booktabs, graphicx).
Local:      tectonic manuscript.tex        (verified)
            xelatex  manuscript.tex        (run twice for cross-references)

Notes
-----
- Table and figure numbering matches the DOCX version (Tables 1-13, Figures 1-13).
- The AUTHOR CHECKLIST box at the top of the document must be deleted before submission
  (see the DOCX version or the chat summary for what must be replaced with real data).
- To adapt to a specific journal (e.g., IEEEtran or Elsevier elsarticle), change the
  \documentclass and move the abstract/keywords into the class's own environments;
  the body, tables, math, and references carry over unchanged.
