# Data broker opt-out skill (generic)

A harness-neutral version of the data-broker opt-out skill. It finds the sites exposing your personal information, then helps you get it removed — in Pi, in the Codex desktop app, or any other Agent Skills harness.

The skill is plain instructions: no scripts, no installs, no harness-specific browser extension, and no email connector required. It loads the live broker list from [cvs0/data-brokers-list](https://github.com/cvs0/data-brokers-list) every time.

## How it works

1. **Find.** Search the web and the major people-search sites, and list each one that shows your information: what it shows, and the exact opt-out link. Sites that visibly have your data are marked **High priority**.
2. **Write.** Get a ready-to-send request for each site, in the format it needs: a form, an email, or a link to visit and confirm.
3. **Connect.** Use the harness's browser tools — in Pi, the Playwright `playwright_browser_*` tools; in Codex, the in-app browser or your regular browser — and send email from your own mailbox.
4. **Submit.** Work from High to Medium to Low, and submit your request to each site. You approve what gets sent. The skill finds each confirmation email, opens the link or enters the code, finishes any steps left, and keeps a tracker, so you can stop and carry on later.

## Install it

Copy or symlink the `data-broker-opt-out/` folder into a skill location the harness scans:

- **Shared:** `~/.agents/skills/data-broker-opt-out`
- **Project:** `.agents/skills/data-broker-opt-out`
- **Pi:** `~/.pi/agent/skills/data-broker-opt-out`

Pi and Codex both discover skills in `~/.agents/skills/` and `.agents/skills/`, so one copy at `~/.agents/skills/data-broker-opt-out` serves both.

## Start

- **Pi:** `/skill:data-broker-opt-out` followed by your request.
- **Codex desktop app:** `$data-broker-opt-out` in a prompt.

Say:

> Help me find and remove my personal information from data brokers.

## What it can't do

- **Guarantee removal.** A company may decline, or ignore a request.
- **Keep you off for good.** Data can come back when a broker collects it again. Recheck every few months.
- **Do the human parts.** You complete CAPTCHAs, legal certifications and terms.
- **Handle ID.** It won't enter Social Security numbers, ID documents, passwords or payment details.
- **Give legal advice.**

## Privacy

The skill contains no personal information and sends nothing to its authors. Your details go to each company you approve a request to. The tracker stays in your own account unless you share it.

## Credits

The broker list is the work of [cvs0](https://github.com/cvs0) and the contributors to [data-brokers-list](https://github.com/cvs0/data-brokers-list). This is an independent project, not affiliated with or endorsed by any company on the list.

## License

[MIT](LICENSE)
