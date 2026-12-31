# Create a Content Services tenant on an existing AWS site

**DRAFT until the rehearsal.** Every step ran on a CTERA test site in December 2026, but not in one pass from start to end, except where `TO CONFIRM` says otherwise. Before a customer uses it for production:

- The site and the tenant run releases without the problems marked **Known issue**.
- A second person follows this document from start to end, word for word.
- The last `TO CONFIRM`s are settled: Step 6.2 as one command, and removing a tenant (Part 9).

**Audience:** the engineer who adds a new tenant to a site that is already installed and running. To build the site itself, use [install-aws.md](install-aws.md).

**The result:** a new tenant that runs **Content Services only**. A user signs in with the company account, searches, and finds words from inside the files that user may open, and no others.

**Not covered:** adding Content Services to a tenant that already runs Insight.

**How to use this runbook.** Follow the steps in order. Every step ends with a **Check**; do not continue until it passes. Run every `cteraops` command in the site folder. The `cteraops` commands are the same in PowerShell and in bash.

## How it works

1. Your CTERA Portal sends the **list** of files and folders to the tenant.
2. The tenant reads the **content** of each file straight from your Portal's storage, and extracts the text.
3. A user signs in with your identity provider and searches. The tenant shows only what that user may open in the Portal.

So the network and the trust in certificates must work in **both directions**: the Portal calls the site, and the site calls the Portal and its storage. Insight alone needs less, so a site where Insight works is not yet proof.

## The whole flow

| Part | What | Who |
|---|---|---|
| 0 | Readiness gate: what takes days, started a week ahead | Everyone below |
| 1 | Check the site | Installer |
| 2 | Prepare the Portal | Portal administrator |
| 3 | Network and trust, both ways | Network team, Portal administrator, installer |
| 4 | Register the sign-in application | Identity administrator |
| 5 | Give the Portal's keys to the site | Portal administrator, ceremony-group member |
| 6 | Create the tenant | Installer |
| 7 | Connect the Portal | Ceremony-group member, Portal administrator |
| 8 | Prove it with two real users | Installer, two test users |

A **ceremony-group member** is a person whose AWS sign-in the site's ceremony role trusts. Only they may handle secrets.

---

## Part 0 — Readiness gate

### The values

Fill in this table first. The steps use the names in the left column.

