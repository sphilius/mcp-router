# CLAUDE.md - AI Assistant Development Guide

**Last Updated:** November 17, 2025
**Repository:** MCP Router Documentation Site
**For:** AI assistants (Claude, GPT, and other LLM-based coding assistants)

---

## Overview

This is the MCP Router documentation repository - a Docusaurus-based static site that provides comprehensive documentation for the MCP Router application. This file provides AI assistants with essential context about the codebase structure, development workflows, and conventions to follow when assisting with this project.

### Quick Facts

- **Framework:** Docusaurus 3.7.0
- **Language:** TypeScript 5.6.2
- **UI Library:** React 19.0.0
- **Node Version:** >=18.0
- **Primary Purpose:** Documentation website for MCP Router
- **Deployment URL:** https://docs.mcp-router.com
- **Supported Languages:** English (default), Japanese

---

## Repository Structure

```
/home/user/mcp-router/
├── blog/                          # Blog posts (Markdown)
│   ├── *.md                       # Blog post files
│   ├── authors.yml                # Blog author definitions
│   └── tags.yml                   # Blog tag definitions
│
├── docs/                          # Main documentation content
│   ├── api/                       # AUTO-GENERATED - Do not edit manually!
│   │   └── *.mdx                  # Generated from OpenAPI spec
│   ├── resources/                 # Additional resource documentation
│   │   └── _category_.json        # Category configuration
│   └── intro.md                   # Getting started page
│
├── i18n/                          # Internationalization
│   └── ja/                        # Japanese translations
│       ├── docusaurus-plugin-content-docs/current/
│       └── docusaurus-plugin-content-blog/
│
├── openapi/                       # API specifications
│   └── openapi.yaml               # OpenAPI 3.0.3 specification (SOURCE OF TRUTH)
│
├── src/                           # Custom React components and styles
│   ├── css/
│   │   └── custom.css             # Global custom styles
│   └── pages/
│       ├── index.tsx              # Homepage React component
│       └── index.module.css       # Homepage styles
│
├── static/                        # Static assets (not processed by webpack)
│   └── img/                       # Images, logos, GIFs
│       ├── tutorial/              # Tutorial screenshots/GIFs
│       └── readme/                # README assets
│
├── docusaurus.config.ts           # Main Docusaurus configuration
├── sidebars.ts                    # Sidebar navigation structure
├── tsconfig.json                  # TypeScript configuration
├── package.json                   # Dependencies and npm scripts
├── .gitignore                     # Git ignore rules
└── README.md / README_ja.md       # Repository documentation
```

### Important Directory Notes

1. **`docs/api/`** - AUTO-GENERATED
   - Never edit files in this directory manually
   - Files are generated from `openapi/openapi.yaml`
   - To update API docs, modify the OpenAPI spec and regenerate

2. **`i18n/ja/`** - Translations
   - Mirror structure of English content
   - Currently incomplete - only intro.md is fully translated

3. **`static/`** - Immutable Assets
   - Files are copied as-is to build output
   - Use for images, favicons, fonts, etc.

---

## Core Configuration Files

### 1. docusaurus.config.ts

**Location:** `/home/user/mcp-router/docusaurus.config.ts`

**Purpose:** Main configuration for the entire site

**Key Settings:**
```typescript
{
  title: 'MCP Router',
  tagline: 'Effortlessly manage your Model Context Protocol servers',
  url: 'https://docs.mcp-router.com',
  baseUrl: '/',

  i18n: {
    defaultLocale: 'en',
    locales: ['en', 'ja']
  },

  plugins: [
    'docusaurus-plugin-openapi-docs'  // Generates API docs from OpenAPI spec
  ],

  themes: ['docusaurus-theme-openapi-docs']
}
```

**When to modify:**
- Adding new locales
- Changing site metadata
- Adding new plugins
- Modifying navbar/footer
- Changing theme configuration

