---
name: Monthly Meetup Update
description: >-
  This skill should be used when the user asks to "update the meetup",
  "do the monthly update", "schedule the monthly meetup", "archive the
  meetup", "add the next meetup", "update for [month] meetup", "set up
  the new meetup", "prepare next month's meetup", provides speaker
  submission data for an upcoming meetup, provides a meetup.com event
  URL, or asks to pull a speaker's submission from the Google Form /
  CFP responses spreadsheet. Also triggers on newsletter requests:
  "check this month's newsletter", "create the newsletter", "draft the
  newsletter". Runs the full monthly meetup setup: pulling the
  speaker from the CFP sheet, updating the website, drafting the
  Mailchimp newsletter, creating the Drive month folder with the run of
  show and attendance form, creating the Canva promo card, notifying
  the Discord marketing channel, and flagging the event listings that
  stay manual.
---

# Monthly Meetup Update

This skill runs the full monthly setup for the next PyTexas Meetup.
It mirrors the recurring Todoist task "Schedule Monthly Meetup" (every 2nd Wednesday, in the PyTexas project), which is the checklist of record.

## Overview

The Todoist subtasks and how this skill handles each:

1. **Update Meetup Website** - automated here: archive the held meetup, add the speaker to authors, update the homepage, open a PR
2. **Create Canva Card** - attempted via the Canva MCP; flagged with the design's edit link if editing fails
3. **Send Social Media Assets to Kassandra** - handled by posting to the Discord marketing channel webhook, plus the Buffer posts in Step 12
4. **Create Discord Event** - automated via `scripts/create_discord_event.py`
5. **Create Network Event on Meetup** - manual by default: the skill hands Mason a paste block and he creates it in the pro dashboard (see `references/meetup-event.md`)
6. **Create Event on Non-network meetups (MKE)** - MKE Python Meetup is joining the pro network as of November 2026, so the network event should cover it; verify it like the other groups

Beyond the Todoist list, the skill also drafts the month's Mailchimp newsletter and creates the meetup-night materials in Drive: the month folder, the run of show doc, and the attendance and questions forms.

Speaker data always comes from the Google MCP first (Drive for the CFP sheet, Gmail for the booked date).
If Todoist is connected, re-read the subtasks of "Schedule Monthly Meetup" at the start in case the checklist has changed, and follow the live list over the one above.

## Template Policy

Every artifact this skill produces is template-driven.
Use the reference template verbatim and fill only the marked slots; never rewrite, paraphrase, or improvise the template prose.
The outreach email, run of show, attendance form, Canva card, and Kassandra email each have a reference file listed at the bottom.
If Mason changes an artifact's wording, update its template file so the next run produces the new exact version.

## Input Data

Always pull from the Google MCP first.
The other input options are fallbacks for when Drive is unavailable or the user hands over data directly.

### Primary Source: CFP Responses Spreadsheet (Google Drive)

Speaker submissions land in the "PyTexas Meetup CFP (Responses)" Google Sheet.
Search Drive for it by title; there is an older sheet with the same name from 2024, so pick the one with recent timestamps.
Relevant columns: Name, About you (bio), Speaker Photo, Presentation Title, Presentation Description, Estimated Presentation Length, Acked, Comments.

- Acked TRUE means Mason has already contacted the speaker.
- Acked FALSE with a dismissive comment (e.g. "Not enough to go off of") means the submission was passed on; do not book or contact without asking.
- Early rows are form tests from Josh Schneider and Mason; ignore them.
- A speaker may submit more than once; the latest row usually supersedes earlier ones, but confirm which talk they actually gave or will give.

The July lightning talks have their own sheet (e.g. "PyTexas July 2026 Lightning Talks (Responses)") with a Speaker Order tab.

### Fallback A: Meetup.com Event URL (Manual Mode)

When the user hands over a meetup.com event URL instead of pointing at the CFP sheet, run in manual mode.
Use WebFetch to retrieve the event page and extract:

