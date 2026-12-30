# Inkling-2-Mini Family Bubbling Tree

<p align="center"><img src="Thinking-Machines-typo.png" alt="Thinking Machines icon" width="240"></p>

[Launching the sparkling interactive drawing](https://pedramdindari.github.io/inkling-2-mini-family-tree/)

A living, bubbling, branching drawing mapping 39 seedlings sprawling from
[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
dwelling on Hugging Face: fine-tuning builds, merging siblings, uncensoring edits,
GGUF and shrinking encodings, tinkering modified quants (expert pruning, ternary
training, distilling, long-context reshaping), LoRA grafting adapters, and
speculative-decoding drafting helpers. Every sibling's swelling circle keeps
growing logarithmically according to its connecting lines dangling in the ring.

## Reading the bustling ring

- **Green** — the founding darling, the main towering model (`thinkingmachines/Inkling-2-Mini`).
- **Blue** — fine-tuning, merging, or adapting siblings.
- **Red** — plain shrinking encodings (GGUF or matching packaging) mirroring an existing checkpoint.
- **Half blue / half red** — *tinkering quants*: shrinking encodings doing extra
  altering — uncensoring, expert pruning, ternary or compression-aware training,
  distilling, long-context KV-cache reshaping, LoRA merging, or Cyber's LoRA
  splicing into quantized GGUF weights.
- **Grey** — drafting siblings speeding speculative decoding (DFlash2, DSpark-styled
  drafting heads, MTP-styled adapting heads).
- **Shimmering, twinkling gold halo** — the hosting repo supplies standalone LoRA or
  adapting weights (≤ 1 GiB) waiting for manual splicing, not just a baked-in
  merging checkpoint.
- **Solid linking line** — primary parenting (`base_model` tag dwelling on the Hub).
  **Dashed trailing line** — secondary borrowing: GSQ-RCO tensor/allocating sharing
  (Cyber, Swift GSQ-RCO, and Caveling GSQ-RCO pointing toward ISTA's GSQ-RCO
  offering), or AntiLoop-LoRA tagging Unbound while actually training on the
  founding model itself.

FlashPin's declared originating parent (`thinkingmachines/TML-d24-varloop-research`)
sits outside this gathering, leaving it dangling from the founding ring as its
nearest dwelling ancestor.

## Interacting & playing

- **Hovering** makes a sibling swell, unveiling its full naming, typing, and brief
  labeling right inside the bubbling circle.
- **Clicking** (without dragging) launches the sibling's Hugging Face listing in a
  fresh browsing tab.
- **Dragging** relocates a sibling, letting its new resting anchoring keep sticking.
- **Touching & sliding:** pinching brings zooming, single-finger dragging brings
  panning, and tapping brings opening. Labeling shrinks to the naming trailing `/`,
  appearing only during sufficient enlarging on screen.

## Positioning, tumbling & untangling

Siblings begin circling in an elliptical radiating ring surrounding the founding
model (offspring traveling clockwise in matching clusters, stepping outward by
branching rings). A running loss function — refreshing every flickering frame
through descending gradients — keeps untangling the sprawling web: penalizing
crossing solid lines and edges slashing through bystander bubbles, while jostling
collisions keep siblings separating and a gentle spring keeps tugging everything
toward its anchoring. Dashed trailing edges stay missing from crossing scoring and
counting. For this 37-sibling gathering, the settling simulation lands at 0 crossing
solid lines and 0 overlapping circles.

During touch browsing, the drawing builds inside a scaling world matching the
clearing between the heading and footing panels, fitting snugly before welcoming
pinching, zooming, and panning.

## Ranking & listing

Listing the 39 siblings ordered by trailing 30-day downloading, descending.
Downloading shows the Hub's `downloads` counting — its trailing 30-day tally (the
API's `downloadsAllTime` keeps mirroring that matching figure, hiding any lasting
total since launching); liking reflects continuing, accumulating tallying.

| Name | Creator | Downloads (last 30 days) | Likes |
| --- | --- | ---: | ---: |
| [Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | [unsloth](https://huggingface.co/unsloth) | 8,976,993 | 2,349 |
| [Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/sergiogmn/Inkling-2-Mini-Cyber-GGUF) | [sergiogmn](https://huggingface.co/sergiogmn) | 528,648 | 171 |
| [Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | [ISTA-DASLab](https://huggingface.co/ISTA-DASLab) | 457,380 | 1,192 |
| [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | [thinkingmachines](https://huggingface.co/thinkingmachines) | 453,258 | 5,080 |
| [Inkling-2-Mini-Unbound-GGUF](https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound-GGUF) | [nokeepai](https://huggingface.co/nokeepai) | 440,641 | 244 |
| [caveling-2-mini-GGUF](https://huggingface.co/caveman-so/caveling-2-mini-GGUF) | [caveman-so](https://huggingface.co/caveman-so) | 233,598 | 187 |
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
| [caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini) | [caveman-so](https://huggingface.co/caveman-so) | 4,134 | 364 |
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

Labeling notes explaining the middling, puzzling siblings: Compact-Coder,
PocketCoder, and Tenet keep pruning experts (128→100, varying per-layer trimming,
128→64) underneath their shrinking encodings; Caveling keeps fine-tuning the founding
model, then shipping a plain GGUF quant and a GSQ-RCO quant branching from Caveling
with a dashed ISTA reuse link; femto-mini keeps training ternary
experts with squeezing compression running in the looping; GALA-8 keeps reshaping
the KV caching for stretching long-context reading; FlashPin keeps distilling and
pinning bustling experts inside a GPTQ encoding; spellbreak's GGUF is a shrinking
encoding wrapping its uncensoring checkpoint (though the Hub keeps tagging the
founding model), so its parenting line here joins spellbreak's own sibling,
coloring it as a tinkering quant.

## Building & hosting

- **Streaming live:** https://pedramdindari.github.io/inkling-2-mini-family-tree/
- **Packing & sourcing:** [`index.html`](./index.html) — one standing HTML file needing zero building, zero bundling, zero external tooling.
- **Browsing Hugging Face:** clicking any sibling keeps launching its hosting repo; branching relies on reading model cards and checking `base_model` tagging.
- **Sporting an icon:** the Thinking Machines branding (tab icon and heading drawing) hails from Thinking Machines' crowning website icon.
- **Sibling pairing:** accompanying [qwen4-family-tree](https://github.com/PedramDindari/qwen4-family-tree), dwelling alongside each other inside the matching `Interactive Visualization` hosting folder.
