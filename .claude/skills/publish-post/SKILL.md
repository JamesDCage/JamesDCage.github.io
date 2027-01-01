---
name: publish-post
description: Add, edit or remove a post on James's blog. Use when James gives a draft, a claude.ai artifact link, photos or a YouTube link and wants it on the blog, or asks to change an existing post.
---

# Publish a post

1. **Get the draft.** It may be pasted text, a file, or an artifact link (read it with the
   artifact tools). Treat an artifact as a draft: take its words, images and layout ideas, not
   its CSS, scripts or page wrapper.
2. **Use only James's words.** Follow "James writes every word" in `CLAUDE.md`. Copy his text
   exactly. Point out possible typos, doubtful facts and anything missing (title, overline,
   summary, caption, image description, tags), but never write or suggest the wording unless
   he explicitly asks. Leave missing items out; do not draft them.
3. **Add the images** to `posts/images/` as `<slug>-<name>.jpg`. Save embedded (data:) images as
   real files. Look at each one before choosing its size. Check that photos carry no GPS data,
   because the repo is public.
4. **Write `_src/posts/<slug>.html`**, with a slug like `2026-05-11-short-title`. Never rename
   the file of a published post: that breaks its link.
5. **Build:** `python _src/build.py`. Fix every problem and tell James about every warning.
   "NEEDS JAMES" means text only he can supply: pass it on, never fill it in.
6. **Look at it** in a browser at 1440px and 390px wide: the post, and the home page.
7. **Show James** the result: at http://localhost:8000 when working in his local copy,
   otherwise as screenshots from a branch. The live site is `master`: publish there only
   after James approves.

When James corrects something that would apply to future posts, add it to "House style" below.

## Article

The wording in these examples shows what each setting is for. Real wording comes from James.
Without his text, leave out `overline`, `summary`, `image_alt` and captions, and use
`tags = []`. A title is always needed, so ask him for it.

```html
+++
title = "$17 Music Collection"
overline = "From the archive"
summary = "One or two sentences for the home page and link previews."
date = 2010-11-21
tags = ["Music"]
image = "2010-11-21-cd-collection.jpg"
image_alt = "What the picture shows, for people who can't see it"
lead = "beside"
# optional
originally = "Originally published on ..."
focus = "center top"   # the part of the photo to keep when it is cropped
+++
<p>The text, as plain HTML.</p>
{{ figure("photo.jpg", "description", "optional caption", "wide") }}
```

- `lead`: `wide` (banner photo above the title), `beside` (modest, next to the title: album
  covers, book jackets, portraits) or `none` (image appears only on the home page).
- On phones, a `beside` image becomes a banner when it is square and at least 1000px wide.
  The build decides. Only if James asks, override it with `phone = "small"` or
  `phone = "banner"`.
- A `wide` photo is a banner in its post, and on the home page while the post is the newest.
  Use one at least 1600px wide (2000px is better). Keep the whole photo; do not crop
  it first. The browser crops it to fit: 2:1 on desktop, 16:10 on tablets, and on phones
  square in the post and 4:5 on the home page.
- `focus` picks the part to keep: `left`, `right`, or across and down, like `"70% 40%"`.
  Look at the photo and set it for every banner. On the home page the title card covers the
  lower left, or the bottom on phones, so nothing important should be there.
- Figure sizes: `normal`, `wide`, `small-left`, `small-right`.
  Wrap several in `<div class="gallery">` for a grid.
- A tag only shows on the menu if `_src/site.toml` lists it. Menu tags: Reviews, Videos.

## Video

Settings only, no text. `video` is the 11-character YouTube ID.

```html
+++
type = "video"
title = "The caption"
date = 2025-04-13
tags = ["Videos"]
image = "2025-04-13-at-the-quarry.jpg"
image_alt = "Aerial view of a quarry"
video = "AlmsB8fdXVk"
+++
```

## House style

- Album covers and book jackets are never full width on tablets or desktop. On phones, a
  square cover may be.
- A "Photo: ..." line about the lead photo goes in caption style: `<p class="photo-note">`.
