# Vercel CI Details

Facts the [Vercel CI documentation](https://vercel.com/docs/ci) doesn't cover.

If the documentation is unavailable, say so in the pull request and use these: Turborepo must be 2.11.7 or later, and tasks opt in with `"tags": ["ci"]` in the root `turbo.json`, or in a package's `turbo.json` (with `"extends": ["//"]`) for that package only.

## Repository settings

Repository settings are addressed by `provider`, `organizationId`, and `repository`. Use `provider=github` for GitHub, `provider=entire` for Entire, and `provider=cursor-origin` for Cursor Origin. The repository is enabled when `ciEnabledAt` is present.

Read the settings:

```bash
vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<owner>&repository=<repo>" --scope <team> --raw
```

To enable it, run `vercel ci enable --remote <remote> --scope <team>` when the CLI can infer the same provider identity. If `vercel ci enable --help` shows your CLI doesn't have that command, the remote inference would use the wrong provider, or the command reports that the remote isn't a supported Git repository (as it does for Cursor Origin remotes), send a `PATCH` instead:

```bash
printf '%s\n' '{"ciEnabled":true}' | vercel api "/v1/vercel-ci/repository-settings?provider=<provider>&organizationId=<owner>&repository=<repo>" --scope <team> --method PATCH --input - --raw
```

Then read the settings again to confirm.

## Finding the run

Runs are created asynchronously after the push, so poll briefly:

```bash
vercel ci list --branch <branch> --commit <sha> --scope <team> --json
```

`vercel ci list` reads the repository from the Git remote, so it doesn't work for Cursor Origin remotes yet. List the runs through the API instead, and match `ref` and `commitSha`. Cursor Origin runs are keyed by Origin's stable IDs, which the repository settings response returns as `organizationId` (`ns_…`) and `repository` (`r_…`):

```bash
vercel api "/v2/vercel-ci/invocations?provider=cursor-origin&repository=<organizationId>/<repository>&branchName=<branch>" --scope <team> --raw
```

A run's dashboard URL is `https://vercel.com/<team-slug>/~/ci/<invocation-id>`. Read a run's logs with `vercel ci logs <invocation-id> --scope <team>`, and its status with `vercel ci inspect <invocation-id> --scope <team>`; both work for any provider when given the run ID.
