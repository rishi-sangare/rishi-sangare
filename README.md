# Rishi Sangare

AI / Backend Engineer at LD Technologies, remote from Mumbai. I work on LLM evaluation, benchmark design and automated graders for AI agents, and I build LLM applications in Python and TypeScript.

[Website](https://rishi-sangare.github.io) | [CV](https://rishi-sangare.github.io/cv/) | [Case studies](https://github.com/rishi-sangare/case-studies) | [Hugging Face](https://huggingface.co/Rishi-19) | [LinkedIn](https://www.linkedin.com/in/rishi-sangare) | [Email](mailto:sangarerishi@gmail.com)

## Benchmarks and graders

| Project | Question | Result |
|---|---|---|
| [desktop-agent-tasks](https://github.com/rishi-sangare/desktop-agent-tasks) | Can a finance task be graded fairly? | One travel-claim task with 25 tests on its checker. Correct work in other formats passes, and 14 near-misses fail |
| [label-noise-lora](https://github.com/rishi-sangare/label-noise-lora) | Can a bigger model clean up wrong training labels? | 18 LoRA fine-tunes. The judge caught 92% of the wrong labels, but accuracy did not improve: 79.3% against 81.1% |
| [codeant-fixbench](https://github.com/rishi-sangare/codeant-fixbench) | Did the AI fix the security hole, or only silence the scanner? | 28 planted vulnerabilities, with the exploit replayed after each fix. A 7B model blocked 22 |
| [frontdesk-ledger](https://github.com/rishi-sangare/frontdesk-ledger) | Did the voice agent do what it told the caller? | A demo receptionist. A separate checker compares each promise with the database, then repairs it or hands it to a person |
| [collections-qa](https://github.com/rishi-sangare/collections-qa) | Is a bad prompt change caught before release? | 30 scripted callers run as a test gate. A harsher prompt turned CI red, and undoing it turned it green |

Each README explains how the results were measured and what they do not show.

## At LD Technologies

- **LLM candidate matching** for a large Japanese recruiting platform: retrieval, LLM judges and evaluation, in English and Japanese. A low score turned out to be a faulty test set: recall@10 was 0.57, not 0.19, on the same outputs.
- **RefineCV**, a CV tool for recruitment agencies. Only engineer alongside the founder. Tested 24 LLMs on 61 scenarios and recommended one.
- **Recruiter Copilot**, a Chrome extension with 11 releases and 400+ installs.
- **CRM data migration** for a UK recruitment agency, as sole engineer.

The code is private. The [case studies](https://github.com/rishi-sangare/case-studies) explain the design and the measurements.

## Open source and models

- [Keras #22407](https://github.com/keras-team/keras/pull/22407), merged: `numpy.view` for the OpenVINO backend.
- [Mistral-7B fine-tuned with DPO](https://huggingface.co/Rishi-19), with a teammate at Mitwa.ai.

## Tools

Python, TypeScript, FastAPI, React, PostgreSQL, Elasticsearch, Supabase, Docker, AWS, GitHub Actions, pytest, Playwright, MLX
