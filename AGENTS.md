# Finter MongoDB Docker image

This repository publishes `ghcr.io/fintermobilityas/mongo-enterprise:<version>`,
the MongoDB Enterprise image for youpark.no. It keeps only the files of that
image. It started as a fork of `docker-library/mongo` and no longer tracks it.

The shared procedure for a MongoDB update across this repository and
youpark.no is [MongoDB updates](https://github.com/fintermobilityas/company/blob/main/docs/mongodb-version-update.md).
This file holds the facts of the image that it links to.

## What is built

`publish.ps1` holds the version and the apt channels (its parameter defaults)
and is the manual publish fallback. `image/Dockerfile` is the recipe: Ubuntu
noble, the Enterprise packages from `repo.mongodb.com` and the release signing
keys. `.github/workflows/publish.yml` ("Publish image") builds, checks and
publishes.

`publish.ps1` builds `./image` with `--build-arg MONGO_VERSION`, `MONGO_MAJOR`
and `MONGOSH_CHANNEL`. The `ARG` defaults in `image/Dockerfile` must be the
same values; "Publish image" checks that.

## Branches

- `main` is the only working branch and the default branch. Each change goes
  to `main`, also a new minor or major line. There is no default-branch switch.
- `master` and the `finter-*` branches are the history of the old layout
  (upstream tracking and one branch for each release line). They stay for
  reference; do not work on them.

## Apt channels

The channels are easy to confuse, and a wrong channel gives a build that does
not install. Two MongoDB apt channels are relevant:

| Channel | URL tail | Versions look like | When to use |
|---|---|---|---|
| `development` | `/mongodb-enterprise/development` | `X.Y.Z~latest` (rolling) | Pre-GA (RCs, unreleased majors) |
| `<major.minor>` GA | `/mongodb-enterprise/9.0` etc. | `X.Y.Z` (pinned) | Once that line has GA'd |

`mongodb-enterprise/9.1/` etc. exist before the line GAs, but they only
contain `mongodb-database-tools` until GA. `mongodb-enterprise=9.1.0` will
not install from that channel until MongoDB tags the GA build.

`~` sorts as less-than-empty in dpkg semantics, so
`apt-get install mongodb-enterprise=9.1.0` does not match `9.1.0~latest`.
Use the suffixed version explicitly when you pull from `development`.

## Release signing keys

Each major GA series has its own signing key, and `image/Dockerfile` must
import it or apt refuses the channel outright:
`The repository '... mongodb-enterprise/9.0 InRelease' is not signed`.
The Dockerfile imports `server-8.0.asc` (every 8.x GA channel),
`server-9.asc` (every 9.x GA channel) and `server-dev.asc` (the
`development` channel), and exports their fingerprints to
`/etc/apt/keyrings/mongodb.asc`.

The 9.x key is published for the major only, as
`https://pgp.mongodb.com/server-9.asc`
(`B3B42B6C39E5CDDEC0A27E3CF366D55B602E502D`, "MongoDB 9 Release Signing
Key"); `server-9.0.asc` is a 404. Confirm which key signs a channel with:

```bash
curl -fsSL https://repo.mongodb.com/apt/ubuntu/dists/noble/mongodb-enterprise/<channel>/InRelease | gpg --verify
```

A new major (for example 10.0) needs its key: add the download and the
fingerprint to the key block of `image/Dockerfile`, after you confirm them
with the command above.

## Release discovery and package gate

Find the target and check its package as
[Phase 0](https://github.com/fintermobilityas/company/blob/main/docs/mongodb-version-update.md#phase-0--determine-the-target-and-enforce-the-package-gate)
says. The release notes tell what MongoDB released; the exact Enterprise apt
package tells whether this image can be built. If the target is not in the GA
feed and no exact development package is explicitly approved, stop before you
create a branch, an image or a file change, and report the feed lag.

## Update the image (GA patch, minor or major)

The same steps for each kind of release.

1. Work in a task worktree from freshly fetched `origin/main`, as
   [Task cleanup](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#task-cleanup)
   and [Workspaces and names](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#workspaces-and-names)
   say.
2. Edit the defaults of `publish.ps1`:
   - `$MongoVersion` (the image tag) and `$MongoPackageVersion` (the apt
     version): `"X.Y.Z"`.
   - `$MongoAptChannel` and `$MongoMongoshChannel`: `"X.Y"`. They change
     only for a new minor or major line.
3. Edit the `ARG MONGO_VERSION`, `ARG MONGO_MAJOR` and `ARG MONGOSH_CHANNEL`
   defaults of `image/Dockerfile` to the same values. For a new major, add
   its signing key (see above).
4. Commit `publish.ps1` and `image/Dockerfile` as `Update to mongodb X.Y.Z`
   and open a pull request into `main`. "Publish image" builds and checks the
   image as a dry run on the pull request; it must pass.
5. Merge only when the pull request passes the
   [PR review gate](https://github.com/fintermobilityas/company/blob/main/docs/pull-requests.md#pr-review-gate)
   and the other gates, and the merge is authorized. The push to `main` starts
   "Publish image", which builds, checks and publishes the tag from the merged
   commit.
6. Read the manifest digest and provenance revision from that run and check
   them against the merge commit.
7. Open a version-bump PR in `../youpark.no` (see below).

A pre-GA build from the `development` channel (`X.Y.Z~latest` or
`X.Y.Z~<githash>`, `$MongoAptChannel = "development"`, and
`$MongoMongoshChannel` the last GA channel that has `mongodb-mongosh`) needs
a person's approval first. A pre-GA build holds the tag of its GA version,
and the workflow never overwrites a published tag, so the GA build then needs
a person too.

To build and smoke test by hand:

```bash
docker build \
  --build-arg MONGO_VERSION=9.0.4 \
  --build-arg MONGO_MAJOR=9.0 \
  --build-arg MONGOSH_CHANNEL=9.0 \
  -t mongo-enterprise:9.0.4 ./image
docker run --rm -e GLIBC_TUNABLES=glibc.pthread.rseq=1 mongo-enterprise:9.0.4 mongod --version
```

## Publishing through the workflow

`.github/workflows/publish.yml` ("Publish image") publishes the image. A push
to `main` that changes `publish.ps1` or a file in `image/` starts it. It
builds `./image` once with the parameter defaults of `publish.ps1` and pushes
that image without a tag, checks the Enterprise package inventory,
`mongod --version` and the provenance revision of that exact image, and only
then tags its digest `ghcr.io/fintermobilityas/mongo-enterprise:<MongoVersion>`,
with the job's token. It prints `Published <image>:<tag>@<digest>` plus the
provenance revision. A run that fails a check leaves an untagged version in
the package.

- It never overwrites a published tag and never creates a package. When the
  tag exists and the push did not change `$MongoVersion` (for example a change
  of the entrypoint only), there is nothing to publish: the run ends green
  with the notice "Nothing to publish". When the push changed the version to
  one whose tag exists, the run fails.
- Pull requests that change `publish.ps1`, `image/` or the workflow get a dry
  run: the same build and checks, with nothing pushed.
- Dry run by hand: `gh workflow run publish.yml -R fintermobilityas/mongo --ref main -f push=false`.
- Publish again after a failed or cancelled run: the same with `-f push=true`.
  Publishing runs wait for each other, so two runs never check and push the
  same tag at once.

The package is private and linked to `fintermobilityas/youpark.no`. Do not
change its visibility or its repository link. Its Manage Actions access gives this repository the Write role; that
setting exists only in the package's web settings.

`pwsh ./publish.ps1` from a machine with Docker and a ghcr login (see
Pre-flight checks) stays the manual fallback for a person.

## youpark.no version-bump PR

Bump youpark.no as
[Phase 2](https://github.com/fintermobilityas/company/blob/main/docs/mongodb-version-update.md#phase-2--bump-youparkno)
says: the version and the image digest in `Directory.Build.props`,
`docker-compose.yml` and `scripts/install-mongodb.sh` change together in one
PR on a branch off `develop`, and `scripts/verify-mongodb-image-pins.sh`
checks the pins.

## Self-review and PR review

Follow the shared [Self-review and PR review](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#self-review-and-pr-review) rules and the [PR review gate](https://github.com/fintermobilityas/company/blob/main/docs/pull-requests.md#pr-review-gate). `.github/workflows/claude-review.yml` runs the review and `.github/review-instructions.md` sets what it reports; put review rules there, not in a reviewer-specific file. Put repository instructions in this file.

When the user authorizes a merge (for example of the youpark.no version-bump
PR), follow [Review and merge gates](https://github.com/fintermobilityas/company/blob/main/docs/pull-requests.md#review-and-merge-gates).

## Pre-flight checks

For publishing through the workflow, only `gh auth status` applies. The rest
is for the manual `pwsh ./publish.ps1` fallback.

- `docker info`: daemon running.
- `docker login ghcr.io`: check `~/.docker/config.json` has `ghcr.io`.
- `gh auth status`: need `repo`.
- `which pwsh`: needed for `publish.ps1`.

## Gotchas

- `publish.ps1` hardcodes `$buildPath = "image"`. Don't add or rename build
  directories expecting `publish.ps1` to find them.
- This repository has none of the upstream docker-library files: no
  templates, no `versions.json`, no other version folders, and no "GitHub CI"
  or "Verify Templating" workflow. "Publish image" builds and checks the one
  image that it ships. Do not merge `docker-library/mongo` into `main`.
- `mongodb-enterprise-cryptd` resolves to the highest version in the chosen
  apt channel, which can be higher than the other packages (e.g. `9.0.0~latest`
  while the rest are `8.3.0~latest`). That's how MongoDB publishes it;
  nothing to fix.

## Worktrees and cleanup

Follow [Task cleanup](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#task-cleanup).
Put task worktrees in `../mongo-wt/<task>`. The build makes only Docker images
and writes no build folder in the tree: the local images that the task built
(for example `mongo-enterprise:<version>`) and their build cache are the
output to remove.
