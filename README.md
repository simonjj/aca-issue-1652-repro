# Repro for GitHub Issue #1652

Reproduction attempt for [microsoft/azure-container-apps#1652](https://github.com/microsoft/azure-container-apps/issues/1652):
**Container App with bindingType set to Auto fails to provision managed certificate or deploy if bound**

## Issue Summary

When deploying a Container App via Bicep with `bindingType: 'Auto'` for custom domains, the deployment fails with:

```
Failed to provision revision for container app 'name-of-application'. 
Error details: Certificate '/subscriptions//resourcegroups/.../managedCertificates/...' doesn't exist.
```

Note the malformed subscription ID (`/subscriptions//resourcegroups/` - missing subscription GUID).

## Prerequisites

1. Azure CLI installed and logged in
2. A custom domain with DNS access
3. An Azure subscription

## Steps to Reproduce

### 1. Create Resource Group and Environment

```bash
az group create --name gh1652-repro --location swedencentral

az containerapp env create \
  --name cae-gh1652-repro \
  --resource-group gh1652-repro \
  --location swedencentral
```

### 2. Get DNS Configuration Values

```bash
# Get the environment's custom domain verification ID (for TXT record)
az containerapp env show \
  --name cae-gh1652-repro \
  --resource-group gh1652-repro \
  --query "properties.customDomainConfiguration.customDomainVerificationId" -o tsv
```

### 3. Configure DNS Records

Add these DNS records for your domain (e.g., `myapp.example.com`):

| Type | Name | Value |
|------|------|-------|
| TXT | `asuid.myapp` | `<verification-id-from-step-2>` |
| CNAME | `myapp` | `<app-fqdn>` (get after first deploy) |

### 4. Deploy with Bicep

```bash
az deployment group create \
  --resource-group gh1652-repro \
  --template-file main.bicep \
  --parameters environmentName=cae-gh1652-repro \
               appName=app-gh1652 \
               customDomain=myapp.example.com
```

### 5. Redeploy (to trigger the issue)

The issue reportedly occurs on redeployment when a certificate already exists:

```bash
az deployment group create \
  --resource-group gh1652-repro \
  --template-file main.bicep \
  --parameters environmentName=cae-gh1652-repro \
               appName=app-gh1652 \
               customDomain=myapp.example.com
```

## Reproduction Results

**Date:** 2026-02-04  
**Region:** Sweden Central  
**API Version:** 2025-07-01  
**Result:** ❌ Could not reproduce

Multiple deployments and redeployments succeeded without the reported error.

### Possible Factors

- Region-specific behavior
- Timing-related (cert state)
- Already fixed in current API version
- Specific to reporter's cert/domain configuration

## Cleanup

```bash
az group delete --name gh1652-repro --yes --no-wait
```

## Related

- [Issue #1652](https://github.com/microsoft/azure-container-apps/issues/1652)
- [Azure Container Apps Custom Domains Docs](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates)
