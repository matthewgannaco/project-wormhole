# Project Wormhole

*A write-up of software built with Grok Bot. December 2026.*

This repository is documentation only. It has no source code, keys, or connection details.

I carry a Light Phone III: a minimalist phone with a matte black-and-white screen, no app store, and no browser. I picked it to get away from the usual attention-trap phone, but I didn't want to give up a real AI assistant. So I've been building one into it with Grok Bot.

**LUNOS** is a custom tool suite for the Light Phone: a native app built on Light's tool SDK. **Geneo** is my Grok Bot. It writes, builds, and tests LUNOS releases on its own computer. **Project Wormhole** is the current work: bringing parts of Grok Bot I'd otherwise need a full smartphone for down to a phone that is deliberately limited.

This isn't a concept. LUNOS has gone through a long run of releases on my phone since fall 2026, from 1.18 in mid-November up to 1.23 now. Version 1.23.0 (Wormhole Phase 2) is on the phone, and I use it every day.

## How it fits together

The Light Phone can't run the Grok Bot app, so LUNOS talks to Geneo over a private link. A fast path answers short questions on the phone in seconds. Those exchanges are then checked by my main Geneo session, which corrects the phone if the fast answer was wrong.

Replies to the phone are plain sentences, with no links and no markup, sized for a small monochrome screen. Long answers are split into pages with Next and Back.

## What Wormhole adds

### Phase 1

- **Approval alerts.** When Geneo is about to do something that needs my approval in the Grok Bot app (a purchase, a send, an install), the phone shows a short notice and tells me to open Grok Bot to approve. **The phone never approves anything.** The approval still has to be tapped in the Grok Bot app. Wormhole shows me what's waiting; it never fakes or relays a tap.
- **Draft preview.** Email and message drafts show on the phone with Yes, No, and Edit. A Yes from the phone is only my reply in conversation. It doesn't count as permission for anything that needs an approval in the app.
- **Reading files from my computer.** From the phone I can browse and read documents on my home computer, limited to folders I choose, as paged plain text. How that link is set up is not documented here, and the source code is not in this repository.

### Phase 2 (LUNOS 1.23.0, on the phone now)

- **Desk lists.** Snapshot screens that Geneo pushes to the phone:
  - **Tasks:** what Geneo is working on, what's waiting for my review, and what's waiting on me.
  - **Routines:** my scheduled automations and whether each one is on or off. I pause or resume one by messaging Geneo.
  - **Inbox:** a short snapshot of new mail, so I can ask for a summary or a draft reply.
  - **Calls:** a call list of names and numbers that Geneo sends, because Light tools can't read contacts. The phone's own dialer places the call.
- **Note to PC.** I can type or dictate a note on the phone and have it show up in a folder on my computer.
- Fixes from daily use.

### Planned: on-demand location sharing (idea only, not built)

I'd like one family member to be able to check where I am, the way common location-sharing apps work. Those apps need services the Light Phone doesn't have, so this would be a small, private check: they ask, the phone answers with one fresh location, and that's it. No background tracking. It isn't built yet, and it only goes on the phone after I review it.

## Other parts of LUNOS (all built with Grok Bot)

- **Hail.** Voice notes to Geneo, with spoken replies. Next step: a real back-and-forth voice conversation.
- **Photo.** Point the camera at something and Geneo identifies it, or answers a question about it.
- **Field Notes.** Quick dumps that Geneo files and organizes later.
- **Food tracker** (free food databases only), a sleep and caffeine log, an alarm with a dim bedside clock and a wake-up puzzle, and **Dial**, which pulls phone numbers out of pasted text.
- **Arcade.** Vector Tank, Vector Defense, and Vector Race, drawn as wireframes for the monochrome screen.
- **Mini Geneo.** A local, offline model on my computer for simple questions, to save cloud usage. Answers that have to be exact quotes come only from a local library, never from the model.

## How I build with Grok Bot

- Geneo writes the code, runs the tests, builds each release on its own machine, and hands me notes to review. I look it over, connect the phone, and say when to install.
- House rules:
  - Nothing installs until I connect the phone and say go.
  - App data is always preserved.
  - Credentials stay out of the repository.
  - Approvals stay in the Grok Bot app.
  - Phone replies are plain text.
- Constraints: Light's SDK allows only a short list of permissions (no SMS, contacts, or auto-dial), the screen is small and monochrome, and I don't use a paid API. Most of the interesting design choices come from those limits.

## What's next

Phase 2 testing, a visual re-theme, real two-way voice in Hail, location sharing, saving documents to a USB stick from the phone, and moving the local model to an always-on home computer.
