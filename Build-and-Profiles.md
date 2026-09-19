# Build and Profiles

*Versions below are those of the working tree; the reactor `README.md` carries the authoritative, dated survey.*

## Jakarta EE alignment

Every specification API in this build comes from a single **Jakarta EE platform umbrella BOM**,
`jakarta.platform:jakarta.jakartaee-bom`, imported in the root `pom.xml` `<dependencyManagement>`. Only the
implementations carry their own versions, and each is kept on a series certified for that platform generation.

**Jakarta EE 11 is the only supported generation.** Its platform values live in the root `<properties>` —
`version.jakarta.jakartaee-bom` (`11.0.0`), `persistence.version` (`3.2`), `persistence.schemaLocation` —
deliberately *not* in a profile, so no profile combination can move the platform out from under the implementations.

| Spec | Version from the EE 11 BOM | Implementation | In this build |
| --- | --- | --- | --- |
| Jakarta Persistence 3.2 | `jakarta.persistence-api` 3.2.0 | Hibernate ORM (`hibernate-core`) | 7.4.9.Final |
| Jakarta Persistence 3.2 | `jakarta.persistence-api` 3.2.0 | EclipseLink (`org.eclipse.persistence.jpa`) | 5.0.1 |
| Jakarta Validation 3.1 | `jakarta.validation-api` 3.1.1 | Hibernate Validator | 9.1.3.Final |
| Jakarta Expression Language 6.0 | `jakarta.el-api` 6.0.1 | Expressly (required by Hibernate Validator) | 6.0.0 |
| Jakarta CDI 4.1 | `jakarta.enterprise.cdi-api` 4.1.0 | Weld, via `weld-junit5` | weld-junit5 5.0.3.Final → weld-se-core 6.0.3.Final |

**Jakarta EE 10 support was removed.** It had only ever been half-wired: the platform profile switched the BOM, but
EclipseLink was the only implementation with a matching profile, and `-P_jakarta-ee-10.0.0` on its own resolved no
persistence provider at all. Do not reintroduce a platform profile.

**Jakarta EE 12 is not adoptable yet.** No `jakarta.jakartaee-bom` 12.x exists on Maven Central; the relevant APIs
and implementations are milestone/pre-release only. Moving would mean moving the umbrella BOM *and all*
implementations at once.

## The profile axes

The platform is fixed, so the profiles only choose implementations. They form independent axes:

| Axis | Profile | Implementation |
| --- | --- | --- |
| provider (`__`) | `__hibernate-orm-7.4-jakarta-ee-11` | Hibernate ORM 7.4.9.Final — **active by default** |
| provider (`__`) | `__hibernate-orm-7.2-jakarta-ee-11` | Hibernate ORM 7.2.25.Final (limited-support series) |
| provider (`__`) | `__eclipselink-5.0-jakarta-ee-11` | EclipseLink 5.0.1 |
| validator (`___`) | `___hibernate-validator-9.1-jakarta-ee-11` | Hibernate Validator 9.1.3.Final — active by default |
| validator (`___`) | `___hibernate-validator-9.0-jakarta-ee-11` | Hibernate Validator 9.0.1.Final (limited-support series) |
| CDI (`___`) | `___weld-6-jakarta-ee-11` | `weld-junit5` 5.0.3.Final — active by default |

3 × 2 = **six supported combinations**, all against the same Jakarta EE 11 platform.

### Name every axis you use

The defaults are `activeByDefault`, and **Maven deactivates all `activeByDefault` profiles as soon as any profile is
named on the command line**. So `-P___hibernate-validator-9.0-jakarta-ee-11` on its own resolves *no persistence
provider at all*. Version properties survive — the root `<properties>` repeat the default profiles' values — but the
provider *dependency* comes only from a provider profile.

```shell
# right
./mvnw -P__eclipselink-5.0-jakarta-ee-11,___hibernate-validator-9.1-jakarta-ee-11,___weld-6-jakarta-ee-11 test

# wrong — no provider on the classpath
./mvnw -P___hibernate-validator-9.0-jakarta-ee-11 test
```

### Running every combination

```shell
./_mvn_jakarta_ee_11.sh test
./_mvn_jakarta_ee_11.sh -q enforcer:enforce -Drules=dependencyConvergence
```

