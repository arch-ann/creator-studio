# Creator Studio

A single-file operating system for solo creators building a personal brand on
one platform — not five.

## What it is

Three steps, in order:

1. **Foundation — Who You Are.** Five questions that lock in niche, point of view,
   voice, what you're not, and why you. Everything downstream is constrained by
   these answers.
2. **Content Studio.** Seven tabs covering audience, the content loop, the
   framework (audience + format + cadence), platform-specific formats, weekly
   format mix, content that sells without selling, and a generator that pulls
   from all of the above.
3. **Growth Path.** Audience milestones (100 → 1k → 10k → 100k) and revenue
   milestones ($1 → $1k → $10k → $100k), each with platform-specific actions.

Plus a Resource Vault for paste-a-link asset management (headshots, content
folder, inspiration board, hook bank, testimonials, tools).

## Platforms supported

- Instagram
- TikTok
- YouTube
- X / Threads
- LinkedIn

The user picks one on first run. Formats, weekly mix, Generator output types,
and Growth Path actions all change based on that choice. The user can switch
later — but the work compounds when they commit.

## Tech

- Single self-contained `index.html`. No build step, no dependencies.
- All state persists in the user's browser via `localStorage`.
- Hosted on Vercel as a static site.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app |
| `vercel.json` | Cache headers + clean URLs |
| `README.md` | This file |
| `.gitignore` | Standard ignores |

## Deploy

### Option A — Connect to Vercel via GitHub (recommended)

1. Push this repo to GitHub.
2. [vercel.com/new](https://vercel.com/new) → import the repo.
3. Framework preset: **Other**. Build command and output directory: leave empty.
4. Deploy. Push to `main` = auto-deploy.

### Option B — Drag and drop

1. [vercel.com/new](https://vercel.com/new).
2. Drag this folder onto the page.
3. Deploy.

## Wiring the Generator to a real model

The `runGenerate()` function in `index.html` currently writes a fully-constructed
prompt into the output area. To wire to Claude (or any other model), replace
the body of `runGenerate()` with an API call that sends `prompt` as the user
message. Add an API key via a serverless function — never inline.

## Customizing

- **Add a platform:** add an entry to `PLATFORMS` in `index.html`. Match the
  shape of `instagram` — `cadence`, `formats.reach/retention/conversion`, `mix`,
  `genTypes`.
- **Add a milestone:** add an entry to `GROWTH.audience` or `GROWTH.revenue`
  with platform-specific action arrays.
- **Change the accent color:** edit `--brand` in the `:root` CSS block.

---

Built by Bailey Armendarez · Arch Ann