| Name | What it is | Your value |
|---|---|---|
| `<tenant>` | The new tenant's name: lowercase letters, digits and hyphens. It becomes part of every address of the tenant | |
| `<prefix>` | The site's resource prefix | |
| `<account>`, `<region>` | The site's AWS account and region | |
| `<user host>` | The site's address for users | |
| `<admin host>` | The site's address for administrators | |
| `<tenant release>` | The tenant release to install. CTERA names it | |
| `<virtual portal>` | The virtual portal whose files the tenant reads: lowercase letters, digits and hyphens | |
| `<portal host>` | The virtual portal's address: `<virtual portal>.<the Portal's DNS suffix>` | |
| `<portal number>` | The virtual portal's number in the Portal (Step 5.2) | |
| `<client id>`, `<issuer>` | From your identity administrator (Part 4). Not secrets | |
| `<files>` | How many files and folders, rounded up | |
| `<TB>` | The used storage in TB, as the Portal shows it | |

### Ask a week ahead

The P-numbers are the prerequisites in [prereqs-managed-aws.md](prereqs-managed-aws.md).

| # | What | P | Who | Done |
|---|---|---|---|---|
| 0.1 | The installer's access: the AWS sign-in, the site's operator role, and a site administrator sign-in. Someone in the ceremony group is available on the day. If access is granted for a few hours at a time, know who approves it | | AWS account owner | |
| 0.2 | The site can hold one more tenant: free servers in the `application` group, and the vCPU quota for Content Services | P-09 | Installer, infrastructure team | |
| 0.3 | How the site reaches its AI model: **Amazon Bedrock** or an **AI key**. For Bedrock, the models are enabled in the account and their quota is above zero | | AWS account owner | |
| 0.4 | The network paths of Step 3.1, both ways | P-35 | Network team | |
| 0.5 | Where the Portal keeps its files. They must be on **Amazon S3, in Direct Mode, in the site's region** | | Portal administrator | |
| 0.6 | The Portal's version. CTERA confirms that it fits the site | | Portal administrator | |
| 0.7 | Root access to **every** Portal server, for the checks of Step 7.1. Sign in to each one once before the day: a new server forces a password change | | Portal administrator | |
| 0.8 | Who signed the site's certificate. A private authority means that every Portal server is restarted in Step 3.3: agree on a time | | Installer | |
| 0.9 | The sign-in application, in a directory that is synchronized from **the same Active Directory the Portal uses** | P-36 | Identity administrator | |
| 0.10 | The Portal account and the DirectIO key of Step 5.1 | P-37 | Portal administrator | |
| 0.11 | **Two test users**, each with a file the other may not open | | Identity administrator | |

**Passwords and keys** go only into your password manager and the hidden prompts of the tools. Never into a chat, an email, a ticket or a file.

---

## Part 1 — Check the site

### Step 1.1 — Sign in

**Who:** the installer, on the laptop that holds the site folder.

There are two sign-ins, and they expire separately. First AWS, in every new terminal:

```bash
aws sso login --profile <aws profile>
export AWS_PROFILE=<aws profile> AWS_DEFAULT_REGION=<region> AWS_PAGER=""
aws sts get-caller-identity
```

In PowerShell, replace the second line with:

```powershell
$env:AWS_PROFILE="<aws profile>"; $env:AWS_DEFAULT_REGION="<region>"; $env:AWS_PAGER=""
```

Then the site:

```
cteraops login
```

**Check:** `get-caller-identity` shows `<account>` and your role, and `cteraops login` says `signed in as`. "Successfully logged in" from AWS is not proof that you have the role.

### Step 1.2 — Release and health

```
cteraops list-versions
cteraops verify
```

`verify` also starts a short test run in every tenant.

**Check:** `verify` ends green, and CTERA confirms that the installed platform release offers a sign-in address per tenant (`--cs-issuer`). If the site is older, agree on a change window and run `cteraops upgrade --version <release>`. Never use `cteraops up` for this.

### Step 1.3 — The role that reads files

```
aws iam get-role --role-name <prefix>-platform-tenant-data --query Role.AssumeRolePolicyDocument --output json
```

**Check:** the output lists `system:serviceaccount:*:ctera-collector`. If it does not, your infrastructure team applies the Terraform of the installed platform release.

### Step 1.4 — The AI model

```
aws secretsmanager describe-secret --secret-id <prefix>-platform/ctera-ai-api-key --query Name
```

This shows only whether the key exists, never its value.

**Check:** write the answer down for Step 6.1. A name means that the site has an AI key. `ResourceNotFoundException` means that it has none, and the tenant must use Amazon Bedrock.

### Step 1.5 — Room for one more tenant

```
aws autoscaling describe-auto-scaling-groups --filters Name=tag:eks:cluster-name,Values=<prefix>-platform-eks --query "AutoScalingGroups[?starts_with(AutoScalingGroupName,'eks-application')].{running:DesiredCapacity,limit:MaxSize}" --output table
```

**Check:** `running` is below `limit`, with room for at least two more servers. If there is less, stop: your infrastructure team adds room first. On a full site, a new tenant can push out a service of a tenant that already runs.

---

## Part 2 — Prepare the Portal

**Who:** the Portal administrator.

### Step 2.1 — Messaging

*Administration > Data Services > Messaging*: add the servers, except the main database.

**Check:** the status is **Active**.

### Step 2.2 — Storage

Every file the tenant reads must be on an Amazon S3 storage node, in the site's region. Look at *Administration > Storage Nodes*:

| Setting | Value |
|---|---|
| Type | Amazon Web Services (S3) |
| Endpoint | The regional address: `s3.<region>.amazonaws.com` |
| Use HTTPS, Direct Mode | On |
| Trust all certificates | Off |
| Use S3 Object Lock | Only when the bucket has it. The form can open with this setting on |

**Check:** the node says **Connected**. Files on any other storage appear in the list but their content cannot be searched. Files that were stored before the S3 node was added stay where they were: migrate them, or upload them again.

### Step 2.3 — The virtual portal's name

The name has only lowercase letters, digits and hyphens, and no other Portal at the site uses it. Change it now, not after the tenant is connected.

**Check:** the answer starts with `<obj class="PortalPublicInfo">`. `Wrong Url` means that `<portal host>` does not start with the virtual portal's name.

```bash
curl -s https://<portal host>/ServicesPortal/public/publicInfo
```

### Step 2.4 — Two test files

Each test user signs in to the Portal and uploads one small text file with a word nobody else uses. Write both words down.

**Check:** each user sees only their own file.

---

## Part 3 — Network and trust, both ways

### Step 3.1 — The network

**Who:** your network team.

| From | To | Port | Used for |
|---|---|---|---|
| The site (its node subnets; on a dual-network site, its three NAT addresses) | `<portal host>` | 443 | Reading files and permissions |
| The site | The Portal's S3 storage | 443 | Downloading files |
| The site | `<issuer>` | 443 | Checking sign-ins |
| Every Portal server | `<user host>` | 443 | Sending the list of files |
| The Portal's messaging servers | Amazon S3 in `<region>` | 443 | Sending changes |
| Users' browsers | `<user host>` and `<issuer>` | 443 | Search and sign-in |

**Check, from every Portal server:** any number except `000`.

```bash
curl -sk --max-time 10 -o /dev/null -w 'site %{http_code}\n' https://<user host>/
curl -s --max-time 10 -o /dev/null -w 's3 %{http_code}\n' https://s3.<region>.amazonaws.com/
```

**Check, from a machine in the cluster's node subnets:** `portal 302`.

```bash
curl -s --max-time 10 -o /dev/null -w 'portal %{http_code}\n' https://<portal host>/admin
```

Without such a machine, your network team confirms the route and the firewall, and Part 8 gives the proof.

- A test from your laptop proves nothing: it may use a VPN.
- On a dual-network site, the installation host has no way out by design. A timeout from there proves nothing either.

### Step 3.2 — The Portal's name inside the site

**Who:** your DNS team. The site's own DNS must resolve `<portal host>`.

**Check:** on the installation host (`cteraops ssh`), this prints the Portal's address:

```bash
getent hosts <portal host>
```

### Step 3.3 — Trust in both directions

**The site trusts the Portal.**

```
cteraops ca-bundle status
```

**Check:** the list has the root authority that signed the Portal's certificate, also when it is a public one. If it is missing, follow *Trust in both directions* in [Step 7.2 of install-aws.md](install-aws.md#step-72--connect-the-portal).

**The Portal trusts the site.** On every Portal server, **without** `-k`:

```bash
curl -s --max-time 10 -o /dev/null -w '%{http_code}\n' https://<user host>/
```

**Check:** any number except `000`. If this gives `000` and Step 3.1 gave a number, the Portal does not know who signed the site's certificate:

1. The installer gives the Portal administrator the site's **root** certificate, `cert-prepared/ca-bundle.pem`, and its fingerprint. Never `tls.crt`, and never a key.
2. On **every** Portal server, as root, compare the fingerprint, then add the certificate and restart:

   ```bash
   openssl x509 -in ca-bundle.pem -noout -fingerprint -sha256
   cp ca-bundle.pem /etc/pki/ca-trust/source/anchors/site-root.pem
   update-ca-trust extract
   portal-manage.sh restart
   ```

3. Do one server at a time: users are cut off while it restarts. Then run the check again, and look that Messaging is **Active**.

Without the restart it still fails, because the Portal reads its list of authorities only when it starts. Do not use `keytool -import`: the system overwrites that file.

---

## Part 4 — Register the sign-in application

**Who:** your identity administrator. One application for each Content Services tenant (P-36):

| Setting | Value |
|---|---|
| Kind | **Single-page application**: public, with no secret |
| Redirect addresses | `https://<user host>/<tenant>/search/auth/callback` and `https://<user host>/<tenant>/search/auth/silent` |
| Sign-out address | `https://<user host>/<tenant>/search/` |
| Sign-in flow | Authorization code with PKCE; refresh tokens allowed |
| Scopes | `openid profile email offline_access`; no API permission |
| In the ID token | The user's AD SID (`onprem_sid`), the AD SIDs of the user's groups (`groups`), and the user name (`preferred_username`) |

