# TokenEconomizer (vendored)

A self-contained Claude Code plugin bundle built with `scripts/build_plugin.py` from
https://github.com/microsoft/TokenEconomizer (MIT, Copyright (c) 2026 Microsoft).

Paper: "TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents"
(arXiv:2610.22732) — Aaron J. Li, Weijia Xu, Chandan Singh, Zixiao Chen, Jeevana Priya Inala,
Charlotte Siska, Acar Tamersoy, Bin Yu, Ion Stoica, Michel Galley, Jianfeng Gao.

Mirrored via the user's own fork: https://github.com/PRushi00/TokenEconomizer
(`sync` that fork, then rerun `python scripts/build_plugin.py` and copy the output here, to update).

Three mechanisms: micro-skills (repo facts learned across sessions, off by default), tool pruning
(drops tools a repo never uses), and a loop guard (nudges a stuck turn). See LICENSE for terms.
