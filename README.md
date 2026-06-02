# ClaudeSkills
Some productivity enhancing skills that may be used in Claude or other agentic systems

# Bib Converter
Converts bibliographic references into LaTeX \bibitem format and/or plain-text citation strings as they would appear in a compiled PDF. Use this skill whenever the user provides a reference (BibTeX entry, plain-text citation, or DOI) and wants it reformatted for LaTeX or wants to see how it would look in a bibliography. Trigger on phrases like "convert this reference", "turn this into a bibitem", "how would this look in a paper", "format this citation", "LaTeX reference", "bibliography entry", or any time BibTeX input (@article, @book, @inproceedings, etc.) is pasted. Also trigger when the user asks Claude to find or look up a reference from a vague or partial description, e.g. "find the bib entry for the paper by Smith on fluid dynamics from 2012" or "get me the reference for that Engsig-Karup paper on finite difference methods" — in these cases look up the paper via web search before formatting. Supports all major citation styles: IEEE, APA, MLA, Chicago, Vancouver/NLM, Harvard, and Nature.

## Operating modes
---
name: bib-converter
description: "Converts bibliographic references into LaTeX \\bibitem format and/or plain-text citation strings as they would appear in a compiled PDF. Use this skill whenever the user provides a reference (BibTeX entry, plain-text citation, or DOI) and wants it reformatted for LaTeX or wants to see how it would look in a bibliography. Trigger on phrases like \"convert this reference\", \"turn this into a bibitem\", \"how would this look in a paper\", \"format this citation\", \"LaTeX reference\", \"bibliography entry\", or any time BibTeX input (@article, @book, @inproceedings, etc.) is pasted. Also trigger when the user asks Claude to find or look up a reference from a vague or partial description, e.g. \"find the bib entry for the paper by Smith on fluid dynamics from 2012\" or \"get me the reference for that Engsig-Karup paper on finite difference methods\" — in these cases look up the paper via web search before formatting. Supports all major citation styles: IEEE, APA, MLA, Chicago, Vancouver/NLM, Harvard, and Nature."
---
 
# Bib Converter
 
Converts bibliographic references into LaTeX `\bibitem` format and/or the rendered plain-text form as it would appear in a compiled PDF bibliography, across all major citation styles.
 
---
 
## Operating modes
 
This skill has two modes. Detect which applies from context:
 
| Mode | When to use | First step |
|---|---|---|
| **Convert** | User supplies the reference (BibTeX, plain text, DOI) | Format it directly |
| **Lookup** | User gives a partial / recalled description and asks you to *find* the reference | Search first (see below), then format |
 
---
 
## Lookup mode — finding a reference from a partial description
 
Trigger this mode whenever the user asks you to *find*, *look up*, or *get* a reference they can only partially recall — e.g.:
 
> "Find me the bib reference for the paper by Engsig-Karup et al. on flexible-order finite
> difference methods from 2009."
 
**Step 1 — construct a search query** from the hints given (author surnames, keywords, year, journal/venue if mentioned). Prefer specific terms; avoid filler words.
 
Example: `Engsig-Karup flexible order finite difference 2009`
 
**Step 2 — search public resources** using available tools (web search, DOI resolver, etc.).
Good sources in priority order:
 
1. **CrossRef** — `https://api.crossref.org/works?query=<terms>&rows=3`
   (returns structured JSON with DOI, authors, title, journal, year, pages)
2. **PubMed** — for biomedical literature
3. **arXiv** — for preprints in physics, maths, CS
4. **Google Scholar / general web search** — fallback; scrape the result snippet for metadata
**Step 3 — confirm the match.** Before formatting, briefly show the user what you found and ask them to confirm it is the right paper:
 
> "I found: *\'An efficient flexible-order model for 3D nonlinear water waves\'* by
> Engsig-Karup et al., *Journal of Computational Physics*, 2009. Is this the one?"
 
Wait for confirmation if there is any ambiguity. If the result is unambiguous and matches all the hints the user gave, you may proceed directly and note which paper you used.
 
**Step 4 — format** using the confirmed metadata, following the normal conversion rules below.
 
