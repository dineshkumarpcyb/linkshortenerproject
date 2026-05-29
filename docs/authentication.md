# Authentication Guide

This document covers all authentication patterns for the Link Shortener project. **Clerk is the sole authentication provider.** No other auth methods should be used.

## Quick Reference

- **Provider**: Clerk (only)
- **Setup**: `ClerkProvider` wraps the app in `app/layout.tsx`
- **User Checks**: Use `auth()` for server-side, `useAuth()` for client-side
- **Protected Routes**: Implement via middleware or server-side auth checks
- **Sign In/Up**: Always use Clerk modals, never redirect to separate pages

---

## Core Setup

### ClerkProvider in Layout

The app layout must wrap all routes with `ClerkProvider`:

```tsx
import { ClerkProvider } from "@clerk/nextjs";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <ClerkProvider>{children}</ClerkProvider>
      </body>
    </html>
  );
}
```

This enables all Clerk components and hooks throughout the app.

---

## Accessing User Information

### Server Components

Use the `auth()` function from `@clerk/nextjs/server`:

```tsx
import { auth } from "@clerk/nextjs/server";

export default async function Dashboard() {
  const { userId, sessionId } = auth();

  if (!userId) {
    // Handle unauthenticated state
    redirect("/");
  }

  return <div>Welcome, {userId}</div>;
}
```

The `auth()` function returns:
- `userId`: Unique user identifier (null if not signed in)
- `sessionId`: Active session identifier
- Other user metadata as needed

### Client Components

Use the `useAuth()` hook from `@clerk/nextjs`:

```tsx
"use client";

import { useAuth } from "@clerk/nextjs";

export function UserStatus() {
  const { userId, isLoaded } = useAuth();

  if (!isLoaded) return <div>Loading...</div>;

  return <div>{userId ? "Signed in" : "Signed out"}</div>;
}
```

The `useAuth()` hook returns:
- `userId`: Current user ID (null if not signed in)
- `isLoaded`: Whether auth state has loaded
- Other utilities for managing auth

---

## Protected Routes

### Pattern: Server-Side Protection

Protect routes by checking auth on the server and redirecting if needed:

```tsx
import { auth, redirect } from "@clerk/nextjs/server";

export default async function ProtectedPage() {
  const { userId } = auth();

  if (!userId) {
    redirect("/"); // Redirect unsigned-in users to home
  }

  return <div>Protected content</div>;
}
```

This approach:
- Runs on the server (secure)
- Prevents client-side flash of content
- Redirects before rendering the page

### Pattern: /dashboard Route

The `/dashboard` route **must require authentication**:

```
app/
  dashboard/
    page.tsx
```

The dashboard page should:
1. Check `auth()` for `userId`
2. Redirect to `/` if not authenticated
3. Render protected content if authenticated

### Pattern: Homepage Redirect

The homepage at `/` should redirect logged-in users to `/dashboard`:

```tsx
// app/page.tsx
import { auth, redirect } from "@clerk/nextjs/server";

export default async function Home() {
  const { userId } = auth();

  // Redirect signed-in users to dashboard
  if (userId) {
    redirect("/dashboard");
  }

  // Render sign-in/up options for unsigned-in users
  return <div>Welcome. Sign in or sign up above.</div>;
}
```

---

## Sign In / Sign Up Modals

### Clerk Modal Components

Sign in and sign up **must always launch as modals**, never as separate pages. Use these Clerk components:

```tsx
import { SignInButton, SignUpButton } from "@clerk/nextjs";

export function AuthButtons() {
  return (
    <div className="flex gap-2">
      <SignInButton mode="modal" />
      <SignUpButton mode="modal" />
    </div>
  );
}
```

**Important**: Always include `mode="modal"` to ensure modals open inline rather than navigating to separate pages.

### Conditional Display

Use `Show` component to display auth buttons conditionally:

```tsx
import { Show, SignInButton, SignUpButton, UserButton } from "@clerk/nextjs";

export function Header() {
  return (
    <header className="flex gap-3">
      <Show when="signed-out">
        <SignInButton mode="modal" />
        <SignUpButton mode="modal" />
      </Show>
      <Show when="signed-in">
        <UserButton />
      </Show>
    </header>
  );
}
```

This pattern:
- Shows sign in/up buttons only when logged out
- Shows user menu only when logged in
- No flashing or hydration mismatches

---

## Common Patterns

### Check Auth in Layout Component

```tsx
// app/layout.tsx
import { Show, SignInButton, SignUpButton, UserButton } from "@clerk/nextjs";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <ClerkProvider>
          <header>
            <Show when="signed-out">
              <SignInButton mode="modal" />
              <SignUpButton mode="modal" />
            </Show>
            <Show when="signed-in">
              <UserButton />
            </Show>
          </header>
          {children}
        </ClerkProvider>
      </body>
    </html>
  );
}
```

### Protect Multiple Routes

For routes that require authentication, always start with:

```tsx
const { userId } = auth();
if (!userId) redirect("/");
```

This is the standard pattern across all protected pages.

---

## Environment Variables

Clerk requires these env vars (set in `.env.local`):

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<your_key>
CLERK_SECRET_KEY=<your_secret>
```

These are configured during Clerk project setup.

---

## Key Rules

1. ✅ **Only Clerk** – No alternative auth methods
2. ✅ **Modals for sign in/up** – Never use separate pages
3. ✅ **Server-side protection** – Redirect before rendering
4. ✅ **/dashboard protected** – Requires authentication
5. ✅ **Homepage redirects signed-in users** – To /dashboard
6. ✅ **Use `auth()` server-side** – Never send secrets to client
7. ✅ **Use `useAuth()` client-side** – For client-only checks

---

## Related Documentation

- [Component Organization](component-organization.md) – Where to place auth components
- [Next.js Conventions](nextjs-conventions.md) – Server vs. client components
- [Coding Standards](coding-standards.md) – General code quality rules

---

Last Updated: May 2026
