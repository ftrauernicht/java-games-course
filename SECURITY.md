🇬🇧 English | 🇩🇪 [Deutsch](SECURITY.de.md)

# Security

## Reporting a vulnerability

Please **not as a public issue.** Use GitHub's private report instead:
*Security → Report a vulnerability*. The feature is enabled on this
repository, and what you write there is visible only to me.

This is a course for beginners, not a product with an on-call rota. A reply
may take a few days. You get a thank you regardless.

## Which states are maintained

Only `main` and the most recent release.

## Attack surface

The smallest of any repository of mine, for a reason worth stating: **this
course has not one dependency.** It gets by with what the JDK already brings —
no build tool, no framework, nothing to install. So there is no supply chain
here to compromise.

The games under [`courses/`](courses/) run locally with Swing: no service, no
network, no authentication, no third-party data.

What remains is **what the course teaches.** It is built to be handed over
as-is, and it addresses people who have never programmed. What is written here
gets copied. So a real report is: the course presents an unsafe practice as the
right one.

A game having no input validation that a networked application would need is
**not** a vulnerability — provided the text does not claim it belongs that way
everywhere.

## What is already in place

| Measure | Where |
|---|---|
| Compile, links, file pairs and chapter style on every pull request | `.github/workflows/ci.yml` |
| No dependencies, only the JDK | `courses/` |
| Dependabot keeps the actions current; security alerts, private reporting | `.github/dependabot.yml`, repository settings |
