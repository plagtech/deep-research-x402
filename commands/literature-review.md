# Literature Review

Run a grounded, cited research pass through the Spraay x402 gateway.

Use the `spraay-x402` MCP server (read-only).

## Steps

1. Clarify the question and pick the right source(s):
   - General/academic → OpenAlex paper search; arXiv for preprints.
   - Biomedical → PubMed. Chemistry → PubChem. Demographics → Census/Data.gov.
   - Current events / outside the literature → web search + RAG.
2. Run the search(es). Pull metadata (title, authors, year, DOI/ID) for each
   relevant hit.
3. Synthesize: summarize what the retrieved sources actually say, grouping by
   theme or finding.
4. **Cite everything.** Each claim gets a source (DOI, arXiv ID, or URL). Clearly
   separate sourced findings from your own cross-source interpretation.
5. If a search returns nothing useful, say so — do not fill the gap with an
   invented or remembered citation.

## Notes

- Never fabricate a paper, author, DOI, or statistic.
- Reads are metered per-call via x402 — no API key needed.
- Prefer primary sources (DOI/arXiv lookups) over second-hand summaries.