### 2. sidebars.ts

**Location:** `/home/user/mcp-router/sidebars.ts`

**Purpose:** Defines sidebar navigation structure

**Key Sections:**
- `tutorialSidebar` - Auto-generated from docs folder structure
- `apiSidebar` - Imported from generated API docs

**When to modify:**
- Changing navigation structure
- Adding manual sidebar items
- Organizing documentation hierarchy

### 3. openapi/openapi.yaml

**Location:** `/home/user/mcp-router/openapi/openapi.yaml`

**Purpose:** Source of truth for API documentation

**Important:**
- This is the ONLY file to edit for API changes
- After editing, regenerate docs with: `npm run docusaurus gen-api-docs api`
- Contains 13 endpoints across 4 categories (logs, servers, apps, mcp)

### 4. package.json

**Location:** `/home/user/mcp-router/package.json`

**Key Scripts:**
```json
{
  "start": "docusaurus start",        // Dev server on localhost:3000
  "build": "docusaurus build",        // Production build
  "serve": "docusaurus serve",        // Serve built site locally
  "deploy": "docusaurus deploy",      // Deploy to hosting
  "clear": "docusaurus clear",        // Clear cache
  "typecheck": "tsc"                  // Run TypeScript type checking
}
```

---

## Development Workflows

### Starting the Development Server

```bash
npm install              # First time only
npm start                # Starts dev server at http://localhost:3000
```

**What happens:**
- Dev server starts with hot reload
- Opens browser automatically
- Changes to docs reflect immediately
- TypeScript errors shown in terminal

### Building for Production

```bash
npm run build           # Creates optimized production build
npm run serve           # Preview production build locally
```

**Build output:** `/build` directory (gitignored)

### Type Checking

```bash
npm run typecheck       # Runs TypeScript compiler
```

**When to run:**
- Before committing TypeScript changes
- When adding new React components
- After modifying configuration files

### Generating API Documentation

```bash
npm run docusaurus gen-api-docs api
```

**When to run:**
- After modifying `openapi/openapi.yaml`
- When API endpoints change
- Before deploying new API documentation

**What it does:**
- Parses OpenAPI spec
- Generates MDX files in `docs/api/`
- Updates API sidebar
- Creates interactive API documentation

### Clearing Cache

```bash
npm run clear
```

**When to run:**
- If seeing stale content
- After major configuration changes
- When troubleshooting build issues

---

## Content Creation Guidelines

### Adding Documentation Pages

**Location:** `docs/` directory

**Format:** Markdown (.md) or MDX (.mdx)

**Frontmatter Example:**
```markdown
---
sidebar_position: 1
title: Page Title
---

# Page Heading

Content here...
```

**Frontmatter Options:**
- `sidebar_position` - Controls order in sidebar (number)
- `title` - Page title (shown in sidebar and browser)
- `sidebar_label` - Alternative label for sidebar
- `tags` - Array of tags for categorization
- `slug` - Custom URL slug

**Best Practices:**
1. Use descriptive titles
2. Include table of contents for long pages
3. Add code examples with syntax highlighting
4. Use callouts/admonitions for important notes
5. Link to related documentation

### Adding Blog Posts

**Location:** `blog/` directory

**Naming Convention:** `YYYY-MM-DD-post-slug.md`

**Frontmatter Example:**
```markdown
---
slug: mcp-router-0.1.0-released
title: MCP Router 0.1.0 Released
authors: [mcp-router]
tags: [release]
---

Post content...

<!--truncate-->

More content after "read more" break...
```

**Required Fields:**
- `slug` - URL-friendly post identifier
- `title` - Post title
- `authors` - Array of author IDs (defined in `blog/authors.yml`)
- `tags` - Array of tags (defined in `blog/tags.yml`)

**Optional:**
- `date` - Override date (defaults to filename date)
- `image` - Social sharing image

### Adding Images

**Storage:** `static/img/` directory

