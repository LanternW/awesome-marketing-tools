# Contributing

Thanks for helping improve Awesome Marketing Tools. This list is hand-curated, so every suggestion is reviewed against the criteria below before it is merged.

## Inclusion criteria

A tool can be listed when all of the following are true:

- The product is live and actively maintained.
- It has a free plan, an open-source licence, or public pricing on its website.
- It helps marketers or founders do marketing work, and fits one of the existing categories. Developer-only tools that do not serve a marketing job are out of scope.
- It is not already listed. Each product gets one entry, in the single category that fits it best.
- The submitter discloses any affiliation with the tool, such as working for the company, being paid by it, or being one of its partners or sponsors.
- The link is the vendor's canonical homepage or GitHub repository, with no query string. Affiliate, referral, and tracking links (for example `ref=`, `via=`, `aff=`, or `utm_` parameters) are not accepted.

Listings cannot be bought. Sponsorship, partnership, or payment of any kind does not affect whether a tool is listed or where it appears, and no entry carries a sponsor or partner badge.

### Agent-ready flag

An entry gets the Agent-ready flag only when the tool has a public API, an official MCP server, or an official CLI that an AI agent can use. List only the surfaces that exist, in the order API, MCP, CLI, and link to the vendor's documentation for each one in your pull request description. Community-built servers and wrappers do not count.

## Entry format

Each entry is one line:

```md
- [Tool Name](https://canonical-url) - One-line neutral description.
```

For an Agent-ready tool, add the flag after the description:

```md
- [Tool Name](https://canonical-url) - One-line neutral description. Agent-ready (API, MCP, CLI).
```

The description must:

- Be 14 words or fewer, start with a capital letter, and end with a period.
- Say plainly what the tool does, based on the tool's own website or README.
- Avoid marketing language and superlatives, such as "best", "leading", "powerful", or "#1".
- Leave out benchmark claims, detection or accuracy rates, and pricing you cannot see on the vendor's page.

## Pull request process

1. Add one tool per pull request.
2. Place the entry in the right category, in alphabetical order by name. Ordering ignores case and a leading "The".
3. Title the pull request "Add <Tool>", for example "Add Plausible".
4. Fill in the checklist in the pull request template.

To change or remove an existing entry, open a pull request that explains why, for example a product that shut down, a domain that moved, or a description that is no longer accurate.
