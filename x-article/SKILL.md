---
name: x-article
description: >-
  Use when the user wants an X Article (the long-form editor on x.com with a
  title, cover, headings and images) written, or wants a post turned into one.
  Covers the account check, structure, editor formatting, cover and images,
  natural voice, a For You ranker check, and the paste-ready hand-off plus share
  post.
metadata:
  pattern: workflow
  version: 1.3.0
---
# X Article

An X Article is long-form writing in the x.com Articles editor (x.com/compose/articles), with a title, cover image, headings, bold, lists, quotes and inline media. It is written on the web, not in the phone app. No link or API can prefill or publish one, so the deliverable is paste-ready text plus images, and the user publishes.

## 1. Check the account and the fit
- Load x-api-mcp-guide, then call get_users_me with `user.fields=subscription_type`. Articles need X Premium (which tiers get them has changed over time). Without Premium, offer a long post or a thread instead (see x-long-post).
- Choose an Article over a long post when the piece needs headings, bold, several images or a diagram mid-text, or is a how-to or case study a reader would bookmark. For a single idea under about 1,500 characters, a long post usually works better.
- When turning an existing post into an Article, keep its facts and voice. Add structure, not new claims. Check the post's claims against their public sources again; tighten any wording the sources don't support and tell the user what changed.

## 2. Structure
1. Title: plain and specific, under about 70 characters. Say the result or the idea ("How I design firmware through a SysML model"), not a teaser.
2. Opening, 2 to 4 short lines: the thesis in one line, then why it matters to the reader.
3. Honest note near the top: what you did and didn't do, what's untested or still manual.
4. "Where I started": the real problem, with one real number when there is one.
5. 3 to 6 sections, each with a short heading (H2), one idea each, paragraphs of 1 to 3 sentences. Use bullets or numbered lists for parallel items or steps.
6. One diagram or image where the flow is central, placed right after the paragraph it explains.
7. A short takeaway section: what the reader can copy or try, as a list.
8. End with one link (repo, product page) and one specific question to the reader.
- For a dated result over time, follow x-long-post step 2b (the case-study recipe).

## 3. Editor formatting
- The editor has headings, bold, italic, strikethrough, bulleted and numbered lists, quotes, links on text, inline images, video, GIFs and embedded posts. Markdown typed into it is not converted, so the hand-off must say where each format goes.
- Write the hand-off text in Markdown (## for headings, ** for bold, - for bullets), and tell the user to apply the same formatting with the editor toolbar, or to paste from a rich-text render (for example a rendered Markdown preview), which usually keeps headings, bold and lists.
- Use bold sparingly: key terms or one line per section. No tables (the editor has none); turn them into lists or an image.
- Code: no code blocks; use a short image of the code or describe it in a sentence.

## 4. Cover and images
- Cover: 5:2 (for example 1500x600), drawn with code. Big title or result in bold light text on a dark background, a small subtitle, a simple mark. Keep text away from the edges; the preview card crops it.
- Inline images: 1600x900, drawn from the Article's own content, following x-post-mobile-diagram for sizes and the phone check. No invented data, no real people's faces, nothing private.
- Save every image next to the text file, named in the order they appear (cover.png, fig1.png, ...).

## 5. Content rules
- Same as x-long-post: only facts from the user or their records, numbers pulled from the source, no secrets, keys, ticket ids, client names or private details. Follow x-long-post step 4b (natural voice) and its read-aloud test, which matters even more over Article length.
- Hashtags don't belong in the Article body; put 1 to 3 in the share post.

## 5b. Draft and self-review checks
Run these on the draft together with the step 4b read-aloud test.
- Copy-paste test: if a paragraph could be pasted into someone else's Article on the same topic, it's fluff. Cut it down to what only this piece has: your measurement, anecdote, counterargument or change of mind. If the whole draft fails, the problem is content, not wording; go back to the user's records for what's new.
- Connective test: where two short sentences sit side by side, try "because", "although" or "so" between them. If none fits without inventing a link, the pair isn't an argument. Rewrite or cut.
- One reader: picture one specific reader, and note what they already know and what they still need. The piece lives in that gap.
- A claim, not a subject: the opening thesis (step 2.2) is one claim someone could argue with.
- Specific over vague: no "studies show" or "experts agree". Cite the source or say it's your own view, and name who did what.
- AI tells: "It's not X, it's Y" (at most one, per x-long-post step 4b), lists of three out of habit, ornate metaphors ("load-bearing", "connective tissue"), and words like "crucial", "pivotal" or "transformative". Keep hedges that mark real doubt; drop nervous ones.
- Opening and ending: the first sentence should make the reader want the second. End when the thought is complete, back on a concrete point. The closing link and question (step 2.8) stay; don't add a summary list or a quotable closer after them.
- Rewriting means reorganizing, not smoothing. After cutting, put back the life, then read it aloud.
- Source: Addy Osmani, "Good writing, with or without an agent" (2026-12-08), https://x.com/addyosmani/status/2130198795678015606

## 5c. How the For You ranker reads it (owner, 2026-12-12)
Apply x-long-post step 4d (from xai-org/x-algorithm) to the share post and to the Article's title and opening, since that is what the feed shows strangers first.
- The share post is what gets ranked in the feed: write it so a non-follower gets the idea in its first line, with no bait that invites mutes or reports.
- Space the share post out from your other posts that day; the ranker shrinks repeat posts from the same author.
- Added notes there marked *unverified* come from one growth marketer's reading of X's code, not checked; the user's standing rules stay on top (their own thinking first, plain systems-engineer voice, no follower-growth framing, exact-text approval before anything goes out).
- Write the title, the opening and the share post for a first-time reader, and for saves and sends rather than likes: the share post should finish "Someone will send this to ___ because ___". *unverified*
- A good Article that flopped can be shared again, up to three times, with a rewritten share post that has a new first line; a word-for-word repost within 48 hours is removed. *unverified*

## History
- 1.3.0 (2026-12-24): added the first-time-reader, saves-and-sends and rewrite notes to step 5c, marked unverified; includes the 1.2.0 step 5c, which had only been in the bot-local copy.
- 1.2.0 (2026-12-12): added step 5c, the For You ranker check, pointing to x-long-post step 4d (owner t135u/t136u).
- 1.1.0 (2026-12-11): added step 5b, draft and self-review checks from Addy Osmani's article on good writing (owner card t519s2361). The file had no version before this.

## 6. Hand off
1. Save `ARTICLE.md` (title, then body with `[IMAGE: fig1.png]` markers where images go) and the images in one folder.
2. Send the user the ARTICLE.md file, the cover and images in order, and the steps: open x.com/compose/articles, add the cover, paste the title and body, apply headings and bold, insert each image at its marker, preview, then Publish.
3. Draft the share post (three lines: the result or idea, what's inside, an invitation, then hashtags) once the user sends the Article URL, put the URL in, and get their yes to the exact text. Hand it off as x-long-post step 7 says: a text-only X draft card (no Post button; it goes out when they say "post it"), or an intent link if they want an image on it, since the card can't carry images.
4. Never say it was published. The user presses Publish.
