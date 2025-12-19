# Main Tenant Deployment (Internal)

> ⚠️ **This guide is for ibl.ai team members with superadmin access only.**
>
> If you're an external developer or partner, see [Custom Organization Deployment](./custom-organization.md) instead.

This guide explains how to deploy applications as internal ibl.ai SPAs, similar to Mentor (`mentor.iblai.app`), Skills (`skills.iblai.app`), and other platform applications.

## Prerequisites

Before starting, ensure you have:

- ✅ **Superadmin access** to the ibl.ai platform
- ✅ Access to the ibl.ai internal deployment infrastructure
- ✅ Approval from the team lead for new SPA deployment
- ✅ A working iblai-js application running locally

## Understanding Main Tenant Deployment

### What is the Main Tenant?

The main tenant (`iblai`) is the root organization that has access to all other organizations on the platform. Apps deployed against the main tenant can:

- Access data from any organization
- Switch between organizations dynamically
- Provide platform-wide features (like analytics across all orgs)
- Act as the default experience for users without a specific org

### Main Tenant vs Custom Organization

| Aspect | Main Tenant | Custom Organization |
|--------|-------------|---------------------|
| **Access Scope** | All organizations | Single organization |
| **API Base URLs** | `base.manager.iblai.app` | `yourorg.manager.iblai.app` |
| **User Pool** | Platform-wide | Organization members only |
| **Deployment Domain** | `*.iblai.app` | Custom domain or subdomain |
| **Required Access** | Superadmin | Organization admin |

---

## Step 1: Environment Configuration

Create `.env.local` with main tenant configuration:

```env
# Main Tenant API Endpoints
NEXT_PUBLIC_AUTH_URL=https://login.iblai.app
NEXT_PUBLIC_DM_URL=https://base.manager.iblai.app
NEXT_PUBLIC_LMS_URL=https://learn.iblai.app

# Main Tenant Configuration
NEXT_PUBLIC_MAIN_TENANT_KEY=iblai
NEXT_PUBLIC_ORG_KEY=iblai

# Application Identity (choose a unique name)
NEXT_PUBLIC_APP_NAME=your-spa-name

# Optional: Feature Flags (if applicable)
NEXT_PUBLIC_ENABLE_ORG_SWITCHER=true
NEXT_PUBLIC_ENABLE_SUPERADMIN_FEATURES=true
```

### Main Tenant Environment Variables

| Variable | Value | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_AUTH_URL` | `https://login.iblai.app` | Central auth service |
| `NEXT_PUBLIC_DM_URL` | `https://base.manager.iblai.app` | Main tenant Data Manager |
| `NEXT_PUBLIC_LMS_URL` | `https://learn.iblai.app` | Main tenant LMS |
| `NEXT_PUBLIC_MAIN_TENANT_KEY` | `iblai` | Always `iblai` for main tenant |
| `NEXT_PUBLIC_APP_NAME` | Your app name | Must be registered with the platform |

---

## Step 2: Create Configuration File

Create `lib/config.ts`:

```typescript
// lib/config.ts
export const config = {
  // Main Tenant API Endpoints
  authUrl: () => process.env.NEXT_PUBLIC_AUTH_URL || 'https://login.iblai.app',
  dmUrl: () => process.env.NEXT_PUBLIC_DM_URL || 'https://base.manager.iblai.app',
  lmsUrl: () => process.env.NEXT_PUBLIC_LMS_URL || 'https://learn.iblai.app',
  
  // Main Tenant Keys
  mainTenantKey: () => process.env.NEXT_PUBLIC_MAIN_TENANT_KEY || 'iblai',
  orgKey: () => process.env.NEXT_PUBLIC_ORG_KEY || 'iblai',
  
  // Application
  appName: process.env.NEXT_PUBLIC_APP_NAME || 'platform-app',
  
  // Feature Flags
  enableOrgSwitcher: process.env.NEXT_PUBLIC_ENABLE_ORG_SWITCHER === 'true',
  enableSuperadminFeatures: process.env.NEXT_PUBLIC_ENABLE_SUPERADMIN_FEATURES === 'true',
  
  // Helper: Get current origin for redirects
  getOrigin: () => {
    if (typeof window === 'undefined') return '';
    return window.location.origin;
  },
};
```

---

## Step 3: Initialize Data Layer

Create `lib/init-data-layer.ts`:

```typescript
// lib/init-data-layer.ts
import { initializeDataLayer, LocalStorageService } from '@iblai/iblai-js';
import { config } from './config';

export function setupDataLayer() {
  initializeDataLayer(
    config.dmUrl(),
    config.lmsUrl(),
    LocalStorageService.getInstance(),
    {
      // Handle 401 Unauthorized
      401: () => {
        console.log('[auth] Session expired, redirecting to login...');
        redirectToAuthSpa();
      },
      
      // Handle 402 Payment Required
      402: () => {
        console.log('[billing] Subscription limit reached');
        handle402Error();
      },
    }
  );
}

function redirectToAuthSpa(path?: string) {
  const redirectPath = path || window.location.pathname + window.location.search;
  const loginUrl = `${config.authUrl()}/login?app=${config.appName}&redirect-to=${encodeURIComponent(config.getOrigin() + redirectPath)}`;
  window.location.href = loginUrl;
}

function handle402Error() {
  // Main tenant apps should handle subscription issues gracefully
  // This might show a modal, redirect to billing, or notify the user
  console.warn('Subscription limit reached - implement custom handling');
}
```

---

## Step 4: Set Up Providers with Org Switcher

Main tenant apps often need to switch between organizations. Create `providers/app-providers.tsx`:

