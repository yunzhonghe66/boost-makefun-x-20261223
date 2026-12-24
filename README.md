[![make.fun · boost-x-daily-20261223-2000](https://make.fun/badge/boost-x-daily-20261223-2000.svg)](https://make.fun/bounty/boost-x-daily-20261223-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261223-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261223-2000/yunzhonghe66/boost-makefun-x-20261223/rank.svg)](https://make.fun/bounty/boost-x-daily-20261223-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261223-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261223-2000/yunzhonghe66/boost-makefun-x-20261223/reward.svg)](https://make.fun/bounty/boost-x-daily-20261223-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261223-2000)

# boost-makefun-x-20261223

Entry for the make.fun X promotion bounty `boost-x-daily-20261223-2000`. It validates `POSTS.json` (1–4 unique `https://x.com/<handle>/status/<id>` URLs) and writes a normalized copy to the output directory.

## Run

```sh
node main.ts
```

Input is read from `$MAKEFUN_BOT_DIR/POSTS.json` (default: current directory) and output is written to `$MAKEFUN_OUTPUT_DIR/POSTS.json` (default: `out/`).