**Organization:**
```
static/img/
├── tutorial/          # Tutorial-related images
├── readme/            # README images
├── favicon.ico        # Site favicon
├── logo.svg           # Site logo
└── mcp-router-social-card.png  # Social sharing image
```

**Usage in Markdown:**
```markdown
![Alt text](/img/tutorial/example.gif)
```

**Best Practices:**
1. Optimize images before adding (use WebP when possible)
2. Use descriptive filenames
3. Add alt text for accessibility
4. Keep images under 500KB when possible
5. Use GIFs for demonstrations (see existing examples)

### Code Examples

**Syntax:**
````markdown
```bash
npm install
```

```typescript
const config: Config = {
  title: 'MCP Router',
};
```

```json
{
  "key": "value"
}
```
````

**Supported Languages:**
- bash, shell, sh
- typescript, ts
- javascript, js
- python, py
- json, yaml, xml
- curl (for API examples)

### Admonitions (Callouts)

**Syntax:**
```markdown
:::note
This is a note
:::

:::tip
This is a tip
:::

:::info
This is info
:::

:::caution
This is a caution
:::

:::danger
This is a danger warning
:::
```

---

## Internationalization (i18n) Workflow

### Current Status
- **English:** Complete (default)
- **Japanese:** Partial (only intro.md fully translated)

### Adding Japanese Translations

**For Documentation:**

1. Create Japanese version in `i18n/ja/docusaurus-plugin-content-docs/current/`
2. Mirror the English file structure
3. Translate content while preserving frontmatter structure

**Example:**
```
docs/intro.md  →  i18n/ja/docusaurus-plugin-content-docs/current/intro.md
```

**For Blog Posts:**

```
blog/2025-04-02-post.md  →  i18n/ja/docusaurus-plugin-content-blog/2025-04-02-post.md
```

**For UI Elements:**

1. Extract translatable strings: `npm run write-translations -- --locale ja`
2. Edit JSON files in `i18n/ja/`
3. Translate strings

**Testing Translations:**

```bash
npm run start -- --locale ja   # Start dev server in Japanese
npm run build -- --locale ja   # Build Japanese version
```

### Translation Guidelines

1. **Consistency:** Use consistent terminology throughout
2. **Formality:** Use appropriate formality level for technical documentation
3. **Code blocks:** Don't translate code or commands
4. **UI elements:** Translate button text, labels, etc.
5. **Links:** Ensure internal links work in both languages

---

## API Documentation Workflow

### The API documentation is auto-generated from OpenAPI spec. Never edit generated files directly.

### Updating API Documentation

**Step 1: Edit OpenAPI Spec**

Edit `openapi/openapi.yaml`:

```yaml
paths:
  /v0/servers:
    get:
      summary: List all MCP servers
      description: |
        Returns a list of all configured MCP servers...
      tags:
        - servers
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Server'
```

**Step 2: Regenerate Documentation**

```bash
npm run docusaurus gen-api-docs api
```

**Step 3: Review Generated Files**

Check `docs/api/` for updated MDX files

**Step 4: Commit Changes**

Commit both the OpenAPI spec AND generated files:
```bash
git add openapi/openapi.yaml docs/api/
git commit -m "docs: update API documentation for new endpoint"
```

### API Documentation Structure

**Tags become categories:**
- `logs` → Logs section
- `servers` → Servers section
- `apps` → Apps section
- `mcp` → MCP section

**Operations become pages:**
- Each endpoint gets its own MDX file
- Named based on operationId
- Includes interactive examples

### Adding New Endpoints

1. Add to `openapi/openapi.yaml` under `paths:`
2. Define request/response schemas in `components.schemas`
3. Add appropriate tags
4. Include detailed descriptions
5. Regenerate with `npm run docusaurus gen-api-docs api`

---

## Styling and Theming

### Custom CSS

**Location:** `src/css/custom.css`

