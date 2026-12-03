# Dispatch

A column that shows which agents are stuck and why, with their choices as buttons, and sends new tasks you say or type to the right harness.

![Dispatch](preview.png)

This is the brief for building Dispatch from an empty folder. The files in this repo are one build of it.

## What you see

Catppuccin Mocha, JetBrains Mono, Pixel HQ boxes: 2 px notched frames with a 2 px offset shadow (`#11111b`).

- **Header** (30 px, `#181825`): a mauve pixel plus, **DISPATCH**, and on the right either `■ N NEED(S) YOU` (pink `#f38ba8`, the lamp pulsing), `■ N STALLED` (yellow `#f9e2af`), or `■ ALL QUIET` (green `#a6e3a1`).
- **Task box**: a 34 px boxed row (pink frame while listening): a 26 px pixel-mic button, the input ("Say or type a task: …"), **DISPATCH ↵** (filled mauve `#cba6f7` once there's a task).
- Under it: `→ HARNESS · folder` and **□ SUB-AGENTS**.
- **Sending countdown**: after speech, "Claude Code: <task> · SENDING IN 4" with **CANCEL**.
- **Voice section** (if Voice is installed): a pixel mic, **VOICE**, the engine (`WHISPER LARGE-V3-TURBO` green, `APPLE SPEECH` yellow, `OFF`), `· ⌘⇧J`, **■ ON**. Then toggles **ANSWER STUCK**, **SPEAK BACK**, **AUTO-SEND**, and **GET WHISPER** when whisper.cpp is missing. Then what it heard or did.
- **STUCK** (22 px section bar), then one boxed card per stuck agent, framed pink (needs you) or yellow (stalled):
  - a 22 px pixel pet, `tab · harness`, `NEEDS YOU` / `STALLED` / `NOT STARTED`, the age;
  - the reason; EXPLAIN's sentence in mauve (`↳ …`);
  - the voice line (**VOICE ANSWERS THIS · ⌘⇧J, then say yes, no or a number** + **DISCONNECT**, or **CONNECT**);
  - up to four choice buttons (`1 Yes`, `2 Yes, and always a…`), **JUMP**, **EXPLAIN**.

  When nobody's stuck: a resting pet and "Nobody's stuck. …".
- **DISPATCHED** with **CLEAR DONE**: 30 px rows of pet, task, lamp and status (`STARTING`, `TYPING`, `NEEDS YOU`, `SHIPPED`, `ON BREAK`, `CLOSED`) and age. A click jumps to it.

## How it behaves

- **Every 15 s**, for each agent that is `blocked` or `working`, read its screen (`hc read`):
  - **blocked** → `whyStuck()`: reason, kind and options;
  - **working**, with the last 400 chars unchanged for 4 min → stalled;
  - **done / idle** → off the list.
- **Tasks sent from here** find their terminal by tab name (`hc ls` `where`). If one isn't an agent after 12 s, its screen is read too (NOT STARTED).
- **Choice buttons** press the option's keys (`hc keys t7 2`, or `down down enter`, or `y enter`), then rescan.
- **Sending**: `parseCommand(text)` → harness + task + sub-agents → `tab.new {space, name: "◆ <task>", folder, argv: <harness run>, task, focus: false}`. Enter sends at once; text from Voice (`dispatch.inbox`) sends after a 4 s countdown.
- **Voice connection**: the agent your voice answers is the one you pinned with CONNECT, else the blocked one waiting longest. It's written to `voice.state.connected`; Voice reads it.
- `dispatch.listen` (palette) asks Voice for a task.

## Built from

- **`mod.json`**: `place: "right"`, `size: 380`, palette entries for `dispatch.listen` and `dispatch.focus`.
- **`main.js`**: a `View` with `InputState`/`Input`.
  - Herdr: `agents`, `terminals`, `panes`, `focused`, `spaces`, `knownAgents`, `run`, `hc`, `exec`, `appHome`, `home`, `checking`, `writeTextFile`, `readTextFile`, `nextCommand`, `shared`, `setShared`, `layout`.
  - Commands: `tab.new`, `agent.focus`, `pane.focus`, `voice.task`, `voice.stop`, `voice.toggle`, `voice.refresh`.
  - `localStorage`: `dispatch.tasks`, `dispatch.harness`.
- **`brain.js`** (pure):
  - `parseCommand(text, fallback)`: harness words, plus what speech recognition makes of them ("cla", "cloud code", "code x"), accepted only in "in a ___ session" phrasing.
  - `subagentNote(n)`.
  - `whyStuck(screen)`: rules become `§`; numbered options; arrow menus (a `❯` line with same-indent siblings); `[Y/n]`; the reason from text above the options, never from options or key hints; a permission reason adds the command shown in the dialog.
- **`duck.js` + `species-plus.js`**: the pets.

## Watch out

- The option lines contain words like "allow". Read the reason only from what's above the options.
- Claude Code's menus without numbers need ↓ presses, not digits.
- `hc ls` has `where` (`~ / ◆ task…`) but no argv: match on the tab name.
- When the user types in this column, it has the focus and `focused().cwd` is null. Remember the last terminal's folder per space.
- A launcher shell can stop on its own prompt (oh-my-zsh's update) before the agent starts. Show that as NOT STARTED, with Y and N.
- Only send EXPLAIN text when asked.
- `layout.show {id: "panel"}` only if the layout has that node.

## Done when

- `herdr-app check` passes; `node --test mods/dispatch/test_brain.mjs` passes.
- Type "in a codex session, say hi" and press Enter → a `◆ Say hi` tab opens with Codex, which receives the task; the row goes STARTING → TYPING → SHIPPED.
- A Claude Code agent asks "Do you want to proceed?" → within 15 s a pink card reads "Wants your OK: Do you want to proceed? (<command>)" with `1 Yes … 4 No`. Pressing `1 Yes` lets it continue and the card goes.
- A tab whose shell is stuck on `[Y/n]` → NOT STARTED with Y and N.