- Event date
- Talk title
- Speaker name
- Talk description (full text)
- Speaker bio, if the page has one
- Speaker headshot URL, if the page has one

Present the extracted data to the user and wait for confirmation before touching any files.
If a required field is missing from the page (bio and headshot are the usual gaps), ask the user to supply it before continuing.
Once confirmed, skip Step 1 and continue the workflow from Step 2 with the confirmed data.

### Fallback B: Raw Speaker Submission Data

The user provides speaker submission data directly containing:

- Speaker name and pronouns
- Email
- Talk title and description
- Headshot link (usually Google Drive)
- Speaker bio

## Confirming the Speaker's Date

The CFP submission does not carry a meetup date. Never assume the speaker is booked for the next open month.

Mason emails each accepted speaker (subject "Speak at PyTexas Meetup") offering the open first-Tuesday dates and asking them to pick two; the booked date is settled in that thread.
Before putting a speaker on the homepage, search Gmail for the thread and confirm which date was locked in.
If the thread is ambiguous or unanswered, ask Mason instead of guessing.

Also check the thread for corrections to the form data, such as a different preferred contact email.

## Workflow

### Step 1: Pull Speaker Data From Google

This is always the first step.
Find the booked speaker's row in the CFP responses sheet (see Primary Source above), then confirm their locked-in date from the Gmail thread (see Confirming the Speaker's Date).
Carry forward the talk title, description, bio, headshot source, and any corrected contact email.

### Step 2: Sync With Main

The site may be several months behind, and main may have moved since the local checkout.
Fetch origin, start a feature branch from up-to-date main, and check which meetups are already archived in `docs/past_meetups/posts/` before deciding what to archive.
Never commit to main; Mason merges PRs himself.

### When the Deploy Does Not Happen

After Mason merges, "Check Links" runs on main and the "ci" workflow deploys on its success with `uv run mkdocs gh-deploy --force`.
If runs sit in "queued" with no runner for more than a few minutes (every run, not just one), GitHub is not handing the org runners; the repo cannot fix that.
On 2026-12-30 this lasted over an hour with GitHub's status page green.
The fallback, on Mason's say-so because it is a production push: cancel the queued runs (`gh run cancel <id>`), then from an up-to-date main run `uv sync && uv run mkdocs gh-deploy --force`, which is exactly the CI step.
Pages then builds the new `gh-pages` commit itself; if `gh api repos/pytexas/meetup/pages/builds/latest` sits in "building" or reports "Page build failed", request a fresh build with `gh api -X POST repos/pytexas/meetup/pages/builds` and poll the homepage.
Org-level Actions settings and runner groups need the `admin:org` scope, which the `gh` token here lacks; that check is Mason's.

### Step 3: Archive the Current Meetup

Create a new file at `docs/past_meetups/posts/YYYY-MM-DD.md` where the date is the date
of the meetup being archived (the one currently on the homepage).

Copy the talk title, description, speaker bio, and headshot reference from `docs/index.md`
into the new post file. Follow the format documented in `references/file-formats.md`.

### Step 4: Add the New Speaker to Authors

Edit `docs/past_meetups/.authors.yml` to add a new entry for the incoming speaker.

- Use a lowercase, no-spaces key derived from the speaker's name (e.g., `dippukumarsingh`)
- Write a concise description (2-3 sentences) based on the speaker's bio
- Set the avatar path to `assets/images/<name>.<ext>` matching the headshot filename

See `references/file-formats.md` for the exact YAML format.

### Step 5: Update the Homepage

Edit `docs/index.md` to replace the current meetup section with the new month's details.

- Update the heading to the new month and date (meetups are the **first Tuesday** of the month)
- Replace the talk title, speaker name, and description
- The RSVP link is always `https://pytexas.org/meetup/join`; no per-event update needed
- Update the headshot image path and speaker bio

See `references/file-formats.md` for the exact markdown format.

### Step 6: Draft the Newsletter

Check whether this month's Mailchimp newsletter draft exists; create it if not.
Full playbook with API commands, naming conventions, copy style, and the hard limits is in `references/newsletter.md`. In short:

1. Check for a campaign titled `PyTexas <Month> <Year> Newsletter` (API key is `MAILCHIMP_API_KEY` in `secrets/meetup.sops.env`; call the API through `sops exec-env`)
2. If missing, replicate the most recent sent newsletter and PATCH the title, subject line, and preview text
3. Do NOT edit campaign content via the API; it silently breaks new-builder drafts. Draft the meetup section copy in chat for the user to paste into the builder
4. Leave the campaign as a draft; never send or schedule it

### Step 7: Flag Manual Steps

After completing the website and newsletter changes, remind the user of the manual tasks:

1. **Speaker headshot**: Download from the provided link and save to `docs/assets/images/<name>.<ext>`
2. **Newsletter**: Paste the drafted meetup copy into the Mailchimp builder, check the hero image link and subject line, then send or schedule

The Speaker Photo field sometimes says to email the speaker for the file instead of giving a URL.
In that case Mason requests it over email; the site references the image path before the file exists, so `mkdocs build --strict` (and CI) fails until the headshot lands.
If the PR must wait on the headshot or an earlier month's speaker, mark it as a draft.

### The Handoff Banner

Whenever the run stops because something only Mason can do stands between the artifacts and the Discord announcements, end the report with this banner, verbatim heading included, so it is not buried in the recap:

```text
=====================================================================
I NEED YOU TO DO THESE THINGS, THEN I'LL PUBLISH TO DISCORD
=====================================================================
1. Publish both Google Forms with Responders set to "Anyone with the link"
   and send me both forms.gle links.
2. In each form's Responses tab click Link to Sheets, and send me both
   sheet links.
3. Create the meetup.com network event from the paste block above
   (title, description, time, topics, card PNG) and send me its URL.
4. <anything else blocking the sends, e.g. reconnect the Canva connector>
=====================================================================
```

When the links come back: verify each one anonymously, recreate the run of show with every link filled in (there is no in-place edit), trash the old doc, then build both announcements and show them to Mason.
Never send the announcements with a `TBD` or an unpublished link in them, and never send without the explicit go-ahead described in Step 10.

### Step 8: Create the Drive Artifacts

