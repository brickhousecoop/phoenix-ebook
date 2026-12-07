# Setting up a new publisher

What a publisher gives us so their readers' favourite posts can be made into ebooks on the website, and what we do with it. Send the first two sections to the publisher; the last is for whoever runs the site.

Nothing here changes the publisher's website or readers' experience. We only read posts, and only the ones someone asks for by address.

## What we need from every publisher

| What | Why |
|---|---|
| The publication's name | Shown on the website and in the book's front matter. |
| The address readers use, with and without `www` (like `example.com`, `www.example.com`) | People paste their post addresses; we recognise the blog by them. Give the public one first. |
| The email addresses of the people who may build books | Each person gets a sign-in; they build only from the blogs they've been given. |
| Which lines should never appear in a book | See [What a book leaves out](#what-a-book-leaves-out). |
| Which photos can't go in an ebook | See [What a book leaves out](#what-a-book-leaves-out). |
| The secret (below) | How we read their posts. |

The secret is a password-like string. Share it privately (a password manager's share, or another private way we agree on), not in email or chat if you can avoid it. We store it encrypted and never show it again, not even to the people who build books.

## Ghost

We need the **Admin API key** and the **API address** of one custom integration in their Ghost site.

1. Someone who can manage the site's integrations (usually the **Owner** or an **Administrator**) signs in to Ghost Admin (`https://their-site/ghost`).
2. Open the **Integrations** screen in Ghost's settings (searching settings for "integrations" jumps straight to it) and choose **Add custom integration**. Name it something recognisable, like `Phoenix ebooks`.
3. The integration's page shows two keys and an API URL. We need:
   - the **Admin API key**: an id and a secret joined by a colon, `id:secret`. It is **not** the Content API key, which is a separate key on the same screen, has no colon and only reaches public content;
   - the **API URL**: usually the Ghost address, like `https://their-site.ghost.io`. Ghost says a site's admin domain "can be different to your main domain", so copy it as shown rather than using the address readers know.
4. Send us the Admin API key privately and the API URL however you like (it isn't secret).

![A Ghost custom integration's settings: Title, Description, then the Content API key, the Admin API key and the API URL. The three values are covered with black boxes here; Ghost shows them in full.](images/ghost-integration.png)

The Admin API key is the second box; the API URL is the third. Don't send the Content API key.

Ghost's own guide to custom integrations and the Admin API is at <https://docs.ghost.org/admin-api>. It describes the two keys and says "Your admin domain can be different to your main domain".

**What the key can do.** In our use, an Admin API key reads paid and members-only posts and drafts, which the public Content API key can't, and Ghost's Admin API lets it change posts too. We only ever read, and we only fetch posts someone asks for by address, but the key isn't limited to that, so treat it as a password.

**Taking it back.** Ghost says "You can regenerate the Admin API key any time, but any scripts or applications using it will need to be updated." Regenerating the key, or deleting the integration, stops our access: the next build says the key was rejected. Send us the new key to carry on.

## WordPress

We don't use a WordPress login. We need a **private full-text feed**: an RSS feed that carries each post's whole text, including paid posts, at an address only we know. Defector's, from their platform, looks like `https://defector.com/feed/<long id>?key=<key>`.

We need:
- **The whole feed address.** It is the secret: both the id in the path and the `key` are part of it. If your feed puts its token somewhere else, give us the address as it works for you.
- **The public site address** (like `https://example.com`). The feed must be on the same site.
- **The site's time zone** (like `America/New_York`). Feeds give dates in UTC, and books show dates as readers saw them.

The feed must:
- have each post's full text in `content:encoded`, not just an excerpt;
- list every co-author, with categories and tags;
- answer a request for one post by adding `name=<the post's slug>` to the address (a post that doesn't exist should answer 404), and reach back as far as the posts you want in books.

Without a feed like this we can't read the site, because the public feed and REST API give only excerpts of paid posts. If you don't have one, ask your platform provider whether they can make a private full-text feed.

Optional, but they make books better:
- **Categories that don't belong in a book** (podcasts, puzzles, games). We skip these and report each skipped post.
- **A public image-details API** that gives each image's credit and alt text, if the site has one. Feeds carry neither.

## What a book leaves out

The publisher decides what's removed from their books; we don't make editorial calls for other publishers. Every blog starts with the shared cleanup, which removes common things like subscribe boxes, share buttons and calls to action. Beyond that, tell us:

- **Lines or sections to remove** (sales pitches, "subscribe to read the rest", comment invitations, plugs for a shop or campaign), with an example post for each. Say which should be kept, too: a book notice or "read the rest here" line may be wanted.
- **Buttons or links** that only make sense on the website.
- **Photos whose rights don't cover ebooks** (for example a photo agency's pictures), and how to recognise them: a credit, a caption phrase or a file name. Those are left out and reported.

If you'd like, we can read through your published posts first and suggest the list for you to confirm. Without a list, the first books show what's left, and we fix it together.

## For whoever runs the site

When the publisher has sent everything:

1. **Add the blog** on your own computer, where the master key and database connection are (the key is asked for at a prompt, never on the command line). For Ghost:
   ```bash
   .venv/bin/python scripts/store_admin.py blog add "Their Name" \
       --url https://their-site.ghost.io \
       --hosts their-domain.com,www.their-domain.com,their-site.ghost.io \
       --short-name theirname
   ```
   For WordPress add `--platform wordpress-feed`, use the public site as `--url` and give the feed address at the key prompt. If the hosts need changing later: `blog hosts theirname host1,host2`.
2. **Add their people and give them the blog:** `user add person@example.org`, then `grant person@example.org theirname`. Send each generated password privately. A new user has no blogs until granted.
3. **Check:** `blog list` and `users`, then build a small book (5–10 posts) from the blog, yourself first.
4. **Cleanup file:** if the first book shows lines the publisher wants gone, add `phoenix_ebook/sites/<name>.toml` (what it can hold is in `_defaults.toml` and `hellworld.toml`; a WordPress blog also needs its `timezone`, see `defector.toml`). It needs a deploy.
5. **Try a big book** (100 posts) before they do: the website's build limit is 800 seconds, and image-heavy blogs take longest. Hell World's 100 posts took under 7 minutes and 147 MB.

The full list of commands is in [Users, blogs and keys](website-setup.md#users-blogs-and-keys). How a WordPress feed is read is in [ADR 0005](adr/0005-wordpress-posts-from-private-full-text-feed.md).
