# Zoom, and what a RoB could take from it

An inventory, so the gaps are visible by subtraction. Pulled from Zoom's
developer docs on **2026-11-17**; sources at the foot.

**● used by the product today · ○ available and unused**

Used/unused is about **Operationalize**, read off the oracle — not about what
our prototype draws. Where a rule id is given, that is the rule that says the
product does it.

> Zoom's docs are versioned and some reference pages are years older than the
> changelog entries that amend them. Treat every row as *worth checking before
> building*, not as a specification. Nothing here is a product decision; this
> file is only what is on the shelf.

---

## What the product uses today

Five things, all of them either provisioning or evidence:

| | | Rule |
|---|---|---|
| ● | Creates the room — owner as host, topic = RoB name, recurring with no fixed time. An existing room is never reused or chosen | `ROB-ZOOM-001` |
| ● | Enforces three settings on it: join-before-host, authenticated-join, auto-recording. Overwrites anything changed by hand in Zoom | `ROB-ZOOM-009`, `-011` |
| ● | Detects rooms from `/j/` links on a `zoom.us` host | `ROB-ZOOM-005`, deviation `B-014` |
| ● | Pulls cloud recordings and decides who may watch them — deliberately not by Zoom host | `ROB-ZOOM-073` |
| ● | Reads per-occurrence attendance | `ROB-OCC-023` |

Plus two edits that act on the room: regenerating an expired link
(`ROB-EDIT-040`) and ownership transfer, which mints a **new** room and
rewrites the join link (`ROB-OWNER-020`).

**Nothing the product does happens during a meeting.** That is the shape of the
gap, and it holds across every section below.

---

## 1 · Before — provisioning and scheduling

| | Capability | Where | What it could give a RoB | Gate |
|---|---|---|---|---|
| ○ | **Alternative hosts** | `settings.alternative_hosts` — semicolon-separated e-mails | someone who can start the RoB when the owner is away. Already drawn up as a proposal | both Licensed, same account |
| ○ | **Scheduling privilege** | `POST /users/{id}/assistants`, `GET /users/{id}/schedulers` | a standing stand-in for a person rather than for one meeting | Licensed; the privilege itself is granted in Zoom's portal, not by API |
| ○ | **Meeting templates** | `POST /users/{id}/meeting_templates`, then `template_id` on create | a RoB *kind* as a template — Initiative and Process RoBs follow different formats by policy, and nothing carries that today | Basic+; max 40 per account |
| ○ | **Waiting room, configured** | `settings.waiting_room`, `waiting_room_options` (`mode`, `who_goes_to_waiting_room`) | "externals wait, the working team walks in" instead of today's all-or-nothing join-before-host | — |
| ○ | **Registration** | `registration_type` 1 or 2, registrants endpoints, returns a registration URL | per-occurrence registration for the rare large RoB | not for instant meetings |
| ○ | **Continuous meeting chat** | `settings.continuous_meeting_chat` `{enable, channel_id}` | a persistent Team Chat channel bound to the series — the thing the Slack channel does today | scheduled/recurring only (types 2, 3, 8) |

## 2 · During — the part the product does not touch

