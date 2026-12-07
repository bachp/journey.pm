# journey.pm — The Deliberation Journey

The public home of **The Deliberation Journey** — a software-development
methodology for the agentic era — built with
[Zola](https://www.getzola.org/), hand-rolled theme (no vendored theme).

The pages under `content/` are the canonical statement of the methodology:
the maintained definition, not a distillation of a document elsewhere.
Everything downstream of it — implementations, skills, tooling — lives in
other repositories and cites these pages.

## Local development

```sh
nix run nixpkgs#zola -- serve
```

(`build` and `check` work the same way; `check` verifies internal links.)

## Contributing

Content is markdown in `content/`, the theme is `sass/site.scss` plus the
Tera templates in `templates/`. Pushes to `main` publish the site.

## Content and license

- **Content** — everything under `content/` and `static/llms.txt` — is
  licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Site code** — templates, Sass, the Pages workflow — is licensed under
  AGPL-3.0-or-later; the full text is in [LICENSE](LICENSE).
