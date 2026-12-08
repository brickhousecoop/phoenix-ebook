# Adding a publisher to the website

For whomever runs the site. When a new Ghost or WordPress publisher has sent what [What we need from a new publisher](publisher-onboarding.md) asks for (that page is the one to share with them), this is what you do with it.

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
