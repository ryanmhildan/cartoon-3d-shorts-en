# Cartoon 3D Shorts EN — Agent Skills

Agent skills for producing vertical animated story Shorts (2D cartoon characters in a 3D world rendered with Three.js + Remotion, offline Kokoro American English narration, word-by-word captions, music, and SFX).

## Included Skills

| Skill | Path | Purpose |
|---|---|---|
| **generate-naskah** | `skills/generate-naskah/SKILL.md` | Research and write story-first scripts (American English) with hidden science/history twists. |
| **generate-vidio** | `skills/generate-vidio/SKILL.md` | End-to-end production pipeline: Kokoro TTS voiceover, audio mix, shot planning, Remotion/Three.js scene, QA stills, and final MP4 render. |
| **cartoon-3d-short** | `skills/cartoon-3d-short/SKILL.md` | 3D look pipeline, style bible, measured reports, audio/scene templates (based on MIT-licensed `claude-animated-shorts`). |

## Installation

Copy the folders inside `skills/` into your project's `.agents/skills/` (or `.claude/skills/`) directory, or install with the skills CLI:

```bash
npx skills add ryanmhildan/cartoon-3d-shorts-en
```

## Notes

- Third-party reference image folders (`references/frames/` and `references/sheets/`) are intentionally excluded from this repository.
- See `skills/cartoon-3d-short/LICENSE` for the MIT license covering the `cartoon-3d-short` base templates and documentation.