```tsx
// providers/app-providers.tsx
'use client';

import { useEffect, useState } from 'react';
import { usePathname, useSearchParams } from 'next/navigation';
import { Provider } from 'react-redux';
import {
  AuthProvider,
  TenantProvider,
  MentorProvider,
  LocalStorageService,
  ANONYMOUS_USERNAME,
  store,
  redirectToAuthSpa,
  hasNonExpiredAuthToken,
} from '@iblai/iblai-js';
import { setupDataLayer } from '@/lib/init-data-layer';
import { config } from '@/lib/config';

interface AppProvidersProps {
  children: React.ReactNode;
}

export function AppProviders({ children }: AppProvidersProps) {
  const [isReady, setIsReady] = useState(false);
  const pathname = usePathname();
  const searchParams = useSearchParams();
  
  // Construct full pathname with search params
  const fullPathname = pathname + (searchParams.toString() ? `?${searchParams.toString()}` : '');

  useEffect(() => {
    setupDataLayer();
    setIsReady(true);
  }, []);

  if (!isReady) {
    return <div>Loading platform...</div>;
  }

  // Get username from storage
  const storageService = LocalStorageService.getInstance();
  const username = storageService.getItem('username') || ANONYMOUS_USERNAME;

  return (
    <Provider store={store}>
      <AuthProvider
        redirectToAuthSpa={redirectToAuthSpa}
        hasNonExpiredAuthToken={hasNonExpiredAuthToken}
        username={username}
        pathname={fullPathname}
        storageService={storageService}
        fallback={<div>Authenticating...</div>}
      >
        <TenantProvider
          orgKey={config.mainTenantKey()}
          storageService={storageService}
          enableOrgSwitcher={config.enableOrgSwitcher}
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

## Step 5: Create SSO Login Page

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

## Step 6: Add Superadmin Features (Optional)

If your app needs superadmin-specific features:

```tsx
// hooks/use-superadmin.ts
import { useAuth } from '@iblai/iblai-js';

export function useSuperadmin() {
  const { user } = useAuth();
  
  const isSuperadmin = user?.is_superuser || user?.is_staff || false;
  
  return {
    isSuperadmin,
    canAccessAllOrgs: isSuperadmin,
    canManageUsers: isSuperadmin,
    canViewAnalytics: isSuperadmin,
  };
}
```

```tsx
// components/superadmin-guard.tsx
'use client';

import { useSuperadmin } from '@/hooks/use-superadmin';

interface SuperadminGuardProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function SuperadminGuard({ children, fallback }: SuperadminGuardProps) {
  const { isSuperadmin } = useSuperadmin();

  if (!isSuperadmin) {
    return fallback || <div>Access denied. Superadmin required.</div>;
  }

  return <>{children}</>;
}
```

---

## Step 7: Test Locally

```bash
# Install dependencies
pnpm install

# Build the application
pnpm build

# Start development server
pnpm dev
```

**Test checklist for main tenant apps:**
- [ ] App loads with main tenant configuration
- [ ] Login redirects correctly
- [ ] SSO callback processes user data
- [ ] User can see organizations they have access to
- [ ] Org switcher works (if enabled)
- [ ] Superadmin features are accessible (if applicable)
- [ ] API calls work against main tenant endpoints

---

## Step 8: Register Your App

Before deployment, your app must be registered with the ibl.ai platform:

1. **Contact the platform team** with:
   - App name (`NEXT_PUBLIC_APP_NAME`)
   - Intended subdomain (e.g., `myapp.iblai.app`)
   - Required scopes and permissions
   - Team/project owner

2. **Wait for confirmation** that:
   - App name is registered in auth system
   - CORS is configured for your domain
   - Any special permissions are granted

---

## Step 9: Deploy

Once registered and tested, deploy to Vercel:

📖 **[Deploy to Vercel](./vercel.md)**

### Domain Configuration for Main Tenant Apps

Main tenant apps are typically deployed to `*.iblai.app` subdomains:

| App | Subdomain |
|-----|-----------|
| Mentor | `mentor.iblai.app` |
| Skills | `skills.iblai.app` |
| Your App | `yourapp.iblai.app` |

The domain configuration is handled during the registration process (Step 8).

---

## Troubleshooting

### "Permission Denied" for Org Data

**Cause:** User doesn't have superadmin access.

**Solution:** Verify user has `is_superuser: true` in their profile. Contact platform admin if needed.

### Can't Access Other Organizations

**Cause:** TenantProvider not configured for org switching.

**Solution:** Ensure `enableOrgSwitcher: true` in TenantProvider.

### API Returns Wrong Org Data

**Cause:** Using wrong API base URL (org-specific vs main tenant).

**Solution:** Verify `NEXT_PUBLIC_DM_URL` is set to `https://base.manager.iblai.app`.

### Deployment Domain Not Working

**Cause:** App not registered with platform.

**Solution:** Complete Step 8 (Register Your App) before deploying.

---

## Security Considerations for Main Tenant

1. **Restrict access** - Main tenant apps have platform-wide access; limit who can use them
2. **Audit logging** - Log sensitive operations for compliance
3. **Role-based access** - Use `SuperadminGuard` for admin-only features
4. **Token security** - Never expose tokens in logs or error messages
5. **Regular reviews** - Periodically review who has access to main tenant apps

---

## Next Steps

- 📖 [Deploy to Vercel](./vercel.md)
- 📖 [Add Mentor Selection](../quickstart/README.md#mentor-provider)
- 📖 [Implement Analytics](../quickstart/README.md#available-components--hooks)
