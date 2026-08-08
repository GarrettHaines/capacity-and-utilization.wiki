# Installation and deployment

Capacity & Utilization is deployed to a Dynatrace tenant from source using the Dynatrace app CLI, which `npm install` pulls in as a dev dependency. The process is a few commands and one browser sign-in.

## Prerequisites

- Node.js 22.12 or later, with npm (npm ships with Node). Node 24 LTS is recommended. Node 20 and Node 25 have both reached end of life and will not build the project.
- A Dynatrace SaaS environment.
- Permission to deploy AppEngine apps to that environment. Where that permission is not available, an environment admin can grant it or run the deployment.

## 1. Clone the repository

```
git clone https://github.com/GarrettHaines/capacity-and-utilization.git
cd capacity-and-utilization
```

## 2. Install dependencies

```
npm ci
```

This also installs the `dt-app` CLI locally, so no global install is needed. `npm ci` installs the exact versions recorded in `package-lock.json`; use `npm install` only when changing dependencies.

## 3. Create `app.config.local.json`

The build needs the target tenant URL, which is read from this file. Copy the example config and edit the copy.

macOS or Linux:
```
cp app.config.local.example.json app.config.local.json
```
Windows (Command Prompt):
```
copy app.config.local.example.json app.config.local.json
```
Windows (PowerShell):
```
Copy-Item app.config.local.example.json app.config.local.json
```

The file is gitignored, so the tenant URL stays out of version control. A build started without it stops with a message naming the file.

## 4. Set the environment URL

Set `environmentUrl` in `app.config.local.json` to the tenant's apps URL:

```json
{
  "environmentUrl": "https://YOUR-ENVIRONMENT.apps.dynatrace.com/"
}
```

This is a full URL, not an environment ID, and `environmentUrl` is the only key read from the file.

## 5. Deploy

```
npm run deploy
```

A browser window opens for sign-in to the Dynatrace environment. After authentication the app is built and pushed to the tenant, and it then appears in the Dynatrace apps menu as **Capacity & Utilization**.

Deploying also registers the app's settings schemas. Those hold the shared layer only: the team-default thresholds and settings, the team's default view state, and the shared Overview snapshot. Each user's own customizations are stored in their browser rather than in Dynatrace.

## Other commands

- `npm run update` pushes an updated build over an existing installation.
- `npm run uninstall` removes the app from the tenant.
- `npm run info` reports what is currently deployed, which helps when a deployment fails.
- `npm run start` launches a local dev server against the same environment URL, for work on the app itself. It also requires `app.config.local.json`.

## Permissions the app requests

At deploy time the app requests a set of read and write scopes, which an admin may need to approve where an organization restricts app scopes centrally. In plain terms:

- **Metrics and entities, read-only.** Host and disk metrics (fill, IOPS, CPU, memory) and entity details such as names, tags, operating system, cloud type, and last-seen times.
- **Existing Dynatrace configuration, read-only.** Management zones and segments, so the scope dropdown can list them.
- **Settings objects, read and write.** The app's own shared configuration (team-default thresholds and settings, team view defaults, and the shared Overview snapshot) is stored as Dynatrace settings objects scoped to the environment. The write scope is granted at environment level rather than being narrowed to this app's schemas.
- **Per-user app settings, read and write.**
- **Logs, events, business events, bucket listings, settings-schema listings, and the classic metrics API, read-only.** These scopes are declared but are not exercised by the current build.

One permission matters inside the app: publishing a team default requires permission to write this app's settings objects at environment scope. That is the line between an admin and a regular user here. Users without it can change everything about their own view, but not the shared baseline.