The script runs the given Maven build once per combination, naming a profile from each axis, and reports which
combinations failed.

## The provider is never hard-coded

`persistence-unit.provider` and `metamodel.generator.groupId`/`artifactId`/`version` default to Hibernate in
`<properties>` and are overridden by the `__eclipselink-5.0-jakarta-ee-11` profile; `persistence.xml` and the
annotation-processor path read them. **Change the profile, not the literal provider class.**

One naming trap: `version.org.jboss.weld` holds the **weld-junit5 (weld-testing)** version, not the Weld version —
weld-junit5 5.0.x is the Weld 6 / CDI 4.1 line, which is why `___weld-6-jakarta-ee-11` sets a `5.0.x` value. Verify a
resolved version with `dependency:tree` or `help:evaluate` rather than reading the profile id.

Hibernate Validator and Expressly move together: validator 8 ↔ expressly 5, validator 9 ↔ expressly 6. Never bump one
without the other.

## Dependency convergence

Convergence is treated as a build defect, not a warning: a multi-module build that lets the same artifact resolve to
different versions on different classpaths produces failures that only show up at runtime.

**Detecting**

```shell
./mvnw -q dependency:tree -Dverbose                        # look for "(version managed from …)" / "omitted for conflict with …"
./mvnw enforcer:enforce -Drules=dependencyConvergence      # fails the build, printing every violation and its paths
```

Run it against the whole reactor, from the root — a version conflict is a property of the aggregated graph — and
across all six combinations, not just the defaults.

**Resolving**

1. Never pin a `jakarta.*` API artifact to an explicit version. Let the umbrella BOM decide, and change the platform
   version in one place.
2. When a provider drags in a `jakarta.*` API newer or older than the umbrella BOM, align the *provider* version with
   the platform generation — do not override the API version.
3. Otherwise pin it in the root `pom.xml` `<dependencyManagement>` (with a `version.*` property); child modules
   declare `groupId`/`artifactId` and scope only.
4. Use `<exclusions>` only when a dependency genuinely must not be on the classpath — not to make a version conflict
   disappear.
5. If a conflict cannot be resolved without a behavioural change, stop and report it rather than choosing a version
   unilaterally.

## Java versions

| | |
| --- | --- |
| `maven.compiler.release` (main) | `21` — artifacts stay usable on 21 |
| `maven.compiler.testRelease` | `25` |
| Build JDK | `25` — a JDK 21 `javac` cannot do `--release 25` |
| `.java-version` | `25` |

Keep `.java-version`, the CI `setup-java` step, and the enforcer's `requireJavaVersion` bound in step with each other.

## Continuous integration

`.github/workflows/maven.yml`, on push and pull request against `develop`, `main` and `sketch`:

| Job | What it runs |
| --- | --- |
| `build` | `mvn -B verify` plus the SonarCloud scanner, on Temurin 25; also submits the dependency graph |
| `eclipselink` | `mvn -B test -P__eclipselink-5.0-jakarta-ee-11,___hibernate-validator-9.1-jakarta-ee-11,___weld-6-jakarta-ee-11` |

The second job exists because the first runs only the `activeByDefault` profiles — i.e. Hibernate — and both
providers have to stay buildable.

## Test persistence units

The test source sets carry their own `META-INF/persistence.xml`, against in-memory **H2**, with
`${persistence-unit.provider}`, `${persistence.version}` and `${persistence.schemaLocation}` filtered in from the
active profile. Notable settings:

* classes are **listed explicitly** with `<exclude-unlisted-classes>true</exclude-unlisted-classes>` — discovery of
  unlisted classes is provider-specific in Java SE. EclipseLink also resolves a `@Convert` converter against the
  unit's listed classes, so converters are listed too.
* `database_to_upper=false;MODE=LEGACY` on the H2 URL, so declared column names stay verbatim and can be asserted.
* `shared-cache-mode` `NONE`.
* `validation-mode` `CALLBACK`, so the constraints on mapped attributes are actually evaluated.

## Aggregated coverage

`coverage-report-aggregated` is a build-only module that merges every module's JaCoCo execution data into one report.
It is not an artifact anyone depends on.
