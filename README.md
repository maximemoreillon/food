# Food

A simple Nuxt app to keep track of calories and macronutrients.

## Environment variables

### MongoDB

| Variable          | Description               |
| ----------------- | ------------------------- |
| NUXT_MONGOOSE_URI | URI to connect to MongoDB |

## Object storage (S3)

| Variable                  | Description                                                     | Default        |
| ------------------------- | --------------------------------------------------------------- | -------------- |
| NUXT_S3_ENDPOINT          | Hostname of the object storage provider (no scheme or port)     | `localhost`    |
| NUXT_S3_PORT              | Port used by the object storage provider                        | `443`          |
| NUXT_S3_USE_SSL           | Connect over HTTPS. Any non-empty value enables it, even `false` | (empty: HTTP)  |
| NUXT_S3_BUCKET            | S3 bucket name                                                  | `food-manager` |
| NUXT_S3_ACCESS_KEY_ID     | Access key ID for the bucket                                    |                |
| NUXT_S3_SECRET_ACCESS_KEY | Access key secret for the bucket                                |                |

## Authentication (OIDC)

| Variable                   | Description                            |
| -------------------------- | -------------------------------------- |
| NUXT_PUBLIC_OIDC_AUTHORITY | URL of the OIDC provider               |
| NUXT_PUBLIC_OIDC_CLIENT_ID | OIDC client ID                         |
| NUXT_PUBLIC_OIDC_AUDIENCE  | (Optional) Audience parameter for OIDC |