**If no authoritative record is found:** tell the user clearly, show whatever partial information you retrieved, and ask them to supply the missing fields so you can still produce the best possible output.
 
---
 
## Input formats accepted
 
- **BibTeX** — full `@article{...}`, `@book{...}`, `@inproceedings{...}`, `@misc{...}`, etc.
- **Plain-text reference** — e.g. "Raissi, M. et al. (2019). Physics-informed neural networks..."
- **Partial / informal description** — fill in what you can; note missing fields clearly
Never refuse because a field is missing — produce the best possible output and flag omissions.
 
---
 
## Output modes
 
Produce whichever the user asks for. If they don't specify, give **both**:
 
1. **`\bibitem` block** — ready to paste into a LaTeX `thebibliography` environment
2. **BibTeX** - ready to paste into a LaTeX .bib file
3. **Plain-text rendered form** — the string that would appear in the PDF bibliography
---
 
## Citation styles
 
Support all of the following. **If the user does not explicitly name a style, always use IEEE — do not ask, do not offer alternatives, just produce IEEE output.** Mention at the top of your response that you used IEEE and that they can ask for a different style.
 
| Style | Typical field | Key formatting rules |
|---|---|---|
| **IEEE** | Engineering, CS | [1] Author initials + surname. "Title in quotes," *Journal* vol. no., pp., year. DOI. |
| **APA 7** | Social sciences | Author, A. A. (Year). Title of article. *Journal*, *vol*(issue), pages. DOI |
| **MLA 9** | Humanities | Author. "Title." *Journal* vol.issue (year): pages. DOI. |
| **Chicago 17 (author-date)** | Humanities / history | Author. Year. "Title." *Journal* vol (issue): pages. DOI. |
| **Vancouver / NLM** | Medicine | Author AB. Title. Journal abbrev. Year;vol(issue):pages. DOI. |
| **Harvard** | UK academia | Author (Year) 'Title', *Journal*, vol(issue), pp. pages. DOI: ... |
| **Nature** | Natural sciences | Author, A. *Journal* **vol**, pages (year). |
 
---
 
## Author formatting rules (apply consistently)
 
- **BibTeX `author` field** uses ` and ` as separator. Split on this.
- Detect name format: `Surname, First` vs `First Surname`.
- For IEEE / Vancouver: abbreviate given names to initials (e.g. `M. Raissi`).
- For APA: `Surname, F. M.`
- For MLA / Chicago: first author full name inverted, rest normal.
- `et al.` cutoff: use style-appropriate threshold (IEEE ≥ 7, APA ≥ 3 if abbreviated in-text but list all in bibliography, MLA list all, Vancouver ≥ 7, Nature ≥ 6).
---
 
## `\bibitem` format
 
```latex
\bibitem{CITE_KEY}
  <formatted reference text>
```
 
- Use the BibTeX cite key if provided, or generate a sensible one (`AuthorYEARKeyword`).
- The reference text inside the `\bibitem` is style-dependent (see table above).
- Do NOT include `\begin{thebibliography}` — just the `\bibitem` block(s).
- For journal names, use `\textit{...}` or `\emph{...}` for italics.
- Escape any special LaTeX characters in titles/names: `&` → `\&`, `%` → `\%`, `#` → `\#`, `_` → `\_`, etc.
---
 
## Plain-text rendered form
 
Produce exactly the string that LaTeX+BibTeX would typeset — no markup, just Unicode text.
- Italics indicated by the surrounding context (journal name stands out naturally in plain text;
  you may add asterisks *like this* if helpful, but note they are not part of the output).
- Numbers like `[1]` or `(Raissi et al., 2019)` depend on the style.
---
 
## Worked example (IEEE)
 
**Input (BibTeX):**
```bibtex
@article{RAISSI2019686,
  title   = {Physics-informed neural networks: ...},
  journal = {Journal of Computational Physics},
  volume  = {378},
  pages   = {686-707},
  year    = {2019},
  doi     = {10.1016/j.jcp.2018.10.045},
  author  = {M. Raissi and P. Perdikaris and G.E. Karniadakis}
}
```
 
