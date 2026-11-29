# Writing a post on myhulq.com/blog

Easiest: tell Claude the post (typed, voice note, or a Google Doc) and say "publish it on the blog".

To do it yourself on github.com:

1. Open github.com/MyHulQ/myhulq.com, go into the `_posts` folder, click **Add file > Create new file**.
2. Name it `YYYY-MM-DD-short-title.md`, for example `2026-12-05-why-hap.md`.
3. Start the file with this block, then write the post below it in plain text:

```
---
title: Why we never chase happiness
author: Raji
description: One line that shows under the title and in the blog list.
---

Your post starts here. Leave an empty line between paragraphs.

> A line starting with > shows as a highlighted quote.

## A sub-heading starts with ##
```

4. Click **Commit changes**. The post is live at myhulq.com/blog in about a minute.

Discussion: every post ends with a "Discuss this post" button. It opens the community group (groups.google.com/g/myhulq-community). To point it at the post's own conversation, start a conversation in the group with the post's title, copy its link, and add `discussion: <link>` to the post's top block.

To keep a post unpublished, put it in a `_drafts` folder instead of `_posts`.
To add a photo, upload it into `assets/img/` and write `![what the photo shows](/assets/img/photo.jpg)`.
