# Spice patches

The changes this fork carries over [andrusha/snowflake-rs](https://github.com/andrusha/snowflake-rs) on the line Spice builds from. Check every row when the fork moves to a new base.

A guard is a test in [spiceai/spiceai](https://github.com/spiceai/spiceai) that the merge gate runs and that fails when the patch is missing; a test in this fork does not count ([definition](https://github.com/spiceai/spiceai/blob/trunk/docs/dev/fork_patches.md#what-counts-as-a-guard)).

Upstream base: upstream content up to [`a83d9cd`](https://github.com/andrusha/snowflake-rs/commit/a83d9cd), with Arrow kept at 56, which arrived in one squashed commit (`6818dff`). The last upstream commit in this line's history is `c9df466`.

**Loss** says how a missing patch would show: `silent` builds and behaves differently, `build` fails to compile in spiceai/spiceai, `none` changes nothing Spice ships.

| Patch | Commits | Loss | Guard in spiceai/spiceai | Upstream |
|---|---|---|---|---|
| Arrow results can be read as a stream of record batches (`exec_streamed`), so a large result is not collected in memory first | `5dab964` | silent (memory) | GAP: the client has no host override and its response types are private, so a guard needs a live Snowflake account or a configurable base URL | proposed ([#44](https://github.com/andrusha/snowflake-rs/pull/44)) |
| Queries that Snowflake answers asynchronously are polled until the result is ready | `6a2088c` | silent | GAP: needs a live Snowflake account or a configurable base URL | proposed ([#42](https://github.com/andrusha/snowflake-rs/pull/42)) |
| Every chunk of a large JSON result is fetched, not only the first part | `2dfc040` | silent (wrong data) | GAP: needs a live Snowflake account or a configurable base URL | not proposed |
| A streamed result returns the batch sent inline with the response before the downloaded chunks | `2a1fde0` | silent (wrong order) | GAP: needs a live Snowflake account or a configurable base URL | not proposed |
| An invalid warehouse or account reports Snowflake's error instead of failing to decode the response | `5111255` | silent (message) | GAP: needs a live Snowflake account or a configurable base URL | merged in `0.8.1` ([#43](https://github.com/andrusha/snowflake-rs/pull/43)); that commit is also in this line's history |
| `reqwest` 0.13 with `reqwest-middleware` 0.5 and `reqwest-retry` 0.9 (the tracing example included) and `object_store` 0.14; the `reqwest` move also changes the TLS root store the client uses (unverified, by reading) | `8f3dc44`, `33869b4` | silent (unverified, by reading) | GAP: no ledger row | not proposed |
| `jsonwebtoken` 10.3 for key-pair authentication, with a round-trip test in this fork | `31d458d` | silent (unverified, by reading) | GAP: no ledger row | not proposed |
| Arrow and `object_store` version moves, the code changes and `ObjectStoreExt` imports they need, and this workspace's `arrow-rs` pins | `67c6b39`, `e7237c2`, `ec64105`, `2395c9b`, `7ca66c0`, `89eed08`, `3d2e6fb`, `619c8b2`, `59df9b7`, `946bdbc`, `dd1a5ba`, `94bd751`, `eaecc14`, `73a75c5`, `ff906ea` | build (unverified, by reading) | GAP: no ledger row | not proposed |
| Not a Spice patch: the squashed upstream update | `6818dff` | none | not needed: upstream content | merged upstream |
| Lint fixes | `f555738` | none | not needed: no behaviour change | not proposed |

Spice calls `exec_streamed`, so removing `5dab964` outright fails the build. The silent case is a version that keeps the method and collects the whole result before returning it.
