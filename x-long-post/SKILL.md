---
name: x-long-post
description: >-
  Use when the user wants a long X post (Premium, up to 25,000 characters) or an
  X Article written and made ready to publish. Covers the account check, the
  structure that holds readers past the "show more" cut, a natural-voice check,
  content rules, a For You ranker check, closing hashtags, images, and the
  hand-off (draft card or intent link) the user posts from.
metadata:
  pattern: workflow
  version: 1.7.0
---
# X long post

## 1. Check the account and pick a format
- Load x-api-mcp-guide, then call get_users_me with `user.fields=subscription_type`.
- No Premium: the cap is 280 characters. Offer a short version or a thread instead.
- Premium or Premium+: a long post is plain text with line breaks.
- Use an X Article only when the user wants headings, bold or images mid-text, or for a dated case study (see step 2b). Articles are written by hand in the x.com Articles editor; see the x-article skill.

## 2. Structure
These patterns come from posts that did well. They are a starting point, not a law.
1. Open with a one-line thesis, a bold belief. No title, no preamble.
2. Next, one vivid image that makes the idea concrete.
3. Then an "it's not X, it's Y" reframe, ideally before the "show more" cut, so the visible part makes people tap.
4. Near the top, an honest note: one or two plain lines on what you did and didn't do (for example what is still manual, what you didn't test, what a tool did versus you). It builds trust and heads off "too good to be true" replies.
5. A "where I started" paragraph: name the real problem before the solution, with one real number from the user's records when there is one.
6. Short paragraphs, one idea each, with a blank line between them.
   - When the post lists parallel items (steps, tools, reasons), write them as bullets, one per line, each starting with "- " or "• ". Keep the surrounding prose as paragraphs.
7. Personal, first-person voice. Lowercase is fine if that's how the user writes.
8. Don't quote a post that is already spreading just to borrow its audience. When several posts in one feed share the same source, only one is shown, so a quote competes with the original. Borrow the format and bring your own story and image. *unverified*
9. For a how-to, use 3 to 6 short headed parts (this earns bookmarks), then a one- or two-sentence takeaway.
10. End on one specific question to the reader (about their own setup or choice, not "thoughts?"), just before the hashtags. Replies feed reach.

## 2b. Dated case-study Article (optional recipe)
Use when the story is a result over time, such as a build log, a launch or a measured improvement. From an Article format that drew 760K+ views across three authors (2026-12).
1. Title: "How I got [result] in [time] using [tool]".
2. Cover banner drawn with code: dark background, the result in big bold light text on the left, "using [tool]" smaller and grey below it, a simple mark on the right. No photo, no busy design. (Article covers are 5:2; see x-article.)
3. Opening: a dated before and after (date and small number, then date and big number), plus the goal at the time.
4. Honest note (step 2.4), then "Where I started" with numbers.
5. The turning point: what you asked for or changed first, and what the first result got.
6. Day by day (or step by step) with dates and real numbers, closed with one short line.
7. What the tool or method does for you today, in plain words, no hype.
8. A copyable list of 9 to 11 steps for the reader; the last step is always "make it sound like you".
9. End with one link and one question.
10. Share it with a three-line post: the result, what's inside ("with my real numbers"), and an invitation.
- Pull every number from the source (X metrics, repo history, logs), never from memory.

## 3. Plain-text syntax (posts)
A post shows plain text only; Markdown is not rendered and shows as raw characters.
- Use: line breaks and blank lines, typed bullets ("- " or "• "), numbered lists ("1."), bare URLs, @handles and #hashtags.
- Never use: **bold**, _italic_, # headings, backticks or code fences, > quotes, tables, or [text](url) links (write the bare URL).
- No Unicode "bold" letters unless the user asks; they hurt readability and search.
- The Premium bold/italic toolbar shows only to other Premium users, so don't rely on it.
- Headings, bold, italic, quotes and tables belong in an X Article (see step 1), not a post.

## 4. Content rules
- Only facts from the user or their records. No invented numbers, results or quotes. Pull numbers from the source (X metrics, repo, logs) rather than typing them from memory.
- Leave out secrets, keys, session codes, tickets, client names and anything private.
- Match the user's own voice; show them the draft before handing off. If a draft reads too polished, rough it toward how they write.

