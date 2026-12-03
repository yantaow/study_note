# Matrix multiplication: the 9/4 upper bound

Diagrammatic study notes by **Yantao Wu** for readers working with tensors
and tensor networks.

Last updated: **December 3, 2026**.

Both notes below are titled *Diagrammatic exposition of the 9/4 upper-bound
proof of the matrix multiplication exponent by OpenAI*. They present two
routes through the upper-bound argument.

| Note | PDF | Pages | Approach |
| --- | --- | ---: | --- |
| Elementary / content route | [elementary.pdf](upper_bound/elementary.pdf) | 40 | Content and matrix-extraction witnesses; an operational, resource-based presentation following the Shpilka exposition. |
| Tensor-character route | [character.pdf](upper_bound/character.pdf) | 37 | Tensor characters and polynomial-multiplication profiles; a presentation following the character-based argument in the original OpenAI upper-bound paper. |

## Suggested reading order

1. Start with **elementary.pdf** for the content-and-witness viewpoint.
2. Read **character.pdf** for the tensor-character formulation and comparison
   of the proof strategies.

The notes share background on the matrix multiplication tensor, bilinear
algorithms, tensor rank, asymptotic rank and degenerations. Their central
arguments use polynomial multiplication, midpoint and shifted-tripling
degenerations, shared-leg separation and growth bounds.

## Scope and filenames

- These are **expository study notes**, not the original research papers.
  In particular, `character.pdf` is Yantao Wu's character-route note, not an
  OpenAI-authored source PDF.
- This topic folder currently contains the **upper-bound notes only**; it
  does not include the separate lower-bound notes or tensor-network survey.
- The repository holds the compiled PDFs. LaTeX sources, finite-check
  scripts and source-paper references are maintained separately.
- Page counts refer to the PDFs currently included in this folder.

## Folder layout

```text
matmul_9_4/
├── CONTENTS.md
└── upper_bound/
    ├── elementary.pdf
    └── character.pdf
```

[Back to all topics](../CONTENTS.md)
