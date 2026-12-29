# Saved Papers

Papers worth reading, with links to the originals. Newest first.

| Paper | Original |
|---|---|
| Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity | [arXiv:2609.26891](https://arxiv.org/abs/2609.26891) · [PDF](https://arxiv.org/pdf/2609.26891) |
| Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents | [arXiv:2609.00006](https://arxiv.org/abs/2609.00006) · [PDF](https://arxiv.org/pdf/2609.00006) |
| Why and How to Do Science When AI Is Better at It | [arXiv:2610.36116](https://arxiv.org/abs/2610.36116) · [PDF](https://arxiv.org/pdf/2610.36116) |

---

## Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity

- **Authors:** Zhening Li, Joshua Liu, Mateja Vukelic, Nicole Shen, Supriya Lall, Amitayush Thakur, Alex Zhang, Omar Khattab, Jonathan Light, and Armando Solar-Lezama
- **Original:** [arXiv:2609.26891v3](https://arxiv.org/abs/2609.26891) · [PDF](https://arxiv.org/pdf/2609.26891)
- **Tags:** AI agents, agent harness, JAZ, code-mode agents, agent architecture

Builds JAZ, a minimalist LLM agent framework around a single primitive, `invoke`: the LLM writes arbitrary executable code that can recursively call `invoke`, and everything visible to the LLM is a variable in the code environment, accessible programmatically. Built-in hooks let the programmer apply constraints and monitoring. With only prompting — no manually designed tools, memory, or file system — `invoke` outperforms Letta/MemGPT on the recall-heavy portion of StuLife and matches ACE on AppWorld continual self-improvement, each at a fraction of the cost.

---

## Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents — A Source-Code Study of Eleven Systems

- **Authors:** Paul Barbaste, Tristan Darrigol, Germain Vu, and Tom Wiltberger
- **Original:** [arXiv:2609.00006](https://arxiv.org/abs/2609.00006) · [PDF](https://arxiv.org/pdf/2609.00006)
- **Tags:** AI agents, coding agents, harness engineering, MCP, agent architecture

A source-code study of 11 production coding-agent harnesses (including Claude Code, Codex CLI, and Gemini CLI) plus a meta-harness contrast point. It maps seven canonical subsystems, catalogs 29 recurring design patterns, and argues harnesses shifted in early 2026 from tools to platforms. Closes with 18 design recommendations and a minimum-viable-harness scaffold.

---

## Why and How to Do Science When AI Is Better at It: A Framework Grounded in Human Understanding and Direction

- **Authors:** Hoda Heidari and Aydin Mohseni (Carnegie Mellon)
- **Original:** [arXiv:2610.36116v3](https://arxiv.org/abs/2610.36116) · [PDF](https://arxiv.org/pdf/2610.36116)
- **Tags:** AI, science, human understanding

Science's indispensable aim is durable, collective human understanding in service of human ends — delegating to AI is fine only if humans can still explain, defend, and contest the result (understanding) and keep judgment over which questions matter (direction).
