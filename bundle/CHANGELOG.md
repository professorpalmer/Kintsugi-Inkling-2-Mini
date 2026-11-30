# Kintsugi for Inkling 2 Mini bundle: changelog

The model file is `Kintsugi-Inkling-2-Mini-12G.gguf` (9,067,638,560 bytes, sha256
`7d93d5e8e61f6694776ec8b488751787a7dd3cb745d4f9eaee9f0b78b0e60cec`, from [Hugging
Face](https://huggingface.co/CaryPalmer/Kintsugi-Inkling-2-Mini)). It is the same for every version below: when a new
bundle comes out, download only the new bundle. Each release on the [Releases
page](https://github.com/professorpalmer/Kintsugi-Inkling-2-Mini/releases) also has the engine source.

## Planned for a later version

- RTX 20 (Turing) cards.
- The portable code path (other cards with compute capability 9.0 or newer, for example B200 or GB10).

## v1.0.2 (2026-11-30)

- **Code that the model writes as a tool call is now in the answer.** When a chat request sends no tools, Inkling 2
  Mini sometimes writes one sentence and then puts its code in a tool-call block, not in a code block. Up to v1.0.1
  the server did not show that block, so the app got only the sentence. Now the server shows the code as a fenced
  ```python or ```bash block; a call with no code is shown as text under one note line. See the README, "Code in
  tool-call blocks".
- Measured on the RTX 4070 with this model file, the bundle's agent settings and the first replies of 417 AppWorld
  tasks (no tools sent): first replies with no code block 64 of 417 with v1.0.1, 11 with v1.0.2. The
  rescued code ran with no error in 50 of 53. Answers with no tool-call block did not change (358 of 358
  byte-identical; all 417 with the same reasoning).
- Nothing else changes: the same model file, the same launcher, the same GPU source code. Requests that send tools read as
  before. `INKLING_STRAY_CALLS=0` gives the v1.0.1 behaviour.
- Engine: commit `de9d7a669`, build 10946 (v1.0.1 + this change). Engine source:
  `Kintsugi-Inkling-2-Mini-v1.0.2-engine-src-de9d7a669.tar.gz` (40,087,814 bytes, sha256
  `90354e0e66a430d0e841a79e69a822684f652149cedc0ac68ea7b06f2f42e529`).
- The Linux engine is built from the same source with the v1.0.1 toolchain (Ubuntu 22.04, GCC 11.4, CUDA 12.8) and
  the same card list. The Linux launcher is the v1.0.1 file: the launcher change of PR #2 on the main branch
  (`LLAMA_SERVER`) is not in this bundle; it gets its own check in a later version.
- Windows: `Kintsugi-Inkling-2-Mini-v1.0.2-win-x64.zip`, sha256 `c4096a6a51dbd58a409c31659d541ca3a7701434988f4e04fc7eda5b219193eb`.
- Linux: `Kintsugi-Inkling-2-Mini-v1.0.2-linux-x86_64.tar.gz`, sha256 `e6a89707338eaa5e80361e718deda5d76d0268ba5e4b0ab6fb4a8abafb85bf2a`.

## v1.0.1 (2026-11-23)

- New cards: RTX 50 (Blackwell, compute capability 12.0) and H100 / H200 (Hopper, 9.0). The engine is the same source
  as v1.0 (commit `a20cc419b`, build 10944), now built with native code for these cards too
  (`75-real;86-real;89-real;90;120-real`). The Linux engine was checked on an RTX 5060 Ti 16 GB and on an H100 PCIe
  80 GB: the launcher defaults, a KL check, 24 / 24 needles at 32k, 50 identity prompts, PDL on and off, 0 CUDA errors
  (numbers in the README, "Hardware"). The Windows engine has the same code for these cards, but we did not run it on
  one of them.
- The launchers check the card at start: a card with no code in this bundle (older than RTX 20, V100 / A100 / A30,
  and newer cards such as B200 or GB10) stops with a message; RTX 20 (Turing) gets a note.
- The bundles now hold the licence list of the built-in web chat page and its npm code:
  `licenses/web-ui-THIRD-PARTY.txt` (202 items: MIT, ISC, BSD-3-Clause, Apache-2.0, MPL-2.0 OR Apache-2.0,
  Unlicense). v1.0 did not have this list. The NOTICE names it.
- RTX 30 / 40: the same output as v1.0 (checked on an RTX 4070: KL check and 50 / 50 identity prompts token-identical).
  The model file does not change. If you use v1.0 on an RTX 30 / 40 card, you do not need to update, except to get the
  licence list.
- Windows: `Kintsugi-Inkling-2-Mini-v1.0.1-win-x64.zip`, sha256 `73048398752fcc214c7b99dcb867aac2c8b597ed4f66b5086dac9a465703033a`.
- Linux: `Kintsugi-Inkling-2-Mini-v1.0.1-linux-x86_64.tar.gz`, sha256 `68031ebcb913f17db8198cd4e698738953aebcfa83c4b6d3c7229aef5370dba9`.
- Engine source: `Kintsugi-Inkling-2-Mini-v1.0.1-engine-src-a20cc419b.tar.gz`, the same file as the v1.0 source asset
  (sha256 `d0d934f5c8f6763477f4d8612000e6770e27b6260b426aa876460725319c6663`).

## v1.0 (2026-11-23)

- First release: Thinking Machines' Inkling 2 Mini in our own model file (every expert in EXL3 trellis code at 2 or 3
  bits), on our llama.cpp fork, with a 262,144-token window on one 12 GB card.
- The 8 global attention caches (the long context) use 4-bit (q4_0) K/V on a tiered cache: the first cells are in
  VRAM, the rest are in pinned system RAM. On an RTX 4070 with no display on it, 250,112 of the 262,144 cells are in VRAM.
  `INKLING_KV=q8_0` gives the 8-bit cache (fewer cells in VRAM).
  The 40 sliding-window caches are f16 and stay in VRAM.
- The launcher reads the memory that the NVIDIA driver keeps for itself, keeps the server under the rest, checks the
  driver (Windows: 580 or newer; Linux: 570 or newer) and stops with a clear message when the engine can not use the
  GPU.
- Thinking effort: the model's own default (`high`, 0.9); `INKLING_EFFORT` changes it. Sampling: the model maker's
  settings (temperature 1.0, top-p 1.0, top-k 0, min-p 0).
- Saved chats through the layer (Python 3.10 or newer): a long chat continues after a restart without a full read.
- A repetition guard (on by default): when the model repeats nearly the same tool call with short results, the server
  adds one short note to that request only and writes one WARN line. At two stuck points it broke the loop in 6 and 7
  of 10 tries, against 0 of 10 without it. `LLAMA_ARG_REPEAT_GUARD=0` or `--no-repeat-guard` turns it off.
- Two slots (opt-in, `INKLING_SLOTS=2`): two requests at the same time in one shared window. Fewer cells in VRAM,
  saved chats off, long answers not bit-equal to one slot (see the README).
- `-fa off` writes a WARN line in the normal log (the engine always runs Inkling 2 Mini with flash attention).
- Tested with Claude Code, Codex, Pi and OpenCode (5 of 6 tasks each); no malformed tool calls, no loops and no
  server errors. Details: `HARNESSES.md`.
- Windows: `Kintsugi-Inkling-2-Mini-v1.0-win-x64.zip`, sha256 `85ddccfac0d4434a205b1eb6269f4505da93573ce8801569d46a33869f127c2a`.
- Linux: `Kintsugi-Inkling-2-Mini-v1.0-linux-x86_64.tar.gz`, sha256 `906ab5cde3964c85723243520b774143b6d2901cd75be8c64db6f1996f76a6d4`.
- Engine source: `Kintsugi-Inkling-2-Mini-v1.0-engine-src-a20cc419b.tar.gz` (engine `a20cc419b`, build 10944), sha256 `d0d934f5c8f6763477f4d8612000e6770e27b6260b426aa876460725319c6663`.
