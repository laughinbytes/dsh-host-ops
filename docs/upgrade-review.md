# Upgrade review — DSH 0.2.2-rc.1 → 0.2.2-rc.3

The G2.5 gate (`dsh-dev/scripts/check-upgrade-impact.mjs`) matches upgrade-guide tokens
against the plugin source. It is a heuristic: a hit means “read the guide”, not “broken”.
This file records the review behind `docs/upgrade-ack.json`.

Command (from `dsh-dev`):

```bash
node scripts/check-upgrade-impact.mjs \
  --from 0.2.2-rc.1 \
  --guide reference/tmp/asar-dsh/docs/upgrade-guide \
  --plugins /tmp/host-ops-plugins \
  --ack <this-repo>/docs/upgrade-ack.json \
  --strict
```

| Guide entry | Matched token(s) | Where it appears | Review |
|---|---|---|---|
| `v0.2.2-rc.1/account-remote-provider` | `deepseek-account` | `lib/index.js:2179`, an example provider id inside the `dsh_session_manage` tool description | Not an API use. The plugin does not import the account package or resolve account services. No change. |
| `v0.2.2-rc.1/attachment-error-codes` | `tool/result`, `turn/end` | Event-type reads in `read` / `wait` / `notify` | The plugin consumes event names and data fields, not `AttachmentError`. The guide changes error-code propagation in tool failures; the event shape used here is unchanged. Re-check after a future change to the rendering path. |
| `v0.2.2-rc.1/cua-native-platform` | `run_code` | `lib/index.js:2190`, a preset description (`cordis` / `ptc` / `minimal`) | Not a CUA call. No change. |
| `v0.2.2-rc.1/plugin-update-method` | `plugin_manager` | `lib/index.js:2188`, a preset description | The plugin does not manage bundles or call `plugin_manager`. No change. |
| `v0.2.2-rc.1/runtime-context-reminders` | `user/message` | `read` renders user messages | Event type and text field used by `read` are unchanged. No change. |
| `v0.2.2-rc.1/web-search-billing` | `deepseek-account` | Same tool-description example as above | The plugin does not call web search/fetch or choose credentials by billing. No change. |

Result: **6 entries reviewed, 0 code changes required** for this release. Re-run the gate
when the supported DSH version changes; update `engines.dsh`, the README compatibility line,
and `scripts/standards.lock.json` in the same change.

## 0.2.2-rc.3 → 0.2.2-rc.5 (2026-12-08, for 0.3.0)

The installed Desktop app moved to `0.2.2-rc.5` after the 0.2.1 release; the release candidate
was re-checked against the installed runtime. `engines.dsh` and the peer range already cover
`0.2.2-rc.5`, so no manifest change was needed.

Command (from `dsh-dev`):

```bash
node scripts/check-upgrade-impact.mjs \
  --from 0.2.2-rc.3 \
  --target 0.2.2-rc.5 \
  --plugins /tmp/host-ops-gate/dsh-host-ops \
  --ack <this-repo>/docs/upgrade-ack.json \
  --strict
```

| Guide entry | Matched token(s) | Where it appears | Review |
|---|---|---|---|
| `v0.2.2-rc.3/deepseek-refusal-code` | `turn/end` | `lib/index.js:592`, `lib/index.js:3164` — event-type reads that record/finish a turn | The guide changes the LLM error finish code for refused streams (`MALFORMED_RESPONSE` → `CONTENT_REFUSED`) and the failed turn’s `turn/end` error. The plugin never classifies LLM error codes; it stores `turn/end`’s `reason` and compares the event type only. No change. |
| `v0.2.2-rc.4/web-search-deepseek-model-default` | `deepseek-account` | `lib/index.js:2355` — example provider id inside the `model` parameter description | Not a search-provider or credential use. The example remains a valid provider id. No change. |

Result: **2 entries reviewed, 0 code changes required**; `--strict` exits 0 with the ack
entries above. The vendored standards lock stays pinned to dsh-dev `8f01fdb` / DSH
`0.2.2-rc.3` because that is the checker provenance, not the runtime compatibility claim.
