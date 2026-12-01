# WP ACF Blocks Starter

A modular WordPress starter theme for building custom sites with **ACF Pro blocks** instead of page builders. It is aimed at agencies and freelancers who want full control over markup, performance and the editing experience.

> **Status:** Early development. The structure and roadmap are defined, and the code is being built in the open. See [ROADMAP.md](ROADMAP.md).

## Why this exists

Most WordPress builds end up choosing between two options:

- **Page builders** (Elementor, Divi): fast to start, but they add heavy DOM and CSS, lock you into the vendor, and make performance hard to control.
- **Starting from scratch**: full control, but every project rebuilds the same block registration, asset pipeline and field setup.

This starter gives you a clean, repeatable middle ground: a block-first theme where every section is a self-contained ACF block with its own fields, template, styles and scripts. Each block loads its assets only on pages that use it.

## Planned features

- **One folder per block**: `block.json`, PHP template, field group (JSON), SCSS and JS live together
- **Blocks register themselves** from `/blocks`, so adding a block needs no edits to `functions.php`
- **ACF Local JSON** keeps field groups in version control
- **Vite** builds SCSS and ES modules, with hot reload in development and hashed assets in production
- **Per-block asset loading**: CSS and JS are added only when the block is on the page
- **Design tokens** shared between SCSS and `theme.json` (colour, type scale, spacing)
- **Accessibility built in**: semantic markup, focus states, reduced-motion support, WCAG 2.2 AA as the target
- **Performance budget**: no jQuery dependency, aiming for Lighthouse 95+ on a default install
- **Clean PHP structure** following WordPress Coding Standards, checked with PHPCS

## Planned structure

```
wp-acf-blocks-starter/
├── acf-json/            # ACF field groups (Local JSON)
├── assets/
│   ├── scss/            # tokens, base, utilities
│   └── js/
├── blocks/
│   └── hero/
│       ├── block.json
│       ├── template.php
│       ├── style.scss
│       └── script.js
├── inc/                 # setup, block loader, asset loader, helpers
├── templates/           # block templates
├── functions.php
├── theme.json
└── vite.config.js
```

## Requirements

- WordPress 6.5+
- PHP 8.1+
- ACF Pro 6.x
- Node 20+

## Getting started

Installation instructions will be added with the first release.

## Contributing

Issues and suggestions are welcome. Contribution guidelines will be added once the core structure is in place.

## Licence

[MIT](LICENSE) © Mohammed Hussain Uzman Ali
