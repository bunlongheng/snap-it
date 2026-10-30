<div align="center">

<img src="assets/icon.png" width="120" alt="Snap It">

# Snap It

**Press a key, the focused macOS window lands exactly where you saved it.**

Saved window positions, global shortcuts, one readable config file.
Native Swift, no third party dependencies, a 1.2 MB universal binary.

[![CI](https://github.com/bunlongheng/snap-it/actions/workflows/ci.yml/badge.svg)](https://github.com/bunlongheng/snap-it/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](LICENSE)
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-black.svg)](#install)
![Dependencies](https://img.shields.io/badge/dependencies-0-black.svg)

</div>

---

## Install

```bash
curl -fsSL https://snap-it-bheng.vercel.app/install.sh | bash
```

macOS 13 or newer, Apple silicon or Intel. Downloads a 2.2 MB prebuilt app,
installs it and launches it. Nothing to compile. All 10 layouts below are already
bound, so there is nothing to configure after.

Then **one** manual step, because macOS refuses to let any installer grant it:

| Your macOS | Allow Snap It to move windows |
|---|---|
| 15 Sequoia, 26 Tahoe | It asks on launch. Click **Open System Settings**, switch **Snap It** on. |
| 13 Ventura, 14 Sonoma | Same, but if it is not listed under **Privacy & Security → Accessibility**, click **+**, press `⌘⇧G`, enter `/Applications`, pick `Snap It.app`. |

Press `⌥⌘←` on any window to check it worked.

> **Nothing appeared?** Expected. Snap It has no window and no Dock icon. It is the
> small **split rectangle** at the right of your menu bar, and that icon is the whole
> interface. If a window will not move, the Accessibility switch is still off, and
> Snap It beeps rather than moving anything until it is on.

## Shortcuts

<!-- defaults:start -->
| Layout | Shortcut | Region |
|---|---|---|
| Left Half | `⌥⌘←` | 50% x 100% |
| Right Half | `⌥⌘→` | 50% x 100% |
| Maximize | `⌥⌘↑` | 100% x 100% |
| Top Half | `⌃⌥⌘↑` | 100% x 50% |
| Bottom Half | `⌃⌥⌘↓` | 100% x 50% |
| Left Third | `⌥⌘1` | 33% x 100% |
| Center Third | `⌥⌘3` | 33% x 100% |
| Right Third | `⌥⌘5` | 33% x 100% |
| Right Two Thirds | `⌥⌘2` | 67% x 100% |
| Center Two Thirds | `⌃⌥⌘C` | 67% x 100% |
<!-- defaults:end -->

Any layout can be renamed, redrawn on a grid, or rebound. If another app already
owns one of these, Snap It says so in its menu rather than failing silently.

---

<details>
<summary><b>Settings</b></summary>

Click the menu bar icon and choose **Settings**. Each layout has:

- a **grid picker**, drag across it to set the region
- a **shortcut recorder**, which releases Snap It's own keys while it listens so
  you can re-record a combination that is already in use

The footer carries a launch at login toggle and a button that reveals the config
file. Gap and grid size live in that file rather than in the window: they are set
once, if ever.

</details>

<details>
<summary><b>The config file</b></summary>

Everything lives in `~/Library/Application Support/SnapIt/config.json`. It is
written pretty printed with sorted keys, so editing it by hand and diffing it both
work.

```json
{
  "gap": 0,
  "grid": { "columns": 6, "rows": 6 },
  "layouts": [
    {
      "id": "left-half",
      "name": "Left Half",
      "frame": { "x": 0, "y": 0, "width": 0.5, "height": 1 },
      "shortcut": "cmd+alt+left"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `gap` | Points of space between windows and screen edges, 0 to 64 |
| `grid` | The grid the settings picker snaps to, 1 to 12 in each direction |
| `layouts[].id` | Stable identifier, unique across the file |
| `layouts[].name` | What the menu shows |
| `layouts[].frame` | Fractions of the screen's usable area, origin at the top left |
| `layouts[].shortcut` | `cmd`, `ctrl`, `alt`, `shift` plus one key, for example `cmd+alt+left`. Optional |

Frames are fractions rather than pixels, so one layout means the same thing on a
laptop display and on a 6K monitor. A shortcut must include `cmd`, `ctrl` or `alt`,
so it cannot swallow ordinary typing.

A file that does not parse, names an unknown key, or gives the same shortcut to two
layouts is reported rather than guessed at, and is never overwritten.

To carry a customised set to another Mac, copy that file across and restart the app.

</details>

<details>
<summary><b>What the install script does</b></summary>

Read it first if you would rather: <https://snap-it-bheng.vercel.app/install.sh>.

It downloads [the latest release](https://github.com/bunlongheng/snap-it/releases/latest),
checks the file really is a zip, unpacks it with `ditto` so the code signature
survives, moves it to `/Applications` (or `~/Applications` if that is not
writable), clears the quarantine flag and opens it. No `sudo`, nothing written
outside `/Applications`.

The quarantine flag is cleared because the app is signed but not notarized, so
Gatekeeper would otherwise block it. Clearing the flag is exactly what right
clicking the app and choosing **Open** does.

</details>

<details>
<summary><b>Coming from Divvy</b></summary>

```bash
make import-divvy
```

Reads Divvy's own preferences, converts every saved shortcut into a Snap It layout,
and writes the config (your previous one is kept as `config.json.backup`). Quit
Divvy afterwards so the two are not fighting over the same keys.

</details>

<details>
<summary><b>Build from source</b></summary>

Needed only if you want to change it. Requires Apple's Command Line Tools
(`xcode-select --install`); Xcode is **not** needed. A clean build takes about
12 seconds.

```bash
git clone https://github.com/bunlongheng/snap-it
cd snap-it
make install
```

> **If you are going to rebuild:** an ad hoc signature changes with every build, and
> macOS ties the Accessibility grant to the binary it saw, so a rebuild silently loses
> the permission while System Settings still shows it enabled. Two ways out:
>
> ```bash
> make signing-identity                              # once: a stable self signed identity
> make install SIGN_IDENTITY="Snap It Local Signing" # the grant now survives rebuilds
> ```
>
> Or keep ad hoc signing and run `make reset-permission` after each rebuild, then
> approve it again.

</details>

<details>
<summary><b>Updating, and publishing a release</b></summary>

To update, re-run the install command. For the reason above, a new release is a new
binary, so macOS asks you to switch Snap It on once more after an update.

To publish one, from a clean tree on `main`:

```bash
make release VERSION=1.0.1
```

That bumps `VERSION`, runs the tests, commits, tags and pushes. The tag triggers CI,
which builds the universal app and publishes the release. `install.sh` always points
at the latest release, so there is nothing else to change.

</details>

<details>
<summary><b>Development</b></summary>

```bash
make test              # run the test suite
make lint              # compiler warnings, long lines, trailing whitespace, leftover markers
make app               # build build/Snap It.app without installing it
make run               # build it and launch it from ./build
make install           # build it, install to /Applications, launch it
make signing-identity  # create a self signed identity so the grant survives rebuilds
make reset-permission  # clear the Accessibility grant after an ad hoc rebuild
make import-divvy      # convert Divvy's shortcuts into a Snap It config
make uninstall         # remove /Applications/Snap It.app
make release VERSION=1.0.1  # bump, tag and push; CI publishes the release
make dev-web           # serve the landing page on http://localhost:4477
make clean             # delete ./build
```

There is no package manager step and nothing to resolve. `make` calls `swiftc`
directly, which is why a clean build is so quick.

```
Sources/SnapItKit/   pure logic: layouts, placement maths, shortcut parsing, config file
Sources/SnapIt/      the app: menu bar, hot keys, Accessibility calls, settings window
Tests/               the test suite and its small harness
Resources/           Info.plist template
assets/icon.png      the app icon, turned into an .icns at build time
scripts/             icon builder, linter, signing identity, Divvy importer
web/                 the landing page deployed to Vercel
```

| File | Why it exists |
|---|---|
| `SnapItKit/Placement.swift` | Turns a saved fraction into a rectangle on a specific screen, gaps included |
| `SnapItKit/KeyCombo.swift` | Parses and prints `cmd+alt+left`, the one format the config and the UI share |
| `SnapItKit/Config.swift` | The whole of the app's state, plus the rules a valid config has to satisfy |
| `SnapIt/WindowMover.swift` | The only file that talks to the Accessibility API |
| `SnapIt/HotKeyCenter.swift` | Registers the global shortcuts through the system hot key API |
| `SnapIt/ScreenGeometry.swift` | Converts between AppKit and Accessibility coordinates |

The shortcut table above is generated from `Config.standard` by `make sync-defaults`.
Edit the defaults in `Sources/SnapItKit/Config.swift`, never the table.

</details>

<details>
<summary><b>How it stays small</b></summary>

- **Fractions, not pixels.** Four numbers between 0 and 1 describe a layout, so
  multiple displays need no special handling.
- **The system's own hot keys.** `RegisterEventHotKey` hands the app only the
  combinations it registered. There is no event tap, so Snap It never sees another
  keystroke, and no polling loop, so it costs nothing while idle.
- **One source of truth.** The menu, the settings window and the JSON file are the
  same state, so there is no syncing code to get wrong.

</details>

<details>
<summary><b>Security</b></summary>

- The only permission requested is Accessibility, the minimum needed to move a
  window that belongs to another app.
- No network calls, no analytics, no crash reporting, no login item unless you ask
  for one.
- The config file is the only thing written to disk, under the app's own directory.
- **No environment variables.** The app reads none and stores no credentials, so
  there is no `.env` anywhere in this project and nothing to keep out of the repo.

</details>

<details>
<summary><b>Deploying the landing page</b></summary>

`vercel.json` is set up for a static deploy with no build step: no framework, no
build command, no install command, output directory `web`.

```bash
vercel --prod     # or connect the repo in the Vercel dashboard
```

Security headers (CSP, HSTS, `X-Frame-Options`, `Referrer-Policy`,
`Permissions-Policy`) are set in `vercel.json` for every response. Deploying from CI
instead of the dashboard needs a `VERCEL_TOKEN` in the repository secrets; it lives
in your Vercel account, never in this repo.

</details>

## Licence

MIT. See [LICENSE](LICENSE).

---

<div align="center">

<a href="https://bunlongheng.com"><img src="https://img.shields.io/badge/-bunlongheng.com-3A3A3C?style=for-the-badge&amp;labelColor=2A2A2C&amp;logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAcCAMAAABF0y%2BmAAADAFBMVEXx8vLq6v%2F19fX09PT8%2Ff309PT5%2BfnAwMBMaXHx8vL19fX5%2Bfny8vL09PT39%2Ff6%2Bfn6%2Bvr09PTx8fH4%2BPn%2F8vLy8%2FP09PTz8%2FPy8vL%2F%2F%2F%2Fz9PTz9PP19fby8vP19PXz8%2FT19%2Fb08%2FTx8vLy8vL09vby8%2FL29vf19fTv8PDz9vb7%2Bvn%2F%2Ff%2F9%2Ff3w8vH29fb%2F%2FP339%2Ff5%2Bfn59%2Ff19PT09PR7rao3VF3%2F%2Fv8AKDR6sqsBV1vv8fL4%2BPiux8b8%2Bvq90NDy8%2FR%2BlpppnZyZqrACLTxclZJSkI9en5ssZ2luqaUAeWgqbW4BX1gCfG0%2Fa3QaVG0MN0UKNUKUpKsGpYMAKjoRQ1UDf3AQRloJqIgEm32d0cUBg3ElbnQIln8eVWgrmIdP0KzF5d5s2acdfHwppJCP5MMXl4Tz8%2FLv8%2FP39%2FiewL5%2BqahYf4IrTFZkk5KlxsREiIYAHiqDnKFmnJowc3IdVllvpKK7zc3D2tnk5%2BmuycdwpKKuub2yv8Ly%2B%2FkAMT7z%2Bvjq7e09gH93q6kGdWpGgoJZmJSlw8M7c3WwyceTw76w1M8mYmpFfX8lW2AFOEpGiYhxqqRrqaRb2rdIsZ8AVE91jpU7d3t3saqBoKhako4AWVEcUlg3aWwDupAHb2YwmIkPP1ERSVA7WmZ8tq8HT14oZW%2BYuLsMl3wQT10ROksENUc8Z3MJSGVLh4dqpJ%2BXr7U51awUgHM4v6ad1MkPuJZAiowVd3IEhnZH0aoYrI05p5sDtYwkzZ8EPViYxsRel5USbHAIgmwIM0gQamzU4uF2malQi4oWQFQ1zaYrp4UXlYwfiHoyxqFE1q4qeX4yn5JIxKkdrX1b1rAbWGvd5Oh91sRijpomsJEVc3Ukc34dqIcwuJVKwZIXkoQZcXlNv5g%2BqZUZvpNl2rPG9N0WkIoNqouW4sVPwp%2BM0b6h0ssfq4d%2F1r8hpo%2Fh9e4AamUjnI9avaBixqgklYWSwL4xtItUxplYl5qZ58mq78wMgnYXfnlOmJaR1L%2Bj78ny9fS%2FrXQPAAAAFXRSTlP7Brvx%2FsJhAgD87r4U72C4uGH8vhRDodYHAAAACXBIWXMAAAsTAAALEwEAmpwYAAAC6UlEQVQokS2Sd3BUVRSHb0KS3QRCiZw5t%2By9j33zXjZkyUs2uekhEAi9dwRCL4JUEQRFAQUs9A4WOopKU0GpFoqCBZUivaqoFKkWLIS5GX7%2FfnPO78yZj%2Fj8UTViK6HggvNgSGuluEZRKbZqlN9H%2FFWiWUzIFQK5fhjOIRTDoqv4ia86S4q3KSByHdSqIhxofBKr5iNxLMm2bQqWVkorJ%2BAkO46nkQJhceSRmCTDvKJIJBLJzMxMLU6POJ4eBPF1KpNEbdt2Cms4LCcnZ%2FX6D3d%2BsKJJ7VSlNLoqgbjUtmkKKxlVmpf3bsFXW3d1b77gueJAQIPQBCilkMKemNi23Ts9T35%2FaMe2rsvmTypylGUFCSIYWJLXrm2nUwOPfNO5w%2B73Okxnjqe0JigQEL3JizoeONr%2F2u99vju4fd1rdZnyspQmnGvAUBprWNqz348%2FhXN%2F6P1%2By4Uvs%2FJkpRQRwpJBRVn7vf16Dfitz5XevQqWt3yalXtKaRIUQmglWfsu5y7%2BMrDs0TMftWo1ZVy64xioOVpcIdt8%2Fvqvf9%2F859KJsrLmrzA%2BOKC0IkFEtJza7JOfr%2FYd0P9G98tdOxe0Hp9qJrOIBgDuOeEtp%2F%2B4d%2FvWX%2F%2F9u%2B%2FtlaUTmOWZg7SQEEyuFe52%2BML9O3cZO%2F5xl06zn2VcadOJUqJTzt7a82XfP7sx9vmGNm1m1MstV4IHCVAAoTLqL1372ddn%2Fz%2B2v%2FWq12c1fSpsaeQWAZAANntxzuI3e3zbo8XGpm%2FMnNqiXrh%2BljaPd6UUabkjps19tdGnX2zKb9b4pTFDCzOMLmYtpW5h%2BpCRTeYtyV%2BT36zx808OL4xYGoFrkqDTbJpSXLdRgwbPZL%2BQnT129OOPFVEEsAMJpHKdeKMJgJSAiALdjJANQKnRJI4R6boAKEwLCiGoBBegQjBftQo1KQWOlplFKSV9qGaF1NpAE7QQESTlMSy6pp%2F4%2FFFVYxMNRBTaiM0tkImxNaL8vgfDR8gvoYRaxgAAAABJRU5ErkJggg%3D%3D" alt="bunlongheng.com"></a>
<a href="https://www.linkedin.com/in/bunlongheng/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://www.instagram.com/ibunlong/"><img src="https://img.shields.io/badge/Instagram-C13584?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
<a href="mailto:bheng.code@gmail.com"><img src="https://img.shields.io/badge/Email-2E7D32?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

<br>

Built by **[Bunlong](https://bunlongheng.com)** &nbsp;&middot;&nbsp; [more apps](https://bunlongheng.com/projects)

</div>
