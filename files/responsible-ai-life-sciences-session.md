# Responsible AI for young life-science researchers — 30 min session outline

---

## Document header

- **Original prompt:** "I am putting together a 30min session for young life sciences researchers on how to make responsible use of AI in their work, particularly when it comes to make research questions, sifting literature and producing code for data analysis and plotting figures. Can you provide some bullet points and URLs of original sources covering the following topics: privacy concerns for Web-based AI tools, tip off a scientific rival, local AI as an alternative, FOMO, peer review of unpublished manuscripts and thesis chapters, understanding source code, reproducible scripts and analyses, error checking, ethical concerns, acceptable policies in scientific journals, requirements by universities for PhD students and plagarism?"
- **LLM model:** `alias-huge` --> `GLM-5.3-Flash-AWQ-W4A16`
- **LLM service/provider:** Blablador (`PI_PROVIDER=blablador`), accessed through the Pi coding agent harness
- **Generated:** 2026-12-10 (UTC)
- **Note:** All URLs point to original sources (official policies, regulators, or primary papers); most were verified live on the date above. Content should be re-checked before reuse, as policies evolve.

---

## 1. Privacy concerns for web-based AI tools (≈3 min)

- Prompts sent to consumer chatbots are cloud data: they can be retained, used for training (unless you opt out), and seen by humans. "Free" AI is paid for with your data.
- Real-world precedent: Samsung engineers pasted source code and internal meeting notes into ChatGPT; the company banned generative AI tools for staff (Bloomberg, 2 May 2023): https://www.bloomberg.com/news/articles/2023-05-02/samsung-bans-chatgpt-and-other-generative-ai-use-by-staff-after-leak
- Regulators treat chatbots as personal-data processing: Italian Garante fined OpenAI €15M and ordered a six-month information campaign (Dec 2024) for training without a legal basis, weak transparency and no age verification: https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/10085432
- EU-level analysis of how GDPR applies to ChatGPT-type services (EDPB ChatGPT Taskforce report, May 2024): https://www.edpb.europa.eu/system/files/documents/2024-05/edpb_20240523_report_chatgpt_taskforce_en.pdf
- Rule of thumb: never paste participant/patient data, unpublished data or anything under NDA into a public AI tool.

## 2. Don't tip off a scientific rival (≈2 min)

- Anything you paste into an external service has left your lab: it may be retained or human-reviewed — you have lost control of a trade secret/your priority claim.
- Risk beyond privacy: patent prior disclosure. Telling a chatbot about an unfiled invention *before* filing may jeopardise novelty/patentability — legally untested, so patent attorneys advise not taking the risk (DLA Piper, "Before you prompt", 2026): https://www.dlapiper.com/insights/publications/2026/04/before-you-prompt-ai-and-the-risk-of-public-prior-disclosure-for-patentable-inventions
- Publishers echo this: check a tool's T&Cs to ensure "unpublished manuscripts stay private and confidential" and that the tool isn't granted training rights (Elsevier GenAI policy, verbatim): https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals
- Practical ladder: anonymise/rename targets → use API/enterprise tiers with no training and short retention → use local AI → keep the crown jewels (novel hypotheses, key negative results, patentable ideas) out entirely.

## 3. Local AI as an alternative (≈3 min)

- Models you run yourself keep data on your machine; several tools support fully offline/air-gapped use:
  - Ollama: https://ollama.com | llama.cpp: https://github.com/ggml-org/llama.cpp | LM Studio: https://lmstudio.ai | GPT4All: https://www.nomic.ai/gpt4all | llamafile (single-file executables): https://github.com/Mozilla-Ollama/llamafile
- Caveats to state honestly: small local models are noticeably weaker at real scientific coding/analysis (see SciCode data below), so privacy gains trade against capability — good for drafting/coding-style tasks, not for subtle statistics.
- Reproducibility bonus: pin the model name + quantisation in your Methods ("local model X vY via Ollama") — journals already require model/tool disclosure when AI is part of the method (Elsevier policy above).
- Local ≠ magic: hallucinations and bias are model-inherent, not cloud-specific.

## 4. FOMO (≈2 min)

