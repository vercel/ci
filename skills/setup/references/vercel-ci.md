# Vercel CI Details

Facts the [Vercel CI documentation](https://vercel.com/docs/ci) doesn't cover.

If the documentation is unavailable, say so in the pull request and use these: Turborepo must be 2.11.7 or later, and tasks opt in with `"tags": ["ci"]` in the root `turbo.json`, or in a package's `turbo.json` (with `"extends": ["//"]`) for that package only.

## Repository settings

Repository settings are addressed by `provider`, `organizationId`, and `repository`. Use `provider=github` for GitHub, `provider=entire` for Entire, and `provider=cursor-origin` for Cursor Origin. The repository is enabled when `ciEnabledAt` is present.

- `github` and `entire`: `organizationId` is the owner and `repository` is the repository name.
- `cursor-origin`: `organizationId` is the project's `link.ownerId` (`ns_…`) and `repository` is its `link.repoId` (`r_…`). Owner and repository names return 404 for now. Read the project's `link` from `vercel api "/v9/projects/<project-id>" --scope <team> --raw` (`.vercel/project.json` holds the project ID). If the directory isn't linked, find the project whose `link.owner` and `link.repo` match the remote: `vercel api "/v9/projects?search=<repo>" --scope <team> --raw`. If no project is connected to the repository, stop and explain that Vercel CI needs the repository connected to a project on the team.

Read the settings:

```bash
vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<organization-id>&repository=<repository>" --scope <team> --raw
```

To enable it, run `vercel ci enable --remote <remote> --scope <team>` when the CLI can infer the same provider identity. If `vercel ci enable --help` shows your CLI doesn't have that command, the remote inference would use the wrong provider, or the command reports that the remote isn't a supported Git repository (as it does for Cursor Origin remotes), send a `PATCH` instead:

```bash
printf '%s\n' '{"ciEnabled":true}' | vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<organization-id>&repository=<repository>" --scope <team> --method PATCH --input - --raw
```

Then read the settings again to confirm.

## Finding the run

Runs are created asynchronously after the push, so poll briefly:

```bash
vercel ci list --branch <branch> --commit <sha> --scope <team> --json
```

`vercel ci list` reads the repository from the Git remote, so it doesn't work for Cursor Origin remotes yet. List the runs through the API instead, with the same IDs as the repository settings, and match `ref` and `commitSha`:

```bash
vercel api "/v2/vercel-ci/invocations?provider=cursor-origin&repository=<link.ownerId>/<link.repoId>&branchName=<branch>" --scope <team> --raw
```

A run's dashboard URL is `https://vercel.com/<team-slug>/~/ci/<invocation-id>`. Read a run's logs with `vercel ci logs <invocation-id> --scope <team>`, and its status with `vercel ci inspect <invocation-id> --scope <team>`; both work for any provider when given the run ID.
