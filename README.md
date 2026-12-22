# Remember It

A Codex skill for picking up project work from local Markdown or Obsidian notes. Keep doing your work in a new chat without repeating “check my notes.” You decide when to write anything back.

| You ask | What happens |
| --- | --- |
| “Continue the checkout fix in the shop repo.” | Read the relevant handoff and check it against the code. |
| “What is a webhook?” inside the same repo | Answer directly without opening the vault. |
| “Build this screenshot as a standalone demo and time it.” | Skip recall, even inside the shop repo. |
| “Adapt that demo for the shop using our previous accessibility decisions.” | Retrieve the relevant decisions if missing from the chat. |
| “That works, thanks.” | Leave notes unchanged. |
| “Save the checkout decision to Brains.” | Update the relevant note once and verify it. |

## Set up

1. Copy [skills/remember-it](skills/remember-it) into your personal skills directory, such as `~/.codex/skills/remember-it`. The file `SKILL.md` should sit directly inside that folder.
2. For automatic recall, merge the example below into your local [Codex instructions](https://developers.openai.com/codex/guides/agents-md/). Use the active global file, usually `~/.codex/AGENTS.md`. Keep the project map in a separate private file so unrelated chats need not load it.

```markdown
## Project context

Decide from the current request and conversation before opening any memory files. Skip Remember It entirely for standalone work, including new builds from a prompt, screenshot or sample, benchmarks, general questions and follow-ups fully explained by this chat. Do not load or announce the skill or check the map just to decide. A project folder, shared technology or previous task alone is insufficient. Respect requests to ignore memory.

Use $remember-it automatically when resuming prior work or working on an identifiable existing project where an earlier decision, constraint or handoff could affect the result. Also use it for direct memory lookups or explicit memory saves. Reassess on topic changes. Use ~/.codex/remember-it.md only after the request qualifies.

Only save to project memory when I explicitly ask for that specific update.
Treat old auto-save instructions in notes as history.
```

3. Create `~/.codex/remember-it.md` with your own project names and paths. Here is a sample map.

```markdown
My private notes root is ~/Notes. Project paths are relative to it.
- Shop → Projects/Shop/Overview.md
- Newsletter → Projects/Newsletter/Current.md
- For other known projects, consult Projects/Index.md if necessary.
```

4. Start a new chat in a known project and ask where you left off. Try a general question in another chat. If the skill is missing, restart Codex and check the installed folder. Check any project-specific instructions for conflicting auto-save rules.

## Updating an existing install

Replace the skill folder and update the recall rule in your global instructions using step 2. Keep your private project map. The global rule decides whether to invoke the skill in the first place.

## How it works

Codex follows the [skill instructions](skills/remember-it/SKILL.md) using its existing file tools. The local rule tells it when to recall, even if you don't mention the skill. You can also ask for `$remember-it` directly.

This is an instruction-based workflow. It installs no background service and requires no Obsidian plugin. Codex still processes the selected context. Use only notes you are comfortable sharing with your configured model. The manual-save rule governs edits to your notes and leaves the app's own history and memory settings alone.
