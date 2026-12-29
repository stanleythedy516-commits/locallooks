# Vercel Web Analytics Integration Guide

This project has been configured with the `@vercel/analytics` package (v1.4.1).

## Installation Status

✅ Package installed: `@vercel/analytics` has been added to the root `package.json` dependencies.

## Next Steps: Framework-Specific Integration

Once your web workspace is fully set up, follow the appropriate integration instructions below based on your framework.

### For Next.js (App Router)

If you're using Next.js with the App Router, add the Analytics component to your root layout file:

**File: `web/app/layout.tsx` (or `.jsx`)**

```typescript
import { Analytics } from '@vercel/analytics/next';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

### For Next.js (Pages Router)

If you're using Next.js with the Pages Router, add the Analytics component to your custom App component:

**File: `web/pages/_app.tsx` (or `.jsx`)**

```typescript
import { Analytics } from '@vercel/analytics/next';
import type { AppProps } from 'next/app';

export default function MyApp({ Component, pageProps }: AppProps) {
  return (
    <>
      <Component {...pageProps} />
      <Analytics />
    </>
  );
}
```

### For React (Create React App or Vite)

If you're using a React application without Next.js:

**File: `web/src/App.tsx` (or `.jsx`)**

```typescript
import { Analytics } from '@vercel/analytics/react';

export default function App() {
  return (
    <div>
      {/* Your app content */}
      <Analytics />
    </div>
  );
}
```

### For Vue.js

If you're using Vue.js:

**File: `web/src/App.vue`**

```vue
<script setup lang="ts">
import { Analytics } from '@vercel/analytics/vue';
</script>

<template>
  <Analytics />
  <!-- Your app content -->
</template>
```

### For SvelteKit

If you're using SvelteKit:

**File: `web/src/routes/+layout.ts`**

```typescript
import { dev } from '$app/environment';
import { injectAnalytics } from '@vercel/analytics/sveltekit';

injectAnalytics({ mode: dev ? 'development' : 'production' });
```

### For Remix

If you're using Remix:

**File: `web/app/root.tsx`**

```typescript
import { Analytics } from '@vercel/analytics/remix';

export default function App() {
  return (
    <html lang="en">
      <body>
        <Analytics />
        <Outlet />
        {/* other components */}
      </body>
    </html>
  );
}
```

### For Nuxt

If you're using Nuxt:

**File: `web/nuxt.config.ts`**

```typescript
export default defineNuxtConfig({
  modules: ['@vercel/analytics'],
});
```

### For Astro

If you're using Astro:

**File: `web/src/layouts/Base.astro`**

```astro
---
import Analytics from '@vercel/analytics/astro';
---

<html lang="en">
  <head>
    <Analytics />
  </head>
  <body>
    <slot />
  </body>
</html>
```

## Enabling Analytics in Vercel Dashboard

After integrating the component:

1. **Deploy your application** to Vercel
2. **Navigate to your project** in the Vercel dashboard
3. Go to the **Analytics** tab
4. Click the **Enable** button
5. **Redeploy** your application if needed

## Verification

After deployment, you can verify the analytics are working by:

1. Opening your deployed website
2. Opening the browser's Developer Tools (Network tab)
3. Looking for requests to analytics endpoints (typically `/_vercel/insights/...`)
4. Checking your Vercel dashboard Analytics tab for incoming data

## Additional Resources

- [Official Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [Vercel Analytics Quickstart](https://vercel.com/docs/analytics/quickstart)
- [@vercel/analytics NPM Package](https://www.npmjs.com/package/@vercel/analytics)

## Notes

- Analytics data may take a few minutes to appear in the dashboard
- The package works in both development and production environments
- In development, analytics events are logged to the console
- No additional configuration is required for basic page view tracking
- The Analytics component should be placed once at the root level of your application

---

**Package Version:** 1.4.1  
**Installation Date:** 2026-12-29  
**Documentation Source:** https://vercel.com/docs/analytics/quickstart
