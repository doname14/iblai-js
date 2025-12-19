# Deploy to Vercel

This guide walks you through deploying your iblai-js application to Vercel.

## Prerequisites

- A working iblai-js application (tested locally)
- A [Vercel account](https://vercel.com/signup)
- Your repository hosted on GitHub, GitLab, or Bitbucket
- Environment variables from your deployment mode:
  - [Custom Organization](./custom-organization.md)
  - [Main Tenant](./main-tenant.md)

---

## Step 1: Prepare Your Repository

Ensure your repository is properly configured:

### 1.1 Verify `.gitignore`

Your `.gitignore` should exclude:

```gitignore
# Dependencies
node_modules/

# Build outputs
.next/
out/
dist/

# Environment files (never commit these!)
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### 1.2 Verify `package.json` Scripts

Ensure your `package.json` has the required scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

### 1.3 Commit and Push

```bash
git add .
git commit -m "Prepare for Vercel deployment"
git push origin main
```

---

## Step 2: Import Project to Vercel

### 2.1 Connect Repository

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Import Project"**
3. Select your Git provider (GitHub, GitLab, Bitbucket)
4. Authorize Vercel if prompted
5. Select your repository

### 2.2 Configure Project Settings

| Setting | Value |
|---------|-------|
| **Framework Preset** | Next.js (auto-detected) |
| **Root Directory** | `.` (or subdirectory if applicable) |
| **Build Command** | `pnpm build` or `npm run build` |
| **Output Directory** | `.next` (default) |
| **Install Command** | `pnpm install` or `npm install` |

> **Note for monorepos:** If your Next.js app is in a subdirectory (e.g., `apps/web`), set the Root Directory accordingly.

---

## Step 3: Configure Environment Variables

### 3.1 Add Environment Variables

In the Vercel project settings, go to **Settings → Environment Variables**.

**For Custom Organization deployment:**

| Variable | Example Value |
|----------|---------------|
| `NEXT_PUBLIC_AUTH_URL` | `https://yourorg.accounts.iblai.app` |
| `NEXT_PUBLIC_DM_URL` | `https://yourorg.manager.iblai.app` |
| `NEXT_PUBLIC_LMS_URL` | `https://yourorg.learn.iblai.app` |
| `NEXT_PUBLIC_ORG_KEY` | `yourorg` |
| `NEXT_PUBLIC_APP_NAME` | `your-app-name` |

**For Main Tenant deployment:**

| Variable | Example Value |
|----------|---------------|
| `NEXT_PUBLIC_AUTH_URL` | `https://login.iblai.app` |
| `NEXT_PUBLIC_DM_URL` | `https://base.manager.iblai.app` |
| `NEXT_PUBLIC_LMS_URL` | `https://learn.iblai.app` |
| `NEXT_PUBLIC_MAIN_TENANT_KEY` | `iblai` |
| `NEXT_PUBLIC_ORG_KEY` | `iblai` |
| `NEXT_PUBLIC_APP_NAME` | `your-app-name` |

### 3.2 Environment Variable Scopes

For each variable, select the appropriate environments:

- **Production**: Variables used on your production domain
- **Preview**: Variables for preview deployments (PR previews)
- **Development**: Variables for `vercel dev` command

> **Tip:** For testing, you might use different org keys for Preview vs Production.

---

## Step 4: Deploy

### 4.1 Initial Deployment

Click **"Deploy"** to start the initial deployment.

Vercel will:
1. Clone your repository
2. Install dependencies
3. Run the build command
4. Deploy to a `.vercel.app` domain

### 4.2 Monitor Build

Watch the build logs for any errors. Common issues:

- Missing environment variables
- TypeScript errors
- Missing dependencies

---

## Step 5: Configure Domain

### 5.1 Using a Custom Domain

1. Go to **Settings → Domains**
2. Enter your domain (e.g., `app.yourcompany.com`)
3. Follow the DNS configuration instructions

**DNS Configuration:**

| Type | Name | Value |
|------|------|-------|
| CNAME | `app` | `cname.vercel-dns.com` |
| A | `@` | `76.76.21.21` (if using apex domain) |

### 5.2 SSL Certificate

Vercel automatically provisions SSL certificates for your domain. This usually takes a few minutes.

---

## Step 6: Post-Deployment Setup

### 6.1 Update CORS Settings

After deployment, contact your ibl.ai administrator to:
1. Add your new domain to allowed CORS origins
2. Register your app's redirect URLs for SSO

### 6.2 Update Environment Variables

If your production URL is different from development:

```env
# If you need to reference your app's URL
NEXT_PUBLIC_APP_URL=https://app.yourcompany.com
```

### 6.3 Test the Deployment

- [ ] Visit your deployed URL
- [ ] Test the login flow
- [ ] Verify SSO callback works
- [ ] Test API calls work correctly
- [ ] Check browser console for errors

---

## Automatic Deployments

Vercel automatically deploys when you push to your repository:

| Branch | Deployment Type |
|--------|-----------------|
| `main` (or `master`) | Production deployment |
| Feature branches | Preview deployment |
| Pull requests | Preview deployment with unique URL |

---

## Troubleshooting

### Build Fails: "Module not found"

**Cause:** Missing dependency or incorrect import.

**Solution:**
```bash
# Ensure all dependencies are installed
pnpm install

# Check for typos in imports
grep -r "from '@iblai" . --include="*.ts" --include="*.tsx"
```

### Build Fails: "Type errors"

**Cause:** TypeScript compilation errors.

**Solution:**
```bash
# Run type check locally
pnpm tsc --noEmit

# Fix any type errors before pushing
```

### Runtime Error: "Environment variable undefined"

**Cause:** Environment variable not set in Vercel.

**Solution:**
1. Go to Vercel project settings
2. Add missing environment variables
3. Redeploy (Settings → Deployments → Redeploy)

### SSO Redirect Fails

**Cause:** Redirect URL not registered with ibl.ai.

**Solution:**
1. Note your production URL
2. Contact ibl.ai administrator to add the redirect URL
3. Ensure `NEXT_PUBLIC_APP_NAME` matches registered app

### CORS Errors

**Cause:** Your domain is not in the allowed origins list.

**Solution:**
1. Contact ibl.ai administrator
2. Provide your production domain
3. Request CORS configuration update

### Preview Deployments Fail SSO

**Cause:** Preview URLs are dynamic and not registered.

**Solution:**
For preview deployments, either:
1. Register a wildcard pattern with ibl.ai (if supported)
2. Use preview deployments for UI testing only (not SSO)
3. Set up a dedicated preview domain

---

## Advanced Configuration

### Vercel.json

For custom configurations, create `vercel.json`:

```json
{
  "buildCommand": "pnpm build",
  "framework": "nextjs",
  "regions": ["iad1"],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

### Environment Variable Templates

Create `.env.example` for documentation:

```env
# Copy to .env.local and fill in values
NEXT_PUBLIC_AUTH_URL=
NEXT_PUBLIC_DM_URL=
NEXT_PUBLIC_LMS_URL=
NEXT_PUBLIC_ORG_KEY=
NEXT_PUBLIC_APP_NAME=
```

---

## Next Steps

After successful deployment:

- 📖 [Add more features from the API Reference](../../API.md)
- 📖 [Set up monitoring and analytics](https://vercel.com/docs/analytics)
- 📖 [Configure Edge Functions](https://vercel.com/docs/functions/edge-functions) (if needed)
