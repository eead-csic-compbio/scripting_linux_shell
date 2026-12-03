# Appendix: responsible use of generative AI in your research

- [1 Privacy (what can I safely paste)](#1privacy-what-can-i-safely-paste)
    * [HOWTO set up your own Copilot basic account](#howto-set-up-your-own-copilot-basic-account)
    * [HOWTO run open AI models (advanced)](#howto-run-open-ai-models-advanced)
    * [Quiz](#quiz)
- [2 Ethics (how do I verify what comes back)](#2ethics-how-do-i-verify-what-comes-back)
- [3 Transparency and reproducibility (what do I have to declare)](#3transparency-what-do-i-have-to-declare)

If I submit this [prompt](https://claude.ai/share/d7f15bca-f9db-41fd-9288-c1c2f2125f4f) to Claude Sonnet 5.5:

>"I am putting together a 30min session for young life sciences researchers on how to make responsible use of AI in their work, particularly when it comes to make research questions, sifting literature and producing code for data analysis and plotting figures. Can you provide some bullet points and URLs of original sources covering the following topics: privacy concerns for Web-based AI tools, tip off a scientific rival, local AI as an alternative, FOMO, peer review of unpublished manuscripts and thesis chapters, understanding source code, reproducible scripts and analyses, error checking, ethical concerns, acceptable policies in scientific journals, requirements by universities for Phd students and plagarism?"

You can see it explicitly lists the key ideas I want to cover, I am disclosing both the prompt and the session URL
and in exchange I get a pretty long document that ends with a recommendation:

```For a 30-minute slot, I’d structure it around three questions: what can I safely paste, how do I verify what comes back, and what do I have to declare.```

In the next sections we will revisit these points and the main concerns, with some practical tips and solutions. 

## 1 Privacy (what can I safely paste)

Recently (2026) some public administrations and companies have been concerned with employees exposing 
**private data and secrets** to generative AI models, see for instance[^1]:

![Privacy concerns for Web-based ChatGPT and Claude](/pics/publicEmployeesSweden2026.jpg)

In science, some fear a careless user might tip off a scientific rival[^2]:

![Could your chatbot tip off a scientific rival](/pics/10152026_news_trainingdatamining_pullingdata_online_turquoise.png)

**Solution1:** Use a generative AI provider that keeps your data private and does not train on them. 
For instance, CSIC has an institutional license to Copilot basic [^3].

**Solution2 (advanced):** Don't use real data in your prompts/agents, instead use fake/public data. 
Export any produced code and run it locally with your own data.

**Solution3 (advanced):** Use trusted local AI models, as opposed to Web-based ones; 
some companies are embracing them and saving money[^4]. 
Note that some reckon that open models are currently **1yr behind** frontier, commercial ones[^5].

### [HOWTO] set up your own Copilot basic account

If you are CSIC staff follow the steps at <https://wiki-ibe.csic.es/es/Informatica/copilot>

### [HOWTO] run open AI models (advanced)

* **CientIA** offers generative AI models running on internal hardware with no cost to institutional CSIC users [^6]. 
Registration and documentation are available at https://console.llm.iiia.es . 
Supported models have an Open-AI compatible API and there are instructions to connect to coding tools such as 
Open Code (recomended), Claude Code, Codex or GitHub Copilot. 
We have also connected them successfully to agent pi. 
There is also a support group at https://saco.csic.es/call/c6hdd8f7

* **Blablador** from Forschungszentrum Jülich offers larger models and also some bioinformatics-specific one: 
https://sdlaml.pages.jsc.fz-juelich.de/ai/guides/blablador_api_access . 
There is a tutorial in Spanish at https://saco.csic.es/s/RaQYmjgEnwNGXtS?dir=/&editing=false&openfile=true

### Quiz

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

<!--
peer review of unpublished manuscripts and thesis chapters, 
understanding source code, 
reproducible scripts and analyses, 
error checking, 
acceptable policies in scientific journals, 
requirements by universities for Phd students and plagarism?"
-->

Probably the most important sentence I have for you is: 

> Check everything you get from a generative AI; use your judgement and AI/agents for that

IA is changing the way we do research. From the reactive phase in the early ChatGPT days, 
we are now in a phase where we are learning to integrate AI tools to support our work
and survive the FOMO (fear of missing out) of the AI revolution [^7]:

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

![Do you check soure code?](/pics/photo_2026-11-26_10-32-51.jpg)

**Solution4:** Use your domain knowledge to check code produced by AI. For instance, 
if you ask for code to convert a GFF file to BED format, check that the produced genomic 
coordinates are 0-based [^10]. See also **Solution2**.

**Solution5:** Always check the references (authors, names, URLs) of papers/resources in response to your prompts.

**Solution6:** Instead of asking for a ready made figure, use your prompt to list the required steps and 
the source code in your preferred language (R, python, etc) to produce the figure out of your own data file. 
This can also be done for diagrams based on your own sketches [^11].
This ensures reproducibility and allow you to customize and own your figures.









Como vamos a formar a las siguientes generaciones?
https://youtu.be/6XYAhOSC6D0?si=O-GLLMdL3oKYrcOh&t=3183

https://www.vktr.com/digital-workplace/my-phd-took-years-now-ai-can-do-parts-of-my-job-in-hours/
![AI in research](/pics/AI-in-Scientific-Research.png)

https://bioinfoperl.blogspot.com/2025/04/uso-aceptable-modelos-lenguaje-llm-iscb.html

https://lnkd.in/p/eyRP2VHV

### Peer review

https://www.linkedin.com/posts/andrew-akbashev_the-era-of-ai-written-ai-peerreviewed-papers-share-7529146177976508416-eApw
![Use of LLMs in peer review](/pics/1795088332367.jpeg)



Recommendations for researchers:

1. Understand that you remain ultimately responsible for scientific output.
2. Use generative AI transparently.
3. Pay particular attention to issues related to privacy, confidentiality and intellectual property rights when sharing sensitive or protected information with AI tools.
4. Respect applicable national, EU and international legislation. In particular, the output produced by generative AI can be especially sensitive in relation to the protection of intellectual property rights and personal data.
5. Continuously learn how to use generative AI tools properly to maximise their benefits, including by undertaking training.
6. Assess critically any potential use of generative AI when evaluating funding proposals or undertaking peer review of research outputs. 

 
Human accountability is non‑transferable: Accountability for scholarly content, evaluation, and editorial decisions cannot be delegated to AI systems. 
AI may support, but must not replace, scholarly judgement: AI can assist clarity, efficiency, and exploration, but must not determine conclusions, evaluations, or decisions. 
Transparency creates trust and confidence: Transparent declaration of AI builds trust and confidence, and removes ambiguity about how AI might have been used. 
Confidentiality and data protection are mandatory: Manuscripts, peer review reports, and sensitive data must not be shared with unsecured or public AI systems, always in compliance with the applicable local laws. 


### Research questions and and writing

https://doi.org/10.1073/pnas.2611349123
![SCIMUSE: generating interesting scientific ideas using knowledge graphs and LLMs](/pics/pnas.2611349123fig01.jpg)

https://www.linkedin.com/posts/charlywargnier_google-just-automated-research-papers-share-7527402522781614080-vEwJ
![PaperOrchestra](/pics/paperOrchestra.jpg)



## 3 Transparency and reproducibility (what do I have to declare)


Save the code
Web-based -> record URLs of all Web session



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

<!--
[^8]: Akbashev A (2026) The era of AI-written, AI-peer-reviewed papers. https://www.linkedin.com/posts/andrew-akbashev_the-era-of-ai-written-ai-peerreviewed-papers-share-7529146177976508416-eApw

Puche RJ (2026) IA removed the easy parts of bioinfo. LinkedIn, https://www.linkedin.com/posts/rafael-j-puche-q-61a6162b_bioinformaertica-inteligenciaartificial-genaejmica-share-7521042384009367552-vsR3/


[^1] CSIC (2026) Decálogo IA. https://www.csic.es/es/decalogo-ia

[^2] Plaza Navas MAnge (2026) La Inteligencia Artificial en el CSIC: Decálogo y Estrategia, dos documentos para una ciencia responsable. Enredadera: revista de la Red de Bibliotecas y Archivos del CSIC 43:21-25, https://doi.org/10.20350/digitalCSIC/18528

[^3] Zyphur MJ (2026) Responsible AI in Academic Research: A Competency Framework for Research Training. Instats Policy Series. https://doi.org/10.61700/t31oy23grr

[^4] SprigerNature (2026) AI guidance for researchers, editors and reviewers. https://group.springernature.com/gp/group/ai/ai-guidance-for-researchers-editors-reviewers

[^5] Directorate-General for Research and Innovation (2026) Living guidelines on the responsible use of generative AI in research. https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en?filename=ec_rtd_ai-guidelines.pdf


https://adia.udl.cat/ca/com-fer-anar-la-ia/professorat/normativa/

https://www.exeter.ac.uk/about/strategies/enabling-ai/ai-for-researchers/
-->



<!--
https://www.xataka.com/servicios/modo-ia-no-genera-trafico-para-nosotros-para-nadie-ceo-reddit-dice-adios-a-web-abierta
https://butlerscientifics.com/blog/paradoja-abundancia-intelectual-inteligencia-artificial
https://laadministracionaldia.inap.es/noticia.asp?id=1521047

https://doi.org/10.1038/d41586-023-02980-0
![Positive impacts AI](/pics/positivesAI.png)
![Negative impacts AI](/pics/negativesAI.png)


-->