| | Capability | Where | What it could give a RoB | Gate |
|---|---|---|---|---|
| ○ | **Polls** | `POST /meetings/{id}/polls`, `batch_polls`, update and list | a RoB exists to produce decisions; a poll is the one place Zoom records one as structured data rather than prose | Pro+, polling on, **not instant meetings**; 100 polls per meeting |
| ○ | **Q&A** | `settings.question_and_answer` — submit, anonymous, comment, upvote | the status round, asked and upvoted before the meeting rather than round-robin in it | — |
| ○ | **Breakout rooms, pre-assigned** | `settings.breakout_room.rooms[]`, participants by e-mail | the working session split by workstream, pre-assigned from the RACI we already hold | pre-assign is REST; **live control is Meeting SDK only** |
| ○ | **Focus mode** | `settings.focus_mode`, `participant_focused_meeting` | — thin for a working meeting; listed for completeness | — |
| ○ | **Live streaming** | livestream endpoints (`meeting:write:admin` scope family) | an all-hands-sized RoB watched without joining | — |
| ○ | **Zoom Apps — in the call** | Layers API (`runRenderingContext`, `drawWebView`, `drawParticipant`), Collaborate mode (`startCollaborate`, `joinCollaborate`, `onCollaborateChange`) | **the agenda, inside the meeting.** An app in the sidebar showing the agenda, ticking items discussed, capturing actions as they are agreed | a built-and-reviewed Marketplace app; Guest Mode for unauthenticated participants |
| ○ | **Meeting SDK** | embed or drive the client | live breakout control, custom in-call UI | a different integration shape entirely |
| ○ | **RTMS** (real-time media streams) | the RTMS docs set | live audio/video/transcript off the meeting as it happens | seen in the docs, not researched here |

## 3 · After — the record

| | Capability | Where | What it could give a RoB | Gate |
|---|---|---|---|---|
| ○ | **AI Companion summary** | `GET` meeting summary; list for an account; `GET /users/{id}/meeting_summaries` (added Aug 2026); `meeting.summary_completed` / `summary_updated` carry `summary_content` as **Markdown** | the written record a RoB is supposed to leave, beside the agenda it was meant to follow | Pro+, AI Companion summary on, **not E2EE** |
| ○ | **Summary templates** | `enable_summary_template`, `summary_template_id`, `auto_start_meeting_summary`, `who_will_receive_summary` | a summary shaped like a RoB — status, decisions, actions — rather than a generic recap | account/user settings |
| ○ | **Summarizer API** | a separate Zoom AI service: `recap`, `action_items`, `summary`, `full_summary` | action items as structured output rather than prose to parse | separate product from AI Companion |
| ○ | **Transcript** | `TRANSCRIPT` and `CC` recording files; `meeting.aic_transcript_completed` | what was said under each agenda item, if the timing can be matched | cloud recording on |
| ○ | **In-meeting chat** | `CHAT` (plain text) and `CHAT_MESSAGE` (base64 JSON — includes waiting-room messages, deleted messages, emoji and nonverbal feedback) | actions people type instead of saying. Separating those from "can you hear me" is the whole problem | cloud recording on |
| ○ | **Timeline** | `TIMELINE` recording file (JSON) | who was speaking when — the join between transcript and agenda item | needs "add a timestamp to the recording" on |
| ● | **Recording files** | the recording endpoints | already used, for playback and access control | Pro+ |
| ○ | **Past poll results** | past-meeting poll results (`meeting:read:list_poll_results`) and the report variant | the decisions, after the fact, as data | — |
| ○ | **Meeting surveys** | survey endpoints (scope family only, path not confirmed here) | "was this RoB worth an hour" — the question nobody asks | — |
| ● | **Past participants** | past-meeting participants: join/leave times, role, device | attendance, already used | — |
| ○ | **Quality (QSS, MOS)** | QSS endpoints, per-participant audio/video/share quality, MOS Good→Bad | why a RoB went badly when it was the connection, not the agenda | paid plan with Dashboard enabled |

## 4 · Signals — webhooks

Confirmed in the docs on 2026-11-17 unless marked. Limit: **20 event
subscriptions per app**.

