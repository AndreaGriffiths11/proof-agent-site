# Proof Agent site

The static site for [Proof Agent](https://github.com/AndreaGriffiths11/proof-agent), an independent verifier for AI-generated code.

**Live site:** https://andreagriffiths11.github.io/proof-agent-site/

This repository contains the site, not the verifier or GitHub Action. The page documents [Proof Agent v2.0.0](https://github.com/AndreaGriffiths11/proof-agent/releases/tag/v2.0.0).

## Local preview

The HTML and CSS live in `index.html`. There is no build step or package installation.

From this repository, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/index.html in a browser. Stop the server with Ctrl+C.

## Updating the site

- Read [PRODUCT.md](PRODUCT.md) and [DESIGN.md](DESIGN.md) before changing copy or layout.
- Check feature claims against the upstream release's [README](https://github.com/AndreaGriffiths11/proof-agent/blob/v2.0.0/README.md), [action inputs](https://github.com/AndreaGriffiths11/proof-agent/blob/v2.0.0/action.yml), and [configuration](https://github.com/AndreaGriffiths11/proof-agent/blob/v2.0.0/proof_agent/config.py).
- Keep workflow examples tied to a published Proof Agent release. Pin setup actions to commit SHAs with version comments.
- Check the rendered page at desktop and mobile widths, verify links, and validate the HTML before opening a pull request.

Keep the copy technical and explicit about experimental limits. Preserve the worker/verifier boundary and the direct repository, GitHub Action, and Grok Bot links.
