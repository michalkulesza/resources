# Writing the README

Guidelines for writing or redoing this project's [README](../README.md), whether by a person or an AI agent. The first half applies to any README. The second half is the recipe for BimmerDisco's README: its header, screenshots and protocol section.

## What a README is

A README is the landing page of a repository. In a few seconds it must answer:

1. What is this?
2. Why would I use it?
3. How do I get it running?
4. Where do I go next?

| README part  | Rule                                          |
| ------------ | --------------------------------------------- |
| Header       | Name, one-line pitch, short plain description |
| Installation | Numbered steps, exact commands                |
| Usage        | Simplest working example first                |
| Deeper docs  | Link out instead of duplicating               |

## Before writing

- Read the project first: `package.json`, scripts, `.env.example`, CI config (`.github/workflows/ci.yml`), `docs/` and the license. Every command you document must exist.
- Know the audience. BimmerDisco is an app that people build and run, and that contributors develop on.
- If `docs/` already covers a topic, link to it rather than repeat it.

## Structure

Use this order. Drop any section that doesn't apply, and never leave empty sections or placeholders.

```markdown
<centered header: logo, name, tagline, description, badges, quick links, screenshots>

> [!NOTE] status or caveat

## Features 3–6 bullets

## Requirements runtime versions, OS, hardware

## Installation numbered steps

## Configuration env var table

## Development test, lint, build, codegen

## Project structure short tree

## How it works architecture, protocol, flow, safety

## Documentation links into docs/

## Contributing

## License
```

## Section rules

- **Header:** the name and one or two concrete sentences. Write "runs light shows on BMW F-series cars over UDS", not "a powerful, modern tool".
- **Requirements:** exact versions. CI is the source of truth (Node.js 24, pnpm 10).
- **Installation:** copy-pasteable fenced blocks with a language tag. Use pnpm only. End with a success check ("pick the Demo adapter").
- **Configuration:** a table with name, required, default and description, mirroring `.env.example`. Never include real values.
- **Development:** commands taken from the real scripts. Use `pnpm test:coverage --runInBand`, as CI does, not `pnpm test -- --runInBand`.
- **License:** state the name exactly as in `LICENSE`. If there is no `LICENSE` file, leave a TODO comment and tell the owner.

## Style

- Make it skimmable: short paragraphs, lists and tables.
- Use second person and the imperative ("Run…", "Set…").
- Use relative links for repo files.
- Keep marketing words out of body text. The tagline is the only place for a little personality.
- Use no emojis in headings.
- Keep it accurate. Update the README whenever commands, config or requirements change.

## BimmerDisco recipe

### Header

The top of the README is one centered HTML block. GitHub ignores CSS, so use `align="center"` and plain tags:

```html
<div align="center">
  <img src="assets/logo/logo.svg" alt="BimmerDisco logo" width="120" />

  <h1>BimmerDisco</h1>

  <p><strong>One-line tagline.</strong></p>

  <p>Two-sentence description.</p>

  <p><!-- badges --></p>

  <p>
    <a href="#installation">Get started</a> · <a href="#how-it-works">How it works</a> ·
    <a href="docs/PLAN.md">Project plan</a>
  </p>

  <!-- screenshot table -->
</div>

> [!NOTE] > Hardware support and lighting mappings are still being validated. See docs/PLAN.md.
```

- Keep a blank line after `<div align="center">` and before `</div>`, or GitHub stops rendering the Markdown inside.
- Quick links must match real heading anchors: a lowercased heading with spaces as `-`, for example `#how-it-works`.

### Badges

Use only badges that are true and working:

- **CI:** `https://github.com/michalkulesza/bmwdisco/actions/workflows/ci.yml/badge.svg?branch=master`, linked to the workflow page. It renders only while the repo is public.
- **Static facts** from [shields.io](https://shields.io), using colours from the app's palette:
  - `https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white`
  - `https://img.shields.io/badge/platform-iOS%20%7C%20Android-0A0B0D`
  - `https://img.shields.io/badge/BMW-F--series-2F5FB3`
  - `https://img.shields.io/badge/lang-EN%20%7C%20PL-6CB4EE`

Update the Expo badge when the SDK changes. Add no version, coverage or license badge until it exists.

### Screenshots

- Store them in `docs/images/` as `1.jpg` … `n.jpg`, in app-flow order. The current set is 1560×3376 phone frames: connect, cable picker, Home top, Home bottom, preset editor top, preset editor bottom.
- Lay them out in a centered table, three per row, 240 px wide, each with a short caption:

  ```html
  <td align="center">
    <img
      src="docs/images/1.jpg"
      alt="Welcome screen with Connect and Settings"
      width="240"
    /><br /><sub><b>Connect</b></sub>
  </td>
  ```

- Give every image descriptive alt text.
- GitHub strips `data:` URIs, so an image must be a file in the repo or a hosted URL.
- Keep each file small; everything stays in git history. About 780 px wide is plenty at 240 px display.
- Use Demo mode or design mock-ups only, so no VIN or adapter IP is ever visible.

**Exporting from the Claude Design canvas.** Each artboard is a `project/<Name>.dc.html` file in the design artifact. To render one:

1. Download the artboard files and `artifact-type/dc-runtime.js`.
2. Save the runtime as `support.js` next to them.
3. Serve the folder over HTTP (`npx http-server -p 8765`).
4. Screenshot with headless Chrome at the frame's size:

   ```bash
   chrome --headless=new --hide-scrollbars --force-device-scale-factor=2 \
     --virtual-time-budget=8000 --window-size=390,844 \
     --screenshot=docs/images/1.png http://localhost:8765/Main.dc.html
   ```

Full-scroll frames (Home, preset editor) are taller than 844 px. Crop them into phone-height shots, as the current set does, so every row lines up.

### How it works

Keep these four subsections, sourced from [PLAN.md](PLAN.md) and `src/protocol/`:

1. **Layers:** a Mermaid flowchart of UI → domain → protocol → link → transport → car or simulator, with one line per layer.
2. **Sending and reading commands:**
   - A table of the UDS services used (`10`, `22`, `2E`, `2F`, `31`, `3E`, `28`).
   - One request (`22 F1 50` to FEM_20 at `40`) shown byte by byte for each adapter: HSFZ, BMW-FAST with checksum, ELM327 ISO-TP, Demo.
   - How replies are matched: positive = service + `40`; `7F xx 78` means pending; `7F xx <code>` is a refusal; anything else is ignored.
   - The single queue and the rule that a timeout fails the link.

   Work out example bytes from the encoders (`hsfz.ts`, `thor.ts`, `isotp.ts`) and recheck them when those change.

3. **Connection flow:** the session states, from idle through running to restoring, and what happens in each.
4. **Safety and ECU data:** when restoring runs, the limits, and the `data/ecu/` → `src/data/generated/` codegen.

## Checklist

- [ ] The first two lines tell a stranger what this is and who it's for.
- [ ] Every command matches a real script, the CI config and the lockfile.
- [ ] A new user can go from clone to Demo mode by following the steps exactly.
- [ ] The header renders centered on GitHub, and every quick link resolves.
- [ ] Badges are real; screenshots are current, captioned, have alt text and are reasonably small.
- [ ] Protocol byte examples match the encoders in `src/protocol/`.
- [ ] Env vars are in a table, with no secrets.
- [ ] There are no empty sections, placeholders or invented details. Anything uncertain is checked in the code or flagged with a TODO.
- [ ] Prettier passes (`pnpm format:check`), and `docs/PLAN.md` has a Log entry.
