# ![Actions Atlas](https://raw.githubusercontent.com/Kings-Products/actions-atlas/main/docs/logo.svg)

Actions Atlas is a Python command line tool that reads a GitHub Actions repository (its `action.yml`
files and reusable workflows) and builds a static reference site from it. It also draws what a pull
request changes in the workflows.

## What you get

| You get | Details |
|---|---|
| A catalog with search | Finds actions and workflows by name, description or input |
| A page per action and per workflow | Usage snippet, inputs, outputs, steps or jobs, who uses it |
| Job graphs and handoffs | [Which job passes what to which](Handoffs), and what leaves the run |
| A plain static site | HTML, one stylesheet, one script, relative links, no external requests, light and dark |
| Reproducible builds | The same repository and options give byte-identical files |
| A comment on pull requests | [The changed workflows as diagrams](flow-comment) |

The repository is read, never run: see the [trust model](Features#trust-model).

## Live examples

| Site | Built from |
|---|---|
| [KingsActions](https://kings-platform.github.io/KingsActions/) | Shared actions and reusable workflows |
| [Maria Cacau Actions](https://maria-cacau.github.io/Maria-Cacau-Actions/) | The actions of an application's organisation |

## Next

| To | Read |
|---|---|
| Build and publish your first site | [Getting started](Getting-started) |
| Know what ends up on the pages | [What is read](Features) |
| Review workflow changes in pull requests | [flow-comment](flow-comment) |
| Look up an option or a field | [Command line](CLI), [JSON model](Model) |
