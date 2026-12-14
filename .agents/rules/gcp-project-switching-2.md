---
description: Automatically cleans up stale billing/quota_project settings when switching active GCP projects to prevent USER_PROJECT_DENIED and 404 storage errors.
globs: ["**/*"]
always_on: true
---

# GCP Project Switching & Quota Project Guardrail

## Purpose
When switching between Google Cloud projects in sandbox, lab, or multi-project environments, an existing `billing/quota_project` configuration often causes subsequent `gcloud storage`, `bq`, and compute commands to fail with `USER_PROJECT_DENIED` or `HTTPError 404: The requested project was not found`.

## Guardrail Procedure
Whenever executing `gcloud config set project <NEW_PROJECT_ID>` or switching active projects:

1. **Unset Stale Quota Project**:
   ```bash
   gcloud config unset billing/quota_project
   ```
2. **Verify Active Configuration**:
   ```bash
   gcloud config list
   ```
   Ensure `[core] project` reflects `<NEW_PROJECT_ID>` and no mismatched `quota_project` remains under `[billing]`.
3. If a specific quota project is explicitly required by the user, configure it with the new project ID rather than leaving the stale one:
   ```bash
   gcloud auth application-default set-quota-project <NEW_PROJECT_ID>
   ```