Create the month folder, run of show doc, and the attendance and questions forms in Google Drive.
Verify the Drive connector is on the PyTexas account before creating anything (see `references/drive-artifacts.md`); it can silently reconnect to a personal account, which looks like data loss.
The same goes for Gmail: Mason's Google accounts are separate MCP servers (the pytexas.org ones are labeled with that address), and a known thread id returning "Requested entity was not found" means the wrong account is selected.
Follow `references/drive-artifacts.md` for the folder layout, template locations, and copy procedure, and `references/run-of-show.md` for the fill-in content.
Build the run of show as markdown uploaded with conversion (not HTML), and copy both forms from the "Meetup Forms Template" folder.
Filling the run of show includes research (the local meetups table, current announcements, next month's teaser); follow the Research section of `references/run-of-show.md`.
Roles and the form responder links stay as `FILL_ME_IN` placeholders in a HUMAN REQUIRED TASKS block until meetup night.

### Step 9: Create the Canva Card

The promo cards live in one Canva deck per season (September through August), one page per month.
Follow `references/canva-cards.md` for picking or creating the right deck and adding the page.
If the editing tools cannot make the change cleanly, stop and give Mason the design's edit URL with the exact text to place; do not leave a half-edited page.

### Step 10: Notify the Discord Channels

Post two messages through the webhooks in `references/discord-webhook.md`: the asset handoff to the marketing channel and the setup summary to the meetup organizers channel.
Fire them only after the Drive artifacts and Canva card exist and both forms are published, so every link works; until then, stop and show the handoff banner from Step 7.
Both messages carry the attendance and questions form links; the month TOML needs `attendance_url` and `questions_url`.

**Discord sends need Mason's explicit go-ahead, every time.**
Webhook messages cannot be edited or deleted by the bot, so a bad send is permanent until Mason cleans it up by hand.
The gate, in order:

1. Verify every link in both payloads with an unauthenticated fetch (forms, run of show, events, PR). Any failure, `TBD`, or placeholder means stop; do not send either message.
2. Show Mason both rendered messages in full, the verification results, and anything still manual.
3. Send only after Mason replies with a clear yes to those exact payloads. "Try again", "looks good", or silence is not consent to send; a go-ahead on an earlier payload does not cover a changed one.
4. If anything goes wrong after a send (a wrong line, a regenerated doc, a dead link), do not post a correction or follow-up on your own. Report it and wait for Mason to decide between a follow-up and deleting the originals.

This gate was added on 2026-10-27 after a month where the first sends carried a hard-coded line and a doc link that changed minutes later, and the fixes went out as unasked follow-ups; Mason deleted all of them.
If a webhook cannot be decrypted, flag that notification as a manual step instead.

### Step 11: The Event Listings

1. **Create Discord Event** in the PyTexas Discord - automated. Run `scripts/create_discord_event.py` with the month TOML and `--image <card.png>` under `sops exec-env`; procedure in `references/discord-event.md`.
2. **Create Network Event on Meetup** (meetup.com) - manual by default. Render the paste block in `references/meetup-event.md` (title, description, date and time, topics, card PNG path), put it in the handoff banner, and wait for Mason to create the event in the pro dashboard and send back its URL for `meetup_event_url`. Do not run `scripts/create_meetup_event.py` unless Mason asks for it that month; the API path cancels network propagation and its photo upload is not processed (2026-10-27).
3. **Create Event on Non-network meetups** (MKE) - the MKE Python Meetup group, <https://www.meetup.com/mke-python-meetup/>. It sat outside the pro network through November 2026 (Mason created its copy by hand each month); it is being added to the network, after which the network event's fan-out should reach it. Verify it the same way as the other groups by reading its upcoming events page (`?type=upcoming`; the default events page only carries past events in its `__NEXT_DATA__`).

Network propagation can lag the dashboard publish by hours; the API fan-out creates hidden per-group copies that go live once the network record does. If a copy is missing on meetup night, Mason creates it by hand from the same paste block.

### Step 12: Schedule the Social Posts in Buffer

Two rounds of posts on all five Buffer channels: an announcement about a week before the meetup and a "TONIGHT" post the morning of.
Copy template, timing, modes, and the consent gate are in `references/buffer-posts.md`.
Show Mason all ten posts first. On his yes, posts due more than 72 hours out are scheduled directly and anything closer is saved as a draft for him to approve (his rule, 2026-11-11). The card image must be a durable URL: commit it under `docs/assets/images/cards/` and use the commit-pinned raw GitHub link.

### Step 13: Report Against the Todoist Checklist

Finish by reporting each "Schedule Monthly Meetup" subtask as done, drafted awaiting Mason's review, or still manual.
Do not check off subtasks in Todoist without Mason's confirmation; the website subtask in particular is not done until the PR merges and the headshot lands.

## Determining the Meetup Date

PyTexas meetups are held on the **first Tuesday of each month** at **8:00pm Central**,
in the PyTexas Discord. Calculate the correct date for the upcoming month. For example:

- If the 1st of the month is a Sunday, the first Tuesday is the 3rd
- If the 1st of the month is a Wednesday, the first Tuesday is the 7th

## Content Guidelines

### Never Name the Speaker's Employer in Promo Copy

Promotional copy written by the skill (social posts, the Canva card's role line, the newsletter intro, Discord and meetup.com descriptions, announcements) names the speaker and, where a role slot exists, their job title only. Never their company.
Speakers often do not want their words read as representing their employer.
The speaker's own bio, quoted verbatim on the site and in the run of show, may mention the company; that is their text, not ours.
Rule set by Mason on 2026-11-11 after a draft read "Microsoft's Kriti Faujdar".

### Talk Description on Homepage

Use only the first paragraph or a concise summary of the talk description on the homepage.
The full description goes in the past meetup archive post when it is eventually archived.

### Speaker Bio

- On the homepage (`index.md`): Use the full bio, italicized with **`_underscores_`**
- In past meetup posts: Use the full bio, italicized with **`*asterisks*`**
- In `.authors.yml`: Use a condensed 2-3 sentence version

### Categories for Past Meetup Posts

Choose 2-4 relevant categories based on the talk topic. Common categories include:
Python, AI, LLMs, Data, Web, DevOps, Testing, Tooling, Code Quality, Security,
Machine Learning, Cloud, Automation.

## Discord Announcements

When the month's setup is done (or assets are ready for marketing), fill in a month-data TOML, render both payloads with `scripts/build_announcements.py` (the templates live there; sessions never compose message text), and send with `scripts/send_discord_announcement.py` under `sops exec-env`; details and gotchas are in `references/announcements.md`.
Always attach the card PNG rather than relying on Canva's signed export URLs, which expire within hours.

## Local Meetup Lookups

When the run of show doc or the site's local-meetups page needs each network group's upcoming events, run `scripts/scrape_local_meetups.py` (see `references/local-meetups.md`).
Do not use WebFetch on meetup.com; it always shows "0 upcoming events" because the listings render client-side.

## Edge Cases

If there is no meetup for a given month (e.g., conference month, holiday skip), ask the user
for guidance on what to display on the homepage instead of the typical upcoming meetup section.

### July Lightning Talks

July is the annual "Summer of Lightning Talks" meetup; there is no single speaker.

- The homepage section has no speaker or headshot; it links the RSVP page and the talk sign-up form.
- The archive post is titled "Summer of Lightning Talks", authored by `masonegger`, and lists each speaker and talk title as bullets after the `<!-- more -->` tag.
  Match the prior year's post (e.g. `docs/past_meetups/posts/2025-07-01.md`).
- Pull the speaker list and order from that year's lightning talks response sheet in Drive.

### Speaker Booked for a Later Month

A speaker may lock in a month other than the next open one, leaving nearer months without a speaker.
Put the speaker in their confirmed month, ask Mason what to do about the open months, and mark the PR as a draft until they are filled.

## Speaker Outreach

When months need speakers, un-acked CFP submissions are the candidate pool.
Mason sends each candidate the standard offer email; draft (never send) these in Gmail using `references/outreach-email.md`, listing only the still-open dates.
After drafting, remind Mason that Gmail rewrites bare URLs in API-created drafts into `google.com/url` redirect wrappers, so he should check the Discord link in the compose window before sending.

## Additional Resources

### Reference Files

- **`references/file-formats.md`** - Exact file format templates for the three website files that get modified
- **`references/newsletter.md`** - Mailchimp newsletter playbook: API access via sops, exists-check, replicate + settings, copy style per month type, and why content must be pasted in the UI
- **`references/outreach-email.md`** - Exact template for the speaker date-offer email
- **`references/drive-artifacts.md`** - Drive account check, folder layout, and procedure for the run of show and the attendance and questions forms
- **`references/run-of-show.md`** - Exact fill-in template for the run of show doc
- **`references/canva-cards.md`** - Canva season deck rules, naming, and card procedure
- **`references/discord-webhook.md`** - Both Discord webhooks: setup, payloads, and the marketing and organizer message templates
- **`references/discord-event.md`** - Discord scheduled event procedure via `scripts/create_discord_event.py` (bot token wired, banner attached)
- **`references/meetup-event.md`** - meetup.com network event: the paste block Mason creates it from (default), plus the opt-in script path and why it is not the default
- **`references/local-meetups.md`** - How to get real event listings from meetup.com (WebFetch can't) using `scripts/scrape_local_meetups.py`
- **`references/announcements.md`** - Discord webhook announcements: `scripts/build_announcements.py` (TOML in, payloads out; templates live in the script) + `scripts/send_discord_announcement.py`, Canva card-image handling
- **`references/buffer-posts.md`** - The two-round social post pattern (announcement and day-of) across the five Buffer channels, copy template, timing, and the draft-first consent gate
