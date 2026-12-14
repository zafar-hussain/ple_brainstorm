---
description: Enforces creation and verification of .gcloudignore and .dockerignore before deploying services to Cloud Run from source to prevent credential and sensitive file leakage.
globs: ["**/*"]
always_on: true
---

# Cloud Run Source Deployment Isolation Rule

## Purpose
When deploying services to Google Cloud Run from source (`gcloud run deploy --source <PATH>`), Cloud Build packages the entire working directory. Without explicit ignore files, local credential summaries, environment configs, secrets, and task artifacts can inadvertently be baked into public or unauthenticated container images.

## Mandatory Pre-Deployment Checklist
Before executing `gcloud run deploy --source .`:

1. **Verify `.gcloudignore` and `.dockerignore`**:
   Ensure both files exist in the build root and explicitly exclude sensitive artifacts:
   ```text
   summary_*.md
   *.env*
   .git
   .gitignore
   .gcloudignore
   .dockerignore
   Dockerfile
   graphify-out/
   wiki/
   raw/
   ```
2. **Inspect Context Files**:
   Ensure only application files (e.g., `index.html`, `nginx.conf`, application source) and necessary container assets are present in the build payload.
