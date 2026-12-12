# Catalog maintenance

- Work only in this independent repository. Preserve unrelated changes, existing copyright and original local research records; do not rewrite history or publish Releases as part of documentation work.
- `README.md`, `README.en.md` and the generated catalog pages come from `scripts/render_docs.py`. Change the renderer first, regenerate the affected documents, and keep both languages consistent. Do not edit generated output alone.
- Keep the README a concise navigation page with dated evidence, a short starting table, real source links and a usable request example. Put detailed quotas, model lists and maintainer commands in the existing documents. Avoid marketing, Emoji decoration, task summaries and invented claims.
- A documentation update does not refresh policy evidence. Preserve per-record review dates; do not infer current availability, free access, account quotas or model capabilities from old records or a successful catalog fetch.
- Use official sources when changing catalog facts. Separate recurring free tiers, credits, promotions and unverified candidates. Update the existing changelog only for meaningful catalog changes, not routine task reporting.
- Scan potentially sensitive files and history locally before reading them into model context or uploading. Expose only redacted locations and risk summaries. Keep keys, provider credentials, local research caches and private configuration out of Git; preserve useful local originals in ignored directories.
- Keep user guidance, data-maintenance instructions and Agent rules distinct. Prefer updating existing documentation over adding task plans, acceptance reports or handoff Markdown.
- For documentation changes, run `python scripts/validate_catalog.py` and `python -m unittest discover -s tests -p "test_rendered_docs.py"`, then inspect the rendered README. Do not contact providers or execute a full catalog update unless that work is requested.
- Check the target branch and remote before a normal task commit and push when authorized by the applicable workspace instructions. Do not change visibility or choose a new license.

Basis: the December 12, 2026 repository-governance request applies the open-source-readiness documentation and local privacy workflow to this project; the existing bilingual, generated catalog remains the source of public documentation.
