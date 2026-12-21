# Stage 1 review and lock - Agent User Guide TOC (English)

Date: 2026-12-20 (HKT)
Source plan: /home/brain/work/guide_refine_en/stage1_claude_toc_en.md
Source guide: /home/brain/work/rb290/docs/AGENT_USER_GUIDE.md (rc319 tree)

## Locked decisions
1. TOC is accepted: 7 Parts / Ch1-Ch32 / Appendices.
2. `a2a send`: lock to current machine behavior - raw `a2a send` is retired (rc263) and points to `crewix-send`; only `A2A_ALLOW_RAW_SEND=1 a2a send ...` is an audit-logged escape hatch.
3. `crewixctl resolve`: lock to current machine behavior - registry-based resolution (e.g. `crewixctl resolve mandy` returns `http://192.168.3.151:24000`), not mDNS-only.
4. Key file: canonical path is `/home/<agent>/.crewix/keys.env` (0600, owner agent), env names `<PROVIDER>_API_KEY`; old `.env` / `AGENT_RUNNINGHUB_KEY` examples are deprecated.
5. Editorial rules: preserve all commands, versions, paths, security rules, red lines and factual claims; do not invent facts; unresolved/contradictory items stay marked `TBC`; use the canonical glossary; write drafts only under `guide_refine_en/stage2/`; never overwrite the original guide. Output must be English only with no Chinese/CJK characters or CJK punctuation.
