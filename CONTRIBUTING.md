# Contributing

Thanks for helping. Issues, findings from your own unit, and pull requests are all welcome.

## Before you open a pull request
- **Safety first.** Never send MIDI CTRL (`0x278`) or FILTER (`0x27B`) to a pedal: either can lock USB SysEx out until a factory reset. Say in the PR what you tried on real hardware, and what only ran against the simulated pedal (`tools/views/?sim`).
- Keep the web tools dependency-free: plain HTML, CSS and JavaScript that run from a folder or GitHub Pages.
- Never add TC-Helicon firmware binaries, disassembly, or other proprietary files.

## Contribution terms
open-acoustic is licensed under PolyForm Noncommercial 1.0.0 (code) and CC BY-NC 4.0 (documentation); see [`NOTICE.md`](NOTICE.md). So that the project can keep one clear set of terms, and could offer separate commercial licenses or change its license in the future, contributions are accepted on these terms.

By submitting a contribution (code, documentation, data or any other material) to this repository, you agree that:

1. **It's yours to give.** You wrote it yourself, or you otherwise have the right to submit it under these terms. If your employer has rights in it, they have agreed.
2. **The project's licenses apply.** Your contribution is licensed to everyone under the repository's licenses (PolyForm Noncommercial 1.0.0 for code, CC BY-NC 4.0 for documentation).
3. **The maintainer may relicense it.** You also grant the repository owner (michaelbeyhs) a perpetual, worldwide, non-exclusive, royalty-free, irrevocable license to use, copy, change, distribute and sublicense your contribution, and to license it under any other terms, including commercial ones.
4. **You keep your copyright.** You remain free to use your own contribution in any way you like.
5. **No warranty.** Your contribution is provided as is.

To confirm, add this line to the description of your pull request (or to one of its commit messages):

> I agree to the contribution terms in CONTRIBUTING.md.

Pull requests without it can't be merged.
