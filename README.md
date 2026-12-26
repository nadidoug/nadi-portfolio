# Nadir Douglas — Portfolio

A cinematic, scroll-directed portfolio for a developer and technology consultant focused on accessible web experiences, automation, and practical business tools.

**Live site:** [nadidoug.com](https://nadidoug.com)

## Professional focus

Digital operations, website delivery, and practical business automation. The projects below demonstrate product workflows and implementation; the technology lists describe the projects rather than claiming independent proficiency in every language.

## Project overview

Instead of behaving like a conventional static portfolio, the site unfolds as a guided visual sequence. A shared scroll timeline coordinates the hero, project cards, service sections, workflow graphics, and contact experience.

## Highlights

- A normalized global scroll timeline drives the page animation.
- A 95-frame WebP sequence creates the scroll-scrubbed hero.
- Canvas particles, DOM reveals, chapter timecode, and project cards share one animation system.
- Project cards animate into place and expand into detail panels.
- Supabase stores subscribers and queues welcome emails.
- A GitHub Actions worker sends email through Resend.
- A Supabase Edge Function handles one-click unsubscribe.
- Responsive layout and reduced-motion support are built in.

## Built with

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API
- Supabase
- Resend
- GitHub Actions
- GitHub Pages

## Run locally

No front-end framework or build step is required.

```bash
python -m http.server 4174 --bind 127.0.0.1
```

Then open [http://127.0.0.1:4174](http://127.0.0.1:4174).

## Featured work

- [NadiOS Funnel](https://nadidoug.com/projects/nadios-funnel/) · [Demo source](projects/nadios-funnel/index.html) — test duplicate signups and consent with fictional contacts. This browser simulation omits the private Java backend and clears records on refresh.
- [Java Code Reader](https://nadidoug.com/projects/java-code-reader/) · [Source](projects/java-code-reader/index.html) — practice 12 modules with guided traces and targeted feedback. Download the HTML file to use it offline.

## Repository documentation

- [Repository setup](docs/REPO-SETUP.md)
- [Engineering standards](docs/engineering/README.md)
- [Legal and compliance](docs/legal/README.md)
- [Security policy](SECURITY.md)
- [Contributing guide](CONTRIBUTING.md)
- [Support](SUPPORT.md)

This portfolio is published for review purposes. See [LICENSE](LICENSE) for usage terms.
