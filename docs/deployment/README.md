# Deployment Guide

This guide explains how to deploy applications built with the iblai-js SDK. There are two deployment modes depending on your use case.

## Choose Your Deployment Mode

### 🏢 Mode 1: Custom Organization (Default)

**For:** External developers and partners building apps for their own organizations.

**You should use this mode if:**
- You have your own organization registered on the ibl.ai platform
- You have an organization API key
- You're building a custom web or mobile application
- You want to deploy to your own domain

**What you get:**
- Your own subdomain (e.g., `yourorg.iblai.app`) or custom domain
- Organization-specific mentors and content
- Isolated user data and analytics
- Full control over branding and customization

📖 **[Custom Organization Deployment Guide](./custom-organization.md)**

---

### 🔧 Mode 2: Main Tenant Deployment (Internal)

**For:** ibl.ai team members with superadmin access deploying internal SPAs.

**You should use this mode if:**
- You're an ibl.ai developer or contractor
- You have superadmin access to the platform
- You're deploying an app similar to Mentor, Skills, or Analytics SPAs
- You need access to all organizations and users

**Examples of main tenant apps:**
- `mentor.iblai.app` - AI Mentor interface
- `skills.iblai.app` - Skills assessment platform
- `analytics.iblai.app` - Platform analytics dashboard

📖 **[Main Tenant Deployment Guide](./main-tenant.md)**

---

## Comparison Table

| Feature | Custom Organization | Main Tenant |
|---------|-------------------|-------------|
| **Access Level** | Single organization | All organizations |
| **API Keys** | Organization API key | Superadmin credentials |
| **Domain** | Custom or subdomain | `*.iblai.app` |
| **User Base** | Organization users only | Platform-wide |
| **Use Case** | External apps, partners | Internal iblai SPAs |
| **Who Can Deploy** | Any developer | iblai team only |

---

## Deployment Platforms

Once you've configured your deployment mode, deploy to your preferred platform:

- 📖 **[Deploy to Vercel](./vercel.md)** ⭐ Recommended
- AWS Amplify (Coming soon)
- Netlify (Coming soon)
- Self-hosted (Coming soon)

---

## Quick Start: Which Guide Do I Need?

```
Are you an ibl.ai team member with superadmin access?
├── YES → Use Main Tenant Deployment
│         📖 main-tenant.md → vercel.md
│
└── NO  → Do you have an organization on ibl.ai?
          ├── YES → Use Custom Organization Deployment
          │         📖 custom-organization.md → vercel.md
          │
          └── NO  → Contact ibl.ai to set up your organization
                    🔗 https://ibl.ai/contact
```

---

## Prerequisites (All Modes)

Before deploying, ensure you have:

1. **iblai-js SDK installed and configured**
   ```bash
   pnpm add @iblai/iblai-js
   ```

2. **A working local development setup**
   ```bash
   pnpm install
   pnpm build
   pnpm dev  # Verify app runs locally
   ```

3. **Environment variables prepared** (see mode-specific guides)

4. **A Vercel account** (or other deployment platform)
   - Sign up at [vercel.com](https://vercel.com)

---

## Next Steps

Choose your deployment mode and follow the corresponding guide:

1. **[Custom Organization](./custom-organization.md)** - For external developers
2. **[Main Tenant](./main-tenant.md)** - For iblai team members
3. **[Vercel Deployment](./vercel.md)** - Platform-specific deployment steps

---

## Getting Help

- **Documentation Issues:** Open an issue on [GitHub](https://github.com/iblai/iblai-js/issues)
- **Platform Access:** Contact your organization admin or [ibl.ai support](https://ibl.ai/contact)
- **Technical Questions:** Check the [Quickstart Guide](../quickstart/README.md) first
