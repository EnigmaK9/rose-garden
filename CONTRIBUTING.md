<!--
  Creation Date: 2026-07-20
  Last Modified Date: 2026-07-20
  Description: Contribution guidelines for the rose-garden project.
  Author: enigmak9
-->
# Contributing

## Philosophy

This project is a single-file application by design. That constraint is
deliberate: it keeps the toolchain at zero, deployment at one command, and
the focus on the experience rather than the infrastructure. Contributions
should respect this — split into multiple files only when the single file
becomes genuinely unworkable, not because a framework would be "cleaner."

Before opening a PR, consider whether your change needs to exist at all.
The best contribution to a meditative toy is often no contribution. Bug
fixes and accessibility improvements are always welcome. Feature requests
that add complexity should come with a strong case for why the experience
is incomplete without them.

## Setup

No setup. Clone the repo and serve it:

```bash
python3 -m http.server 8137
```

Open `http://localhost:8137/index.html`.

No `npm install`, no build step, no environment variables. If your change
requires any of these, it is the wrong approach.

## Code Style

- Match the existing style: the file uses vanilla JS with Three.js.
  No TypeScript, no frameworks, no transpilation.
- Comment headers on new files must include Creation Date, Last Modified
  Date, Description, and Author (`enigmak9`).
- All code, comments, and documentation in English. The app UI is in
  Spanish and should stay that way.
- No emojis in code, comments, or documentation.
- No `console.log` in production paths.
- Immutability preferred. Avoid mutating objects and arrays where a
  non-mutating alternative is equally clear.
- Input validation at boundaries (user input, external APIs). Trust
  internal code and framework guarantees.

## Pull Request Process

1. Test your change on a phone or in Chrome DevTools mobile emulation.
   The light preset (`lowSpec`) must still work.
2. Test with touch, keyboard, and gamepad if your change touches controls.
3. Verify the three exercises still run through their full cycles.
4. Keep the diff small. If your PR touches more than 200 lines, it is
   probably doing too much.
5. Update documentation in `docs/` if your change alters architecture or
   user-facing behavior.

## Testing

There is no test suite. Manual verification checklist:

- [ ] Page loads without errors in the console
- [ ] Click to start, audio plays
- [ ] Walk the path end to end (WASD)
- [ ] Look around (mouse)
- [ ] Run (Shift)
- [ ] Exercise B: runs one full cycle, disc animates, text appears
- [ ] Exercise R: runs one full 7-group cycle
- [ ] Exercise C: runs full sequence through grounding
- [ ] Quality toggle switches between presets
- [ ] Keys 1–5 toggle atmosphere layers
- [ ] M mutes/unmutes audio
- [ ] Touch: joystick moves, right-drag looks, buttons work
- [ ] Gamepad: left stick moves, right stick looks, X/Y/LB trigger exercises
- [ ] Rotate phone: landscape prompt hides when in landscape, joystick
  recenters

## Where to Add Things

| What | Where |
|---|---|
| New exercise | `index.html` — follow the pattern of `breathing`/`pmr`/`calm` |
| New visual effect | `index.html` — add to the atmosphere section |
| Performance improvement | `index.html` — keep the single-file constraint |
| Documentation | `docs/` |
| Audio | `audio/` |

## License

By contributing, you agree that your contributions will be licensed under
the MIT License.
