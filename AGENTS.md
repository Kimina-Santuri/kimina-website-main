# Kimina Portfolio — Codex Handoff

## Purpose

This is Kimina’s static personal portfolio for music, education, sound engineering, creative technology, residencies and bookings. Keep it minimal, editorial and professional. The site should feel like one coherent artistic identity while giving each destination its own generative visual theme.

## Product decisions to preserve

- Use pure white backgrounds, black typography and thin black rules. Photography may remain in colour.
- Use JetBrains Mono throughout.
- Keep the enlarged `K.` mark at the upper left and the exact masthead tagline `MUSIC.EDUCATION.SOUND` at the upper right.
- Keep shared navigation in this order: Works, Performances, Bookings, Residencies, Downloads, Tech, About, Contact.
- Desktop navigation stays fixed on the left; mobile navigation becomes a bordered bottom bar.
- Keep page content restrained, with generous whitespace and square geometry.
- Maintain semantic HTML, descriptive image alt text, visible keyboard focus styles and reduced-motion support.
- Do not invent projects, releases, credits, social profiles or downloadable materials. Add them only when the user provides factual content or assets.
- Downloads contains only user-supplied entries and external destinations. Do not invent or claim files, releases or products.
- Performances currently contains the 24 February 2026 Kilele Experimental Night, the 8 August 2026 Nyokabi Kariuki farewell performance at The Mist and the 5 September 2026 SMEM residency recap with Goffbaby. Add further entries only when the user supplies event details, credits or documentation.
- Keep the stellar drone opt-in. It may restore only when a visitor has explicitly enabled both playback and the session-only “Continue between pages” option; otherwise never autoplay audio.

## Current pages and animation themes

- `index.html`: landing page, short introduction and the alien orrery (`orrery.js`, not `landing.js`; see 2026-11-06 below)
- `works.html`: selected work and reactive dot field
- `performances.html`: live archive and layered waveforms
- `kilele-performance.html`: Kimina For Me Please at Kilele Experimental Night, poster, context and seven-image gallery
- `bookings.html`: booking calendar at the top, service cards below, flowing signal waves
- `residencies.html`: residency archive and orbital forms
- `smem-residency.html`: dedicated SMEM residency story, twelve-image gallery, credits and constellation field
- `downloads.html`: external shops/download destinations and rippling grid
- `tech.html`: websites and software, generated from `site/tech.njk`, constellation field
- `about.html`: full biography and connected threads
- `contact.html`: enquiry routes and cursor-following pulse rings
- `404.html`: custom “Signal lost” page and reactive signal line

**Replaced 2026-11-06 (see the end of this file): every page now uses the shared universe in `orrery.js`; the themes below no longer run.** All portfolio animations live in `landing.js` and are selected through the body’s `data-animation` attribute. The Bookings animation and Calendly behavior live in `bookings.js`. Pointer response should stay subtle. Reduced-motion users receive a static frame, not continuous animation or page transitions.

Every page includes the dependency-free Web Audio stellar drone from `stellar-player.js`. It starts only after visitor consent, fades smoothly, suspends while the page is hidden and responds subtly to cursor position through filtering and stereo movement. Four independently fading sine, triangle and sawtooth voices are mapped to Proxima Centauri, Sirius, Vega and Betelgeuse, joined by quieter upper partials and a slowly breathing filtered-noise layer. Generated convolution reverb and feedback echo provide depth. The saw voice stays deliberately quieter than the rounder waveforms. Voices hold minor-seventh chord tones while timbre, balance, filtering, space and effects move through 30-second Drift, Convergence, Transit, Flare and Afterglow states. At each state change, shuffle the four chord tones discretely across octave offsets −1, 0, +1 and +2; this creates register movement without continuous pitch drift. Every third state, randomly choose one voice for a “High signal” event three octaves above its assigned register; return it to the normal spread at the next state. The visitor-selected tonal centre may be A minor, F minor, C minor or D minor. A conventional shallow vibrato keeps the voices alive without creating slow tuning drift. Log-compressed luminosity shapes level and brightness; distance shapes spectral focus and fade duration. The expandable panel provides key, volume, an evolving star-data readout and a session-only continuity option. Browsers may require a manual resume after navigation; preserve that honest fallback state. Treat this as musical sonification rather than a literal representation of stellar sound.

## Works and residencies

- Works currently shows the 2026 SMEM collaboration with Goffbaby, the user-supplied Bwaku Crew residency and SIGNAL FORMS. Do not populate categories with invented work.
- Works filters distinguish releases, installations, instruments, research and collaborations. SMEM is classified as research and collaboration; SIGNAL FORMS is classified as an instrument.
- Substantial Downloads such as authored instruments or releases may opt into Works through `include_in_works` and `work_types`. Ordinary files, manuals and utilities should remain Downloads-only.
- A Download shown in Works links to its external destination and may use an optional Works image. Without one, retain the restrained typographic placeholder.
- Each future documented work should receive its own detail page based on the semantic `project-main` structure used by `smem-residency.html`.
- Every visible HTML mention of Goffbaby should link to `https://goffbaby.com` in a new tab with `rel="noopener"`. Metadata and documentation references are plain text because they cannot provide contextual page links.
- The Residencies page describes the current three-week residency at the Swiss Museum and Centre for Electronic Music Instruments in Fribourg, developed through a Pro Helvetia Synergies collaboration.
- The documented closing recap and live set date is 5 September 2026.
- `images/smem.jpg` is the original user-supplied portrait photograph and is the active source on Works and Residencies.
- `images/smem-web.jpg` was produced by a failed conversion and renders black. Do not use it.
- The SMEM image should remain portrait-oriented to the left of the residency text on desktop and stack above it on mobile.
- The SMEM index entry links to `smem-residency.html`. Use that detail page as the template for future residency pages, with an editorial introduction, factual project description, responsive gallery, credits and previous/next navigation.
- Do not duplicate a photograph merely to make the gallery appear larger. Add gallery items only when the user supplies additional images.
- The active SMEM detail gallery uses the twelve gallery JPEGs inside `images/smem/` (`performance.jpg` is the SMEM recap lead image). Keep their descriptive alt text, lazy loading and natural image proportions. Ignore `.DS_Store` and `jpegmini_optimized.zip`.

## Releases and the release player

- Releases live in `site/content/releases/` and currently contain no entries. Add releases only when the user supplies the music, artwork and details.
- A release with a `tracks` list (each with `title`, `src` and optional `duration` as `m:ss`) gets a Bandcamp-style player on its detail page: cover, play/pause, previous/next, seek bar, clickable tracklist, auto-advance and Media Session (lock-screen) controls. The player lives in `release-player.js`, which `base.njk` loads only on pages with tracks.
- Track `src` is either an uploaded file in `downloads/<slug>/` or a direct `https` link to an audio file. Bandcamp, SoundCloud and Google Drive page links are not audio files and will not play. MP3 is the recommended format.
- The release `image` is the player cover. `external_url`/`external_label` become the player's Buy button (e.g. Bandcamp) instead of the credits link.
- Playback stops on page change; do not add cross-page continuation without the user requesting it. Without JavaScript each track falls back to a native `<audio>` control.
- The release player and stellar drone are mutually exclusive: each dispatches a `kimina:audio-start` event on `document` when it starts, and the other pauses.
- Works shows "Listen" instead of "View project" for entries with tracks.

## Kilele performance

- `kilele-performance.html` documents Kimina For Me Please at Kilele Experimental Night from 22:00 to 23:00 on 24 February 2026 at The Mist, The Mall, Westlands, Nairobi.
- `images/kilele/poster.jpg` is the lead image on the archive and detail page.
- The seven other JPEGs in `images/kilele/` form the performance gallery; preserve their natural proportions, descriptive alt text and lazy loading.
- Verified public context: Kilele’s third edition ran 23–28 February 2026 under the theme “Sound and Solidarity.” The user confirmed The Mist as the Experimental Night venue and 22:00–23:00 as Kimina For Me Please’s performance time.

## Additional user-supplied entries

- `site/content/performances/nyokabi-kariuki-at-the-mist.md` documents Nyokabi Kariuki’s farewell performance at The Mist on 8 August 2026. Its lead poster and gallery images are in `images/uploads/nyokabi-kariuki-at-the-mist/`.
- `site/content/residencies/bwaku-crew.md` is the user-supplied Bwaku Crew collaboration/residency entry. Its images are in `images/uploads/bwaku-crew/`.
- `site/content/downloads/signal-forms.md` is the SIGNAL FORMS collection: five Max for Live effects for reshaping time, texture and resonance. It links to the user-provided Google Drive folder and is included in Works as an instrument.
- The verified local SIGNAL FORMS devices are KIMINA BLOOM, DUST, FRACTURE, LOOM and TIDE. Do not add technical or commercial claims beyond the user-supplied entry or verified device files.
- `site/content/downloads/kimina-plugins.md` is KIMINA PLUGINS: eight free GPL VST3/CLAP effects (since 0.4.0 UKUMBI, WINGU, BARAFU, WIMBI, VUMBI, VUNJA, CHANUA, SUKA; before: HALO, NEBULA, SPECTRA, TIDE, DUST, FRACTURE, BLOOM, LOOM), universal macOS and 64-bit Windows builds. It links to the user-supplied Google Drive folder holding both zips and to the hosted manuals, and is included in Works as an instrument.
- `manuals/` holds the plugin manuals. They are generated in `~/Documents/KIMINA PLUGINS` (`cargo run -p manuals`) and copied here; do not hand-edit them. Plugins and manuals link back to `https://kimina.co.ke/manuals/`.
- Download entries may set optional `manual_url`/`manual_label`, rendered as a second button before the download button.

## About and contact

- `about.html` contains the full biography originally written for the booking page. Preserve its wording unless the user explicitly requests a rewrite.
- The About portrait-and-copy composition is deliberately smaller and centered within the available page area, followed by a responsive editorial gallery using the seven photographs in `images/about/`.
- The shorter biography on the landing page is an introduction and remains separate from the full About text.
- Contact provides routes for creative collaborations, workshops and education, live sound, and press/general enquiries. Since 2026-11-02 they open the Contact form with that topic chosen (`?topic=…#enquiry`).
- Do not publish Kimina's email address anywhere on the site (user's request, 2026-11-02, because of bots and spam). Visitors reach Kimina through the Contact form; outgoing emails may still come from kimina@santuri.org.
- Do not add social links until the user supplies the actual profile URLs.