- **Microsoft Entra ID:** in *Token configuration*, add the optional claim `onprem_sid`, and the groups claim as *On Premises Group Security Identifier*. The issuer is `https://login.microsoftonline.com/<directory id>/v2.0`.
- **Okta:** follow [okta-cs-admin-setup.md](../okta-cs-admin-setup.md).

**Check:** you have `<client id>` and `<issuer>`, and the directory is synchronized from the same Active Directory as the Portal. With another one, users sign in and find nothing.

---

## Part 5 — Give the Portal's keys to the site

Do this **before** the tenant is created. Without the keys it never becomes healthy.

### Step 5.1 — Create them in the Portal

**Who:** the Portal administrator.

1. **An administrator account** for this tenant, in the global administration: role **Read/Write Administrator**, with **Edge Filers management**.
2. **A DirectIO key** in the virtual portal: a user with the role **Read Write Administrator**, then *Access keys*, new key. This is not the key of the S3 storage.

**Check:** sign in once to `https://<portal host>/admin` with the new account, in a private browser window. The site stores a wrong password without a warning, and you would notice only after the tenant exists.

### Step 5.2 — Find the virtual portal's number

The key is stored under the virtual portal's **number**, not its name. The files carry the number, so with the name every file is refused.

Sign in to the Portal's administration and open this address in the same browser. It lists the `id` and the `name` of each virtual portal:

```text
https://<portal host>/admin/v2/enterpriseSearch/portalIdentity
```

The browser shows it as plain XML, with a note that the file has no style information. That is normal. Look for your virtual portal's `<name>`; the `<id>` just above it is the number:

```xml
<virtual_portals>
  <id>10</id>
  <name>example-portal</name>
  <dns_name>example-portal.example.com</dns_name>
</virtual_portals>
```

One Portal can hold several virtual portals, each with its own number. If the page does not open, ask CTERA support for the number. Step 7.4 checks it.

> **Known issue, platform releases up to 1.0.29:** the tool also accepts the name and answers `[OK]`. Type the number.

### Step 5.3 — Type them in

**Who:** a ceremony-group member, in a real terminal. Do Step 1.1 first: the tool asks for the password before it checks your access.

```
cteraops tenant secret add --name <tenant> --portal-admin
cteraops tenant secret add --name <tenant> --directio <portal number>
cteraops tenant secret status --name <tenant>
```

For the host, type `<portal host>`, without `https://`. **Never an IP address:** the tool accepts it, and reading files fails later. When the tenant reads several virtual portals, run the `--directio` line once for each.

**Check:** every row of `status` is `[OK]`. `is not a tenant of this site yet` is normal here. `[OK]` means stored; Part 8 proves that the keys work.

---

## Part 6 — Create the tenant

### Step 6.1 — Write the tenant's file

**Who:** the installer. In the site folder, create `tenant-<tenant>.yaml`. For a site that uses **Amazon Bedrock**:

