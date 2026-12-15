# HypSynth · Results

Interactive results of **HypSynth**, a bio-inspired multi-agent system for refining scientific hypotheses. Three AI auditors read the same evidence independently; a moderator modeled on the thalamus (ThalMod) weighs what they find, decides every proposal with a reason, and writes one refined hypothesis in which every claim traces back to a passage in a paper.

**Open the site:** the landing page is `index.html`; each project's full report is in `projects/<project>/`.

## Projects

| Project | Report | Data |
|---|---|---|
| Does the motor thalamus drive cortical state? | [`projects/thalamic-drive/`](projects/thalamic-drive/) | [`data/thalamic-drive/`](data/thalamic-drive/) |
| Do brain-state transitions predict cognitive flexibility? | [`projects/brain-state-transitions/`](projects/brain-state-transitions/) | [`data/brain-state-transitions/`](data/brain-state-transitions/) |
| Is there a scale at which cardiac rotors cause spiral waves? | [`projects/cardiac-causal-scale/`](projects/cardiac-causal-scale/) | [`data/cardiac-causal-scale/`](data/cardiac-causal-scale/) |

Each report is a single self-contained HTML file (no external resources). Papers are cited and linked by DOI; the papers themselves are not included.

## Status

These are pilot runs of a system in active development. Each project's scientific review is in progress, and the reports will be updated as reviews are completed and new runs are made.

The HypSynth code is not public yet; it will be released once the system is finalized. This repository contains results only.

## License

The results are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE). Passages quoted from published papers remain under their publishers' terms.

## People

Nima Dehghani — McGovern Institute for Brain Research, MIT. Supported by the MIT Generative AI Impact Consortium (MGAIC).

The design follows Dehghani & Wimmer, *A computational perspective of the role of the thalamus in cognition*, Neural Computation (2019), [doi:10.1162/neco_a_01197](https://doi.org/10.1162/neco_a_01197).
