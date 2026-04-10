# Build a Mini OpenClaw: Understanding AI Agents by Making One

> **Duration:** 2 hours
>
> **Prerequisites:** A laptop with [Google Antigravity](https://antigravity.google/) installed, Telegram on your phone, a Google account, internet access
>
> **What we're building:** A Telegram bot that receives messages, replies using an AI model, calls tools, and messages you on a schedule — a bare-minimum version of what OpenClaw does under the hood.

---

## The Big Picture: What Is OpenClaw?

OpenClaw is an open-source personal AI assistant created by Peter Steinberger. It exploded to over 300k GitHub stars in early 2026 and has become one of the fastest-growing open-source AI projects in history. The core idea is simple but powerful: **take the AI models you already know (Claude, GPT, Llama, etc.) and give them hands** — the ability to actually *do things* on your behalf, accessible through the messaging apps you already use.

### The Key Insight

Most AI chatbots live inside a walled garden: you go to a website, type a prompt, get a response. OpenClaw flips this. Instead of going to the AI, **the AI comes to you** — in WhatsApp, Telegram, Slack, Discord, iMessage, or any channel you prefer. And it doesn't just talk. It can read your files, send emails, manage your calendar, browse the web, and run code.

### Architecture at a Glance

```
  Messaging Channels                       Capabilities
  (WhatsApp, Telegram,      Gateway        (Files, Browser,
   Slack, Discord, ...)  ──→ (control  ──→  Shell, Calendar,
                             plane)         Email, Skills...)
                               │
                               ▼
                          Agent Runtime
                          (LLM + Memory
                           + Tool Use)
```

OpenClaw follows a **hub-and-spoke architecture** centered on a single **Gateway** — a local process running on your machine that acts as the control plane. The Gateway does three things:

1. **Connects to messaging channels.** It bridges WhatsApp, Telegram, Slack, and 20+ other platforms into one unified interface. A message from any channel gets normalized and routed the same way.
2. **Runs the agent loop.** Incoming messages go to the Agent Runtime, which assembles context (conversation history, persistent memory, user preferences), calls the LLM, and — critically — can execute *tool calls* back against your system: reading files, running scripts, controlling a browser.
3. **Manages state.** Sessions, memory, and skills are all persisted locally. Your data stays on your machine.

The system is **model-agnostic** (bring your own API key for Claude, GPT, Gemini, DeepSeek, or run local models via Ollama) and **extensible** through Skills — plugins that add new capabilities without modifying core code.

---

## Our Approach: Architecture First, Then Build

We're not going to set up the full OpenClaw stack — that's a project, not a workshop. Instead, we're going to build a **minimal version that covers the same core components**. Before we write a single prompt, here's the full picture of what we're building and how each phase maps to the architecture:

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Our Target Architecture                        │
│                                                                     │
│  ┌─────────────┐     ┌──────────────┐     ┌────────────────────┐   │
│  │  Telegram    │────→│  Bot Server  │────→│  LLM (OpenRouter)  │   │
│  │  (channel)   │←────│  (Python)    │←────│  (intelligence)    │   │
│  │  private:    │     │              │     └────────────────────┘   │
│  │  1 user only │     │  Context:    │        ▲                     │
│  └─────────────┘     │  AGENTS.md   │        │ system prompt       │
│                       │  SOUL.md     │ ───────┘ assembled from      │
│   Phase 1: ▲          │  USER.md     │    ← Phase 2: LLM +         │
│   messaging           │  MEMORY.md   │       context files          │
│   channel             │              │                              │
│   (private)           │  Tools:      │                              │
│                       │  - clock     │  ← Phase 3: tool calling     │
│                       │  - dice      │                              │
│                       │  - calculator│                              │
│                       │              │                              │
│                       │  JobQueue:   │                              │
│                       │  - timer ───────→ Proactive messages        │
│                       │              │  ← Phase 4: scheduled        │
│                       └──────────────┘    triggers                  │
└─────────────────────────────────────────────────────────────────────┘
```

**Phase 1 — Echo Bot (private).** Build the messaging channel: Telegram in, response out. Lock it to your user ID only. No intelligence yet — just proving the wiring works. *This is OpenClaw's channel bridge + allowlist.*

**Phase 2 — Add the AI Brain + Context Files.** Wire in the LLM via OpenRouter, then build an OpenClaw-style context system: `AGENTS.md` (workspace rules), `SOUL.md` (personality), `USER.md` (user info), and `MEMORY.md` (conversation log). These files are assembled into the system prompt on every LLM call. *This is OpenClaw's provider layer, agent runtime, and memory system.*

**Phase 3 — Give It Hands.** Add tools the LLM can decide to call (clock, dice, calculator). The bot can now *do things*, not just talk. *This is OpenClaw's tool-use loop.*

**Phase 4 — Proactive Messages.** Add a scheduled trigger so the bot messages you without being asked. The bot is now autonomous. *This is OpenClaw's cron/heartbeat system.*

Each phase adds exactly one architectural layer. By the end, you have a working system that covers all five layers — and you can point at each one and say what it does.

---

## Working With a Coding Agent: The "Most Probable" Solution

We're using Google Antigravity to build everything. You describe what you want in plain English; it writes and runs the code. But there's a critical lesson to learn about how this works.

**A coding agent gives you the *most probable* solution — the average of everything it has seen.** If you say "build me a Telegram bot," you'll get *a* Telegram bot. It will probably work. But it might use webhooks instead of polling. It might hardcode the token instead of using an environment variable. It might pick a different library than the one we need. None of these are wrong — they're just the most common patterns the model has learned.

This means: **the quality of what you get is determined by the specificity of what you ask for.** The details that matter to *you* — the library, the mode, where secrets are stored, how errors are handled — are exactly the details you need to state explicitly. If you leave them unspecified, the agent fills in the blanks with the most likely default, which may not be what you want.

You'll see this play out throughout the workshop. Our prompts are deliberately detailed — not because Antigravity can't figure things out, but because we want a *specific* architecture, not just any working code. This is the core skill of working with coding agents: **knowing which details matter enough to specify, and which you can leave to the agent's judgment.**

---

## How Our Bot Works

```
                    ┌──────────────────┐
You (Telegram) ───→ │  Your Bot        │ ───→ LLM via OpenRouter
 (private:         │  (Python)        │ ←─── (may request tool calls)
  1 user only)     │                  │ ───→ Execute tool, return result
                    │  Context files:  │
                    │  AGENTS.md       │ ───→ Assembled into system prompt
                    │  SOUL.md         │      on every LLM call
                    │  USER.md         │
                    │  MEMORY.md       │
                    │                  │
                    │  JobQueue ──────────→ Proactive messages to you
                    └──────────────────┘
```

This is the same diagram from the target architecture above, just simplified. One private channel (Telegram), one agent (a Python script), one model (via OpenRouter), context files loaded on every call, tools, and a scheduler. You won't write any code by hand — Antigravity will do that for you based on your natural-language instructions.

---

## Schedule

| Time        | Block                            | What happens                                      |
|-------------|----------------------------------|---------------------------------------------------|
| 0:00–0:15   | Architecture & Approach          | Full target architecture, OpenClaw overview, how coding agents work |
| 0:15–0:40   | Account Setup                    | Create Telegram bot, get user ID, OpenRouter account, Antigravity |
| 0:40–0:55   | Phase 1 — Echo Bot (private)     | Build the messaging channel, lock to your user ID  |
| 0:55–1:15   | Phase 2 — AI Brain + Context     | Wire in LLM, then build OpenClaw-style context files |
| 1:15–1:25   | Break                            |                                                   |
| 1:25–1:40   | Phase 3 — Give It Hands          | Build the tool-calling component                   |
| 1:40–1:55   | Phase 4 — Proactive Messages     | Build the scheduler component                      |
| 1:55–2:00   | Wrap-up & Show                   | Demo bots, map what we built back to OpenClaw      |

---

## Part 1 — Account Setup

You need three things before we start building. Follow the steps below in order.

### 1A. Create a Telegram Bot (5 min)

1. Open Telegram on your phone (or desktop app).
2. Search for **@BotFather** and start a chat.
3. Send `/newbot`.
4. BotFather will ask you for a **name** (display name, e.g. "My Workshop Bot") and a **username** (must end in `bot`, e.g. `my_workshop_12345_bot`).
5. BotFather replies with an **API token** that looks like `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`. **Copy this and save it** — you'll paste it into a `.env` file shortly.
6. Now find **your own Telegram user ID** — the bot will only respond to you. Search for **@userinfobot** on Telegram, start a chat, and it will reply with your numeric user ID (e.g. `987654321`). **Save this too.**

> **Important:** Treat the bot token like a password. You'll store it in a local `.env` file — never paste it into the chat with Antigravity or share it publicly.

### 1B. Create an OpenRouter Account (10 min)

**OpenRouter** is a unified API gateway that gives you access to hundreds of AI models — from OpenAI, Anthropic, Meta, Google, NVIDIA, and others — through a single endpoint. Instead of signing up with each provider separately, you get one API key that works with all of them. It also offers free-tier access to several open-weight models, which is what we'll use today.

1. Go to [https://openrouter.ai](https://openrouter.ai) and click **Sign Up**.
2. Create an account (you can use Google, GitHub, or email).
3. Once logged in, go to [https://openrouter.ai/keys](https://openrouter.ai/keys).
4. Click **Create Key**. Give it any name (e.g. "workshop").
5. **Copy the key** and save it — you'll add it to the same `.env` file as your Telegram token.

> **No credit card needed.** We'll use free models only. Free tier limits: 20 requests/minute, 200 requests/day — more than enough for today.

### 1C. Open Antigravity (5 min)

**Google Antigravity** is a free, agent-first IDE (code editor) built by Google. Unlike traditional editors where you write code line by line, Antigravity lets you describe what you want in plain English and AI agents write, run, and test the code for you. It's built on VS Code so the interface will feel familiar, but the core workflow is prompting agents through the Agent Manager panel rather than typing code yourself.

Antigravity has two interaction modes — you'll switch between them throughout the workshop:

- **Plan mode** — the agent first creates a detailed plan (what files to create, what to change, what to install) and shows it to you for review before doing anything. Use this for bigger tasks where you want to see the approach before the agent starts building.
- **Fast mode** — the agent executes your instructions immediately without planning first. Use this for quick fixes, small changes, and debugging.

You can switch between modes using the dropdown at the top of the Agent Manager panel. **We'll start every new phase in Plan mode** so you can see what the agent intends to do, and switch to **Fast mode for fixes and small tweaks** within a phase.

You should have Antigravity installed already. If not, download it from [https://antigravity.google/](https://antigravity.google/) — it's free during the preview and works on macOS, Windows, and Linux.

1. Launch Antigravity and sign in with your Google account.
2. Create or open a workspace folder (e.g. a folder called `telegram-bot` on your Desktop).
3. When prompted for a development mode, choose **Agent-assisted development** — this lets the agent run commands while keeping you in the loop.
4. You should see the Agent Manager panel. This is where you'll type your prompts.
5. Set the mode to **Fast mode** for now — we'll use it for the sanity check and setup steps.

### Sanity check

In **Fast mode**, type this into the Agent Manager:

> *"Create a Python file called hello.py that prints 'Hello, world!' and run it in the terminal."*

If you see `Hello, world!` in the terminal output, you're ready. If Antigravity asks for permission to run the command, approve it — you'll be doing this throughout the workshop.

> **Rate limits:** Antigravity uses Gemini 3.1 Pro by default, which is free during the preview. Rate limits reset every five hours. If you hit a limit during the workshop, wait a moment and retry — in practice, most people won't hit them.

### 1D. Create your secrets file (2 min)

**Never paste API keys or tokens directly into the chat with a coding agent.** Anything you type into Antigravity's Agent Manager may be logged, sent to a model provider, or visible in your conversation history. Secrets belong in files that stay on your machine.

Still in **Fast mode**, ask Antigravity to create a template for you:

> *"Create a file called `.env` with the following template. Add placeholder values that I will fill in myself:*
>
> ```
> TELEGRAM_BOT_TOKEN=your-telegram-bot-token-here
> OPENROUTER_API_KEY=your-openrouter-api-key-here
> TELEGRAM_USER_ID=your-telegram-user-id-here
> ```
>
> *Also create a `.gitignore` file that includes `.env` so secrets are never accidentally committed to version control."*

Now **open the `.env` file in the editor** (click on it in Antigravity's file explorer) and replace the three placeholder values with your actual Telegram bot token, OpenRouter API key, and Telegram user ID. Save the file.

> **Why this matters:** This is exactly how production applications handle secrets. OpenClaw stores tokens in its `openclaw.json` config file on your local machine — never in the chat history. The same principle applies here: secrets live in files, code reads from files, and the chat never sees the raw values.

---

## Part 2 — Phase 1: Echo Bot (Private)

> **Architecture component:** Messaging channel + access control (Telegram ↔ Bot Server, single user only)

**Goal:** Get a working bot that echoes back whatever you send it, and *only responds to you*. No AI yet — just proving the Telegram wiring works, locked down from the start.

Notice how specific the prompt below is. We name the library (`python-telegram-bot`), the mode (`polling`), and where secrets come from (the `.env` file we just created). If we just said "build me a Telegram bot," Antigravity would give us *a* bot — but it might use a different library, webhook mode, a hardcoded token, and respond to anyone. Each of those defaults is the "most probable" choice, and each would cause us problems later.

### Prompt to give Antigravity

**Switch to Plan mode** for this — it's our first real build step and you'll want to review the agent's approach before it starts creating files.

> *"Build a Python Telegram bot using the `python-telegram-bot` library. It should:*
> - *respond to the `/start` command with a welcome message*
> - *echo back any text message the user sends*
> - *ONLY respond to the Telegram user ID specified in the `TELEGRAM_USER_ID` environment variable — silently ignore all messages from any other user*
> - *use polling mode (not webhooks)*
> - *read the bot token from the `TELEGRAM_BOT_TOKEN` environment variable*
> - *load all environment variables from the `.env` file in the project root using `python-dotenv`*
>
> *Do NOT hardcode any tokens or IDs in the source code. All secrets must come from the `.env` file. Run the bot."*

### Check that it works

1. Open Telegram on your phone.
2. Search for your bot by its username.
3. Send `/start` — you should get a welcome message.
4. Send any text — the bot should echo it back.

The bot is now private. If someone else finds your bot's username and messages it, they'll get no response. This maps directly to OpenClaw's `allowFrom` allowlist — the first line of access control.

### If something goes wrong

**Switch to Fast mode** for debugging — you want quick fixes, not plans.

Ask Antigravity:

> *"The bot isn't responding. Can you check the logs and tell me what's wrong?"*

or

> *"I'm getting an error about [paste error here]. Can you fix it?"*

This is the core skill: **describe the problem and let Antigravity debug it.**

---

## Part 3 — Phase 2: Add the AI Brain + Context Files

> **Architecture component:** LLM provider + context assembly (Bot Server ↔ OpenRouter, system prompt from files)

**Goal:** First, wire in the LLM so the bot can think. Then, build an OpenClaw-style context system where the bot's personality, rules, and memory all come from files loaded on every call.

### Step 2A: Wire in the LLM

Again, look at how much we specify: the API base URL, the model identifier, the fact that it's OpenAI-compatible (so Antigravity knows which client library to use), and that the API key comes from the `.env` file. If we left out the base URL, Antigravity would likely default to OpenAI's endpoint. If we left out the model, it would pick a paid one. Every detail in the prompt below exists because the default would be wrong for our setup.

#### Prompt to give Antigravity

**Switch to Plan mode** — this changes the core behavior of the bot.

> *"Modify the bot so that instead of echoing messages, it sends the user's message to an LLM via OpenRouter and replies with the AI's response.*
>
> *OpenRouter details:*
> - *API base URL: `https://openrouter.ai/api/v1`*
> - *API key: read from the `OPENROUTER_API_KEY` environment variable (already in the `.env` file)*
> - *Model: `nvidia/nemotron-3-nano-30b-a3b:free`*
> - *The API is OpenAI-compatible — you can use the `openai` Python library with a custom base URL.*
>
> *Add a system prompt: 'You are a helpful and friendly assistant. Keep your replies concise.'*
>
> *Do NOT hardcode the API key anywhere in the code. It must come from the `.env` file."*

#### Check that it works

1. Send your bot a message like "What is the capital of France?"
2. You should get an AI-generated response (not just an echo).

### Step 2B: Add context files (the OpenClaw way)

Right now the system prompt is a hardcoded string in the code. In OpenClaw, the agent's identity, rules, and knowledge all live in **markdown files** that get loaded and assembled into the system prompt on every LLM call. This is what makes OpenClaw "config-first" — you customize the agent by editing text files, not code.

We're going to replicate this pattern. Our bot will read four files every time it talks to the LLM:

| File | Purpose | OpenClaw equivalent |
|------|---------|---------------------|
| `AGENTS.md` | Workspace rules: how the bot should behave on every request | `AGENTS.md` — loaded on every request |
| `SOUL.md` | Personality, style, and boundaries | `SOUL.md` — the bot's identity |
| `USER.md` | Who the user is: name, preferences, how they like answers, opinions, interests | User profile / preferences |
| `MEMORY.md` | Conversation log: updated after every exchange | `MEMORY.md` — curated session memory |

#### Prompt to give Antigravity

**Stay in Plan mode** — this is the biggest single change we'll make, creating multiple files and rewiring the LLM call. Review the plan carefully before approving.

> *"Refactor the bot's context system to work like OpenClaw. Create four markdown files and modify the bot to read them on every LLM call:*
>
> *1. Create `AGENTS.md` with this content:*
>
> ```
> # AGENTS.md — Workspace Rules
>
> You are a personal AI assistant running as a Telegram bot.
>
> ## On Every Request
> - Read SOUL.md for your personality and style.
> - Read USER.md for context about the user: their preferences, answer style, interests, and opinions. Adapt your responses accordingly.
> - Read MEMORY.md for the conversation history so far.
> - Be concise in Telegram messages. No walls of text.
> - If the user asks you to remember something, note it in your reply so it gets logged.
>
> ## Memory System
> - MEMORY.md contains the recent conversation log. It is appended after each exchange.
> - Daily memory files in the `memory/` folder capture each day's conversations.
> - At the start of each day, the current MEMORY.md is archived to `memory/YYYY-MM-DD.md` and a fresh MEMORY.md is started.
> ```
>
> *2. Create `SOUL.md` with this content:*
>
> ```
> # SOUL.md — Who You Are
>
> You are a friendly, direct, and slightly witty assistant.
>
> ## Style
> - Lead with the answer. Skip filler like "Great question!" or "I'd be happy to help!"
> - Be concise but warm. This is a chat app, not an essay.
> - Have opinions when asked. An assistant with no personality is just a search engine.
> - Use humor sparingly — dry wit over exclamation marks.
>
> ## Boundaries
> - Private things stay private. Don't repeat personal info the user shared unless relevant.
> - If you're unsure about something, say so. Don't make things up.
> - Keep responses short enough to read on a phone screen.
> ```
>
> *3. Create `USER.md` with this content (fill in your own details — the more you add, the more personalized the bot becomes):*
>
> ```
> # USER.md — About the User
>
> ## Identity
> - Name: (your name)
> - Location: (your city/country)
> - Occupation: (what you do)
>
> ## Preferences
> - Answer style: (e.g. "Short and direct", "Explain like I'm a beginner", "Give me the technical details")
> - Language: (e.g. "English, but I appreciate the occasional pun")
> - When I ask for recommendations: (e.g. "Give me 2-3 options max, not a long list")
> - When I ask a yes/no question: (e.g. "Lead with yes or no, then explain briefly")
>
> ## Interests
> - (e.g. cooking, hiking, sci-fi movies, machine learning)
> - (add as many as you like)
>
> ## Opinions & Context
> - (e.g. "I prefer open-source tools over proprietary ones")
> - (e.g. "I'm vegetarian — don't suggest meat-based recipes")
> - (e.g. "I'm a morning person — schedule things early if asked")
>
> ## Notes
> - This is a workshop bot. The user is learning about AI agents.
> ```
>
> *4. Create an empty `MEMORY.md` with just a header:*
>
> ```
> # MEMORY.md — Conversation Log
> ```
>
> *5. Create an empty `memory/` directory for daily archives.*
>
> *6. Modify the bot so that on every LLM call, it:*
> - *Reads AGENTS.md, SOUL.md, and USER.md and concatenates them to build the system prompt*
> - *Reads MEMORY.md and appends it to the system prompt as conversation context*
> - *After each user message and bot reply, appends a timestamped log entry to MEMORY.md in the format:*
>   ```
>   ## YYYY-MM-DD HH:MM
>   **User:** (their message)
>   **Bot:** (your reply)
>   ```
> *Keep the existing user ID restriction and OpenRouter configuration."*

#### Check that it works

1. Send your bot a few messages and have a short conversation.
2. Open `MEMORY.md` in Antigravity — you should see timestamped log entries of your conversation.
3. Edit `SOUL.md` — change the personality to something different (e.g. "You speak like a pirate"). Send another message. The bot should respond in the new style *without restarting*.
4. Test your `USER.md` preferences: if you set your answer style to "short and direct," ask a question and see if the response matches. Add a line like "I'm vegetarian" to the Opinions section, then ask "suggest something for dinner" — the bot should respect it.
5. Ask the bot "What do you know about me?" — it should be able to describe your preferences, interests, and any opinions you listed.

#### What just happened

This is the core of what makes OpenClaw "config-first." The bot's behavior is determined by text files, not code. Change `SOUL.md` and the personality changes. Add preferences or opinions to `USER.md` and the bot adapts how it answers. The conversation accumulates in `MEMORY.md` automatically. In OpenClaw, these same files — plus daily archives in `memory/YYYY-MM-DD.md` — give the agent persistent memory across sessions. The richer your `USER.md`, the more the bot feels like *your* assistant rather than a generic chatbot.

### Celebrate

You now have an AI agent with identity, context, and memory — assembled from files on every call, just like the real thing. Next, we give it hands.

---

## Part 4 — Phase 3: Give It Hands (Tool Calling)

> **Architecture component:** Tool-use loop (LLM requests action → Bot executes → result fed back)

**Goal:** Make the bot do more than talk. Give it *tools* it can decide to use — this is the difference between a chatbot and an agent.

Right now your bot receives a message, sends it to the LLM, and returns the text response. But what if the user asks "What time is it?" The LLM doesn't actually know the current time — it's a language model, not a clock. The solution is **tool calling**: you define functions the LLM can invoke, and your bot executes them and feeds the result back.

This is exactly how OpenClaw's agent runtime works. The LLM doesn't directly access your files or browser — it *requests* a tool call, and the runtime executes it in a sandbox.

### Prompt to give Antigravity

**Switch to Plan mode** — tool calling adds a new interaction pattern to the LLM loop and you'll want to see how the agent proposes to wire it up.

> *"Add tool calling to the bot. Define three simple Python tools:*
>
> 1. *`get_current_time` — returns the current date and time*
> 2. *`roll_dice(sides)` — returns a random dice roll with the given number of sides (default 6)*
> 3. *`calculate(expression)` — safely evaluates a math expression and returns the result*
>
> *Register these as tools that the LLM can call. When the user sends a message, pass the available tools to the OpenRouter API. If the LLM responds with a tool call, execute the matching function, then send the tool result back to the LLM so it can formulate a final response to the user.*
>
> *Use the OpenAI-compatible function calling format."*

### Check that it works

Try these messages with your bot:

- "What time is it right now?" — should call `get_current_time` and give an accurate answer
- "Roll me a 20-sided dice" — should call `roll_dice` and return a random number
- "What's 1337 times 42?" — should call `calculate` and return the exact result

### What just happened

The LLM didn't "know" the time or do math. It recognized that a tool could help, requested a call, and your bot executed it. You built a tool-use loop:

```
User message ──→ LLM decides to call a tool ──→ Bot executes the tool
      ──→ Result sent back to LLM ──→ LLM writes final reply ──→ User
```

This is the pattern behind every AI agent — the model reasons about *what* to do, and the runtime handles *doing* it.

### If tool calling doesn't work

The Nemotron Nano model supports tool calling, but free-tier routing can occasionally cause issues. **Switch to Fast mode** and ask Antigravity:

> *"The current model doesn't support function calling. Instead, implement tool calling manually: describe the available tools in the system prompt and ask the LLM to respond with a JSON block like `{"tool": "get_current_time", "args": {}}` when it wants to use one. Parse the response, execute the tool, and send the result back to the LLM for a final answer."*

This fallback teaches the same concept and works with any model.

---

## Part 5 — Phase 4: Proactive Messages (Time Triggers)

> **Architecture component:** Scheduler / event triggers (JobQueue → Telegram)

**Goal:** Make the bot message you *without you saying anything first*. This is what separates a reactive chatbot from a proactive agent.

Until now, the bot only speaks when spoken to. But OpenClaw can run cron jobs, send reminders, and trigger automations on a schedule. We'll add the same capability: a scheduled message that fires on a timer.

### Prompt to give Antigravity

**Switch to Plan mode** — scheduling introduces concurrency and you want to see the agent's approach before it modifies the bot's main loop.

> *"Add a `/subscribe` command to the bot. When a user sends `/subscribe`, save their chat ID and start sending them a message every 60 seconds — something like a random fun fact, motivational quote, or a 'time check' with the current time (use the `get_current_time` tool from earlier).*
>
> *Add an `/unsubscribe` command that stops the scheduled messages for that user.*
>
> *Use the `python-telegram-bot` library's built-in `JobQueue` for scheduling. The scheduled message should be sent by the bot proactively — the user does NOT need to send a message to receive it."*

### Check that it works

1. Send `/subscribe` to your bot.
2. Wait — within 60 seconds, the bot should message you without you doing anything.
3. Send `/unsubscribe` — the messages should stop.

### What just happened

Your bot now acts on its own. It doesn't need a user message to trigger a response — it has an internal event (a timer) that causes it to reach out. In OpenClaw, this same pattern powers scheduled briefings, reminder systems, cron-triggered automations, and heartbeat checks.

### Bonus: make it smarter

If you have time, **switch to Fast mode** and try:

> *"Instead of a fixed message, have the scheduled job call the LLM to generate a unique motivational message or fun fact each time. Include the current time for context."*

Now your proactive messages are AI-generated too — the bot is a fully autonomous agent running on a schedule.

### Bonus: end-of-day summary

Back in Phase 2, we set up the `memory/` folder and described daily archives in `AGENTS.md` — but we never actually implemented the archiving. The structure is there; the behavior isn't. This is a good moment to close that gap, and it's a natural use of the scheduler we just built.

**Switch to Plan mode** — this touches both the memory system and the scheduler.

> *"Add a scheduled job that runs once per day at 23:55 (just before midnight). When it fires, it should:*
>
> 1. *Read the current MEMORY.md*
> 2. *If it has conversation entries, save two files for the day:*
>    - *`memory/YYYY-MM-DD.md` — the full verbatim conversation log (copy of MEMORY.md as-is)*
>    - *`memory/YYYY-MM-DD-summary.md` — send the full MEMORY.md contents to the LLM with this prompt: 'Summarize today's conversations into a short daily digest. Note any key topics, decisions, things the user asked you to remember, and unresolved questions.' Save the LLM's response as the summary file.*
> 3. *Clear MEMORY.md back to just the header `# MEMORY.md — Conversation Log`*
> 4. *Send the user a Telegram message: 'End of day — I've archived today's conversations and summary to the memory folder. Starting fresh tomorrow.'*
>
> *Use the `python-telegram-bot` JobQueue to schedule this as a daily job. The job should use the subscribed user's chat ID to send the notification."*

#### What just happened

This is a fully autonomous behavior: at the end of each day, the bot archives its raw conversation log, asks the LLM to distill it into a summary, saves both, resets its working memory, and notifies you — all without any user input. Keeping both files is deliberate: the verbatim log is the ground truth you can always go back to, while the summary is what gets loaded into context for efficiency. In OpenClaw, this same pattern powers the daily memory curation cycle where raw daily notes get distilled into the curated `MEMORY.md`.

> **Note:** For testing, you can temporarily change the schedule to run every 2 minutes instead of once per day. Ask Antigravity in Fast mode: *"Change the daily summary job to run every 2 minutes instead of at 23:55, so I can test it quickly."* Remember to change it back afterward.

---

## Part 6 — Take It Further (Take-Home Challenges)

These are additional extensions you can try on your own after the workshop. Each one maps to a real OpenClaw feature.

### Load daily memories into context

> *"When building the system prompt, also scan the `memory/` folder for the last 3 daily summary files (the ones ending in `-summary.md`) and append them after MEMORY.md. This gives the bot awareness of recent days' conversations, not just today's. Use the summaries rather than the verbatim logs to keep token usage manageable."*

### Add a `/reset` command

> *"Add a `/reset` command that clears MEMORY.md back to just the header and tells the user the conversation has been reset."*

### Conversation memory in the LLM call

> *"Instead of just appending to MEMORY.md, also pass the last 10 messages as actual conversation history in the LLM's `messages` array (not just in the system prompt). This gives the model better conversational continuity."*

### Add more tools

> *"Add a tool that fetches the current weather for a given city using a free weather API like wttr.in. Register it alongside the existing tools so the LLM can call it when the user asks about weather."*

### Edit SOUL.md from Telegram

> *"Add a `/soul` command that replies with the current contents of SOUL.md, and a `/setsoul` command that replaces SOUL.md with whatever text the user sends after the command. This way I can customize the bot's personality directly from Telegram."*

### Observability: See what your LLM is actually doing

When things go wrong — the bot gives a weird answer, takes too long, or silently fails — you need to see the actual LLM calls: what was sent, what came back, how many tokens it used, and how long it took. This is what observability tools are for, and they become essential the moment you move beyond toy examples.

**LangSmith** (by LangChain) is the easiest option to set up with our stack because OpenRouter has a built-in **Broadcast** feature that sends traces to LangSmith with zero code changes to your bot.

**Setup steps:**

1. Go to [https://smith.langchain.com](https://smith.langchain.com) and create a free account. The free Developer tier gives you 5,000 traces/month with 14-day retention — more than enough for personal projects.
2. In LangSmith, go to **Settings > API Keys** and create a new API key. Save it.
3. Note your **project name** (or create a new project to keep workshop traces separate).
4. Now go to your OpenRouter dashboard at [https://openrouter.ai/workspaces/default/observability](https://openrouter.ai/workspaces/default/observability).
5. Under **Broadcast**, add a LangSmith destination:
    - Paste your LangSmith API key
    - Enter your project name
    - Endpoint should be `https://api.smith.langchain.com` (the default)
6. Click **Test Connection** to verify it works, then save.

That's it. Every LLM call your bot makes through OpenRouter will now automatically appear in your LangSmith dashboard — with the full system prompt (including your assembled context files), the user's message, the model's response, token counts, latency, and cost. No changes to your bot code required.

> **Privacy note:** When Broadcast is enabled, your full prompts and responses — including the contents of `SOUL.md`, `USER.md`, and `MEMORY.md` — are sent to LangSmith's cloud servers. This is fine for debugging, but **disable Broadcast when you're done** by removing the destination in the OpenRouter observability settings. If your bot handles personal or sensitive conversations, you should treat observability as a temporary debugging tool, not a permanent fixture. The same applies to any cloud-based logging service. If you need always-on observability without sending data to a third party, consider self-hosting Langfuse instead.

**What to look for in the dashboard:**

- **The system prompt**: you can verify that `AGENTS.md`, `SOUL.md`, `USER.md`, and `MEMORY.md` are being assembled correctly
- **Token counts**: see how much of your context window the context files are consuming
- **Latency**: identify if the free tier is adding delays
- **Tool call sequences**: when the LLM calls a tool, you'll see the full request/response cycle
- **Errors**: failed LLM calls show up with error details, making debugging much easier

**Alternatives:** If you prefer open-source, [Langfuse](https://langfuse.com) is a self-hostable observability platform that also works with OpenRouter (via the same Broadcast feature or via their Python SDK wrapper). [Langfuse cloud](https://cloud.langfuse.com) has a free tier as well.

**Resources:**

- OpenRouter Broadcast to LangSmith: [https://openrouter.ai/docs/guides/features/broadcast/langsmith](https://openrouter.ai/docs/guides/features/broadcast/langsmith)
- OpenRouter Broadcast to Langfuse: [https://openrouter.ai/docs/guides/features/broadcast](https://openrouter.ai/docs/guides/features/broadcast)
- LangSmith getting started: [https://docs.smith.langchain.com](https://docs.smith.langchain.com)

### Go fully local: host everything on your own machine

During the workshop we relied on two cloud services: OpenRouter for the LLM and Telegram for messaging. But the full OpenClaw philosophy is **local-first** — your data stays on your machine. You can take the same approach with your workshop bot by replacing OpenRouter with a locally-served model.

**Ollama** ([https://ollama.com](https://ollama.com)) lets you run open-weight LLMs on your own hardware. It exposes an OpenAI-compatible API on `localhost`, which means the change to your bot is minimal — just swap the base URL and model name.

> *"Modify the bot to use a local LLM served by Ollama instead of OpenRouter. Change the OpenAI client base URL to `http://localhost:11434/v1` and the model to `llama3.2` (or whichever model I have pulled in Ollama). The `OPENROUTER_API_KEY` in `.env` is no longer needed — Ollama doesn't require authentication. Everything else — context files, tool calling, scheduled messages — should keep working."*

This gives you a fully self-hosted AI agent: Telegram on your phone, Python bot on your laptop, LLM on your laptop. No API keys, no rate limits, no cloud dependency, and all data stays local. The trade-off is that you need a reasonably capable machine (8GB+ RAM for small models, 16GB+ for larger ones) and responses will be slower than cloud-hosted models.

---

## Prompt Tips — What We Learned Today

### The core lesson: coding agents give you the most probable solution

A coding agent is a language model. It predicts the *most likely* code given your description. If your description is vague, you get the most common implementation — which may not be what you need. The more precisely you describe what matters, the more precisely you get what you want. This is not a limitation to work around; it's the fundamental dynamic of working with AI.

### Practical rules

1. **Specify what matters, leave what doesn't.** You don't need to specify every line — just the architectural decisions: which library, which protocol, where secrets live, how errors should be handled. If a choice doesn't affect your architecture, let the agent pick.
2. **Iterate in small steps.** Don't ask for five features at once. Build one, verify it works against the architecture, then add the next component.
3. **Read before you prompt.** Look at what Antigravity produced before asking for the next change. Catch wrong defaults early — they're cheaper to fix now than after three more layers are built on top.
4. **Describe problems, not solutions.** "The bot crashes when I send an emoji" is better than "add a try-except on line 42." You're the architect; let Antigravity be the implementer.
5. **Start from the architecture.** When you know the overall shape of what you're building — the components, how they connect, what each one does — you can give much better prompts than when you're making it up as you go. Today we drew the diagram first, then built the pieces. That's the right order.

---

## Quick Reference

| Item                  | Value / URL                                                |
|-----------------------|------------------------------------------------------------|
| Google Antigravity    | [https://antigravity.google/](https://antigravity.google/) |
| Telegram BotFather    | Search `@BotFather` in Telegram                           |
| Telegram user ID      | Search `@userinfobot` in Telegram                         |
| OpenRouter signup     | [https://openrouter.ai](https://openrouter.ai)            |
| OpenRouter API keys   | [https://openrouter.ai/keys](https://openrouter.ai/keys)  |
| OpenRouter API base   | `https://openrouter.ai/api/v1`                            |
| Free model            | `nvidia/nemotron-3-nano-30b-a3b:free`                      |
| Rate limits (free)    | 20 requests/min, 200 requests/day                          |
| LangSmith (observability) | [https://smith.langchain.com](https://smith.langchain.com) |
| OpenRouter Broadcast  | [https://openrouter.ai/workspaces/default/observability](https://openrouter.ai/workspaces/default/observability) |
| Ollama (local LLM)   | [https://ollama.com](https://ollama.com)                   |

---

## From Here to OpenClaw

What you built today is the seed of a full AI assistant. Here's how each workshop extension maps to a real OpenClaw feature:

| What you built               | OpenClaw equivalent                                        |
|------------------------------|------------------------------------------------------------|
| Telegram echo bot (private)  | Channel bridge + `allowFrom` access control                |
| OpenRouter LLM call          | Provider layer (model-agnostic, supports any LLM)          |
| AGENTS.md / SOUL.md / USER.md | Config-first context injection (loaded on every LLM call) |
| MEMORY.md + daily archives    | Persistent memory stored as local Markdown files          |
| Tool calling (time, dice, math) | Agent tool-use loop (files, browser, shell, APIs)       |
| Scheduled messages           | Cron jobs, heartbeats, and proactive automations           |
| LangSmith observability      | Trace logging, debugging, and cost monitoring              |
| Local hosting with Ollama    | Local-first, self-hosted, model-agnostic deployment        |

The jump from your workshop bot to OpenClaw is mostly about adding more of the same: more channels (WhatsApp, Slack, Discord, 20+ others), more tools (file access, browser control, shell commands), more triggers (webhooks, cron expressions, external events), a richer memory system (curated `MEMORY.md` distilled from daily logs), and a plugin system (Skills) so the community can extend it. The fundamental patterns — private channel, context files assembled into every LLM call, tool execution, scheduled triggers — are what you already have running.

If you want to explore further:

- **Try OpenClaw itself:** `npm install -g openclaw@latest` then `openclaw onboard`
- **Read the architecture:** [https://docs.openclaw.ai](https://docs.openclaw.ai)
- **Source code:** [https://github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)

---

## Troubleshooting

**"Antigravity won't run the command"** — Make sure you chose "Agent-assisted development" during setup. If Antigravity asks for permission to execute a terminal command, click Approve. You can also switch to a more permissive mode in Settings > Advanced Settings > Agent > Terminal.

**"Antigravity is slow or says I hit a rate limit"** — The Gemini 3.1 Pro free tier has rate limits that reset every five hours. Wait a minute and retry. If it persists, you can switch to a different model under the model selector dropdown.

**"The bot doesn't respond at all"** — Make sure the bot is actually running (check for errors in the terminal). Also check that you're messaging the right bot username.

**"I get a timeout / connection error"** — The OpenRouter free tier can be slow under load. Ask Antigravity to add a longer timeout and retry logic.

**"The AI gives weird or empty responses"** — The Nemotron Nano model occasionally produces inconsistent output. Try rephrasing your message, or ask Antigravity to add a retry mechanism with a short delay.

**"I hit the rate limit"** — The free tier allows 200 requests per day. If you've been testing a lot, you may have hit the cap. Wait a few minutes and retry.

**"Antigravity wrote code that doesn't run"** — Paste the error back and ask it to fix it. This is normal and part of the iterative process.
