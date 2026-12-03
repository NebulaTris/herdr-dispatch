<div align="center">

# 🐕 Dispatch

**Who's stuck, and why. Plus tasks by voice or text.**

<img alt="Herdr: mod" src="https://img.shields.io/badge/Herdr-mod-cba6f7?style=flat-square&labelColor=1e1e2e"> <img alt="macOS: ✓" src="https://img.shields.io/badge/macOS-✓-89b4fa?style=flat-square&labelColor=1e1e2e"> <img alt="pairs with: Voice" src="https://img.shields.io/badge/pairs%20with-Voice-cba6f7?style=flat-square&labelColor=1e1e2e"> <img alt="models: none needed" src="https://img.shields.io/badge/models-none%20needed-a6e3a1?style=flat-square&labelColor=1e1e2e"> <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-f9e2af?style=flat-square&labelColor=1e1e2e">

<img src="preview.png" alt="Dispatch" width="820">

<sub>A stuck Claude Code agent, its reason read from the screen and its choices as buttons. On its own, Dispatch docks as a column on the right of your window.</sub>

</div>

A quiet column that reads every agent's screen and tells you **who needs you and why**, with their choices as buttons. Say or type **"in a codex session, add tests for the parser"** and it starts the right harness on it. Inspired by [herdr-sheepdog](https://github.com/kccarlos/herdr-sheepdog), but local: no cloud models, no toasts.

## ✨ What you get

| | | |
|---|---|---|
| 🚨 | **Why it's stuck** | "Wants your OK: Do you want to proceed? (touch …)", "Hit a limit: 429", "Asked you: …", read from the screen. |
| 🔘 | **Answer in one click** | Numbered prompts, Claude Code's arrow menus and `[Y/n]` become buttons that press the right keys. |
| 🐢 | **Stalled and not started** | Working but frozen for 4 minutes? A launcher shell stuck on its own prompt? Both show up. |
| 🗣️ | **Tasks in plain words** | Picks the harness from what you say, opens a tab where you are, and hands it the task. |
| 🧑‍🤝‍🧑 | **Sub-agents** | Say "with sub-agents" or "3 agents in parallel" and it asks the agent to split the work with `hc run`. |
| 💡 | **EXPLAIN on request** | One sentence from Claude Haiku on why, only when you press it. |

## 🚀 Install

**One command** (macOS, with [Herdr App](https://herdr.dev) installed):

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-dispatch/main/install.sh | sh
```

It copies `mods/dispatch` into Herdr, then checks it. No restart: Herdr picks it up live. Running it again updates (your old copy is backed up). [Read the script](install.sh) first if you like.

<details>
<summary><b>Other ways</b></summary>

**Ask your Herdr agent:**

> Add the Herdr mod at https://github.com/NebulaTris/herdr-dispatch. Read every file first, keep my existing mods and keys, and check it.

**By hand:**

```sh
git clone https://github.com/NebulaTris/herdr-dispatch
cp -R herdr-dispatch/mods/dispatch ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/dispatch
```

</details>

### Needs

- [Herdr App](https://herdr.dev)
- For EXPLAIN: Claude Code (`claude`) signed in
- For voice: the [Voice](https://github.com/NebulaTris/herdr-voice) mod

## 🎮 Use

| Do | What happens |
|---|---|
| type a task, Enter | send it |
| 🎙 (with Voice) | say it; it sends after a 4 s countdown you can cancel |
| 1 Yes · 2 … · 4 No | answer a stuck agent |
| JUMP | go to it |
| EXPLAIN | why, in one sentence |
| CONNECT | make your next spoken phrase answer this agent (with Voice) |

## 🔒 What it runs

Reads working and blocked agents' screens (`hc read`, every 15 s) and presses keys only when you click a choice (`hc keys`). Starts tasks with Herdr's `tab.new`. **EXPLAIN** sends the end of that agent's screen to Claude (`claude -p --model haiku`), and only when you press it. **GET WHISPER** runs `brew install whisper-cpp` when you press it.

## 🧰 Troubleshooting

| If… | Then… |
|---|---|
| A task says NOT STARTED | The tab's shell stopped on its own prompt (oh-my-zsh's update question is common). Answer it with the Y / N buttons or JUMP to it. |
| It picked the wrong harness | Name it: "in a codex session, …". Without one it uses the last harness you sent to. |
| No mic button does anything | Add [Voice](https://github.com/NebulaTris/herdr-voice); Dispatch uses it to listen. |

## 🗑️ Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/NebulaTris/herdr-dispatch/main/install.sh | sh -s -- --uninstall
```

Moves the mod to `~/.config/herdr-app/backup-mods/` (nothing is deleted) and unbinds only the keys it added.

## 🧩 The family

Small mods that work alone and better together. They come from [Pixel HQ Plus](https://github.com/NebulaTris/herdr-pixel-hq-plus), a pixel-art office layout for Herdr with all of them (27 mods).

| | Mod | What it does |
|---|---|---|
| 🔎 | [**Agent Threads**](https://github.com/NebulaTris/herdr-agent-threads) | Spotlight for every coding agent's conversations, inside Herdr. |
| 🏢 | [**Harness HQ**](https://github.com/NebulaTris/herdr-harness-hq) | Every coding-agent harness, as a pixel pet at its desk. |
| 🌐 | [**Pixel Browser**](https://github.com/NebulaTris/herdr-pixel-browser) | Open your agents' links in a real browser, inside Herdr. |
| 🐕 | **Dispatch** (you're here) | Who's stuck, and why. Plus tasks by voice or text. |
| 🎙️ | [**Voice**](https://github.com/NebulaTris/herdr-voice) | Talk to any CLI agent in Herdr. Local Whisper, one key. |

## 🛠️ For contributors

[`RECIPE.md`](RECIPE.md) is the full brief: what it looks like, how it behaves, what it's built from and what to watch out for. Another agent can rebuild the mod from it.

```sh
node --test mods/dispatch/test_brain.mjs
```

## 🙏 Credits

Pets: `duck.js` from [Pixel HQ](https://github.com/bnhan2710/pixel-hq) (MIT). Idea: [herdr-sheepdog](https://github.com/kccarlos/herdr-sheepdog). Made by [@NebulaTris](https://github.com/NebulaTris) with Claude. MIT licensed.
