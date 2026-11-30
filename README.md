# primordial-paradox (Meta Muse Ember hackathon repo)

Local-only history of a GameMaker (Igor/YYC) 8-bit style RPG with a bullet-hell dodge, talk-for-mercy battles and
an NES-flavoured pipeline. This repository exists to show exactly what was done for the Meta Muse Ember hackathon.

## Hackathon
- Started 2026-11-28; work in this history runs from then onward (the baseline commit is the tree before it).
- Review with: `git diff <baseline>..HEAD` (the first commit is the baseline; the rest are one commit per lane:
  credits, tests-tools, police, saves, calm world and pedestrians, morality/equipment/gun, patterns, dialogue).
- Plan: knowledge/POLISH-PLAN-2026-11-28.md. Ember use logs: knowledge/polish_ember_log_*.md. Node routing:
  knowledge/NODE-ROUTING-2026-11-30.md. Credits and spend: data/credits.json.

## Nodes used
- Muse Ember (design, copy, vision critique; tools/meta_client.py)
- Muse Image (art generation and critique)
- Gemini (independent review per lane; tools/ai_client.py with PP_AI_BACKEND=gemini)
- Kaggle (offloaded compute and jobs)
- Pine (Linux shard for the test suite; tools/pine_offload.py)
- Claude as coordinator (plans, critiques, checks; does not do the volume work)

## Running the tests
    python -m pytest tests -q
Some tests are marked windows_only, host_png_bytes, needs_git_checkout or monorepo (see pytest.ini) and skip with a reason
when the host or checkout cannot run them. Generated trees (output/, build/, caches) and files over 5 MB are not in git.

The original project README is kept as README-PROJECT.md.
