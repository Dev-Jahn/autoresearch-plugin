# autoresearch-plugin

Published artifact for the **autoresearch** Claude Code plugin.

This repo is the public mirror of the `plugin/` directory of
[`Dev-Jahn/autoresearch`](https://github.com/Dev-Jahn/autoresearch) (source is
private; this repo is what end users install).

## Install

```
/plugin marketplace add Dev-Jahn/jahns-cc-marketplace
/plugin install autoresearch@jahns-cc-marketplace
/reload-plugins
```

See [`PLUGIN.md`](PLUGIN.md) for the plugin's own README (installation,
capabilities, known limitations).

## Releases

Tags `v0.x.0` are cut by the source repo's publish workflow every minor bump.
Patch versions (`0.x.y`, y>0) are not published — iterate in private first.