- You're not imagining the pressure: Nature's 2026 poll found scientists have "a bad case of AI FOMO" — many feel pushed to adopt tools they distrust: https://www.nature.com/articles/d41586-026-01690-7
- Sober reframe in Nature Careers: "AI FOMO: everyone is mastering AI except me — or are they?": https://www.nature.com/articles/d41586-026-01214-3
- The field has been excited *and* worried since the start (survey of 1,600 researchers, Van Noorden & Perkel, *Nature* 621:672–675, 2023): https://www.nature.com/articles/d41586-023-02980-0
- Message: adopt AI where it demonstrably helps *your* workflow (literature triage, boilerplate code, plotting), verify everything, and ignore the hype cycle. Speed is worthless if the numbers are wrong.

## 5. Peer review of unpublished manuscripts and thesis chapters (≈3 min)

- Confidentiality is the core value of peer review — and it applies to your thesis chapters too. Don't paste them into public chatbots to "get a quick review": you both leak confidential work and receive plausible-sounding but unaccountable feedback.
- Springer Nature's framework: "Delegating peer review to an LLM" is explicitly **not permitted**; manuscripts and review reports "must not be shared with unsecured or public AI systems": https://www.nature.com/nature-portfolio/editorial-policies/ai
- PLOS: submission content "may not be uploaded by handling editors or reviewers to generative AI platforms"; any third-party review support must be declared: https://journals.plos.org/ploscompbiol/s/ethical-publishing-practice (sections "Ethical Peer Review" and "Artificial Intelligence Tools and Technologies")
- ICMJE: authors, editors and reviewers "should be transparent in their use of AI tools at any stage of the editorial process": https://www.icmje.org/recommendations/browse/artificial-intelligence/
- It's happening and it gets caught: sleuths (Guillaume Cabanac et al.) found hidden AI text and fabricated references smuggled into papers and review reports — *Nature* news: https://www.nature.com/articles/d41586-023-02477-w

## 6. Understanding source code (≈3 min)

- Accountability is non-transferable: you must be able to explain and defend every line in your analysis (Springer Nature policy wording above; Elsevier: authors are accountable "for reviewing and verifying the accuracy, completeness and impartiality of all AI-generated output").
- AI coding assistants produce insecure or wrong code at worryingly high rates — in the classic study, ~40% of Copilot-generated programs were vulnerable ("Asleep at the Keyboard?", Pearce et al., IEEE S&P 2022): https://arxiv.org/abs/2108.09293
- On genuine research-grade coding problems curated by scientists across 16 fields, frontier LLMs solved only a few per cent of the main problems (SciCode, NeurIPS 2024): https://arxiv.org/abs/2407.13168
- Working heuristic for the audience: treat generated code as a draft from a fast, overconfident junior colleague. Read it line by line; if you can't explain it, don't run it in your paper.

## 7. Reproducible scripts and analyses (≈3 min)

- Ten Simple Rules for Reproducible Computational Research (Sandve et al., PLoS Comput Biol 2013) — e.g. "for every result, keep track of how it was produced": https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285
- Good enough practices in scientific computing (Wilson et al., PLoS Comput Biol 2017): data organisation, scripts over manual steps, version control, task automation: https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510
- The Turing Way (open handbook, reproducible research + code quality/testing chapters): https://the-turing-way.netlify.app
- Journal-level expectation you can quote: AI-assisted figures/visualisations must come from "reproducible analytical… methods clearly reported in the Methods section" (Elsevier policy URL above).
- Journals now demand this for AI-assisted work: raw data → figure must be one re-runnable pipeline (Git + pinned environment + session info), even if AI wrote half of it — maybe *especially* then.

## 8. Error checking (≈2 min)

- Test your analysis code like software: automated tests, edge cases, rerun-from-scratch checks (CodeRefinery "Automated testing" lesson for scientists): https://coderefinery.github.io/mini-workshop/2/testing/ and https://github.com/coderefinery/testing
- Validate the AI where you know the answer before trusting it where you don't: run it against a toy dataset with a known statistics result, compare against a trusted implementation.
- Watch output *content*, not just code: LLMs fabricate references and facts ("Artificial Hallucinations in ChatGPT", Alkaissi & McFarlane, *Cureus* 2023): https://pmc.ncbi.nlm.nih.gov/articles/PMC9939079/
- Double-check at the seams: unit labels, n's, group sizes, multiple-testing corrections, axis scaling in figures — these are where AI-assisted analyses silently break.

## 9. Ethical concerns (≈2 min)

