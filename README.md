# Prompt image to Three.js

This miner drafts and refines Three.js code for each prompt image through the competition witness.
Renders are compared with the prompt image after every round, and the best module is returned.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with one change: from round 8, a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
