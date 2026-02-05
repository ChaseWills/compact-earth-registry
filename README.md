# compact-earth

A [shadcn/ui custom registry](https://ui.shadcn.com/docs/registry) with compact UI components and a warm earth-tone theme.

16 compact UI components, a light/dark theme with warm earth tones, and theme utilities — installable with a single `npx shadcn` command.

## Quick Start

### 1. Init shadcn in your project

```bash
npx shadcn@latest init
```

### 2. Add the registry

In your `components.json`, add:

```json
{
  "registries": {
    "compact-earth": "https://raw.githubusercontent.com/ChaseWills/compact-earth-registry/master/public/r"
  }
}
```

### 3. Install the theme

```bash
npx shadcn@latest add compact-earth/themes/compact-earth
```

### 4. Install components

```bash
# Install individually
npx shadcn@latest add compact-earth/button compact-earth/card compact-earth/input

# Or install everything
npx shadcn@latest add compact-earth/button compact-earth/card compact-earth/input compact-earth/select compact-earth/dialog compact-earth/tabs compact-earth/table compact-earth/badge compact-earth/tooltip compact-earth/popover compact-earth/collapsible compact-earth/label compact-earth/separator compact-earth/textarea compact-earth/drawer compact-earth/pagination compact-earth/theme-provider compact-earth/theme-toggle
```

## What's Included

### Theme

| Item | Description |
|------|-------------|
| `themes/compact-earth` | Warm earth-tone light/dark CSS variables, scrollbar styles, and animation keyframes |

### UI Components

| Component | Dependencies |
|-----------|-------------|
| `button` | @radix-ui/react-slot, class-variance-authority |
| `card` | — |
| `input` | — |
| `select` | @radix-ui/react-select, lucide-react |
| `dialog` | @radix-ui/react-dialog, lucide-react |
| `tabs` | @radix-ui/react-tabs |
| `table` | — |
| `badge` | class-variance-authority |
| `tooltip` | @radix-ui/react-tooltip |
| `popover` | @radix-ui/react-popover |
| `collapsible` | @radix-ui/react-collapsible |
| `label` | @radix-ui/react-label |
| `separator` | @radix-ui/react-separator |
| `textarea` | — |
| `drawer` | vaul |
| `pagination` | lucide-react |

### Utilities

| Item | Description |
|------|-------------|
| `utils` | `cn()` helper (clsx + tailwind-merge) |
| `theme-provider` | next-themes wrapper component |
| `theme-toggle` | Light/dark mode toggle button |

## Theme Preview

The compact-earth theme uses warm, earthy HSL values:

- **Light** — Cream backgrounds, warm brown text, soft borders
- **Dark** — Deep brown backgrounds, warm off-white text, subtle borders

All components use compact sizing (smaller heights, tighter padding) compared to default shadcn/ui.

## Development

```bash
# Install dependencies
npm install

# Rebuild the registry after making changes
npm run build
```

The build generates JSON files in `public/r/` which are served as the registry.
