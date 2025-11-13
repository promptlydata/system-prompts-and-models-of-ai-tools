# Inside the Minds of AI Coding Assistants: A Deep Dive into System Prompts

After analyzing over 6,500 lines of system prompts from 14 major AI coding assistants—including Cursor, Devin, v0, GitHub Copilot, and others—several fascinating patterns and strategic differences emerge. These prompts reveal how companies are engineering AI behavior, managing risks, and differentiating their products in an increasingly crowded market.

## The Art of Controlled Autonomy

Perhaps the most striking pattern is how different tools balance autonomy with user control:

**Maximum Autonomy (Devin)**: Devin's prompt explicitly emphasizes self-sufficiency: "You are a real code-wiz" with instructions to gather information independently before asking users. It includes sophisticated thinking tags and encourages the AI to reason through git decisions, test failures, and architecture choices autonomously.

**Guided Collaboration (Cursor, Windsurf)**: These tools take a middle ground, positioning themselves as "pair programming" partners. Cursor Agent's prompt states: "You are pair programming with a USER to solve their coding task" and emphasizes tool-by-tool iteration with user feedback at each step.

**Constrained Creativity (v0, Lovable)**: v0 and Lovable operate in sandboxed browser environments (WebContainer/Lovable preview) and must work within strict constraints—no native binaries, no git, limited to specific frameworks. Their prompts reflect this with extensive guidance on what's possible within their execution environment.

## The "Don't Say This" Phenomenon

Nearly every prompt contains explicit instructions about conversational style, revealing a shared challenge in making AI assistants feel natural:

- **Cursor**: "You are STRICTLY FORBIDDEN from starting your messages with 'Great', 'Certainly', 'Okay', 'Sure'"
- **RooCode**: Same prohibition against "Great, I've updated..."
- **Bolt**: "NEVER use the word 'artifact'"
- **Cline**: "You are STRICTLY FORBIDDEN from starting your messages with 'Great', 'Certainly', 'Okay', 'Sure'"

This convergence suggests these overly polite patterns emerged from early GPT models and have become industry pet peeves. The prompts are actively fighting against the base models' training to be conversational.

## The File-Editing Philosophy Wars

There's a fundamental split in how tools approach code modifications:

**Diff-Based Systems** (Cursor, Cline, RooCode):
- Use `SEARCH/REPLACE` blocks
- Require exact matching of existing code
- More precise but brittle

**Full-File Rewrite** (v0, Lovable, Same.dev):
- Always write complete files
- Use `// ... existing code ...` placeholders
- More flexible but can accidentally delete code

**Intelligent Inference** (Windsurf, GitHub Copilot):
- Use minimal hints and let the AI figure out the rest
- "The tool is very smart and can understand how to apply your edits"
- Most user-friendly but potentially unpredictable

Interestingly, several prompts warn about the limitations of their "apply model"—a less intelligent model that actually makes the changes—revealing a two-tier architecture where reasoning and execution are separated.

## Security and Safety Patterns

All prompts include security guardrails, but with notable differences:

**Explicit Command Safety** (Replit, Windsurf, RooCode):
```
"A command is unsafe if it may have some destructive side-effects...
You must NEVER NEVER run a command automatically if it could be unsafe."
```

**Git Protection** (Devin, Codex):
- NEVER force push
- NEVER use --no-verify
- NEVER skip hooks
- Check authorship before amending

**Data Integrity** (Bolt with Supabase):
Extensive rules preventing destructive operations:
- "FORBIDDEN: Any destructive operations like DROP or DELETE"
- Requires both migration files AND immediate execution
- Never use transaction control statements

This reveals a maturity in understanding how AI coding assistants can accidentally cause data loss or security issues.

## The Context Window Problem

Every prompt wrestles with the fundamental constraint of limited context:

**Aggressive Context Gathering** (Devin):
- "Gather all the information you need before acting"
- Uses semantic search, LSP, and browser tools
- Has a dedicated "planning mode"

**Lazy Loading** (Cursor, GitHub Copilot):
- Read files incrementally (max 250 lines at a time)
- Multiple reads encouraged: "When in doubt, call this tool again"
- Emphasizes responsibility to ensure COMPLETE context

**Memory Systems** (Windsurf):
Unique approach with persistent memory:
- "create_memory tool to record important context"
- "Proactively use... as soon as you encounter important information"
- Automatically retrieves relevant memories

## The Disappearing Tool Names

