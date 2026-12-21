# Contributing

Thanks for helping keep the **Production AI Learning Path** useful and current. The goal is a short, opinionated path, so quality matters more than quantity.

## What we're looking for

- **Strong courses** on production AI: Python and APIs, prompting and structured output, RAG, agents and MCP, evals, guardrails and governance, deployment and observability, and AI careers.
- **Free courses from reputable providers** are preferred. Paid courses are accepted only when they're clearly standout.
- **Fixes:** dead or redirected links, outdated hours, changed pricing or access, typos.
- **Project improvements:** clearer deliverables or "done when" checks for the level projects.

We're **not** looking for: affiliate links, paid promotions, low-quality listicles, or courses you've created without disclosing that (see rule 4).

## Rules

1. **Keep it curated.** Each level aims for about 5 core picks. If you suggest adding a course, say which existing pick it should replace and why.
2. **Verify before submitting.** Open the link yourself and confirm the title, provider, free/paid status, and hours.
3. **Fill in every field.** Name (linked), Provider, Free or Paid, Hours, One-line take, and Who should skip it.
4. **Disclose affiliations.** If you created the course or work for the provider, say so in the PR or issue.
5. **Be honest in "Who should skip it".** Specific guidance helps learners more than praise.
6. **Mark estimates.** If the provider doesn't state hours, write `~X hrs (est.)`.
7. **One course per pull request** keeps reviews quick.

## How to submit a course

1. Fork the repo and create a branch.
2. Add the course to the right level's `README.md`, following the template below.
3. Optionally add it to **New This Month** in the root `README.md`.
4. Open a pull request using the template below in the description.

Prefer not to open a PR? [Open a "Suggest a resource" issue](.github/ISSUE_TEMPLATE/suggest-resource.md) instead.

## Course entry template (copy and paste)

```markdown
### N. [Course Name](COURSE_URL)
- **Provider:** Provider name
- **Free or Paid:** Free | Paid | Free to audit (certificate paid)
- **Hours:** Xh Ym   <!-- or "~X hrs (est.)" if the provider doesn't list hours -->
- **One-line take:** A crisp, opinionated sentence on what makes this course worth taking.
- **Who should skip it:** Specific learners who'd be better served elsewhere.
```

## Pull request description template

```markdown
**Level:** 0X-folder-name
**Action:** Add | Replace | Fix
**If replacing, which course and why:**

**Verification:** I opened the link on YYYY-MM-DD and confirmed title, provider, access, and hours.
**Affiliation disclosure:** None | I created this course | I work for the provider
```

## Monthly updates

The maintainer refreshes the **New This Month** section in the root README each month with notable additions and changes. Merged contributions may be featured there with credit.

## Code of conduct

Be respectful and constructive. Review feedback is about the resource, not the person.
