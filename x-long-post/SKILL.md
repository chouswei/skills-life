---
name: x-long-post
description: >-
  Use when the user wants a long X post (Premium, up to 25,000 characters) or an
  X Article written and made ready to publish. Covers the account check, the
  structure that holds readers past the "show more" cut, content rules, closing
  hashtags, images, and the hand-off link the user taps to post.
metadata:
  pattern: workflow
  version: "1.4.0"
---
# X long post

## 1. Check the account and pick a format
- Load x-api-mcp-guide, then call get_users_me with `user.fields=subscription_type`.
- No Premium: the cap is 280 characters. Offer a short version or a thread instead.
- Premium or Premium+: a long post is plain text with line breaks.
- Use an X Article only when the user wants headings, bold or images. Articles are written by hand in the x.com Articles editor; no link can prefill one.

## 2. Structure
These patterns come from one long post that did well. They are a starting point, not a law.
1. Open with a one-line thesis, a bold belief. No title, no preamble.
2. Next, one vivid image that makes the idea concrete.
3. Then an "it's not X, it's Y" reframe, ideally before the "show more" cut, so the visible part makes people tap.
4. Short paragraphs, one idea each, with a blank line between them.
   - When the post lists parallel items (steps, tools, reasons), write them as bullets, one per line, each starting with "- " or "• ". Keep the surrounding prose as paragraphs.
5. Personal, first-person voice. Lowercase is fine if that's how the user writes.
6. Quoting a post that is already spreading borrows its audience.
7. For a how-to, use 3 to 6 short headed parts (this earns bookmarks), then end with a one- or two-sentence takeaway.

## 3. Plain-text syntax (posts)
A post shows plain text only; Markdown is not rendered and shows as raw characters.
- Use: line breaks and blank lines, typed bullets ("- " or "• "), numbered lists ("1."), bare URLs, @handles and #hashtags.
- Never use: **bold**, _italic_, # headings, backticks or code fences, > quotes, tables, or [text](url) links (write the bare URL).
- No Unicode "bold" letters unless the user asks; they hurt readability and search.
- The Premium bold/italic toolbar shows only to other Premium users, so don't rely on it.
- Headings, bold, italic, quotes, tables and images belong in an X Article (see step 1), not a post.

## 4. Content rules
- Only facts from the user or their records. No invented numbers, results or quotes.
- Leave out secrets, keys, session codes, tickets, client names and anything private.
- Match the user's own voice; show them the draft before handing off.

## 5. Hashtags (owner, 2026-11-01)
- Every draft ends with hashtags, on their own last line after a blank line, never inside the body.
- Pick them from the post's own content: the main tools, topics or ideas it actually covers. Never add a tag for something the post doesn't discuss.
- Use 1 to 3 tags. Use CamelCase for multi-word tags (#ClaudeCode), with no spaces or punctuation inside a tag.
- Count the tags in the length check (280 characters without Premium).
- Show the tags with the draft so the user can change them before handing off.

## 6. Images (posts)
- A post can carry up to 4 images, or 1 video or GIF. Offer 1 to 4 images when they help the post; skip them for a short opinion post.
- Draw each image from the post's own content (a diagram, chart or key line), made with code, 1600x900 (16:9). No invented data, no real people's faces, nothing private.
- Save the images next to the text file and send them with the draft, in the order they should appear.
- The post link can't attach images, so tell the user to add them in the composer before tapping Post.

## 7. Hand off
- Save a plain-text copy to a file first.
- Long post: build `https://x.com/intent/post?text=` plus the text URL-encoded with `urllib.parse.quote(text, safe='')`, and add `&in_reply_to=<id>` for a reply. Send it as a markdown link. If the encoded link is too long for the browser to open, send the file and ask the user to paste it into the composer.
- Article: give the paste-ready text with the image spots marked, plus images drawn with code (a 1600x900 cover, and a diagram if a flow is central).
- Never say it was posted. The X tools can't publish, so the user taps Post.
