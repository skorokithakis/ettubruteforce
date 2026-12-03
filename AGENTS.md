# Et tu, Brute Force

## What this is

A joke website, live at https://www.ettubruteforce.org. It is a parody of an urgent
government security advisory, and it announces that the Caesar cipher is broken.

The Caesar cipher has been broken for about 1,200 years. That is the joke: the page
treats old, obvious news with the breathless and vague tone of a modern cryptography
scare.

## Background

In early December 2026 there was a lot of public alarm that cryptography was broken:

- A United States government advisory told system owners to move to post-quantum
  cryptography immediately. It gave almost no detail about why.
- A cryptography engineer published a blog post that read between the lines of the
  advisory to work out what it meant: https://words.filippo.io/nsa-advisory/
- The chief executive of a large network company answered worried questions on social
  media (banks will be fine, gold bars are heavy and awkward).
- An artificial intelligence company had earlier made a vague announcement of the same
  kind.

The page copies that whole format: a vague advisory, a commentary that decodes it,
actions, and frequently asked questions. It adds a working exploit.

## Rules for the joke

- **The target is the style of the announcements, not their truth.** The page must never
  claim or imply that a real cryptography alarm is false. The real break may be real.
- **Never call out the joke.** The page does not label itself as satire, and it has no
  disclaimer and no "is this serious?" question. Both existed and were removed on
  purpose. Do not add them again.
- **Thin disguise.** The page uses stand-ins, not real names of present-day agencies,
  companies or persons. No real seals or logos.
  - "No Such Agency" is the agency. Never write its initials.
  - "Anthropoid" is the artificial intelligence company, and "Claudius" is its model.
  - "Cloudflair" is the network company.
  - "Gaius Entropius" writes the commentary. The name and the sign-off must not echo the
    real author; an earlier name was too close. Keep him good-natured. The real post
    is careful work, and the parody borrows its structure, not its author's reputation.
- **Historical figures keep their real names**: Caesar, Augustus, al-Kindi.
- **The facts about the cipher must be correct.** The audience is people who will check.
  The page is deadpan, and every number in it is real:
  - 25 usable shifts, about 4.64 bits of key.
  - Caesar used a shift of 3. Augustus used a shift of 1.
  - The classical Latin alphabet had 23 letters.
  - The Gallic Wars started in 58 BC. Caesar died on 15 March 44 BC, which is where the
    identifier CVE-0044-0315 comes from.
  - Al-Kindi wrote the first known description of frequency analysis in the 9th century.
    The page uses 850 as a nominal date.
  - The Vigenère cipher was first broken in public in 1863.
- **Two voices.** The advisory is stiff, official and vague. The commentary is a personal
  blog post in the first person. Do not mix them.
- The copy contains "1,176 years" in several places. That number is correct for 2026
  only. The counter in the summary box is live.

## How it is built

- One file, `index.html`, with inline CSS and JavaScript. No dependencies, no build
  step, no external requests, no analytics, no tests. Keep it that way.
- All prose is plain HTML and must be readable with JavaScript off. Only the counter and
  the demo need JavaScript.
- The demo tries all 25 shifts on the pasted text, scores each result against English
  letter statistics, and lists the most probable result first. It is English only, on
  purpose. It writes input and results as text, never as HTML.
- The page must have no horizontal scroll at a width of 360 pixels.
- Headings use sentence case. Identifiers have no abbreviations. Comments explain why.

## Hosting

- GitHub Pages serves the `main` branch from the root directory. A push to `main`
  publishes the site.
- `CNAME` holds the custom domain, `www.ettubruteforce.org`. Do not delete it. The
  `www` name is the canonical address, and GitHub Pages redirects the apex domain to it.
  GitHub writes to this file itself when the custom domain changes in the repository
  settings, so fetch before you push.
- `_config.yml` keeps `AGENTS.md` off the published site.
- DNS is in Cloudflare. The apex and `www` records are CNAME records to the GitHub Pages
  host, and both are DNS only (not proxied). GitHub gets its own certificate through an
  HTTP check, and the Cloudflare proxy can block that check.
- This is a jj repository colocated with git.
