Bors bot without real work.

This version of bo(rs) acts only as aliases for GitHub's Merge Queue. It has 3 running modes:

- stateless (no state at all)
- half-state (state acts as a cache for less GitHub calls to prevent rate limits, config cache/state)
- state-full (stores full state)

try builds that require rebase can be achieved also using only GitHub REST api: https://github.com/tibdex/github-rebase
but state-full can use local git.

supporting local tryies (bot triggers workflow in local repository if user gives it access to)

The "master" config is github config as this bot only provides extension to MQ functionalities (although template run would be useful for setting new repos). 

aditional configs sources: (we can probably eliminate them using teams / or just make standalone runs easier as we would only need them for try builds)
- global toml (auto register webhook for changes)


Because of all that we always need to do permission check (https://docs.github.com/en/rest/collaborators/collaborators?apiVersion=2022-11-28#get-repository-permissions-for-a-user) well organization members can be precached (again autohook updates).


