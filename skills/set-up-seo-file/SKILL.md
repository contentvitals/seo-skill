---
name: set-up-seo-file
description: Sets up a seo.yaml file in a website's repo, so titles, descriptions and meta tags that come from a CMS or a database can change with a pull request. Use when someone wants to set up seo.yaml or the ContentVitals SEO file, or when the titles of a site come from Sanity, Contentful, WordPress as a headless CMS, a custom admin or a database and they want to change them from the repo. Not for writing new titles, and not needed when titles are already written out in the repo.
license: MIT
---

# Set up seo.yaml

The site looks in `seo.yaml` for the path of the page, and uses the texts there before those of the CMS. You add the code that does that, once. After it, a new title is a one-line change that ContentVitals, an agent or a person can make.

**The rule that matters most:** a page that isn't in the file stays exactly as it is now. You start with an empty file, so the first deploy changes nothing.

## 1. See if it's needed

Make sure that this repo makes the site: find the site's name or a shared text of the live home page in the code. If the code isn't here, as with a hosted WordPress, Webflow or Wix site, say so and stop.

If the site has several languages, see how they differ in the address. Each needs its own path, like `/pricing` and `/es/pricing`. The file can't tell them apart when they share one: with `?lang=es`, with a cookie, or with a domain for each language from the same code. If that is the case, say so and stop.

Then see where titles come from. If all of them are written out in the repo, the file isn't needed: say so and stop. If only some come from a CMS, it is needed, and it should then work for all public pages. If there is a `seo.yaml` or `seo.yml` already, read how the site uses it and only add what is missing.

## 2. Find every place that writes the head

This is where it goes wrong, so take your time. Many sites write these tags in more than one way: a helper for most pages, and by hand in the template of blog posts or legal pages.

Search the layouts, templates and helpers for `<title`, `og:title`, `twitter:title`, `name="description"` and what your framework uses for them. Make a list of the kinds of pages, such as home, post, category, guide and docs, and for each one where its title and tags are written. Open one live page of each kind and compare: what you see there has to match what you found in the code.

Pages with `noindex`, an admin or a login don't need it.

## 3. The format

```yaml
/blog/git-hooks:
  title: "Git hooks: 7 examples you can copy"
  description: "Run tests before each commit, check messages and more."
  meta:
    og:image: "https://example.com/images/git-hooks.png"
```

- The key is the path, without the domain and without a slash at the end. The home page is `/`.
- It is the path that visitors see, with the language if the address has it: `/es/pricing`. A main language without one in its address has none here either, also when the code has a `[locale]` for it.
- It is written as people read it: `/es/guía`, not `/es/gu%C3%ADa`.
- `title` is the whole title, exactly as it is in the `<title>` tag. The site adds nothing to it, no name and no ending, and doesn't cut it.
- `description` is used as it is too.
- `meta` has other tags by name, such as `og:image` or `twitter:card`. Names that start with `og:` or `article:` are a `property`, others a `name`. It isn't for tags that belong to the whole site, like `viewport` or a Google verification.
- Everything is optional. Keep this format: ContentVitals reads it.

Put the file next to the code of this site: the main folder, or the folder of the site in a repo with several. Start it with only a comment that says what it is for and that it comes before the CMS. An empty file has to work.

## 4. Use it

Short examples for Next.js, Astro and Rails are at https://contentvitals.ai/docs/seo-file. They show the idea. Where they differ from the rules here, follow the rules, and write it in the way this repo already works.

- **One place that reads the file,** used by every place from step 2. Prefer the point they all go through. That is often the layout, even when each page writes its own tags. When there is none, change each of them.
- **The new title also goes in `og:title`, `twitter:title` and `<meta name="title">`,** and the description in `og:description` and `twitter:description`, unless `meta` says something else. Only where the page has those tags now.
- **Add what the file asks for.** A description or a tag under `meta` that the page doesn't have yet is added.
- **Replace tags, never add a second one.** When a page has a tag several times, such as `article:tag`, one entry replaces them all. `og:image` doesn't change `twitter:image`.
- **Only the path counts.** `/blog?page=2` uses the entry of `/blog`.
- **Decode the path before you look it up.** Browsers send `/es/guía` as `/es/gu%C3%ADa`. Rails gives you the second one in `request.path`, and so does Next.js up to version 15 in `params`. Do it also when no address has an accent today.
- **Read the file once,** when the site builds or starts, not on every request. In development, a restart may be needed.
- **A mistake in the file has to be noticed before it goes live:** broken YAML, a key that isn't a path or ends with a slash, an unknown field, an empty text, or the same path twice. Many YAML readers silently keep the last of two. Find out what really stops a deploy in this repo: a test only helps when the deploy waits for it. Otherwise read the file in the build or when the site starts.
- **The file has to be there in production.** Look at the Dockerfile, `.dockerignore`, and what a serverless build takes along.
- **Look at what a deploy sets off.** Say so if pages are cached for longer than a deploy, or if changed templates tell search engines that many pages changed.
- Don't touch the CMS, its fields or its data. Change no title, no structured data, no alt text and no other tag.

## 5. Prove it

1. Before you change the code, save the title and all meta tags of one page of each kind, from the site on your computer.
2. With the empty file, they have to be exactly the same.
3. Add one entry for a page of each kind, with a title, a description and one `meta` tag. Each page has to show them, once each. Put a quote, a colon and an `&` in one of them.
4. With several languages, do the same for one page in each language. The same page in the other languages has to stay as it was.
5. If the site has addresses with accents or another alphabet, do it for one of those too. If not, test the code that looks up the path with `/es/gu%C3%ADa`.
6. Take those entries out again.

Add tests in the way the repo already tests things: a page in the file, a page that isn't, and the real file can be read. Run the checks of the repo.

If the CMS needs a key you don't have, use a small local stand-in with the texts of the live page, and say that you did. On your computer, `robots` and the domain in addresses can differ from the live site.

If you can't run the site at all, say so. Then test the code that writes the tags by itself, and tell the owner what nobody has seen working yet.

## 6. Ask, then open one pull request

Show the owner the changes, which kinds of pages use the file, and which don't. **Wait for their yes** before you commit, push or open anything. Follow the repo's rules for contributors, also for the branch it goes into.

In the pull request, say that nothing changes on the site yet, and how to check that after the deploy. Don't merge and don't deploy.

Tell the owner two things:

- For a page in the file, the SEO fields in the CMS do nothing. The people who write there should know.
- With a ContentVitals account, "Pages from a CMS" in the settings of the site says if it finds the file, and once it has pages, which of them show its texts. If you have the tool `get_seo_file`, it says the same.

If you saw other problems on the way, such as a page with the wrong title, name them in your answer. Don't solve them here.
