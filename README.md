# Telegraph Lab

Compare how two timings feel before you put an attack into your game. Telegraph Lab is a standalone, offline browser tool for prototyping combat cues and exporting timing data for Roblox Studio.

## Quick start

1. Open `index.html` in a modern browser. No server, account, or install is required.
2. Play the default three-pulse comparison. Watch for how long each warning is visible before its impact, and how recovery changes the rhythm.
3. Adjust one parameter at a time. Scrub the shared timeline or step frame by frame to check when each cue changes.
4. Export the version you want to prototype in Studio. Use it as timing data, then compare the result in an actual playtest.

### Luau export

Open **Export Luau** to copy or download `TelegraphTiming.luau`. In Roblox Studio, paste it into a ModuleScript. Require it from your own code and select `A` or `B`.

| Field | Meaning |
| --- | --- |
| `windup` | Seconds from timeline start to the first warning |
| `warning` | Duration of that warning; the first impact follows it |
| `impacts` | Ordered timestamps, in seconds from timeline start |
| `recovery` | Duration in seconds after the last impact |
| `radius` | Preview radius in studs; not a hitbox |

Use **Space** to play/pause and **← / →** to step by 1/60 s when focus isn't in a control. The scrubber and individual controls also work by keyboard.

## What the preview can tell you

- **Wind-up and warning:** can a player see that something is about to happen, and where?
- **Impact rhythm:** can a player distinguish successive pulses, or do the warnings and impacts blend together?
- **Recovery:** does the pause after the final impact give the encounter a readable beat?

This is a comparison sandbox, not a reaction-time test or a combat system. The radius is a visual guide, not a collision check. In a real game, keep damage and hit detection server-authoritative; keep visual cues synchronized with the server’s actual attack timing rather than deriving combat outcomes from this preview.

## Contributing

For bugs, include the browser, the A/B settings that reproduce the issue, and which cue looked wrong. For a new timing preset, explain what it demonstrates and include only original or openly licensed material. Please do not include proprietary code, game assets, or player data.

[MIT License](LICENSE). Not affiliated with Roblox.
