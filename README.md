# Mathematics Channel Playbook

> Niche system for maths and mathematical cinematics: topics, intuition-first scripts, Manim/3B1B style routing.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Niche playbooks). Version 1.3.1.

Niche playbook for mathematics YouTube channels, Shorts and courses: positioning, audience levels, content pillars, evergreen and timely topic ideas, research sources (arXiv math, MathWorld, OEIS, Quanta, MacTutor, textbooks), an intuition-first script structure (concrete puzzle → intuition → formalism → generalisation → wonder), proof and notation accuracy rules, and routing to the right animation styles (3Blue1Brown-style, Manim, whiteboard, data motion, 3D). Use when the user says "math channel", "maths video", "explain a theorem", "visual proof", "like 3Blue1Brown", "Numberphile-style topic", "math Short", "math course", "mathematical cinematics" or wants a series plan for mathematics. It composes sibling skills; it does not draw scenes itself.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/math-channel-playbook.git ~/.claude/skills/math-channel-playbook
```

Project-only install: clone into `<your-project>/.claude/skills/math-channel-playbook` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `math-channel-playbook` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the math-channel-playbook skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  pythagoras-dissection-video.md
references/
  topic-bank.md
templates/
  series-plan.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
