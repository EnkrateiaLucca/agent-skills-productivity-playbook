# Agent Skills Productivity Playbook

Materials for the O'Reilly live training *Working with Agent Skills: A Hands-On Productivity Playbook*.

## Contents

- [`presentation_slides/presentation-skills-playbook.html`](presentation_slides/presentation-skills-playbook.html) — the slide deck ("Ten patterns, one week"); open it in a browser.
- [`presentation_slides/presentation-skills-playbook.pdf`](presentation_slides/presentation-skills-playbook.pdf) — PDF export of the slide deck.
- [`assets/agent-skills-productivity-playbook-cheatsheet.pdf`](assets/agent-skills-productivity-playbook-cheatsheet.pdf) — two-page cheatsheet of the ten patterns and the rules for building a Skill.
- [`agent-skills-explained.md`](agent-skills-explained.md) — a written explanation of what a Skill is, progressive disclosure, and when to use one ([HTML version](agent-skills-explained.html)).
- [`example-skill/`](example-skill/) — a minimal demo Skill that builds a one-page HTML explainer of Agent Skills.

Demos and example skills are added here during the session.

## Rebuilding the deck

The deck source is `presentation_slides/presentation-skills-playbook.md`, built with Marp and the pinned theme in `presentation_slides/theme/`:

```bash
npx @marp-team/marp-cli@latest --no-stdin --theme-set presentation_slides/theme --html --allow-local-files presentation_slides/presentation-skills-playbook.md -o presentation_slides/presentation-skills-playbook.html
npx @marp-team/marp-cli@latest --no-stdin --theme-set presentation_slides/theme --html --allow-local-files presentation_slides/presentation-skills-playbook.md -o presentation_slides/presentation-skills-playbook.pdf
```
