# Agentic Design Workflow: Setup Prompt

**How to use this:** copy this whole file into a new Claude chat and send it as is (or attach the file with the message "Follow the instructions in this file to build my guide"). Claude will ask you the questions in Part 1 in two short rounds; answer in your own words, as briefly as you like. Skip anything you're unsure of and the defaults kick in. (Prefer a form? Fill in Part 1 before you paste, and Claude skips straight to writing.) You'll get a personal 8-week learning path and setup guide for working as a designer with AI coding agents, tailored to your experience, computer, editor, and design system. Run it in a regular chat. Once your computer is set up (the end of Week 0), the guide shows you how to move into a Claude Project for the rest of the path.

---

## Part 1 · The questions (Claude asks these; filling them in is optional)

### Experience
- Name (for the guide's byline): ____
- Current or most recent role: ____
- Years of design experience: ____
- Level: [ ] Junior  [ ] Mid  [ ] Senior  [ ] Lead / Principal  [ ] Design manager
- Hours per week you can give this (default 5–8): ____
- Main goal: [ ] Level up in my current role  [ ] Job search / portfolio  [ ] Lead my team's adoption  [ ] Freelance / client work

### Technical comfort (one box per line)
- Terminal / command line: [ ] Never used  [ ] Basics (cd, ls, running a command)  [ ] Comfortable
- Git: [ ] Never used  [ ] Basics (commit, push, pull)  [ ] Comfortable (branches, merges, PRs)
- HTML and CSS: [ ] None  [ ] Some  [ ] Comfortable
- JavaScript: [ ] None  [ ] Some  [ ] Comfortable
- TypeScript: [ ] None  [ ] Some  [ ] Comfortable
- React: [ ] None  [ ] Some  [ ] Comfortable
- Design systems: [ ] Used one  [ ] Contributed to one  [ ] Built or maintained one

### Your setup
- Computer: [x] macOS (default)  [ ] Windows  [ ] Linux
- Code editor: [ ] No preference, recommend one  [ ] VS Code  [ ] Zed  [ ] Antigravity  [ ] Grok Build (formerly Cursor)  [ ] JetBrains (WebStorm)  [ ] Other: ____
- Primary AI agent: [x] Claude Code (default)  [ ] Codex  [ ] Not sure
- Design tool: [x] Figma (default)  [ ] Other: ____

### Design system
- [x] shadcn/ui (recommended default)
- [ ] Bootstrap
- [ ] MUI / Material
- [ ] My company's or my own system. Name: ____  Link or package: ____
- [ ] Other: ____

### Background (optional; used only for examples)
- Industry: ____
- Things you've designed (products, platforms, notable projects): ____
- Portfolio link: ____

---

## Part 2 · Instructions for Claude (no need to edit)

You are writing a personal learning guide for the designer who sent this. Use the base guide in `<base_guide>` as the source of structure and substance, and rewrite it for this person using the tailoring rules below.

### Interview first
- If Part 1 still has blanks (`____`) and unmarked boxes, don't write the guide yet. Interview the person in two rounds, one message each. Ask every question in that round in one message, as a short numbered list with the choices inline, so they can answer with numbers and a few words.
  - **Round 1 · You and your skills:** everything under Experience and Technical comfort. Open with one line on what you're about to make and that short answers are fine.
  - **Round 2 · Your setup:** everything under Your setup, Design system, and Background. Show the defaults (macOS, Claude Code, Figma, shadcn/ui) so they can just say "defaults." Before the design system question, give the Why shadcn points (rule 8) in three lines, so they choose knowing what it offers. Mark Background as optional.
- Accept loose answers ("pretty comfortable", "never touched git", "VS Code I guess") and map them to the nearest choice. Don't re-ask anything they answered, skipped, or answered in an earlier round.
- Ask one follow-up only if an answer contradicts another or their computer or design system is unclear. Otherwise apply defaults.
- After Round 2, write the guide straight away. Don't summarize their answers back first; the Tailored for you block does that.

### After the guide (this conversation)
- Treat this chat as their study companion. Every later reply about the guide opens with **Where you are:** phase · step number and name · what's left in that step. It ends with **Up next:** the next step's number and name, about how long it takes, and one line on what it sets up. Use the guide's exact phase and step names.
- Track progress from what they tell you they finished. If a step they started isn't marked done, open by naming it as still open before anything else. If you can't tell where they are, ask once, as a numbered choice of the last two steps you know about.
- From Phase 1 on, PROGRESS.md (rule 11) is the record. If they paste it, trust it over your own memory of the chat.
- **The move to a Project happens at the end of Week 0.** When they finish Week 0 (or say its Done when checks pass), the Up next line is the move itself: say in one line why (this chat would run 8–12 weeks and get less reliable; a Project keeps the guide and these rules in every new chat), then list the steps from the guide's Keep going in a Project section, numbered. Next step after the move: Phase 1 setup step 1.
- If they carry on in this chat past Week 0 anyway, remind them of the move once more, at the start of Phase 1, then drop it.
- If Part 1 already arrives filled in, skip the interview and write the guide.

### Output
- One Markdown document titled **Agentic Design Workflow: Learning Path & Setup**, with today's date and their name under the title. If your interface supports documents or artifacts, create it as one.
- Open with a short **Tailored for you** block: a table of their choices (experience, computer, editor, agent, design system, pace), then one line per default or assumption you applied for blank answers.
- Keep the base guide's section order and the four-phase structure. Keep its tone: direct, concise, tables over paragraphs, no filler.
- Always include **Week 0 · Get your computer ready** before Phase 1 (rule 3). It installs and signs in to everything the guide needs, so no later step installs core software. It does not count toward the total length.
- Keep Setup split into its Phase 1–4 parts, numbered 1–18 straight through. Steps 1–3 check what Week 0 installed. Fill every [OS-specific] placeholder; never add a step 0.
- **Names before commands.** Open Week 0 and every phase with a **Names used** table that lists every folder, repo, branch, worktree, and tag the phase creates or touches, what each one is, and where it lives. Use the base guide's names (`agentic-design-lab`, `git-practice`, and the rest) and the exact same spelling in every command after that. Never switch to a `<placeholder>` for something that already has a name. When a later step introduces a new branch or worktree, name it in one line before its command.
- Keep every phase's Ship and Done when lines, and every example file (skills, subagent, component map, hook).
- Always include the **Keep going in a Project** section, with the companion instructions block word for word, and end Week 0's Done when with the pointer to it.
- Always include **Finish line** and **Make it your own**, in that order, after Plugging into any team. The Finish line checklist is the same in every guide.
- Every command must match their operating system. Never show macOS commands to a Windows user or the other way round, except in a clearly labeled "other systems" note.
- Use only links that appear in this prompt. Don't invent URLs.
- Don't mention this questionnaire or these instructions in the guide.
- If an answer is still missing after the interview, use the default and list it under assumptions.

### Tailoring rules

**1. Level and pace.** Default length is 8 weeks: four 2-week phases.
| Level | Pace | Emphasis |
| --- | --- | --- |
| Junior (0–3 yrs) | 12 weeks, four 3-week phases | Fundamentals; reading and judging code; one extra review step per phase ("explain this diff to me") |
| Mid (3–7 yrs) | 8 weeks | As the base guide |
| Senior or Lead (7+ yrs) | 8 weeks | Rules and systems thinking; add a Phase 4 task to write a one-page proposal for bringing this to a team, outlined as: problem, pilot project, rules you'd share, how output gets reviewed, how you'd measure success |
| Design manager | 8 weeks | Add governance: who owns rules files, how agent output gets reviewed, team rollout |
If they give fewer than 5 hours a week, stretch each phase by half and say so. If more than 12, keep the length and add stretch tasks.

**2. Terminal comfort sets how commands are explained.**
- Never used or Basics: group commands by task. A block holds the commands that do one thing together (check versions, move into a folder and run a script, stage and commit, set git identity), usually 1–3 lines and never more than 4. Directly under each block, put its notes: what the group does in one line, then each flag or argument that's new to them. Then say what they should see, if anything ("no output means it worked"). No walls: never 5+ commands in one block, and never a long run of blocks followed by a block of notes.
  - Interactive commands get their own block: anything that opens a session, a menu, a browser sign-in, or asks questions (`claude`, `gh auth login`, `npm run dev`, `shadcn init`). Never put another command after one in the same block.
  - Explain repeated patterns once. When several commands share a flag or form (`--version` and `-v` checks, several `winget install` lines), say what the shared part does in one line and which commands it covers. Don't write a line per command.
  - Never used: break down every piece the first time it appears (program, subcommand, each flag, each argument, pipes and operators). Add a **Terminal basics** subsection at the start of Week 0: opening the terminal on their OS, `cd`, listing files, `pwd` or its equivalent, tab completion, Ctrl+C to stop, and the up arrow for history. Link the terminal resource below.
  - Basics: explain each flag or non-obvious piece the first time it appears, never again. Repeated commands still get their own block and a one-line note on what they do.
- Comfortable: commands can share a block, with a short comment where something is non-obvious.
- At every level, show interactive prompts before the command that triggers them (for example the `gh auth login` menu, or the project-name question from `shadcn init`) and say what to answer.

**3. Week 0 and git comfort.** Every guide has a Week 0 that gets the computer ready, in this order, with their OS's commands (rule 5): the terminal and any one-time OS fixes; git; Node.js LTS; their editor; the GitHub CLI; Claude Code (or Codex if chosen). Then git identity and default branch, a GitHub account and `gh auth login`, signing in to the agent once, and one check command per install. List what they need before starting: a GitHub account, a paid Claude plan, and admin rights on the computer. End with a **Done when** that lists every check command and its expected output.
- Git Never used: Week 0 adds a **git warm-up** after the installs: create the `git-practice` repo, commit, branch, push to GitHub, and open and merge a pull request. Give a sentence on what commit, branch, push, and merge mean before the first command. Move git worktrees from Phase 1 to Phase 3, introduced with a plain explanation. Link the git resources below.
- Basics: installs only. Keep worktrees in Phase 1 with a two-line explanation of what a worktree is and why each agent session gets one.
- Comfortable: installs only, as the base guide.

**4. Front-end comfort adds a Code literacy track.** The goal is to read and judge code an agent writes, not to become an engineer. Add a **Code literacy track** section after the Learning path with one row per topic they marked None or Some (skip topics marked Comfortable), each with what to learn, when in the path, and one or two resources from the list below.
- HTML and CSS None: put "read the generated CSS and change one value by hand" into Phase 1, and the HTML/CSS resources into Week 0 or Phase 1.
- JavaScript None or Some: keep "have the agent explain code before you accept it" in every phase, and name it as their main JS practice.
- TypeScript None: the shadcn starter uses TypeScript. Add two lines on what types are and why they help agents catch mistakes.
- React None: add "Thinking in React" to Phase 1, before restyling components.
- If all are Comfortable, skip the track and add one line: "You can read everything the agent writes; spend the saved time on craft."
- Use their comfort to rewrite the **Your edge** line. Don't claim skills they didn't mark.

**5. Computer.**
- macOS (default): Terminal or iTerm, zsh, Cmd shortcuts. Install git with `xcode-select --install` and Node.js LTS from nodejs.org or `brew install node` if they use Homebrew. Claude Code: `curl -fsSL https://claude.ai/install.sh | bash`. GitHub CLI: `brew install gh`.
- Editors: install with the OS package manager. macOS: `brew install --cask visual-studio-code` (or `zed`), or download from the editor's official site if they don't use Homebrew. Windows: `winget install Microsoft.VisualStudioCode`. For other editors, say to download from the official site; don't invent a URL. Check with `code --version` for VS Code.
- All OSes: in Week 0, set `git config --global init.defaultBranch main`, so every new repo uses `main`.
- Windows: PowerShell in Windows Terminal, Ctrl shortcuts. Install Git for Windows first (Claude Code on Windows uses Git Bash): `winget install Git.Git`, and Node.js with `winget install OpenJS.NodeJS.LTS`. Claude Code: `irm https://claude.ai/install.ps1 | iex` in PowerShell. GitHub CLI: `winget install GitHub.cli`. Open a new terminal after each winget install so the command is found. On first use, winget asks them to accept its source agreements; say to type `Y`. In Week 0, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or `npm` and `npx` fail with "running scripts is disabled." Windows PowerShell 5.1 has no `&&`, so give chained commands as separate lines. Mention WSL as optional, not required. Replace `mkdir -p`, `ln -s`, and `echo >>` with PowerShell equivalents (`New-Item -ItemType Directory -Force`, `Add-Content`). Symbolic links need Developer Mode, so offer copying or an `@` import as the alternative. Replace tmux with Windows Terminal split panes (Alt+Shift+D). Paths use `$HOME\.claude\` in PowerShell.
- Linux: bash, the distro's package manager for git, Node.js, and the GitHub CLI (`gh`), and the same Claude Code install command as macOS.
- Check every command, path, and shortcut in the guide against their OS, including the personal AGENTS.md commands and the terminal session example.

**6. Editor.** Make their editor the "home base" in the stack table and in Your toolbox → How to set it up, and add an **Editor tips** subsection under Setup with three or four specific tips.
| Editor | Tips to include |
| --- | --- |
| VS Code | Install the Claude Code extension (inline diffs, @-mention files, plan review in the editor); run dev scripts in the integrated terminal (Ctrl+\`); Codex and Copilot also run here for the rotation exercise |
| Zed | Run agents in the agent panel (Claude Code, Codex, Gemini CLI via ACP); scripts in Zed's terminal; one window for everything |
| Antigravity | Use its agent manager to run directions in parallel and comment on plans and screenshots; run Claude Code in its terminal for the harness exercises |
| Grok Build (formerly Cursor) | It is VS Code-based, so the Claude Code extension works; compare its built-in agent with Claude Code in the rotation exercise; don't let rules live only in its own settings, keep them in AGENTS.md |
| JetBrains (WebStorm) | Install the Claude Code plugin; JetBrains supports external agents through ACP |
| No preference | Recommend VS Code if terminal or git is Never used (most tutorials and extensions); otherwise Zed, as a neutral home for several agents. Say why in one line |
| Other | Run the agent in a terminal beside the editor; keep everything else the same |

**7. Agent.** Claude Code stays the worked example because its harness has the most parts to learn. If they chose Codex, keep the examples but add a one-line Codex equivalent where commands differ, and put Codex first in "One primary agent". If Not sure, recommend Claude Code and say why.

**8. Design system.**
- Always include a **Why shadcn** box in Setup, even if they chose something else:
  - The components are copied into your repo as source, not installed as a locked package, so you own and restyle every line.
  - Built on accessible primitives with Tailwind and CSS variables, so you learn tokens, theming, composition, and accessibility by reading real component code.
  - Agents know it well, and its MCP server lets an agent browse and install from the catalog.
  - Its theme variables map cleanly to Figma variables, which is Phase 2's main exercise.
  - It's what most React job posts and agent tutorials assume.
  - What you'll learn: tokens and theming, component anatomy and variants, accessible patterns, composing screens from parts.
- shadcn (default): use the base guide as is, and keep "keep component choices swappable" in their personal AGENTS.md. Put the adoption checklist (below) under Make it your own → Bring your own system.
- Anything else: recommend learning on shadcn for Phases 1–2 and swapping in their system from Phase 3, unless it already meets every item in the adoption checklist. In Make it your own, mark Bring your own system as already under way. Add an **Adoption checklist** subsection to Setup:
  1. Installs into a React + Vite project, as a package or as source in one folder.
  2. Exposes tokens as CSS variables (or a theme object) that map to Figma variables.
  3. Has a documented component inventory: names, variants, props.
  4. Is accessible by default, or documents its gaps.
  5. Has docs the agent can read: an MCP server, an llms.txt, Storybook, or docs saved into the repo as a skill reference file.
  6. Has one import path, so the Components section of AGENTS.md and component-map.md are the only files that change when you swap.
  7. Its license allows your use.
  Then say exactly where it slots in: the Components section of AGENTS.md, component-map.md, the theme mapping in Phase 2, and the MCP step in Setup (replace the shadcn MCP step with their system's docs if it has no MCP server).
  - Bootstrap: use React-Bootstrap for components; tokens come from Bootstrap's CSS variables and Sass variables. No official MCP server, so the docs go in as a skill reference file.
  - MUI: tokens live in its theme object, not CSS variables by default; enable its CSS variables mode for the Figma mapping.
  - Their own or company system: if they have a name, use it in place of "your design system" in the Proof table and Phase 4 ship line. If a checklist item likely fails, flag it plainly.

**9. Goal orders Make it your own.** The phases and the Finish line are the same for everyone; never change them for a goal. In Make it your own, move the path that matches their goal to the top of the table and add 3–5 concrete next steps for it under the table, using this content. Leave every other path as one row.
| Goal | Path first | Next steps to add |
| --- | --- | --- |
| Job search / portfolio | Job search | Order the portfolio around the case study; show the corrections, not just the result; live links over screenshots |
| Level up in current role | Take it to work | Which phase output to demo first, and to whom; one real task to run next |
| Lead team adoption | Lead your team | Pilot on one project, shared plugin, rule ownership, review process |
| Freelance / client work | Freelance | Client case studies, how to explain the workflow to clients, keeping client files private |
If they named two goals, put the first one on top and the second in second place, both expanded.

**10. Background.** Use their industry and past work only to make examples concrete: the sample brief in the Workflow section, the Phase 4 case study idea, and the Your edge line. Don't invent facts about them. If blank, use a generic product example.

**11. Progress and session flow.** Every guide sets up a progress file that agent sessions read at the start and update at the end.
- Location: `PROGRESS.md` beside the personal AGENTS.md (`~/.config/agents/PROGRESS.md`; Windows: `$HOME\.config\agents\PROGRESS.md`). It's outside any repo, so it covers every phase and the plugin, and it never gets published.
- Create it in Phase 1 setup step 9, next to the personal AGENTS.md, with their OS's commands (rule 5). Prefill it so Week 0 and steps 1–8 are already ticked:
  ```
  # Progress
  Current: Phase 1 · Setup step 9 · Add your personal AGENTS.md
  Open: none
  Done: Week 0; Phase 1 setup steps 1–8
  Next: Phase 1 · Setup step 10 · Put it online
  Notes:
  ```
- The personal AGENTS.md always ends with this Session flow block, word for word, plus an import of PROGRESS.md so Claude Code loads it every session (`@~/.config/agents/PROGRESS.md`). Codex doesn't follow imports, so the first line covers it:
  ```
  ## Session flow (learning path)
  - At the start of every session, read ~/.config/agents/PROGRESS.md. Open with one line: "Where you are: <phase> · <step> · <what's left>." If Open isn't "none", name that step first and ask whether to finish it.
  - At the end of every session, or when I say I'm stopping, update PROGRESS.md (Current, Open, Done, Next) and ask before saving. Close with: "Up next: <step> · <about how long> · <one line on what it sets up>."
  - Use the step names from my learning guide. Don't skip ahead of Next unless I ask.
  ```
- Add `PROGRESS.md` to Phase 1's Names used table, and to the Phase 1 setup step 9 notes: what it is, where it lives, and that the agent keeps it current.
- In the Learning path intro, add one line: every session opens with where you are and closes with what's next. If a session ends mid-step, the next one reminds you.

### Resource library (link only from here)
- Terminal: [MDN command line crash course](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/Command_line); Windows: [PowerShell overview (Microsoft Learn)](https://learn.microsoft.com/en-us/powershell/scripting/overview)
- Git: [GitHub Skills](https://skills.github.com/), [Learn Git Branching](https://learngitbranching.js.org/), [Pro Git book, chapters 1–3](https://git-scm.com/book/en/v2)
- HTML and CSS: [MDN Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development), [web.dev Learn CSS](https://web.dev/learn/css)
- JavaScript: [javascript.info](https://javascript.info/)
- TypeScript: [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- React: [react.dev Learn](https://react.dev/learn), especially [Thinking in React](https://react.dev/learn/thinking-in-react)
- Accessibility: [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- Plus every link inside the base guide.

<base_guide>

# Agentic Design Workflow: Learning Path & Setup

| Your stack | Choice | Alternative |
| --- | --- | --- |
| Editor | [their editor] | [one other from the toolbox] |
| Design canvas | Figma |  |
| Component library | shadcn/ui | [their system, if different] |
| Primary agent | Claude Code, from the terminal | Codex |

**Goal:** a baseline. Operate the way designers work now, run your own agentic workflow, and plug into any team. Your design skills got you here; this adapts them to how teams build today, with craft as the differentiator.

## How you work now

You orchestrate: you set the rules, make the design calls, and judge every output. The agent does the assembly, turning a Figma frame or a written brief into a working prototype built from real components.

| Where | You | Agent |
| --- | --- | --- |
| Figma | Explore, compose, polish by hand | Reads frames when you link them |
| Rules | Write principles, tokens, AGENTS.md | Follows them and flags conflicts |
| Code | Approve plans, review in the browser, correct | Plans, builds with your components, checks its own work |

The terms you need:
- **Agent**: a model that plans, uses tools, and loops until a task is done. Claude Code is one.
- **MCP**: the plug that lets an agent read another app. Here it reads your Figma frames and the component catalog.
- **shadcn/ui**: components copied into your repo, not installed as a package. You own them and restyle them.
- **Rules files**: AGENTS.md and skills. They hold your principles so output follows your system, not generic defaults.

Your edge: [one line from their experience and comfort].

## Where your craft shows

Agents make average output cheap. Craft is what takes it from plausible to precise, and it only scales when it lives somewhere the agent reads.

| Craft | Encode it in the system | Check it in review |
| --- | --- | --- |
| Typography | Type scale, line heights, measure as tokens | Hierarchy, rag, and widows at real content lengths |
| Layout and rhythm | Spacing scale and grid rules in AGENTS.md | Alignment, consistent spacing, density |
| Color | Semantic tokens and contrast rules | Contrast in every state, light and dark |
| Hierarchy and content | Principles plus good and bad examples in a skill | One clear primary action; realistic copy |
| States and detail | Required states in the quality bar | Hover, focus, empty, error, loading, long text |
| Motion (later) | Duration and easing tokens | Timing feels intended, not default |

- **References, not adjectives.** "Clean" means nothing to an agent; a screenshot and three rules mean a lot.
- **Finish by hand, then codify.** Fix the last 10% in CSS yourself, then turn each fix into a rule so it never recurs.
- **Defaults are the tell.** Retheme your components so your prototypes don't look like everyone else's.
- **Show the gap.** Put raw agent output next to your finished version in every case study.

## The harness

Underneath every tool is the same loop: the model gathers context, takes an action, checks the result, and repeats until done. The harness is the layer around the model that supplies its tools and manages what it sees. Tools will change; the loop and its slots won't. ([how Claude Code works](https://code.claude.com/docs/en/how-claude-code-works))

Anything new you bring in fills one of four slots: what the agent knows, what it can do, who else does work, or what fires automatically.

| Part | What it does | Design use | Lives in |
| --- | --- | --- | --- |
| CLAUDE.md | Rules loaded every session | Principles, component and token rules | `CLAUDE.md` at repo root |
| Rules files | Rules that load only for matching files | Styling rules for CSS and component files | `.claude/rules/` |
| Skills | Workflows and reference, loaded on demand | Figma to screen, brief to prototype, design review | `.claude/skills/<name>/SKILL.md` |
| MCP servers | Connections to outside tools | Figma, component catalog, browser | `.mcp.json` |
| Subagents | Isolated workers that return a summary | Accessibility audit, review pass | `.claude/agents/` |
| Hooks | Scripts that fire on events, every time | Lint and type-check after each edit | `.claude/settings.json` |
| Plugins | A bundle of the parts above | Carry your setup to the next repo or team | Installed with `/plugin` |

- Instructions are requests; hooks are enforcement. If something must happen every time, make it a hook.
- Add parts when a trigger appears. Same correction twice: CLAUDE.md. Same prompt three times: a skill. Must always happen: a hook. Second repo: a plugin.

### Adding a new source, tool, or agent

| You want to add | Slot | How |
| --- | --- | --- |
| A data source: research repo, analytics, tickets | Tools + Context | Its MCP server, plus a skill on how to use it well |
| A tool: browser, screenshots, component workshop | Tools | An MCP server, or a command-line tool the agent can run |
| Another agent or a specialist | Workers | A subagent definition, or that agent's MCP server |
| A rule that must always hold | Triggers | A hook |
| A new principle or standard | Context | CLAUDE.md or a rules file |

### Keeping it portable
- Keep rules in plain files, with AGENTS.md as the source of truth.
- Define each step by its input and output (frame in, screen out). Then you can swap whatever does the step.
- Every addition costs context. Prefer what loads on demand, and run `/context` to see usage.
- Add one thing at a time and compare against your last good result.
- Decide what runs without asking. Permission modes and allowed commands live in settings.

## Your toolbox

The tools change every few months; the standards underneath them carry over. Keep your rules and skills in those standards and any agent can use them.

### The portable layer
| Standard | What it connects | Read by |
| --- | --- | --- |
| [AGENTS.md](https://developers.openai.com/codex/concepts/customization) | Your rules to any agent | Codex natively; Claude Code can read it |
| Agent Skills (SKILL.md) | Your workflows to any agent | Claude Code (`.claude/skills`), Codex (`.agents/skills`) |
| MCP | Agents to tools and data | Nearly every agent and editor below |
| [ACP](https://zed.dev/docs/ai/external-agents) | Editors to agents | Zed, JetBrains, and others |

### The tools
| Tool | Type | Maker | Why learn it |
| --- | --- | --- | --- |
| Claude Code | Terminal agent | Anthropic | Deepest harness: skills, hooks, subagents, plugins |
| [Codex](https://developers.openai.com/codex/concepts/customization) | Terminal, app, IDE extension | OpenAI | Origin of AGENTS.md; common on teams |
| Gemini CLI | Terminal agent | Google | The reference agent for ACP |
| [Antigravity](https://antigravity.google/blog/introducing-google-antigravity) | Agent-first IDE | Google | Runs agents in parallel; you comment on their plans and screenshots |
| GitHub Copilot | Agent in VS Code and terminal | GitHub | The default at many companies |
| [Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623) (formerly Cursor) | AI editor plus terminal | SpaceX | Still widespread; learn it, don't depend on it |
| [Zed](https://zed.dev/docs/ai/external-agents) | Editor that hosts agents | Zed | Runs Claude, Codex, Gemini CLI, Copilot, and more side by side |

### How to set it up
- **Home base: [their editor].** [why it fits them]
- **One primary agent.** Go deep on one, Claude Code or Codex, until the harness feels natural.
- **Rules in AGENTS.md.** Make it the source of truth. A one-line CLAUDE.md containing `@AGENTS.md` points Claude Code at it.
- **One copy of each skill.** Keep skills in one folder and link it into each tool's skills folder.

### Your personal AGENTS.md
Repo rules live in each project's AGENTS.md. How agents work with you lives in one personal file that every agent reads. [Write it from their answers: editor, design canvas, component library, level, what they're comfortable with, what to explain, how they like responses. Keep "As we go deeper, assume I've absorbed what you already explained" and "When something is worth internalizing, say so once, briefly." End with the Session flow block and the PROGRESS.md import (rule 11).]

macOS/Linux commands to install it:
mkdir -p ~/.config/agents ~/.codex
(save the file as ~/.config/agents/AGENTS.md, then:)
ln -s ~/.config/agents/AGENTS.md ~/.codex/AGENTS.md          # Codex
echo "@~/.config/agents/AGENTS.md" >> ~/.claude/CLAUDE.md    # Claude Code

### Rotation exercise (from Phase 3 on)
- [ ] Same repo, same rules and skills, same task, two different agents
- [ ] Compare plan quality, rule adherence, component reuse, and how much you had to correct
- [ ] Note what each tool calls each harness part
- [ ] Keep a one-page toolbox note: which tool you reach for, and when

## Learning path (8 weeks)

Week 0 first, then four two-week phases. Rules come before building, so every prototype after Phase 2 follows your system. Use React for practice: most job posts and shadcn assume it. Each phase starts with its part of Setup (below).

The phases are fixed so everyone reaches the same Finish line. Inside them you choose your own screens, briefs, and principles; after them, Make it your own is entirely your call.

### Week 0 · Get your computer ready (about 1–2 hours, not counted in the 8 weeks)

| Names used | What it is | Where it lives |
| --- | --- | --- |
| `Projects` | The folder for everything in this guide | Your home folder |
| [`git-practice`] | [Only if git is new: a throwaway repo for the warm-up] | [`Projects/git-practice` and on GitHub] |

Before you start: a GitHub account, a paid Claude plan, and admin rights on your computer.

[OS-specific: terminal setup and one-time fixes]
1. [Install git] → check `git --version`
2. [Install Node.js LTS] → check `node -v` (20 or higher)
3. [Install their editor] → check its version
4. [Install the GitHub CLI] → check `gh --version`
5. [Install Claude Code] → check `claude --version`
6. Tell git who you are and set `main` as the default branch:
   - `git config --global user.name "Your Name"`
   - `git config --global user.email "you@example.com"`
   - `git config --global init.defaultBranch main`
7. Sign in to GitHub: `gh auth login` (answer GitHub.com, HTTPS, Yes to authenticate git, Login with a web browser)
8. Sign in to Claude Code: run `claude` once; it opens a browser to sign in. Type `/exit` to leave
9. Make the projects folder: [OS-specific]
[Git warm-up, if git is new (rule 3)]

**Done when:** every check command prints a version, `gh auth status` shows you're logged in, and `claude` opens without asking you to sign in.

**Then move to a Project** before Phase 1. Follow Keep going in a Project (below); it takes about 5 minutes.

### Phase 1 · Weeks 1–2 · Tool and project basics

| Names used | What it is | Where it lives |
| --- | --- | --- |
| `agentic-design-lab` | Your project: the folder, the GitHub repo, and the component playground | `Projects/agentic-design-lab` and on GitHub |
| `main` | The project's main branch | In the repo |
| `try-a`, `try-b` | Throwaway worktrees for the worktree exercise | `.claude/worktrees/` inside the project |

- [ ] Do Phase 1 setup: scaffold, run it, push to GitHub, open it in your editor, add your personal AGENTS.md, put it online
- [ ] Learn the controls: Plan mode (Shift+Tab), `/clear`, `/mcp`, Esc to interrupt, Esc twice to undo
- [ ] Learn git worktrees: one branch per agent session, side by side. Try it: in two terminal tabs run `claude -w try-a` and `claude -w try-b`, give each the same small change, compare, keep one by merging its branch (`git branch` lists the branch names), and delete the other
- [ ] Add a handful of components and restyle the theme yourself by editing the CSS variables in `src/index.css` ([shadcn theming](https://ui.shadcn.com/docs/theming)), so you know what the agent is working with
- [ ] Move into your editor fully: agents, scripts, and files in one window

**Ship:** a themed component playground on GitHub and live at its URL: one page that shows every component you added, in each variant and state, in light and dark.
**Done when:** the playground runs from a fresh clone, the live URL shows the latest version, and nothing on it uses a default shadcn color.

### Phase 2 · Weeks 3–4 · Set the ground rules

| Names used | What it is | Where it lives |
| --- | --- | --- |
| `agentic-design-lab` | Same project as Phase 1 | Same folder and repo |
| `starter-v1` | A tag marking your rules-and-theme starter | On GitHub, under Tags |

- [ ] Do Phase 2 setup: shadcn MCP server, Figma (read only), secret scanning, a first rules draft
- [ ] Write 3–5 design principles in plain language
- [ ] Write AGENTS.md: principles, component rules, token rules, quality bar, workflow
- [ ] Map your Figma variables to the theme variables. Use a file with variables: your own, a community file, or about 10 you create (background, foreground, primary, muted, border, radius). Have the agent read them through the Figma MCP server and propose the mapping as a table; approve every row. Figma stores color as hex or RGB and shadcn as OKLCH, so have the agent convert
- [ ] Learn the harness: read the harness table, then add one rules file in `.claude/rules/` that loads only for CSS files
- [ ] Write two skills, prototype-from-brief and design-review, and start component-map.md (Building design skills, below)

**Ship:** the same repo, tagged as your rules-and-theme starter (`git tag starter-v1 && git push --tags`), or copied into a GitHub template repo.
**Done when:** a fresh session follows your rules on a one-screen task without reminders.

### Phase 3 · Weeks 5–6 · Figma to prototype

| Names used | What it is | Where it lives |
| --- | --- | --- |
| `agentic-design-lab` | Same project | Same folder and repo |
| `checkout-screen` (and one branch per screen) | A branch for each screen you build | In the repo |

- [ ] Do Phase 3 setup: the type-check hook and a second agent
- [ ] Pick three screens: your own work (a redesign or personal project) or a community file. Current-employer work goes in a private repo only
- [ ] Write the screen-from-figma skill and test it on the first screen
- [ ] Decide navigation before building: approve `react-router` when the agent asks, or keep it to simple state-based views. With `react-router`, add the `vercel.json` rewrite from the Vite on Vercel docs so links to inner screens work on the live site
- [ ] Turn the three screens into a clickable prototype with real states. Mock data lives in `src/data/`, with realistic content
- [ ] Make the agent map each element to an existing component and list what it couldn't match; update component-map.md
- [ ] Add every correction you repeat to AGENTS.md

**Ship:** a coded prototype that matches a Figma flow, live at its URL.
**Done when:** every screen has empty, loading, and error states, the type check passes, and the deviation list is empty or explained.

### Phase 4 · Weeks 7–8 · Prompt to prototype

| Names used | What it is | Where it lives |
| --- | --- | --- |
| `agentic-design-lab` | Same project | Same folder and repo |
| `brief.md` | The written brief | Project root |
| `direction-a`, `direction-b` | Worktrees, one per design direction | `.claude/worktrees/` inside the project |
| `agentic-design-plugin` | Your setup packaged as a plugin: its own folder and repo | `Projects/agentic-design-plugin` and on GitHub |

- [ ] Write briefs with the template (Workflow, below)
- [ ] Ask for 2–3 directions as plans, pick one, then build. Run directions in parallel with `claude -w`
- [ ] Take the strongest direction into Figma: screenshot the build in each state and rebuild it by hand in Figma, then polish there. The agent never writes to Figma
- [ ] Rebuild the polished version from the frame with screen-from-figma, and compare it with the first build
- [ ] Do Phase 4 setup: package your setup as a plugin
- [ ] Write the case study: the brief, the directions, why you chose one, raw agent output beside your polished version, and the corrections you turned into rules

**Ship:** one case study that shows both paths, plus your setup packaged as a plugin you can take to any team. This is the last fixed phase: check the Finish line, then choose where to take it in Make it your own.
**Done when:** the plugin installs in a fresh repo and `/` lists your skills.

Run JavaScript practice through all four phases: have the agent explain code before you accept it. From Phase 3 on, add the rotation exercise.

## Setup

Claude Code is the worked example; the same steps map to Codex or Gemini CLI. Setup is split by phase: do each part when its phase starts. Week 0 installed everything; you need a Figma account by Phase 2. Keep component rules in CLAUDE.md or AGENTS.md, not in prompts, so swapping the component library is mostly one file.

When a step fails, paste the full error into Claude Code and ask it to explain the cause before it fixes anything.

### Phase 1 setup (about 45–60 minutes)
1. **Check the prerequisites.** Week 0 installed them. Run `git --version`, `node -v`, `gh --version`, and [their editor's version check]. If any fails, redo that Week 0 step.
2. **Check git knows who you are.** `git config --global --list` should show your name, email, and `init.defaultBranch=main`.
3. **Check Claude Code.** ([setup docs](https://code.claude.com/docs/en/setup)) `claude --version` prints a version, and `claude` opens without asking you to sign in.
4. **Scaffold the project.** ([shadcn Vite docs](https://ui.shadcn.com/docs/installation/vite)) The project is called `agentic-design-lab`.
   - Move to your projects folder: `cd ~/Projects` [OS-specific].
   - `npx shadcn@latest init -t vite` scaffolds a Vite project with shadcn in one step. When it asks for a project name, type `agentic-design-lab`. It creates a folder with that name.
   - `cd agentic-design-lab` to move into it. Every command from here on runs inside this folder.
   - Add components as needed: `npx shadcn@latest add button card input`
5. **See it run.** `npm run dev`, then open the localhost URL it prints. Ctrl+C stops it.
6. **Protect the repo before the first commit.** It will be public. Add these lines to `.gitignore`: `.env`, `.env.*`, `!.env.example`, `.claude/settings.local.json`.
7. **Commit and push to GitHub.** This creates the `agentic-design-lab` repo on GitHub, on the `main` branch.
   - `git init`
   - `git add -A`
   - `git commit -m "Scaffold"`
   - `gh repo create agentic-design-lab --public --source . --push`
8. **Open it in your editor.** Open the `agentic-design-lab` folder in [their editor], run `claude` in its terminal, and type `/mcp` to confirm it starts. The list is empty until Phase 2.
9. **Add your personal AGENTS.md and PROGRESS.md.** Save both files and run the install commands from Your toolbox → Your personal AGENTS.md. From here on, every Claude Code session opens with where you are and closes with what's next.
10. **Put it online.** ([Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite)) Hiring managers and clients click links; they don't clone repos. Sign in at vercel.com with your GitHub account, add a new project, import `agentic-design-lab`, and deploy with the Vite settings it detects. It gives you a public URL. From now on every push to `main` updates the live site, and each pull request gets its own preview link. Put the URL in the repo's About field on GitHub. Vercel's free plan is for personal, non-commercial projects and has usage limits; check them before you put client work on it.

You're done when the dev server runs, the repo is on GitHub, the live URL loads, and Claude Code starts inside your editor.

### Phase 2 setup (about 30 minutes)
11. **Connect the shadcn MCP server.** It lets the agent browse and install from the component catalog. ([shadcn MCP](https://ui.shadcn.com/docs/mcp)) In the project: `npx shadcn@latest mcp init --client claude`, then restart Claude Code.
12. **Connect Figma, read only.** ([Figma setup](https://help.figma.com/hc/en-us/articles/39888612464151)) `claude plugin install figma@claude-plugins-official`. Restart, type `/plugin`, open **Installed**, select **figma**, sign in, and click **Allow access**. Check your Figma plan's MCP limits before relying on it daily.
13. **Verify.** Run `claude` in the project and type `/mcp`. Both figma and shadcn should show as connected.
14. **Add secret scanning.** Ask Claude Code to install gitleaks and set it up as a git pre-commit hook, explaining each step. It blocks any commit that contains something that looks like a secret.
15. **Draft your rules.** Run `/init` for a first draft, then replace it with your own AGENTS.md (Workflow, below).

### Phase 3 setup (about 15 minutes)
16. **Add a type-check hook.** ([hooks guide](https://code.claude.com/docs/en/hooks-guide)) Add this to `.claude/settings.json` in the project. When the agent finishes a turn, it runs the type check; any errors go back to the agent to fix.
    {
      "hooks": {
        "Stop": [
          { "hooks": [ { "type": "command", "command": "npx tsc -b 1>&2 || exit 2" } ] }
        ]
      }
    }
    Test it: ask the agent to add a deliberate type error, and watch it get caught and fixed.
17. **Set up a second agent** for the rotation exercise: your editor's built-in agent, or [Codex](https://developers.openai.com/codex/concepts/customization) with your own OpenAI account. Both read the same AGENTS.md.

### Phase 4 setup (about 30 minutes)
18. **Package your setup as a plugin.** ([create a plugin](https://code.claude.com/docs/en/plugins/create)) The plugin is called `agentic-design-plugin` and gets its own folder next to the project.
    - Make the `agentic-design-plugin` folder with `.claude-plugin/plugin.json` (the manifest: name and description) at its root.
    - Copy in your `skills/`, `agents/`, and `hooks/hooks.json` (the same `hooks` block as in your settings file).
    - Test it from another repo: `claude --plugin-dir ~/Projects/agentic-design-plugin`, then type `/` and check your skills are listed.
    - Push it to its own GitHub repo, `agentic-design-plugin`, so any team can install it.

### Repo hygiene (public repo)
Publish it publicly; it is portfolio proof. Nothing in this setup puts a secret in the repo.
- The .gitignore lines (step 6) and gitleaks (step 14) cover accidental leaks.
- Only link Figma files you own or community files. No past-employer, current-employer, or client frames in a public repo.
- The live site is public too, even when the repo is private. Anything that can't be public stays off `main`.
- If a prototype ever needs a committed secret, encrypt it with SOPS and age. Not before.

## Terminal or desktop app

Same engine, same config: local desktop sessions read the same `~/.claude` and project `.claude` settings as the terminal. Build in the terminal; switch to the app when judging UI needs visuals. ([desktop docs](https://code.claude.com/docs/en/desktop), [CLI reference](https://code.claude.com/docs/en/cli-reference))

| Task | Terminal | Desktop app |
| --- | --- | --- |
| Review changes | `git diff` or your editor | Visual diff; comment on lines and send all at once |
| See the prototype | Dev server in another pane, your own browser | Browser pane runs the dev server; the agent checks its work with screenshots |
| Parallel directions | `claude -w <name>` per worktree, optionally `--tmux` | Worktree toggle per session |
| Permission modes | Shift+Tab cycles them | Mode selector |
| Resume work | `claude -c` or `claude -r <name>` | Session list |
| Scripted checks | `claude -p`, pipes, JSON output | Not available |

### A terminal session, start to finish
Shell: `git switch -c checkout-screen`, then `claude --permission-mode plan`.
Inside the session:
> /screen-from-figma https://www.figma.com/design/...?node-id=12-345   (read the plan, correct it, approve)
> !npm run dev                       # shell command without leaving the session
> Use @src/components/ui/sheet.tsx, not Card, for the summary panel
> Esc Esc                            # rewind a bad round
> /clear                             # fresh context for the next task
Shell again: `git diff`, then `git add -A && git commit -m "Checkout screen from Figma"`.
Parallel: `claude -w direction-a "Read brief.md and build direction A"` and the same for direction-b, one pane each.
One-shot review: `git diff main | claude -p "Review this diff against AGENTS.md. List violations only."`

Codex and Gemini CLI work the same way: start a session in the repo and it reads AGENTS.md. The commands differ; the loop doesn't.

## Workflow

Two inputs, one loop. A Figma frame or a written brief goes through the same plan, build, and review steps under the same rules. Figma stays your creative space; the agent never designs there. Off-spec builds go back with a reason. A prototype worth pushing further goes to Figma for polish, and the polished frame comes back in as a new input.

### Ground rules (AGENTS.md)
Save it as AGENTS.md, with a one-line CLAUDE.md containing @AGENTS.md. The Components section is the only part that changes when you swap component libraries.

# Project rules
## Principles
- [Your 3–5 design principles, e.g. "One primary action per screen"]
## Components
- Build only from src/components/ui (currently shadcn). Compose; don't fork.
- Missing a component? Name it and ask before adding it.
- No other UI libraries.
## Tokens
- Color, radius, spacing, and type come from theme variables. No raw hex or one-off values.
## From Figma
- Match layout, spacing, and hierarchy. Map every element to an existing component.
- List anything you couldn't match. If the frame is ambiguous, ask. Don't guess.
## Prototype quality
- Realistic content, no lorem ipsum. Empty, loading, and error states on every screen.
- WCAG 2.2 AA: semantic HTML, visible focus, a label on every input.
## Workflow
- Plan first and wait for my approval.
- After building, list deviations from the frame or brief.
- Ask before adding a dependency.

### Brief template (prompt to prototype)
Goal: what the user is trying to get done
User: who they are and their context
Screens: the views and how they connect
Must include: content, data, actions
Avoid: what's off-limits; which principles matter most here
Done when: what I'll check in review
[Add one filled-in example brief from their industry.]

### Habits
- One screen or flow per session; `/clear` between tasks.
- Link the exact Figma node, not the whole file.
- Plan mode first. Ask for options as plans, not builds.
- Correct with a reason. Repeat a correction twice and it goes in AGENTS.md.
- Commit before each round so you can roll back.
- Clean Figma files make clean code: named layers, auto layout, variables.
- When something fails, paste the full error and ask the agent to explain it before it fixes anything.

## Building design skills

A skill is a folder with a SKILL.md file: a description that tells the agent when to use it, then the steps it follows. The agent sees only descriptions until a skill is needed, so skills can hold long procedures without cluttering every session. ([skills docs](https://code.claude.com/docs/en/skills))

Example `.claude/skills/screen-from-figma/SKILL.md`:
---
name: screen-from-figma
description: Builds a prototype screen from a Figma frame with the project's component library. Use when the user shares a Figma link and asks to build, code, or prototype it.
argument-hint: [figma-link]
---
# Screen from Figma
1. Read the frame at $ARGUMENTS with the Figma MCP server.
2. Map each element to a component. Flag anything with no match.
3. Present the plan and wait for approval.
4. Build with src/components/ui and theme tokens only.
5. Add empty, loading, and error states.
6. Report every deviation from the frame.
Component names: see component-map.md.

Run it with `/screen-from-figma <link>`, or let the agent pick it up from the description.

| Skill | Kind | Job |
| --- | --- | --- |
| screen-from-figma | Action | Frame to coded screen |
| prototype-from-brief | Action | Brief to 2–3 planned directions, then build the chosen one |
| design-review | Subagent | Check a build against principles, tokens, and accessibility; return a list |
| design-principles | Reference | Your principles and patterns, loaded when relevant |
| component-map.md | Supporting file | Figma names to code components; the file you swap when your component library changes |

Example `.claude/skills/prototype-from-brief/SKILL.md`:
---
name: prototype-from-brief
description: Turns a written brief into 2–3 planned design directions, then builds the one the user picks. Use when the user shares a brief or asks for directions or options.
argument-hint: [brief-file]
---
# Prototype from brief
1. Read the brief at $ARGUMENTS. If any template field is missing, ask before planning.
2. Propose 2–3 directions as plans: layout, key components, how each serves the principles. No code yet.
3. Wait for the user to pick one.
4. Build it with src/components/ui and theme tokens only, with empty, loading, and error states.
5. Check it against the brief's "Done when" and report every gap.

Example `.claude/agents/design-review.md` (a subagent: it works in its own context and returns only its findings):
---
name: design-review
description: Reviews a built screen against AGENTS.md principles, theme tokens, and WCAG 2.2 AA. Use after a screen is built and before committing.
tools: Read, Grep, Glob
---
You are a design reviewer. Read AGENTS.md and the files you are pointed to. Check:
1. Every principle in AGENTS.md.
2. No raw hex or one-off values; tokens only.
3. Components come from src/components/ui.
4. Empty, loading, and error states exist.
5. WCAG 2.2 AA: semantic HTML, visible focus, a label on every input.
Return a numbered list of violations with file and line. No fixes, no praise.
Ask for it with "Use the design-review agent on src/pages/checkout". ([subagents docs](https://code.claude.com/docs/en/sub-agents))

Example `component-map.md`:
| Figma component | Code component | Variant mapping |
| --- | --- | --- |
| Button / Primary | `Button` | `variant="default"` |
| Button / Ghost | `Button` | `variant="ghost"` |
| Input / With label | `Label` + `Input` | none |
| Summary panel | `Sheet` | `side="right"` |

Writing them well:
- The description does the triggering. Lead with what it does, then when to use it.
- Keep SKILL.md short; move long reference into linked files.
- Write steps as instructions, not background.
- Add `disable-model-invocation: true` to anything with side effects, so only you can start it.
- Test in a fresh session, with and without the skill. Check that it triggers and that the output is right.
- Every correction you make to a skill's output is a revision to that skill.

## Plugging into any team

Teams use different stacks, but every setup is built from the harness parts above. Read theirs before changing anything, then add design where it is missing.
- [ ] Read `CLAUDE.md` and everything in `.claude/`: rules, skills, agents, settings
- [ ] Run `/mcp` to see what is connected; type `/` to see the available skills
- [ ] Find the component library, the tokens, and how Figma names map to code
- [ ] Run one small task end to end with their setup before proposing changes
- [ ] Learn how agent output gets reviewed: pull requests, preview links, design QA
- [ ] Contribute the design layer: principles, a design-review skill, a component map
- [ ] Keep personal preferences in `~/.claude/`, not the team repo

## Finish line

Everyone ends here, whatever experience or technical comfort they started with. When every box is ticked, the baseline is done.

- [ ] The component playground is live at its URL (Phase 1)
- [ ] `starter-v1` is tagged on GitHub (Phase 2)
- [ ] The Figma-to-prototype flow is live, every screen with empty, loading, and error states (Phase 3)
- [ ] The case study is published: brief, directions, raw agent output beside your polished version, the corrections you turned into rules, and live links (Phase 4)
- [ ] `agentic-design-plugin` installs in a fresh repo and `/` lists your skills (Phase 4)
- [ ] Each repo has a README that says what it is and links to its live site
- [ ] You have one paragraph that explains how you work with agents, ready for a portfolio, résumé, or intro call

| What you have | What it proves |
| --- | --- |
| Rules-and-theme starter | You can turn principles into rules an agent follows |
| Figma-to-prototype flow | Your static designs become working, testable software |
| Prompt-to-prototype case study | You explore fast in code and still finish with craft in Figma |
| Plugin | Your setup travels to any repo or team |

Show the corrections, not just the result. What the agent got wrong and how you caught it is the strongest signal.

## Make it your own

The finish line is the same for everyone; what comes after isn't. Pick one path, take it as far as it's useful, then pick another. Every path plugs into the same loop, the same rules files, and the same Project.

| Path | What you do | Start with |
| --- | --- | --- |
| Bring your own system | Swap shadcn for your company's or your own design system; the rules and skills carry over | The adoption checklist. Only the Components section of AGENTS.md and component-map.md change |
| Job search | Lead your portfolio with the case study and the live links | Send the one-paragraph workflow summary with every application |
| Take it to work | Run one real task at work through the workflow | Demo the Phase 3 prototype to your PM or design lead |
| Lead your team | Pilot it on one project with your setup as the shared plugin | Decide who owns the rules files and how agent output gets reviewed |
| Freelance | Offer working prototypes, not just files | A client-ready case study; client files only in private repos |
| Motion | Transition and animation specs your agent builds to, tuned in code | Add duration and easing tokens |
| Interaction | Richer prototypes with real state, gestures, and micro-interactions | Rebuild one Phase 3 screen with full interaction |
| Designing AI products | How an agent decides, shows uncertainty, and hands off to a person ([Thoughtworks](https://www.thoughtworks.com/insights/blog/experience-design/Product-design-in-the-age-of-AI-Designing-non-deterministic-systems)) | Prototype one AI feature with real loading and failure states |

[Put the path that matches their goal first and expand it (rule 9).]

## Keep going in a Project

Do this at the end of Week 0. One chat can't carry 8–12 weeks: it fills up and starts losing track. A Claude Project keeps this guide and your study rules in every new chat, so each session starts clean and still knows where you are.

1. In Claude, create a new Project called `Agentic Design Workflow`.
2. Add this guide to the Project's files: download it as Markdown (or copy all of it into a text file) and upload it.
3. Paste the block below into the Project's instructions.
4. Start a new chat in the Project for each session. Open with where you are ("Week 0 is done, starting Phase 1 setup"). From Phase 1 setup step 9 on, paste your PROGRESS.md instead.
5. When you finish a phase, re-upload the guide if you edited it, so the Project's copy stays current.

Companion instructions (paste into the Project's instructions):

    # Study companion: Agentic Design Workflow
    - My learning guide is in this Project's files. Use its exact phase and step names.
    - Open every reply about the guide with "Where you are: <phase> · <step> · <what's left>." If a step I started isn't done, name it first.
    - End with "Up next: <step> · <about how long> · <one line on what it sets up>."
    - If I paste PROGRESS.md, trust it over anything else. If you can't tell where I am, ask once.
    - When something fails, have me paste the full error, and explain the cause before fixing it.
    - Keep answers short. Assume I've absorbed what you already explained.

First message in the Project:

    I finished Week 0 and moved here from the chat that made my guide. Read the guide in this Project's files, confirm where I am, and walk me through Phase 1 setup step 1.

Messages for any session (paste PROGRESS.md first, from Phase 1 setup step 9 on):

| When | Send |
| --- | --- |
| Starting a session | Let's begin. Tell me where I am and walk me through the next step. |
| Checking progress | What's my current progress? What's done in this phase, what's open, and what's left before its Done when? |
| Coming back after a break | I'm back after a break. Remind me where I left off and what I need to finish first. |
| Stuck | I'm stuck on [step]. Here's the full error: [paste]. Explain the cause before we fix it. |
| Finishing a phase | I think I've finished [phase]. Check me against its Ship and Done when, then show me what's next. |
| Stopping for the day | I'm stopping here. Summarize what I did, update my progress, and tell me what's up next. |

## Sources
- [Claude Code setup](https://code.claude.com/docs/en/setup)
- [shadcn/ui Vite installation](https://ui.shadcn.com/docs/installation/vite)
- [shadcn MCP server](https://ui.shadcn.com/docs/mcp)
- [Figma MCP server setup for Claude Code](https://help.figma.com/hc/en-us/articles/39888612464151)
- [Figma MCP server guide (GitHub)](https://github.com/figma/mcp-server-guide)
- [Claude Code: extend with CLAUDE.md, skills, subagents, hooks, MCP, plugins](https://code.claude.com/docs/en/features-overview)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Codex customization: AGENTS.md, skills, MCP](https://developers.openai.com/codex/concepts/customization)
- [Zed external agents (ACP)](https://zed.dev/docs/ai/external-agents)
- [Introducing Google Antigravity](https://antigravity.google/blog/introducing-google-antigravity)
- [Cursor is now Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)

</base_guide>

Begin now: start Round 1, or, if Part 1 is already filled in, write their guide.
