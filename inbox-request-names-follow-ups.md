---
name: inbox-request-names-follow-ups
description: "posting any request (brief, release, fix) to another repo's `inbox/` when more work depends on it landing: the request carries the follow-up, inline to about 400 characters and else as a cited plan; the follow-up's own request is written only once the first is delivered"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 60ffeca3-5980-41ec-89ea-6a8a3f45177d
  modified: 2026-12-17T11:04:26.107Z
---

A request for work in a sibling repo is a file in that repo's `inbox/`, whatever
the work is: a release, a fix, a doc change. The kind of request does not
matter; the owner's session carries it out.

When work follows from it, here or in a third repo, the request names that
follow-up. A follow-up of about 400 characters or less is stated in the request.
A larger one is a plan under `plans/` in the requesting repo, and the request
cites it by sibling path (`../<repo>/plans/<file>.md`). The 400 is below the
800-character cap on a todo entry because the owner's session copies the
request into its own todo entry, which must still hold the pointer.

The follow-up's own request is written when the first is delivered, so the
chain advances one hop at a time and no request sits in an inbox ahead of the
state it assumes.

**Why:** a second inbox brief written at the same time as the first asserts a
state that does not exist yet (an unreleased commit, a catalog entry still
carrying the old text), and it waits in a tree no session of the author's
watches. Stated as a rule by my human partner after a `skills` release request
and a `plugins` request that depends on it were both filed at once.

**How to apply:** before filing a second request that presupposes the first,
fold it into the first, inline or as a cited plan, and file nothing else. The
request is then the end of this session's involvement: the delivered request
carries the follow-up, not a pending item here.

Related: [[owned-projects]].
