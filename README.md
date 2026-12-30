# Engineering Prd TDD Playbook Skill for Muse AI

![Animated demo](demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An engineering PRD TDD playbook skill for Muse AI that runs a pragmatic engineering playbook: PRD, vertical slices, test-driven development, and review.

This engineering PRD TDD playbook is for creators and builders who use Muse AI and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable engineering PRD TDD playbook workflow instead of improvising each time.

**Platform:** for Muse AI  
**Tier:** Overpower (Overpower)

## What it produces

A complete engineering PRD TDD playbook deliverable: write a lean prd: problem, scope, non-goals; slice work vertically, each slice shippable; tdd per slice: failing test, code, refactor; review gate: diff against prd and tests; ship note: changelog, rollback, follow-ups.

## Install

To install this engineering PRD TDD playbook: copy this folder into your Muse custom-skills directory, keeping `SKILL.md` at the top level; or paste `SKILL.md` into a Muse conversation as instructions. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (feature/problem statement; stack and constraints; users and success metric; deadline/risk level), then ask it to run the engineering PRD TDD playbook workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Indie game feature PRD.

Output (shortened):

> Slices, TDD plan, gates.

See `examples.md` for three worked examples.

## Guardrails

- Tests must run and pass, not just exist.
- No scope creep without updating the PRD.

## FAQ

**Is this engineering PRD TDD playbook official?** No. It is an independent, MIT-licensed skill for Muse AI, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Thumbnail Design Taste Check Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-thumbnail-design-taste-check)
- [Growing Agent Memory Review Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-growing-agent-memory-review)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
