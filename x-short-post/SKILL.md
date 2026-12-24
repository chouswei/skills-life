---
name: x-short-post
description: >-
  Use when the user wants a short X post (280 characters or less), a reply, a
  quote post or a short thread drafted, or when suggesting reply drafts to
  replies on their posts. Covers shape, voice, content rules, a For You ranker
  check and the draft-card hand-off.
metadata:
  version: 1.1.0
---
# X short post or reply

For a post of 280 characters or less, or a reply or quote post. For anything longer, use x-long-post. Load x-api-mcp-guide before any X tool call.

## 1. Pick the shape
- Short post: one idea and one claim someone could argue with. Make the first line carry it, because that's all a stranger sees in the feed.
- Reply: answer the person, not the crowd. Lead with the direct answer, a fix, or a fact about your own work, then add at most one line of context.
- Quote post: use it only when you're adding something of your own (a result, a disagreement, how you'd do it). Otherwise reply, or skip it. Don't quote a post just because it is spreading (see step 4).
- Thread: only when the user asks, or when one idea really needs 3 to 5 steps. Each post must stand on its own.

## 2. Voice
- Plain, concrete, first person, the voice of someone who builds things. Write like you're talking to a colleague. Use contractions, and no hype or sales tone.
- Honest about limits ("haven't tried that yet", "still rough"). Never claim a test, result or number the user's records don't show.
- Match the language of the post you're replying to. Casual Chinese replies get Traditional Chinese, dry humor is fine, and they carry no hashtags.
- No label lines ("Honest note:"), no "Great question!", no "It's not X, it's Y" pairs, and nothing like "crucial" or "game-changer".
- Read it aloud. If the user wouldn't say a line, rewrite it.

## 3. Content rules
- Only facts from the user or their records. Pull numbers from the source, never from memory.
- Leave out secrets, keys, session codes, internal ids, hostnames, client names and anything private.
- Write a bare URL, no markdown. One link at most, and only when it answers the reader (the repo, the docs, the exact page).
- Hashtags: a short English post may end with 1 or 2 tags taken from its own content. Replies get none.

## 4. Ranker check (from xai-org/x-algorithm, https://github.com/xai-org/x-algorithm)
Use this to check a draft, not to game the feed. Leave the weight numbers out; they change.
Added notes marked *unverified* come from one growth marketer's reading of X's published algorithm code (https://x.com/_sgarbini/status/2135661813052395989), not checked against the code; its weights and multipliers are left out. The user's standing rules stay on top: their own thinking first, in a plain systems-engineer voice, no follower-growth framing, and nothing goes out until the user approves the exact text.
- Each post is scored on how likely this particular viewer is to like, reply, repost, share, click or linger on it, and how likely they are to block, mute or report it. Bait, dunks and pile-ons cost reach.
- Replies and reposts from accounts the viewer doesn't follow are filtered out, so a reply mostly reaches the people already reading that thread and your own followers. Write it for the person you're answering.
- Posts reach non-followers only at a discount, so write for a first-time reader: a short post has to make sense with no context, opening with the problem or the number rather than an announcement, and with no "as I said yesterday" or in-jokes. *unverified*
- Each extra post from the same author in a viewer's feed is shrunk. Space posts out and send one good reply rather than several. Background only, never a reason to post more: of the many posts scored each time someone opens For You, only a small share are shown. *unverified*
- Write for saves and sends rather than likes. Before showing a draft, finish "Someone will send this to ___ because ___". *unverified*
- Replies build a relationship with the person answered; posts are what reach new readers. Many replies to strangers can be removed or marked as spam. Draft the user's own post before reply drafts, and offer to turn their best reply of the day into a post. *unverified*
- Background, not a target: replies between accounts that follow each other may carry more weight than replies from one-way followers. *unverified*
- When several posts in one feed share the same source, only one is shown, so quoting a post that is spreading competes with it. Borrow the format and bring your own story and image. Background, not a reason to chase trends. *unverified*
- Small accounts get a lift toward a better position, so say the real point in the first line. The first hours after posting, and the first views, decide how far a post goes. When the user picks the time, suggest the best piece at the start of their busiest hour. *unverified*
- Likes from a link opened in a chat don't count toward ranking; only likes from people who saw the post in their Home feed do. *unverified*
- A good post that flopped can be tried again, up to three times, as a rewrite with a new first line. A word-for-word repost within 48 hours, or one people have already seen, is removed. *unverified*
- A bad link, or replying too fast, can quietly hide an account from strangers. When reach drops, check the account labels at https://x.com/i/jf/under_the_hood before blaming the content. *unverified*

## 5. Hand off
- Show the exact text, with its character count for a short post, and wait for the user's yes. Any edit needs a new yes. Never post, reply, like, follow, DM or block on your own.
- Post or reply: call the X connection's create_posts with `text`, plus `reply.in_reply_to_tweet_id` for a reply or `quote_tweet_id` for a quote post. It shows a draft card and posts only when the user presses Post or says "post it". Without create_posts, use x-drafts draft_post.
- With an image: the draft card can't carry one. Say so before showing the card, and offer an intent link (https://x.com/intent/post?text=..., plus &in_reply_to=<id>) so they can add the image in the composer.
- Never say it went out until X returns the post's id or the user says they posted it. Link it as https://x.com/i/status/<id>.

## History
- 1.1.0 (2026-12-24): folded ten For You ranking notes from a marketer's guide, marked unverified, into step 4, the ranker check.