**Purpose:** Global style overrides and custom CSS variables

**Structure:**
```css
:root {
  --ifm-color-primary: #value;
  /* Light mode variables */
}

[data-theme='dark'] {
  --ifm-color-primary: #value;
  /* Dark mode variables */
}

/* Custom classes */
.custom-class {
  /* styles */
}
```

**When to modify:**
- Changing brand colors
- Adjusting spacing/typography
- Adding custom components styles
- Overriding Docusaurus defaults

### Component-Specific Styles

**Location:** `src/pages/*.module.css`

**Usage:** CSS Modules for React components

**Example:**
```tsx
import styles from './index.module.css';

<div className={styles.customClass}>Content</div>
```

### Theme Configuration

Edit `docusaurus.config.ts`:

```typescript
themeConfig: {
  navbar: { /* ... */ },
  footer: { /* ... */ },
  prism: {
    theme: prismThemes.github,
    darkTheme: prismThemes.dracula,
  },
}
```

---

## React Components

### Homepage Component

**Location:** `src/pages/index.tsx`

**Purpose:** Custom landing page

**Key Features:**
- Uses `@docusaurus/Link` for internal navigation
- Implements `useDocusaurusContext` for config access
- Supports internationalization with `<Translate>`
- Uses CSS Modules for styling

**Modifying:**
```typescript
const FeatureList: FeatureItem[] = [
  {
    title: <Translate id="homepage.feature1.title">Easy to Use</Translate>,
    description: (
      <Translate id="homepage.feature1.description">
        Description text...
      </Translate>
    ),
  },
  // Add more features...
];
```

### Adding Custom Pages

**Location:** `src/pages/`

**Naming:** `page-name.tsx` → `/page-name` URL

**Template:**
```tsx
import Layout from '@theme/Layout';
import Heading from '@theme/Heading';

export default function CustomPage() {
  return (
    <Layout
      title="Page Title"
      description="Page description for meta tags">
      <main>
        <Heading as="h1">Page Heading</Heading>
        {/* Page content */}
      </main>
    </Layout>
  );
}
```

---

## Git Workflow

### Branch Strategy

