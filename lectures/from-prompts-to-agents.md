# From prompts to agents

## Table of contents

- [[#1. Prompts]]
    - [[#1.1. Directive]]
    - [[#1.2. Context]]
    - [[#1.3. Examples]]
- [[#2. Assistants]]
    - [[#2.1. Context]]
    - [[#2.2. Code suggestions]]
    - [[#2.3. Chats]]
- [[#3. Agents]]
    - [[#3.1. The agentic loop]]
    - [[#3.2. Models]]
    - [[#3.3. Tools]]
    - [[#3.4. Context window]]
    - [[#3.5. Sessions]]
    - [[#3.6. Permissions]]
    - [[#3.7. Built-in agents]]
    - [[#3.8. Subagents]]
    - [[#3.9. Project instructions]]
- [[#4. Legally speaking: GitHub Copilot]]
    - [[#4.1. Does Copilot retain user prompts?]]
    - [[#4.2. Can Copilot users use suggestions without concern?]]
    - [[#4.3. Who owns the suggestions provided by Copilot?]]
- [[#Glossary]]
- [[#Bibliography]]
- [[#Licenses]]

## 1. Prompts

> [!info] Prompt
> The input provided to an LLM to guide its output.

> [!tip] Tip 1: Better prompts, better results
> Empirically, better prompts lead to improved results across a wide range of tasks.

The way a prompt was worded used to matter a lot.

---

> [!question] Prompt (zero-shot)
> A juggler can juggle 16 balls. Half of the balls are golf balls, and half of the golf balls are blue. How many blue golf balls are there?

> [!fail] Output
> 8

Zero-shot prompting is a prompting technique that uses zero examples. This is the simplest form of prompting. The model has to rely entirely on its pre-trained knowledge to figure out how to complete the task.

---

> [!question] Prompt (zero-shot chain-of-thought, Kojima et al., 2022)
> A juggler can juggle 16 balls. Half of the balls are golf balls, and half of the golf balls are blue. How many blue golf balls are there? **Let's think step by step.**

> [!check] Output
> There are 16 balls in total. Half of the balls are golf balls. That means that there are 8 golf balls. Half of the golf balls are blue. That means that there are 4 blue golf balls.

Chain-of-thought prompting guides the model to work through intermediate reasoning steps, making it more adept at solving complex tasks, such as math problems, commonsense reasoning, and symbolic manipulation.

---

With frontier models, such tricks are rarely needed.

When a problem has a verifiable answer, [[large-language-models#2.4. Reinforcement learning|reinforcement learning]] rewards correct answers. On problems that require several steps, such as math or code, thinking step by step often leads to more correct answers.

Models have learned to think step by step on their own when a problem calls for it.

---

As the wording becomes less important, prompts can focus on the content: not *how* to solve a problem, but [[programming-differently#1.2. Compilation|what]] to solve.

> [!tip] Tip 2: Start general, then get specific
> When writing a prompt, first give a broad description of the goal and then list any specific requirements.

> [!tip] Tip 3: Be flexible
> If you do not get the result you want, iterate on your prompt and try again.

### 1.1. Directive

Many prompts issue a directive in the form of an instruction or question. Directives can be implicit or explicit.

> [!question] Prompt (explicit directive)
> Tell me five good books to read.

> [!question] Prompt (implicit directive)
> Night: noche.
> Morning:

### 1.2. Context

It is often necessary to include additional information in a prompt. This additional information is also called context.

> [!question] Prompt (not specific enough)
> Where is Washington?

> [!note] Output
> "Washington" can refer to two different places in the United States—Washington, D.C. and Washington State. Which one are you asking about?

### 1.3. Examples

Examples (aka exemplars or shots) act as demonstrations that guide the LLM to accomplish a task. Few-shot prompting is a prompting technique that provides a few examples before the task.

> [!question] Prompt (few-shot)
> Classify the sentiment of the following text as positive, negative, or neutral.
>
> Text: The product is terrible. Sentiment: Negative.
> Text: Super helpful, worth it. Sentiment: Positive.
> Text: It doesn't work! Sentiment:

> [!note] Output
> Negative

## 2. Assistants

GitHub Copilot is an AI coding assistant. Copilot can write code, fix errors, write tests, and document code.

There are [a few ways](https://github.com/features/copilot/plans) to start using Copilot. [Students](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) may qualify for Copilot Student at **no cost**. [Teachers and open source maintainers](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-teachers-and-os-maintainers) may qualify for Copilot Pro at **no cost**.

Once you have a Copilot plan, [set up Copilot in Visual Studio Code](https://code.visualstudio.com/docs/setup/copilot).

---

Copilot is implemented as a client-server application.

Every now and then, the client generates a prompt and sends it to the server to receive code suggestions. This prompt is crafted based on the content of the current file (what you are working on), the cursor position (where you are working), and the contents of other open tabs (potentially related context).

![[copilot.drawio.svg]]

### 2.1. Context

> [!tip] Tip 4: Open relevant files
> Copilot uses the content of your open files as context to build a prompt.

> [!tip] Tip 5: Provide a top-level comment
> A short, high-level introduction at the top of the file gives Copilot a goal to work toward.

> [!tip] Tip 6: Set dependencies
> You know what dependencies you want to use. Set them manually to help Copilot craft suggestions accordingly.

---

> [!tip] Tip 7: Give meaningful names and provide function comments
> The names you give to variables and functions matter. Function comments also help.

> [!tip] Tip 8: Give examples
> Sample code helps Copilot understand what you're looking for (see [[#1.3. Examples|§1.3]]). Yes, tests count as examples.

> [!tip] Tip 9: Design top-down, implement bottom-up
> Break down the problem first. Start with low-level functions—Copilot can use them as building blocks when suggesting higher-level code.

### 2.2. Code suggestions

Code suggestions show up as you type.

Inline suggestions complete the code at the cursor. Next edit suggestions assist with edits both at the cursor and in other relevant parts of the code.

> [!tip] Tip 10: Make the shortcuts muscle memory
> Handling suggestions should not break your focus. With shortcuts, you accept, reject, or browse suggestions without leaving the keyboard.

---

| Action                                   | Shortcut       |
| ---------------------------------------- | -------------- |
| Accept suggestion                        | `Tab`          |
| Accept word                              | `Ctrl`+`→`     |
| Accept line                              | No default     |
| Next suggestion                          | `Alt`+`]`      |
| Previous suggestion                      | `Alt`+`[`      |
| Open new tab with additional suggestions | `Ctrl`+`Enter` |
| Reject suggestion                        | `Esc`          |

### 2.3. Chats

Copilot can answer questions about your projects or general software questions. There are a few ways to chat with Copilot.

| Chat        | Use case                                                   | Shortcut                 |
| ----------- | ---------------------------------------------------------- | ------------------------ |
| Inline chat | Quick fix. Suggestions are shown inline as code diffs      | `Ctrl`+`I`               |
| Quick chat  | Ask a quick question and get back into what you were doing | `Ctrl`+`Shift`+`Alt`+`L` |
| Chat        | Ongoing conversations                                      | `Ctrl`+`Alt`+`I`         |

---

> [!tip] Tip 11: Keep history relevant
> Restore a checkpoint to go back to an earlier request. Use `/fork` to explore another approach in a copy of the conversation.

> [!tip] Tip 12: Navigate through your conversations
> Use the up and down arrow keys to navigate through your request history, just like you would in a terminal.

> [!tip] Tip 13: Organize conversations in sessions
> You can have multiple ongoing conversations, each in a different session (press the ← button in the top-left corner of the chat).

---

> [!tip] Tip 14: Use keywords
> Type `/` to use prompt shortcuts and `#` to add context.

> [!tip] Tip 15: Highlight relevant code
> Highlighting relevant code before prompting helps Copilot provide more targeted suggestions.

> [!tip] Tip 16: Debug faster
> Use the chat to ask for help. Debugging is often faster here than searching through external resources.

## 3. Agents

> [!info] Agent (Schluntz and Zhang, 2024)
> A system where an LLM decides which steps to take and which tools to use to accomplish a task.

OpenCode is an open source coding agent that runs in your terminal. It can read codebases, edit files, run commands, and search the web. While it excels at coding, it can help with anything you can do from the command line.

To start using OpenCode, [install it](https://opencode.ai/docs/) and [connect it to GitHub Copilot](https://opencode.ai/docs/providers/#copilot).

### 3.1. The agentic loop

An agent works through three phases: gather context, take action, and verify results.

The agent repeats these phases until the task is complete.

![[agentic-loop.drawio.svg]]

---

> [!tip] Tip 17: You are part of the loop
> You can interrupt at any point to steer the agent, add context, or ask it to try a different approach.

> [!tip] Tip 18: Make the request verifiable
> Say what done looks like in the prompt, such as tests that must pass. Once the agent can check its own results, it can keep going on its own.

---

![[agent-local-remote.drawio.svg]]

> [!warning] Terminal does not mean local
> OpenCode runs on your machine and carries out the actions, but the LLM that drives each step runs in the cloud.

### 3.2. Models

An agent may use different models, each with different levels of reasoning effort, that is, how long the model thinks before answering.

To switch models, type `/models`. To switch the reasoning effort, type `/effort`.

> [!tip] Tip 19: Match the model to the task
> Better models and higher reasoning effort often give better responses, but they use more tokens.

### 3.3. Tools

Tools let the agent gather context, take action, and verify results. The LLM decides which tool to call and what to do with its output.

| Category        | What it does                         |
| --------------- | ------------------------------------ |
| File operations | Read, create, and edit files         |
| Search          | Find files and search their contents |
| Execution       | Run commands in the terminal         |
| Web             | Search the web and fetch pages       |

> [!note]
> Tools are what turn an LLM into an agent. Without tools, an LLM can only respond with text. With tools, it can act. The result of each tool call feeds back into the loop and informs the next decision.

### 3.4. Context window

The context window is the agent's working memory. Think of it as the amount of space the agent can hold in its memory.

Every file it reads, every command it runs, every prompt you send—it all takes up space in the context window.

> [!warning] Compaction is lossy
> The context window is limited in size. When you approach the limit, the context window is automatically compacted. This process may be lossy.

### 3.5. Sessions

A session is a separate conversation with the agent. Each session belongs to the directory where it started. Sessions are saved locally.

Each session has its own context window.

To start a new session, type `/new`. To resume another session, type `/resume`. You can also rename or delete sessions.

---

> [!tip] Tip 20: Organize work into sessions
> Start a new session with `/new` when you move on to an unrelated task. A focused context gives better responses and uses fewer tokens.

> [!tip] Tip 21: Pull in the right files
> Type `@` to attach the relevant files to your prompt, instead of making the agent hunt through the codebase.

---

> [!tip] Tip 22: Steer the agent proactively
> Follow what the agent is doing. Interrupt it with `Esc` as soon as it drifts. Better a new session than a third correction in a row. Write a better prompt in the new session.

> [!tip] Tip 23: Revert what went wrong
> Type `/undo` to revert the last prompt and any file changes the agent made (files are restored only under version control). Run it multiple times to keep undoing. To cancel the revert, type `/redo`.

### 3.6. Permissions

Permissions control whether an agent may perform an action on a resource.

Each action can be allowed, denied, or require manual approval. When the agent asks for approval, you can allow the action once, allow it always, or reject it.

> [!warning] OpenCode allows everything by default
> Out of the box, OpenCode edits files and runs commands without asking. To be asked first, [configure permissions](https://opencode.ai/docs/permissions/).

### 3.7. Built-in agents

OpenCode comes with built-in agents, each with its own permissions.

Build is the default agent and can use all tools. Plan explores and plans without editing project files. To switch between agents, press `Shift`+`Tab`.

> [!tip] Tip 24: Plan before you build
> For complex or multi-step changes, start with Plan. Review the plan, then switch to Build.

### 3.8. Subagents

Subagents run in parallel with the main agent. Each runs in its own session, with its own context window. A subagent returns only a summary to the main agent. This helps keep the main context window clean.

OpenCode comes with two built-in subagents: General and Explore. General can use all tools. Explore can search and read code or web sources, but cannot edit files. To see the subagents, press `↓`.

> [!tip] Tip 25: Get a second opinion
> Ask a subagent to review your changes. Your main context window remains clean, and you get the review from an agent less likely to share the main agent's bias.

### 3.9. Project instructions

The `AGENTS.md` file is a Markdown file that you can add to the root of your project (project-level), to `~/.config/opencode/` (global, for personal preferences), or both.

OpenCode reads `AGENTS.md` files automatically every time you start a session. The content of these files is added to the context window. This gives the agent persistent memory about your project and your preferences.

> [!warning] Instructions can be ignored
> The agent may decide that an instruction does not apply. If something must never happen, deny it with a permission (see [[#3.6. Permissions|§3.6]]).

---

> [!tip] Tip 26: Do not overengineer project instructions
> Type `/init` for a guided setup to create or update the project-level `AGENTS.md`.

> [!tip] Tip 27: Save corrections to memory
> If you keep correcting the agent on the same thing, ask it to add a rule to `AGENTS.md`.

## 4. Legally speaking: GitHub Copilot

### 4.1. Does Copilot retain user prompts?

Copilot provides suggestions based on the context of what you are working on in your code editor (see [[#2. Assistants|§2]]). This requires transferring a copy of various elements of that context to GitHub's servers. The transmitted data is encrypted, both in transit and at rest.

> [!warning] Model training is enabled by default
> GitHub may use your prompts, suggestions, and code to train its models. To opt out, disable "Allow GitHub to use my data for AI model training" under "Privacy" in the [Copilot settings](https://github.com/settings/copilot/features).

### 4.2. Can Copilot users use suggestions without concern?

Copilot does not copy and paste any code. Copilot may be trained on public code, but it [[large-language-models#2.1. Pre-training|generates]] suggestions anew.

In rare instances (less than 1% based on GitHub's research), suggestions from Copilot may match examples of code used for training.

> [!warning] Matching suggestions may infringe copyright
> If a code suggestion matches existing code, there is a risk that using that suggestion could trigger claims of copyright infringement.

---

Copilot provides a filter for code suggestions (see [[#2.2. Code suggestions|§2.2]]) that match public code on GitHub of about 150 characters or more.

When the filter is set to "Block", these suggestions are not shown. When it is set to "Allow", they are shown with links to the repositories and their licenses. To change the filter, go to "Suggestions matching public code" under "Privacy" in the [Copilot settings](https://github.com/settings/copilot/features).

> [!warning] GitHub does not protect individual users
> GitHub defends only Copilot Business and Enterprise customers if a third party claims that an unmodified suggestion infringes their copyright. Individual developers are responsible for assessing the risk.

### 4.3. Who owns the suggestions provided by Copilot?

[[programming-differently#3.1. Who has the right to claim authorship?|Whether a suggestion generated by an AI model can be owned]] depends on many factors, such as the intellectual property law in the relevant country, the length of the suggestion, or whether the suggestion is considered functional rather than expressive.

GitHub does not determine whether a suggestion is capable of being owned.

> [!check] GitHub does not claim ownership
> If a suggestion is capable of being owned, GitHub does not claim ownership of it.

## Glossary

| Term                           | Meaning                                                                                                                                                                                                      |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Agent                          | A system where an LLM decides which steps to take and which tools to use to accomplish a task                                                                                                                |
| Agentic loop                   | The cycle in which an agent gathers context, takes action, and verifies results until the task is complete                                                                                                   |
| Chain-of-thought prompting     | A prompting technique that guides the model to work through intermediate reasoning steps                                                                                                                     |
| Client-server model            | A form of messaging pattern in a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters, called clients |
| Code suggestion                | Code that an AI coding assistant proposes as you type                                                                                                                                                        |
| Compaction                     | The process of replacing older parts of a conversation with a summary when the context window is almost full                                                                                                 |
| Context                        | Additional information included in a prompt                                                                                                                                                                  |
| Context window                 | The amount of information an agent can hold in its working memory                                                                                                                                            |
| Copyright                      | A type of intellectual property that gives its owner the exclusive legal right to copy, distribute, adapt, display, and perform a creative work, usually for a limited time                                  |
| Directive                      | An instruction or question that a prompt issues                                                                                                                                                              |
| Example (aka exemplar or shot) | A demonstration that guides the LLM to accomplish a task                                                                                                                                                     |
| Few-shot prompting             | A prompting technique that provides a few examples before the task                                                                                                                                           |
| GitHub Copilot                 | An AI-assisted programming tool                                                                                                                                                                              |
| Large language model (LLM)     | An AI model that has been trained on large amounts of data and is able to generate text in a human-like fashion                                                                                              |
| Permission                     | A rule that controls whether an agent may perform an action on a resource                                                                                                                                    |
| Project instructions           | A Markdown file, such as `AGENTS.md`, whose content is added to the context window at the start of every session                                                                                             |
| Prompt                         | The input provided to an LLM to guide its output                                                                                                                                                             |
| Prompting technique            | A blueprint that describes how to structure a prompt, prompts, or dynamic sequencing of multiple prompts                                                                                                     |
| Reasoning effort               | How long a model thinks before answering                                                                                                                                                                     |
| Reinforcement learning         | A training technique in which the model learns by trial and error: outputs that get a reward become more likely                                                                                              |
| Session                        | A separate conversation with an agent, with its own context window                                                                                                                                           |
| Subagent                       | An agent that runs in parallel with the main agent, with a separate context window, and returns a summary                                                                                                    |
| Tool                           | A capability that lets an agent take actions, such as editing files or running commands                                                                                                                      |
| Zero-shot prompting            | A prompting technique that uses zero examples                                                                                                                                                                |

## Bibliography

| Author                     | Title                                                                                                                                                                            | Year |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| Kojima, T. et al.          | [Large language models are zero-shot reasoners](https://arxiv.org/abs/2205.11916)                                                                                                | 2022 |
| GitHub                     | [How GitHub Copilot is getting better at understanding your code](https://github.blog/ai-and-ml/github-copilot/how-github-copilot-is-getting-better-at-understanding-your-code/) | 2023 |
| Schluntz, E. and Zhang, B. | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)                                                                                     | 2024 |
| Schulhoff, S. et al.       | [The prompt report: A systematic survey of prompt engineering techniques](https://arxiv.org/abs/2406.06608)                                                                      | 2025 |
| Anomaly                    | [OpenCode docs](https://opencode.ai/docs)                                                                                                                                        | 2026 |
| Anthropic                  | [Claude Code docs](https://code.claude.com/docs)                                                                                                                                 | 2026 |
| Community                  | [Wikipedia](https://en.wikipedia.org/)                                                                                                                                           | 2026 |
| GitHub                     | [GitHub Copilot Trust Center](https://copilot.github.trust.page/faq)                                                                                                             | 2026 |
| Microsoft                  | [VS Code docs](https://code.visualstudio.com/docs)                                                                                                                               | 2026 |

## Licenses

| Content | License                                                                                                                       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Code    | [MIT License](https://mit-license.org/)                                                                                       |
| Text    | [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) |
