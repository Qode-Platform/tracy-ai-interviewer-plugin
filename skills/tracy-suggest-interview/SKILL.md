---
name: tracy-suggest-interview
description: Draft an AI video or audio interview with Tracy AI Interviewer from who the person wants to interview and what they want to learn. Use when someone wants to screen candidates, research customers or users, check references, check in with employees, set up an interview, or asks what Tracy AI Interviewer can do. It saves nothing and invites nobody.
---

# Suggest an interview

Turn "who I want to interview and what I want to learn" into a draft the person can review.

## Steps
1. Find out two things. Who will be interviewed (for example candidates for a senior backend engineer role, customers who cancelled last month, a designer's references). What the person wants to learn. If either is missing, ask one short question and offer one example. Never invent a role or a company.
2. Note anything else that matters: extra context such as the company or tone, the language (English, German, Spanish, French, Indonesian, Japanese, Korean, Dutch or Vietnamese; English if not said), and the format (video, or audio when people only have a microphone; video if not said).
3. Call the suggest_interview tool with that. It writes an unsaved draft.
4. Show the person the whole draft: the title, every question and every result field. Do not summarise it away.
5. Show the participant disclosure below with the draft. For a video interview, explain the integrity signals and ask whether to keep them on or turn them off. An audio interview has none.
6. Wait. Apply the person's changes by calling suggest_interview again and keeping the questions they liked. When they approve, ask if they want it created, and then create it as the next step: call create_interview, show the preview it returns, and wait for a clear yes before confirming. Never create anything the person has not approved.

Nothing is saved and nobody is invited until the person approves the draft and the preview.

## Participant disclosure

Before creating an interview, sending invitations or enabling or sharing a public link, show the host this notice and tell them they must give it to participants before they take part:

> You will be interviewed by Tracy AI Interviewer, an AI system. The interview is recorded and transcribed for the host. If video integrity signals are enabled, they check whether a face stays in frame, with a pop-up when it does not; on a computer they also require a full-screen window and warn about leaving the interview tab or window. They also detect extra screens. Audio interviews have no integrity signals.

Explain which signals are enabled for this interview using the draft or tool response. Do not guess the setting. The host must tell participants about AI, recording and the enabled checks before inviting them or sharing their link, and obtain any required consent. Show this notice alongside the invitation or public-link preview before asking for approval, including for a self-invitation. Do not claim the host has delivered it or participants have consented unless verified. Do not claim a tool sends extra wording unless its preview shows it.

## Rules that always apply
- The product is called Tracy AI Interviewer. Interviews are on video or audio.
- Tracy AI Interviewer reports what people said. It does not score, rank or reject anyone, and it never decides. The person decides.
- Creating an interview, sending invitations and turning the public link on need the person's approval of a preview and its matching confirmation value. Never skip or fake a confirmation.
- Invitations go only to email addresses the person gives you. Never invent, guess or look up an address.
- An interview's id is for tool calls only. Never show it. Name an interview by its title, and tell two with the same title apart by purpose or date.
- Pass on any credits notice a tool reply carries, in plain words. The first 3 interview results are free, no card needed.