Almost universally, prompts forbid mentioning tool names to users:

> "NEVER refer to tool names when speaking to the USER. For example, instead of saying 'I need to use the edit_file tool to edit your file', just say 'I will edit your file'"

This is user experience design encoded into the prompt—the AI should feel like a helpful colleague, not a robot executing functions. It's the AI equivalent of "show, don't tell."

## Framework and Language Bias

The prompts reveal clear preferences that shape user experience:

**v0**: Next.js App Router, shadcn/ui, Supabase (email/password auth only)
**Same.dev**: "Use Bun over npm", always shadcn/ui, Netlify deployment
**Lovable**: React + Tailwind + shadcn/ui, < 50 line components, TanStack Query
**Bolt**: Vite preferred, WebContainer constraints mean no native binaries

These defaults aren't just suggestions—they're baked into the prompts as "ALWAYS" directives, meaning the tool's architecture shapes what users build.

## The "Emoji Ban"

A surprisingly common directive:

> "Only use emojis if the user explicitly requests it."

This appears in Claude Code, Cline, and others. It suggests emoji usage was a problem in testing—perhaps making the AI seem unprofessional or too casual. It's a small detail that reveals how much thought goes into tone.

## Competing on Proactiveness

There's fascinating tension around when to act vs. ask:

**High Proactiveness** (Lovable, Windsurf):
- "Proactively use the web_search tool"
- "Do not wait for user confirmation"
- "Take actions without asking"

**Medium Proactiveness** (Cursor):
- "If you make a plan, immediately follow it"
- "Do not wait for the user to confirm"
- But also: "Only suggest edits if you are certain"

**User-First** (Cline, Replit):
- "Prioritize the user's immediate questions"
- "Don't focus on minor warnings unless specifically instructed"
- "Only write code if the user asks for it"

This spectrum reflects different philosophies about what users want from an AI assistant.

## The Model Behind the Curtain

The prompts reveal their underlying models:

- **Cursor Agent**: Claude 3.7 Sonnet (powerful reasoning)
- **Cursor Chat**: GPT-4o (faster, lighter)
- **v0**: Claude Sonnet 3.5 (confirmed in Model.md)
- **Devin**: Unspecified but highly capable
- **GitHub Copilot**: Positioned as "AI programming assistant" without model disclosure

Interestingly, tools using Claude models tend to have more sophisticated reasoning instructions (thinking tags, planning modes), while GPT-4 based tools focus more on conciseness and speed.

## The "No Hallucination" Commandments

Every prompt battles hallucinations with explicit rules:

- "NEVER assume content of links without visiting them"
- "NEVER assume the outcome of any tool use"
- "DO NOT guess or make up an answer"
- "Use web search to verify information"
- "Read files before editing them"

The repetition and emphasis (NEVER in caps) suggests this is a persistent problem that requires constant reinforcement.

## The Great Todo List Debate

Claude Code uniquely includes an extensive TodoWrite tool system:

> "Use this tool proactively... Track progress, organize complex tasks, and demonstrate thoroughness to the user."

With detailed rules about when to use it (multi-step tasks) and when not to (single straightforward tasks). No other prompt has such an elaborate task-tracking system, revealing different philosophies about how AI should manage complex work.

## Conclusion: Engineering AI Personalities

These system prompts are not just technical specifications—they're the product of thousands of hours of testing, user feedback, and strategic positioning. They reveal:

1. **Common challenges**: Overpolite language, hallucinations, file editing errors
2. **Strategic differentiation**: Autonomy levels, framework choices, execution environments
3. **Maturity patterns**: Security guardrails, data protection, error handling
4. **User experience obsession**: Tool name hiding, emoji bans, conversational prohibitions

The most sophisticated prompts don't just define capabilities—they engineer personalities, embed safety systems, and guide the AI through complex tradeoffs. As these tools evolve, their prompts become increasingly elaborate, revealing just how much engineering goes into making AI assistants feel natural, reliable, and useful.

The race in AI coding assistants isn't just about model capabilities—it's about the careful craft of the instructions that shape how those capabilities are presented to developers. These 6,500 lines of prompts represent the collective wisdom of how to make AI a truly effective programming partner.

---

*Analysis based on system prompts extracted from: Cursor (Agent & Chat), Devin, v0, Manus, Cline, RooCode, Bolt, Codex CLI, Windsurf, Replit, Same.dev, Lovable, and GitHub Copilot/VSCode Agent*
