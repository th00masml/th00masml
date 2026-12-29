<picture><source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg"><img src="assets/header-dark.svg" width="836" alt="Bartłomiej Nawara, PhD. I fix LLM systems that are slow or give wrong answers."></picture>

I'm Bartek. I build LLM systems for companies, and most of my time
goes into finding out where they're wrong.

Ten years in commercial ML. Banking first, NLP on financial
documents back when BERT was new. Then consulting, close to thirty
client projects. These days it's agents and text-to-SQL on AWS for
a manufacturer.

<a href="https://github.com/th00masml/agent-reliability-guards"><picture><source media="(prefers-color-scheme: light)" srcset="assets/agent-reliability-guards-light.svg"><img src="assets/agent-reliability-guards-dark.svg" width="416" alt="agent-reliability-guards: false success in 200 of 200 runs without a guard, 50 of 200 with one"></picture></a>
<a href="https://github.com/th00masml/rag-claim-gate"><picture><source media="(prefers-color-scheme: light)" srcset="assets/rag-claim-gate-light.svg"><img src="assets/rag-claim-gate-dark.svg" width="416" alt="rag-claim-gate: catches an answer that changes 1000.50 to 1000.51"></picture></a>
<a href="https://github.com/th00masml/cause-of-death-coding"><picture><source media="(prefers-color-scheme: light)" srcset="assets/cause-of-death-coding-light.svg"><img src="assets/cause-of-death-coding-dark.svg" width="416" alt="cause-of-death-coding: dictionary 0.707, frontier LLM 0.667"></picture></a>
<a href="https://github.com/th00masml/yadav-husain-dependency-length"><picture><source media="(prefers-color-scheme: light)" srcset="assets/yadav-husain-dependency-length-light.svg"><img src="assets/yadav-husain-dependency-length-dark.svg" width="416" alt="yadav-husain-dependency-length: two measures disagree in 26 of 26 treebanks on a weak baseline, 6 of 26 on a strong one"></picture></a>

Also here: [driftguard](https://github.com/th00masml/driftguard), a small
benchmark for error propagation in multi-step agents. Thirty tasks with
hard dependencies between steps, one controlled fault injected into a tool
observation, three defences compared on identical tasks and seeds.
Correctness is an exact match against a precomputed answer. No LLM judge
anywhere.

Preprints, both with DOIs:

- [Admittance in the symmetric Karttunen calculus: a counterexample to
  half of Winter's Conjecture 1](https://doi.org/10.5281/zenodo.25427695)
  (Zenodo, December 2026)
- [Cause-of-death coding](https://doi.org/10.5281/zenodo.24834490)
  (Zenodo, December 2026). The dictionary result on the card above comes
  from this one.

Getting a model to answer is the easy part. Putting it in front of
a customer takes a test set built from real cases and a way to see
what actually happened in production. That second half is the work
I like.

How I work:

- The smallest thing a real user can touch comes first.
- Evals before the prompt gets clever.
- If a dictionary beats the LLM, the dictionary ships.
- Response time is measured end to end. I got one feature from
  thirty seconds down to four that way.
- Every release has an off switch.

Most of what I build belongs to clients, so it isn't here. What is
here is side work, usually something I wanted to check and couldn't
check at work. When a result came out negative, I left it in.

Python, LangGraph, FastAPI, AWS Bedrock, Azure OpenAI. Langfuse for traces.

[Website](https://th00masml.github.io) · [LinkedIn](https://www.linkedin.com/in/bart%C5%82omiej-nawara-phd) · [barteknawara@gmail.com](mailto:barteknawara@gmail.com)
