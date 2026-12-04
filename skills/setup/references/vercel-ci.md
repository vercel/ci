# Vercel CI Details

Facts the [Vercel CI documentation](https://vercel.com/docs/ci) doesn't cover.

If the documentation is unavailable, say so in the pull request and use these: Turborepo must be 2.11.7 or later, and tasks opt in with `"tags": ["ci"]` in the root `turbo.json`, or in a package's `turbo.json` (with `"extends": ["//"]`) for that package only.

## Finding the provider

Read the Git remote with `git remote -v`, and the Vercel project's `link` when the directory is linked (`.vercel/project.json` holds the project ID):

```bash
vercel api "/v9/projects/<project-id>" --scope <team> --raw
```

| Remote host         | Project `link.type` | Provider        |
| ------------------- | ------------------- | --------------- |
| `github.com`        | `github`            | `github`        |
| `origin.cursor.com` | `cursor-origin`     | `cursor-origin` |

Cursor Origin remotes look like `https://origin.cursor.com/git/<owner>/<repo>.git`. When the remote and the project link disagree, or the repository has several remotes, use the remote you will push the setup branch to.

Each provider identifies the repository differently in the API calls below:

- `github`: `organizationId` is the owner login and `repository` is the repository name.
- `cursor-origin`: `organizationId` is the project's `link.ownerId` (`ns_…`) and `repository` is its `link.repoId` (`r_…`). Owner and repository names return 404. If the directory isn't linked, find the project whose `link.owner` and `link.repo` match the remote: `vercel api "/v9/projects?search=<repo>" --scope <team> --raw`. If no project is connected to the repository, stop and explain that Vercel CI needs the repository connected to a project on the team.

## Repository settings

Read the settings. The repository is enabled when `ciEnabledAt` is present.

```bash
vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<organization-id>&repository=<repository>" --scope <team> --raw
```

On GitHub, enable it with `vercel ci enable --remote <remote> --scope <team>`. If `vercel ci enable --help` shows your CLI doesn't have that command, or the command reports that the remote isn't a supported Git repository (as it does for Cursor Origin remotes), send a `PATCH` instead:

```bash
printf '%s\n' '{"ciEnabled":true}' | vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<organization-id>&repository=<repository>" --scope <team> --method PATCH --input - --raw
```

Then read the settings again to confirm.

## Finding the run

Runs are created asynchronously after the push, so poll briefly. On GitHub:

```bash
vercel ci list --branch <branch> --commit <sha> --scope <team> --json
```

`vercel ci list` reads the repository from the Git remote, so it doesn't work for Cursor Origin remotes yet. List the runs through the API instead, with the same IDs as the repository settings, and match `ref` and `commitSha`:

```bash
vercel api "/v2/vercel-ci/invocations?provider=cursor-origin&repository=<link.ownerId>/<link.repoId>&branchName=<branch>" --scope <team> --raw
```

A run's dashboard URL is `https://vercel.com/<team-slug>/~/ci/<invocation-id>`. Read a run's logs with `vercel ci logs <invocation-id> --scope <team>`, and its status with `vercel ci inspect <invocation-id> --scope <team>`; both work for any provider when given the run ID.
