# The U.S. Nuclear Triad: Launch Sequences

An animated, interactive explainer of the U.S. nuclear triad. It is a single self-contained web page with no build step and no dependencies to install.

**Live site:** https://aemrand26.github.io/Nuclear-Triad/

## What's inside

- **Sea: SLBM launch.** A Trident II D5 cold launch from an Ohio-class submarine, staged step by step, then the full trajectory.
- **Land: ICBM launch.** A Minuteman III hot launch from a silo, staged step by step, then the full trajectory.
- **Air: bomber missions.** B-52H standoff cruise missile, B-2A stealth penetration, and B-21 with drone escorts.
- **Beyond the triad.** Hypersonic vs ballistic flight, LEO tracking layers, an orbital data center, UAVs and a UUV, each with its own toggle.
- **Strategy.** Abstract first-strike and decapitation simulations between two fictional sides.
- **Decision window.** Launch under attack, wait and verify, and a false alarm, each on a 30-minute clock.
- **Conclusion.** An animated modernization timeline (Sentinel, Columbia, B-21) plus the Sentinel cost and production panels.

Every scene has play, pause, scrub and replay controls. Sound and voice callouts are synthesized in the browser and are off until you tap the sound button.

## Files

```
index.html   # the whole site: markup, styles and scripts
favicon.svg  # tab icon
.nojekyll    # tells GitHub Pages to serve files as-is
```

`index.html` must sit at the **root of the repository**, not inside a subfolder.

## Deploy on GitHub Pages

1. Upload these files to the root of the repo, replacing any older `index.html`, `css/` or `js/` files.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. Wait about a minute, then hard-refresh the site (Ctrl+Shift+R, or Cmd+Shift+R on a Mac).

## Run locally

Open `index.html` in any modern browser.

## Note

These are schematic illustrations based on publicly released descriptions. Scale, geometry and timing are simplified. Radio calls, countdowns and strike effects are dramatized; they are not real procedures, and no real targets are depicted.

## License

[MIT](LICENSE)
