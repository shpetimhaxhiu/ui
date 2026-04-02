# CLAUDE.md

This file provides guidance for AI assistants working on this repository.

## Project Overview

This is **shadcn/ui** — a monorepo containing a React component library built on Radix UI primitives with Tailwind CSS, a CLI tool for adding components to user projects, and a documentation/demo website.

## Repository Structure

```
/
├── apps/
│   └── www/                  # Next.js 13 documentation & demo site
├── packages/
│   └── cli/                  # shadcn-ui CLI tool (published to npm)
├── templates/
│   └── next-template/        # Next.js starter template
├── .changeset/               # Changesets for versioning
├── .github/                  # GitHub Actions workflows
├── scripts/                  # Build & sync scripts
├── turbo.json                # Turbo monorepo pipeline config
├── pnpm-workspace.yaml       # pnpm workspace definitions
├── tailwind.config.cjs       # Root Tailwind config
├── prettier.config.cjs       # Root Prettier config
└── tsconfig.json             # Root TypeScript config
```

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 13 (app directory) |
| Language | TypeScript 4.9.5 |
| UI Library | React 18 |
| Component Primitives | Radix UI (30+ packages) |
| Styling | Tailwind CSS 3.3 |
| Variant Management | Class Variance Authority (CVA) |
| Class Utilities | clsx + tailwind-merge via `cn()` |
| Forms | React Hook Form + Zod |
| Documentation | Contentlayer + MDX |
| Syntax Highlighting | Shiki |
| Charts | Recharts |
| Tables | TanStack React Table |
| Icons | Lucide React |
| Package Manager | pnpm 8.5+ |
| Build Orchestration | Turbo 1.9.9 |
| CLI Bundler | tsup |

## Development Workflow

### Prerequisites

- Node.js 16+
- pnpm 8.5+

### Setup

```bash
pnpm install
```

### Common Commands

```bash
# Start all dev servers (www + CLI watch)
pnpm dev

# Build everything
pnpm build

# Build only the CLI
pnpm build:cli

# Build only components
pnpm build:components

# Lint, typecheck, and format check (all at once)
pnpm check

# Fix lint issues
pnpm lint:fix

# Format files
pnpm format:write

# Check formatting without writing
pnpm format:check

# Type checking
pnpm typecheck

# Sync templates
pnpm sync:templates
```

### Working on `apps/www`

The documentation site lives in `apps/www/`. It uses Next.js 13 app directory routing.

- Content (docs/guides) is in `apps/www/content/` as MDX files managed by Contentlayer
- UI components used in the site are in `apps/www/components/ui/`
- The `contentlayer.config.js` defines content schemas

### Working on `packages/cli`

The CLI lives in `packages/cli/src/`. It is bundled with tsup.

- Entry point: `packages/cli/src/index.ts`
- Utility helpers: `packages/cli/src/utils/`
- After editing, run `pnpm build:cli` to rebuild

### Working on `templates/next-template`

The template is synced via `pnpm sync:templates`. Modify template files directly; the sync script copies them into place.

## Code Conventions

### File & Directory Naming

- Component files: lowercase kebab-case (`button.tsx`, `dialog.tsx`)
- Hook files: camelCase with `use` prefix (`use-mounted.ts`)
- Type files: lowercase kebab-case (`site.ts`)
- Directories: lowercase kebab-case

### TypeScript

- Strict mode is enabled everywhere
- Extend HTML element attributes for component props:
  ```typescript
  export interface ButtonProps
    extends React.ButtonHTMLAttributes<HTMLButtonElement>,
            VariantProps<typeof buttonVariants> {}
  ```
- Use `React.forwardRef` for all DOM-wrapping components
- Export both the component and its variant function:
  ```typescript
  export { Button, buttonVariants }
  ```

### Component Pattern (CVA)

All UI components use Class Variance Authority for variants:

