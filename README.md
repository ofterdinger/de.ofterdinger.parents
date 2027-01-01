# de.ofterdinger.parents

A collection of Maven artifacts that can be used as parent in a pom.xml.

## Project structure

All artifacts use `pom` packaging and share the same release version:

| File | Maven coordinates | Purpose |
| --- | --- | --- |
| `pom.xml` | `de.ofterdinger.parents:parent` | Shared plugin versions and release configuration |
| `build/pom.xml` | `de.ofterdinger.parents:build` | Default build-plugin configurations |
| `tycho-build/pom.xml` | `de.ofterdinger.parents:tycho-build` | Eclipse/Tycho build configuration |

## Release to Maven Central

The release process uses the Maven Release Plugin and Sonatype's native
`central-publishing-maven-plugin` (version `0.12.0`):

**Prepare and tag → upload a signed bundle directly to Central Portal → publish.**

The publishing extension is enabled only by the `release` profile, which
`release:perform` activates automatically. Normal builds and snapshot deployment
continue to use Maven's default lifecycle. The extension is inherited by the
reactor modules so the bundle includes all three POMs; consumers of these parent
POMs opt in by activating `release`.

The examples below release `0.1.8` from `0.1.8-SNAPSHOT` and start the next
development iteration at `0.1.9-SNAPSHOT`. Adjust these versions and the tag for
subsequent releases. Never reuse a version already published to Maven Central.

### 1. Prerequisites

- Maven **3.10.3 or newer** and JDK **21 or newer**, as required by the root POM.
- Git credentials that can clone and push over HTTPS to
  `ofterdinger/de.ofterdinger.parents`.
- GPG with an available, valid private signing key and its public key published
  to a supported keyserver.
- A Central Portal account authorized to publish under the registered namespace.
  Confirm that the account can publish `de.ofterdinger.parents` under its
  namespace at <https://central.sonatype.com/publishing/namespaces>.
- A clean, up-to-date `main` branch with all intended release changes committed.

Check the tools:

```bash
mvn -version
git --version
gpg --version
```

### 2. Configure Central Portal credentials

Generate a user token at <https://central.sonatype.com/usertoken>. Use the
generated **token username and token password**, not your account login password
or a legacy OSSRH token.

Make these credentials available securely as the environment variables
`MAVEN_USERNAME` and `MAVEN_PASSWORD`. Do not commit credentials or put their
literal values in shell history.

Merge the following server entry into `~/.m2/settings.xml`, preserving any
existing settings:

```xml
<settings>
  <servers>
    <server>
      <id>central</id>
      <username>${env.MAVEN_USERNAME}</username>
      <password>${env.MAVEN_PASSWORD}</password>
      <repositoryOrigins>
        <repositoryOrigin>https://central.sonatype.com</repositoryOrigin>
      </repositoryOrigins>
    </server>
  </servers>
</settings>
```

The server ID `central` matches the publishing plugin's `publishingServerId` and
the snapshot repository ID in `distributionManagement`. If migrating an existing
setup, replace the old `ossrh` server ID with `central`.

The explicit `repositoryOrigins` binding is required with this setup on Maven
3.10+. Without it, Maven binds the ID `central` to its built-in download
repository at `https://repo.maven.apache.org` and withholds credentials from the
snapshot deployment endpoint, resulting in HTTP `401`. Do not disable Maven's
credential-origin checks to work around this.

- Release publishing: the native plugin uses `https://central.sonatype.com` as
  its default Portal base URL and uploads a deployment bundle through the Portal
  API. No release repository URL is needed in `distributionManagement`.
- Snapshot deployment and download:
  `https://central.sonatype.com/repository/maven-snapshots/`

Published releases are downloaded from `https://repo.maven.apache.org/maven2/`,
which Maven uses by default. This is a download repository, **not a deployment
endpoint**; do not use it in `distributionManagement`.

The snapshot dependency and plugin repositories use the same Central Portal
snapshot URL. The `release` profile keeps their resolution disabled so a release
does not consume snapshots. Do not use the retired `oss.sonatype.org` or
`s01.oss.sonatype.org` repository URLs.

