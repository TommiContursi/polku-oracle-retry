# polku-oracle-retry

Gets a free Oracle Cloud server for Polku's own BRouter (and later Overpass),
so Polku does not depend on the per-IP limits of the public services.

This README is the single place for the plan and the current state.
Update it when something changes.

## Current state (28 Nov 2026)

- **No server yet.** Every attempt so far has failed with Oracle's
  "Out of host capacity" (no free Ampere machines).
- The workflow has run 110 times since 30 Oct. The capacity report works: in
  run 110 all 303 reports said `OUT_OF_HOST_CAPACITY`. Until 28 Nov GitHub left
  gaps of 2 to 4.5 hours between runs, when nothing was tried. Since 28 Nov each
  run starts the next one itself, so there are no gaps.
- On 22 Nov both accounts reported `OUT_OF_HOST_CAPACITY` for A1 at 2 / 12 and
  1 / 6 (checked in Oracle Cloud Shell). Neither region offers A2 or A4, so the
  "create A2, then change to A1" trick does not work here.
- A second account in Milan was set up on 28 Nov (network, stack, API key and
  GitHub secrets, done by Tommi). The workflow tries both accounts.
- When a server is created, the workflow opens an issue titled
  "Polku BRouter server created" with the address.

## What exists in Oracle

| Thing | Stockholm account | Milan account |
|---|---|---|
| Account (tenancy) | `tommicontursi`, home region `eu-stockholm-1` | `polku`, home region `eu-milan-1`, AD `TLLW:EU-MILAN-1-AD-1` |
| Created | 30 Oct 2026 (trial ends about 29 Nov) | 22 Nov 2026 (trial ends about 22 Dec) |
| Network | VCN `polku-vcn`, subnet `public subnet-polku-vcn` | VCN `polku-vcn`, subnet `public subnet-polku-vcn` |
| Open ports | TCP 22, 80, 443 (default security list of `polku-vcn`) | TCP 22, 80, 443 (reported, not checked) |
| Resource Manager stack | `polku-brouter`, OCID `ocid1.ormstack.oc1.eu-stockholm-1.amaaaaaa77nokliaa6sixcsvscqg3iunqanhjxdngycopqfdt2hxewsqsxaq` | OCID `ocid1.ormstack.oc1.eu-milan-1.amaaaaaarhdwp5yaii7dyly2wipugoa5o657uuj7sanwqsbz4x76t77qcbaa` |

Always Free resources can only be created in each account's home region.

## What the stack creates

Source is in [`stack/`](stack/) (`main.tf`, `cloud-init.sh`). This is the same
code that was uploaded to the Oracle stack. If you change it here, upload it to
the stack again (Stack → Edit → upload the files).

- One `VM.Standard.A1.Flex` machine, Ubuntu 24.04 (Arm), public IP.
- Size comes from the stack variables `ocpus` and `memory_gbs`
  (default in `main.tf`: 1 OCPU / 6 GB). The stack now asks for 1 OCPU / 6 GB
  (changed from 2 OCPU / 12 GB on 31 Oct 2026, to get capacity faster). Check
  the current values in Oracle: Stack → Variables.
- `cloud-init.sh` runs once on first boot and installs:
  - BRouter 1.7.10 with the Finland data (8 tiles from brouter.de) and Polku's
    profiles, listening only on `127.0.0.1:17777`
  - Caddy in front of it with HTTPS on a free name `<ip-with-dashes>.sslip.io`
  - a weekly data update (Sundays around 04:00 UTC)
  - setup log on the server: `/var/log/polku-setup.log`
- Stack outputs: `public_ip`, `brouter_url`, `ssh_private_key` (hidden, for SSH).

## The retry workflow

`.github/workflows/create-server.yml` asks Oracle's capacity report every
5 minutes if the stack's machine size (read from the stack variables) is available. It
starts an apply job on the stack at once when the report says `AVAILABLE`, and
every 15 minutes anyway, because the report may be wrong for Always Free.
It keeps going until a machine called `polku-brouter` exists. After that it only
checks and exits; disable it then.

