Haven can connect to GitHub via a **GitHub App** that you register yourself, scoped to your own
Haven instance. This is required because a GitHub App's OAuth callback URL is tied to one
specific host, and every self-hosted Haven instance runs on a different on, there is no
shared/multi-tenant Haven GitHub App.

## Step 1 - Register a GitHub App

1. Go to **GitHub -> Settings -> Developer settings -> GitHub Apps -> New GitHub App**
   (for an organization-owned app: **Org Settings -> Developer settings -> GitHub Apps**).
2. Fill in the required fields:
   - **GitHub App name**: any unique name (e.g. `Haven - <your-org>`)
   - **Homepage URL**: your Haven instance's URL (e.g. `https://haven.example.com`)
   - **Callback URL**: `https://<your-haven-host>/api/github/oauth/callback` (You can also get this from Haven on Settings -> Github App)
   - **Request user authorization (OAuth) during installation**: enabled
   - **Webhook**: disable (not required by Haven)
<img width="834" height="899" alt="image" src="https://github.com/user-attachments/assets/61a4b561-21bb-47b3-83be-8f366f3e45af" />


3. Under **Repository permissions**, grant at minimum:
   - **Contents**: Read (Read & write if Haven will push commits back to the repo)
   - **Metadata**: Read-only (added automatically)
4. Choose **Where can this GitHub App be installed?**. "Only on this account" is fine unless
   you need it available to other orgs/users.
5. Click **Create GitHub App**.
6. On the app's settings page, note the **Client ID**, and generate a **Client secret**
   (click *Generate a new client secret* and copy it immediately, it's shown only once).

## Step 2 - Configure Haven with the App credentials

1. In Haven, go to the GitHub App configuration screen (Settings -> Github App).
2. Enter the **Client ID** and **Client secret** from Step 1.
3. Save. Haven will report whether the configuration is complete (client ID, client secret,
   and a resolvable host are all required).

At this point, Haven can start the OAuth **authorize** flow but that alone does **not**
grant access to any repositories.

## Step 3 - Install the App

Authorizing the app (logging in and clicking "Authorize") only establishes *who you are* to
GitHub. It does **not** grant Haven access to any repository. You must separately **install**
the App and select which repositories it can access:

1. Go to `https://github.com/settings/installations` (personal account) or
   `https://github.com/organizations/<org>/settings/installations` (organization).
2. Find your Haven GitHub App in the list.
   - If it's **not there**, install it via:
     `https://github.com/apps/<your-app-slug>/installations/new`
3. Click **Configure** next to the app.
4. Under **Repository access**, choose either:
   - **All repositories**, or
   - **Only select repositories** and explicitly add the private repo(s) you want Haven to
     deploy from.
5. Save.

## Verifying it works

1. In Haven, connect a service to a private repository using the GitHub credential you set up.
2. Trigger a deploy or manually clone.
3. If you see `unexpected http status code: 403` in the logs, the App is very likely
   authorized but not installed (or installed without this repo selected), revisit Step 3.
4. If you see `remote authentication required` or `no callback set`, the credential isn't
   being resolved for the service at all, check that the service's Dockerfile source config
   has a Git credential selected.

## Token lifecycle

Haven stores the OAuth **access token** and **refresh token** issued for the authorizing user.
Access tokens are short-lived; Haven automatically refreshes them (via the stored refresh
token) shortly before expiry when performing git operations, so no manual token renewal is
required as long as the App installation itself remains valid.