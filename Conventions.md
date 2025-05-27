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


# HTML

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

## Project Structure

### Atomic Design Architecture
- **Atoms**: Basis UI elementen (`src/components/atoms/`)
- **Molecules**: Samengestelde componenten (`src/components/molecules/`)
- **Organisms**: Complexe componenten (`src/components/organisms/`)

### Directory Structure
```
src/
├── components/
│   ├── atoms/           # Basis UI elementen
│   ├── molecules/       # Samengestelde componenten
│   └── organisms/       # Complexe secties
├── data/                # JSON data bestanden
├── layouts/             # Page layouts
├── lib/                 # Utility functies en API clients
├── pages/               # Route definitiebestanden
└── scripts/             # JavaScript modules
```

## Component Conventions

### File Naming
- **PascalCase** voor component bestanden: `Hero.astro`, `ContactButton.astro`
- **camelCase** voor utility bestanden: `smooth-scroll.js`, `api-client.js`
- **kebab-case** voor page routes: `about-us.astro`, `[slug].astro`

### Component Structure
```astro
---
// Frontmatter: imports, props, data fetching
import Component from "@molecules/Component.astro";

const { prop1, prop2 } = Astro.props;
---

<!-- HTML template -->
<section class="component-name">
    <Component />
</section>

<!-- Scoped styles -->
<style>
    .component-name {
        /* Component-specific styles */
    }
</style>

<!-- Client-side JavaScript -->
<script is:inline>
    // Direct DOM manipulation
</script>
```

## Data Management
### Static Data

* JSON files in src/data/ directory
* Imported directly in components
* Used for configuration, static content, and simple datasets

Voorbeelden:
```astro
javascript// In component
import config from "@data/config.json";
import menuItems from "@data/navigation.json";
```

### External Data

* API clients in src/lib/ directory
* Async data fetching in page frontmatter
* Centralized data fetching functions

Voorbeelden:
```astro
javascript// lib/api-client.js
export async function getData() {
    const response = await fetch('api-endpoint');
    return response.json();
}

// In page component
const data = await getData();
```

## Routing Conventions
### Page Structure

* Static routes: Direct .astro files in pages/
* Dynamic routes: [param].astro syntax voor parameters
* API routes: .ts files voor server endpoints

### Route Examples
```
src/pages/
├── index.astro              # / (homepage)
├── contact.astro            # /contact
├── products.astro           # /products
├── products/
│   └── [slug].astro        # /products/[slug]
├── blog/
│   └── [slug].astro        # /blog/[slug]
└── api/
    └── contact.ts          # /api/contact
```

### Dynamic Route Implementation
```astro
---
// Static path generation
export async function getStaticPaths() {
    const items = await getDataItems();
    return items.map((item) => ({
        params: { slug: item.slug },
        props: { item },
    }));
}

const { item } = Astro.props;
---
```

## Styling Conventions
### CSS Organization

* Component-scoped styles in <style> tags
* Global styles in public/css/global.css
* CSS Custom Properties voor theming
* Responsive design met mobile-first approach

### CSS Structure
```css
/* Component base styles */
.component {
    /* Mobile styles (default) */
}

/* Progressive enhancement */
@media screen and (min-width: 768px) {
    .component {
        /* Tablet styles */
    }
}

@media screen and (min-width: 1024px) {
    .component {
        /* Desktop styles */
    }
}
```

### CSS Variables Usage
```css
:root {
    --primary-color: #1E426D;
    --secondary-color: #FACC15;
    --light-color: #ffffff;
    --dark-color: #292524;
}
```

## Layout System
### Base Layout Pattern
```astro
---
// Layout.astro
const { title, description, structuredData } = Astro.props;
---

<!doctype html>
<html lang="en">
<head>
    <title>{title}</title>
    <meta name="description" content={description} />
    <script type="application/ld+json" set:html={structuredDataString} />
</head>
<body>
    <Navigation />
    <slot />
    <Footer />
</body>
</html>
SEO & Structured Data
Meta Data Pattern
astroconst pageStructuredData = {
    "@context": "https://schema.org",
    "@type": "WebPage",
    "name": "Page Title",
    "description": "Page description",
    "url": "https://www.website.com/page",
    // Additional schema.org properties
};
```

## Performance Optimizations
### Image Handling

* Lazy loading met loading="lazy"
* Modern formats (WebP, AVIF) waar mogelijk
* Responsive images met width/height attributes

## Script Loading

* Deferred loading voor external scripts
* Inline scripts voor critical functionality
* Module imports voor reusable code

Voorbeelden:
```astro
html<!-- Deferred external scripts -->
<script src="https://cdn.example.com/library.js" defer></script>

<!-- Inline critical scripts -->
<script is:inline>
    document.addEventListener("DOMContentLoaded", () => {
        // Critical functionality
    });
</script>
```

## Error Handling
### 404 Pages

* Custom 404.astro met navigatie opties
* Structured data voor error pages
* User-friendly error messaging

### API Error Handling
```typescript
// API routes
try {
    // API logic
    return new Response(JSON.stringify({ success: true }), { status: 200 });
} catch (err) {
    console.error(err);
    return new Response(JSON.stringify({ success: false }), { status: 500 });
}
```