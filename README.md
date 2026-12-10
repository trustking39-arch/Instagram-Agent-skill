# Instagram Agent Skill

This skill helps Jarvis plan original Instagram video content: it can develop
Reel concepts, hooks, scripts, shot lists, captions, calls to action, and a
review-ready publishing calendar.

It cannot guarantee that a video will go viral. It does not publish content
automatically or support five posts per hour. Every post must be reviewed and
approved by the account owner. Publishing requires a separately configured,
authorized official integration; none is included in this repository.

See [SKILL.md](SKILL.md) for the agent workflow and safety requirements.

## E-Mail Sender

[email-sender/SKILL.md](email-sender/SKILL.md) lets the agent send e-mails from
the owner's Gmail account to people named by the owner. It finds the address in
the owner's own mailbox or contacts, shows the full e-mail for approval, and
only then sends it. It requires the Gmail connector to be connected in
claude.ai; no passwords are stored in this repository.

## Wagnest-Shop

Start-Checkliste, Produktstrategie, Rechtstexte-Vorlagen und Instagram-Plan für den Dropshipping-Shop: [wagnest/README.md](wagnest/README.md).
