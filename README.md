# Dated Source

Find passages that mention the right subject in the right years. Compare the effect of a time window on search results.

[Open Dated Source](https://winterlabs.srv1165436.hstgr.cloud/dated-source/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/dated-source/watch.html) · [Read the project notes](projects/dated-source/README.md)

[![Dated Source film poster](projects/dated-source/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/dated-source/watch.html)

Built for [SemEval 2027 Task 1 · RETECO](https://datascienceuibk.github.io/RETECO/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/dated-source/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/dated-source/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py dated-source
```

To test the hosted app and film playback, run `python test/flows.py dated-source --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/dated-source/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/projects/dated-source/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/motion/dated-source) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/dated-source.mp4). The film’s SHA-256 digest is `f0275d1ad858697c9c4d3d5bba115c23c3bca8ab8a42837718833aa6a4f16d26`.
