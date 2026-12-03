# Deploying pMaximizer for a client (per-client branch workflow)

This guide describes how we deploy pMaximizer for **one client at a time** from this fork,
keeping `main` as a clean template and each client's settings on its own branch.

> Never commit credentials. `google-ads.yaml` must stay out of git.

## 1. How it fits together

- `main` = the generic template. Do **not** put client names, account IDs or credentials here.
- `client/<client-slug>` = one branch per client, containing only that client's
  `answers.json` and `get-accounts.sql` changes (plus a `.gitignore` entry for `google-ads.yaml`).
- The deploy runs in **Google Cloud Shell**. The installer (`create-gaarf-wf`) clones the upstream
  Gaarf repo, deploys Cloud Functions / Cloud Run / Workflows / Scheduler, loads the SQL into
  BigQuery and clones the Looker Studio dashboard.

## 2. Prerequisites

1. A GCP project with billing, and Owner permission on it.
2. A Google Ads **developer token** with **Basic access** (MCC > Tools & Settings > API Center).
   Test-level tokens fail against real accounts.
3. An OAuth client (Web application, redirect URI `https://developers.google.com/oauthplayground`),
   the consent screen set up, and a **refresh token** generated with the Google Ads and BigQuery scopes.
   See `walkthrough.md`.
4. The **MCC (manager) account ID** and the **client account ID** (digits only, no dashes).
5. Membership of the template-readers group (see `README.md`) so the dashboard template can be copied.

## 3. Create the client branch

```bash
git checkout main && git pull
git checkout -b client/<client-slug>        # e.g. client/louis-phillipe
```

### 3.1 Edit `answers.json`

Replace `<slug>` with the client name in lowercase letters/digits/hyphens (datasets use underscores).

| Key | Value | Notes |
|---|---|---|
| `name` | `pmax-<slug>` | Prefix of every function, workflow, job and the GCS folder. Keep <= ~45 chars (suffix `-bq-view` is added; limit is 63). |
| `output_dataset` | `pmax_<slug_underscored>_ads` | Letters, digits, underscores only. |
| `bq_macro.bq_dataset` | same as `output_dataset` | **Must match.** |
| `dashboard_dataset` | `<bq_dataset>_bq` | **Must equal `bq_dataset` + `_bq`** (the SQL creates `{bq_dataset}_bq`). |
| `dashboard_name` | `pMaximizer - <Client Name>` | Name of the Looker Studio copy. |

Because names carry the client slug, several clients can live in one GCP project.

### 3.2 Restrict accounts in `get-accounts.sql`

With the MCC as login account, Gaarf expands to **every** child account and keeps those the query
returns. To pull only this client, add a filter:

```sql
SELECT customer.id
FROM campaign
WHERE campaign.advertising_channel_type = "PERFORMANCE_MAX"
  AND customer.id = <CLIENT_ACCOUNT_ID>
```

Skip this only if the MCC contains just this client.

### 3.3 Ignore the credentials file and push

```bash
printf '\ngoogle-ads.yaml\n*google-ads*.yaml\n' >> .gitignore
git add answers.json get-accounts.sql .gitignore
git commit -m "<Client>: client-specific names and account filter"
git push -u origin client/<client-slug>
```

## 4. Deploy in Cloud Shell

```bash
gcloud config set project <PROJECT_ID>
git clone --branch client/<client-slug> --single-branch \
  https://github.com/<your-fork>/pmax_best_practices_dashboard.git
cd pmax_best_practices_dashboard
sh setup-wfs.sh
```

If the fork is private, run `gh auth login` first. Turn Cloud Shell **Ephemeral Mode off** so files persist.

Answers to the prompts:

- **Retail?** `y` for retailers (uses the retail template and a `work_retail/` folder), otherwise `n`.
- **Existing `google-ads.yaml`?** Answer **no**; then paste the values when asked:
  developer token, client ID, client secret, refresh token and **`login_customer_id` = the MCC ID**
  (not the client account). Digits only, no quotes, no dashes, no trailing spaces.
