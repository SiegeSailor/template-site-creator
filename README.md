# Site Creator

A template for blogs and notes written in Markdown, built with Next.js and TypeScript.

## Overview

Every Markdown file under `articles/` becomes a page:

- **Blog**: `articles/blog/YYYY-MM-DD-[article].md`, served under `/blog`
- **Notes**: `articles/notes/[category]/[article].md`, nested as deep as you need and served under `/notes`

Articles support GitHub Flavored Markdown and LaTeX math. Mermaid charts are planned, and `remark-mermaid` is installed but not connected to the parser yet.

## Installation

The template needs [Node.js](https://nodejs.org/) and NPM. Create a repository from it with the [GitHub CLI](https://cli.github.com/), then install the dependencies:

```shell
gh repo create my-site --template SiegeSailor/template-site-creator --private --clone
cd my-site
npm install
```

## Usage

Set the host and the site name in [`configuration/index.ts`](./configuration/index.ts), then start the development server at `http://localhost:3000`:

```shell
npm run dev
```

Build the site and serve the result:

```shell
npm run build
npm run start
```

## File Structure

Each folder holds 1 kind of file:

```plaintext
└── 📁 template-site-creator
    └── 📁 articles
        └── 📁 blog
            └── [article].md
        └── 📁 notes
            └── 📁 [category]
                └── [article].md
    └── 📁 components
    └── 📁 configuration
    └── 📁 hooks
    └── 📁 pages
    └── 📁 patches
    └── 📁 public
    └── 📁 queries
    └── 📁 utils
    ├── next.config.js
    ├── package.json
    └── prepare.ts
```
