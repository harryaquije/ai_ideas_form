# Codex prompt: build the Quarto AI ideas site

Build or refine a Quarto HTML website for an internal GSMA Intelligence AI Ideas Form.

Important:

- Do not delete or overwrite the Microsoft Forms iframe in `form.qmd`.
- Preserve any existing embed code.
- If editing `form.qmd`, keep the iframe exactly as it is and only improve the surrounding text or layout.

Required structure:

- `README.md`
- `_quarto.yml`
- `index.qmd`
- `form.qmd`
- `example.qmd`
- `scoring.qmd`
- `styles.css`
- `content/one_pager.md`
- `content/form_questions.md`
- `content/example_submission.md`
- `data/ai_ideas_scoring_template.csv`
- `prompts/01_codex_build_quarto_site.md`

Navigation:

- Home
- Submit an idea
- Example submission
- Scoring framework

The site should help GSMA Intelligence colleagues submit practical ideas for where AI could be applied in their work. The target audience includes analysts, economists, sales, marketing and product colleagues. Many users are not technical, so the tone should be clear, friendly and encouraging.

The site should render with:

```bash
quarto render
```
