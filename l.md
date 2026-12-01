ANTI-SLOP LICENSE (ASL)
Version 0.1 (Draft) — Copyleft Anti-Training & Anti-Synthesis Terms

Preamble
This license adapts the reciprocal ("copyleft") spirit of the GNU General
Public License to protect human-authored works from automated machine-learning
ingestion, model training, and uncurated synthetic generation ("slop"), while
preserving the freedom to read, inspect, modify, and share human-created works.

1. Definitions
- "The Work" means any source code, documentation, prose, data, or creative
  asset distributed under this License, including any Modifications.
- "Modification" means any work based on, derived from, adapted from, or
  combined with The Work in a manner that creates a derivative or collective
  work under applicable copyright law.
- "Automated Training or Synthesis" means using The Work—in whole or in part,
  directly or indirectly—to train, fine-tune, validate, weight, align, or
  populate datasets, vector stores, or retrieval indices used by machine
  learning, statistical, or generative AI models to produce automated or
  synthetic output.
- "Deterministic Tooling" means compilers, assemblers, linkers, type checkers,
  static analyzers, formatters, test runners, and diff/patch utilities operating
  without statistical or generative model inference.

2. Grant of Rights
Subject to the conditions of this License, the Licensor grants You a worldwide,
royalty-free, non-exclusive copyright license to:
  (a) Reproduce and inspect The Work;
  (b) Modify The Work and create Modifications; and
  (c) Distribute or make available copies of The Work and Modifications,
      provided that all conditions in Sections 3 and 4 are satisfied.

3. Anti-Slop Covenant (No AI Training or Synthetic Generation)
You SHALL NOT use The Work, or permit The Work to be used, for Automated
Training or Synthesis. This restriction applies regardless of whether the
resulting model, dataset, weights, or generated output is commercial,
non-commercial, open-weight, or internal.

Deterministic Tooling is permitted. Human authors may read and write code or
prose aided by standard non-generative developer tools, provided no portion of
The Work is fed into Automated Training or Synthesis.

4. Reciprocal Propagation ("Anti-Slop Copyleft")
If You distribute, convey, or make available any Modification:
  (a) You MUST license the Modification as a whole under this Anti-Slop License
      (or a later version explicitly designated by the Licensor);
  (b) You MUST include a prominent copy of this License and retain existing
      copyright and anti-slop notices; and
  (c) You MUST NOT impose additional restrictions (such as DRM, anti-reverse-
      engineering clauses on human inspection, or conflicting terms) that
      contradict this License.

5. Circumvention & Downstream Laundering
You may not bypass Section 3 or Section 4 by routing The Work through an
intermediary service, scraper, data broker, contractor, or translation/reformatting
step intended to strip provenance or launder The Work into training data.

6. Disclaimer of Warranty and Limitation of Liability
THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE, AND NON-INFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY ARISING FROM THE
WORK OR ITS USE.
