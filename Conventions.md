# Workflow Conventions – Brix Studio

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

---

## The Girl / Boy Scout Rule
> _"Always leave the codebase cleaner than you found it."_

Kleine verbeteringen (naming, indents, comments, classnames) zijn welkom – ook als ze niet direct met je taak te maken hebben.

---


# Html

### Bestandsstructuur

- Gebruik duidelijke, semantische bestandsnamen.
  - Goed: `about.html`, `contact.html`
  - Slecht: `pagina2.html`, `finalversion_contact.html`
- Pagina’s staan in een `pages/` of `src/` map, afhankelijk van de setup.
- Gebruik bij component-gebaseerde projecten mappen als `partials/`, `components/`, of `atoms/`.

---

### Semantisch HTML-gebruik

- Gebruik altijd semantische elementen zoals `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`.
- Vermijd onnodige `<div>`-nesten (divitis).
- Gebruik `<button>` i.p.v. `<a>` als het iets triggert (zoals een modal).

---

### Indentatie & structuur

- 1 tab voor indexatie.
- Nest correct. Elk element binnen een container krijgt een nieuwe indent.
- Sluit alle tags expliciet — ook zelfsluitende zoals `<img />`, `<br />`.

---

### Toegankelijkheid (A11Y)

- Voeg altijd `alt` toe aan `<img>`-tags.
- Gebruik `aria-label`, `aria-hidden`, en `role` wanneer nodig.
- Zorg voor logische heading-hiërarchie (begin met `<h1>`, geen h4 zonder h3).
- Labels zijn gekoppeld aan form inputs via `for` en `id`.

---

### Overig

- Scripts en styles worden onderaan de `<body>` geplaatst of via `defer`.
- Gebruik `meta` tags voor SEO en social (og:title, description).
- Voeg een `lang`-attribuut toe aan `<html>`: `<html lang="nl">`

---


# CSS

## Naming Conventions

- Gebruik **kebab-case** voor klassen: `main-header`, `form-input`.
- Houd namen **beschrijvend** en **contextueel**: `card-title`, niet `title1`.

## 📁 Structuur en Organisatie

- Groepeer CSS op **componentniveau**, volgens *Atomic Design* (atoms, molecules, organisms).
- Schrijf CSS modulair en **scoped** waar mogelijk (bijv. via `:scope` of CSS Modules).

## Specificity en Selectors

- Vermijd overmatige **specificity** (geen geneste `div > ul > li > a` ketens).
- Gebruik **BEM**-stijl als je geen scoping gebruikt:
  - `block__element--modifier`

## Eigenschappen Volgorde

Gebruik een consistente volgorde (bijv. van buiten naar binnen):

```css
selector {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 40px;
  margin: 0 auto;
  padding: 1rem;
  background-color: var(--background);
  color: var(--text);
  font-size: 1rem;
}
```

## Best Practices

* Gebruik custom properties (--color-primary) voor herbruikbaarheid.
* Pas mobile-first media queries toe.
* Gebruik waar nodig :root voor globale variables.
* Minimaliseer gebruik van !important.
* Voeg comments toe bij afwijkende of complexe regels:
```CSS
/* Fix layout shift caused by scroll bar */
overflow: overlay;
```

## Toegankelijkheid

* Zorg voor voldoende contrast.
* Gebruik ```:focus```-stijlen voor interactie.
* Gebruik geen ```display: none``` op belangrijke content zonder alternatief.

## Responsive design

* Gebruik ```min-width``` bij media queries voor een mobile-first aanpak


# JavaScript

## Code Style & Syntax

### ES6+ Features

* Gebruik van const en let in plaats van var
* Arrow functions voor callback functions en inline functions
* Template literals voor string interpolatie
* Destructuring assignment voor object/array properties
* Async/await voor asynchrone operaties

Voorbeelden:
```javascript
javascript// Template literals
const contentHtml = fields.content ? documentToHtmlString(fields.content) : "";

// Arrow functions
document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
    anchor.addEventListener("click", function (e) => {
        // ...
    });
});

// Async/await
export async function getBlogPosts() {
    const response = await client.getEntries({
        content_type: 'brixBlog',
        order: '-fields.publishDate',
    });
    return response.items;
}
```

## Browser API's & DOM Manipulation
### Event Listeners

* Gebruik van addEventListener in plaats van inline event handlers
* DOMContentLoaded event voor initialisatie scripts
* Modern event handling met destructuring waar mogelijk

Voorbeelden:
```javascript
javascriptdocument.addEventListener("DOMContentLoaded", () => {
    // Initialisatie code
});

// Moderne fetch API
const res = await fetch("/api/contact", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data),
});
```

## Module System
### ES6 Imports/Exports

* Named imports voor specifieke functies
* Default exports voor hoofd-functies
* Import aliasing waar nodig

Voorbeelden:
```javascript
javascript// Named imports
import { createClient } from 'contentful';
import { documentToHtmlString } from "@contentful/rich-text-html-renderer";

// Default imports
import Lenis from 'lenis';

// Alias imports
import * as math from 'mathjs';
```

## Animation & Libraries
### GSAP Integration

* Gebruik van is:inline scripts voor directe DOM toegang
* Plugin registratie met gsap.registerPlugin()
* Chaining van animaties met timelines
* ScrollTrigger integratie voor scroll-based animaties

Voorbeelden:
```javascript
javascriptgsap.registerPlugin(ScrollTrigger);

gsap.from(".blog h1", {
    y: -50,
    opacity: 0,
    duration: 1,
    ease: "power3.out",
});
```

## Naming Conventions
### Variables & Functions

* camelCase voor variabelen en functies
* SCREAMING_SNAKE_CASE voor constanten
* Descriptive namen die de functie duidelijk maken

Voorbeelden:
```javascript
javascriptconst pageTitle = `${project.name} | Projecten | Brix Studio`;
const isMobile = window.innerWidth < 768;
const EMAIL_USER = import.meta.env.EMAIL_USER;
```

## Performance Optimizations
### Conditional Loading

* Feature detection voor browser API's
* Responsive loading based op device capabilities
* Lazy loading voor images en content

Voorbeelden:
```javascript
javascript// Feature detection
if ('serviceWorker' in navigator) {
    // Service worker code
}

// Conditional smooth scroll voor mobile
const isMobile = window.innerWidth < 768;
const lenis = new Lenis({
    smoothTouch: isMobile ? false : true,
});
```

# Astro

## Script Tags

is:inline voor scripts die directe DOM toegang nodig hebben
Module scripts voor externe dependencies
Script imports in layouts voor globale functionaliteit

Voorbeelden:
javascript// Inline script voor directe DOM toegang
<script is:inline>
    document.addEventListener("DOMContentLoaded", () => {
        // Direct DOM manipulation
    });
</script>

// Module import
<script>
    import "../scripts/smooth-scroll";
</script>
