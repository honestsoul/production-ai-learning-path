# Level 8: Get Hired

> **Portfolio projects and how to show enterprise work you can't share publicly.**

Hiring managers for production AI roles want evidence that you can ship systems that are evaluated, governed, and observable, not just demos. If your best work is covered by an NDA or company confidentiality rules, you can still show it, as long as you describe the problem, your decisions, and the outcomes without revealing anything confidential.

**Prerequisites:** Projects from Levels 1–7. They become your portfolio.
**Done when:** you have a public portfolio with 2–3 polished projects, at least one NDA-safe case study of enterprise work, and interview stories that explain your trade-offs.

[← Level 7: Deploy and Observe](../07-deploy-and-observe/) · [Back to the roadmap](../README.md)

---

## Curated courses

### 1. [The Engineering Student's Guide to Effective Technical Communication](https://ocw.mit.edu/courses/res-16-9960-the-engineering-students-guide-to-effective-technical-communication-spring-2026/)
- **Provider:** MIT OpenCourseWare (MIT AeroAstro Communication Lab)
- **Free or Paid:** Free
- **Hours:** ~2 hrs (est.; short workshop videos plus activities. For portfolios, focus on *Websites and Portfolios*, *Resumes and CVs*, and *Effective Presentations*)
- **One-line take:** Strong, practical guidance on presenting technical work clearly, including dedicated sessions on portfolios and resumes, which is the skill behind every good project README and case study.
- **Who should skip it:** People confident in their technical writing. It's aimed at engineering students, though the portfolio and presentation advice applies broadly.

### 2. [Communicate Effectively on GitHub Using Markdown](https://learn.microsoft.com/en-us/training/modules/communicate-using-markdown/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 1h 6m
- **One-line take:** A hands-on GitHub Skills exercise in Markdown. Your README is usually the first thing a reviewer reads, so clear structure and formatting pay off directly.
- **Who should skip it:** Anyone who already writes polished READMEs with tables, diagrams, and clear setup steps.

### 3. [Create and Host Web Sites by Using GitHub Pages](https://learn.microsoft.com/en-us/training/modules/create-host-web-sites-github-pages/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 1h 12m
- **One-line take:** The quickest free way to publish a portfolio site from a GitHub repo, which gives recruiters one link to everything you've built.
- **Who should skip it:** People who already have a portfolio site, or who prefer to present projects through well-written GitHub repos alone.

### 4. [Enhance Your LinkedIn Profile with Microsoft Copilot and Ace Your Interview](https://learn.microsoft.com/en-us/training/modules/enhance-linkedin-profile-with-copilot-ace-your-interview/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 1h 19m
- **One-line take:** Covers the profile headline, summary, and experience sections, plus interview preparation, which matters because recruiters often check your profile before your repos.
- **Who should skip it:** Experienced candidates with a strong, current profile and recent interview experience.

### 5. [Prepare and Practice for Interviews with AI](https://www.coursera.org/learn/google-prepare-and-practice-for-interviews-with-ai)
- **Provider:** Google Career Certificates (on Coursera)
- **Free or Paid:** Free to audit (Coursera offers a "Full Course, No Certificate" option on eligible courses; check the enrollment options)
- **Hours:** 2h
- **One-line take:** A short, structured way to practice interview answers and get feedback using AI, which helps you rehearse explaining projects and trade-offs out loud.
- **Who should skip it:** Candidates who've recently interviewed successfully for similar roles.

---

## Showing enterprise work you can't share publicly

If your most impressive work is under NDA, don't share code, screenshots, data, or internal names. Share the **thinking**:

1. **Check the rules first.** Read your NDA, employment agreement, and company policy on public speaking and portfolios. If unsure, ask your manager or legal team. When in doubt, leave it out.
2. **Abstract the domain.** Replace specifics with categories: "a global bank" instead of the company name, "customer support tickets" instead of an internal system name.
3. **Describe the problem and constraints,** such as regulatory requirements, latency budgets, scale, or legacy systems, without revealing confidential numbers. Use ranges or relative improvements ("cut review time by roughly half") and only if those figures aren't confidential.
4. **Focus on your decisions and trade-offs:** why you chose retrieval over fine-tuning, how you designed guardrails, how you evaluated quality. This is what interviewers are assessing.
5. **Use public analogues.** Rebuild a simplified, sanitized version with public or synthetic data as a portfolio project, and link to it.
6. **Never share:** source code, architecture diagrams from internal documents, customer names, unreleased product details, credentials, or internal metrics marked confidential.

➡️ Use the **[NDA-Safe Enterprise Case Study Template](./enterprise-case-study-template.md)** to write yours.

---

## Hands-on project: Production AI Portfolio + NDA-Safe Case Study

**Problem statement:** You've built projects across this path, but a hiring manager will spend only a few minutes on your work. Package your best projects into a portfolio that shows production thinking, and write one case study about enterprise work you can't share directly.

**Suggested stack:** GitHub repositories, GitHub Pages (or another static site host), Markdown, and an optional 2–3 minute demo video or GIF per project.

**Deliverables:**
- **Portfolio hub:** a GitHub profile README or GitHub Pages site listing 2–3 featured projects, each with a one-line problem statement and links to the repo and demo.
- **Polished project repos** (choose from Levels 3–7; Level 6 is strongly recommended) where each README includes: the problem, architecture diagram, key design decisions, eval results, guardrails, cost and latency numbers, limitations, and how to run it.
- **One NDA-safe enterprise case study** written with the template, reviewed against the "never share" list.
- **Three interview stories** in STAR format (Situation, Task, Action, Result), e.g. a quality regression you caught with evals, a guardrail decision, and a cost or latency trade-off.
- **Updated LinkedIn profile** headline and featured section linking to the portfolio.

**Done when:**
- [ ] Someone unfamiliar with your work can understand each featured project in under 2 minutes from its README.
- [ ] Every featured repo runs from a fresh clone using its README.
- [ ] A colleague who knows your enterprise work confirms the case study reveals nothing confidential.
- [ ] You can deliver each interview story in under 3 minutes.
