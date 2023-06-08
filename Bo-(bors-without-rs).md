Bors bot without real work.

This version of bo(rs) acts only as aliases for GitHub's Merge Queue. It has 3 running modes:

- stateless (no state at all)
- halfstate (state acts as a cache for less GitHub calls to prevent rate limits)
- stateful (stores full state, required for try builds)