For snapshot publishing, first follow the [namespace enablement steps](#snapshot-deployment)
below. Permission to publish releases does not automatically enable snapshots.

### 3. Configure GPG signing

On macOS, install GPG if necessary:

```bash
brew install gnupg
```

Import your existing signing key. If you do not have one, create it locally:

```bash
gpg --full-generate-key
```

For a new key, RSA with 4096 bits is a suitable choice. Enter your name/email,
choose an expiration date, and protect the key with a strong passphrase.

List your private signing keys and their fingerprints:

```bash
gpg --list-secret-keys --keyid-format LONG --fingerprint
export GPG_TTY=$(tty)
```

The fingerprint is the long hexadecimal string directly below the `sec` line.
Choose the key associated with your name/email. Replace `YOUR_FINGERPRINT` below
with that actual value, removing any spaces. The fingerprint identifies the key;
it is not the private key itself.

Publish the corresponding public key so Sonatype can validate signatures:

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys YOUR_FINGERPRINT
```

For GitHub Actions, export the private key. On macOS, copy it directly to the
clipboard rather than creating a file in the repository:

```bash
gpg --armor --export-secret-keys YOUR_FINGERPRINT | pbcopy
```

Enter your passphrase if prompted. Paste the complete exported value into the
GitHub Actions secret **`MAVEN_GPG_PRIVATE_KEY`**, including the
`-----BEGIN PGP PRIVATE KEY BLOCK-----` and
`-----END PGP PRIVATE KEY BLOCK-----` lines. Store the key's passphrase separately
as **`MAVEN_GPG_PASSPHRASE`**. See the GitHub setup instructions below for where to
add these secrets.

Clear the clipboard after pasting:

```bash
pbcopy </dev/null
```

Never commit, log, or share the private key. Keep a secure backup of the key and
passphrase. Sonatype only needs the public key; it cannot provide your private
key or recover it from the fingerprint.

Use `gpg-agent` to handle the passphrase rather than passing it on the command
line. If you have multiple signing keys, configure the Maven GPG Plugin to use
the intended key. See [Sonatype's GPG instructions](https://central.sonatype.org/publish/requirements/gpg/).

The `release` profile signs each POM during `verify`. Because all artifacts have
`pom` packaging, Maven Central does not require sources or Javadoc JARs for this
project.

### 4. Validate the release build

Run from the repository root:

```bash
git switch main
git pull --ff-only
git status --short

mvn -B -ntp -Prelease verify
```

Proceed only if the working tree is clean and the signed build succeeds. Do not
use `-Dgpg.skip=true` for a real release. Also confirm that the intended release
version is unpublished and the intended Git tag does not already exist.

### 5. Prepare and tag the release

Optionally rehearse the preparation without committing or pushing:

```bash
mvn -B -ntp release:prepare \
  -DdryRun=true \
  -DreleaseVersion=0.1.8 \
  -DdevelopmentVersion=0.1.9-SNAPSHOT \
  -Dtag=v0.1.8 \
  -DpreparationProfiles=release
```

After a successful rehearsal, remove its generated release metadata before
starting the real preparation:

```bash
mvn -B -ntp release:clean
```

Prepare the actual release:

```bash
mvn -B -ntp release:prepare \
  -DreleaseVersion=0.1.8 \
  -DdevelopmentVersion=0.1.9-SNAPSHOT \
  -Dtag=v0.1.8 \
  -DpreparationProfiles=release
```

This updates all three POMs to `0.1.8`, validates and commits the release, creates
`v0.1.8`, and updates the working branch to `0.1.9-SNAPSHOT`.

**The configured Release Plugin automatically pushes commits and the tag.**
Ensure repository permissions and branch protections allow this operation.

### 6. Upload the tagged release

```bash
mvn -B -ntp release:perform
```

This checks out the release tag into `target/checkout`, activates the configured
`release` profile, signs the POMs, and runs the `deploy` phase. The native
publishing extension collects all three POMs and their signatures, generates
checksums, creates a bundle, and uploads it directly to the Central Portal.

By default the plugin waits for validation, **not publication**. Manual approval
in the Portal is retained. The old compatibility API transfer, `release.http`,
and same-public-IP requirement are no longer needed.

**Do not run `release:clean` between real preparation and performance.**
`release:perform` needs the generated `release.properties` file.

Do not substitute plain `mvn deploy` on `main`: after preparation, that branch
contains the next development version and would deploy a snapshot rather than
the tagged release.

#### Optional automatic publication

To publish automatically after validation and wait until publication completes,
pass the plugin properties to the Maven invocation forked by `release:perform`:

```bash
mvn -B -ntp release:perform \
  -Darguments="-DautoPublish=true -DwaitUntil=published"
```

Use this **instead of** the default `release:perform` command, only when you
intend to skip manual approval.

#### Optional bundle-only check

To create the signed release bundle without uploading or publishing it, run the
following in a **separate checkout of the prepared release tag** (`v0.1.8` in
this example), not on `main`:

```bash
mvn -B -ntp -Prelease -DskipUpload=true deploy
```

Inspect `target/central-publishing/central-bundle.zip` in that checkout. Do not use
`skipPublishing` for this check: it excludes artifacts instead of creating a
bundle. Then run the normal `release:perform` from the original checkout to
upload. Using a separate checkout preserves its release metadata; a successful
`release:perform` cleans that metadata, even when uploads are skipped.

### 7. Publish and verify

1. Open <https://central.sonatype.com/publishing>.
2. Wait for validation and resolve any reported errors.
3. Confirm that the deployment contains all three artifacts at version `0.1.8`.
4. Publish the deployment and wait until its status is `PUBLISHED`.
5. Verify availability in Maven Central, allowing time for propagation. For
   example, the root POM should be available at:
   <https://repo.maven.apache.org/maven2/de/ofterdinger/parents/parent/0.1.8/parent-0.1.8.pom>.

Published versions are immutable. Any later correction requires a new version.
A successful `release:perform` cleans its release metadata automatically. After
successful publication, any remaining local release metadata can be cleaned:

```bash
mvn -B -ntp release:clean
```

### Troubleshooting

- **Signing fails:** check the private key, its validity, `GPG_TTY`, and
  `gpg-agent`. Do not bypass signing to publish a release.
- **Authentication fails with `401`:** check that you are using current Central
  Portal token credentials and that the `settings.xml` server ID is `central`.
  For snapshot deployment on Maven 3.10+, also check that its `repositoryOrigins`
  includes `https://central.sonatype.com`. If credentials are still rejected,
  generate a fresh Portal token and update both the token username and password.
- **Deployment is missing from the Portal:** check the plugin's upload output and
  deployment ID. Ensure the `release` profile is active and neither `skipUpload`
  nor `skipPublishing` is enabled.
- **Build succeeds but artifacts are not published:** the default plugin behavior
  waits for validation only. Publish in the Portal or opt in to automatic
  publication as described above.
- **Preparation or deployment fails:** preserve release metadata and inspect
  which Git and Portal operations completed before retrying. Do not blindly
  recreate an existing tag or restart preparation.
- **Validation fails:** inspect the deployment errors in the Portal. Check that
  all POMs and signatures are present and the public signing key is available.

### GitHub Actions

`.github/workflows/ci.yml` verifies the build. The
`.github/workflows/publish_snapshot.yml` workflow deploys snapshots using
`OSSRH_USERNAME` and `OSSRH_TOKEN` secrets, whose values must be Central Portal
token credentials. These existing secret names are retained; the workflow now
generates a Maven server entry named `central`, explicitly bound to
`https://central.sonatype.com` using setup-java's
`mvn-server-repository-origins` input. It fails before deployment if either secret
is unavailable or empty. Repository secrets are normally unavailable to workflows
triggered by pull requests from forks; use a trusted run such as
`workflow_dispatch` rather than exposing publishing credentials to untrusted code.

The `.github/workflows/release.yml` workflow implements a manually triggered
release from `main`. It prepares and pushes the release tag and next development
version, publishes all three POMs to Maven Central, waits for publication, and
then creates a GitHub Release with generated release notes. Pushing a tag alone
does not trigger publication.

#### One-time release setup

1. Open the **repository's** Settings tab, not your personal account settings.
   Select **Environments → New environment** and create **`maven-central`**.
   You can also open the [repository environment settings](https://github.com/ofterdinger/de.ofterdinger.parents/settings/environments)
   directly. Configure required reviewers and restrict
   deployment branches to **`main`** before running the workflow. The workflow
   names the environment, but does not configure its protection rules for you.
   If Settings is missing, you need repository administrator access. Environment
   availability also depends on the GitHub plan for private repositories.
2. Open the `maven-central` environment and add the following environment secrets:

   | Secret | Value |
   | --- | --- |
   | `OSSRH_USERNAME` | Central Portal token username |
   | `OSSRH_TOKEN` | Central Portal token password |
   | `MAVEN_GPG_PRIVATE_KEY` | ASCII-armored private signing key |
   | `MAVEN_GPG_PASSPHRASE` | Signing key passphrase |
   | `RELEASE_GITHUB_TOKEN` | Token for an approved administrator/bypass identity; needed when the default token cannot push to protected `main` (see below) |

   Alternatively, add repository-level secrets under **Settings → Secrets and
   variables → Actions → New repository secret**. Environment secrets with the
   same names take precedence, so update an existing environment secret rather
   than expecting a repository secret to override it. Repository secrets do not
   replace the environment's approval rules; the workflow still references
   `maven-central`.

   Follow the GPG instructions above to export the private key securely. The
   public key must be available on a supported keyserver, and the Portal token
   owner must have publishing rights for the namespace.
3. Ensure branch and tag rules permit the approved release identity to push.
   The workflow requests `contents: write` and uses the default `GITHUB_TOKEN`
   unless `RELEASE_GITHUB_TOKEN` is configured. Repository rules still apply;
   do not disable protections merely to make a release pass. Where required,
   use an appropriately authorized GitHub App or fine-grained token.

The POM's SCM connections use HTTPS. The workflow configures GitHub CLI as a
global Git credential helper, so both preparation pushes and the fresh checkout
created by `release:perform` authenticate with the same token. Signing uses the
Maven GPG Plugin's Bouncy Castle signer, with the key and passphrase supplied
through environment variables rather than command-line arguments.

#### Protected main: configure the release token

If **Prepare release** fails with an error such as:

```text
GH006: Protected branch update failed for refs/heads/main
2 of 2 required status checks are expected
```

the signing key is not necessarily the problem. Maven creates a new release
commit and pushes it directly to `main`. The required **Build with Java 21** and
**Build with Java 25** checks have not run on that new commit, and the default
`GITHUB_TOKEN` cannot bypass the protection. The signed build inside the release
job does not satisfy those separate status checks.

Where repository policy permits administrators to bypass those checks, create a
token from an account that already has **repository admin access**:

1. Open your personal **Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token**. This is personal account settings,
   unlike the repository settings used to store secrets.
2. Set a token name and an appropriate expiration date.
3. Select **Resource owner: `ofterdinger`**.
4. Under **Repository access**, choose **Only select repositories**, then select
   **`de.ofterdinger.parents`**.
5. Under **Permissions**, expand **Repository permissions**, or use **Add
   permissions** and search for **Contents**. Set **Contents → Read and write**.
   The `Contents` permission is available for fine-grained tokens, not classic
   tokens. You can use this [prefilled token creation link](https://github.com/settings/personal-access-tokens/new?name=Maven%20Release&target_name=ofterdinger&contents=write)
   to select the resource owner and Contents write permission, then verify the
   repository selection and expiration before generating it.
6. Generate the token, obtain organization approval if required, and copy it
   directly into the Actions secret **`RELEASE_GITHUB_TOKEN`** in `maven-central`
   or the repository secrets described above. Do not commit or share the token.
7. Start a new **Release** workflow run after checking that no release tag or
   published version was left by the failed attempt.

The workflow already uses `RELEASE_GITHUB_TOKEN` when provided; no workflow edit
is needed. **Contents: Read and write does not grant admin access or bypass
permission.** The token owner's existing role and the repository's protection
rules determine whether the push is allowed. If administrators are also subject
to the checks, an admin token alone will not fix the failure: use an explicitly
approved release identity/bypass policy or a pull-request-based release process.
Keep the required checks enabled.

#### Run a release from github.com

1. Merge all intended release changes into `main` and wait for CI to pass.
2. Select **Actions → Release → Run workflow** and choose branch **`main`**.
3. Leave both version inputs empty to use Maven's defaults, or enter either one
   to override it:
   - **Release version:** the root POM version with `-SNAPSHOT` removed.
   - **Development version:** the next patch version after the selected release,
     with `-SNAPSHOT` appended.
4. Approve the `maven-central` environment deployment when prompted.
5. Check the workflow logs, the GitHub Release, and Maven Central.

For example, a POM version of `0.1.9-SNAPSHOT` produces release **`0.1.9`**, tag
**`v0.1.9`**, and next development version **`0.1.10-SNAPSHOT`**. If only the release
version is overridden to `0.2.0`, the default next version is `0.2.1-SNAPSHOT`.
The workflow uses Maven Release Plugin's existing version policy and tag format,
then reads the actual tag from `release.properties` for GitHub Release creation;
no custom version-calculation script is needed.

Ensure the selected release version is unused and any explicit development
version is newer and ends in `-SNAPSHOT`. The workflow relies on Maven's standard
release checks and the signed `clean verify` build from `release:prepare`; there
are no custom validation scripts or duplicate verification steps.

Only one release job runs at a time; a new request does not automatically cancel
an active release. This workflow opts in to automatic Portal publication, unlike
the manual CLI process's default approval step. It does not use a separate
compatibility API transfer.

With the default `GITHUB_TOKEN`, release commits and tags generally do not
trigger other push-based workflows. The release workflow verifies the signed
build itself; if downstream workflows are required, configure an approved token
whose events can trigger them.

#### Recover from a failed release

Read the failed step's GitHub Actions logs and inspect Git tags, `main`, and the
Central Portal before retrying. The minimal workflow does not upload diagnostic
artifacts or automatically resume partial releases.

- If preparation never pushed a release commit or tag, resolve the error and
  start a new run after confirming that `main` still has the expected snapshot.
- If the release tag exists, do not blindly repeat preparation. Investigate any
  incomplete Portal deployment. If the version is not published, upload from a
  separate checkout of the release tag using the signed native publishing
  process described above. Do not deploy the next snapshot from `main` instead.
- If Central publication completed but GitHub Release creation failed, create
  the GitHub Release for the existing tag through the UI or GitHub CLI; do not
  republish the Maven artifacts.

Maven Central versions are immutable. Never overwrite a tag or republish an
already published version to recover from a failure.

## Snapshot deployment

Before the first snapshot deployment, enable snapshots for the owning namespace
in the Central Portal:

1. Open <https://central.sonatype.com/publishing/namespaces>.
2. Find the namespace covering `de.ofterdinger.parents` and open its dropdown menu.
3. Select **Enable SNAPSHOTs** and then **Confirm**.
4. Check that the namespace displays the **SNAPSHOTs enabled** badge.

This is a Portal account setting, not something Maven can enable through the POM.
See [Sonatype's namespace enablement instructions](https://central.sonatype.org/publish/publish-portal-snapshots/#enabling-snapshot-releases-for-your-namespace).

With the `central` server credentials configured as above and the project version
ending in `-SNAPSHOT`, deploy from the repository root:

```bash
mvn -B -ntp deploy
```

Without the `release` profile, this project uses the standard Maven Deploy Plugin
to upload all three POMs to
`https://central.sonatype.com/repository/maven-snapshots/`. Sonatype documents this
as a supported snapshot publishing method. The native Central Publishing Plugin
also supports snapshots since version `0.7.0`, but it is intentionally scoped to
the `release` profile here.

Snapshot uploads do not undergo Portal release validation or require a manual
publication step. They are not final releases in Maven Central's download
repository and are cleaned up after a retention period (currently 90 days).

## References

- [Sonatype native Central Publishing Maven Plugin](https://central.sonatype.org/publish/publish-portal-maven/)
- [Central Portal snapshot publishing and download](https://central.sonatype.org/publish/publish-portal-snapshots/)
- [Maven Central publishing requirements](https://central.sonatype.org/publish/requirements/)
- [Maven Release Plugin: prepare](https://maven.apache.org/maven-release/maven-release-plugin/prepare-mojo.html)
- [Maven Release Plugin: perform](https://maven.apache.org/maven-release/maven-release-plugin/perform-mojo.html)
