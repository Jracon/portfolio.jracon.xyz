# Agent instructions

## Identity

This repository holds a Hugo site for the professional portfolio.
The repository vendors the `risotto` theme under `themes/risotto`, with no submodule.
The origin of the repository sits on Forgejo, and GitHub holds a mirror.
Every push to `main` deploys the site through the `pages` workflow of GitHub Actions.

## Commands

- `hugo server -D`: serves a draft build locally.
- `hugo --minify`: the build check.
- `nix fmt`: formats `flake.nix`.
- `nix flake check`: evaluates the flake.
- `prettier --check .`: checks the formatting of the tracked tree.

## Hugo pin

When you bump `hugo`, move `flake.lock` and the `HUGO_VERSION` pin of the `pages` workflow together in one commit.

## Commits

Follow the Conventional Commits specification.
Write the subject in the lowercase imperative, in at most 72 characters, without a trailing period.
Use only these types: `feat`, `fix`, `docs`, `style`, `chore`.

## Palettes

The files under `static/css/palettes` derive from `palettes.json` of the `jracon/themes` repository.
Issue 2 of that repository records the direction of one shared custom theme.
