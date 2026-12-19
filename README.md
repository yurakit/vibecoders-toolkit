# The Vibecoder's Toolkit 🧰

**The Claude Code repos we'd actually tell a mate to install. Sorted by the thing that's driving you mad, with one pick per problem, and a prompt that works out which ones *you* need.**

Hand-picked by Ship It With AI · last checked 19 Dec 2026 · we redo it every month

---

## hey 👋 read this bit first

We went through **300+** Claude Code repos so you don't have to. About **60** survived. For every problem there's **one pick** we'd start with, plus a few backups if our pick doesn't suit you.

Three rules before you dive in:

1. **Run the advisor first** (it's just below). It looks at your setup, asks a few quick click-to-answer questions and tells you the 2 or 3 things worth adding. Plus what to skip, and what to bin.
2. **One thing at a time.** Install it, use it for a few days. Not helping? Uninstall it. No guilt.
3. **Check what Claude can already do.** Half the "must-have tools" out there do stuff Claude Code has built in. We point those out as we go.

**What the little marks mean:**

- 🫡 **we use this ourselves.** It's in our actual setup or our video pipeline.
- 📄 **just text.** Instructions or markdown. Nothing runs. Safest.
- ⚙️ **runs code on your machine.** Read the install steps first.
- 🌐 **talks to an outside service.** Some of your stuff leaves your laptop.

---

## 🧭 the advisor: "ok but what do *I* need?"

**Quickest way:** open Claude Code in your project and paste this:

```
Hey, be my setup advisor for a sec. Don't install or change anything yet.

1. Have a quick look at my Claude Code setup: my CLAUDE.md files, ~/.claude/settings.json, the .claude folder in this project (skills, commands, agents, hooks), my MCP servers (run `claude mcp list`), and what this project is built with. If you spot API keys or passwords, don't show them, just tell me where they are.
2. Tell me in a few bullets what you found, and your best guess at what I'm building.
3. Ask me quick questions using your AskUserQuestion tool, so I can click the answers instead of typing. Don't type the questions as text. First call, 3 questions where I can tick several:
   - Daily pains: says "done" but isn't / hits my limit fast / forgets everything between chats / scared it'll delete or leak something
   - Build pains: my app looks AI-made / ignores how I want things done / big builds turn into spaghetti / too many Claude windows going
   - Goals: use my other apps / learn Claude Code properly / make content with it
   Second call, pick one each: who the project's for (check your guess with me: just for fun / side project to launch / real users), how much code I read (don't / roughly / I write code), my plan (Pro / Max / API / not sure), how often I hit the limit (never / sometimes / all the time).
   If I ticked 2+ pains, ask which one is worst. Put pains you saw evidence of first.
4. Then read this list: https://raw.githubusercontent.com/yurakit/vibecoders-toolkit/main/README.md
   Only look at the sections that match my answers. Start with each section's "our pick", and check if Claude Code can already do it before suggesting anything.
5. Give me: install now (max 3, exact link, plus one thing to try in the first 5 minutes), maybe later (and when), skip (one honest line why), and anything I should REMOVE because it costs more than it's worth.
```

**Fancier version (one command):** paste this into Claude Code:

```
/plugin install toolkit-advisor --marketplace yurakit/vibecoders-toolkit
```

Then type `/toolkit-advisor` (it might show up as `/toolkit-advisor:toolkit-advisor`), or just ask Claude "which tools should I add to my setup?". It already knows the whole list, tailors its questions to what it finds, and won't install a thing without asking. Needs a recent Claude Code. Older version? Copy the `skills/toolkit-advisor` folder into `~/.claude/skills/` instead.

---

## 🛡️ how we pick (and how not to get burned)

Honestly, we were nervous about this too. Anyone can make a repo, and stars can be bought. So nothing gets in unless it ticks **every** box:

- ⭐ **1,000+ stars**, so plenty of people have actually looked at it
- 🔄 **updated in the last 6 months**, because dead code doesn't get security fixes
- 🍼 **at least 3 months old**, because a brand-new repo with a sudden pile of stars is a classic scam move
- 🍴 **real forks**, at least 3% as many forks as stars (bought stars don't come with forks)
- 📦 **not archived, and it has a licence**
- 🚫 **nothing dodgy**: no "free unlimited Claude" hacks, stripped-down builds, leaked prompts or hacking packs

**Before you install ANYTHING, from anywhere:**

1. **Check the owner name.** Copycats with the same repo name under a different account are the #1 trick. Use the links here.
2. **Never paste `curl ... | bash` blind.** Ask Claude "what does this actually do?" first.
3. **Scan skills before adding them** with [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector).
4. **Less is more.** Every plugin can see your files. Keep the ones earning their spot.

---

# Part 1: the stuff that drives everyone mad

Start here. These are the problems we hear about most.

## 😤 "Claude says 'Done! ✅'... and it's not done"

You open the app and the button does nothing. Or the page is blank. Classic. The fix is letting Claude actually *look* at your app instead of just telling you it works.

> **👉 our pick: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)** ⚙️ · 41k⭐
> Claude opens your app in a real browser and clicks around like a user would. Made by Microsoft. Once you've seen Claude catch its own broken button, you won't go back.
> *The catch:* it uses tokens every time it looks at a page, so ask for it on important stuff, not every tiny change.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | you want Claude to see the console errors and network stuff too | does a similar job to our pick, so choose one | ⚙️ | 64k |
| [nizos/tdd-guard](https://github.com/nizos/tdd-guard) | you're into tests and want Claude forced to write one first | pointless if you don't do tests | ⚙️ | 2k |

## 🪫 "I hit my limit by lunchtime"

Nothing kills the vibe like "usage limit reached" halfway through a fix. Loads of your tokens go on junk: huge logs, long command output, Claude waffling on.

**Step zero (free, already built in):** type `/context` to see what's eating your context. Use `/clear` between unrelated tasks.

> **👉 our pick: [rtk-ai/rtk](https://github.com/rtk-ai/rtk)** 🫡 ⚙️ · 90k⭐
> Shrinks the output of everyday terminal commands before Claude reads it. They claim 60 to 90% fewer tokens on common commands. You set it up once and then forget it's there.
> *The catch:* it's a program on your machine, so read the install steps first.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [ccusage/ccusage](https://github.com/ccusage/ccusage) | you want to see where your tokens actually went (`npx ccusage`) | shows the problem, doesn't fix it | ⚙️ | 20k |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Claude's answers are too long. "why use many token when few token do trick" | answers get blunt (that's the point) | 📄⚙️ | 128k |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | you deal with big logs, JSON or files | fiddlier to set up | 🫡 ⚙️ | 82k |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | tool output keeps flooding your context | one more moving part | ⚙️ | 43k |
| [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud) | you like a live dashboard of what's going on | just for looking at | ⚙️ | 29k |
| [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) | you want boring jobs sent to cheaper models | your code goes to whichever provider you pick | 🫡 ⚙️🌐 | 39k |

*Also passed our checks:* [drona23/claude-token-efficient](https://github.com/drona23/claude-token-efficient) (one CLAUDE.md for short replies) · [getagentseal/codeburn](https://github.com/getagentseal/codeburn) (cost tracking across several AI tools)

## 🐠 "every new chat, Claude's got amnesia"

You explain the project. Again. And again. Two fixes: give Claude a memory, or give it a map of your code.

**Step zero:** a short, sharp CLAUDE.md does more than most memory tools. Run `/init` if you haven't got one, and keep it under a page.

> **👉 our pick: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** 🫡 ⚙️ · 163k⭐
> Turns your code, docs and configs into a map Claude can search, so it stops re-reading everything from scratch. It's in our own setup.
> *The catch:* it really shines on bigger projects. On a tiny app, a good CLAUDE.md is enough.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | you want Claude to remember what happened in past sessions | costs some tokens to summarise; stores a lot locally | ⚙️ | 123k |
| [upstash/context7](https://github.com/upstash/context7) | Claude keeps writing code for old versions of libraries | the docs come from Upstash's service | 🌐 | 67k |
| [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) | you want a code map that updates itself | similar job to our pick, so choose one | ⚙️ | 80k |
| [oraios/serena](https://github.com/oraios/serena) | your project is big and Claude keeps getting lost in it | overkill for small apps | ⚙️ | 32k |

## 😱 "what if Claude deletes something... or leaks my keys?"

Real fear, and it really happens. Audits keep finding vibe-coded apps with API keys and whole databases sitting wide open.

**Step zero:** Claude Code has a built-in `/security-review` command. Run it before every deploy. And `/rewind` (or Esc twice) rolls back Claude's edits if it goes rogue.

> **👉 our pick: [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)** 🫡 ⚙️ · 32k⭐
> Catches passwords and API keys in your code *before* they end up on GitHub. Around since 2018 and used everywhere. Set it to run on every commit and forget about it.
> *The catch:* none really. It occasionally flags something that isn't a secret.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) | you want the scary commands blocked (deleting folders, force-pushing, reading secret files) | now and then blocks something you actually wanted | ⚙️ | 2k |
| [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) | same idea, but you use databases, Docker or cloud stuff | pick this or cc-safety-net, not both | ⚙️ | 6k |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | you install skills or plugins from strangers (so, everyone) | run it on anything you didn't write | ⚙️ | 30k |

## 🟣 "my app looks like every other AI app"

Purple gradient, rounded cards, an emoji in every heading. People can spot it a mile off.

> **👉 our pick: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** 🫡 📄 · 143k⭐
> Drop a DESIGN.md into your project, modelled on the design system of a brand you like, and Claude builds to match. Just text, so nothing to go wrong.
> *The catch:* use it for inspiration. Don't straight-up clone a real brand's look for a real product.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | you want art direction plus a browser check against "generic AI page" | works best when you know the vibe you're after | 📄 | 131k |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | you want proper UI and UX know-how for web and mobile | big, so it loads a lot into context | 📄 | 165k |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | you just want the anti-"AI slop" rules | opinionated taste | 📄 | 71k |

---

# Part 2: level up how you build

For when the basics are sorted and you're building bigger things.

## 🙃 "Claude just does it its own way"

You ask for a button and get a whole new architecture.

**Step zero:** tell it in CLAUDE.md. Most "Claude ignores me" problems are a missing line in there.

> **👉 our pick: [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** 📄 · 242k⭐
> One CLAUDE.md built from Andrej Karpathy's notes on where AI coding goes wrong. Read it, steal the bits that fit, paste them into yours. Five minutes, zero risk.
> *The catch:* it's generic, so make it yours.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | you want Anthropic's official skills (front-end design, docs and more) | official, so the safest place to start with skills | 📄 | 210k |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Claude overbuilds everything | can go too minimal on big features | 📄 | 216k |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | you want proper engineering habits (tests, reviews, structure) | more "real dev" than "quick hack" | 📄 | 126k |

## 🍝 "fine for small stuff, then the big build turns into spaghetti"

Claude forgets the plan, rewrites things that worked, and you're 4 hours deep with nothing that runs.

**Step zero:** try plan mode first (Shift+Tab). For a lot of projects, that's all you need.

⚠️ **Only ever run ONE of these.** They overlap, and stacking them burns your tokens twice.

> **👉 our pick: [obra/superpowers](https://github.com/obra/superpowers)** 🫡 📄⚙️ · 341k⭐
> Makes Claude brainstorm with you, write a plan, then build in small, tested chunks with fresh helpers so it doesn't lose the plot. The most popular of the lot, and for good reason.
> *The catch:* it's slow on tiny tasks. Use plan mode for those.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) | you want phases, one state file and parallel tasks for long projects | 🫡 we use it on our big builds. The old GSD repo is archived, so use this one. Hungry for tokens | 📄⚙️ | 12k |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | you want "spec first" but light and easy to change | still adds some process | ⚙️ | 77k |
| [github/spec-kit](https://github.com/github/spec-kit) | you want GitHub's own spec-first toolkit | feels formal for a weekend project | ⚙️ | 156k |
| [garrytan/gstack](https://github.com/garrytan/gstack) | you want review, browser testing and a "don't delete my stuff" guard in one | built around one founder's way of working | ⚙️ | 145k |

*Also passed our checks, but heavy:* [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (a whole pretend dev team, overkill for most) · [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) (each build teaches the next) · [affaan-m/ECC](https://github.com/affaan-m/ECC) (huge all-in-one; take only the bits you need)

## 🪟 "I've got 4 Claude windows open and I've lost track"

> **👉 our pick: [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad)** ⚙️ · 9k⭐
> Run several Claude sessions side by side without them stepping on each other's files.
> *The catch:* lives in the terminal, AGPL licence.

**Also good:** [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) ⚙️ (a kanban board where every card is an agent) · [pingdotgg/t3code](https://github.com/pingdotgg/t3code) ⚙️🌐 (drive Claude from any computer or your phone, but lock it down, it's remote access)

## 🔌 "I want Claude to use my other apps"

> **👉 our pick: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** ⚙️ · 50k⭐
> Anthropic's own plugin directory. Look here before you go hunting anywhere else.
> *The catch:* not everything you want will be there yet.

**Also good:**

| Repo | Pick it if… | Heads up | | ⭐ |
|---|---|---|---|---|
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | you want Claude handling issues, PRs and repos | give it the smallest permissions you can | ⚙️🌐 | 35k |
| [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | you live in n8n | needs n8n running | ⚙️🌐 | 23k |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | you want desktop apps turned into commands Claude can use | 🫡 we use it. Powerful, so check what it can touch | ⚙️ | 75k |
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | you want to browse agents, hooks and MCPs in one place | cherry-pick, don't bulk install | ⚙️ | 35k |
| [wshobson/agents](https://github.com/wshobson/agents) | you want a big library of ready-made agents and commands | same deal: pick a few | 📄 | 44k |

---

# Part 3: go deeper

## 🤔 "honestly I don't really get how Claude Code works"

No shame. Most people use about 20% of it. Fixing this makes everything else on this page work better.

> **👉 our pick: [Anthropic Academy](https://anthropic.skilljar.com/) + [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** 📄 · 74k⭐
> Anthropic's free official courses (start with "Claude Code in Action"), then the best-practice repo for the habits that take you from "vibes" to stuff that actually works.
> *The catch:* the repo is long. Skim the headings and read what you need.

**Also good:** [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto) 📄 (visual, example-first, beginner friendly) · [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) 📄 (the giant reference, for looking things up) · [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) 📄 (directory of everything, not vetted like ours) · [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) ⚙️ (build a mini Claude Code to see how it works)

## 🎬 "I want to make videos and content with Claude"

This is literally the stack behind our Ship It videos. Yep, Claude helps make them.

> **👉 our pick: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** 🫡 ⚙️ · 110k⭐
> Write HTML, get an MP4. Claude can edit your footage or build videos from scratch. It's the engine behind our videos.
> *The catch:* it's a proper tool, so expect an afternoon of playing around before it clicks.

**Also good** (🫡 we use every one of these in our pipeline unless marked):

| Repo | What it's for | Heads up | | ⭐ |
|---|---|---|---|---|
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | videos made with React code | bigger companies need a paid licence | ⚙️ | 80k |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | type what you want, get a whole video | AGPL licence. Watch for copycat forks | ⚙️ | 90k |
| [openai/whisper](https://github.com/openai/whisper) | speech to text for captions | slow without a decent GPU | ⚙️ | 115k |
| [thewh1teagle/kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) | free voiceovers that run on your machine | fewer voices than paid tools | ⚙️ | 3k |
| [rany2/edge-tts](https://github.com/rany2/edge-tts) | Microsoft Edge's voices, no API key | unofficial use of Microsoft's service, so check the terms before using it commercially | ⚙️🌐 | 13k |
| [ACE-Music/ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | make music on your own machine | needs a beefy computer | ⚙️ | 16k |
| [docling-project/docling](https://github.com/docling-project/docling) | turn PDFs and docs into clean text | chunky install | ⚙️ | 72k |
| [adbar/trafilatura](https://github.com/adbar/trafilatura) | pull clean text out of web pages for research | play nice with sites' terms | ⚙️ | 7k |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 41 local editing tools (not in our pipeline yet) | all local, which we like | ⚙️ | 18k |
| [blader/humanizer](https://github.com/blader/humanizer) | strip the "written by AI" tells (not in our pipeline yet) | still read it yourself | 📄 | 82k |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | copywriting, SEO and growth skills (not in our pipeline yet) | marketing, not coding | 📄 | 67k |

## 🧪 bonus: not Claude Code, but we use it

[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) 🫡 ⚙️ · 274k⭐: a whole separate open-source agent that learns as you use it. Not an add-on, but worth a look if you're curious what else is out there.

---

## 🛠️ stuff we made

- **Toolkit Advisor** (`skills/toolkit-advisor`): the "what do I actually need?" thing from the top. More of our own tools will land here as we build them.

---

## 🚫 what didn't make it (and why)

A hand-picked list has to say no sometimes. Here's what we cut:

- **"Free unlimited Claude" hacks and stripped-down builds.** They can get your account banned, send your code through strangers' servers, or rip out safety rules. Hard no.
- **Leaked system prompts and hacking packs.** Not what this is for.
- **Giant "1,000+ skills" dumps.** Nobody can check what's in them, and that includes you.
- **Too new to trust yet.** A few hyped repos are under 3 months old. Some of them we even use ourselves. They'll get another look next month.
- **Dead or moved.** The original GSD repo moved to `open-gsd/gsd-core`. Anthropic's security-review GitHub Action hasn't been updated since February, so use the built-in `/security-review`.

Think we missed something good? Tell us in the comments on our latest video 👇

---

*Our raw vetting data (stars, forks, dates, licences) is in [`vetting/`](vetting/) if you want to check our homework. Licence: MIT.*

*The small print, said plainly: nobody pays us to include anything, and there are no affiliate links on this page. 🫡 means it's in our own setup or pipeline. Everything else passed our checks but hasn't necessarily been through our own projects. Star counts and activity were checked on 19 December 2026. Repos change fast, so always have a look yourself before installing.*
