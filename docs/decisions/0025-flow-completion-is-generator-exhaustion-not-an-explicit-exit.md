---
status: accepted
date: "2026-04-14"
tags:
    - termination
    - completion
    - host-integration
category: Feldspar
applies_to:
    - packages/python/port/main.py
    - packages/python/port/script.py
    - packages/python/port/helpers/flow_builder.py
    - packages/feldspar/src/framework/command_router.ts
    - packages/python/port/helpers/port_helpers.py
    - packages/data-collector/src/components/notice/notice.tsx
priority: invariant
companions:
    - packages/python/tests/test_flow_builder.py
checks:
    - desc: no EndPage factory remains
      grep: 'EndPageFactory'
      in: ["packages/feldspar/src/**", "packages/data-collector/src/**"]
      expect: absent
    - desc: no end-page prop remains
      grep: 'PropsUIPageEnd'
      in: ["packages/python/port/**", "packages/feldspar/src/**"]
      expect: absent
    - desc: no render_end_page helper remains
      grep: 'render_end_page'
      in: ["packages/python/port/**"]
      expect: absent
    - desc: no explicit CommandSystemExit in the flow (only ScriptWrapper emits it)
      grep: 'CommandSystemExit'
      in: ["packages/python/port/script.py", "packages/python/port/helpers/flow_builder.py"]
      expect: absent
    - desc: no explicit ph.exit() yielded by the flow
      grep: 'ph\.exit\('
      in: ["packages/python/port/script.py", "packages/python/port/helpers/flow_builder.py"]
      expect: absent
---

# Flow completion is generator exhaustion, not an explicit exit

## Decision

Study completion is signaled by generator exhaustion: `script.py` returns after its last log milestone, and `ScriptWrapper.send()` converts the `StopIteration` into `CommandSystemExit(0, "End of script")`, which the bridge forwards so the host renders its own completion UI (mono's `finished_view`). No page is rendered in the iframe after a completed flow.

## Guidance

- Don't yield an explicit exit from `script.py` or `FlowBuilder.start_flow()` — they `return`; only `ScriptWrapper` emits `CommandSystemExit`, so termination has one path.
- Don't add an in-iframe end or "thank you" page to a completed flow: it duplicates the host's completion UI, and success ends by plain exhaustion after the last milestone.
- A display-only page resolves its own render promise; never rely on an unresolved promise to keep a page on screen. The one sanctioned shape is `d3i_props.PropsUIPromptNotice`, whose component (`components/notice/notice.tsx`) resolves with `PayloadVoid` on mount — don't add a second self-resolving prompt, and don't remove the resolve from this one.
- Render the notice only on an incomplete ending, through `port_helpers.render_task_incomplete_page()`, where the exit it unblocks is nonzero; it is never a completion page.
- `FlowBuilder.start_flow()` returns after one platform — it never ends the study; `script.py` owns the lifecycle and its final act is `emit_log("Study complete")`.

## Why

The host marks the task complete and shows its checkmark only on `CommandSystemExit`, so anything that keeps the final yield from returning strands the participant — and looks fine in local testing. It happened: a "Thank you" EndPage whose render promise nothing resolved hung Python at the last yield, and the host never got its exit. The page was deleted rather than made to resolve itself, because a general self-resolving end page is a discipline every future page would have to remember, and the page only duplicated the host's UI (upstream never had one); that rejection stands, and there is still no completion end page. Incomplete endings are the one exception: after a nonzero exit the host paints nothing of its own, so the participant needs a page that stays up without holding the exit back, and confining self-resolution to one prop and one component keeps that discipline out of every other page. One termination path — `ScriptWrapper`'s conversion — means no ambiguity about who owns the exit.