## Booking decisions to preserve

The service order is:

1. Music Production Tutoring
2. DJ Tutoring
3. Production Session
4. Mixing & Mastering
5. Recording Services
6. Sound Tech & Live Engineer
7. General Consultation

- Desktop uses three columns and centers the seventh card. Tablet uses two columns and mobile uses one. The page column is centred on desktop (clear of the fixed left navigation) and the cards are separate boxes with a gap (24 px desktop, 20 px tablet, 16 px mobile).
- Do not add feature lists unless explicitly requested.
- Keep the small regular-weight metadata line on every card with its duration, format and price.
- Keep the compact bordered contact panel below the cards.
- The full About section no longer belongs on Bookings; it lives at `about.html`.
- Keep the `K.` and Santuri logo lockup in the booking masthead.
- Since 2026-11-03 the booking calendar sits at the top of `bookings.html` (`#book`), with the seven service cards below it; each card's "Choose a time" button (`data-service`) selects that service in the calendar and scrolls up to it (without JavaScript it opens `bookings.html?service=<slug>#book`). `book.html` only forwards old links, keeping `?service=` and `?cancel=`. Calendly is no longer used.
- Every booking button must retain the `booking-link` class.

## Important shared assets

- `images/favicon.svg`: white-square `K.` favicon used on every page
- `images/og-portfolio.jpg`: 1200 × 630 social-sharing card used by current metadata
- `tools/generate_og.py`: deterministic generator for the current social card
- `images/about.jpg`: removed 2026-12-18 (unused; in git history and the Bin)
- `images/about/about-web.jpg`: optimized portrait used beside the About biography; preserve it
- `images/about/`: seven user-supplied photographs used by the About portrait and gallery; preserve their natural proportions and descriptive alt text
- `images/sound-tech.jpg`, `sound-tech-web.jpg`: removed 2026-12-18 (Bookings uses `images/services/`; in git history)

The remaining service images are already optimized JPEG assets. Prefer existing images unless the user requests replacements.

## Lessons

