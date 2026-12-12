# just-dev-landing

Static "coming soon" landing page for just-dev.org, built with Gulp, SCSS, and vanilla JavaScript.

## Features

- Single-page static site
- SCSS compiled and minified to CSS bundle
- JavaScript concatenated and minified
- BrowserSync live reload for local development

## Stack

- Gulp 5 for build automation
- Dart Sass via gulp-sass for SCSS compilation
- BrowserSync for development server

## Project structure

```
client/
  index.html      # page markup
  scss/           # stylesheets (style.scss, variables.scss, reset.scss)
  js/             # JavaScript sources
build/            # compiled output (CSS bundle, JS bundle, HTML)
```

## Run locally

Use Node.js 24 and install the development dependencies for the Gulp tasks.

```bash
npm ci --include=dev
npm exec -- gulp
```

Starts BrowserSync dev server at http://localhost:3000 with file watching.

## Build

```bash
npm ci --include=dev
npm exec -- gulp html css js
```