- **main** - Production-ready documentation
- **feature/** - New features or major additions
- **fix/** - Bug fixes
- **docs/** - Documentation updates

### Commit Message Conventions

**Format:** `<type>: <description>`

**Types:**
- `docs:` - Documentation changes
- `feat:` - New features
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `style:` - Formatting changes
- `refactor:` - Code refactoring

**Examples:**
```
docs: add troubleshooting guide for installation
feat: add Discord link to navigation menu
fix: broken link in API documentation
chore: update dependencies to latest versions
```

### Pre-Commit Checklist

Before committing changes, ensure:

1. ✅ Content is accurate and up-to-date
2. ✅ All links work (internal and external)
3. ✅ Images are optimized and display correctly
4. ✅ Code examples are tested and work
5. ✅ TypeScript type checking passes (`npm run typecheck`)
6. ✅ Site builds without errors (`npm run build`)
7. ✅ Commit message follows conventions
8. ✅ No sensitive information in commits

### What NOT to Commit

**From .gitignore:**
```
/node_modules         # Dependencies
/build                # Build output
.docusaurus           # Generated files
.cache-loader         # Cache
.DS_Store             # MacOS files
.env.*                # Environment files
```

**Never commit:**
- API keys or tokens
- Build artifacts
- node_modules
- IDE-specific files (unless .editorconfig)
- Sensitive data

---

## Common Tasks for AI Assistants

### 1. Adding a New Documentation Page

**Steps:**
1. Create file in `docs/` with `.md` extension
2. Add frontmatter (title, sidebar_position)
3. Write content in Markdown
4. Add to sidebar if needed (usually auto-generated)
5. Test locally with `npm start`
6. If bilingual support needed, create Japanese version

**Example:**
```markdown
---
sidebar_position: 5
title: Troubleshooting
---

# Troubleshooting Guide

## Common Issues

### Issue 1
Solution...
```

### 2. Updating API Documentation

**Steps:**
1. Edit `openapi/openapi.yaml`
2. Run `npm run docusaurus gen-api-docs api`
3. Review generated files in `docs/api/`
4. Test with `npm start`
5. Commit both source and generated files

### 3. Adding a Blog Post

**Steps:**
1. Create file: `blog/YYYY-MM-DD-slug.md`
2. Add required frontmatter
3. Write content
4. Add truncate marker if needed
5. Test with `npm start`
6. Optionally add Japanese translation

### 4. Updating Navigation

**For navbar:**
Edit `docusaurus.config.ts` → `themeConfig.navbar.items`

**For sidebar:**
Edit `sidebars.ts` or add frontmatter to docs

**For footer:**
Edit `docusaurus.config.ts` → `themeConfig.footer.links`

### 5. Adding Images/Assets

**Steps:**
1. Optimize image (compress, resize)
2. Add to appropriate `static/img/` subdirectory
3. Reference in Markdown: `![Alt](/img/path/to/image.png)`
4. Commit image file

### 6. Fixing Broken Links

**Detection:**
- Build will warn about broken links
- Manual testing with `npm run build`

**Fix:**
- Update link to correct path
- Use relative paths for internal links
- Verify with build

### 7. Translating Content to Japanese

**Steps:**
1. Identify English source file
2. Create mirror structure in `i18n/ja/`
3. Copy frontmatter exactly
4. Translate content
5. Test with `npm run start -- --locale ja`

---

## TypeScript Conventions

### Configuration

**tsconfig.json:**
```json
{
  "extends": "@docusaurus/tsconfig",
  "compilerOptions": {
    "baseUrl": "."
  }
}
```

**Strict mode:** Enabled (via Docusaurus preset)

### Type Imports

**Prefer:**
```typescript
import type {Config} from '@docusaurus/types';
import type * as Preset from '@docusaurus/preset-classic';
```

**For values:**
```typescript
import {themes as prismThemes} from 'prism-react-renderer';
```

### React Components

**Functional components with types:**
```typescript
import type {ReactNode} from 'react';

type FeatureItem = {
  title: ReactNode;
  description: ReactNode;
};

function Feature({title, description}: FeatureItem): ReactNode {
  return (
    <div>
      <h3>{title}</h3>
      <p>{description}</p>
    </div>
  );
}
```

---

## Performance Best Practices

### Image Optimization

1. **Compress images** before adding to repository
2. **Use appropriate formats:**
   - PNG for screenshots with text
   - JPEG for photos
   - GIF for short animations
   - SVG for logos and icons
3. **Resize to maximum needed dimensions**
4. **Consider lazy loading** for image-heavy pages

### Build Optimization

1. **Keep dependencies updated** but test thoroughly
2. **Minimize custom JavaScript** - prefer markdown
3. **Use code splitting** for large components
4. **Monitor bundle size** with build output

### Content Optimization

1. **Break long pages** into sections
2. **Use proper heading hierarchy** (h1 → h2 → h3)
3. **Optimize for SEO** with good titles and descriptions
4. **Link related content** for better navigation

---

## Troubleshooting

### Common Issues

**Issue: Build fails with "Cannot find module"**
- **Solution:** Run `npm install` to ensure all dependencies are installed

**Issue: Changes not appearing**
- **Solution:** Run `npm run clear` to clear cache, then restart dev server

**Issue: TypeScript errors**
- **Solution:** Run `npm run typecheck` to see all errors, fix type issues

**Issue: API docs not updating**
- **Solution:** Ensure you regenerated with `npm run docusaurus gen-api-docs api`

**Issue: Broken links in build**
- **Solution:** Check build output for broken link warnings, update links

**Issue: Locale not working**
- **Solution:** Ensure locale is defined in docusaurus.config.ts i18n.locales

### Debug Mode

**Enable verbose logging:**
```bash
npm run start -- --verbose
npm run build -- --verbose
```

### Cache Issues

**Clear all caches:**
```bash
npm run clear
rm -rf .docusaurus .cache-loader
npm run build
```

---

## Resources and Links

### Official Documentation
- [Docusaurus Documentation](https://docusaurus.io/)
- [Docusaurus OpenAPI Plugin](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/)

### MCP Router Related
- [MCP Router Website](https://mcp-router.net)
- [MCP Router App Releases](https://github.com/mcp-router/mcp-router/releases)
- [Community Discord](https://discord.com/invite/dwG9jPrhxB)
- [X/Twitter](https://x.com/mcp_router)

### OpenAPI
- [OpenAPI 3.0 Specification](https://swagger.io/specification/)
- [OpenAPI Generator](https://openapi-generator.tech/)

---

## Key Conventions Summary

### DO's ✅

- **DO** edit `openapi/openapi.yaml` for API changes
- **DO** regenerate API docs after OpenAPI changes
- **DO** test builds before committing
- **DO** use TypeScript types
- **DO** follow commit message conventions
- **DO** optimize images before adding
- **DO** provide bilingual content when possible
- **DO** use descriptive filenames
- **DO** add alt text to images
- **DO** test both light and dark themes

### DON'Ts ❌

- **DON'T** edit files in `docs/api/` manually
- **DON'T** commit node_modules or build artifacts
- **DON'T** hardcode absolute URLs (use relative paths)
- **DON'T** add large unoptimized images
- **DON'T** skip type checking
- **DON'T** forget to test translations
- **DON'T** break existing links
- **DON'T** commit without testing locally
- **DON'T** use emojis excessively (keep professional)

---

## Quick Reference Commands

```bash
# Development
npm install                          # Install dependencies
npm start                           # Start dev server
npm run typecheck                   # Check TypeScript
npm run build                       # Production build
npm run serve                       # Preview build

# API Documentation
npm run docusaurus gen-api-docs api # Generate API docs

# Internationalization
npm run start -- --locale ja        # Start in Japanese
npm run build -- --locale ja        # Build Japanese version

# Maintenance
npm run clear                       # Clear cache
npm run docusaurus --help           # See all commands

# Utilities
npm run write-translations -- --locale ja  # Extract translatable strings
npm run write-heading-ids                  # Auto-generate heading IDs
```

---

## File Modification Priority

**High Priority (Modify Often):**
- `docs/*.md` - Documentation content
- `blog/*.md` - Blog posts
- `openapi/openapi.yaml` - API specification

**Medium Priority (Modify Occasionally):**
- `docusaurus.config.ts` - Site configuration
- `sidebars.ts` - Navigation structure
- `i18n/ja/**/*` - Japanese translations
- `static/img/**/*` - Images and assets

**Low Priority (Rarely Modify):**
- `src/pages/index.tsx` - Homepage
- `src/css/custom.css` - Custom styles
- `package.json` - Dependencies
- `tsconfig.json` - TypeScript config

**Never Modify:**
- `docs/api/**/*` - Auto-generated
- `node_modules/**/*` - Dependencies
- `.docusaurus/**/*` - Build cache

---

## Contact and Support

**For AI Assistants:**
- Refer to this guide for all development questions
- Check UPDATES.md for current status and priorities
- Follow conventions strictly to maintain code quality
- When in doubt, prefer markdown over custom React components

**For Humans:**
- GitHub Issues: Report bugs or request features
- Discord: Community support and discussions
- X/Twitter: Follow @mcp_router for updates

---

*This guide is maintained to help AI assistants work effectively with this codebase. When in doubt, refer to official Docusaurus documentation.*

**Version:** 1.0.0
**Last Updated:** November 17, 2025
