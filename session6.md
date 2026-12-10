# Session 6: Responsible use of generative AI in your research

- [Intro](#intro)
- [1 Privacy (what can I safely paste)](#1-privacy-what-can-i-safely-paste)
  * [HOWTO set up Copilot basic (CSIC)](#howto-set-up-copilot-basic-csic)
  * [HOWTO set up iThenticate (CSIC)](#howto-set-up-ithenticate-csic)
  * [HOWTO run open AI models (advanced)](#howto-run-open-ai-models-advanced)
  * [Quiz (1)](#quiz-1)
  
- [2 Ethics (how do I verify what comes back)](#2-ethics-how-do-i-verify-what-comes-back)
  * [Generative AI in scientific writing and project design and execution](#generative-ai-in-scientific-writing-and-project-design-and-execution)
  * [Quiz (2)](#quiz-2)

- [3 Transparency and reproducibility (what do I have to declare)](#3-transparency-and-reproducibility-what-do-i-have-to-declare)
  * [Quiz (3)](#quiz-3)

## Intro

If I submit this [prompt](https://claude.ai/share/d7f15bca-f9db-41fd-9288-c1c2f2125f4f) to Claude Sonnet 5.5:

>"I am putting together a 30min session for young life sciences researchers on how to make responsible use of AI in their work, particularly when it comes to make research questions, sifting literature and producing code for data analysis and plotting figures. Can you provide some bullet points and URLs of original sources covering the following topics: privacy concerns for Web-based AI tools, tip off a scientific rival, local AI as an alternative, FOMO, peer review of unpublished manuscripts and thesis chapters, understanding source code, reproducible scripts and analyses, error checking, ethical concerns, acceptable policies in scientific journals, requirements by universities for Phd students and plagarism?"

You can see it explicitly lists the key ideas I want to cover, I am disclosing both the prompt and the session URL
and in exchange I get a pretty long document that ends with a recommendation:

```For a 30-minute slot, I’d structure it around three questions: what can I safely paste, how do I verify what comes back, and what do I have to declare.```

In the next sections we will revisit these points and the main concerns, with some practical tips and solutions. 

<!--[See slides: [responsibleAIresearch.pdf](./files/responsibleAIresearch.pdf)]-->

## 1 Privacy (what can I safely paste)

Recently (2026) some public administrations and companies have been concerned with employees exposing 
**private data and secrets** to generative AI models, see for instance[^1]:

![Privacy concerns for Web-based ChatGPT and Claude](/pics/publicEmployeesSweden2026.jpg)

In science, some fear a careless user might tip off a scientific rival[^2]:

![Could your chatbot tip off a scientific rival](/pics/10152026_news_trainingdatamining_pullingdata_online_turquoise.png)

**Solution1:** Use a generative AI provider that keeps your data private and does not train on them. 
For instance, CSIC has an institutional license to Copilot basic [^3].

**Solution2:** Similarly, use institutional plagiarism-detection software before submissions.

**Solution3 (advanced):** Don't use real data in your prompts/agents, instead use fake/public data. 
Export any produced code and run it locally with your own data.

**Solution4 (advanced):** Use trusted local AI models, as opposed to Web-based ones; 
some companies are embracing them and saving money[^4]. 
Note that some reckon that open models are currently **1yr behind** frontier, commercial ones[^5].

### [HOWTO] set up Copilot basic (CSIC)

If you are CSIC staff follow the steps at <https://wiki-ibe.csic.es/es/Informatica/copilot>

### [HOWTO] set up iThenticate (CSIC)

CSIC staff can register at https://intranet.csic.es/solicitud-usuario-bdatos 

### [HOWTO] run open AI models (advanced)

* **CientIA** offers generative AI models running on internal hardware with no cost to institutional CSIC users [^6]. 
Registration and documentation are available at https://console.llm.iiia.es . 
Supported models have an Open-AI compatible API and there are instructions to connect to coding tools such as 
Open Code (recomended), Claude Code, Codex or GitHub Copilot. 
We have also connected them successfully to agent pi. 
There is also a support group at https://saco.csic.es/call/c6hdd8f7

* **Blablador** from Forschungszentrum Jülich offers larger models and also some bioinformatics-specific: 
https://sdlaml.pages.jsc.fz-juelich.de/ai/guides/blablador_api_access . 
There is a tutorial at https://saco.csic.es/s/RaQYmjgEnwNGXtS (in Spanish).
As an example, my colleague Miguel Sevilla re-used the prompt in the Intro with the 
[GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) model at blablador and 
obtained the high-quality content you can inspect [here](](./files/responsible-ai-life-sciences-session.md).

### Quiz (1)

Q1. While completing a work-related task at home:

```
[ ] A: I don't need to worry about privacy because I am not at work
[ ] B: It is safe to paste my code/thesis in Claude
[ ] C: I can paste private data in a properly-licensed Web-based AI tool
```

Q2. In my research projects:

```
[ ] A: I get to decide where privacy is important
[ ] B: I must consider privacy issues and follow institutional guidelines
[ ] C: I can assume the data I got from a collaborator is safe to paste in a Web-based AI tool
```

## 2 Ethics (how do I verify what comes back)

Probably the most important sentence of this document would be: 

> Check everything you get from generative AI; use your expert judgement and AI/agents for that

IA is changing the way we do research. From the reactive phase in the early ChatGPT days, 
we are now in a phase where we are learning to integrate AI tools to support our work
and survive the fear of missing out of the AI revolution [^7]:

![TurnItIn](/pics/reactive-integration.png)

More than ever our role is to verify and validate the outputs in our projects.
For instance, in bioinformatics we are now spending less time writing code and more time 
doing validation and benchmarks; the work is shifting from coding to verifying while 
ensuring reproducibility [^8][^9]:

![Bioinformatics after AI](/pics/beforeAfter.png)

In fact this predates the arrival of AI to mainstream bioinformatics. 
For over a decade in our institute we have been outsourcing DNA sequencing experiments to external companies.
These companies usually provide customers with 
 * the raw data files
 * a very attractive report with all kinds of plots and tables
 
In our experience, mostly in RNA-seq experiments, the report will look very professional but 
will generally contain significant errors that are only discovered upon partial re-analysis.
The last issue that comes to my mind is an example where all genes with multiple isoforms had null expression values,
but otherwise the plots had the right shapes, the right sample names, and plausible numbers.

In other words, these reports were black boxes that we had to verify ourselves.
It is the same with AI: you have to check everything it produces, 
and you have to, to some extent, understand the code and plots it generates.

I said "to some extent" because not even bioinformaticians check every line of code [^5]:

![Do you check source code?](/pics/photo_2026-11-26_10-32-51.jpg)

**Solution4:** Use your domain knowledge to check code produced by AI. For instance, 
if you ask for code to convert a GFF file to BED format, check that the produced genomic 
coordinates are 0-based [^10]. See also **Solution2**.

**Solution5:** Instead of asking for a ready made figure, use your prompt to list the required steps and 
the source code in your preferred language (R, python, etc) to produce the figure out of your own data file. 
This can also be done for diagrams based on your own sketches [^11].
This ensures reproducibility and allow you to customize and own your figures.

**Solution6:** For each project, create a (shared) folder where each analysis, table, figure and draft is stored, 
with a clear mapping from each object to the data and script that produces it.

### Generative AI in scientific writing and project design and execution

However, the most popular use of generative AI in research is probably to help during the edition of scientific texts 
and, more recently, to help researchers design and run end-to-end projects by distillation of the literature 
and job orchestration with agents [^12][^13]:

<img src="/pics/paperOrchestra.jpg" alt="PaperOrchestra" width="700"/>

While this is very promising, it is also a source of ethical concerns.
The more we rely on AI to produce scientific content, the more we have to invest in checking and verifying it, 
otherwise we would be producing AI slop [^14]. 
Writing code, papers and designing experiments might be easy; 
ideas, error correction and validation by humans in the loop remain **expensive**.

Reviewers, journals, publishers and societies are adapting to the revolution and 
now have policies in place for the use of generative AI in research [^15] [^16] [^17], 
which I guess will change over time: 

> The common ground: grammar checks need no declaration, AI cannot be an author, authors stay fully responsible, and AI must never create or alter experimental data or images.

<img src="/pics/disclosingPapers.jpeg" alt="journal AI policies" width="700"/>

<img src="/pics/1795088332367.jpeg" alt="Use of LLMs in peer review" width="300"/>

**Solution7:** Always check the references (authors, names, URLs) of papers/resources in response to your prompts.
You can also ask the AI to provide a list of references and then check them with Google Scholar. 
You can also prompt it to produce a python script to check the URLs/DOIs of the references it provides.

**Solution8:** When writing and submitting a manuscript/thesis check and comply with the AI policies of 
your target journal/university. See an example
[here](https://www.exeter.ac.uk/about/strategies/enabling-ai/ai-for-researchers).

**Solution9:** Be the first critic of your own work [^18]. Use AI to check your work.
The more complex the project, the more AI tokens and power will be consumed, and testing should scale proportionally.
Allocate enough time to read the output; apparently we can't read more than 200-500 lines of code per hour.
AI models often ignore explicit requests and take shortcuts, so you have to check everything they do.

**Solution10 (advanced):** When orchestrating AI agents to develop complex computational biology protocols
review frameworks such as https://autoresearch.lol or https://doi.org/10.1093/bioadv/vbag357 to adopt 
approaches ensuring than text, code and experiments are validated properly.

### [HOWTO] make infograms from a collection of public documents

A powerfull way of summarizing and visualizing information with help from generative AI are infograms.
An easy way to do this is to use Gemini notebook tool at https://notebook.google.com, 
where you can upload a collection of documents/sources in a Drive (not recommended if private) 
or simply paste URLs or citations, that you then use in your prompt to generate an infogram of the content.
You can see an example [here](https://notebook.google.com/notebook/dfbeef16-cc43-4286-8b14-fed074bc1e8b) (in Spanish),
where the source was CSIC's AI decalogue [^19] [^20].
The main limitation is that you don't have fine control of the graphical layout, and that they all look similar:

<img src="/pics/decalogoAI.png" alt="decalogo IA CSIC" width="700"/>

### Quiz (2)

Q3. When using generative AI in my research:

```
[ ] A: I can't trust the accuracy of the output of prompts; domain knowledge is required to check it
[ ] B: I can safely research unknown topics
[ ] C: AI can replace my expert judgement
```

Q4. AI can help you write code like a pro,

```
[ ] A: I don't need to understand the programming language
[ ] B: to make reproducible figures and plots that I can tune
[ ] C: checking the produced code is optional, not mandatory  
```

Q5. When writing a manuscript or thesis with AI assistance:

```
[ ] A: I should check, correct and read the references I cite
[ ] B: I must make sure compliance with the AI policies of my journal/university
[ ] C: A and B are correct  
```

Q6. When using AI in a science project:

```
[ ] A: I can blame the AI if an error goes unnoticed in published work
[ ] B: It is the responsibility of the people involved to check and correct any AI output
[ ] C: AI cannot be used to check and correct its own output
```

## 3 Transparency and reproducibility (what do I have to declare)

Everyone if trying to adapt to the AI revolution and institutions and publishers are 
publishing guidelines and recommendations for researchers, usually at a lower pace than
the AI revolution itself [^19] [^21] [^22] [^23]:

> Five years into the modern AI era, the phrase "responsible AI use" is in every funder policy, every publisher policy, every institutional policy, and every competency framework. The phrase is not in serious dispute. Its operational meaning is.

My own take is summarized in the following points:

* You are responsible for your science
* AI may support, but cannot replace, scholarly judgement
* Keep learning and adopting generative AI tools to maximise their benefits on your work
* Transparent declaration of AI builds trust and confidence
* Understand and mitigate sources of AI bias: sampling, historical ... [^24]
* Make sure confidential data and contents are protected

**Solution11:** Export and record URLs, as well as any code, of sessions with Web AI tools 
so that you can trace back your reasoning and relevant sources, and reproduce analyses.

**Solution12:** When using AI in your code explicitly mention that in commits/comments (see also **Solution9**).

**Solution13:** When sharing a draft or discussing edits with colleagues/supervisors, explicitly disclose AI. 
For instance, add a line such as "Claude was used for line editing and the literature search; the framing and analysis are mine".
Some supervisors ask students to add to any polished draft an half-page memo in your own words, not edited by AI, 
responding to three questions: what you believe the main finding is, what are you least sure about, 
and where you disagree with other views, including the supervisor's [^25]. 

### Quiz (3)

Q7. Using generative AI at university or for research:

```
[ ] A: It's not fair play and it is not approved by professors nor investigators
[ ] B: It's almost mandatory now but you must disclose and document it properly  
[ ] C: It's like Google search; you do it every day but don't mention it in your reports
```


## References 

[^1]: Benton J (2026) Swedish government blocks ChatGPT and Claude. Here’s why. Euronews, https://www.euronews.com/2026/10/26/swedish-government-blocks-chatgpt-and-claude-heres-why

[^2]: Howarth T (2026) Could your chatbot tip off a scientific rival? It’s possible, researchers say. Science, https://doi.org/10.1126/science.zsukjxp

[^3]: Microsoft (2026) Protección de datos de empresa en Microsoft Copilot y Microsoft Copilot Chat. https://learn.microsoft.com/es-es/copilot/plan/enterprise-data-protection

[^4]: Mann T (2026) British fintech Revolut slashes AI coding costs 10x by cutting out Claude and going self-hosted. The Register, https://www.theregister.com/ai-and-ml/2026/11/03/british-fintech-revolut-slashes-ai-coding-costs-10x-by-cutting-out-claude-and-going-self-hosted/5307345

[^5]: Contreras-Moreira B (2026) Notas del II Congreso de la SEBiBC, https://bioinfoperl.blogspot.com/2026/11/notas-ii-congreso-sebibc.html

[^6]: Cerquides J (2026) Herramientas de IA para la Ciencia en el CSIC. Digital.CSIC, http://doi.org/10.20350/DIGITALCSIC/29019

[^7]: TurnItIn (2026) How can AI be used in education? https://www.turnitin.com/resources/topics/ai-in-education

[^8]: Boddapati A (2026) The Bioinformatician, Before and After AI. Medium, https://medium.com/@arunbodd/the-bioinformatician-before-and-after-ai-01fa91bdcda2

[^9]: Meknas A (2026) Unpopular bioinformatics take: your logs are now worth more than your code. LinkedIn, https://www.linkedin.com/posts/abdallah-meknas_unpopular-bioinformatics-take-your-logs-share-7523787284060659712-5OVg

[^10]: Shivhare A (2026) GFF3 vs. GTF vs. BED: Genome Annotation Formats Explained Simply. Purna, https://purna.ai/blog/gff3-vs-gtf-vs-bed-genome-annotation-formats/

[^11]: Aydemir E (2026) From sketch to publication-ready flowchart: how AI tools can bridge the gap. Nature, https://doi.org/10.1038/d41586-026-03513-1

[^12]: Gu X, Krenn M (2026) Generating interesting scientific ideas using knowledge graphs and LLMs: Evaluations with 100 research group leaders, PNAS 123(46):e2611349123, https://doi.org/10.1073/pnas.2611349123 

[^13]: Song Y, Song Y, Pfister T, Yoon J (2026) PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing. In: Proceedings of the 2026 Conference on Machine Learning and Artificial Intelligence, https://proceedings.colm.cc/paper_files/paper/2026/file/6546d4ab1e224ea9625c7c42ad25d6c8-Paper-Conference.pdf

[^14]: Nemeroff A (2025) What is AI slop? A technologist explains this new and largely unwelcome form of online content. The Conversation, https://doi.org/10.64628/AAI.vg5aacrmc

[^15]: Grasso S (2026) Generative AI policies for journals: Elsevier vs Wiley vs SAGE. LinkedIn, https://www.linkedin.com/posts/grassosalvatore_researchintegrity-academicpublishing-generativeai-share-7533807598131679232-un4l

[^16]: Akbashev A (2026) The era of AI-written, AI-peer-reviewed papers. LinkedIn, https://www.linkedin.com/posts/andrew-akbashev_the-era-of-ai-written-ai-peerreviewed-papers-share-7529146177976508416-eApw

[^17]: International Society for Computational Biology (2025) Acceptable Use of Large Language Models Policy, https://www.iscb.org/about-iscb/policy-statements-bylaws-and-legal-documents/acceptable-use-of-large-language-models-policy

[^18]: Montoliu L (2026) ¡No todo es posible en la ciencia! El papel fundamental de la ética en la investigación, https://www.youtube.com/watch?v=6XYAhOSC6D0&t=3183s

[^19]: CSIC (2026) Decálogo IA. https://www.csic.es/es/decalogo-ia

[^20]: Plaza Navas MA (2026) La Inteligencia Artificial en el CSIC: Decálogo y Estrategia, dos documentos para una ciencia responsable. Enredadera: revista de la Red de Bibliotecas y Archivos del CSIC 43:21-25, https://doi.org/10.20350/digitalCSIC/18528

[^21]: Zyphur MJ (2026) Responsible AI in Academic Research: A Competency Framework for Research Training. Instats Policy Series. https://doi.org/10.61700/t31oy23grr

[^22]: Directorate-General for Research and Innovation (2026) Living guidelines on the responsible use of generative AI in research. https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en?filename=ec_rtd_ai-guidelines.pdf

[^23]: SprigerNature (2026) AI guidance for researchers, editors and reviewers. https://group.springernature.com/gp/group/ai/ai-guidance-for-researchers-editors-reviewers

[^24]: Denis (2026) Responsible AI in Research: A Practical Guide for Researchers and Academic Institutions, https://ai4redu.com/responsible-ai-in-research-practical-guide

[^25]: Eesley C (2026) Advising PhD Students When Everyone Uses AI. https://open.substack.com/pub/ceesley/p/advising-phd-students-when-everyone

