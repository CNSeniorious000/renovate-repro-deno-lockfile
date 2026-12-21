# Renovate leaves a compatible npm dependency unchanged in deno.lock

Upstream fix proposed in [renovatebot/renovate#49134](https://github.com/renovatebot/renovate/pull/49134).

## Reproduce

Run Renovate with Deno installed against this repository using the default range strategy.
The only dependency is `picocolors`. Its declared range is `^1.0.0` and Deno has locked it to `1.0.0`.

## Current behavior

Renovate selects an in-range lock file update. With Renovate [4d4f000](https://github.com/renovatebot/renovate/commit/4d4f000b4d8fd9360019acbd86129c8dc45ac87e) and Deno 2.9.9, the artifact step runs `deno install --frozen=false`, which keeps `1.0.0`. There is no diff to commit.

## Expected behavior

Renovate updates the resolution for `npm:picocolors@1` to the selected version (e.g. `1.1.1`) and leaves `package.json` unchanged.
The resulting lock file should pass `deno install --frozen`.