- `lessons/` holds standalone teaching pages, copied through to the site like `manuals/`. They keep their own design (not the portfolio layout) but carry the `K.` link home and the `MUSIC.EDUCATION.SOUND` tagline, and use the site favicon.
- `lessons/five-beats/` (2026-10-28) is the SEMA beginner pairs activity "Five Beats": five genre drum patterns (house, boom bap, Afrobeats, amapiano, gengetone), chords and bassline, and a 32-bar arrangement in Ableton Live 12. `index.html`, `lesson.css` and `lesson.js` (Web Audio previews, timers, per-device tick boxes in localStorage), `sema-logo.png` (from the user's `SEMA LOGO BLACK.png`, resized to 240 px) and `five-beats.pdf` (the printable A4 version with no audio controls).
- Linked from the Lessons section since 2026-11-06 (see the end of this file), as are the two workbooks below.
- The same activity is also published as a private claude.ai artifact (https://claude.ai/artifact/VegXzi248kQCWaCj3BZ5az). The two copies are separate, so a content change must be made in both and the PDF regenerated (headless Chrome print of a copy with `.play`, `.timer`, `.progress`, `.layers` and `.chips` hidden).
- `lessons/santuri-dna/` (2026-10-30) is the learner-facing pairs workbook for Lesson 12, "Santuri DNA: Music Industry and Culture": six no-screen tasks (listen and ask, influence map, consent and credit cases, follow the release, project interviews, ethics check and log). `index.html`, `lesson.css` (derived from Five Beats, without the sequencer styles; print rules hide the interactive parts), `lesson.js` (timers and per-device tick boxes only) and `santuri-dna.pdf` (A4, headless Chrome print of the page itself). It is also a claude.ai doc (https://claude.ai/artifact/Ui4qurdkK1sZ7r2FXrkb4d), with a facilitator guide at https://claude.ai/artifact/JQs1MXh6WWpgBKopMdChdy; the copies are separate. Reached by URL only: `https://kimina.co.ke/lessons/santuri-dna/`.
- `lessons/business-of-djing/` (2026-11-03) is the pairs workbook for SEMA DJ102 Lesson 10, "The Business of DJing", from the user's Google Doc lesson plan and learner worksheet: seven tasks matching the plan's timings (offer and proof, costing a fee, fishbowl and contract clinic, EPK build with a 60-second booker test, event design with the peer booking rule and break-even, negotiation role-play, action plan to Jadili). Same files as Santuri DNA, plus a fee calculator and a break-even calculator (`.calc`, hidden in print). `business-of-djing.pdf` is a headless Chrome print of the page (9 A4 pages). Reached by URL only: `https://kimina.co.ke/lessons/business-of-djing/`. No claude.ai doc copy or facilitator guide yet.
- 2026-10-28 verified: `npm run build` and `npm run check` pass; the page renders at desktop and 375 px width with no horizontal scroll and no console errors; the beat and song Play buttons advance their step and bar highlights. Not verified: audio by ear. Published to `main` on 2026-10-28 from branch `add/five-beats-lesson`.

## Technical constraints

- The public site remains static and database-free. Eleventy is now used as a local/deployment-time generator; no framework or runtime backend is shipped to visitors.
- Node dependencies are locked through `package-lock.json`. Use `npm install`, `npm run build`, `npm run check` and `npm run serve`.
- Keep CSS and JavaScript external rather than moving them inline.
- Prefer plain HTML, CSS and JavaScript over new dependencies.
- Page transitions should ignore external, mailto, hash and new-tab links.
- `.nojekyll` is included for GitHub Pages. `_redirects` is ignored by GitHub Pages and provides extensionless aliases only on compatible hosts. Visible links retain `.html` for GitHub Pages and direct-file compatibility.
- The canonical production domain is `https://kimina.co.ke/` (the GitHub Pages custom domain in `CNAME`; kimina.santuri.org points elsewhere and does not serve this site, checked 2026-10-23). Keep social-image URLs absolute on this domain.
- Do not restore the obsolete booking-oriented `images/og-image.jpg` in current metadata unless explicitly requested.

## Verification after edits

- Run `npm run build` and `npm run check`. The latter checks `landing.js`, `bookings.js`, `stellar-player.js`, `release-player.js`, generated references (including track audio files) and required content counts.
- Confirm every local `src` and stylesheet/script reference exists.
- Confirm every main page uses `images/favicon.svg` and the exact tagline `MUSIC.EDUCATION.SOUND`.
- Confirm Bookings still contains seven service cards and seven `booking-link` buttons unless the request changes that number.
- Confirm Downloads does not claim or link unreleased files.
- Check desktop, tablet and mobile layouts when browser rendering is available.
- Visually inspect newly converted images before referencing them; prior conversion tooling produced a valid-looking but black JPEG.

## Local CMS and publishing

- Git uses the SSH remote `git@github.com:Kimina-Santuri/kimina-website-main.git` with a repository-specific SSH identity configured locally.
- The dependency-light local CMS in `cms/` edits Markdown collections, accepts controlled image uploads, validates the generated site and publishes content through Git.
- `cms/server.js` is bound only to `127.0.0.1`. It launches Eleventy preview, reads and writes the Markdown collections, validates before publishing and calls Git with argument arrays rather than shell interpolation.
- `cms/public/` contains the local editorial interface. `cms/schema.js` defines Releases, Performances, Residencies and Downloads forms. Releases also have a Tracks editor with audio upload (MP3, M4A, AAC, OGG, Opus, WAV, FLAC into `downloads/<slug>/`), reordering and automatic duration detection; the server rejects non-https links, paths outside `downloads/` and malformed durations.
- The intended command is `npm run cms`, serving the editor at `http://127.0.0.1:3000` and preview at `http://127.0.0.1:8080`.
- `Kimina-CMS.command` is the double-clickable macOS launcher; it installs dependencies only when missing, starts the CMS and opens the editor automatically.
- Saving remains local and updates the preview. Publishing is locked to `main` by default and must remain a separate deliberate action.
- The `Published` checkbox controls whether an entry is included in the local generated preview as well as the eventual live build; checking it and saving locally does not push anything by itself.
- The Publish action must continue to: reject unrelated working-tree changes, fetch/check that GitHub is not ahead, run build and validation, stage only `site/content`, `images/uploads` and `downloads`, commit, then push.
- Downloads use external HTTP/HTTPS shop or file links with user-defined button labels; the CMS does not require hosted download uploads.
- Download entries may optionally appear in Works using `include_in_works`, `work_types`, `work_image` and `work_image_alt`.
- Local API verification covers collection reads, mutation-token rejection, save/read-back, uploads, Git diagnostics and branch-locked publishing.

Last reviewed: 2026-09-02.

## 2026-10-28: PUSH 2 × TRAKTOR cheat sheet

- `downloads/push2-traktor/cheatsheet.svg` replaced with the repo's new one (stem pads solid/off, solid hotcues and
  loops). Built with `npm run build`; only that file was committed (unrelated untracked SEMA files left alone) and
  pushed (cbd448f). Not checked: the live page after deploy.

## 2026-10-30: Santuri DNA pairs workbook

- Added `lessons/santuri-dna/` on branch `add/santuri-dna-lesson` (see Lessons). Verified: `npm run build` and
  `npm run check` pass; renders at 375 px with no horizontal scroll and no console errors; tick boxes update the
  progress bar; the PDF is 7 A4 pages with timers, tick boxes and the site bar hidden. Not verified: timer beep by ear.
  Published to `main` (c3d049a) and confirmed live with the PDF reachable.

## 2026-11-02: Supabase project, stage 1 (admin sign-in and records)

- Decision (user, 2026-11-02): a new, separate **Kimina** Supabase project (not Santuri's `gudbkpwxszdtirewawep`) for a hosted CMS at kimina.co.ke/admin, records for clients, students, invoices and payments, a personal booking calendar to replace Calendly, and student-only materials. Cloudflare was considered; Supabase was chosen for the calendar (same design as santuri-bookings). Only Kimina signs in for now.
- Plan: 1 database and admin sign-in → 2 hosted CMS (an Edge Function holding a GitHub token commits content; GitHub Actions deploys as now; the Mac CMS stays as a fallback) → 3 records screens and Contact-page enquiries → 4 own calendar replacing Calendly → 5 student materials by private link.
- This relaxes "static and database-free": visitors still get a static site; only /admin (and later the calendar and Contact form) talks to Supabase.
- `supabase/migrations/202611020001_admin_and_records.sql`: `private.admins` + `public.is_admin()`; tables `services` (the seven Bookings services with prices), `people` (is_client / is_student), `enquiries`, `lessons` (Five Beats, Santuri DNA), `student_lessons`, `invoices` (numbered K-YYYY-NNN), `payments` (M-Pesa/cash/bank/card/other; trigger blocks overpaying, paying a void invoice, or a payment for a different person) and the `invoice_balances` view. RLS: admins only; anon has no grants at all.
- Verified in PGlite (scratchpad test, not yet in the repo): anon refused everywhere; another signed-in account sees no rows and can't insert or update; admin flows, invoice numbering and payment rules work. `npm run build` and `npm run check` pass and `supabase/` is not in `_site`.
- Not done: the user creates the project, runs the migration, signs in once and adds themself to `private.admins`; free projects pause after about a week idle (plan a weekly GitHub Actions ping); turn off public sign-ups in Supabase Auth.

## 2026-11-02: Supabase MCP for this folder

- Added the hosted Supabase MCP (`https://mcp.supabase.com/mcp`, HTTP, browser sign-in) in Claude Code local scope for this folder only, **full access** (user's choice) so the agent can create the Kimina project and run the migration, asking before each change.
- Not scoped to a project yet because the Kimina project doesn't exist. Once it does, re-add it with `?project_ref=<ref>` so it can't touch Santuri's projects. (Done 2026-11-02, see below.)
- Not done: the user signs in with `/mcp` → supabase → Authenticate.

## 2026-11-02: Kimina Supabase project created, stage-1 migration applied

- Project **kimina**, ref `akswkkcihswupkunstrj`, region eu-central-1 (Frankfurt), in the "Santuri East Africa"
  organisation (free plan; user's choice, this uses the account's second free-project slot). URL
  `https://akswkkcihswupkunstrj.supabase.co`.
- Applied `supabase/migrations/202611020001_admin_and_records.sql` through the MCP (as migration `admin_and_records`,
  without its `begin`/`commit` lines, since the tool wraps it in a transaction).
- Verified: 7 services and 2 lessons seeded; all 7 public tables have RLS with one admin policy each; anon has no
  select on `people` or `invoice_balances`. Security advisor raises one warning, that signed-in users can call
  `public.is_admin()`; that is intended (it only answers "am I an admin?" and the policies depend on it).
- 2026-11-02: the Supabase MCP for this folder is now scoped to `?project_ref=akswkkcihswupkunstrj` (still full access,
  so it cannot see Santuri's projects).
- 2026-11-02: user `kimina@santuri.org` created (confirmed) and added to `private.admins`; it is the only account.
- Not done: turn off public sign-ups in Auth.

## 2026-11-02: Supabase keep-alive

- `supabase/migrations/202611020002_keepalive_ping.sql` adds `public.ping()` (returns 'ok', reads no tables; anon and
  authenticated may call it). Applied through the MCP as migration `keepalive_ping`.
- `.github/workflows/supabase-keepalive.yml` calls it Mondays and Thursdays 06:00 UTC (09:00 Nairobi), plus a manual
  "Run workflow" button. It holds the project's publishable key (`sb_publishable_…`), which is public by design.
- Verified: `curl` to `/rest/v1/rpc/ping` with that key returns `"ok"`; the same key reading `people` is refused
  (permission denied). A manual run on GitHub replied "ok".

## 2026-11-02: Stage 2, hosted CMS at /admin

- `admin/` (`index.html`, `admin.css`, `admin.js`; copied through by Eleventy, `noindex`): sign-in with Supabase Auth
  email and password, then the same forms as the Mac CMS. **Save and publish** makes one commit on `main` and the
  existing deploy updates the site in about two minutes; the side panel shows the latest deploy run (polls after a save).
  Photos (JPEG/PNG/WebP) are resized in the browser to 2400 px on the long side before upload; audio up to 25 MB.
  Uploads become GitHub blobs at once and are committed with the next save, only if the entry still uses them.
- `supabase/functions/cms/index.ts` (Edge Function `cms`, deployed, `verify_jwt` off because it checks the user itself
  through `/auth/v1/user` and `public.is_admin()`): actions `state`, `list`, `read`, `upload`, `save`, `status`.
  Same field rules as `cms/server.js`; refuses a save if the file changed since it was opened (sha check) or the new
  slug already exists; retries once if `main` moved. CORS allows kimina.co.ke and 127.0.0.1/localhost:8080.
- Needs the Edge Function secret `GITHUB_TOKEN`: a fine-grained token for `Kimina-Santuri/kimina-website-main` only,
  Contents read/write and Actions read, 1-year expiry. Renew it before it expires (the page says so if GitHub refuses it).
- `supabase/functions/cms/schema.json` is generated from `cms/schema.js` by `node tools/export-cms-schema.js`;
  `npm run check` fails if it is out of date. After changing the schema, regenerate it and redeploy the function.
- The Mac CMS (`npm run cms`) stays as a fallback; both write the same files. Pull before using the Mac CMS after
  saving on /admin, or its publish will refuse (GitHub ahead).
- Verified: `npm run build` and `npm run check` pass; the function refuses no token, the publishable key and a forged
  token (401); CORS preflight from kimina.co.ke passes; sign-in and studio layouts at 375 px and desktop, no horizontal
  scroll, no console errors. The user signed in locally with `GITHUB_TOKEN` set and saved the Nyokabi entry unchanged:
  the first save committed c31fc87 (YAML formatting only: quotes dropped from five alt texts, same as the Mac CMS
  writes), the second said "No changes to save". So list, read and a real commit work. Not verified: an upload, the
  deploy-status panel after a save.

## 2026-11-02: Stage 3, Contact enquiries and records in /admin

- Contact page: a form (name, email or phone, topic, message) below the email routes, which stay. It posts to the
  public Edge Function `enquiry` (`supabase/functions/enquiry/index.ts`, `verify_jwt` off). `contact-form.js` sends it
  as JSON and shows the reply inline; without JavaScript it is a normal form post and the function redirects to
  `contact.html#enquiry-sent` / `-error` / `-limited`, shown by CSS `:target` alone.
- Spam guards: hidden `website` trap field and a 3-second minimum from page load (both answered with a fake success),
  then `public.submit_enquiry()` (migration `202611020003_contact_enquiries.sql`, service role only) allows 5 per hashed
  IP per hour and 60 a day in total. Raw IPs are never stored; attempt rows are deleted after two days.
- `enquiries.topic` added (collaboration, education, live-sound, booking, press, general); contact enquiries must have
  an email or phone. There is no email notification yet: new enquiries show as a red count on Enquiries in /admin.
- `/admin` now has Website (the CMS) and Records: **Enquiries** (status, notes, email/phone/WhatsApp links, "Add to
  people"), **People** (clients and students; their invoices, payments and lessons), **Invoices** (new invoice with
  the service price filled in, record M-Pesa/cash/bank payments, void, Print / PDF). `admin/records.js` talks to the
  tables directly with the admin's token; RLS keeps them admin-only. Public-form values are always set as text.
- Verified: migration applied; anon cannot call `submit_enquiry` or read any records query (each one parses and is
  refused); the function stores real messages, drops the trap, rejects a form with no email/phone, rate-limits on the
  sixth message, and redirects a no-JS post; the Contact page form sends from the browser and clears; Records render
  with sample data at 375 px and desktop with no horizontal scroll and no errors; invoice print content is right.
  Test rows were deleted. The user's signed-in test sent a real Contact message and the Records screens read
  enquiries, people and invoices (200 in the API logs), but no person, invoice or payment was ever written (no POST or
  PATCH logged, tables empty). Not verified: creating people, invoices and payments; the printed invoice on paper.
  "Add to people" now shows its error instead of failing silently.

## 2026-11-02: Email address removed from the site

- User's request (bots and spam). Contact: the big email link is now "Send a message ↓" to the form; the four routes
  link to `?topic=…#enquiry` and `contact-form.js` chooses that topic. Bookings: "Email Kimina" became "Send a message"
  (`contact.html?topic=booking#enquiry`). Error texts in the form, `contact-form.js` and the `enquiry` function no
  longer mention the address. The printed invoice in /admin still shows it (it goes to the client, not the site).

## 2026-11-02: GoatCounter visitor counts

- Every published page loads GoatCounter (`https://kimina.goatcounter.com/count`, script `https://gc.zgo.at/count.js`,
  async): the five static pages, `site/_layouts/base.njk` (all generated pages) and both lesson pages. No cookies;
  stats at https://kimina.goatcounter.com (the user's account, created 2026-11-02). /admin is not counted.
- Add the same line to any new standalone page (lessons, manuals are generated elsewhere and not counted).

## 2026-11-02: Stage 4, own booking calendar (replaces Calendly)

- User's choices: bookings are confirmed instantly; busy = this system's bookings and blocks plus Kimina's Google
  Calendar; emails from kimina@santuri.org through Zoho SMTP; hours Mon–Sat 09:00–18:00 (editable in /admin).
  Defaults chosen by the agent and editable in /admin → Calendar → Hours & settings: 60-minute sessions starting on
  the hour, 12 hours' minimum notice, 60 days ahead. Services keep their `price_note`; no payment at booking.
- Database: migrations `202611020004_booking_calendar.sql` and `202611020005_booking_cancel_link.sql` (both applied).
  Tables `booking_settings`, `booking_hours` (0 = Sunday), `booking_blocks`, `bookings` (an exclusion constraint makes
  overlapping live bookings impossible), `services.session_minutes`; private `calendar_busy`, `calendar_state`,
  `email_outbox`, `booking_attempts`. A trigger on `bookings` queues every email (confirmation, Kimina's alert,
  cancellation, client-cancel notice, moved) and marks the Google event for sync; Contact enquiries now queue an alert
  email too. Public (anon) may only call `booking_services()` and `booking_slots()`; booking, cancelling and the worker
  helpers are service-role only. Clients are added to People (matched by email or phone) as clients.
- Edge Functions: `booking` (public: book, look up and cancel by the 48-hex cancel token; asks Google about the exact
  time first, then `create_booking()` re-checks; 3 bookings per visitor per day, 40 a day in total; honeypot and 4 s
  minimum) and `worker` (pg_cron `kimina-booking-worker` every 5 minutes with the Vault secret `worker_secret`, and
  nudged right after a booking or cancel): reminders 12–30 h ahead for bookings made earlier than that, Google busy
  times for the bookable window, Google events (`kb<uuid>` ids, deleted on cancel), then the email queue (6 tries with
  growing gaps). Shared Google code: `supabase/functions/_shared/google.ts` (service account, `calendar.events` scope).
  Email wording: `supabase/functions/worker/emails.ts`.
- Pages: `book.html`, `book.css`, `book.js` (service → month grid → times → details; `?service=` preselects,
  `?cancel=<token>` shows the cancel screen; phone-only clients see their cancel link on screen). /admin Records →
  Calendar: upcoming/past/cancelled bookings (cancel, done, no-show, private notes), blocks, hours and settings, and a
  health panel (Google busy-time refresh, email queue and last error).
- Secrets (all set 2026-11-03, see below): `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY` (calendar
  kimina@santuri.org shared with the service account, "Make changes to events") and the SMTP ones for ZeptoMail.
- Verified: free times (12 h notice, 09:00–17:00 starts, Sunday closed); in a rolled-back transaction a booking,
  a refused overlap, person linking, the four queued emails and cancel-by-token; anon refused on every table and
  private function; worker refuses no/wrong secret and runs from pg_cron (200); a real browser booking on the local
  preview, a refused second booking of the same time for another service, and cancelling by link (test rows, person,
  queued emails and attempts deleted afterwards); /admin Calendar screens with sample data; 375 px layouts.
  Not verified: Google Calendar and Zoho (no credentials yet), reminder emails, the admin screens against real data.

## 2026-11-03: The Business of DJing pairs workbook

- Added `lessons/business-of-djing/` on `main` (user chose not to branch; see Lessons). Verified: `npm run build` and
  `npm run check` pass; renders at 375 px with no horizontal scroll and no console errors; both calculators reproduce the
  worked examples (KES 8,500 / 12,800 / 17,000; 64,900 and 130 tickets); tick boxes update the progress bar.
  Not verified: the PDF pages by eye (no PDF renderer here), timer beep by ear. Committed and pushed on its own;
  unrelated uncommitted changes (admin, bookings, eleventy config) were already in the tree and left alone. The `lessons` table
  in Supabase does not list this lesson yet.

## 2026-11-03: Google Calendar connected

- The user set up the Google service account and the secrets. The first real runs found two bugs, both fixed:
  `set_calendar_busy()` updated `calendar_state` with no WHERE clause, which Supabase refuses (migration
  `202611030001_calendar_busy_fix.sql`, applied; 0004 edited to match), and Google's freeBusy needs the
  `calendar.freebusy` scope as well as `calendar.events` (`_shared/google.ts`; `worker` and `booking` redeployed).
- Verified: a worker run read 9 busy periods from kimina@santuri.org. Not verified yet: creating an event (no
  bookings exist), email (the worker still reports SMTP_USER or SMTP_PASS missing).
- Email (same day): Zoho refuses every SMTP sign-in from Supabase (535 Authentication Failed) on smtppro.zoho.com
  and smtp.zoho.com, with PLAIN and LOGIN, although the same address and the same app password (matching 6-character
  SHA-256 fingerprint) sign in fine from the Mac (`smtplib`, both servers). IMAP/POP are on and the user is the Zoho
  admin. So Zoho is blocking sign-ins from Supabase's servers. The worker now cleans pasted values, tries both Zoho
  servers and both methods when `SMTP_HOST` is unset, only signs in when emails are queued, and logs server, method,
  username and a password fingerprint (never the password) with each failure. The two test emails were paused
  (`next_try_at` +7 days) to avoid locking the Zoho account. Test booking 05fbf484… (6 Nov 09:00) and its Google
  event still exist. Next: user's choice of a fix (see the chat), then cancel the test booking.
- Fix (same day): email now goes through **ZeptoMail** (Zoho's service for website email, already paid for on the
  user's account), Mail Agent `KiminaWebsite` on santuri.org. Secrets: `SMTP_HOST` smtp.zeptomail.com, `SMTP_USER`
  emailapikey, `SMTP_PASS` the agent's SMTP password (set by the user), `SMTP_FROM` kimina@santuri.org (needed because
  the username isn't an address), `SMTP_SENDER_NAME` Kimina. Save dashboard secrets one at a time: "Bulk save" with
  several rows stored nothing (twice). The dashboard's Digest column is SHA-256 of the value, handy for checking.
- Verified end to end: the test booking's confirmation and Kimina's alert sent through Zepto and arrived (user
  confirmed); cancelling by its link sent both cancellation emails and deleted the Google event. Test booking,
  its TEST person, four emails and attempt row deleted afterwards. Not verified: the reminder email, /admin
  Calendar screens against real data, book.html live (not pushed yet).

## 2026-11-03: Bookings page cards redesigned

- User's request ("rework the bookings page", then "Redesign the cards"; no specific notes). Kept every booking
  decision above: three columns with the seventh centred, two on tablet, one on mobile, the metadata line, the
  contact panel, the masthead and seven `booking-link` buttons; card wording unchanged.
- Each card now has a numbered top row (01–07 with the category), a 3:2 photo, and a full-width "Choose a time →"
  bar (54 px tall; a visually hidden "for <service>" keeps the seven links distinct for screen readers). A
  three-step strip under the heading says how booking works (choose a session; pick a free day and time in Nairobi
  time; confirmation email with a cancel link). Card borders are drawn per card, so no stray line runs beside the
  centred seventh card.
- Photos: the seven originals totalled about 16 MB (four were 6000 px wide). `images/services/<slug>-480.jpg` and
  `-900.jpg` are 3:2 centre crops (Pillow, quality 70, progressive) used with `srcset`: about 144 KB for all seven at
  480 px and 368 KB at 900 px. Originals are kept and unchanged. Each crop was checked by eye (no black frames).
- Alt texts rewritten to describe what each photo actually shows (several described a different scene).
- Verified: `npm run build` and `npm run check` pass; desktop (prices and buttons aligned across each row), 800 px
  (two columns) and 375 px (one column) with no horizontal scroll; book.html still renders and preselects the
  service; no console errors. Not verified: a real phone on mobile data.

## 2026-11-03: Calendar moved onto the Bookings page

- User's request: the booking calendar at the top of the Bookings page and the cards below it, linking back up;
  cards centred with space between them; new card text (drafted by the agent from the old wording, same prices and
  metadata, approved by the user). Heading "Book a session" with the intro, the three-step strip and the calendar;
  then "The sessions" with the seven cards.
- `book.js` handles the card buttons (selects the service, hides a finished booking panel, scrolls to `#book` and
  focuses it; a click before the services load is kept and applied). `book.html` is now a noindex forwarding page.
  Email links (cancel, book again) point to `bookings.html…#book`; `worker` redeployed.
- Verified: build and check pass; a card button selected Mixing & Mastering, scrolled to the calendar and loaded
  its free days; `book.html?cancel=…` and `book.html?service=recording` forward with their query; 375 px with no
  horizontal scroll; no console errors. Not verified: a booking made from the new page (same code as before).

## 2026-11-03: Stage 5, student materials by private link

- User's choices: private link per student (no sign-in, no email codes, no checking against People "for now, low
  traffic, might change"); materials are uploaded files, links and a note per student.
- Migration `202611030002_student_materials.sql` (applied): `student_pages` (name, note, 48-hex `token`, `active`,
  `last_opened_at`, optional `person_id`), `materials` (file with `storage_path`/`file_name`/`size_bytes`, or https
  `url`; `for_all`), `material_pages` (which pages get which material). RLS admin-only. Private Storage bucket
  `materials` (50 MB per file, the free plan's limit; 1 GB in total on the free plan), admin-only policy on
  `storage.objects`. `public.student_page(token)` and `public.student_file(token, id)` are service-role only.
- Edge Function `learn` (public, `verify_jwt` off): `page` returns the note and items; `file` returns a Storage
  download link valid 5 minutes, made only when the student taps Download.
- `learn.html` + `learn.js` + `learn.css`: the student page, opened as `kimina.co.ke/learn.html#<token>`. The token is
  after `#`, so it never reaches servers or analytics; `noindex`, `no-referrer`, no GoatCounter. Not linked anywhere.
- /admin Records: **Student pages** (create; copy link, "Send on WhatsApp", "New link" which ends the old one; note;
  switch off; tick materials; delete) and **Materials** (upload a file or add a link, give it to all students or tick
  students; delete removes the stored file too).
- Verified: rolled-back SQL test (a page sees its own and all-students items only; another student's file refused;
  switched-off and unknown links return nothing); anon refused on the tables, functions and bucket; through the
  local /admin (user's existing session): created page and link, uploaded a PDF, the student page listed both, the
  download returned the file intact, switching the link off showed "Link not found", deleting removed rows and the
  stored file. Test data deleted. Security advisor: nothing new. Not verified: a real phone, large files, the
  WhatsApp button.
- Later, if traffic grows: email codes or a People check could be added on top of `student_pages`.

## 2026-11-03: Bookings numbers removed, learners link

- User's request: removed the 01–07 card numbers and the 01–03 numbers in the how-booking-works strip (nothing else
  changed; a centre-everything version was tried and dropped at the user's request). Added a "For learners" panel
  under "Not sure what you need?" linking to `learn.html`; opened without a private link, that page now explains
  where the link is and offers "Ask Kimina for your link" (Contact form, education topic).
- Verified: build and check pass; desktop render of the cards and both panels. Not verified: phone render of the
  new panel (same styles as the existing contact panel).

## 2026-11-03: Day timeline next to the free times

- User's request: "a simple visual with when I'm busy" by the Time step. Migration `202611030003_booking_day.sql`
  (applied) adds `public.booking_day(date)` (anon may call it): the day's open hours, the earliest bookable moment
  (minimum notice) and busy periods from bookings, blocks and Google Calendar busy times, merged (`range_agg`) and
  clipped to the open hours, with no titles or details. Null for closed, past and out-of-window days.
- `book.js` fetches it when a day is chosen (cached; cleared after a booking or a "taken" reply) and draws a bar:
  black = busy, hatched = too soon, outlined = the chosen session, with hour marks, a legend and a plain-words
  `aria-label`. Styles in `book.css` (`.day-line…`).
- Verified: rolled-back SQL test (overlapping blocks merged, a block past closing clipped); real data shows the
  11:00–13:00 Google busy time on 4 Nov in black with those hours missing from the buttons; desktop and 375 px.
- Note: this does publish when Kimina is busy (not what or why), at the user's request.
- 2026-11-03: minimum notice changed from 12 to 6 hours (user's request), in `booking_settings.min_notice_hours`
  (also editable in /admin → Calendar → Hours & settings). No page text mentions the number.

## 2026-11-03: Extra calendars that count as busy

- User's report: real busy times were missing because they live in other Google calendars. Migration
  `202611030004_extra_busy_calendars.sql` (applied) adds `booking_settings.busy_calendar_ids` (up to 20) and changes
  `set_calendar_busy()`: a non-null list always replaces the busy copy (with any problem recorded as the error);
  null only records the error, so a total failure keeps the last good copy.
- `_shared/google.ts`: `busyAcross(ids, from, to)` asks freeBusy for all calendars in one request and returns the
  merged busy list plus one problem line per unreadable calendar (`busyBetween` removed). `worker` and `booking`
  (live check before saving) use the main calendar plus the extras; bookings are still written only to
  `google_calendar_id`. /admin → Calendar → Hours & settings has "Other calendars that count as busy" (one ID per
  line) with a hint on finding IDs and sharing them ("See only free/busy" is enough).
- Verified: worker with no extras reads 9 busy periods; with a made-up extra ID it kept the 9, reported
  "… is not shared with the booking system" in the health panel's error, and the error cleared once removed.
  Not verified: a real second calendar (the user adds their IDs and shares them).
- Calendars that are only subscribed by URL (iCal links) or live outside Google can't be checked this way.

## 2026-11-06: Alien orrery on the landing page

- User's request: "the green and white and red version" of the Alien Orrery (`~/Documents/alien-orrery`) on the landing
  page, with systems randomising automatically. I took that to be the deep green and red look of chart 108 and put it on
  the site's pure white instead of pale pink: paper `#ffffff`, ink `#17463f`, ink2 `#7a9272`, accent `#b81f24`.
- `orrery.js` is generated once from the orrery's `index.html` and then lives here on its own: later changes must be made
  in both copies. Differences: one palette, no caption or buttons, no URL hash (the page uses `#about`), no page-wide CSS
  variables, suns kept right or top and clear of the navigation, home view not used. It draws on `.orrery-canvas`; the
  landing page no longer has `.ambient-canvas`, so `landing.js` draws nothing there (the Lissajous code is simply unused).
- Behaviour: a random system per visit, a 6 s dissolve to a new one every 120-180 s (only while resting on the chart), the
  random zoom from home world to supercluster. Nothing is drawn while the intro is scrolled away or the tab is hidden.
  `LITE` devices (4 cores or fewer, or 4 GB or less) get charts with no zoom; reduced-motion and Save-Data get one still.
  Test with `?seed=42`, `?still=1`, `?t=30`, `?z=2`.
- `landing.css`: `.orrery-canvas` uses `100lvh` so a phone's address bar doesn't trigger rebuilds; `.home .bio` is solid
  white; small home-page labels have white backings for legibility. `package.json` check and `eleventy.config.js` include
  `orrery.js`. Adds 92 KB (about 27 KB compressed).
- Verified: `npm run build` and `npm run check` pass; desktop and 390 px stills across several systems, with no horizontal
  scroll at 1440 px. In real Chrome at 1440x900 with shortened timers: the animation runs, systems change on their own
  (dissolve hides a stall of 0.3-0.4 s, up to about 0.6 s when LITE was forced), 0 frames while scrolled away, 120 frames
  a second after returning, no page errors, a median frame gap of 8.3 ms. Reduced motion with Chrome's own flag: one
  identical still at 3 s and 12 s.
- Not verified: a real phone (LITE memory and speed are the main risk), a real Save-Data connection, normal-speed swap
  timing watched by eye, Safari. **Not committed or pushed**: waiting for the user's go-ahead after the local preview.
  Unrelated untracked `Five Beats - SEMA.pdf` and `lesson-10-mix-missions.html` were left alone.
- Same day, user's requests: everything slowed ("20-30 secs"): journeys and pauses 20-30 s, and `PACE` 0.43 runs orbits, ships
  and suns at under half the full orrery's speed. Lanes to quick worlds (orbit under 90 s) end at a fixed port on the orbit,
  and ships are timed to meet the world there (`syncShips`), because tied lanes swung wildly. Radio and FTL comms added
  (`makeComms`, `drawComms`): radio from living worlds and home out to neighbourhood scale, FTL flashes at every scale.
  Verified: 60 systems with no lane still tied to a quick world and a 0 px miss between ships and worlds at ports (measured
  on the full orrery, same code); site test with shortened timers in real Chrome, full and LITE, no page errors; build and check
  pass. Not verified: a real phone (the user is testing after this push), Safari on iPhone. Pushed to `main` at the user's
  request. This supersedes "not committed or pushed" above.
- Caching: kimina.co.ke's `landing.css` is served with `max-age=14400` (4 hours), so the first push showed returning visitors the old
  stylesheet with an unpositioned canvas, which broke the page. Fixed with `?v=orrery1` on the home page's `landing.css` and `orrery.js`
  (raise it when either changes) and by `orrery.js` positioning its own canvas. Any other CSS change on this site has the same delay.

## 2026-11-06: Tech section and Orrery download

- User's request: a new section for tech work, listing the Santuri websites, Push 2 × Traktor, Daisy's site, ZAHABU's site and the orrery
  (the user confirmed Daisy and ZAHABU are happy to be listed), plus the Orrery as a download with a public MIT GitHub repo and an unsigned app.
  The user didn't choose a name or position, so I picked "Tech", after Downloads; easy to change.
- `site/tech.njk` is hand-written (not a CMS collection) and reuses the Works list classes, so `landing.css` is unchanged. `site/content/downloads/orrery.md`
  links to the release at github.com/Kimina-Santuri/alien-orrery. "Tech" added to `nav.njk` and the five static pages with a menu. Descriptions come
  only from each project's own AGENTS.md. No dates or claims beyond those.
- `orrery.js` now has the Mac app's world types (`makeSurface`, `worldSprite`, copied from the orrery; user's request), with the same system layouts. It still has no living civilisations. `?v=orrery2` on the home page; raise it when the script changes.
- `images/tech/` holds 600 px screenshots of each project, taken from the live sites on 2026-11-06 and checked by eye. Retake them when a site changes a lot.

## 2026-11-06: One universe across all the pages

- User's request: pages felt disconnected; an interconnected background on all pages, different worlds and routes between them, the same random stories (transcendence, destruction etc.), white background, black text, monochrome.
- `orrery.js` is now **generated**: `python3 ~/Documents/alien-orrery/tools/make_site_orrery.py` builds it from the orrery's `index.html` plus `tools/site_layer.js`. Don't edit `orrery.js` by hand (this replaces "lives here on its own" in the 2026-11-06 entry above). Raise `?v=universe1` on the `orrery.js`, `landing.css` and `bookings.css` tags when they change.
- Each page is a world in one system, chosen per visit. Home is the full chart with the pages labelled, and keeps the random zoom on capable devices. Other pages use "scene" mode: their own grain world large in the corner, the other pages as small labelled worlds, routes with ships, gates, signals, sun in the top strip, canvas at 40% opacity. Pointing at a menu item lights its route. Arriving from another page, a ship flies in along the route from that page's world.
- The universe (seed, founding date, last page) is in `localStorage` (`kimina.universe`) and lapses after 6 hours idle. A minute of the visitor's time is a day of theirs. Stories are planned from the seed (war 55%, transcendence 25%, self-destruction 20%), the first 1.5 to 4 days in. About a minute after an ending, a new civilisation starts.
- Words stay readable through a soft white cloud behind `main p` and a white halo on other text (`landing.css`, `bookings.css`). The alien script panel is on Home only, at 820 px and wider, because it collided with page content elsewhere. Reduced motion and Save-Data get one still frame.
- `.ambient-canvas` and `#topography` are gone from the pages; the wave code in `landing.js` and `bookings.js` is unused but left in place (guarded). Lessons, manuals and `/admin` keep their own look on purpose: printable workbooks and tools.
- Choices the user didn't specify: red stays on form error messages only, so errors still stand out; photos keep their colour. The Tech page's orrery line now says "the universe behind every page of this site".
- Verified: build and `npm run check`; no console errors on 12 pages in Chrome; desktop and 390 px renders checked by eye for Home and Works; war, transcendence and self-destruction rendered on Contact; arrival ship rendered; real-time run in WebKit at 2x (1280x800): Works and Home ready in about 0.45 to 1.2 s, typical frame 17 ms, 95th percentile 18 to 20 ms, worst single frame 113 to 262 ms; a real-time ending followed by a new civilisation, saved in storage. Fixed in testing: the loop could start before the system was built (Home only).
- Size: `orrery.js` is 220 KB, about 65 KB compressed (up from about 27 KB), cached after the first page.
- Not verified: a real phone or budget Android (the LITE path wasn't timed), iPhone Safari, the hover route highlight, and the home journey's page labels while zooming (they show only at rest). One WebKit snapshot of Works appeared scrolled down although nothing in the site's scripts scrolls and `scrollY` read 0 in timing runs; not reproduced.
- Pushed at the user's request after they saw it locally ("it looks amazing").

## 2026-11-06: Better Tech images

- User's request: a better image or the new logo for the orrery, and better images for the other Tech entries. `images/tech/` is now 720x960 (`?v=2` in `site/tech.njk`; raise it when replacing them). Orrery: first the black hole app icon on black, then at the user's request a high-res capture of the engine (seed 314, carbon palette, `?still=1&wallpaper=1`, 800x1067 at 2x) in two sizes, 720 and 1500 px wide, chosen by `srcset`. Grain compresses badly: 720 px is about 204 KB (`-q:v 10`), 1500 px about 704 KB (`-q:v 8`). Push 2: only the four pad decks from `cheatsheet.svg` (the full sheet in the push2-traktor repo still says "screen not used"). Bookings, Learning and ZAHABU: live sites at 600x800, taken 2026-11-06. Daisy: live site at 960x1280, cropped; its slides move, so check the frame when retaking. Each file is about 75 to 115 KB.
- `height="800"` on the Tech `<img>` forced a 300x800 box and cut the middle out of every image, so it's removed there and they now show at 3:4. The Works page has the same pattern and was left as it is: its photos looked fine and the user likes that page.
- Portrait sizes: 820x1180, 1024x1366 and a real WebKit resize paint correctly. Headless Chrome screenshots at 1440x2000 and taller look grey, but the canvas holds the right pixels (mean brightness 237, no errors); treated as a capture quirk, not checked on a real tall screen.

## 2026-11-06: Deploy problem to watch

After the push of 3f856da the live site served the repo's root files, not the built `_site`: `tech.html` returned 404 and `works.html` had the old canvas, although "Build and deploy portfolio" succeeded. The Pages API reports `build_type: legacy`, source `main` `/`, alongside the Actions deploy in `deploy.yml`. Running that workflow again by hand (`gh workflow run deploy.yml`) restored the right site within a minute. Likely cause, not proven: the two publishers overwrite each other, whichever finishes last winning. Likely lasting fix, needing the user's yes because it changes the repo's settings: Pages source to GitHub Actions (Settings → Pages). Fixed later the same day: see "Lessons section and Pages source" below.

## 2026-11-06: Lessons section and Pages source

- User's request: a section for lesson plans and assignments, and yes to the Pages fix. `site/lessons.njk` (`lessons.html`) is hand-written like Tech and lists the three existing learner workbooks, each with a page image (`images/lessons/`, 720x960 from the real page in light mode), its programme, and workbook and PDF links. "Lessons" sits after Tech in `nav.njk` and the static menus, and has its own world in the universe (`site_layer.js`, at least 10 worlds; `?v=universe2`). To add a lesson: add its folder under `lessons/` and one entry in `site/lessons.njk`.
- Left out on purpose: lesson plans and facilitator guides (the Business of DJing plan is the user's Google Doc, the Santuri DNA guide a private claude.ai doc) because they may not be meant for learners; the user chose workbooks only for now. The untracked `lesson-10-mix-missions.html` and `Five Beats - SEMA.pdf` were deleted from the laptop at the user's request; they were never committed, so no copy is in git.
- Pages source changed from "Deploy from a branch" (main, root) to GitHub Actions through the API (`build_type: workflow`), so only `deploy.yml` publishes.
- One deploy (run 42291213810, a notes-only commit) failed with "Timeout reached" while GitHub Pages was syncing files; the next push deployed normally. If a deploy times out, re-run `deploy.yml`.

## 2026-11-07: Live Tech thumbnail and the Orrery page

- User's request: instead of a screen grab, a very small and light live render as the Orrery's Tech thumbnail, plus a dedicated page. Mid-way they said clicks stay with the desktop app and the website gets "just sliders for now", which I read as: no clicking on the universe here, only sliders.
- `orrery.js` is now `bootOrrery(OPTS)`, run once for the page and once for each `.orrery-mini` canvas. The thumbnail reuses the script, so it adds no download: it paints only when scrolled into view, runs at about 15 fps, rests out of view, and is one still frame on devices with 4 cores or less, or 4 GB or less, with reduced motion or Save-Data. `images/tech/alien-orrery*.jpg` removed.
- `site/orrery.njk` (`orrery.html`, reached from Tech, not in the menu) shows the visitor's own universe at full strength with four sliders: Orbit speed, History (keeps today's date, changes only the pace), Scale (system to supercluster) and Dust (repaints on release). It doesn't save to the universe or count as a page visited. `.orrery-canvas` stays `pointer-events:none`. The explore code is stripped from the site build (`/*SITE-SKIP*/` markers). Raise `?v=universe4` when these change.
- Verified: build and check; no console errors on 7 pages in Chrome; real-time Chrome run: Scale to 3 and back to 0, History at 10x gave 5.02 days in 30 s with no jump, Dust repainted, values shown correctly; WebKit at 390 px width laid out correctly, with Scale reaching 2. Not verified: a real phone or budget Android, iPhone Safari, frame timing with thumbnail and page together, and dragging a slider by hand (tests set values by script).


## 2026-11-07: Background regenerated from Orrery 0.6.0 (not pushed)

- User's request: "Lets do the website next", after I offered to regenerate the site's background. `orrery.js` regenerated with `alien-orrery/tools/make_site_orrery.py`; 233 KB, about 70 KB compressed. `?v=universe5` on all pages, including the static `index`, `about`, `contact`, `bookings`, `learn` and `404`.
- What visitors get: comets that fly in and throw grain; round wreckage grain after a civilisation destroys itself. Left out on purpose: the stipple dissolve, the star-taking story and the camera following events (`crumbles` is false here; the site's worlds are its pages, so a dissolve would need its own decision). Private setups aren't in this file; only the generic, unused `window.ORRERY_LOCAL` check is.
- Verified: build and `npm run check`; no console errors on 8 pages in Chrome; forced comets and a forced self-destruction on Contact (seed 42) with no errors, wreckage seen in a screenshot.
- Not verified: the comet itself in a frame (the stills caught war tracers, not clearly the comet); a real phone, budget Android or iPhone Safari.

## 2026-11-07: Stipple dissolve on the site

- User's request: push the regenerated background (601bb87) and add the stipple dissolve. `crumbles` is now on for the page and off for the thumbnail. Worlds dissolve into black and grey grain behind the text: dismantled worlds towards the sun, destroyed worlds in a blast, and a new story where the sun is taken apart and the page worlds drift off one by one.
- The worlds come back: the site already starts a fresh universe a minute after a civilisation ends, and now waits for the last grain first (at most three days of theirs, three minutes of ours). Grain counts: this page's world 6,000, or 1,800 on low-power devices; other worlds up to 900, or 400. Reduced motion and frozen devices skip it.
- `orrery.js` is 249 KB, about 74 KB compressed (was about 70). `?v=universe6`.
- Verified: build and check; real-time Chrome with forced stories: destroy on Contact and Home, sun on Tech, ascend on About, no page errors, frames viewed and text stayed readable; 390 px at 4x CPU slowdown on this M1 Pro, no errors, rAF gaps steady (p95 9 ms, but that doesn't measure GPU work, so it says little about real phones).
- Not verified: a real phone or budget Android (the main risk; the LITE counts haven't been timed), iPhone Safari, the sun dissolve on Home, the comet in flight in a frame.

## 2026-11-07: Moov Sunday Service photos

- User's request: add the JPEGs on the Desktop to the Moov Sunday Service performance. I took these to be the six `ov-*-edit.jpeg` files added that day; all six show the event. Web copies in `images/uploads/moov-sunday-service/` at 1600 px on the long side, quality 74, sRGB, camera data removed: 1.9 MB in total, from about 75 MB. Originals left on the Desktop. Gallery added to `site/content/performances/moov-sunday-service.md`, poster stays the lead image.
- Alt text describes what's visible and doesn't name anyone; no captions. Credit "Photography: Thiga" at the user's request, who asked that no one else be mentioned.
- `project.njk` now hides the Details link when `external_label` is empty: Moov's entry has an Instagram `external_url` with no label, which showed as a lone arrow once the section appeared. Its URL stays in the entry, unshown.
- Verified: build and check; desktop and 390 px renders viewed, no horizontal scroll, no page errors. Pushed at the user's request.

## 2026-11-07: Music section (local only, samples)

- User's request: a dedicated music section with a new way to display it. "Mixes" means song mixdown and mastering for artists, not DJ mixes (the user corrected this mid-build). They chose generated sleeves over a music orrery and a single long tape, audio both hosted and linked, and a build with placeholders first.
- `site/music.njk` (`music.html`), `music.js`, `music.css`, entries in `site/content/music/` (tag `music`, `permalink: false`, `layout: false`; everything shows on the one page). Fields: `title`, `artist`, `kind` (`engineering` or `project`), `role`, `date`, `duration`, `summary`, `sound`, `audio`, `embed`, `link`, `link_label`, `tracks` (`title`, `time`, and either `src` or `seconds`). Not in the CMS yet. "Music" follows Works in the menu, and has its own world (`site_layer.js`, at least 11 worlds; `?v=universe7`).
- Sleeves: `tools/music_sound.py <file>` measures loudness and brightness over 96 moments and prints `sound` and `duration`; without it a sleeve is drawn from its slug. Five stipple styles chosen by seed. Crate: `music.js` leafs through with buttons, arrow keys, sideways drag or wheel; click turns over; one player carries on while leafing; stops for the drone (`kimina:audio-start`) and stops it. Without JS, a plain list; reduced motion, a list with art. Embeds load only when pressed.
- **Samples:** `site/content/music/sample-*.md` and `downloads/music-samples/` are fake and listed in `.git/info/exclude`, so `git add` can't take them. Delete them when real entries arrive.
- Verified: build and check; real-time Chrome at 1280 and 390 px with a server that supports byte ranges (Python's `http.server` doesn't, so seeking fails there): leaf, turn over, play, change song, first press and later jumps to a position land correctly, playback carries on while leafing, stops for another player, filters, no page errors, no horizontal scroll.
- Not verified: dragging and wheel by hand, arrow keys, `embed` (no real link yet), iPhone Safari, a real phone, lock-screen controls, real music in `music_sound.py`. **Nothing committed or pushed.** The engine repo's `tools/` change for the extra world is also uncommitted. While this is uncommitted the Mac CMS will refuse to publish; /admin is unaffected.

## 2026-11-07: Music crate became cards (local only, samples)

- User's request after seeing the crate: "cards in the same design keeping the filter and the spin to reveal links". This replaces the crate described in the entry above: no stack, leafing, arrows, drag or wheel. The sleeve art, entry fields and player are unchanged.
- A grid of square cards (`auto-fill`, at least 270 px). Click a card and it spins over on the spot to show details, links, player and tracks; only one is turned at a time; Escape or Turn back returns it. The turned card goes in the URL (`music.html#slug`), and a link with that hash opens it turned. Filters show a count, and now also work with reduced motion, which gets the same cards with an instant turn. Without JavaScript it's a plain list and the filters are hidden.
- Added without being asked: a small ↻ on each card so people can tell it turns, a slight tilt on hover, and art drawn only as cards near the screen. The player sticks to the bottom of the screen, above the drone's bar and the phone menu (`clearBars`, measured when playing starts and on resize). Dots have a minimum size because they were faint on non-Retina screens. `?v=5` on `music.css` and `music.js`.
- Verified: build and check; real-time Chrome at 1280 (1x and 2x) and 390 px: turn over, play, playback carries on while another card turns and through filters, Escape, all three filters, hash link, reduced motion, no page errors, no horizontal scroll, player clear of both bars; screenshots viewed.
- Not verified: a real phone or budget Android (painting several cards is the risk), iPhone Safari, a long track list scrolling inside a card, `embed`, keyboard Tab by hand, opening the drone's panel while the player shows (it would cover the player until closed), real music. **Nothing committed or pushed.**

## 2026-11-08: KIMINA PLUGINS, Kilele and Kevin Kinembe added (local only)

- User's request, after a check of every project against the site: add KIMINA PLUGINS and Kilele to Tech and the Kevin Kinembe album to Music; leave out Kimina REC, data-moshing, dj-tools, Tsuzuri and PicoProjects (personal).
- `site/tech.njk`: KIMINA PLUGINS after the Orrery (links to `downloads.html`) and Kilele after Push 2 × Traktor (links to github.com/Kimina-Santuri/kilele, made public with an MIT licence the same day at the user's request). Text comes only from the download entry, the plugins' AGENTS.md and Kilele's README.
- Images, 720x960 like the others: `images/tech/kimina-plugins.jpg` is the HALO standalone editor (dummy audio backend, window-only capture); `images/tech/kilele.jpg` is Kilele's Notes tab opened with `--open notes` and a made-up notes folder (`KILELE_NOTES`), window-only, so no real notes, music or calendar show. Only the Alerts and Shelf counts are real.
- `site/content/music/kevin-kinembe-album.md`: "Album" by Kevin Kinembe, Mixing and mastering (the user's choice of credit), the five songs with lengths from the latest masters in `~/Desktop/Kevin Kinembe/My Masters`. **No audio** (the user's choice until release). The sleeve's `sound` is measured from the Pushing master with `tools/music_sound.py`. Song names follow the user's sessions; the other engineers' masters spell them "Vurungu" and "Asking Yourself". The album's real title isn't known; change "Album" when it is.
- Verified: build and check; Tech at 1280 px; Music and Tech at a real 390 px phone viewport (puppeteer, mobile): no horizontal scroll, no page errors, the Kevin card turns over to its track list.
- Not verified: a real phone. The Tech entries were pushed on their own at the user's request (a clean copy of the live site plus these files built and passed check). The Kevin card is still local: it needs the Music page, which has sample entries.

## 2026-11-08: Music page live

- User's request: publish the Music page (album name still unknown, so the card stays "Album"). Published with only the Kevin Kinembe card; the sample entries and `downloads/music-samples/` stay on this Mac, kept out by `.git/info/exclude`. The "My projects" filter is empty until a project is added.
- Pushed with it: the Music menu link on every page, the Music world in the background (`orrery.js`, `?v=universe7`), `music.css`, `music.js`, `site/music.njk`, `tools/music_sound.py`.
- Verified first in a clean copy of the live site plus these changes, without the samples: build and check pass; no "sample" text in `music.html`; 1280 px and a 390 px phone viewport, no horizontal scroll, no page errors.
- Still uncommitted in the engine repo: the `alien-orrery/tools/` change that adds the Music world. `orrery.js` here already includes it, but regenerating from a clean copy of the engine would drop it until that's committed.

## 2026-11-08: Bandcamp releases on the Music page

- User's request: everything from kimina.bandcamp.com as Music cards with the album art, track titles and a Bandcamp link. 15 entries, `site/content/music/bandcamp-<bandcamp slug>.md`: 8 releases (with tracks and times) and 7 singles, read from each page's JSON-LD on 2026-11-08. Covers in `images/music/<slug>.jpg` (640 px, or 560 px at lower quality for the busiest; 864 KB for all 15, lazy-loaded).
- New optional field `image`: the card shows the cover instead of a drawn sleeve (`music.njk`; `paint()` in `music.js` skips cards with no canvas; `?v=6`). The intro now says sleeves are drawn only where there's no cover.
- Choices the user didn't specify: Chini Ya Jua (Chevy Kev ft. Luka; "Produced, Mixed & Mastered by Kimina") is under Mixing & Mastering with that role; the rest are "My projects". Roles: Release, Single, Remix (Mad Man, Never Really Get There), Collaboration (Kitu Iko, NASA). Summaries are the first sentence or two of the user's own Bandcamp text, with Mad Man and Never Really Get There reworded briefly. Titles of collaborations are split into title and artist.
- To add a new Bandcamp release: copy one of these files, change the fields and add its cover to `images/music/`.
- Verified: clean copy of the live site plus these changes built and passed check; 1280 px and 390 px phone viewport, all 15 covers loaded, no horizontal scroll, no page errors; clicking a card and a `#bandcamp-…` link both turn it, Bandcamp button points to the right page. Not verified: a real phone.

## 2026-11-08: EIE Pro for Mac on Downloads

- User's request: add the EIE Pro driver release to Downloads. `site/content/downloads/eie-pro-mac.md`: "EIE PRO FOR
  MAC", kind Audio Driver, Download → github.com/Kimina-Santuri/eie-pro-mac/releases/latest (so new versions need no
  site change), How to install → the repo README's "Download and install" section. Downloads only (a utility, not in
  Works). Summary from the project's README and release notes; unsigned-installer line worded like the Orrery entry.
- Verified: build and check pass; headless Chrome at 1280 px (entry first, both buttons, links correct). The 390 px
  shot was a desktop window (Chrome's minimum width clips every entry), so not a real phone check.

## 2026-11-11: Background regenerated from Orrery 0.7.0
- User's request: rework the website's version after the Orrery's power and stall fixes. `orrery.js` regenerated with `alien-orrery/tools/make_site_orrery.py` (engine at 8a61978); 259 KB, about 78 KB compressed. `?v=universe8` on all pages (the static `index`, `about`, `contact`, `bookings`, `learn`, `404` and `site/_layouts/base.njk`).
- What visitors get: the loop sleeps between frames instead of being called at the display's rate and skipping (same frame rates as before: 30 at rest, 60 moving, 15 for the Tech thumbnail); the home page's chronicle panel is painted once and stamped; zoom levels on the home page and the sliders page paint in the background a step at a time instead of freezing.
- Verified: `npm run build` and `npm run check` pass; in headless Brave (served from `_site`) the home, Orrery sliders, Tech (with its live thumbnail) and Music pages animated for 12 s each with no page errors.
- Not verified: a real phone, Safari/iPhone, and the sliders moved by hand.

## 2026-11-26: Zahabu Sundowner 2026 published

- The user added "Zahabu Sundowner 2026" in /admin (d2d98c1, 099ceaa, 01b56d0) and it stayed "Draft": Published was unticked. That checkbox starts unticked for new entries, and Save and publish saves the entry exactly as the form shows it.
- Set `published: true` in `site/content/performances/zahabu-sundowner-2026.md` (774e38b, pushed). Build and check pass. Deploy succeeded. Live: kimina.co.ke/zahabu-sundowner-2026.html returns 200 and the entry is on performances.html.
- Not changed: the default stays unticked. The gallery image has no alt text yet.

## 2026-11-26: Performances posters uncropped

- User's request: posters on the Performances list were all cropped. `.performance-item__image` forced a square (`aspect-ratio:1; object-fit:cover`), but the posters are portrait (4:5, 3:4, 9:16). It now shows the whole image (`height:auto`). On phones the poster is limited to 78% of the screen height, so the 9:16 Moov poster isn't one very long image. Detail pages already showed the whole poster.
- 5b4ddd9 pushed. Build and check pass. Deploy succeeded. The live landing.css has the change.
- Checked by the user on the live site the same day: "perfect". (Headless Brave hung on this page and there is no Chrome on this Mac, so I took no screenshot.)

## 2026-11-27: KATA page

- User's request: a page about KATA (KIMINA PLUGINS' loop slicer, 1.0.0); the user will provide the Google Drive link.
- `site/kata.njk` → `kata.html` (under Tech, `kata.css?v=1`, social image `images/kata/kata-light.jpg`): hero with the screenshot, What it does (10 points), Install on a Mac (the README's xattr steps), Feedback (→ contact.html#enquiry, where the plugin's Feedback button points). Text comes only from the plugin's manual and READMEs.
- **Download button:** front matter `download_url: ""` shows "Download coming soon". When the Drive link arrives: set `download_url` in `site/kata.njk`, and in `site/content/downloads/kata.md` set `external_url` and `published: true` (it's also in Works as an instrument, which is why it stays unpublished until then).
- `manuals/kata.html` from `cargo run -p kimina_kata --example manual` in KIMINA PLUGINS (generated; don't hand-edit). Not added to `manuals/index.html` (that index is generated by `tools/manuals`, which doesn't know KATA yet).
- Images: `images/kata/kata-light.jpg` (1600×954) and `images/tech/kata.jpg` (720×960) are the standalone KATA window, window-only capture, light theme, loaded with a drum loop synthesised for the shot (no third-party sample or video). A temporary preload hook was used and removed; prefs restored.
- Verified: build and check pass; headless Brave at 1280 px and at a real 390 px viewport (iframe; scrollWidth = 390, no horizontal scroll). Not verified: a real phone.
- Same day: the user supplied the Drive folder (https://drive.google.com/drive/folders/1xY74TMH165bzrz_JMNdISZcVzdIG4HfF, "Kata Plugin", link-shared). Both zips in it match the local `dist/` files byte for byte. `download_url` set in `site/kata.njk`; `site/content/downloads/kata.md` published with that link (Downloads, and Works as an instrument). Build and check pass; pushed.
- Same day, user's request: manual wording fixed in KATA (`meta.rs`: "on the map" → a star in the constellation or a slice on the waveform; "above the slice map" → "next to the waveform"). `manuals/kata.html` regenerated and pushed. The zips were rebuilt (still 1.0.0); the user re-uploads them to the same Drive folder.

### 2026-11-28: KATA 2.0
kata.html updated for KATA 2.0 (Mac only; Windows stays on 1.0 in the same Drive folder): four "New in 2.0" items,
new hero screenshot `images/kata/kata-light.jpg` (2.0, light theme, synthetic drum loop, 1600×909, `?v=2`),
Downloads summary and Tech card text, `manuals/kata.html` regenerated from the 2.0 plugin. Drive checked before
pushing: KATA-2.0.0-macOS.zip present at the built size.

## 2026-11-30: Kipimo on Tech and Downloads
- User's request: make a GitHub repo for Kipimo (own meter bar for Ableton Live) and add it to the website. Repo
  github.com/Kimina-Santuri/kipimo (public, MIT, like Kilele), release v1.0.0 with Kipimo.zip (Apple Silicon, unsigned).
- `site/tech.njk`: Kipimo card after KATA, "View on GitHub". `site/content/downloads/kipimo.md`: "KIPIMO", kind Mac
  App, Download → releases/latest (new versions need no site change), How to install → the README section. Downloads
  only, not in Works (a tool, like EIE Pro). Text from Kipimo's README.
- `images/tech/kipimo.jpg` (720×960, 106 KB, `?v=1`): four meters stacked (loudness, waveform with bar numbers and
  locators, spectrum with two resonances, stereo), from a window-only capture of a silent test run (synthetic loop,
  fake helper messages with locator names Build/Drop/Vocal in), so none of the user's music or sets show.
- Verified: build and check pass; headless Brave (puppeteer-core in a temp folder) at 1280 px (Tech, Downloads) and a
  390 px mobile viewport (Tech): no page errors, scrollWidth = viewport. Not verified: a real phone.

## 2026-11-30: Ngome on Tech, Kilele card updated
- User's request: add Ngome (own Mac "HQ" app, private repo) and Kilele to the site. User's choices: Ngome as a showcase
  with no download ("In development · not available yet"), screenshot of the Overview with demo data.
- `site/ngome.njk` → `ngome.html` (under Tech, reuses `kata.css` classes): hero, What it does (9 points), Status with a
  Contact link (`?topic=collaboration`). Tech card "Ngome" before Kilele → ngome.html. Kilele card text now mentions
  notifications and the Ngome link (Kilele 0.4.0 released the same day).
- Images: `images/ngome/ngome-overview.jpg` (1180×760) and `images/tech/ngome.jpg` (570×760 crop, 3:4 like the others,
  native size; this display is 1x). Both from a test copy of Ngome run with `CFFIXED_USER_HOME` pointing at a made-up
  home (invented Live sets, notebook, code projects) and `--requests-demo`, dark theme: nothing real shows.
- Verified: build and check pass; ngome.html rendered at 390 px in WebKit (served over HTTP, animations off for the
  snapshot). Not verified: desktop render, a real phone.

## 2026-11-30: Tech sorted by release date
- User's request: Tech projects by release date, not the hand order. Each card has `released` (first public release, else the repo's creation date as the nearest record of a site's launch; Ngome = the day its page went up) and the loop sorts newest first (`sort(true, false, 'released')`, ties keep source order). New cards just need a `released` date.

## 2026-12-16: KIMINA PLUGINS 0.4.0, Swahili names (pushed)
- User's request: rename the plugins in Swahili. Changed here: the Downloads summary, the Tech card (text, alt, image `?v=3`) and
  `manuals/` (regenerated; the old pages such as `halo.html` now forward to the new ones, so old links keep working).
- `images/tech/kimina-plugins.jpg`: UKUMBI in the new design, drawn by the plugin's own off-screen renderer (no window capture).
- The user put both 0.4.0 zips in the Drive folder first; names and byte sizes checked against `dist/` from the public link before pushing.
- SIGNAL FORMS (the Max for Live devices BLOOM, DUST, FRACTURE, LOOM, TIDE) keep their names.

## 2026-12-16: every download on GitHub (user's request)
- KIMINA PLUGINS, KATA and SIGNAL FORMS moved from Google Drive to releases in three new public repos: `Kimina-Santuri/kimina-plugins`
  (v0.4.0), `kata` (v2.3.0), `signal-forms` (v1.0). The repos hold only a README, the GPL licence and
  a picture (not SIGNAL FORMS); the source is `Source.zip` on each plugin release. The Drive folders stay up for links already shared.
- Release files have fixed names without a version, so `releases/latest/download/<name>` always gives the newest and the site needs
  no link change for a new version.
- Download entries may set `files:` (a list of `label` + `url`); each becomes a direct button before the GitHub one. It isn't in the CMS
  forms, but both CMSs keep it when an entry is saved. Works still links to `external_url` (the repo).
- `kata.html`: 2.3.0, Mac installer steps, Windows 2.3 without video; `manuals/kata.html` is now the 2.3 manual.
- 2026-12-17: Push 2 × Traktor got a release (`v1.0.0`, `Push2-Traktor.zip`) and a Mac button the same way.

## 2026-12-17: PUNJE added (plugin pack 0.5.0)

- Downloads summary (`site/content/downloads/kimina-plugins.md`) and the Tech card (`site/tech.njk`) now say "eight effects and a
  granular instrument" and name PUNJE / PUNJE LIVE. `manuals/punje.html` and `manuals/index.html` copied from KIMINA PLUGINS
  (generated by `tools/manuals`; don't hand-edit). Buttons already follow GitHub's latest release (v0.5.0).
- `node_modules` had been binned (2026-12-09); `npm ci` reinstalled it. Build and check pass (46 pages). 638751f pushed;
  deploy run 50062473095 succeeded; live manuals/punje.html, manuals index, downloads.html and tech.html mention PUNJE.
- Same day (user's request): `images/tech/kimina-plugins.jpg` is now PUNJE in light and dark (`?v=4`, new alt text), drawn by the
  plugin's own off-screen renderer (test `punje-showcase` in KIMINA PLUGINS: starter tone, a full cloud of grains, five lines), composed
  at 720×960 like the UKUMBI one. 910b13e pushed, deploy succeeded, live image matches byte for byte.
- 2026-12-18 (user's request): the card image is now close-ups instead of the whole window (`?v=5`, new alt): the grain part of the
  waveform (x 40–1000, y 222–527 of the 2× render) in light and dark, and the upper constellation (LFOs to Follow → Position…Level)
  light and dark side by side. 253a010 pushed, deploy succeeded, live image matches.

## 2026-12-18: plugins 0.6.0 with MALIZA (13280e5)

- User: "update the website for MALIZA with the manual". Downloads summary and the Tech card text now list MALIZA ("one knob to
  finish a mix"); `manuals/maliza.html` and the regenerated `manuals/index.html` copied from the plugins workspace (generator
  intro now says "…a granular instrument and a mix-bus finisher"; MALIZA's manual got a paragraph on its black-hole display).
  The Tech picture is still the PUNJE close-ups. Build + check passed (47 pages); deployed; live pages checked with curl.

## 2026-12-18: housekeeping (b92f0be)

- User: "shrink the images, remove unused photos, the updates and check for inconsistencies, duplicates or things in the wrong
  place", then "make the about page items centered", then "make the landing page orrery a bit faded… like 50%".
- Photos: every tracked JPEG/PNG over 350 KB or with GPS re-encoded with macOS ImageIO (upright, 1600 px long side, quality 0.7,
  no metadata; mean brightness compared before/after, no black frames; poster text checked by eye): 37 files, 73.6 MB → 16 MB.
  GPS was in 10 photos (SMEM, Bwaku img-4028); none now. Bwaku and Nyokabi PNGs became `.jpg` (entries updated). The two Moov
  photos kept (re-encoding made them bigger). Pages' photo weight: About ~18 → ~3 MB, Kilele 18 → 2.5, SMEM 17 → ~5.5, Bwaku 13 → 0.8.
  GitHub Pages caches images 4 h, so unrenamed photos refresh within 4 h of the push.
  **Future uploads:** /admin resizes to 2400 px but keeps PNGs and phone metadata; shrink big uploads the same way.
- Removed (copies in `~/.Trash/kimina-website-unused-photos-2026-12-18`, and in git history): old service photos (dj-coaching,
  mixing-mastering, songwriting-feedback, studio-consultation, workstation, workstation-web = copy of an About photo, studio =
  copy of an About photo), about.jpg, og-image.jpg, sound-tech(-web).jpg, nk-mist.png (copy), two unused Nyokabi WhatsApp images,
  Bwaku `bwaku-crew-1788281324878.png` (byte copy shown twice) and `bwaku-crew-3` (Instagram screenshot of img-4028). The Nyokabi
  poster no longer repeats as the first gallery photo (it is the lead). `favicon.ico` kept (browsers ask for it).
- Alt text added: Bwaku lead + two gallery photos, the Zahabu "Me!" photo. Music covers keep `alt=""` (title beside them).
- Removed the stale root copies of works, performances, residencies, downloads, kilele-performance and smem-residency `.html`
  (pre-Eleventy leftovers; Eleventy's input is `site/`, Pages deploys `_site`).
- Eleventy 3.1.8, yaml 2.9.1, markdown-it 15.1.0 + `npm audit fix` (semver): `_site` byte-identical before/after; audit 0.
- About: `.about-main` centred like Bookings (`calc(100% - 360px)`, `margin:0 auto`); gallery heading and captions centred; a lone
  photo before a wide one is centred (`:has`). `landing.css?v=universe4b`.
- Home orrery at opacity 0.25 (user: "75% transparent"; first 0.5; other pages 0.4, the sliders page 1): changed in `alien-orrery/tools/site_layer.js` (uncommitted
  there) and regenerated; only that line differs; committed and pushed in alien-orrery. `orrery.js?v=universe8b`.
- Verified: build + check (47 pages); headless Brave at 1440 and 390 px: About column 240/240, all 7 gallery photos load, no
  horizontal scroll, no page errors; home canvas opacity 0.5; live CSS/JS checked after deploy. Not verified: a real phone.
- Left alone: the sample music entries (local only, excluded on purpose).
