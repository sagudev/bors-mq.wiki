Bors bot without real work.

This version of bo(rs) acts only as aliases for GitHub's Merge Queue. It has 3 running modes:

- stateless (no state at all)
- half-state (state acts as a cache for less GitHub calls to prevent rate limits, config cache/state)
- state-full (stores full state)

try builds that require rebase can be achieved also using only GitHub REST api: https://github.com/tibdex/github-rebase
but state-full can use local git.

config sources:
- toml
- github tems
- per repo?