# effects-tech — Unicorn Viz effect pack

**Version 0.11.2**


cyber / hacker / network visuals

## Changelog

- **0.11.2** — Hacker Terminal 2.0 shows its text: it builds the CP437 glyph atlas through core's ANSI font loader (it expected an 8-bit atlas, never found one and drew solid white cells).  Tron Grid's data cubes flank the camera's lane instead of sitting in it, so the camera no longer flies through them.  Hacker Terminal and Cyber War move their signal trace, node pulse and shots at an audio-driven rate instead of scrambling them every frame, and the hashes in Hacker Terminal (both), Threat Matrix and Reactor Breach are bounded so glitch rows, sparks and glyphs stay alive at long run times (audits 2026-11-26 P2-17/P2-18, 2026-09-30 E2/E3).
- **0.11.1** — Speed changes no longer jump the picture: Reactor Breach and Threat Matrix declare their `iTime * (0.8 + 0.5 * iSpeed)` phase; Hacker Terminal 2.0 (CPU-integrated scroll) declares 1 / 0 so core's `apply_speed` leaves its clock alone (audit 2026-11-26 P2-1).
- **0.11.0** — Tron Grid's ray-march budget is a live `march_steps` parameter (8–256, default 64) on the config editor's Effects tab instead of a compiled-in constant.
- **0.10.0** — restore three precision-dead layers (float32 time→hash collapse past 2^23, per the 2026-08-03 audit): threat_matrix matrix rain rendered black, reactor_breach rising sparks were frozen static, hacker_terminal_v2 glitch row + treble sparkle were stuck — all time terms now mod()-wrapped pre-hash. hacker_terminal_v2 also dirty-flags its 2,400-int glyph upload (~2,500 Python objects/frame → only on content change).
- **0.9.1** — cyber_war: node board now randomized per instance via `self.rng` (was `np.random.seed(42)` — identical board every run, and the global reseed de-randomized every other legacy `np.random` consumer in the process).
- **0.9.0** — initial versioned release.
