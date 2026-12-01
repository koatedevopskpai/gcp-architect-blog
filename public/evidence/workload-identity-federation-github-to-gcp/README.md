# WIF immutable subject receipt

**Date:** 1 December 2026
**Test:** Old `principal://.../subject/repo:ORG/REPO:...` binding versus
`principalSet://.../attribute.repository/ORG/REPO`.

## Setup

- Project: `gcp-proof-platform` (`353662139603`)
- Pool: `wif-immutable-test` (deleted after capture)
- Provider: `github`, issuer `https://token.actions.githubusercontent.com`
- Service account: `wif-immutable-test@gcp-proof-platform.iam.gserviceaccount.com`
  (no project roles; only token issuance was tested)
- Repository: `koatedevopskpai/gcp-architect-blog`
- Test branch: `test-wif-immutable` (deleted after capture)

Provider mapping:

```text
google.subject        = assertion.sub
attribute.repository  = assertion.repository
attribute.ref         = assertion.ref
attribute_condition   = assertion.repository == 'koatedevopskpai/gcp-architect-blog'
```

## Results

| Binding | Result |
|---|---|
| `principal://.../subject/repo:koatedevopskpai/gcp-architect-blog:ref:refs/heads/test-wif-immutable` | `403 PERMISSION_DENIED` on `iam.serviceAccounts.getAccessToken` |
| `principalSet://.../attribute.repository/koatedevopskpai/gcp-architect-blog` | `access token issued` |

The OIDC token presented by GitHub carried:

```json
{
  "sub": "repo:koatedevopskpai@301555429/gcp-architect-blog@1409081470:ref:refs/heads/test-wif-immutable",
  "repository": "koatedevopskpai/gcp-architect-blog",
  "repository_owner": "koatedevopskpai",
  "aud": "//iam.googleapis.com/projects/353662139603/locations/global/workloadIdentityPools/wif-immutable-test/providers/github"
}
```

The `sub` is immutable; `repository` remained `OWNER/REPO`.

## Runs

- Failure: https://github.com/koatedevopskpai/gcp-architect-blog/actions/runs/46673032224
- Success: https://github.com/koatedevopskpai/gcp-architect-blog/actions/runs/46673547751
- Workflow: `wif-immutable-test.yml` in this directory

The success run completed in 10 seconds. The test branch and GCP resources were deleted
immediately after capture.

## Limits

- One public repository and one disposable WIF pool.
- The service account had no project roles; no GCP resource was read or written.
- This proves token issuance, not authorisation on a downstream API.
- The immutable subject format is current as of 1 December 2026.
