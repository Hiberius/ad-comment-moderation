<p><a href="#install"><picture><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Let your agent judge the comments. A sheet with three comments. Check my profile is stamped Hide, Shipping took ages is stamped Keep, and the rubber stamp is coming down on Win a free phone."></picture></a></p>

# Moderate the comments under your Facebook and Instagram ads

A skill for your AI agent. It reads the comments under an ad, says which ones are spam and why, and leaves an honest complaint where it is.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: Give your agent the comments, one or a whole file. It gives each one a verdict, and the reason. Nothing is hidden until you say so."></picture></p>

```bash
npx skills add Hiberius/ad-comment-moderation
```

Works with Claude Code, Claude Desktop, Codex, Cursor and any agent that reads a `SKILL.md`. Python 3.8 or later, no dependencies, no network calls, 48 tests, MIT.

## What it hides and what it keeps

Most "hide Facebook comments" scripts hide everything new. That buries genuine questions
and honest criticism along with the spam.

Under an ad this costs money. Link drops send the traffic you paid for to a competitor,
scam replies impersonate you to people who just gave you their number, and
both sit under the ad for as long as it runs.

## What it does

| Command | What you get |
|---|---|
| `test` | A dry run over one comment or a CSV of them, with the deciding rule and its reason |
| `rules` | The starter rule set as JSON, ready to edit |
| `explain` | Every rule that ran, in order, and why each one did or did not match |

There are seven kinds of rule (`keyword`, `regex`, `link`, `contact`, `emoji_spam`,
`min_length`, `author_allow`), each with an action (`hide`, `flag`, `allow`) and a priority.

## How it works inside

<p><picture><source media="(max-width: 767px)" srcset=".github/how-phone.webp"><img src=".github/how.webp" width="100%" alt="The comments are on the post behind the ad, not on the ad: the ad, resolve, page post, comments, allow rules, seven kinds, hide, keep"></picture></p>

## Every verdict states a reason

```bash
python3 scripts/modrules.py test templates/comments.example.csv
```
```
WOULD HIDE             Buy cheap followers at crypto-x(dot)com now
                       Links: contains an obfuscated link: 'crypto-x(dot)com'
WOULD HIDE             🔥🔥🔥🔥🔥🔥🔥
                       Emoji flooding: carries 7 emoji, threshold 6
WOULD HIDE             check my profile
                       Known spam and scam phrases: matched the term 'check my profile'
WOULD KEEP             Honestly the last bag was stale and shipping took nine days.
WOULD KEEP             Servizio PESSIMO non comprate qui

10 comment(s): 6 would be hidden, 4 kept
This is a dry run. Nothing was sent anywhere.
```

The two complaints stay visible, because no rule matches them.

## Where ad comments actually live

The thing that stops most people before they start: a comment on your ad is attached to
the **page post** behind the creative, not to the ad. For a dark post, that post exists,
is reachable, and never appears on your page.

```
ad ──► adcreative ──► effective_object_story_id ──► "{page_id}_{post_id}" ──► /{post_id}/comments
```

One post often backs many ads, so you moderate the post, not the ad. Instagram comments on
the same creative are a separate thread reached through the Instagram media id.

## Allow rules run first, always

If a hide rule with a higher priority could win, the allow list would protect nobody. This
ordering is why a customer cannot be hidden by a rule someone added in a hurry.

## Dry run, then flag, then hide

`flag` records a verdict and writes nothing anywhere. Add every new rule as `flag`, let it
run for a day on real comments, read what it caught, and only then switch it to `hide`.
Skipping that is how a moderation tool hides its first customer.

## A working implementation

[CommentHide](https://github.com/Hiberius/commenthide-facebook-comment-moderation) is the
complete tool: a single Cloudflare Worker with D1, a dashboard, a dry-run inspector and
one-click undo, MIT. This skill is the reasoning behind it, usable on any stack.

## Install

One skill:

```bash
npx skills add Hiberius/ad-comment-moderation
```

Or all ten, from inside Claude Code:

```
/plugin marketplace add Hiberius/hiberius-skills
```

## Documentation

- [`SKILL.md`](SKILL.md): the skill itself, what the agent reads
- [`references/rule-design.md`](references/rule-design.md): the seven kinds, ordering, tuning for lead gen, competitor poaching, false positive discipline
- [`references/meta-graph-comments.md`](references/meta-graph-comments.md): dark posts, hide against delete, pagination, rate limits, token handling

## Related skills

- **[whatsapp-receptionist-builder](https://github.com/Hiberius/whatsapp-receptionist-builder)**: the other side of a Meta presence: the conversation
- **[invisible-text-forensics](https://github.com/Hiberius/invisible-text-forensics)**: what can be hidden inside a comment you feed to a model
- **[cpa-profit-ops](https://github.com/Hiberius/cpa-profit-ops)**: the campaigns whose comments these are

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=ad-comment-moderation) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. If you would rather not think about comments at all, we run Facebook and Instagram ads for businesses.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=ad-comment-moderation)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Contributing

Issues and pull requests are welcome.

## License

MIT.
