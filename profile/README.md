<div align="center">

<img src="banner.svg?v=7" alt="PyModel: AI, LLM, and machine learning solutions" width="100%" />

### Think first, then code.

Open-source tools for coding agents, UI engineering, and verifiable AI workflows.

[Website](https://pymodel.com) · [Explore all repositories](https://github.com/orgs/PyModel/repositories) · [Contact](mailto:hello@pymodel.com)

</div>

## Featured

<a href="https://github.com/PyModel/verdict"><img src="verdict-card.svg" alt="Verdict: local judgment tools for coding agents. Decider Flash v1.3 runs on your Mac and answers over MCP: auto, review, or escalate." width="100%" /></a>

```sh
npm install -g @pymodel/verdict-mcp                                   # 12 judgment tools over MCP
claude mcp add verdict -e JEV_API_BASE_URL=http://127.0.0.1:8012/v1/systemone -- verdict-mcp
```

[Verdict](https://github.com/PyModel/verdict) is the macOS menu bar app that runs the model on Apple silicon. Nothing leaves your Mac unless you turn on network access for your other Macs.

<a href="https://github.com/PyModel/niblet-skill-mcp"><img src="niblet-card.svg" alt="niblet-skill-mcp: real screen references and a design skill for coding agents that build UI. Contract, build, check." width="100%" /></a>

```sh
npx skills add PyModel/niblet-skill-mcp --skill niblet -y   # the design skill, no token needed
claude mcp add niblet -- npx -y @pymodel/niblet             # optional: real screen references
```

The skill works alone. The server adds real screens, licensed fonts and icons, and the design system behind a picked screen.

## Projects

### Agent judgment and verification

- [**verdict**](https://github.com/PyModel/verdict): macOS menu bar app that runs Decider Flash v1.3 locally and serves the Decisions API
- [**verdict-mcp**](https://github.com/PyModel/verdict-mcp): verify, screen, rank, decide, and gate with typed verdicts from the local model; policy picks auto, review, or escalate
- [**verdict-skill**](https://github.com/PyModel/verdict-skill): agent skill and plugin that teach Claude Code, Codex, and Antigravity CLI when to call each verdict-mcp tool
- [**code-max**](https://github.com/PyModel/code-max): requires real test evidence before an agent claims done
- [**done-means-done**](https://github.com/PyModel/done-means-done): a task record and Stop hook that send agents back to unfinished work
- [**defensive-design**](https://github.com/PyModel/defensive-design): proportional failure handling, idempotency, and backpressure for production code

### Coding agents

- [**pythinker-code**](https://github.com/PyModel/pythinker-code): our flagship terminal agent, with editor support over ACP
- [**claude-architect**](https://github.com/PyModel/claude-architect): Claude Code delegates to isolated CLI agents, then verifies before you merge
- [**antigravity-mcp**](https://github.com/PyModel/antigravity-mcp): connects Claude Code, Codex, OpenCode, and Pi to Gemini through the Antigravity CLI, with model routing and resumable sessions
- [**maestro**](https://github.com/PyModel/maestro): Claude plans and reviews, Codex writes the code
- [**matt-automation**](https://github.com/PyModel/matt-automation): autonomous coding workflows built on Matt Pocock's skills, with resumable runs and verified checkpoints

### UI and frontend

- [**niblet-skill-mcp**](https://github.com/PyModel/niblet-skill-mcp): design skill and MCP server that ground agent-built UI in real screens
- [**designer-skill**](https://github.com/PyModel/designer-skill): UI design tools for any coding agent, installed in one line
- [**react-frontend-skills**](https://github.com/PyModel/react-frontend-skills): React 19, Next.js 16, TypeScript, and testing skills
- [**vue3-best-practices**](https://github.com/PyModel/vue3-best-practices): Vue 3, Router, Pinia, and Vitest skills with an MCP server
- [**css-pro-tips**](https://github.com/PyModel/css-pro-tips): Baseline-aware modern CSS guidance, loaded on demand
- [**cinematic-ui**](https://github.com/PyModel/cinematic-ui): web design driven by the visual grammar of a real film

### Review and engineering skills

- [**check**](https://github.com/PyModel/check): read-only adversarial re-audit that returns one evidence-graded table of defects, risks, and unverified assumptions
- [**critique**](https://github.com/PyModel/critique): principal-level review of code and system designs, with causes, evidence, and P0 to P3 severity
- [**optimising-codebases**](https://github.com/PyModel/optimising-codebases): whole-codebase audit with scouts, specialist reviews, and a prioritized report
- [**ci-optimiser**](https://github.com/PyModel/ci-optimiser): evidence-first CI tuning for runners, caching, sharding, and affected tests
- [**universal-engineering-standard**](https://github.com/PyModel/universal-engineering-standard): gates complexity on evidence, scores repos, and defines done for any app type

### Agent skills

- [**research-stack-skill**](https://github.com/PyModel/research-stack-skill): one routed research path across Context7, Tavily, and Firecrawl
- [**postgres-skill**](https://github.com/PyModel/postgres-skill): schema, indexing, query tuning, migrations, and RLS
- [**prompt-enhancement-skill**](https://github.com/PyModel/prompt-enhancement-skill): create, critique, and repair prompts for any AI tool
- [**reverse-engineering-skill**](https://github.com/PyModel/reverse-engineering-skill): binary analysis, runtime instrumentation, and protocol work
- [**metal-inference**](https://github.com/PyModel/metal-inference): local AI inference on Apple silicon, covering model fit, memory budgets, MLX, GGUF, and benchmarks

### Apps and utilities

- [**ProxyPort**](https://github.com/PyModel/ProxyPort): macOS menu bar monitor for every port your coding agents and dev servers hold open (closed source; downloads, changelog, and issues)
- [**watermark-remover**](https://github.com/PyModel/watermark-remover): cleaner for hidden Unicode, token watermarks, and C2PA/EXIF metadata in your files

## Work with us

Found a bug or have an idea? Open an issue in the relevant repository. For AI and machine learning work, contact [hello@pymodel.com](mailto:hello@pymodel.com) or visit [pymodel.com](https://pymodel.com).