**`\bibitem` output:**
```latex
\bibitem{RAISSI2019686}
  M.~Raissi, P.~Perdikaris, and G.~E.~Karniadakis,
  ``Physics-informed neural networks: A deep learning framework for solving
  forward and inverse problems involving nonlinear partial differential
  equations,''
  \textit{Journal of Computational Physics}, vol.~378, pp.~686--707, 2019.
  doi: \texttt{10.1016/j.jcp.2018.10.045}.
```
 
**Plain-text rendered form:**
```
[1] M. Raissi, P. Perdikaris, and G. E. Karniadakis, "Physics-informed neural
    networks: A deep learning framework for solving forward and inverse problems
    involving nonlinear partial differential equations," Journal of Computational
    Physics, vol. 378, pp. 686–707, 2019. doi: 10.1016/j.jcp.2018.10.045.
```
 
**Source link:**
https://doi.org/10.1016/j.jcp.2018.10.045
 
---
 
## Worked example (APA 7)
 
**`\bibitem` output:**
```latex
\bibitem{RAISSI2019686}
  Raissi, M., Perdikaris, P., \& Karniadakis, G.~E. (2019).
  Physics-informed neural networks: A deep learning framework for solving
  forward and inverse problems involving nonlinear partial differential
  equations.
  \textit{Journal of Computational Physics}, \textit{378}, 686--707.
  \url{https://doi.org/10.1016/j.jcp.2018.10.045}
```
 
**Plain-text rendered form:**
```
Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed
neural networks: A deep learning framework for solving forward and inverse
problems involving nonlinear partial differential equations. Journal of
Computational Physics, 378, 686–707. https://doi.org/10.1016/j.jcp.2018.10.045
```
 
**Source link:**
https://doi.org/10.1016/j.jcp.2018.10.045
 
---
 
## Output structure (always follow this template)
 
When answering, organize the response like this:
 
```
**Style:** <style name>
 
### \bibitem (LaTeX source)
<code block with the \bibitem>
 
### Rendered plain text
<the citation as it would appear in the PDF>
 
### 🔗 Source link
<a clickable URL to the original reference — see rules below>
 
---
⚠️ Missing fields (if any): <list fields that were absent and how you handled them>
```
 
If multiple styles are requested, repeat the `\bibitem` and rendered-text blocks for each style, but include the **Source link** only once (it is the same regardless of style).
 
### Source link rules
 
Always include a source link. Determine it in this priority order:
 
1. **DOI present** → format as `https://doi.org/<DOI>` (resolves to the publisher page).
2. **No DOI, but arXiv ID present** → `https://arxiv.org/abs/<id>`.
3. **No DOI/arXiv, but a URL field is present** → use it directly.
4. **None of the above** → run a quick web search or CrossRef query
   (`https://api.crossref.org/works?query=<title+author>&rows=1`) to find a DOI or
   authoritative URL. If found, use it. If not found, write:
   > *Source link: not found — please verify manually.*
Never omit the section; always show either a URL or the "not found" notice.
 
---
 
## Verification against public sources
 
A **Source link** is always included in every response (see Output structure above). This allows the user to fact-check the reference immediately without a follow-up exchange.
 
If the user explicitly asks you to *verify* or *check* the reference:
1. Fetch the page at the source link (or resolve the DOI / CrossRef entry) using available tools.
2. Compare the fetched metadata (authors, title, journal, volume, pages, year) against what was provided.
3. Report any discrepancies clearly and offer a corrected version if needed.
4. If no authoritative record is reachable, tell the user and recommend they check manually.
---
 
## Edge cases
 
- **`@inproceedings`**: use "in *Proceedings of ...*" or "Proc. ..." depending on style.
- **`@book`**: no journal; use publisher + city + year.
- **`@misc` / `@online`**: include URL and access date if available.
- **`@phdthesis` / `@mastersthesis`**: note degree type and institution.
- **Missing year**: write `n.d.` (APA) or omit with a warning.
- **Missing page numbers**: omit gracefully; note the omission.
- **Very long titles**: do not truncate — reproduce in full.
- **Non-ASCII characters in names**: preserve them (e.g. `Müller`, `Ångström`) in plain text;
  use LaTeX encoding (`\"u`, `\AA`) in `\bibitem` blocks.
