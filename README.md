# Inkling-2-Mini Family Bubble Tree

<p align="center"><img src="thinking-machines.png" alt="Thinking Machines icon" width="120"></p>

[Open the interactive visualization](https://pedramdindari.github.io/inkling-2-mini-family-tree/)

An interactive bubble tree of the 37 models in this curated set derived from
[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
on Hugging Face: fine-tunes, merges and abliterations, GGUF and other quantizations,
modified quants (pruned, ternary, distilled, long-context editions), LoRA adapters and
speculative-decoding drafters. Bubble size grows logarithmically with the number of
connections a model has in the graph.

## Read the graph

- **Green** — the main model (`thinkingmachines/Inkling-2-Mini`).
- **Blue** — fine-tune / merge / adapter checkpoints.
- **Red** — plain quantizations (GGUF or other formats) of a checkpoint.
- **Half blue / half red** — *modified quants*: a quantization that also modifies the
  model — abliteration, expert pruning, ternary or compression-aware training,
  distillation, a long-context/KV-layout edition, or a merged LoRA edit.
- **Grey** — draft models for speculative decoding (DFlash2, DSpark-style heads,
  MTP-style adapters).
- **Shimmering gold halo** — the repository ships standalone LoRA/adapter weights
  (≤ 1 GiB) you can apply yourself, not only a merged checkpoint.
- **Solid line** — primary lineage (`base_model` on the Hub). **Dashed line** —
  secondary relationship: GSQ-RCO tensor/allocation reuse (Cyber, Swift GSQ-RCO →
  ISTA's GSQ-RCO release), or AntiLoop-LoRA which is tagged against Unbound but was
  trained on the base model itself.

FlashPin's declared base (`thinkingmachines/TML-d24-varloop-research`) is outside
this set, so it hangs from the root as its nearest in-set ancestor.

## Interact

- **Hover** a bubble to grow it and reveal its full name, type and notes.
- **Click** a bubble (no drag) to open its Hugging Face repo in a new tab.
- **Drag** a bubble to move it — the new position sticks.
- **On touch devices:** pinch to zoom, drag with one finger to pan the canvas,
  tap a bubble to open it. Labels show the model name only, and only once the
  bubble is large enough on screen.

## Layout & untangling

Models start in an elliptical radial tree around the base model (children placed
clockwise in family groups, depth rings outward). A live loss — computed every
frame by gradient descent — then untangles the drawing: it penalizes crossings
between solid edges and lines passing through unrelated bubbles, while collision
resolution keeps bubbles apart and a weak spring holds the radial layout.
Dashed secondary edges are excluded from the crossing loss and count. The
simulation settles at 0 solid crossings and 0 overlaps for this set.

On touch devices the tree is laid out in a world whose aspect matches the area
between the header and footer, fitted exactly on screen, then pinch-zoomable
and pannable.

## Models

Sorted by last-30-days downloads, descending. Downloads are the Hub's
`downloads` figure — its trailing-30-days count (the API's `downloadsAllTime`
mirrors the same number, so no true since-inception total is exposed); likes are
cumulative.

| Name | Creator | Downloads (last 30 days) | Likes |
| --- | --- | ---: | ---: |
| [Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | [unsloth](https://huggingface.co/unsloth) | 8,976,993 | 2,349 |
| [Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/sergiogmn/Inkling-2-Mini-Cyber-GGUF) | [sergiogmn](https://huggingface.co/sergiogmn) | 528,648 | 171 |
| [Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | [ISTA-DASLab](https://huggingface.co/ISTA-DASLab) | 457,380 | 1,192 |
| [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | [thinkingmachines](https://huggingface.co/thinkingmachines) | 453,258 | 5,080 |
| [Inkling-2-Mini-Unbound-GGUF](https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound-GGUF) | [nokeepai](https://huggingface.co/nokeepai) | 440,641 | 244 |
| [Inkling-2-FlashPin-26B-GGUF](https://huggingface.co/kevinexus/Inkling-2-FlashPin-26B-GGUF) | [kevinexus](https://huggingface.co/kevinexus) | 175,466 | 2 |
| [Inkling-2-Mini-OBLITERATED](https://huggingface.co/OBLITERATUS/Inkling-2-Mini-OBLITERATED) | [OBLITERATUS](https://huggingface.co/OBLITERATUS) | 133,163 | 162 |
| [Inkling-2-Mini-uncensored-GGUF](https://huggingface.co/spellbreak/Inkling-2-Mini-uncensored-GGUF) | [spellbreak](https://huggingface.co/spellbreak) | 119,553 | 12 |
| [Inkling-2-Mini-DFlash2](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2) | [incoai](https://huggingface.co/incoai) | 110,351 | 75 |
| [Inkling-2-Mini-Ora-GGUF](https://huggingface.co/oracomputing/Inkling-2-Mini-Ora-GGUF) | [oracomputing](https://huggingface.co/oracomputing) | 56,628 | 298 |
| [Swift-Inkling-2-Mini-GGUF](https://huggingface.co/ukisai/Swift-Inkling-2-Mini-GGUF) | [ukisai](https://huggingface.co/ukisai) | 50,317 | 29 |
| [Inkling-2-Mini-Thinkingless-GGUF](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF) | [Ash-Eriga](https://huggingface.co/Ash-Eriga) | 41,457 | 47 |
| [Swift-Inkling-2-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Inkling-2-GSQ-RCO-GGUF) | [ukisai](https://huggingface.co/ukisai) | 38,834 | 84 |
| [Majorana-1-GGUF](https://huggingface.co/SyzygyResearch/Majorana-1-GGUF) | [SyzygyResearch](https://huggingface.co/SyzygyResearch) | 33,151 | 45 |
| [Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | [orcarouter](https://huggingface.co/orcarouter) | 27,002 | 572 |
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | [FermionResearch](https://huggingface.co/FermionResearch) | 19,361 | 1,105 |
| [caveling-2-mini-GSQ-RCO-GGUF](https://huggingface.co/caveman-so/caveling-2-mini-GSQ-RCO-GGUF) | [caveman-so](https://huggingface.co/caveman-so) | 17,603 | 26 |
| [femto-mini-1.0_26B_GGUF](https://huggingface.co/femtoAI/femto-mini-1.0_26B_GGUF) | [femtoAI](https://huggingface.co/femtoAI) | 17,156 | 41 |
| [Inkling-2-Mini-GGUF](https://huggingface.co/QUASAR-QAT/Inkling-2-Mini-GGUF) | [QUASAR-QAT](https://huggingface.co/QUASAR-QAT) | 15,081 | 5 |
| [Inkling-2-Mini-Maya-GGUF](https://huggingface.co/peasantsmith/Inkling-2-Mini-Maya-GGUF) | [peasantsmith](https://huggingface.co/peasantsmith) | 13,674 | 21 |
| [Neutrino-2-Draft](https://huggingface.co/FermionResearch/Neutrino-2-Draft) | [FermionResearch](https://huggingface.co/FermionResearch) | 11,326 | 19 |
| [Tess-4.5-26B-A3B-GGUF](https://huggingface.co/migtissera/Tess-4.5-26B-A3B-GGUF) | [migtissera](https://huggingface.co/migtissera) | 8,186 | 45 |
| [GALA-8-GGUF](https://huggingface.co/InterpreticAI/GALA-8-GGUF) | [InterpreticAI](https://huggingface.co/InterpreticAI) | 5,162 | 4 |
| [Inkling-2-Mini-Uncensored](https://huggingface.co/OpenUncensored/Inkling-2-Mini-Uncensored) | [OpenUncensored](https://huggingface.co/OpenUncensored) | 4,705 | 244 |
| [Inkling-2-Mini-Unbound](https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound) | [nokeepai](https://huggingface.co/nokeepai) | 4,251 | 257 |
| [Majorana-1](https://huggingface.co/SyzygyResearch/Majorana-1) | [SyzygyResearch](https://huggingface.co/SyzygyResearch) | 3,579 | 408 |
| [Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) | [strata-engine](https://huggingface.co/strata-engine) | 3,407 | 416 |
| [Tenet-Inkling-2-Mini-14B-A3B-Compact-Terse-Unslop-v4-GGUF](https://huggingface.co/tenet-lab/Tenet-Inkling-2-Mini-14B-A3B-Compact-Terse-Unslop-v4-GGUF) | [tenet-lab](https://huggingface.co/tenet-lab) | 3,031 | 0 |
| [PocketCoder-13B-A3B](https://huggingface.co/freesilicon/PocketCoder-13B-A3B) | [freesilicon](https://huggingface.co/freesilicon) | 2,686 | 6 |
| [Inkling-2-Mini-speculator.dflash2](https://huggingface.co/RedHatAI/Inkling-2-Mini-speculator.dflash2) | [RedHatAI](https://huggingface.co/RedHatAI) | 2,102 | 8 |
| [Inkling-2-Mini-Compact-Coder-8GB-GGUF](https://huggingface.co/banyohavlusu23/Inkling-2-Mini-Compact-Coder-8GB-GGUF) | [banyohavlusu23](https://huggingface.co/banyohavlusu23) | 2,013 | 5 |
| [Tess-4.5-26B-A3B](https://huggingface.co/migtissera/Tess-4.5-26B-A3B) | [migtissera](https://huggingface.co/migtissera) | 1,892 | 111 |
| [Swift-Inkling-2-Mini](https://huggingface.co/ukisai/Swift-Inkling-2-Mini) | [ukisai](https://huggingface.co/ukisai) | 1,878 | 43 |
| [Inkling-2-Mini-uncensored](https://huggingface.co/spellbreak/Inkling-2-Mini-uncensored) | [spellbreak](https://huggingface.co/spellbreak) | 797 | 20 |
| [Inkling-2-Mini-abliterated](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated) | [orcarouter](https://huggingface.co/orcarouter) | 740 | 47 |
| [Inkling-2-Mini-Thinkingless](https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless) | [Ash-Eriga](https://huggingface.co/Ash-Eriga) | 519 | 146 |
| [Inkling-2-Mini-AntiLoop-LoRA](https://huggingface.co/Chris0105/Inkling-2-Mini-AntiLoop-LoRA) | [Chris0105](https://huggingface.co/Chris0105) | 199 | 3 |

Classification notes for the ambiguous cases: Compact-Coder, PocketCoder and Tenet
prune experts (128→100, asymmetric per-layer, 128→64) under their quantizations;
femto-mini trains ternary experts with compression in the loop; GALA-8 changes the
KV layout for long context; FlashPin distills/pins hot experts into a GPTQ quant;
spellbreak's GGUF is a quant of its abliterated checkpoint (the Hub tags its base
as the root model), so its primary parent here is the spellbreak checkpoint and it
is shown as a modified quant.

## Project

- **Live page:** https://pedramdindari.github.io/inkling-2-mini-family-tree/
- **Source:** [`index.html`](./index.html) — single self-contained HTML file, no build step, no dependencies.
- **Hugging Face:** click any bubble to open that model’s repository; lineage is from model cards and `base_model` relation tags.
- **Icon:** the Thinking Machines icon (favicon and above) is from Thinking Machines’ website favicon.
- Companion to [qwen4-family-tree](https://github.com/PedramDindari/qwen4-family-tree); both live side by side under the `Interactive Visualization` parent folder.