| | Event | Why a RoB might care |
|---|---|---|
| ○ | `meeting.started` / `meeting.ended` | the occurrence actually happening, as opposed to being scheduled |
| ○ | `meeting.participant_joined` | live attendance (needs `meeting:read:participant`) |
| ○ | `meeting.participant_jbh_waiting` | **someone has waited ≥30 seconds for a host** — the absent-owner problem, observable |
| ○ | `meeting.participant_joined_waiting_room` | the same problem, the other way it shows up |
| ○ | `meeting.summary_completed` / `summary_updated` / `summary_shared` / `summary_recovered` | the record arriving, and being changed or shared afterwards |
| ○ | `meeting.aic_transcript_completed` | the transcript is ready |
| ● | `recording.completed` | fires only after the host ends the meeting |
| ○ | `meeting.alert` | a quality problem during the meeting |
| ○ | `meeting.risk_alert` | the RoB link posted somewhere public |
| ○ | `meeting.invitation_accepted` | Zoom client only — not the RSVP the roster shows |
| ○ | `meeting.deleted`, `meeting.device_tested`, `meeting.chat_message_file_sent`, `meeting.participant_left_breakout_room`, `meeting.ai_companion_assets_deleted`, `meeting.participant_phone_callout_ringing` | listed for completeness |
| ? | `meeting.participant_left` | **not confirmed in this pass.** Expected to exist; verify before relying on it |

## 5 · Adjacent, not a gap

| | | |
|---|---|---|
| — | **Zoom Team Chat** | `POST /chat/users/{id}/channels`, `POST /chat/users/{id}/messages` with `to_channel`; chatbots; incoming webhooks; a Chat MCP endpoint added Apr 2026. Rate-limited to ~10 messages/second. A RoB already has a Slack channel (`ROB-SLACK-002`), so this is an **alternative**, not a hole — relevant only if the tenant is on Team Chat rather than Slack |
| — | **Zoom Scheduler** | delegates exist; not researched here |

---

## Three constraints on anything above

1. **The product sets it, not the user.** Enforcement overwrites settings
   changed by hand in Zoom at the next pass (`ROB-ZOOM-009`). A design that asks
   someone to tick something in Zoom is a design that will be undone.
2. **Recording access is already decided** and deliberately does not follow the
   Zoom host (`ROB-ZOOM-073`). Summaries and transcripts should inherit those
   rules, not invent their own from Zoom.
3. **`B-014` sits upstream of all of it.** A room on a host other than
   `zoom.us` or `toptal.zoom.us` is never linked, so nothing here reaches it.
   Every row inherits that hole.

## Not checked

- **The plan tier Toptal is actually on**, and whether AI Companion summaries
  are enabled. Several rows above are Pro+ or Business+; none of it is free.
- **Whether an app review would pass.** Zoom Apps and the Meeting SDK are
  Marketplace apps, which is a process, not a call.
- **`meeting.participant_left`**, as noted.
- **Zoom Events / Webinars** beyond what the oracle already says about webinar
  RoBs — a different object with its own rules.
- **Survey and livestream endpoint paths** — only their scope families surfaced.

---

## Sources

Zoom developer documentation, read 2026-11-17:
[Meetings API](https://developers.zoom.us/docs/api/meetings/) ·
[Meetings Master API](https://developers.zoom.us/docs/api/meetings/ma/) ·
[Meetings Webhooks](https://developers.zoom.us/docs/api/meetings/events/) ·
[Using webhooks](https://developers.zoom.us/docs/api/webhooks/) ·
[Users API](https://developers.zoom.us/docs/api/users/) ·
[Chat APIs](https://developers.zoom.us/docs/api/chat/) ·
[QSS APIs](https://developers.zoom.us/docs/api/qss/) ·
[Granular scopes](https://developers.zoom.us/docs/integrations/oauth-scopes-granular/) ·
[Zoom Apps — Layers API](https://developers.zoom.us/docs/zoom-apps/guides/layers-using-api/) ·
[Zoom Apps — Collaborate mode](https://developers.zoom.us/docs/zoom-apps/guides/collaborate-mode/) ·
[Cloud recording workflows](https://developers.zoom.us/blog/openapi-guide-cloud-recording/) ·
[Summarizer and Translator APIs](https://developers.zoom.us/blog/zoom-ai-services-expanding-with-summarizer-and-translator/) ·
[Changelog — two new Summaries APIs](https://developers.zoom.us/changelog/meetings/august-17-2026/) ·
[Designating an alternative host](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0067027) ·
[Using scheduling privilege](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061749) ·
[Recording file formats](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0064394)