```typescript
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

const buttonVariants = cva(
  "inline-flex items-center ...", // base classes
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground ...",
        destructive: "bg-destructive ...",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 px-3",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
          VariantProps<typeof buttonVariants> {
  asChild?: boolean
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

### The `cn()` Utility

Always use `cn()` for combining class names. It merges `clsx` and `tailwind-merge`:

```typescript
import { cn } from "@/lib/utils"

cn("px-4 py-2", conditional && "bg-blue-500", className)
```

### Import Order (enforced by Prettier)

```typescript
// 1. React
import * as React from "react"

// 2. Next.js
import Link from "next/link"

// 3. Third-party packages
import { cva } from "class-variance-authority"

// 4. Internal types / config / lib
import { cn } from "@/lib/utils"
import type { SiteConfig } from "@/types"

// 5. Internal components (relative)
import { Button } from "@/components/ui/button"
```

### Theming & Colors

- Colors are defined as CSS custom properties using HSL values (no alpha channel in the variable, add it in usage)
- Dark mode is class-based (`dark:` prefix), managed by `next-themes`
- Semantic color tokens: `background`, `foreground`, `primary`, `secondary`, `muted`, `accent`, `destructive`, `popover`, `card`, `border`, `input`, `ring`
- Reference colors via CSS variables in Tailwind: `bg-primary`, `text-foreground`, etc.

### Radix UI Slot Pattern

Use `asChild` + Radix `Slot` for polymorphic components:

```typescript
import { Slot } from "@radix-ui/react-slot"

const Comp = asChild ? Slot : "button"
return <Comp {...props} />
```

## Commit Message Convention

Commits are enforced by commitlint using `@commitlint/config-conventional`:

```
feat(scope): add new thing
fix(scope): correct broken thing
chore: update dependencies
docs(www): fix broken link
```

Valid types: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `test`, `ci`, `build`, `perf`, `revert`

## CI / Quality Gates

GitHub Actions runs on PRs (`.github/workflows/code-check.yml`):

1. **Lint** — ESLint with Next.js, Turbo, and Tailwind plugins
2. **Format check** — Prettier (must pass `pnpm format:check`)
3. **Type check** — `pnpm typecheck`

**There are no automated tests.** Code quality is maintained through linting, type checking, and formatting.

## Versioning & Releases

- Changesets (`@changesets/cli`) manages versioning and changelogs
- `pnpm release` — bumps versions based on changesets
- `pnpm pub:beta` / `pnpm pub:release` — publishes CLI to npm
- Release automation runs via `.github/workflows/release.yml`

## Environment Variables

| Variable | Where Used | Notes |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | www build | Public site URL |
| `UPSTASH_REDIS_REST_URL` | www | Optional, for rate limiting |
| `UPSTASH_REDIS_REST_TOKEN` | www | Optional, for rate limiting |
| `COMPONENTS_BASE_URL` | www | Base URL for components API |

## Key Files Reference

| File | Purpose |
|---|---|
| `apps/www/lib/utils.ts` | `cn()`, `formatDate()`, `absoluteUrl()` |
| `apps/www/lib/fonts.ts` | Font loading (Inter, JetBrains Mono) |
| `apps/www/config/site.ts` | Site-wide config object |
| `apps/www/contentlayer.config.js` | MDX content schema & transforms |
| `apps/www/components/ui/` | All UI components |
| `packages/cli/src/index.ts` | CLI entry point |
| `packages/cli/src/utils/` | CLI utility helpers |
| `turbo.json` | Task pipeline & cache configuration |
| `prettier.config.cjs` | Formatting rules (including import order) |
| `tailwind.config.cjs` | Design tokens & theme extension |

## What NOT to Do

- Do not add a testing framework without discussion — no tests exist by design currently
- Do not use `npm` or `yarn`; this project uses `pnpm` exclusively
- Do not inline Tailwind classes without using `cn()` when combining dynamic classes
- Do not bypass Husky git hooks (`--no-verify`)
- Do not skip Prettier formatting — CI will fail
- Do not create new components without following the CVA + forwardRef pattern
- Do not add dependencies without checking if they fit the existing stack