```yaml
name: <tenant>
applications:
- contentservices
initial-load-orchestrator:
  enabled: true
global:
  models:
    roles:
      chat.primary: ["bedrock/invoke/{geo}.anthropic.claude-sonnet-5-5", "bedrock/invoke/{geo}.anthropic.claude-haiku-5-5"]
      chat.fast: ["bedrock/invoke/{geo}.anthropic.claude-haiku-5-5"]
      chat.plan: ["bedrock/invoke/{geo}.anthropic.claude-sonnet-5-5", "bedrock/invoke/{geo}.anthropic.claude-haiku-5-5"]
```

Replace only `<tenant>`. Keep `{geo}` and the quotes: the tenant fills in the region by itself. The models must be among those the site was built with.

For a site **with an AI key**, leave out everything from `global:` down.

> **Known issue, tenant releases up to 0.0.48:** a tenant with Content Services only does not switch on the service that loads the files that already exist in the Portal. The two `initial-load-orchestrator` lines do. Without them the Portal says that InsightAI cannot be reached.

### Step 6.2 — Create it

One line. It starts at once, with no "are you sure":

```
cteraops tenant apply --name <tenant> --chart-version <tenant release> --file tenant-<tenant>.yaml --cs-client-id <client id> --cs-issuer <issuer> --filesystem-elements <files> --storage-tb <TB> --text-share typical
```

- `--chart-version`: always the exact release CTERA named. Do not use `--latest`: nothing checks that it fits the site.
- `--text-share`: how much of the storage is text files and spreadsheets: `few` (about 5%), `typical` (about 20%) or `many` (30% or more).

`TO CONFIRM` as one command on a clean site.

**Normal while it runs:** `not generated yet`, `OutOfSync`, `not ready (1)`, `sync running`, and `Certificate ...: Failed` in the first minutes.

**Check:**

```
ALL GOOD - 1 applications Synced + Healthy
tenant <tenant>: PASS
```

`[WARN]` rows about missing data are normal: the Portal is not connected yet.

> **Known issue, tenant releases up to 0.0.48:** the apply of a tenant with Content Services only ends with `FAIL`, and the only failed resource is the route `<tenant>-ui`, with `insight-ui not found`. The search works anyway. If that is the only failure and `https://<user host>/<tenant>/search/` opens, continue. Any other failure: stop and go to Part 9.

> **Do not run `tenant accept` on this tenant.** It looks like the next step, but it is a test that ends by wiping the tenant, and it does not work yet for a tenant with Content Services only. Part 8 is the proof that your tenant works.

### Step 6.3 — When you change the file later

Get the current file first: the tool adds settings to it. It never overwrites a file, so move your own away before.

```
cteraops tenant config get --name <tenant>
cteraops tenant apply --name <tenant> --chart-version <tenant release> --file tenant-<tenant>.yaml
```

> **Known issue, platform releases up to 1.0.29:** after an apply that failed, the next one can end without doing anything: your change is saved, but not carried out. The sign: the command ends after about a minute with the **old** error, and never prints `sync running`. Run exactly the same command once more.

---

## Part 7 — Connect the Portal

### Step 7.1 — Check every Portal server

**Who:** the Portal administrator, as root. Both scripts only read: [portal-side-check.sh](scripts/portal-side-check.sh) and [preflight-check.sh](scripts/preflight-check.sh).

Once, from one Portal server:

```bash
./portal-side-check.sh <admin host> <user host> ca-bundle.pem
```

**Check:** `ALL PASSED`.

Then on **every** Portal server:

```bash
bash preflight-check.sh <user host>/<tenant> <region>
```

**Check:** `READY` on each. Fix every `FAIL` line first. If a folder `insight-initial-load` does not exist, ask CTERA support for the repair command for your Portal version.

Last, on the database server, look for free capacity. The script does not check this, and without it the first load never starts and shows no error:

```bash
nomad node status -self
```

**Check:** under *Allocated Resources*, the total minus the used part is at least 4000 MHz of CPU and 4 GiB of memory.

