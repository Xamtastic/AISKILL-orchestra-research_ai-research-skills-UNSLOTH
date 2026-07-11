# Unsloth Skill

Expert guidance for fast fine-tuning with Unsloth - 2-5x faster training, 50-80% less memory, LoRA/QLoRA optimization. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

Covers Unsloth, a fine-tuning library optimized for speed and reduced memory use on
consumer GPUs, auto-generated from its official documentation. Note this particular
conversion is thinner than most in this registry -- the source skill itself was still in
an early, mostly-scaffolded state at conversion time (its own notes describe quick-
reference patterns as "to be added as you use the skill"), so treat the bundled reference
material as a starting point to consult and expand, not a complete guide.

Reach for this as a first-pass reference when fine-tuning with Unsloth specifically, with
the expectation that some details may need verifying against Unsloth's own current docs
rather than assuming full coverage here.

Converted from Orchestra-Research's AI-Research-SKILLs collection under an MIT license,
verified against the Cup and Ring Registry -- its content is unmodified from the original
author's instructions beyond the mechanical .aiskill packaging conversion.

**Version:** 1.0.0
**Author:** Xamtastic
**License:** MIT
**Package ID:** `com.xamtastic.ai-research-skills.unsloth`
**Package UUID:** `16429f76-f3e6-4943-95c6-3d75bb541c3b`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`
- `process.exec`

## Permissions

- **`filesystem.read`** — paths: `**/*.py`
- **`filesystem.write`** — paths: `out*/**`
- **`process.exec`** — commands: `pip install *`, `python *.py *`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
