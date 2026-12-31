# SEO skill for Claude Code and other coding agents

Your agent checks your live site, takes the most serious SEO problem and fixes it in your code. One problem, one small pull request. You decide, and you merge.

Free, no key and no account.

## Install

**Claude Code,** in your terminal:

```sh
claude plugin marketplace add contentvitals/seo-skill
claude plugin install contentvitals@contentvitals
```

This adds the skill and our [MCP server](https://contentvitals.ai/docs/mcp), which does the checks.

**Other agents** that read [Agent Skills](https://agentskills.io): copy the folders in [`skills`](skills) to where your agent looks for skills. It works without the MCP server too, through our [API](https://contentvitals.ai/docs/api). We've only tried it with Claude Code.

## Use it

Open the repo of your site and ask:

```text
Fix the most serious SEO problem on example.com
```

Or start it yourself with `/contentvitals:fix-seo example.com`. You can also ask about one thing:

- Why isn't example.com/pricing in Google?
- Is the structured data on this page right?
- Which pages should link to /pricing?
- Can ChatGPT read my site?

## What it looks for

- Pages that don't open, or that tell Google to stay away
- Canonical addresses that point to the wrong page
- Titles and descriptions that are missing, repeated or too long
- Missing main headings and alt text
- Mistakes in the sitemap and robots.txt
- Structured data that misses what Google requires, or that Google retired
- Pages that mention another page without linking to it

It works best when your pages are files in the repo, as with Astro, Next.js, Hugo and similar. With text from a CMS, it tells you what to change instead, or you set up a file for that first.

## Titles from a CMS

Do your titles come from Sanity, another CMS or your own admin? Then ask once:

```text
Set up seo.yaml for example.com
```

Or start it with `/contentvitals:set-up-seo-file`. Your agent adds a file to your repo that your site reads before the CMS. It starts empty, so nothing changes on your site. After that, titles, descriptions and meta tags can change with a pull request, by your agent or by [ContentVitals](https://contentvitals.ai/cms-seo). [How the file works](https://contentvitals.ai/docs/seo-file).

Without the plugin, give your agent this link: <https://github.com/contentvitals/seo-skill/blob/main/skills/set-up-seo-file/SKILL.md>

## What it doesn't do

- **It doesn't write articles** or look up keywords.
- **It doesn't make things up.** No invented ratings, numbers or facts.
- **It doesn't merge or deploy.** It's told to wait for your yes before it commits, but what it may do in your repo depends on the access you gave your agent.
- **It doesn't promise more visitors.** It can see that a problem is gone. If that brought clicks takes weeks of Search Console data. A free [ContentVitals account](https://contentvitals.ai/coding-agents) measures that for new titles and some links, and says so when there isn't enough data. It's in beta, with a limited number of places.

## What we see

Your agent sends us the address to check, and we visit it. We don't store who asked. Your code stays with you and your agent. More in our [privacy policy](https://contentvitals.ai/privacy).

## Problems and ideas

Something wrong or missing? [Open an issue](https://github.com/contentvitals/seo-skill/issues).

[MIT](LICENSE)