### Step 7.2 — Print the tenant's keys

**Who:** a ceremony-group member, in a private terminal. The command shows secrets on the screen.

```
cteraops tenant portal-keys --name <tenant>
```

**Check:** the printed `redirect url` and `sign-out url` are exactly those of Part 4.

### Step 7.3 — Enter them in the Portal

**Who:** the Portal administrator. *All - Administration > Data Services > CTERA InsightAI*, then the gear:

| Field | Value |
|---|---|
| DNS Name | `<user host>/<tenant>` |
| Access Key ID | The printed access key |
| Secret Access Key | The printed secret key |
| Data Coverage | *Selected portals and cloud folders*: only the virtual portals that have a DirectIO key (Step 5.3) |

Save, then clear the terminal's screen. The printed *Enterprise Search* values are for the search box inside the Portal. The Content Services search page does not need them.

**Check:** it saves without an error, and the page shows that the first synchronization is in progress. It copies the list of all existing files, so the time depends on their number. A few files took 14 minutes on the test site.

### Step 7.4 — Check the virtual portal's number

This prints the numbers and names from the Portal's own list. In bash:

```bash
B=<tenant>-fs-input-<region>-<account>
K=$(aws s3 ls s3://$B/raw/initial-load/ --recursive | awk '/names.csv.gz$/{print $4}' | tail -1)
aws s3 cp s3://$B/$K - | gunzip | head
```

**Check:** the number next to `<virtual portal>` is the one you used in Step 5.3. If it is not, see `no_portal_credentials` in Part 9.

---

## Part 8 — Prove it

### Step 8.1 — The tenant

```
cteraops tenant verify --name <tenant>
```

**Check:** `tenant <tenant>: PASS`, and the row `cs-extraction` does not speak of files without DirectIO keys.

> **Known issue, tenant releases up to 0.0.48:** with the known `FAIL` of Step 6.2, `indices` and `index-templates` fail too, only because of the chat history index. Any other failure is real.

### Step 8.2 — Two real users

Open `https://<user host>/<tenant>/search/` in a private browser window and sign in as the first test user. **Close that window** before you sign in as the second user: private windows share the sign-in.

**Check, all four:**

| Signed in as | Search for | Must show |
|---|---|---|
| First user | The first user's word | The first user's file |
| First user | The second user's word | No matching files |
| Second user | The second user's word | The second user's file |
| Second user | The first user's word | No matching files |

> **If a user finds a file that user may not open, stop.** Do not let users in, and call CTERA support.

All four are needed. An empty result alone proves nothing: search might simply not work for that user.

### Step 8.3 — The sign-in

```
cteraops tenant verify-login --cs --name <tenant>
```

It prints the search address. Sign in there as a test user, then press Enter in the terminal.

**Check:** `[PASS] cs-tenant-sign-in`, with the user's name. The line can say `0 folder(s) open` for a user who finds files: Step 8.2 is the proof of access.

> **Known issue, platform releases up to 1.0.29:** when the sign-in takes longer than a minute, the command can end with `Permission denied (publickey`. It says nothing about the sign-in. Read it in the log instead; the saved file must show `GET /v1/allowed-folders -> 200` at that time:
>
> `cteraops logs --tenant <tenant> --service os-dls-service --grep allowed-folders --since 90m`

### Step 8.4 — What to tell your users

- A new or changed file can take a little over an hour to appear in search.
- A changed permission can take up to a day to count in search.

---

## Part 9 — When a step fails

Read the last lines before you run anything again.

