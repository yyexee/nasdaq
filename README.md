<p align="center">
  <a href="https://yyexee.github.io/nasdaq/">
    <img src="docs/assets/banner.svg" alt="Nasdaq" width="840">
  </a>
</p>

<a href="https://yyexee.github.io/nasdaq/">⬆️ Open the Nasdaq website</a>

<h1 align="center">Nasdaq</h1>

<p align="center"><em>Nasdaq toolkit: composite level, Nasdaq-100, breadth and top movers from a bundled daily CSV.</em></p>

---

## What it does

- Nasdaq Composite (IXIC) and Nasdaq-100 (NDX) levels
- Breadth + top 5 movers
- 1d / 30d change and momentum

## Quick start

```bash
git clone https://github.com/yyexee/nasdaq
cd nasdaq
pip install -r requirements.txt
python -m nasdaq scan
```

## Sample output

```text
IXIC 19,872.44  +0.88%  |  NDX 21,344.01  +1.02%  |  top: NVDA +2.1%, AMD +1.7%
```

## Markets & indices

Covers the Nasdaq Composite (IXIC) and Nasdaq-100 (NDX); compare with the S&P 500, Dow Jones Industrial Average and global indices such as the Hang Seng Index.

## FAQ

**What is the Nasdaq Composite?** — A market-cap weighted index of Nasdaq-listed stocks; this CLI reports its level and breadth from bundled data.
**What is the Nasdaq-100?** — The 100 largest non-financial Nasdaq companies — tracked here as NDX.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{nasdaq,
  title = {Nasdaq},
  author = {yyexee},
  year = {2026},
  url = {https://github.com/yyexee/nasdaq}
}
```

Code: https://github.com/yyexee/nasdaq

## Disclaimer

Educational and informational use only. Not investment advice.
