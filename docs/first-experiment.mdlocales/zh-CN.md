# M0: Hold a light level another bench can reproduce

## Question

Can AI assistance reach and hold a measurable physical target more reliably than a simple controller under identical limits? Publish negative results, too.

## Protocol

Use an enclosed low-power visible LED and an independent light sensor. Declare the calibration or normalization, sampling interval, target band, allowed start conditions, timeout and hold duration before each campaign. Do not infer brightness from the command. Use shared, shuffled starting conditions across three strategies: a fixed setting, a simple deterministic feedback controller, and AI assistance restricted to a finite set of high-level actions. Start with 20 trials per strategy as a proposal, not a measured result.

Record success and total counts, error, time to reach the target, time in band, and failed or stopped runs. Store raw sensor and action traces, instrument and software revisions, seeds when simulated, and stop reasons. Label all results simulated, measured on one bench, or independently replicated.

## Stop behavior

Reject disallowed actions, stop on missing or stale readings, enforce bounded action and time budgets, and provide a physical stop and inactive state on the bench. Keep the equipment disconnected until an independent review of the fixture, limits and experiment. No lasers, clinical use or raw hardware access for the model.

## Milestones

1. Publish the protocol and a runnable simulation with missing-reading, stale-reading and invalid-action checks.# AtomLoop Lab · 简体中文

**AI 能否改变一个物理状态、证明改变确实发生，并让另一个团队复现？**

首个提案用低功率可见光 LED 和独立传感器，比较固定设置、简单反馈控制与 AI 辅助策略能否达到并维持目标光强。目前是筹备阶段，未宣称已有实测结果。欢迎用中文提交实验、仿真、复现结果或翻译建议。

[English README](../README.md) · [Contributing](../CONTRIBUTING.md) · [Draft charter](../GOVERNANCE.md)

2. Compare the three strategies on a supervised bench and publish measured evidence.
3. Ask a second team to repeat the benchmark and publish any mismatches.
4. Consider a second low-risk physical domain only after the measurement record has proved useful across benches.
