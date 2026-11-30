# The engine

The engine is a fork of [llama.cpp](https://github.com/ggml-org/llama.cpp): the same engine as our Kintsugi-27B
release, with Inkling 2 Mini support added. Only this engine can load the Kintsugi for Inkling 2 Mini model file. It
adds:

- **Trellis-coded experts**: the Escha trellis weights (EXL3 trellis format, 2- and 3-bit) for the MoE experts: decode
  and small batches run on the exllamav3 GEMV kernel (MIT, turboderp), and prompt reads use a tensor-core path on
  exactly decoded fp16 weights (the exact read).
- **Inkling 2 Mini** (arch `inkling2`, Unsloth's loop layout): the looped model (layers 6-17 run three times, each pass with its own K/V), the
  relative-position bias, the short convolutions, the attention sinks and the Inkling chat parser (tool calls and
  reasoning). Ported from Unsloth's llama.cpp mix `b12588-mix-c0c3de8` (MIT); see [CREDITS.md](../CREDITS.md) for the
  pull requests and their authors.
- **Quantized K/V in the banded attention**: the global attention reads a q4_0 K/V cache (the default; q8_0 on request) with the band bias
  and the per-query sinks, for decode and for prompt reads. Other builds read only f16 / bf16 / f32 K/V there.
- **A tiered K/V cache** (`--kv-vram-cells N`): the first N cells of each global K/V cache are in VRAM and the other
  cells are in pinned system RAM, in one CUDA address range. This is how the 262,144-token context fits a 12 GB card.
- **Batch-invariant kernels** (`GGML_CUDA_BATCH_INVARIANT=1`): the output for a token does not change with the batch
  it runs in.
- **Saved chats**: slot saves in the background, and delta saves (each save holds only the new part).
- **A spill guard**: a log line when the server's GPU memory goes past the card's usable limit.
- **A repetition guard** for agent loops (on by default for Inkling 2 Mini): see below.
- **Tool-call blocks on requests with no tools (v1.0.2)**: code that the model writes in a tool-call block goes to the
  answer as a code block: see below.
- **Two slots (opt-in)**: Inkling 2 Mini can run with `-np 2 --kv-unified` (two requests at the same time, one shared
  window). The bundle launchers turn it on with `INKLING_SLOTS=2`. See "Known limits".

## Repetition guard

Sometimes the model calls the same tool again and again with nearly the same arguments and gets short results back
(for example `echo end1`, `echo end2`, ...). The server checks the end of each chat request for this: the last 6
assistant turns each made one call to the same tool, each call's arguments are nearly the same as the call before
(digits are ignored), and each result has 200 characters or fewer. Then the server adds one short note as the newest
message of that request only: "You have made nearly the same <tool> call <N> times in a row. Try a different step or
give your answer." The note is not in the client's own history. Each time the guard acts, the server log gets one WARN
line at the normal log level: `repetition guard (<endpoint>): N calls to '<tool>' in a row (rule 1, ...)`. The check
covers the chat, Anthropic messages and Responses endpoints.

- On by default for Inkling 2 Mini, off for other models. To turn it off: `--no-repeat-guard` (in the bundles:
  `INKLING_EXTRA=--no-repeat-guard`) or the environment variable `LLAMA_ARG_REPEAT_GUARD=0`. `--repeat-guard` turns it
  on for any model.
- Measured effect: at two stuck points it broke the loop in 6 and 7 of 10 tries, against 0 of 10 without it. When it
  does not act, the output does not change (50 of 50 test prompts token-identical with the guard on and off).
- After the guard acts, the next request reads about 4,000 tokens of the prompt again, one time.
- `--help` also names a second rule (8 or more calls to one tool); the server does not use that rule in this release.

## Tool-call blocks on requests with no tools

**What.** On a chat request that sends no tools, Inkling 2 Mini sometimes ends its text block after one sentence and
writes its action as a tool-call block: a `<|message_model|>` header with no content tag that holds the code, or a
named call `<|message_model|>NAME<|content_invoke_tool_json|>{"name": ..., "args": {...}}`. The Inkling chat parser
has no rule for such a block when no tools are declared, so up to v1.0.1 it stopped there: the client got the sentence
and nothing after it. A client that runs fenced code blocks found no code.

**How.** From v1.0.2 the final read of such a reply reads on from where the parser stopped (`common/chat.cpp`,
`common_chat_inkling_stray`):

- Code becomes a fenced block: ```python, or ```bash for a shell call that does not hold Python. The code is the one
  code argument of the call (`code`, `python`, `script`, `source`, `command`, `cmd`, or the only argument of a code
  tool). A single call `f(x)` from a header becomes `print(f(x))` (the model writes it as a REPL line).
- A call with no code becomes its JSON under one note line: `(tool call NAME not run: this request declares no tools)`.
- A block that already holds a fenced block, or a header that does not read as code, is kept as text.
- The server writes one WARN line for each reply that it changes: `inkling2: a reply on a request with no tools wrote
  N tool-call block(s); ...`.
- Not changed: the tokens of the model (generation, sampling and the GPU code are not touched), requests that declare
  tools (with any `tool_choice`), replies with no such block, and every streamed (partial) read. A stream gets the block
  as its last content delta. Thinking blocks after the stop are not added to the reasoning, and the read ends at a
  special token of another role (for example `<|message_user|>`), so no Inkling tag goes to the content.
- On by default. `INKLING_STRAY_CALLS=0` in the server's environment gives the v1.0.1 behaviour.

**Measured.** CPU replay of 1,185 captured raw first replies of AppWorld agent tasks (no tools sent) through this
parser: with the switch off the parser gives the content that the v1.0.1 server returned (834 of 834 recorded
replies); the 733 replies with no tool-call block are byte-identical with the switch on and off; the 447 changed
replies all hold a tool-call block. On this model file's 417 captured replies, the replies with no code block fell from
62 to 3, and the code of the changed replies ran with no error in 54 of 59 (in a fresh AppWorld world of each task).
On the RTX 4070 (GPU gate, the same 417 tasks sampled with v1.0.1 and v1.0.2): replies with no code block 64 -> 11 of
417 (5 of them in both: cut at the 1,024-token limit); the 358 replies with no tool-call block byte-identical, all 417
with the same reasoning; the rescued code ran with no error in 50 of 53.

**Downsides.** It rescues the output; it does not cure the habit. The cleaner client fix is to declare one code tool
and run its calls. Not every rescued call runs. We do not claim more solved tasks: in our earlier full-task tests of
this kind (40 AppWorld tasks) the dead turns fell but the pass count did not change by a significant amount. A client
that read the old reply now gets more text in its place. A call with no code is shown, not run.

The rules were first made and measured on another engine: patch 0050 of Mia's AI Lab's Inkling 2 Mini recipe for
TensorFold. Our state machine is a C++ port of TensorFold's Inkling 2 reply parser (by ajensenwaud, Apache-2.0; see
[CREDITS.md](../CREDITS.md) and `licenses/LICENSE-tensorfold`).

## Source

The source of each release build is a release asset. Licence: MIT, the same as llama.cpp (`LICENSE` in the tar).

The engine source archive is the same tree as Kintsugi-27B's engine (its README names that project); v1.0 and v1.0.1
build it at commit `a20cc419b` (build 10944) with the Inkling port and the pinned web UI, and v1.0.2 at commit
`de9d7a669` (build 10946: `a20cc419b` + the tool-call block reading, 5 files: `common/chat.cpp`, `common/chat.h`,
`tools/server/server-common.cpp`, `tools/server/server-schema.cpp`, `tests/test-chat.cpp`). Each release engine is
built from its exact archive, so you can rebuild it and compare.

| Engine | Bundles | Source asset | sha256 |
|---|---|---|---|
| `a20cc419b` | v1.0 (Windows and Linux) | `Kintsugi-Inkling-2-Mini-v1.0-engine-src-a20cc419b.tar.gz` (40,078,993 bytes) | `d0d934f5c8f6763477f4d8612000e6770e27b6260b426aa876460725319c6663` |
| `a20cc419b` | v1.0.1 (Windows and Linux; the same archive, more GPU code) | `Kintsugi-Inkling-2-Mini-v1.0.1-engine-src-a20cc419b.tar.gz` (40,078,993 bytes) | `d0d934f5c8f6763477f4d8612000e6770e27b6260b426aa876460725319c6663` |
| `de9d7a669` | v1.0.2 (Windows and Linux) | `Kintsugi-Inkling-2-Mini-v1.0.2-engine-src-de9d7a669.tar.gz` (40,087,814 bytes) | `90354e0e66a430d0e841a79e69a822684f652149cedc0ac68ea7b06f2f42e529` |

## Build

The release builds leave out the Mirai S kernels that are also in this source (`GGML_CUDA_MIRAI=OFF`) and build the web
UI from the `tools/ui/dist` folder of the source archive (no download). The configure lines of the v1.0 engines
are below. The v1.0.1 and v1.0.2 engines use the same lines with `-DCMAKE_CUDA_ARCHITECTURES="75-real;86-real;89-real;90;120-real"`
(CMake turns `120-real` into `120a-real`; the plain `90` gives the H100 / H200 code and the portable compute_90 PTX);
v1.0.2 also uses `-DLLAMA_BUILD_COMMIT=de9d7a669 -DLLAMA_BUILD_NUMBER=10946`:

Windows (MSVC 19.44, CUDA 13):

```
cmake -S <source> -B <build> -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="75-real;86-real;89-real" -DGGML_CUDA_MIRAI=OFF -DLLAMA_BUILD_UI=ON -DLLAMA_USE_PREBUILT_UI=OFF -DGGML_CUDA_GRAPHS=ON -DLLAMA_BUILD_SERVER=ON -DLLAMA_BUILD_TESTS=ON -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_CURL=OFF -DGGML_RPC=OFF -DGGML_BLAS=OFF -DGGML_NATIVE=OFF -DGGML_CCACHE=OFF -DLLAMA_BUILD_COMMIT=a20cc419b -DLLAMA_BUILD_NUMBER=10944
cmake --build <build> --target llama-server test-backend-ops llama-perplexity
```

Linux (Ubuntu 22.04, GCC 11.4, CUDA 12.8):

```
cmake -S . -B <build> -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="75-real;86-real;89-real" -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_CUDA_HOST_COMPILER=g++ -DGGML_CUDA_MIRAI=OFF -DLLAMA_BUILD_UI=ON -DLLAMA_USE_PREBUILT_UI=ON -DGGML_CUDA_GRAPHS=ON -DLLAMA_BUILD_SERVER=ON -DLLAMA_BUILD_TESTS=ON -DLLAMA_BUILD_EXAMPLES=OFF -DLLAMA_CURL=OFF -DGGML_RPC=OFF -DGGML_BLAS=OFF -DGGML_NATIVE=OFF -DGGML_CCACHE=OFF -DCMAKE_BUILD_RPATH='$ORIGIN' -DCMAKE_INSTALL_RPATH='$ORIGIN' -DGGML_CUDA_NCCL=OFF -DLLAMA_BUILD_COMMIT=a20cc419b -DLLAMA_BUILD_NUMBER=10944
cmake --build <build> --target llama-server llama-perplexity test-backend-ops
```

- **Linux:** `-DGGML_CUDA_NCCL=OFF` matters: with NCCL on, the engine needs `libnccl.so.2`, which a machine with only
  the NVIDIA driver does not have. The bundle also carries `libgomp.so.1` (see its NOTICE). The `tools/ui/dist` folder
  of the source archive is used before any download of a prebuilt UI.
- **One GPU family only:** set `CMAKE_CUDA_ARCHITECTURES` to it, for example `86-real` (RTX 30), `89-real`
  (RTX 40), `90-real` (H100 / H200) or `120-real` (RTX 50). v1.0.1 supports RTX 30, 40 and 50 cards and H100 / H200;
  the build also holds `75-real` code, which is not supported for this model yet.
- **Portable code (PTX):** a card that has no native code in the build runs the compute_90 PTX, but this engine does
  not set its kernel choices for such a card. The bundle launchers stop on such cards (for example compute capability
  10.0 or 12.1).
- **CUDA toolkit:** 12.2 or newer (12.8 or newer for RTX 50 code). The Windows bundle uses CUDA 13; the Linux bundle
  uses CUDA 12.8.

## Known limits

- On Windows, OpenCode runs shell commands in PowerShell; the model sometimes writes bash syntax there and can get stuck repeating trivial commands. The repetition guard (above) adds a note in that case, but it does not always break the loop; then stop the turn and ask the model to use the edit tool.
- Inkling 2 Mini always runs with flash attention. With `-fa off`, the engine turns it on and writes a WARN line at the
  normal log level ("needs flash attention: flash_attn disabled -> on").
- One slot by default: with no `-np`, the server takes 1 slot. `-np 2 --kv-unified` (the bundles: `INKLING_SLOTS=2`)
  runs two slots that share one window. Limits of two slots: fewer K/V cells fit in VRAM (on an idle RTX 4070 with
  Windows 228,864 in place of 250,112, because each slot keeps its own sliding-window caches); saved conversations
  (the layer) are off; a long answer at temperature 0 is not bit-equal to the same request with one slot (where two
  tokens have almost the same probability, the batch layout can change which one comes first); and two slots do not
  make one user faster: with two long prompts at the same time, the total speed was about 10 % higher than one slot,
  and each slot was slower.
- K/V cache types other than f16, q8_0 and q4_0 (for example q5_0) refuse at start with a clear message.

## NVIDIA driver

- **Windows bundle:** it carries the CUDA 13 runtime, which needs driver 580 or newer. The launcher stops with a
  message on an older driver.
- **Linux bundle:** it carries the CUDA 12.8 runtime and works with driver 570 or newer. If the driver refuses the
  default type of pinned host memory (570 family), the engine uses the host NUMA type and writes one WARN line. If the
  driver refuses both, the load stops with "update the NVIDIA driver to 580 or newer". Test switch:
  `GGML_CUDA_HOSTMEM_FORCE=host|numa|pinned`.

## Where it comes from

- **llama.cpp** by the ggml authors and all its contributors (MIT).
- **Unsloth's llama.cpp mix** (MIT): the Inkling 2 Mini code, the banded flash-attention kernel and the parser we port.
- **Project Maya** ([maya-inkling-mini](https://github.com/alesha-pro/maya-inkling-mini), MIT; Peasant Smith and the
  Project Maya contributors, Niko1221 and the Strata contributors, Alexey Fateev, cobra91): the launch-overhead
  measurement and the idea to fuse the small glue launches; our fused ops are our own kernels and copy no Maya code.
  Its licence is `licenses/LICENSE-project-maya` (also in this folder).
- **PrismML's fork** ([PrismML-Eng/llama.cpp](https://github.com/PrismML-Eng/llama.cpp), MIT) is the direct base.
- **turboderp (exllamav3)** and **Ajay9o9 (llama.cpp-escha)**: kernels in the engine base (they run the coded experts).

The full list is in [CREDITS.md](../CREDITS.md).
