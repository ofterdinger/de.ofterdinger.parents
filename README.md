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

The release process uses the Maven Release Plugin and Sonatype's OSSRH
compatibility API:

**Prepare and tag → deploy signed POMs → transfer to Central Portal → publish.**

The examples below release `0.1.8` from `0.1.8-SNAPSHOT` and start the next
development iteration at `0.1.9-SNAPSHOT`. Adjust these versions and the tag for
subsequent releases. Never reuse a version already published to Maven Central.

### 1. Prerequisites

- Maven **3.10.3 or newer** and JDK **21 or newer**, as required by the root POM.
- Git and SSH credentials that can clone and push to
  `ofterdinger/de.ofterdinger.parents`.
- GPG with an available, valid private signing key and its public key published
  to a supported keyserver.
- A Central Portal account authorized to publish under the registered namespace.
  `release.http` currently uses `de.ofterdinger`; confirm this matches the
  namespace shown in the Portal.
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
      <id>ossrh</id>
      <username>${env.MAVEN_USERNAME}</username>
      <password>${env.MAVEN_PASSWORD}</password>
    </server>
  </servers>
</settings>
```

The server ID `ossrh` must match the repository IDs in the root POM's
`distributionManagement`. These endpoints are documented by Sonatype for the
Maven Deploy Plugin:

- Release deployment via the OSSRH compatibility API:
  `https://ossrh-staging-api.central.sonatype.com/service/local/staging/deploy/maven2/`
- Snapshot deployment and download:
  `https://central.sonatype.com/repository/maven-snapshots/`

Published releases are downloaded from `https://repo.maven.apache.org/maven2/`,
which Maven uses by default. This is a download repository, **not a deployment
endpoint**; do not use it in `distributionManagement`.

The snapshot dependency and plugin repositories use the same Central Portal
snapshot URL. The `release` profile keeps their resolution disabled so a release
does not consume snapshots. Do not use the retired `oss.sonatype.org` or
`s01.oss.sonatype.org` repository URLs.

For snapshot publishing, enable SNAPSHOTs for your namespace at
<https://central.sonatype.com/publishing/namespaces> first.

### 3. Configure GPG signing

On macOS, install GPG if necessary:

```bash
brew install gnupg
```

Import your existing signing key, or create one if you do not have one. Check
that the intended private key is available:

```bash
gpg --list-secret-keys --keyid-format LONG
export GPG_TTY=$(tty)
```

Publish the public key, replacing `YOUR_KEY_ID` with your signing key ID:

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys YOUR_KEY_ID
```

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

### 6. Deploy the tagged release

```bash
mvn -B -ntp release:perform
```

This checks out the release tag into `target/checkout`, activates the configured
`release` profile, signs the POMs, and deploys them to Sonatype's compatibility
staging endpoint.

**Do not run `release:clean` between real preparation and performance.**
`release:perform` needs the generated `release.properties` file.

Do not substitute plain `mvn deploy` on `main`: after preparation, that branch
contains the next development version and would deploy a snapshot rather than
the tagged release.

### 7. Transfer the deployment to the Central Portal

A successful `release:perform` stages the files but does **not** publish them to
Maven Central. Transfer the complete deployment using the request in
`release.http`, or run:

```bash
TOKEN=$(printf '%s:%s' "$MAVEN_USERNAME" "$MAVEN_PASSWORD" \
  | base64 | tr -d '\n')

curl --fail-with-body --request POST \
  --header "Authorization: Bearer $TOKEN" \
  "https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/de.ofterdinger"

unset TOKEN
```

- Confirm that `de.ofterdinger` is the exact registered namespace.
- The bearer token is Base64-encoded **`tokenUsername:tokenPassword`**, not just
  the token password. For `release.http`, the `.env` variable `TOKEN` must contain
  this encoded value. Treat it as a secret; Base64 is not encryption.
- Run the transfer from the **same public IP** used for deployment, preferably
  immediately afterward on the same machine or CI runner. Avoid changing VPNs
  or networks between these steps.

The request defaults to `user_managed`, which requires publication in the
Portal. Adding `?publishing_type=automatic` requests automatic publication after
successful validation; use that only if you intend to skip manual approval.

### 8. Publish and verify

1. Open <https://central.sonatype.com/publishing>.
2. Wait for validation and resolve any reported errors.
3. Confirm that the deployment contains all three artifacts at version `0.1.8`.
4. Publish the deployment and wait until its status is `PUBLISHED`.
5. Verify availability in Maven Central, allowing time for propagation. For
   example, the root POM should be available at:
   <https://repo.maven.apache.org/maven2/de/ofterdinger/parents/parent/0.1.8/parent-0.1.8.pom>.

Published versions are immutable. Any later correction requires a new version.
After successful publication, clean the local release metadata:

```bash
mvn -B -ntp release:clean
```

### Troubleshooting

- **Signing fails:** check the private key, its validity, `GPG_TTY`, and
  `gpg-agent`. Do not bypass signing to publish a release.
- **Authentication fails with `401`:** check that you are using current Central
  Portal token credentials, not legacy OSSRH credentials.
- **Deployment is missing from the Portal:** check the transfer step and public
  IP. If the IP changed, use the compatibility API's repository search and
  repository-specific upload endpoints described in the documentation below.
- **Preparation or deployment fails:** preserve release metadata and inspect
  which Git and staging operations completed before retrying. Do not blindly
  recreate an existing tag or restart preparation.
- **An upload is incomplete:** inspect and, if necessary, drop the failed
  compatibility staging repository before retrying. Dropping a Central Portal
  deployment does not also drop its compatibility staging repository.

### GitHub Actions

`.github/workflows/ci.yml` verifies the build. The
`.github/workflows/publish_snapshot.yml` workflow deploys snapshots using
`OSSRH_USERNAME` and `OSSRH_TOKEN` secrets, whose values must be Central Portal
token credentials.

There is currently no release-publishing workflow. Pushing a release tag does
not publish to Maven Central. If automating releases, configure GPG signing and
perform the deployment and Portal transfer on the same runner.

### References

- [Sonatype OSSRH compatibility API](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/)
- [Central Portal snapshot publishing and download](https://central.sonatype.org/publish/publish-portal-snapshots/)
- [Maven Central publishing requirements](https://central.sonatype.org/publish/requirements/)
- [Maven Release Plugin: prepare](https://maven.apache.org/maven-release/maven-release-plugin/prepare-mojo.html)
- [Maven Release Plugin: perform](https://maven.apache.org/maven-release/maven-release-plugin/perform-mojo.html)