## 4b. Natural voice (owner, 2026-12-08)
Drafts kept coming out stiff: correct, but not how a person talks. Write like the user explaining the thing to a colleague, then check every line against this list.
- Use contractions (I haven't, it's, won't). "I have not" and "It is" read like a spec.
- Open from the user's own work or a real moment ("I keep my model as the source for..."), not an aphorism or a definition.
- Translate the repo's or product's jargon into plain words. Say "a note saying which rule broke and where", not "a repair receipt that names the rule and the exact subject". Keep a product's own feature names only when the reader would search for them.
- Say why a feature matters to the user ("What I like is that it doesn't just trust the agent's drawing"), not only what it does. A feature list copied from a README is a spec sheet, not a post.
- No label lines standing in for sentences: "Limits are real.", "What I would look at:", "Honest note:". Lead in with a real sentence ("To be clear, I haven't run it yet.", "The parts I'd try first:").
- At most one "It's not X, it's Y" per post, and never two short sentences built the same way back to back.
- Vary sentence length. Mix short lines with normal ones; avoid strings of clipped declaratives.
- Prefer concrete verbs to abstract nouns: "put the two next to each other and the gaps are easy to point at", not "the gap between the two is something I can point at".
- Cut stacked qualifiers and filler (actually, really, truly, in order to, it is worth noting).
- Read-aloud test before showing the draft: read each paragraph as if saying it out loud. Rewrite any line the user wouldn't say. If the unslop skill is available, run it over the draft as a last pass, keeping every fact.

Example (archify intro, 2026-12-08):
- Stiff: "It is not a replacement for the model. It is a view I can check the code against." / "Limits are real. Automatic Mermaid parsing, hosted sharing and WYSIWYG editing are outside its scope."
- Natural: "My answer: as a check, not a replacement." / "It won't parse Mermaid for you, host your diagrams or let you edit them visually."

## 4c. Draft and self-review checks
Run these on the draft before the read-aloud test in step 7, then the step 4d ranker check.
- Copy-paste test: if a paragraph could be pasted into someone else's piece on the same topic, it's fluff. Cut it down to what only this piece has: your measurement, anecdote, counterargument or change of mind. If the whole draft fails, the problem is content, not wording; go back to the user's records for what's new.
- Connective test: where two short sentences sit side by side, try "because", "although" or "so" between them. If none fits without inventing a link, the pair isn't an argument. Rewrite or cut.
- One reader: picture one specific reader, and note what they already know and what they still need. The piece lives in that gap.
- A claim, not a subject: the opening thesis (step 2.1) is one claim someone could argue with.
- Specific over vague: no "studies show" or "experts agree". Cite the source or say it's your own view, and name who did what.
- AI tells: lists of three out of habit, ornate metaphors ("load-bearing", "connective tissue"), and words like "crucial", "pivotal" or "transformative". For "It's not X, it's Y", the step 4b limit of one per post applies. Keep hedges that mark real doubt; drop nervous ones.
- Opening and ending: the first sentence should make the reader want the second. End when the thought is complete, back on a concrete point. The closing question (step 2.10) stays; don't add a summary list or a quotable closer after it.
- Rewriting means reorganizing, not smoothing. After cutting, put back the life, then read it aloud (step 4b).
- Source: Addy Osmani, "Good writing, with or without an agent" (2026-12-08), https://x.com/addyosmani/status/2130198795678015606

## 4d. How the For You ranker reads a post (owner, 2026-12-12)
From the README of xAI's open-sourced feed code, https://github.com/xai-org/x-algorithm. Use it to check a draft, not to game the feed. Leave the weight numbers out of drafts and decisions; they change, and the README warns they scale each viewer's predicted chance of an action, not raw counts.
Added notes marked *unverified* come from one growth marketer's reading of X's published algorithm code (https://x.com/_sgarbini/status/2135661813052395989), not checked against the code; its weights and multipliers are left out. The user's standing rules stay on top: their own thinking first, in a plain systems-engineer voice, no follower-growth framing, and nothing goes out until the user approves the exact text.
- Each post is scored on how likely this particular viewer is to like, reply, repost, share, click or linger on it, and also how likely they are to block, mute or report it. Bait, outrage hooks and filler that annoy people cost reach, so the honest-note and natural-voice rules (steps 2.4 and 4b) help ranking too. Write for saves and sends rather than likes: before showing a draft, finish "Someone will send this to ___ because ___". *unverified*
- Each extra post from the same author in a viewer's feed is shrunk by a decaying factor. Prefer one strong post over a burst; space related posts out instead of posting them back to back. Background only, never a reason to post more: of the many posts scored each time someone opens For You, only a small share are shown. *unverified*
- Posts reach people who don't follow the author only at a discount, and so do replies and reposts, even from accounts the viewer follows. Write for a first-time reader: the opening lines must make sense to a stranger with no context; open with the problem or the number, not an announcement, and don't lean on an earlier post or an in-joke. *unverified*
- Replies build a relationship with the person answered; posts are what reach new readers. Many replies to strangers can be removed or marked as spam. Draft the user's own post before reply drafts, and offer to turn their best reply of the day into a post. *unverified*
- Background, not a target: replies between accounts that follow each other may carry more weight than replies from one-way followers. *unverified*
- Authors with few impressions get a lift toward a better position. A small account still gets a fair look, so put the real claim up front where that look lands. The first hours after posting, and the first views, decide how far a post goes. When the user picks the time, suggest the best piece at the start of their busiest hour. *unverified*
- Whether a post can be shown at all is decided separately, from the viewer's blocks, mutes and muted keywords and from labels on posts and accounts. Never write in ways that invite reports or blocks to "boost" engagement. A bad link, or replying too fast, can quietly hide an account from strangers. When reach drops, check the account labels at https://x.com/i/jf/under_the_hood before blaming the content. *unverified*
- Likes from a link opened in a chat don't count toward ranking; only likes from people who saw the post in their Home feed do. *unverified*
- A good post that flopped can be tried again, up to three times, as a rewrite with a new first line. A word-for-word repost within 48 hours, or one people have already seen, is removed. *unverified*

## History
- 1.7.0 (2026-12-24): folded ten For You ranking notes from a marketer's guide, marked unverified, into step 4d and changed step 2.8 on quoting spreading posts; includes the 1.6.0 step 4d, which had only been in the bot-local copy.
- 1.6.0 (2026-12-12): added step 4d, how the For You ranker reads a post, from xai-org/x-algorithm (owner t135u/t136u).
- 1.5.0 (2026-12-11): added step 4c, draft and self-review checks from Addy Osmani's article on good writing (owner card t519s2361).

## 5. Hashtags (owner, 2026-11-01)
- Every draft ends with hashtags, on their own last line after a blank line, never inside the body.
- Pick them from the post's own content: the main tools, topics or ideas it actually covers. Never add a tag for something the post doesn't discuss.
- Use 1 to 3 tags. Use CamelCase for multi-word tags (#ClaudeCode), with no spaces or punctuation inside a tag.
- Count the tags in the length check (280 characters without Premium).
- Show the tags with the draft so the user can change them before handing off.

## 6. Images (posts)
- A post can carry up to 4 images, or 1 video or GIF. Offer 1 to 4 images when they help the post; skip them for a short opinion post.
- Draw each image from the post's own content (a diagram, chart or key line), made with code, 1600x900 (16:9), following x-post-mobile-diagram. No invented data, no real people's faces, nothing private.
- Save the images next to the text file and send them with the draft, in the order they should appear.
- Neither hand-off route can carry images (checked 2026-12-08): the X draft card accepts only text and a reply target, and refuses `media` even when an image was uploaded with media_upload; the intent link has no image parameter. So before showing a card for a post with images, tell the user the image won't be attached, and offer the intent link so they can add the image in the composer before tapping Post.

## 7. Hand off
- Save a plain-text copy to a file first.
- Run the step 4b read-aloud test before showing the draft.
- Get the user's yes to the exact text before any hand-off; any edit needs a new yes.
- Text-only post or reply: call the X connection's create_posts with `text` (plus `reply.in_reply_to_tweet_id` for a reply). It never posts: it holds a draft card that shows the text only, with no Post button. Tell the user it goes out when they say "post it" in chat; then call create_posts again with exactly the same arguments. Without create_posts, use x-drafts draft_post.
- Post with images: build `https://x.com/intent/post?text=` plus the text URL-encoded with `urllib.parse.quote(text, safe='')` (add `&in_reply_to=<id>` for a reply), send it as a markdown link with the images attached in chat, and tell the user to add the images in the composer, then tap Post. If the encoded link is too long for the browser to open, send the text file and ask them to paste it into the composer.
- Article: follow the x-article skill.
- Never say it was posted until the post is confirmed (create_posts returns its id, or the user says they posted it). Link it as `https://x.com/i/status/<id>`.
