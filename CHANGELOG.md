# Changelog

## 0.1.1 (2026-12-05)

These changes agree with Vois Studio 2.6.5. See the [Vois Studio changelog](https://vois.so/changelog?utm_source=github&utm_medium=article-narrator&utm_campaign=oss).

- If Vois Studio cannot examine a paid plan online, `vois-cli status` gives `next_action: "connect_and_retry"`, and a command gives `data.reason: "plan_unconfirmed"`. Then `article-narrator build` shows the `message` from `vois-cli status`. If there is no message, it tells the user to connect to the internet. It does not show a purchase link. Before, it showed the pricing page to a user who has a paid plan.
- When `vois-cli status` gives `register`, `article-narrator build` reads `vois-cli license status`. If `access` is `validation_unavailable` or `verification_required`, `article-narrator build` shows the `message` of Vois Studio, for example for a deactivation that is not complete. If `access` is `unregistered`, it tells the user to do the registration in Vois Studio, or to activate a license key. It does not show a purchase link.
- When `vois-cli status` gives `next_action: "contact_support"`, `article-narrator build` stops before it generates audio. This also applies when the plan has CLI access and export credits.
- The pricing link that `article-narrator build` shows when `vois-cli status` has no `purchase_url` has the tags of this repository.

## 0.1.0

- `article-narrator build` speaks new and changed posts with Vois Studio through `vois-cli`, and writes one MP3 file for each post with ffmpeg.
- The posts can be Markdown, MDX or HTML files, or the published posts of a WordPress site.
- The spoken text keeps only the prose. It removes code, tables, URLs and images, and it writes numbers and symbols as words.
- A content hash for each post in the manifest. The next build renders only the new and changed posts.
- `article-narrator status` and `article-narrator text` show the condition and the spoken text of the posts, without Vois Studio.
- The `<article-narrator>` player: a web component with no dependencies and no tracking, with labelled controls and keyboard support.
- Recipes for Astro, Next.js, Hugo and WordPress, with a plugin for WordPress, and an Astro example with two posts.
