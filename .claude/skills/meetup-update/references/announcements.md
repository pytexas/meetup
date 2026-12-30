# Discord Announcements (Marketing and Organizers Channels)

After the monthly setup is complete, two Discord channels get an announcement via webhooks stored in `secrets/meetup.sops.env`:

- `PYTEXAS_MARKETING_WEBHOOK`: the marketing channel; audience prepares social posts
- `PYTEXAS_MEETUP_WEBHOOK`: the meetup organizers channel; audience runs the meetup

The flow is two scripts; never hand-write the message text or the curl:

```bash
# 1. Fill in a month-data TOML (field list in the script's docstring), then render both payloads
uv run .claude/skills/meetup-update/scripts/build_announcements.py august.toml

# 2. Send each payload with the card attached
sops exec-env secrets/meetup.sops.env \
  './.claude/skills/meetup-update/scripts/send_discord_announcement.py marketing marketing.json --image card.png'
sops exec-env secrets/meetup.sops.env \
  './.claude/skills/meetup-update/scripts/send_discord_announcement.py organizers organizers.json --image card.png'
```

The message templates live in `build_announcements.py` and are the single source of truth; the data file is the only thing a session composes.
Long URLs are rendered as markdown masked links (`[Run of Show](url)`), which Discord renders for webhook messages (verified in-channel 2026-07-31).

## Card Image Handling

The promo card lives in the "2027 Meetup Banners" Canva deck (design id `DAHSTYLUIFo`, share link <https://www.canva.com/d/hGlBZzZ_f4mQMUV>), one page per month. A new season deck is made each September; update `DECK_URL`/`DECK_NAME` in `build_announcements.py` when it rolls over.
Canva export URLs are signed and expire within hours, so always attach the PNG to the message (`--image`) in addition to quoting the download link; the attachment persists in Discord after the link dies.
Always state the link's expiry time next to it and note that re-export happens from the deck.

## Message Content

Both messages are rendered by `build_announcements.py`; edit the templates there, not here.
Marketing gets the full asset rundown (date, talk, blurb, card, run of show, forms, event links, RSVP, social posts); organizers gets the logistics-only subset plus the website PR status.
The marketing message opens by pinging Kassandra (`prosperousheart`, Discord user id in `MARKETING_REVIEWER_MENTION`; only the `<@id>` form pings from a webhook) and closes with the `social_posts` line, which says what is scheduled in Buffer and asks her to review it rather than schedule it (Mason, 2026-11-11).
Populate `still_manual` in the data file with any incomplete steps and the organizers message ends with a `Still manual:` line; leave it empty (or omit it) once everything is done.

## Gotchas Learned the Hard Way

- The attendance and questions form links (`attendance_url`, `questions_url`, both required) must be the published responder links (forms.gle or `/d/e/...`), never the `/d/<id>/viewform` edit-ID URL, which only works for the owner. Verify each with an unauthenticated fetch before sending.
- A one-off line Mason dictates (for example "GitHub is having weird issues today...") is appended to both rendered payloads in his words after `build_announcements.py` runs; that is his text, not improvised copy. A proper optional `note` field in the script is the follow-up, with tests, when there is time.
- Every artifact the month produced should appear as a link in the payload. The questions line was hard-coded as "in chat tonight" until 2026-10-27 and hid a real form; a line that never varies with month data is a template gap.
- The canonical meetup.com event lives on the PyTexas Virtual Meetup group (<https://www.meetup.com/pytexas-virtual-meetup-austin/>); the copies on other network groups' pages are cross-posts. Mason creates it from the paste block in `meetup-event.md` and sends back the URL for `meetup_event_url`; the announcements wait for it.
- Webhook success with `?wait=true` returns HTTP 200 and the created message JSON; check the message id and attachment list rather than assuming delivery.
- Sent messages cannot be deleted through the webhook (attempts 404). Treat every send as permanent: get the payload right first, show Mason both rendered messages, and send only on his explicit yes (SKILL.md Step 10). If something is wrong after a send, report it and let Mason choose between a follow-up and deleting the originals; do not post a correction unasked.