Every 5 minutes the log shows `Capacity report: <status>`. `unknown` means the
report call failed, and the line then shows Oracle's error code.

The workflow has one job per Oracle account (a matrix in the workflow file:
account, region, stack OCID, secret prefix). The jobs run at the same time.
Before each try, a job checks for the "Polku BRouter server created" issue and
stops if it exists, so only one server is ever made. To start again later,
close and rename that issue. A job whose stack OCID or secrets are missing is
skipped with a warning.

Repository secrets for the Stockholm account: `OCI_USER_OCID`, `OCI_FINGERPRINT`,
`OCI_TENANCY_OCID`, `OCI_PRIVATE_KEY` (the private .pem of an Oracle API key).
For the Milan account: the same names with the prefix `OCI2_` (for example
`OCI2_USER_OCID`). The stack OCIDs are in the matrix in the workflow file.

GitHub's own schedule is unreliable (runs are often hours late or skipped),
which is why the workflow loops inside the job instead of relying on cron alone.
One run keeps trying for up to 5.5 hours (the job limit is 350 minutes). When
it ends, the `restart` job starts the next run at once, unless the "Polku BRouter
server created" issue exists. The hourly cron entry (`17 * * * *`) is only a
backup. Runs go one at a time, so a new run waits until the current one ends.
To stop the chain, cancel the running run. To stop it for good, disable the
workflow (Actions → the workflow → ⋯ → Disable workflow).

`TooManyRequests` (429) in the log means Oracle refused to start one apply job.
The OCI CLI retries for about 90 seconds. The next try comes about 15 minutes
later, or sooner if the capacity report says `AVAILABLE`. Nothing shows that the
loop causes it, but the cause is not confirmed.

## Decisions

1. **Free quota is 2 OCPU / 12 GB in total.** Oracle cut it from 4 / 24 in
   June 2026. Older guides still say 4 / 24. The stack must stay within 2 / 12.
2. **BRouter first, Overpass later.** Overpass goes on the same machine, but it
   is installed after the server exists, not in the stack's first-boot script.
   Getting the machine is the hard part; keep each attempt simple.
3. **Polku keeps brouter.de and Valhalla as fallback.** If the own server is down,
   Polku must keep working as it does today.
4. **Pay As You Go is the reliable fix for capacity.** Reports say the machine is
   usually available within hours after the upgrade. Not done yet. If done, add a
   budget alert of 1 EUR (Billing → Budgets). It only sends an email; it does not
   stop charges. The upgrade may put a temporary hold on the card.
5. **Two accounts, one server.** The retry covers the Stockholm and Milan
   accounts, and stops when either one has a server. Oracle's Free Tier FAQ
   allows one free account per person. If both accounts are Tommi's, Oracle can
   close both.

## Not verified yet

- `cloud-init.sh` has not run on a real machine.
- BRouter's real memory and speed on A1.
- Overpass disk and memory needs for Finland.
- If the capacity report is right for Always Free A1. Compare each
  `Capacity report: AVAILABLE` line in the log with the apply result after it.

## Next steps

1. Get the server (keep retrying, or upgrade to Pay As You Go).
2. About 10 minutes after creation, test BRouter:
   `https://<host>/brouter?lonlats=24.94,60.17|24.96,60.19&profile=trekking&alternativeidx=0&format=geojson`
   If it fails, read `/var/log/polku-setup.log` on the server.
3. Try it in Polku first via Settings → Routing server. Then make it the default
   (`BROUTER` in `js/config.js`). Polku's PRODUCT.md asks for an issue with gains
   and costs before adding an own service.
4. Later, for Overpass, grow the machine to 2 OCPU / 12 GB (stack variables →
   Apply). That is the whole free quota. Do not raise it further.
5. Overpass (phase 2): decide the area (Finland by default), install it on the
   same machine, and add simple monitoring so stale data is noticed.
6. Disable this workflow once the server exists.

## Security notes

- The first Oracle API key was shared in a chat. Make sure it is deleted in
  Oracle (Profile → API keys) and only the newer key is in the secrets.
- Secrets are not visible in logs or to visitors, even in a public repo.
  Logs do show the stack OCID and, later, the server address.
