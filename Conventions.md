# Workflow Conventions – Brix Studio

---

## The Girl / Boy Scout Rule
> _"Always leave the codebase cleaner than you found it."_

Kleine verbeteringen (naming, indents, comments, classnames) zijn welkom – ook als ze niet direct met je taak te maken hebben.

---

## README.md Guidelines

Een goede README bevat:
- Projectbeschrijving
- Installatie- en gebruiksinstructies
- Development & testing setup
- Deployment flow
- Screenshots of demo's

Tool: [https://readme.so](https://readme.so)

---

## Branching Strategy

We gebruiken een lightweight Git Flow-structuur:

- `main` – productieready
- `dev` – integratie van actieve development
- `feature/*` – nieuwe features
- `hotfix/*` – kritieke fixes op `main`

> ➕ Maak geen commits direct op `main` of `dev`.

Referentie: [Git Flow Visual](https://www.gitkraken.com/learn/git/git-flow#the-git-flow-workflow)

---

## Pull Request

We use a [pull Request template](https://github.com/fdnd-agency/.github/blob/main/pull_request_template.md) which you automagically get when creating a PR in one of our repositories.

Please make sure you follow the following rules:

* Write small PR's
* Review your own PR first
* Provide context and guidance

## Commits

We embrace a certain way of writing commits, we use conventional commits, optional gitmojis and mandatory referencing of the linked issue. The commit message should be structured as follows: <type>[optional scope]: <description> [optional gitmoji] <issue-number>.

### Committing strategy

Committing often is very useful. It’s useful to commit every time you write code that you want to keep. You can even use temporary commits with messages such as "wip" (work in progress)." - [Version Control Tips door Spyros Argalias](https://programmingduck.com/articles/version-control-commit-early-push-once)
Conventional Commits

At Brix Studio we use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/). Conventional commit is a specification, a set of rules that have to be followed when writing commit messages.

### Allowed Commit types

* ```build: ...``` Changes that affect the build system or external dependencies <br>
* ```chore: ...``` Changes to the build process or auxiliary tools and libraries such as documentation generation <br>
* ```ci: ...``` Changes to CI configuration files and scripts (GitHub Actions, netlify.toml) <br>
* ```docs: ...``` Changes to documentation, eg: Readme.md, Handover.md or Figma files or design rationale in the Wiki <br>
* ```feat: ...``` Implementing a new feature <br>
* ```fix: ...``` Fix for a bug, style or layout issue <br>
* ```perf: ...``` A code change that improves performance <br>
* ```refactor: ...``` A code change that neither fixes a bug nor adds a feature but improves structure or readability <br>
* ```style: ...``` Changes that affect readability but not the working of the code (source formatting, adding tabs or newline) <br>
* ```test: ...``` Adding missing or correcting existing tests <br>