- **Region:** pick one and use the same region later when cleaning up.
- **Tracking:** optional; sends an anonymous install event.

The first run can take 15-30 minutes. The dashboard URL is written to `dashboard_url.txt` and to
`gs://<bucket>/pmax-<slug>/`.

### What gets created

| Resource | Name |
|---|---|
| Cloud Functions (gen2) + Cloud Run services | `pmax-<slug>`, `-bq`, `-bq-view`, `-getcids` |
| Cloud Run job | `pmax-<slug>-job` |
| Workflows | `pmax-<slug>-wf`, `pmax-<slug>-wf-ads` |
| Cloud Scheduler job | `pmax-<slug>-wf` |
| BigQuery datasets | `output_dataset`, `dashboard_dataset` |
| GCS | folder `pmax-<slug>/` (and `gaarf/schemas`) in the bucket named after the project |
| Looker Studio | the dashboard copy (outside GCP) |

By default the bucket is named after the project and may be shared with other apps. Never delete
the whole bucket; remove only the client folder.

## 5. Known pitfalls

- **Developer token missing or on Test access** is the most common cause of a failed deploy.
- **`login_customer_id` must be the MCC.** Using the child account fails with permission errors when
  access is via the MCC.
- **Node version:** upstream Gaarf declares `node >=15 <25`. Use Cloud Shell, or Node 22 LTS locally.
  Cloud Functions run on `nodejs22`.
- **Windows:** with `core.autocrlf=true` a fresh clone gets CRLF line endings and the `.sh` scripts
  break. Deploy from Cloud Shell, or `git config core.autocrlf input` before cloning.
- **Google Ads API version:** Gaarf's default is v26. v19-v21 are sunset; do not pin them.
- **Nothing is version-pinned:** `create-gaarf-wf@latest` clones upstream HEAD, so deploys can differ
  over time. Note the date and upstream commit when you deploy.
- **gcloud on Windows** returns `\r` line endings; strip them (`tr -d '\r'`) in any script that
  parses gcloud output.

## 6. Removing a failed or retired deployment

Replace `<PROJECT_ID>`, `<REGION>` and `<slug>`. First **list** what exists, then delete only the
client's own resources.

```bash
# inspect
gcloud scheduler jobs list --project=<PROJECT_ID> --location=<REGION>
gcloud workflows list      --project=<PROJECT_ID> --location=<REGION>
gcloud functions list      --project=<PROJECT_ID>
gcloud run jobs list       --project=<PROJECT_ID>
bq ls --project_id=<PROJECT_ID>

# delete
gcloud scheduler jobs delete pmax-<slug>-wf --location=<REGION> --project=<PROJECT_ID> --quiet
gcloud workflows delete pmax-<slug>-wf     --location=<REGION> --project=<PROJECT_ID> --quiet
gcloud workflows delete pmax-<slug>-wf-ads --location=<REGION> --project=<PROJECT_ID> --quiet
for f in pmax-<slug> pmax-<slug>-bq pmax-<slug>-bq-view pmax-<slug>-getcids; do
  gcloud functions delete $f --region=<REGION> --project=<PROJECT_ID> --gen2 --quiet
done
gcloud run jobs delete pmax-<slug>-job --region=<REGION> --project=<PROJECT_ID> --quiet
bq rm -r -f -d <PROJECT_ID>:<output_dataset>
bq rm -r -f -d <PROJECT_ID>:<dashboard_dataset>
gcloud storage rm --recursive gs://<bucket>/pmax-<slug>/
```

Deleting a gen2 function also removes its Cloud Run service. Also remove by hand: the Looker Studio
copy, the OAuth client (if unused), and any local `google-ads.yaml` / `dashboard_url.txt`.
Leave Artifact Registry repos alone; other apps share them.

## 7. Updating an existing deployment

```bash
git checkout main && git pull upstream main     # add the upstream remote once
git checkout client/<client-slug> && git merge main
```

Then in Cloud Shell, in the clone: `git pull` and `sh upgrade_pmaximizer.sh`.
