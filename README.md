# AtomLoop Lab

**Can an AI make a physical change, prove that it happened, and repeat it on someone else’s bench?**

Imagine asking a system to make a spot of light brighter and keep it there. Writing “done” is easy. Holding that brightness when the starting condition changes, then giving another lab enough evidence to reproduce the result, is the interesting part.

AtomLoop Lab is an open research project for AI-driven physical experiments. Our long-term aim is to discover reliable ways for AI to change the state of matter. We start with effects we can measure on an ordinary bench. The name points to the ambition; the first experiment does not claim atomic-scale control.

## What we are building

**Propose → check limits → act → measure → compare → repeat or stop.**

The model proposes a bounded next step. A deterministic controller enforces the allowed devices, commands and limits. An independent measurement channel tests whether the intended effect actually occurred. Each run keeps a record of the instruments, settings, observations, failures and stop reasons. Simulation, bench testing and independent replication are reported separately.

## First benchmark: hold a light level

Use an enclosed, low-power visible LED and a separate light sensor. From different starting levels, reach a declared sensor target and hold it. Compare a fixed setting, a simple feedback controller and an AI-assisted strategy on the same trial conditions. Measure target error, time to target, time in range, and failures. The first win is a reproducible measurement, even if the simple controller beats the AI.

The [first experiment brief](docs/first-experiment.md) explains how to score it. **Status: founding proposal. No simulator, hardware runs or validation results are claimed yet.**

## Help build it

- **No hardware?** Propose one simulator fixture or a test for a missing or stale reading.
- **Have a bench?** Review the measurement protocol or contribute a documented replication with raw readings and calibration details.
- **Work in controls, physics or materials?** Propose a low-risk, reversible physical effect and an independent way to measure it.
- **Want to translate or organize?** Review a language page, improve onboarding, or comment on the [draft governance charter](GOVERNANCE.md).

Open an Issue with an idea or a Pull Request with a small improvement. A failed run with good evidence is a valid contribution. See [Contributing](CONTRIBUTING.md).

## Languages

[English](README.md) · [简体中文](locales/zh-CN.md) · [हिन्दी](locales/hi.md) · [Español](locales/es.md) · [العربية](locales/ar.md) · [Français](locales/fr.md) · [বাংলা](locales/bn.md) · [Português](locales/pt.md) · [Bahasa Indonesia](locales/id.md) · [اردو](locales/ur.md)

English is the reference version. The other pages are short contributor entry points. Issues are welcome in any language; maintainers should post a short English summary when a decision affects the whole project.

## Research we build on

[NIST’s autonomous experiments](https://www.nist.gov/mml/mmsd/data-and-ai-driven-materials-science-group/autonomous-methods) show how measurement can drive the next experiment. [Bluesky/Ophyd](https://blueskyproject.io/ophyd/) shows how to separate device-specific control from experiment logic. [InSpatio-R2S2R](https://github.com/inspatio/InSpatio-R2S2R) is a reference for separating simulation evidence from deployment evidence. Our starting contribution is one portable benchmark and an evidence format that lets different people compare and replicate runs.

## Stewardship

AtomLoop Lab starts as a community project with a public draft charter, not an incorporated foundation or a fundraising vehicle. We can consider neutral fiscal sponsorship or an independent foundation once the community and maintenance needs justify it. [MIT License](LICENSE).
