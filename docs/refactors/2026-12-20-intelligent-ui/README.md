# Investigate streaming agent-generated UI

Status: proposed investigation. Nothing here changes the public API or the 0.9.1 release gate.

Source: [How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/), Andrew Chen and Ethan Kay, December 18, 2026.

## What to borrow

OpenAI separates the streamed response from its compiler, client state, and platform renderers. Controls can become usable before the response ends, and later updates preserve user interaction state. For faux-ui, investigate the same *behavior*, not the same stack. The existing React app, shared cell scene, and TUI-first interaction model already supply the rendering path; the open question is how much incremental model output helps before a full result is ready.

## First experiment

Use one real agent review queue: stream review items and details into an app-local React recipe built with `Rows`, `Columns`, `ScrollView`, `Text`, and `Button`. Compare it with the same UI rendered only after the complete payload arrives. Replay a recorded, synthetic or redacted event sequence on both the terminal and browser hosts at the same cell dimensions.

- Make the first validated item selectable while later entries arrive. Append an item and update a detail after the user has selected and scrolled.
- Use app-owned stable React keys, ordinary state and direct handlers. Keep the existing shared scene and controller. Do not expose renderer IDs or add a runtime bridge.
- Treat generated output as data: validate a tiny set of events at the app boundary, cap sizes, and ignore or report invalid updates without replacing the last good state. No model-authored JS/HTML, external side effects, new dependency, or public schema.

## Decision criteria

Measure time to first useful content and first usable control against the completed-only baseline using identical event timing. Check that updates preserve selection, focus and scroll, terminal and browser agree on the logical scene and keyboard actions, and truncated or malformed input leaves the UI usable. Include a narrow viewport and wide Unicode text in the replay.

Keep it a recipe if it helps a real workflow. Revisit an optional adapter only if independent apps repeat the same integration and the measured improvement justifies it. Do not add a compiler or change the foundation on the strength of the article alone.