- AI cannot be an author and cannot take responsibility: COPE position statement "Authorship and AI tools": https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools ; also *Nature* news on the authorship debate: https://www.nature.com/articles/d41586-023-00107-z
- Health/life-science-specific ethics: WHO "Ethics and governance of AI for health" (6 principles, 2021): https://www.who.int/publications/i/item/9789240029200 and WHO guidance on large multi-modal models (2024): https://www.who.int/publications/i/item/9789240084759
- Law is tightening: EU AI Act (Regulation (EU) 2024/1689) adds transparency obligations for AI-generated content: https://eur-lex.europa.eu/eli/reg/2024/1689
- Equity angle: AI "detectors" disproportionately flag non-native English writers (Liang et al., *PNAS Nexus* 2023): https://doi.org/10.1093/pnasnexus/pgad254

## 10. Acceptable policies in scientific journals (≈3 min)

- Nature Portfolio — full risk-assessment framework (Green/Amber/Red), disclosure expectations, reviewers must not upload manuscripts to public AI: https://www.nature.com/nature-portfolio/editorial-policies/ai
- Elsevier — declaration template ("During the preparation of this work the author(s) used [tool] in order to [reason]…"), when AI use must go in Methods, strict image rules: https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals
- Science/AAAS — "ChatGPT is fun, but not an author" (Thorp, *Science* 379:313, 2023); AI text cannot figure in the Work: https://www.science.org/doi/10.1126/science.adg7879 ; editorial policies: https://www.science.org/content/page/science-journals-editorial-policies
- PLOS — AI tools and technologies policy within Ethical Publishing Practice: https://journals.plos.org/ploscompbiol/s/ethical-publishing-practice
- ICMJE (baseline for medical journals) — mandatory AI-use disclosure at submission: https://www.icmje.org/recommendations/browse/artificial-intelligence/
- Take-home: **rules differ by journal — check the author instructions of your target journal before you submit, and disclose by default.**

## 11. University requirements for PhD students (≈2 min)

- Most universities now require an explicit AI declaration in the thesis and keep full responsibility with the candidate. Live examples:
  - King's College London — guidance for doctoral students, supervisors *and examiners* on GenAI in thesis writing: https://www.kcl.ac.uk/about/strategy/learning-and-teaching/ai-guidance/doctoral-assessment
  - UCL — transparency on authorship and generative AI in doctoral research: https://www.ucl.ac.uk/study/doctoral-school/regulations/essential-procedures-and-policies/transparency-authorship-and-generative-ai-doctoral-research
  - Bangor — must declare GenAI use on the Thesis Declaration form and take full responsibility: https://www.bangor.ac.uk/doctoral-academy/guidance-on-the-responsible-use-of-generative-artificial-intelligence-in
  - Univ. of Auckland — mandatory "Declaration of GenAI Use" at confirmation and thesis submission: https://www.auckland.ac.nz/en/about-us/about-the-university/policy-hub/research-innovation/doctoral-study/undertaking-research/generative-artificial-intelligence-in-doctoral-research-guidelines.html
  - Open University — position statement for supervisors, researchers and examiners: https://university.open.ac.uk/students/research/services/position-statement-and-guidance-generative-ai-and-doctoral-education
- Exam logic to convey: if it's in your thesis, you must be able to defend it at the viva — including AI-assisted code and plots.

## 12. Plagiarism (≈2 min)

- Definition anchor: research misconduct = "fabrication, falsification, or plagiarism…" (US ORI): https://ori.hhs.gov/definition-research-misconduct ; legal definition 42 CFR 93.234 ("does not include honest error"): https://www.ecfr.gov/current/title-42/chapter-I/subchapter-H/part-93/subpart-B/section-93.234
- Passing off AI-written text as your own is a new grey zone — Thorp calls it "plagiarized from ChatGPT"; journals handle it via mandatory disclosure rather than authorship rules (links in §9–10).
- Don't trust (or fear) AI-text detectors: false positives and documented bias against non-native English writers (Liang et al., link in §9). Vanderbilt University disabled Turnitin's AI detector for these reasons: https://www.vanderbilt.edu/brightspace/2023/08/16/guidance-on-ai-detection-and-why-were-disabling-turnitins-ai-detector/
- The safe habit: keep AI prompts/outputs as lab-record trail, declare use, and attribute *sources* properly — a hallucinated citation is a fabricated reference, which is itself misconduct territory.

---

## Suggested pacing

- §1–4 (10 min): "before you type anything"
- §5–8 (12 min): "core work"
- §9–12 (8 min): "rules and consequences"
- Remaining time: questions
