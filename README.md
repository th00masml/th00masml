<img src="assets/banner.svg" width="100%" alt="Pixel-art winter night in the mountains. A terminal shows an agent saying all done while the real state is wrong, and a guard blocking the release.">

I'm Bartek. I build LLM systems for companies, and most of my time
goes into finding out where they're wrong.

Eight years in commercial ML. Banking first, NLP on financial
documents back when BERT was new. Then consulting, close to thirty
client projects. These days it's agents and text-to-SQL on AWS for
a manufacturer.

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

## Start here

| Repo | What it checks |
|---|---|
| [agent-reliability-guards](https://github.com/th00masml/agent-reliability-guards) | An agent says "done" and the calendar is wrong. 200 of 200 runs without a guard, 50 of 200 with one. |
| [rag-claim-gate](https://github.com/th00masml/rag-claim-gate) | A RAG answer against its own sources, before the user sees it. No LLM calls in the core. |
| [cause-of-death-coding](https://github.com/th00masml/cause-of-death-coding) | Old death records, fuzzy dictionary vs LLMs. The dictionary is hard to beat on familiar terms. |

Python, LangGraph, FastAPI, AWS Bedrock, Azure OpenAI. Langfuse for traces.

Poland, remote. [LinkedIn](https://www.linkedin.com/in/bart%C5%82omiej-nawara-phd) · [barteknawara@gmail.com](mailto:barteknawara@gmail.com)
