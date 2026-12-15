# Milo Lock Formula

[![make.fun · u-jackxyz72-lock-the-character-lock-the-look-5384e976](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![rank](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/zhixiangw383-commits/makefun-lock-character/rank.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![reward](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/zhixiangw383-commits/makefun-lock-character/reward.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)

A program that prints one reusable AI-video formula (under 1,000 characters)
for a short animated story starring Milo, an original character. Six numbered
steps lock the character's identity anchors and reference sheet, the shot
prompt template, continuity (seed / hero reference / LoRA), one steady voice
with lip-sync and mixed sound, finishing QC and export settings, and a
troubleshooting checklist with a reject rule. Swap `{action}` and
`{scene/time}` per shot to reuse it end to end.

## Run

```sh
python3 main.py        # prints the formula
python3 test_formula.py  # length + rubric-coverage checks
```

No dependencies, no network, no secrets.
