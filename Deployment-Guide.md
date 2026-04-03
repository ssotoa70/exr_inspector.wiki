# Deployment Guide

## Prerequisites

- **vastde CLI** v5.4.1+ installed and configured
- **Docker** running with `"min-api-version": "1.38"` in daemon config
- **VAST Cluster** 5.4+ with DataEngine enabled
- **Container registry** connected to your DataEngine tenant
- **S3 bucket** (source view) for EXR file ingestion
- **Database-enabled bucket** (S3 + DATABASE protocols) for persistence

## Step 1: Configure vastde CLI

```bash
vastde config init \
  --vms-url $VMS_URL \
  --tenant $TENANT_NAME \
  --username $USERNAME \
  --password $PASSWORD \
  --builder-image-url $BUILDER_IMAGE_URL

vastde config view
vastde functions list
vastde buckets list
```

## Step 2: Build the Function Image

```bash
vastde functions build exr-inspector \
  --target functions/exr_inspector \
  --pull-policy never
```

### Apply Dockerfile Fix

The CNB buildpack image requires a fix to set library paths and bypass the CNB launcher:

```bash
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/exr-inspector:$VERSION \
  -f Dockerfile.fix .
```

**Important:** Use a unique version tag (e.g., `v1.3.0`) instead of `latest` to force Kubernetes to pull the new image.

## Step 3: Push to Container Registry

```bash
docker push $REGISTRY_HOST/exr-inspector:$VERSION
```

## Step 4: Create the Function

### Via vastde CLI (v5.4.1)

```bash
vastde functions create \
  --name exr-inspector \
  --description "EXR metadata extraction with VAST DataBase persistence" \
  --container-registry $REGISTRY_NAME \
  --artifact-source exr-inspector \
  --image-tag $VERSION
```

### Via VMS UI

1. **Manage Elements** -> **Functions** -> **Create New Function**
2. Set Name, Container Registry, Artifact Source, Image Tag
3. Ensure **"Make local revision"** is **unchecked**
4. Click **Create**

> **Note:** vastde v5.5.0-dev has a `skip_image_validation` bug against VMS 5.4. Use v5.4.1 or the UI.

## Step 5: Create the Element Trigger

```bash
vastde triggers create \
  --type Element \
  --name exr-trigger \
  --description "Watch for new EXR files" \
  --source-bucket $SOURCE_BUCKET \
  --events "ObjectCreated:*" \
  --name-suffix ".exr"
```

## Step 6: Create and Deploy the Pipeline

### Via VMS UI (Recommended)

1. **Manage Elements** -> **Pipelines** -> **Create New Pipeline**
2. Add **environment variables** (see [[Configuration]])
3. Add **function deployment**: `exr-inspector`
4. Set **deployment resources** (see [[Performance Optimization]])
5. Set **Method of Delivery**: `unordered`
6. **Link trigger** to function
7. **Create** and **Deploy**

## Step 7: Verify

```bash
vastde pipelines list
vastde logs get exr-inspector-pipeline --since 5m
```

Expected init log:
```
INITIALIZING EXR-INSPECTOR 1.3.0
S3 client created (pool=25, retries=adaptive)
VastDB session created
Database tables verified
OpenImageIO: available
EXR-INSPECTOR initialized successfully
```

## Step 8: Test

```bash
s3cmd put *.exr s3://$SOURCE_BUCKET/
vastde logs get exr-inspector-pipeline --since 5m
```

## Updating the Function

```bash
vastde functions build exr-inspector --target functions/exr_inspector --pull-policy never
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/exr-inspector:$NEW_VERSION -f Dockerfile.fix .
docker push $REGISTRY_HOST/exr-inspector:$NEW_VERSION
vastde functions update exr-inspector --image-tag $NEW_VERSION
# Redeploy via VMS UI or: vastde pipelines deploy exr-inspector-pipeline
```

## Docker Desktop Note

vastde embeds Docker client API 1.38. Docker Desktop v4.40+ requires min 1.40. Fix:

```json
{"min-api-version": "1.38"}
```

Docker Desktop: **Settings** -> **Docker Engine** -> edit JSON -> **Apply & restart**.
