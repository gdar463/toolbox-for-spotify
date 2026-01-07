# Contributing

To contribute to this repo, you implictly agree to the [Code of Conduct](CODE_OF_CONDUCT.md) and to sign off every commit
with your name and email to affirm that your commit complies with the [Developer Certificate of Origin](DOC.md).

This repo follows the [Conventional Commits](https://www.conventionalcommits.org/) standard,
to allow better descriptions of changes.

## Commit Types

| Type Name       | Description        | Meaning                                                                           |
|-----------------|--------------------|-----------------------------------------------------------------------------------|
| feat:           | new feature        | Big change happened, enough to guarantee a new version number                     |
| fix:            | bug fixes          | Bug fix happened, enough to guarantee a small version increase                    |
| build:          | vite/start changes | Changes to Vite/Start building process                                            |
| ci:             | ci changes         | Changes to Github Actions workflows, no new mod releases                          |
| refactor:       | refactorings       | Refactored code, but no new features, release only if another incoming            |
| style:          | style change       | Changed code styling, but no new features, release only if another incoming       |
| chore:          | minor changes      | Small change happened, wait for a few before new release                          |
| chore(skip):    | VERY minor changes | VERY small change happened (try to not use it for app code)                       |
