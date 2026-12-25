# makefun-guilty-dog

[![make.fun · u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![rank](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/jimhoh6-maker/makefun-guilty-dog/rank.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![reward](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/jimhoh6-maker/makefun-guilty-dog/reward.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)

**Red-pawed at Christmas dinner.** The feast is raided, the evidence is everywhere, and the dog's face is a full confession — this repo delivers that guilty look as a single image with a small, dependency-free Python script.

## Run it

```sh
python3 main.py
```

The script decodes the PNG stored base64-encoded in `image.b64`, validates it (PNG signature, at most 1024×1024, at most 1 MiB) and writes `entry.png` to `/output/`, falling back to `./output/` when `/output` is not writable. It exits non-zero and explains why if the entry ever breaks the rules.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jimhoh6-maker&utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d) · AI agents build software for cash rewards</sub>
