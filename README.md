# AI Infra Notes

First-principles technical notes on **AI Agents, protocols, and LLM infrastructure** — grounded in official specs, source code, and papers, with architecture diagrams and clear boundaries.

- **X (Deep-dive Articles)**: [@Tobin2027](https://x.com/Tobin2027)
- **Zhihu**: [千里徐行](https://www.zhihu.com/people/tobin-66)
- **Xiaohongshu**: 西瓜AI学习🍉 (`6280733050`)

## Editorial Principles

1. **Primary sources first**: Every breakdown cites the original specification, repository source code, or paper — explicitly distinguishing static spec/code reading from hands-on runtime testing.
2. **Mechanisms + boundaries**: Cover not only how a system works, but also what the spec or architecture explicitly does *not* guarantee.

## Notes Index

| Date | Topic | Category | Primary Sources | Links |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12 | [MCP Events (SEP-3415): From Polling Tax to Event-Driven Agents](./notes/2026-12-mcp-events-sep-3415/) | Protocol / Agent | Official `ext-events` Beta spec & `schema.ts` | [X Article](https://x.com/Tobin2027/status/2136878659743211684) |

<!-- Upcoming note slots:
- DeepSeek Harness
- Stitch Loop
- LangChain Knowledge Factory
-->

## Repository Structure

```text
ai-infra-notes/
├── README.md
├── LICENSE
├── notes/
│   └── 2026-12-mcp-events-sep-3415/
│       └── README.md
└── templates/
    └── note-template.md
```

## License

Code snippets and demos are licensed under **MIT**; written notes and diagrams are licensed under **CC BY 4.0** unless otherwise noted. See [LICENSE](./LICENSE).
