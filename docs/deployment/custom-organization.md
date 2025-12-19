# Custom Organization Deployment

This guide is for developers building applications for their own organization on the ibl.ai platform.

## Prerequisites

Before starting, ensure you have:

- ✅ An active organization on the ibl.ai platform
- ✅ Your organization's API credentials (contact your org admin)
- ✅ A working iblai-js application running locally
- ✅ A Vercel, Netlify, or similar hosting account

## Step 1: Obtain Your Organization Credentials

You'll need the following from your organization administrator:

| Credential | Description | Example |
|------------|-------------|---------|
| **Organization Key** | Your org's unique identifier | `mycompany` |
| **DM URL** | Data Manager API endpoint | `https://mycompany.manager.iblai.app` |
| **LMS URL** | Learning Management System URL | `https://mycompany.learn.iblai.app` |
| **Auth URL** | Authentication service URL | `https://login.iblai.app` |

> **Note:** If you don't have these credentials, contact your organization administrator or [ibl.ai support](https://ibl.ai/contact).

---

## Step 2: Configure Environment Variables

Create a `.env.local` file in your project root:

```env
# Authentication
NEXT_PUBLIC_AUTH_URL=https://login.iblai.app

# Your Organization's API Endpoints
NEXT_PUBLIC_DM_URL=https://yourorg.manager.iblai.app
NEXT_PUBLIC_LMS_URL=https://yourorg.learn.iblai.app

# Organization Configuration
NEXT_PUBLIC_ORG_KEY=yourorg
NEXT_PUBLIC_MAIN_TENANT_KEY=yourorg

# Application Identity
NEXT_PUBLIC_APP_NAME=my-custom-app
```

### Environment Variable Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXT_PUBLIC_AUTH_URL` | Yes | ibl.ai authentication service (usually `https://login.iblai.app`) |
| `NEXT_PUBLIC_DM_URL` | Yes | Your organization's Data Manager API URL |
| `NEXT_PUBLIC_LMS_URL` | Yes | Your organization's LMS URL |
| `NEXT_PUBLIC_ORG_KEY` | Yes | Your organization's unique key |
| `NEXT_PUBLIC_MAIN_TENANT_KEY` | Yes | Usually same as ORG_KEY for custom orgs |
| `NEXT_PUBLIC_APP_NAME` | Yes | Your application's name (used in auth redirects) |

---

## Step 3: Create Configuration File

Create `lib/config.ts`:

```typescript
// lib/config.ts
export const config = {
  // API Endpoints
  authUrl: () => process.env.NEXT_PUBLIC_AUTH_URL || 'https://login.iblai.app',
  dmUrl: () => process.env.NEXT_PUBLIC_DM_URL || '',
  lmsUrl: () => process.env.NEXT_PUBLIC_LMS_URL || '',
  
  // Organization
  orgKey: () => process.env.NEXT_PUBLIC_ORG_KEY || '',
  mainTenantKey: () => process.env.NEXT_PUBLIC_MAIN_TENANT_KEY || '',
  
  // Application
  appName: process.env.NEXT_PUBLIC_APP_NAME || 'custom-app',
  
  // Helper: Get current origin for redirects
  getOrigin: () => {
    if (typeof window === 'undefined') return '';
    return window.location.origin;
  },
};

// Validation helper
export function validateConfig() {
  const required = ['dmUrl', 'lmsUrl', 'orgKey'] as const;
  const missing = required.filter(key => !config[key]());
  
  if (missing.length > 0) {
    console.error(`Missing required config: ${missing.join(', ')}`);
    return false;
  }
  return true;
}
```

---

## Step 4: Initialize Data Layer

Create `lib/init-data-layer.ts`:

```typescript
// lib/init-data-layer.ts
import { initializeDataLayer, LocalStorageService } from '@iblai/iblai-js';
import { config, validateConfig } from './config';

export function setupDataLayer() {
  // Validate configuration
  if (!validateConfig()) {
    throw new Error('Invalid configuration. Check your environment variables.');
  }

  // Initialize the data layer
  initializeDataLayer(
    config.dmUrl(),
    config.lmsUrl(),
    LocalStorageService.getInstance(),
    {
      // Handle 401 Unauthorized - redirect to login
      401: () => {
        console.log('[auth] Session expired, redirecting to login...');
        const redirectUrl = `${config.authUrl()}/login?app=${config.appName}&redirect-to=${config.getOrigin()}`;
        window.location.href = redirectUrl;
      },
      
      // Handle 402 Payment Required - subscription issue
      402: () => {
        console.log('[billing] Subscription limit reached');
        // Optionally redirect to billing page or show modal
      },
    }
  );
}
```

---

## Step 5: Set Up Providers

Create `providers/app-providers.tsx`:

```tsx
// providers/app-providers.tsx
'use client';

import { useEffect, useState } from 'react';
import { Provider } from 'react-redux';
import {
  AuthProvider,
  TenantProvider,
  MentorProvider,
  LocalStorageService,
  ANONYMOUS_USERNAME,
  store,
} from '@iblai/iblai-js';
import { setupDataLayer } from '@/lib/init-data-layer';
import { config } from '@/lib/config';

interface AppProvidersProps {
  children: React.ReactNode;
}

export function AppProviders({ children }: AppProvidersProps) {
  const [isReady, setIsReady] = useState(false);

  useEffect(() => {
    // Initialize data layer on mount
    setupDataLayer();
    setIsReady(true);
  }, []);

  if (!isReady) {
    return <div>Loading...</div>; // Or your loading component
  }

  return (
    <Provider store={store}>
      <AuthProvider
        redirectToAuthSpa={(path) => {
          window.location.href = `${config.authUrl()}/login?app=${config.appName}&redirect-to=${config.getOrigin()}${path || ''}`;
        }}
        hasNonExpiredAuthToken={() => {
          // Check if user has valid token
          const token = LocalStorageService.getInstance().getItem('access_token');
          return !!token;
        }}
        username={LocalStorageService.getInstance().getItem('username') || ANONYMOUS_USERNAME}
        pathname={typeof window !== 'undefined' ? window.location.pathname : ''}
        storageService={LocalStorageService.getInstance()}
        fallback={<div>Authenticating...</div>}
      >
        <TenantProvider
          orgKey={config.orgKey()}
          storageService={LocalStorageService.getInstance()}
          fallback={<div>Loading organization...</div>}
        >
          {children}
        </TenantProvider>
      </AuthProvider>
    </Provider>
  );
}
```

---

## Step 6: Create SSO Login Page

Every iblai-js application needs an `/sso-login` route to handle authentication callbacks.

Create `app/sso-login/page.tsx`:

```tsx
// app/sso-login/page.tsx
'use client';

import { Suspense } from 'react';
import { SsoLogin } from '@iblai/iblai-js/next';

const LOCAL_STORAGE_KEYS = {
  CURRENT_TENANT: 'current_tenant',
  USER_DATA: 'user_data',
  TENANTS: 'tenants',
};

function SsoLoginContent() {
  return (
    <SsoLogin
      localStorageKeys={LOCAL_STORAGE_KEYS}
      redirectPathKey="redirect-to"
      defaultRedirectPath="/"
    />
  );
}

export default function SsoLoginPage() {
  return (
    <Suspense fallback={<div>Processing login...</div>}>
      <SsoLoginContent />
    </Suspense>
  );
}
```

---

## Step 7: Update Root Layout

Update `app/layout.tsx`:

```tsx
// app/layout.tsx
import { AppProviders } from '@/providers/app-providers';
import '@iblai/iblai-js/styles/base.css'; // Optional: iblai styling
import './globals.css';

export const metadata = {
  title: 'My iblai App',
  description: 'Built with iblai-js SDK',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <AppProviders>{children}</AppProviders>
      </body>
    </html>
  );
}
```

---

## Step 8: Test Locally

Before deploying, verify everything works locally:

```bash
# Install dependencies
pnpm install

# Build the application
pnpm build

# Start development server
pnpm dev
```

**Test checklist:**
- [ ] App loads without errors
- [ ] Environment variables are read correctly
- [ ] Login redirects to auth SPA
- [ ] SSO callback works (`/sso-login` receives data)
- [ ] API calls work (check Network tab)
- [ ] User data persists after login

---

## Step 9: Deploy

Once local testing passes, deploy to your hosting platform:

📖 **[Deploy to Vercel](./vercel.md)** - Recommended for Next.js apps

---

## Troubleshooting

### "Invalid configuration" Error

**Cause:** Missing environment variables.

**Solution:** Verify all required variables are in `.env.local`:
```bash
# Check your env file
cat .env.local

# Required variables:
# NEXT_PUBLIC_AUTH_URL
# NEXT_PUBLIC_DM_URL
# NEXT_PUBLIC_LMS_URL
# NEXT_PUBLIC_ORG_KEY
```

### API Calls Return 401

**Cause:** Authentication token missing or expired.

**Solution:**
1. Clear localStorage: `localStorage.clear()`
2. Reload the page
3. Log in again through the auth SPA

### SSO Login Doesn't Redirect Back

**Cause:** Incorrect `redirect-to` parameter or callback URL.

**Solution:**
1. Verify your app's domain is allowlisted in the ibl.ai auth config
2. Check that `/sso-login` route exists
3. Verify `NEXT_PUBLIC_APP_NAME` matches your registered app

### CORS Errors

**Cause:** Your domain isn't allowlisted in the API.

**Solution:** Contact your organization admin to add your domain to the CORS allowlist.

---

## Security Best Practices

1. **Never commit `.env.local`** - Add it to `.gitignore`
2. **Use environment variables** in deployment platform, not hardcoded values
3. **Validate tokens** before making sensitive API calls
4. **Use HTTPS** in production
5. **Implement proper error handling** for auth failures

---

## Next Steps

- 📖 [Deploy to Vercel](./vercel.md)
- 📖 [Add Chat Functionality](../quickstart/README.md#chat-integration)
- 📖 [Customize UI Components](../quickstart/README.md#styling-guide)