| You see | What to do |
|---|---|
| `ExpiredToken`, `No access`, or `not in that role's trust policy` | Usually the AWS access expired. Renew it, then Step 1.1 |
| `HTTP 400 invalid_request` | The site sign-in expired: `cteraops login` |
| "Upgrade the platform first" | The site's release is too old (Step 1.2) |
| The apply hangs, and `agent-service-ai-api-key: Failed` repeats | The tenant names no AI model and the site has no AI key. Press Ctrl+C, add the `global:` part of Step 6.1 to the current file and apply it (Step 6.3). If the old attempt still blocks the new one, open the tenant in ArgoCD, click *Syncing*, then *Terminate*. Do not click Delete |
| `Pending`, `Unschedulable`, `Insufficient cpu` | The site has no room (Step 1.5) |
| `PORTAL LOGIN FAILED` | The wrong Portal account, often its name. Test it as in Step 5.1, then `cteraops tenant secret rotate --name <tenant> --portal-admin`. The next check runs at the full hour |
| `no_portal_credentials`, or files of a virtual portal without DirectIO keys | The key is missing, or not stored under the **number**. Do Steps 5.2 and 5.3 again, then ask CTERA support how to have the refused files read again on your release |
| `portal_unauthorized` | A wrong DirectIO key: `cteraops tenant secret rotate --name <tenant> --directio <portal number>` |
| `unsupported_storage` | The file is not on S3 in Direct Mode (Step 2.2) |
| `InsightAI cannot be reached right now`, with `100%` | The two `initial-load-orchestrator` lines are missing or were not carried out (Steps 6.1 and 6.3). The Portal keeps trying by itself: do not enter the keys again |
| `Invalid DNS name` when you save in the Portal | The Portal's version is too old |
| A certificate error when you save in the Portal | Step 3.3 is not finished on that server, or it was not restarted |
| `AADSTS50011` at sign-in | An address is missing in the application (Part 4) |
| `AADSTS9002326` at sign-in | The addresses were added as Web, not as single-page application |
| The sign-in works, but nothing is found | The first load is not finished, or the directory is synchronized from another Active Directory (Part 4) |
| You want to start again with an empty tenant, or to remove it | *Remove a tenant*, below |

For anything else, run this, make sure that the report holds no secret, and send it to CTERA support with the exact command and its last lines:

```
cteraops verify-platform
```

### Remove a tenant

For a tenant that you no longer need, for example a test tenant that costs money. **This deletes the tenant's data and its backups, and cannot be undone.** The files in the Portal are not touched.

It takes tenant release 0.0.51 or newer, on a platform release newer than 1.0.30. On an older one, ask CTERA support first.

`TO CONFIRM` on a tenant with Content Services only, with the way to disconnect it in the Portal.

1. The Portal administrator disconnects this tenant in the Portal (the page of Step 7.3), so that no new files arrive.
2. The installer wipes the tenant. The command runs with the site's admin role and asks you to type the tenant's name:

   ```
   cteraops tenant wipe --name <tenant>
   ```

   **Check:** `tenant <tenant>: wipe PASS`. Anything else: do not go on. Send the output to CTERA support.
3. Delete it. **This command does not ask for the name, and does not check that the wipe ran.** Read the name twice:

   ```
   cteraops login
   cteraops tenant delete --name <tenant> --purged
   ```

   **Check:** `its Application is gone`. If it says `is not gone yet`, wait and run the same command again. If it says so a second time, send the output to CTERA support.
4. The sign-in application (Part 4) and the Portal's keys (Part 5) stay. Their owners remove the application and revoke the keys.

To keep the tenant and only empty it, ask CTERA support first: `tenant reset` deletes the data too, and refuses a tenant that runs notebooks.

---

## Rules

- Never change the cluster by hand: the platform puts it back.
- Never run `cteraops up` for a tenant problem. It is the installation command.
- Never run `tenant accept` on this tenant (Step 6.2).
- `tenant wipe`, `tenant reset` and `tenant delete` destroy a tenant's data. Run them only to remove a tenant (Part 9), never on a tenant that people use.
- Only a ceremony-group member runs `tenant secret` and `tenant portal-keys`. If a key was shown somewhere, replace it.
- Keep the site folder private and backed up. Never put it in Git.
