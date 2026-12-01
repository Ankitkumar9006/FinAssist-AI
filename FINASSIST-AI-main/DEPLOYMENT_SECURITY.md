# 🔒 Deployment Security Guide

## Overview
This document outlines the security measures implemented to ensure **only Sarva-shakti-Singh** can deploy updates to the production environment.

---

## Security Layers

### 1. **GitHub Repository Access**
- ✅ Repository is **private** (only authorized users can access code)
- ✅ Only **Sarva-shakti-Singh** has push access to `main` branch
- ✅ Branch protection enabled on `main`

### 2. **Branch Protection Rules**
Located at: `Settings → Branches → Branch protection rules`

**Rules for `main` branch:**
- ✅ Require pull request reviews before merging
- ✅ Require status checks to pass before merging
- ✅ Restrict who can push to matching branches (only: Sarva-shakti-Singh)
- ✅ Require branches to be up to date before merging
- ✅ Require code reviews from code owners

### 3. **GitHub Actions Workflow**
File: `.github/workflows/deploy-protection.yml`

**Verification Steps:**
- Checks that only `Sarva-shakti-Singh` can trigger deployments
- Blocks any push attempts from other users
- Auto-deploys to Vercel only after authorization check

### 4. **Secure Deployment Endpoint**
File: `pages/api/deploy.ts`

**Features:**
- Requires Bearer token authentication
- Verifies requestor is `Sarva-shakti-Singh`
- Logs all deployment attempts with timestamps
- Returns detailed status messages

---

## Environment Variables Required

Add these to your Vercel project settings:

```env
# GitHub Deploy Token
DEPLOY_WEBHOOK_TOKEN=your_secure_random_token_here

# Vercel Deploy Hook URL
# Get this from Vercel Dashboard → Settings → Git → Deploy Hooks
VERCEL_DEPLOY_HOOK_URL=https://api.vercel.com/v1/integrations/deploy/prj_XXX/XXX
```

---

## How to Deploy

### Automatic Deployment (On Code Push)
1. Commit changes to local branch
2. Push to GitHub: `git push origin main`
3. GitHub Actions verifies authorization
4. ✅ Auto-deploys to Vercel if authorized

### Manual Deployment (If Needed)
Use the secure endpoint:

```bash
curl -X POST https://fin-assist-ai-main.vercel.app/api/deploy \
  -H "Authorization: Bearer YOUR_DEPLOY_WEBHOOK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"initiator": "Sarva-shakti-Singh"}'
```

---

## Security Checklist

- [ ] Repository set to **Private**
- [ ] Only Sarva-shakti-Singh has push access to `main`
- [ ] Branch protection rules enabled
- [ ] `.github/workflows/deploy-protection.yml` is active
- [ ] `DEPLOY_WEBHOOK_TOKEN` added to Vercel env vars
- [ ] `VERCEL_DEPLOY_HOOK_URL` added to Vercel env vars
- [ ] Vercel Team includes only Sarva-shakti-Singh
- [ ] Vercel production deployment protection enabled

---

## Monitoring Deployments

Check deployment logs:
- **GitHub**: Actions tab → Deploy Protection workflow
- **Vercel**: Deployments tab → View build logs
- **API Logs**: Check application logs for `/api/deploy` requests

---

## What Happens If Someone Tries to Deploy?

1. **Unauthorized push attempt** → ❌ Rejected by GitHub branch protection
2. **Unauthorized API request** → ❌ Rejected (invalid/missing token)
3. **Wrong initiator** → ❌ Rejected (not Sarva-shakti-Singh)
4. **Successful deployment** → ✅ Logged with timestamp

---

## To Revoke Access

If you need to remove someone's access:
1. Remove collaborator from GitHub repository
2. Regenerate `DEPLOY_WEBHOOK_TOKEN` in Vercel
3. Remove from Vercel team members
4. Update environment variables

---

## Questions or Issues?

For security concerns or deployment issues, contact: **Sarva-shakti-Singh**

**Last Updated:** June 25, 2026
