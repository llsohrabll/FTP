# Add company dashboards and filters to an existing OpenCVE Docker installation

**Start with steps 1–3.** They give your team useful saved searches and dashboards in the existing interface. **Steps 4–8** add three sidebar pages with clickable graphs using the companion `OpenCVE-Company-UI.zip`. **Steps 9–11** cover company data, instructions for an AI coding agent and rollback.

The starter targets the **official OpenCVE Community v3.1.0 Docker layout**. It builds a separate web image from the one already running. It keeps the original Dashboard, login, projects, database and scheduler. It adds no database tables and needs no API token. Replacing the web container can briefly interrupt the UI.

> **Verification scope.** The installed release and host were unavailable. The sidebar integration was checked against the tagged v3.1.0 files. The views and templates were exercised in Django with simulated project and CVE data. The Docker build, real PostgreSQL queries, browser layout and permissions still need the staging checks below.

## What users will see

| Sidebar page | First question | Controls and result |
|---|---|---|
| **Company insights → Overview** | What changed for our products? | Filter by project, vendor, subscribed product, personal feature tag, date and KEV. Compare periods, vendors, severity and feature labels |
| **Company insights → Compare vendors** | Which Microsoft and Cisco products need review? | Pick a different vendor for each panel. Both product charts use the same period and scale. The severity chart covers their combined distinct CVEs |
| **Company insights → Known exploitation** | Which older issues still deserve attention? | See all CISA Known Exploited Vulnerabilities (KEV) matching subscriptions. Select a vendor, product or severity bar to see the records |

