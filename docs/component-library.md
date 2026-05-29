# Component Library Guide

This document establishes the standards for UI components in the Link Shortener project. **All UI elements must use shadcn/ui components exclusively. Do not create custom components.**

## Quick Reference

- **Component Library**: shadcn/ui (only)
- **Installation**: Use `npx shadcn-ui@latest add <component-name>` to add components
- **Styling**: Tailwind CSS (configured via shadcn/ui)
- **Location**: All shadcn components are installed in `components/ui/`
- **Custom Components**: Forbidden—use shadcn/ui for all UI needs

---

## Core Principle

**No custom UI components are permitted.** Every button, input, dialog, card, and other UI element must come from shadcn/ui. This ensures:
- Consistent design language across the application
- Reduced maintenance burden
- Accessibility compliance out of the box
- Faster development with pre-built, tested components

---

## Using shadcn/ui Components

### Adding a Component

When you need a new UI component:

1. Check the [shadcn/ui components library](https://ui.shadcn.com) for the component
2. Run: `npx shadcn-ui@latest add <component-name>`
3. Import and use from `components/ui/`

Example:
```tsx
import { Button } from "@/components/ui/button";

export function MyComponent() {
  return <Button variant="outline">Click me</Button>;
}
```

### Component Location

All shadcn/ui components live in `components/ui/`. Example structure:
```
components/
  ui/
    button.tsx
    card.tsx
    input.tsx
    dialog.tsx
```

---

## Composition

Build complex UIs by composing shadcn/ui components. Create application-specific components in `components/` (not in `components/ui/`) that combine multiple shadcn/ui components:

```tsx
// ✅ GOOD: Application-specific component combining shadcn/ui
// components/link-form.tsx
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export function LinkForm() {
  return (
    <form>
      <Input placeholder="Enter URL" />
      <Button type="submit">Shorten Link</Button>
    </form>
  );
}
```

```tsx
// ❌ BAD: Custom styled button instead of using shadcn/ui
// components/custom-button.tsx
export function CustomButton() {
  return (
    <button className="bg-blue-500 text-white px-4 py-2 rounded">
      Click me
    </button>
  );
}
```

---

## Variants and Props

Each shadcn/ui component provides variants and props for customization. Use component props and Tailwind classes instead of creating variants:

```tsx
// ✅ GOOD: Use component variants
<Button variant="destructive">Delete</Button>
<Button size="sm">Small Button</Button>

// ✅ GOOD: Add Tailwind classes
<Button className="w-full">Full Width</Button>
```

---

## Last Updated
May 2026 · Link Shortener Project
