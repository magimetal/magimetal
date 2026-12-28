<h1 align="center">MagiMetal</h1>
<p align="center">
  Engineer &amp; architect · Cat dad · 🎸<br>
  <strong>I build coding agents and the tools I want them to use.</strong>
</p>
<p align="center">
  <a href="https://magi-code.app/docs/">magi-code docs</a> ·
  <a href="#packages">Packages</a> ·
  <a href="#tools-for-agents">Tools for agents</a> ·
  <a href="#after-hours">After hours</a>
</p>

## Building magi-code in Rust and Blood

[**magi-code**](https://github.com/magimetal/magi-code) is where I work on giving people more control over a coding session. You can follow each tool call, send subagents off on separate tasks and review the resulting diffs in your terminal. The Rust agent also runs headless if you want to build your own interface.

[**Blood Edition**](https://github.com/magimetal/magi-code-blood) is where I’m exploring a different question. How far can a coding agent get with **one tool**? The model writes JavaScript, the agent runs it in your project, and the desktop app bleeds while it works.

<p align="center">
  <a href="https://github.com/magimetal/magi-code-blood/blob/main/docs/code-mode.md">
    <img src="https://raw.githubusercontent.com/magimetal/magi-code-blood/main/docs/images/desktop.png" width="680" alt="Blood Edition reads a failing ledger test, fixes a skipped entry and reruns the test. Red drops run down the window.">
  </a>
  <br>
  <sub>Blood Edition fixing a failing test. Click the screenshot to see how code mode works.</sub>
</p>

## Packages

| Rust crate | What it does |
| --- | --- |
| [magi-code](https://crates.io/crates/magi-code) | Run a coding session with Codex, Claude, Antigravity or an OpenAI-compatible provider. |
| [magi-tokenizer](https://crates.io/crates/magi-tokenizer) | Count tokens offline with bundled BPE vocabularies. The [Blood library](https://github.com/magimetal/magi-tokenizer/tree/main/blood) covers the same six encodings. |
| [magi-gen](https://crates.io/crates/magi-gen) | Generate images from a shell script and [remove the background](https://github.com/magimetal/magi-gen) for transparent assets. |
| [magi-linear-axi](https://crates.io/crates/magi-linear-axi) | Script Linear issue triage, cycle planning and project updates. |
| [magi-nx-axi](https://crates.io/crates/magi-nx-axi) | Inspect an Nx workspace, find generators and diagnose Nx Cloud failures. |

**Working in [Blood](https://blood-lang.org/)?** Three pieces of the agent work on their own. [`codemode`](https://github.com/magimetal/magi-code-blood/tree/main/packages/codemode) runs JavaScript in a child process. [`codex`](https://github.com/magimetal/magi-code-blood/tree/main/packages/codex) handles sign-in and streaming replies. [`gore`](https://github.com/magimetal/magi-code-blood/tree/main/packages/gore) turns a blood simulation into pixels.

## Tools for agents

My **AXI** CLIs let a coding agent work from the shell without getting stuck at an interactive prompt. They cover [Linear](https://github.com/magimetal/magi-linear-axi), [Nx](https://github.com/magimetal/magi-nx-axi), [Cloudflare](https://github.com/magimetal/magi-cloudflare-axi) and [Unreal Engine](https://github.com/magimetal/magi-unreal-axi). The Unreal CLI pairs with a native editor plugin so an agent can inspect assets and compile Blueprints.

For **Pi**, I built [Gremlins](https://github.com/magimetal/pi-gremlins) to delegate work and open side chats without losing the main thread. I also made extensions to [drive a browser](https://github.com/magimetal/pi-dev-browser), [toggle skills by project](https://github.com/magimetal/pi-skill-controller) and [inspect the system prompt](https://github.com/magimetal/pi-system-prompt).

### On my Mac

- [view-image](https://github.com/magimetal/view-image) asks Codex one question about up to four local images. Handy for comparing screenshots from the terminal.
- [EZ Local llama.cpp](https://github.com/magimetal/ez-local-llama-cpp-mac) sets up a Metal-accelerated local model server with an OpenAI-compatible API.
- [Clanker Monitor](https://github.com/magimetal/clanker-monitor) puts AI usage and quota resets in the menu bar. [Three-Finger Middle](https://github.com/magimetal/magi-tfm-blood) turns a trackpad tap into a middle click.

## After hours

I like terminals with a little phosphor green. [Matrix Themes](https://github.com/magimetal/matrix-themes) brings it to my editors. [codebase-dna](https://github.com/magimetal/codebase-dna) draws a double helix from a repo’s language mix. And in [NULLSEC](https://github.com/magimetal/nullsec), you **are** the rogue AI, fighting corrupted processes in a dying mainframe.

<p align="center"><sub>🐇 Follow the rabbit, but take your time.</sub></p>