These pages count **matches to subscriptions**. A KEV listing establishes that exploitation has been observed in the wild. To report **confirmed company exposure** or **overdue patches**, add the evidence in step 9. [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

## 1. Identify the running deployment

Use Bash on the Docker host, or WSL with the correct Docker context. Replace the first path. Run the command blocks in order in the same shell. If you normally supply `-p`, `--env-file` or additional Compose files, keep those options throughout. Check the service IDs against the installation you actually use.

```bash
cd /path/to/opencve/docker
docker context show
docker compose version
docker compose config --services
docker compose ps
docker compose exec -T webserver printenv OPENCVE_VERSION
docker compose exec -T webserver pwd
docker compose exec -T webserver python -m django --version
```

**Expected for the starter** — one running `webserver`, `postgres` and `nginx`, with the web working directory `/app/opencve/web`. The official Compose file is `docker-compose.yaml`. If the names or paths differ, map the actual services first. Avoid sharing the full `.env` or expanded Compose configuration with an AI tool.

| What you find | Path to take |
|---|---|
| v3.1.0 and the layout above | Follow the full guide on staging first |
| `master`, a different tag or a vendor fork | Capture the actual image ID in step 4. Compare the source files in step 5 to that image. Adapt and test in staging before using the starter |
| v2.2–2.3 | Use the available widgets and Views. Multiple dashboards and filtered CSV arrived in 2.4 |
| v2.4–3.0 | Use steps 2–3. Use CSV for extra plots until a compatible integration has been tested. The starter depends on the v3.1 project permission model |
| Older or unrecognized build | Identify the corresponding release and available search tools first. Plan an upgrade separately if needed |

A branch name alone cannot identify the deployed code. The [official Dockerfile](https://github.com/opencve/opencve/blob/v3.1.0/web/Dockerfile) clones the application during the image build. Editing an arbitrary local checkout or a running container is unreliable across rebuilds. See [release notes](https://github.com/opencve/opencve/releases) and [Docker configuration](https://docs.opencve.io/deployment/configuration/).

## 2. Configure the projects and features

1. Sign in, select your organization and open **Projects → Manage Projects**. Reuse existing projects when they already represent the responsible teams.
2. For a pilot, create `windows` and `network` if needed. Replace those names throughout this guide with your actual project names.
3. In each project’s subscriptions, select the exact products your inventory confirms. For example, add **Microsoft → Windows Server 2022** to `windows` and **Cisco → IOS XE** to `network`. Add Fortinet only if you use it. A vendor-wide subscription includes many products you may never deploy.
4. Open each project's **Vulnerabilities** page. Confirm that at least one sample CVE concerns the expected product. If the catalog is empty, check the most recent successful OpenCVE data import before diagnosing the charts.
5. On v3.1, grant a reviewer **Contributor** and a read-only user **Viewer** on their assigned projects. Keep a test user who can see only `network`. Organization owners and admins have broader access, so they cannot validate the restricted experience. [Access control](https://docs.opencve.io/guides/access_control/)
6. In **Tags**, create the exact lowercase tags below. Open a sample CVE and apply the relevant tag after checking its advisory. Refresh the page to verify it was saved.

| Create this tag | Displayed as | Use when the advisory concerns |
|---|---|---|
| `vpn` | VPN | Remote access or a VPN service |
| `webadmin` | Web management | A browser-based administration interface |
| `identity` | Identity | Sign-in, directory or identity functions |
| `filesharing` | File sharing | A shared-file service |

The starter reads the current analyst’s [personal tags](https://github.com/opencve/opencve/blob/v3.1.0/web/users/models.py). The feature menu shows only the four recognized tags that person has created. Two analysts can see different personal tag counts. Use the reviewed mapping in step 9 for a consistent company-wide breakdown.

## 3. Create the native dashboard first

1. Open **Vulnerabilities**, switch to **Advanced Search**, paste one query below and run it. Enter `OR` directly because the form builder supports `AND` combinations. Check the result count and two CVEs before saving.
2. Select **Save** or **Save Query** and use the name in the first column. Start private. Share reusable searches only when organization members should be able to edit them. A public View is shared within the organization.

| View name | Query to paste |
|---|---|
| Windows · new this week | `project:windows AND vendor:microsoft AND created<=7d` |
| Cisco · new this week | `project:network AND vendor:cisco AND created<=7d` |
| Windows · critical | `project:windows AND (cvss31>=9 OR cvss40>=9)` |
| Cisco · IOS XE · KEV | `project:network AND vendor:cisco AND product:ios_xe AND kev:true` |
| All pilot KEVs | `(project:windows OR project:network) AND kev:true` |
| Network · recently updated | `project:network AND updated<=1d` |
| Network · VPN candidates | `project:network AND description:vpn` |
| My reviewed VPN items | `project:network AND userTag:vpn` |

3. Go to **Dashboard → Add**. Name the tab **Morning review**. On single-dashboard builds use the existing dashboard.
4. Choose **Add Widget → CVEs by View → Configure**. Select **All pilot KEVs**, save and put it at the top. Add the Windows and Cisco weekly Views side by side. Add **My Assigned CVEs** and **Last Reports** if present. Resize the widgets, reload and verify the layout persists.
5. If your build offers **CVE Trend** and **CVE Breakdown**, select a saved View as the source, set matching date windows on the two trends and group the breakdown by product. The [v3.1.0 widget registry](https://github.com/opencve/opencve/blob/v3.1.0/web/dashboards/widgets.py) does not include those two hosted widgets. Continue below for integrated charts.

**Check the comparison.** Native relative-date searches can have different boundaries from UTC calendar days. For an exact reconciliation, use the same projects, date field and explicit start/end dates. A native list widget can show only a subset. Compare the full result count. The native critical search uses either score version, while the starter’s severity chart consistently uses CVSS 3.1.

[Advanced Search reference](https://docs.opencve.io/guides/advanced_search/) · [Saved Views](https://docs.opencve.io/guides/views/) · [Dashboard guide](https://docs.opencve.io/guides/dashboards/)

## 4. Prepare staging and preserve the original image

Use a staging copy with separate volumes, test accounts, a separate database and outbound notifications disabled. A separate host is simplest. On a shared Docker host, also isolate ports, project names and networks. Never point a staging stack at production data stores. Run step 1 again on that host.

From the existing `docker/` directory, place the ZIP beside `docker-compose.yaml`. Use a fresh extraction directory. The archive has a single `company-ui/` folder.

```bash
unzip -n OpenCVE-Company-UI.zip
test -f company-ui/Dockerfile
test -f company-ui/compose.company.yaml
```

For the remaining examples, make **one explicit list** of your existing Compose files, in their usual order. If you have an existing `docker-compose.override.yaml`, include it after the main file. Preserve any project name, env-file and other flags from step 1 in the array. Explicit `-f` arguments replace automatic file discovery.

```bash
base_args=(-f docker-compose.yaml)
# Example with an existing override, if applicable
# base_args=(-p your_project -f docker-compose.yaml -f docker-compose.override.yaml)
original_stack() { docker compose "${base_args[@]}" "$@"; }
company_stack() { docker compose "${base_args[@]}" -f company-ui/compose.company.yaml "$@"; }
original_stack ps
web_id=$(original_stack ps -q webserver)
printf 'Selected web container %s\n' "$web_id"
```

Confirm exactly **one** ID, identical to the existing web container from step 1. If there are multiple replicas or another proxy, adapt deployment and health checks to that topology. Stop on any failed command. Choose a new release identifier for each build.

```bash
release=$(date -u +%Y%m%d%H%M%S)
base_id=$(docker inspect --format '{{.Image}}' "$web_id")
base_tag="local/opencve-web:original-$release"
ui_tag="local/opencve-web:company-$release"
docker image tag "$base_id" "$base_tag"
printf 'Original ID %s\nRollback tag %s\nNew tag %s\n' "$base_id" "$base_tag" "$ui_tag"
```

Record all three values in the deployment log. Retain the original image through the rollback window. Preserve the existing Compose files, environment files, Django settings and proxy configuration in your secure backup system. For the official PostgreSQL service, this example uses the credentials already inside its container.

```bash
umask 077
set -o pipefail
backup_dir="../../opencve-private-backups/$release"
mkdir -p "$backup_dir"
original_stack exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
  | gzip > "$backup_dir/opencve.sql.gz" &&
  gzip -t "$backup_dir/opencve.sql.gz"
```

Keep the backup out of Git and Docker build contexts. Move it to protected storage and rehearse a restore into an isolated database. A gzip check confirms compression integrity only. For an external database, use your normal database backup procedure. [OpenCVE operations](https://docs.opencve.io/deployment/operations/)

## 5. Build the dashboard image

Read these files first, especially if you run a custom build.

| Inside `company-ui/` | Purpose |
|---|---|
| `Dockerfile` and `attach.py` | Check expected paths, insert the sidebar include and add three named routes to the derived image |
| `web/dashboards/company_analytics.py` | Validate filters, enforce project access, group matching CVEs and paginate the selected records |
| `web/templates/company/menu.html` | Add the **Company insights** section below Dashboard |
| `web/templates/company/analytics.html` | Render the controls, graphs and linked detail rows |
| `web/static/css/company-analytics-v1.css` | Scope responsive styling to the new pages |
| `compose.company.yaml` | Select the derived web image and disable the inherited web build |
| `check_queries.py` | Check route names, templates and PostgreSQL JSON field compatibility using a read-only sample |

The integration points are the [base template](https://github.com/opencve/opencve/blob/v3.1.0/web/templates/base.html), [dashboard URLs](https://github.com/opencve/opencve/blob/v3.1.0/web/dashboards/urls.py) and [project permission helper](https://github.com/opencve/opencve/blob/v3.1.0/web/authorization/querysets.py). If an integration check fails, compare those files to your deployed release and adapt the small insertion script. Keep the checks in place.

```bash
docker build --build-arg BASE_IMAGE="$base_tag" -t "$ui_tag" ./company-ui
export COMPANY_WEB_IMAGE="$ui_tag"
company_stack config -q
company_stack config --images
company_stack ps -q webserver
```

Confirm the new image tag is listed and the container ID is still the original ID. The build uses the local image store. A remote builder without that image will fail. Use the same Docker engine for the build and deployment. The override uses [Compose’s `!reset` syntax](https://docs.docker.com/reference/compose-file/merge/). If the parser rejects it, use a Compose version supporting `!reset` and revalidate before proceeding.

## 6. Check and start the web service

Use a temporary container to check Django and compile the templates before replacing the running web service. The explicit Python entrypoint bypasses the image’s normal Gunicorn entrypoint.

```bash
check_company() {
  company_stack run --rm --no-deps -T --pull never --entrypoint python webserver manage.py "$@"
}
check_company check
check_company shell < company-ui/check_queries.py
check_company findstatic css/company-analytics-v1.css
```

Expect “Routes, templates and database field checks passed” and a real path for the stylesheet. The script checks `/company/`, `/company/compare/` and `/company/kev/`, then reads up to two Microsoft or Cisco catalog rows without displaying them. If it finds no sample, verify a subscribed product before relying on counts. The next commands write static files into the shared static volume and recreate only the web service. Schedule a short maintenance window when applying them to production.

```bash
check_company collectstatic --noinput
company_stack up -d --no-deps --no-build --pull never webserver
company_stack exec -T webserver python manage.py check
company_stack exec -T nginx nginx -t && company_stack exec -T nginx nginx -s reload
company_stack ps
company_stack logs --tail=40 webserver
```

The [official Compose stack](https://github.com/opencve/opencve/blob/v3.1.0/docker/docker-compose.yaml) shares static files between Django and Nginx. The reload refreshes the upstream address. If you use an external proxy, run its normal upstream refresh instead. This UI change requires no migration, reinstall, Airflow restart, `reset` or `down -v`. [Docker Compose run](https://docs.docker.com/reference/cli/docker/compose/run/) · [Docker Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)

## 7. Use the graphs and check the results

Sign back in and expand **Company insights**. The first page load uses the active organization and all active projects you may view. The page timestamp tells you when the page was generated. Check your last successful data import separately.

### A. Review Microsoft changes

1. Select **Overview → Project → windows** and choose **Apply**. Use **Vendor → Microsoft**. Choose the exact Windows Server product if it is an explicit product subscription.
2. Select **Last updated → 7 days**. Choose **Apply**. Click **Critical** in the severity chart to open its records, then open a CVE ID for the advisory.
3. Use **Clear chart selection** to retain the other filters. Change **Last updated** to **Created** to distinguish newly published records from revisions to older CVEs.

The starter uses UTC calendar days including today. Seven days gives daily bars. Twenty-eight and 84 days give four and twelve consecutive seven-day bars. **Last updated** places a CVE in its most recent update bucket. It cannot reconstruct every historical change.

### B. Compare Microsoft and Cisco

1. Select **Compare vendors → All accessible projects**. Choose **Microsoft** on the left and **Cisco** on the right, **Created**, **28 days**, **Most CVEs**. Choose **Apply**.
2. Click the top Cisco product. The detail count must equal the number on its bar. Clear the selection and switch only the right vendor to Fortinet if subscribed. The left counts should stay the same. The shared scale can change with the new maximum.
3. Choose **Name A–Z** for alphabetical ordering. The comparison shows up to ten product groups per side. One CVE can affect multiple products. Headline totals count it once. A broad vendor subscription can produce an **Unspecified product** group.

### C. Review a feature across vendors

1. In **Overview**, select **My feature tag → VPN** and **Apply**. The chart and records reflect your reviewed VPN labels. If VPN is missing, create the `vpn` tag in step 2.
2. Clear the tag filter. Select **No feature tag** in the feature chart to find unclassified items. A CVE with both VPN and identity labels belongs in both bars and counts once in the total.
3. In **Known exploitation**, choose **Cisco → Apply → IOS XE → Apply** if explicitly subscribed. Review the oldest relevant item as well as the newest. This page intentionally has no date cutoff.

**Filter behavior.** The starter sends filters when you select **Apply**. Set the project first, then the vendor, then the product. A newly incompatible value prompts a review before the chart runs. **Reset** returns to the page defaults. Only explicitly subscribed products appear in the product selector. Add a product subscription for a persistent shortcut. A vendor-wide match can still appear in the product charts.

## 8. Accept the staging build before repeating it on production

| Test | Pass condition |
|---|---|
| Current and older records | An older KEV appears on Known exploitation even though Overview is set to seven days |
| Reconciliation | Match one project against its native list using identical dates. Counts are distinct before the 20-row pagination. The second page preserves the filters |
| Permissions | Sign in as the network-only member. A direct request for `/company/?project=windows` returns 404. Hidden project names never appear in menus, totals or drill-downs. Signed-out users must log in |
| Organization switch | Switching organizations clears or rejects unavailable selections. Browser Back reveals no data from the previous organization after sign-out |
| Missing data | Unscored CVEs stay separate from a genuine zero score. An empty filter shows a reset action. A missing subscription never becomes a catalog-wide search |
| Graph precision | Two bars show the same number of records as their respective detail tables. Selecting a time period excludes dates outside it |
| Usability | At 360, 768 and 1440 px, keyboard and touch users can select filters, read counts, open a CVE and return. Test 200% zoom, long product names and the original dashboard |
| Capacity | More than 20,000 matches prompts a narrower selection. No partial chart is published. Measure page time on a realistic project before increasing scope |
| Rollback | Rehearse step 11, confirm the previous UI returns, then reapply the approved build |

After these checks, repeat steps 1 and 4–8 on production using its own current image and backup. Confirm that the production base matches what you tested. Record the approved image tag, original ID and exact Compose flags with your deployment configuration. Use the same override and exported tag on later recreations. A plain upstream rebuild can replace this UI.

## 9. Add the company pages as evidence becomes available

The ZIP covers the three subscription pages. The following extensions require additional data. Add a page only once its source, permission checks and update schedule work. Keep ordinary users out of empty future menus.

| Proposed sidebar page | Data to connect | Graph and action |
|---|---|---|
| **Exposure** · `/company/exposure/` | Inventory, scan results, vendor advisory, reviewed feature mapping | Product × feature heatmap and confirmed open KEVs by vendor. Click a cell to inspect affected systems |
| **Remediation** · `/company/remediation/` | Tickets, responsible team, due dates, verification history, compatible updates | Overdue findings by team, weekly confirmed vs verified fixed, updates ranked by compatible open findings |
| **Coverage** · `/company/coverage/` | Active inventory and last successful version check | Fresh evidence / all in-scope assets by team. Click the missing portion to find unverified assets |

### Connect evidence in this order

1. **Import an approved inventory extract** into a separate reporting database or the company’s existing reporting service. Use stable IDs. Include organization, project, asset ID, vendor, product, installed build, site, environment, public exposure, owner, feature, feature state and checked time. Limit access to the project’s authorized users.
2. **Create a reviewed feature mapping** with CVE ID, exact vendor/product pair, affected feature, version conditions and advisory URL. A description search only suggests candidates. Include **Unknown** for unverifiable versions or feature states.
3. **Record each decision** with asset ID, CVE ID, project, evidence link and observed time. Keep **Needs verification**, **Confirmed open**, **Not applicable** and **Verified fixed** separate. Track exceptions with approver and expiry. Never infer a fix from a CVE disappearing from a feed.
4. **Join ticket history** by a stable finding ID. Define overdue as confirmed open with a due date before the report time. Put missing dates in their own group. Compare first confirmations and verified fixes by event date. The current record’s modification date cannot supply that history.
5. **Validate the totals.** One CVE on 20 devices gives one CVE, 20 assets and 20 asset–CVE findings. A second feature tag changes the feature breakdown, never those three totals. Show the previous complete snapshot and a clear warning if the next import fails.

For in-app pages, reuse the existing session and project permission checks. If your company prefers the external Metabase approach from the plan, use a server-side **read-only organization token** and inspect `/api/v2/docs/` on the local v3.1+ host. Do not send the token to the browser. The organization token does not carry an individual user’s project restrictions. Enforce those independently, including exports.

| API v2 request | Use |
|---|---|
| `GET /api/v2/organizations/{org}/projects/{project}/cves?page_size=100` | Project matches. Follow same-host `next` links until null |
| `GET /api/v2/cves/{cve_id}` | Catalog details, vendor/product associations, scores and KEV data. Cache by CVE ID and update time |
| `GET /api/v2/organizations/{org}/projects/{project}/cves/{cve_id}` | Project-specific tracker and assignee. Refresh separately because tracker changes can occur without a catalog update |

In Metabase, connect the reporting database using read-only views. Put date filters on the trend charts, a different vendor filter on each comparison card, and a click destination on the filtered records table. Keep the all-age KEV page independent of the trend date filter. [OpenCVE API](https://docs.opencve.io/api/) · [Metabase filters](https://www.metabase.com/docs/latest/dashboards/filters) · [Chart interactions](https://www.metabase.com/docs/latest/dashboards/interactive)

## 10. Give this brief to the AI coding agent

Supply the guide and the extracted `company-ui/` folder. Include the release, sanitized service names and your preferred feature list. Keep credentials, raw inventory, private tickets and production database dumps out of the prompt.

```text
Extend the existing OpenCVE Company insights pages in a separate branch.
Work against the actual installed revision. First inspect the URL includes, sidebar,
authentication, permission helpers, CVE models, existing CSS and chart library.
Preserve the stock dashboard and all existing routes. Keep changes in the derived
web image. Do not reset the Docker stack or run production changes.

Deliver one complete workflow at a time. Start with comparing Microsoft and Cisco,
then click Cisco IOS XE and show the exact matching CVE records. After that,
add independent per-chart filters, then the evidence-backed pages in step 9.

Implement a shared server-side filter parser and one scoped query per chart.
Require an authenticated user and current organization. Start from active
accessible_projects for this user. Restrict every page, total, selector, chart,
detail endpoint and export to that same scope. Reject inaccessible projects.
An empty project must return zero records. Validate every filter and sort key.
Use exact vendor/product pairs. Deduplicate before pagination. Keep source
timestamps and missing values. Use the same predicates for bars and their rows.

Keep project and time controls at the top. On each eligible chart offer Vendor,
Product, Feature, Group by and Sort by. Show the current choice next to the chart
title. A local change affects only that chart. Give each chart a Reset chart
action, and give the page a separate Reset all action. Keep date, unit and
scale aligned across comparison panels. Protect the all-age KEV view.

Use the visual and interaction requirements below. Reuse accessible HTML for
simple bars. If a complex graph needs Chart.js, use the local version, redraw
only the changed graph and provide equivalent keyboard links and a data table.
Do not pass untrusted descriptions into raw HTML. Use escaped templates and
Django json_script for data. Do not load new third-party scripts or send data out.

Use synthetic test records. Return changed files, a small diff summary,
the exact build and rollback commands, automated test results, and browser
screenshots at desktop and mobile widths. Identify any tests you could not run.
```

### What a human-friendly graph must do

| Area | Acceptance rule for the AI |
|---|---|
| Page layout | Keep the current OpenCVE navigation. Use a short title, visible scope and source time, then filters, up to three meaningful totals, graphs and linked records. Put the urgent decisions first |
| Per-chart state | Use separate names such as `left_vendor` and `right_vendor`. Multi-select values within a field use OR. Different fields use AND. On a vendor change, clear incompatible products with a visible explanation. Preserve safe filter state on Back and refresh |
| Graph choice | Use horizontal bars for ranking, chronological columns for new CVEs, labeled stacked bars for severity, and a heatmap with a table equivalent for product × feature. Start count axes at zero. Use matching scales for comparison |
| Labels | Write “Open KEVs on internet-facing assets” or “New CVEs in the last 28 days”. Always display unit, time basis, actual values and scoring version. Define KEV and EPSS in plain language. Keep “No score” distinct from zero |
| Accessibility | Give controls visible labels, logical tab order and a clear focus ring. Pair colors with text or icons. Aim for 4.5:1 normal-text contrast, 3:1 for essential graphics and 44 px touch targets. Let users zoom. Avoid hover-only actions |
| Detail behavior | Clicking a bar or pressing Enter opens exactly that group. Show selected filters, count and a clear route back. Avoid links that silently drop the project or date. If data changed since display, explain why the count changed |
| Speed and failures | Target a usable first page within two seconds on representative staging data. Measure it. For large sets, aggregate in the database, paginate details and cancel stale requests. Never present an error or missing feed as zero |
| Evidence and sign-off | Show a stale-data warning with last successful import time. Compare screenshots and keyboard paths at the widths in step 8. Verify counts with a second method and one restricted account before release |

Reference the [WCAG quick guide](https://www.w3.org/WAI/WCAG22/quickref/) and [Chart.js accessibility notes](https://www.chartjs.org/docs/latest/general/accessibility.html). The starter uses server-rendered bars with exact text counts. Its two comparison vendors are independent. Other selectors apply to the page. The full set of per-chart selectors above is the next enhancement.

## 11. Roll back or troubleshoot

For this web-only change, restore the original tag from step 4. In a new shell, first return to `docker/`, recreate the two Bash functions and `base_args`, and set `base_tag` to the recorded rollback tag. Do not capture the customized image as the original.

```bash
docker image inspect "$base_tag" --format '{{.Id}}'
export COMPANY_WEB_IMAGE="$base_tag"
company_stack config -q
company_stack up -d --no-deps --no-build --pull never webserver
company_stack exec -T webserver python manage.py check
company_stack exec -T nginx nginx -t && company_stack exec -T nginx nginx -s reload
company_stack ps
```

Verify the image ID against the recorded original. Confirm login, the original Dashboard, project subscriptions and a CVE detail page. The new sidebar should disappear. The unused stylesheet can stay in the shared static volume. A normal UI rollback needs no database restore.

| Symptom | First check |
|---|---|
| Sidebar missing | Confirm the running image, current organization and active project membership. Check whether a bind mount hides the image’s templates |
| Page opens without styling | Check `findstatic`, `collectstatic`, the shared static volume and the browser request for `company-analytics-v1.css` |
| 502 after replacement | Check webserver logs and startup, then validate and reload Nginx when the upstream is healthy |
| Unexpected zero or different counts | Compare project, exact product, personal tags, UTC window, date field and CVSS version. Check the last successful data import |
| A private project is visible | Stop the rollout, roll back the web image and correct the server-side access checks before retrying |
| Upgrade removes the pages | Rebuild the extension against the new clean upstream image, review changed integration points and repeat the staging tests |
