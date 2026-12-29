# Cross-Repo Status Table

This file is the status index for **every repository tracked in this workspace**, covering the
**current state** of items that span ≥ 2 repos. It is a
status snapshot, not a history log — dated incident narratives, commit-hash trails, and closed
audits have been pruned; that detail lives in each repo's own `git log` if it's ever needed again.
What stays here: what's true today, and — where the reasoning isn't obvious from the code — why.

Single-repo open work lives in each repo's own `TODO.md`:

- [`../BitcoinAddressFinder/TODO.md`](../BitcoinAddressFinder/TODO.md)
- [`../java-llama.cpp/TODO.md`](../java-llama.cpp/TODO.md)
- [`../srcmorph/TODO.md`](../srcmorph/TODO.md)
- [`../streambuffer/TODO.md`](../streambuffer/TODO.md)

Recurring per-repo audits (mostly cross-repo by nature but living per-repo today) are documented in [`policies/code-quality-todos.md`](policies/code-quality-todos.md).

Repos — **Java tier** (shared Maven/JUnit toolchain, governed by the guides and policies here):
- **BAF** = `/home/user/BitcoinAddressFinder`
- **jllama** = `/home/user/java-llama.cpp`
- **srcmorph** = `/home/user/srcmorph` (a 3-module reactor: `srcmorph` core + `srcmorph-cli` + `srcmorph-maven-plugin`; formerly `llamacpp-ai-index-maven-plugin`)
- **sb** = `/home/user/streambuffer`

> **Scope note:** the **parity table** below compares Maven, PIT, SpotBugs and release plumbing, so
> it applies to the **Java tier only** (BAF, jllama, srcmorph, sb) — a C/C++ repo has no rows there,
> and a blank is a non-applicability rather than a gap. The **do-not-bump registry** under
> "Dependency / plugin freshness" additionally covers **BroomCabinet** pins, because a cross-repo
> dependency audit needs one reference for every deliberate pin regardless of which repo owns it.

Legend: ✅ done · 🚧 in progress · ❌ open · ➖ N/A · 📌 standing policy

**Badge resources:** [inttter/md-badges](https://github.com/inttter/md-badges?tab=readme-ov-file) — searchable index of badge syntax for shields.io, Simple Icons, and more (used across all four repo READMEs).

---

## In parity across all 4 repos

| Dimension | Status |
|---|---|
| Maven dependency submission JDK | 2026-10-24: GitHub's generated `dynamic/dependency-graph/auto-submission` still installs JDK 21 even after `.java-version` becomes 25 (observed on jllama commit 45fafcbf). The four coordinated branches add `.github/workflows/dependency-submission.yml` (since 2026-10-25 a caller of the reusable `java-maven-dependency-submission.yml` of bernardladenthin/actions), using the shared build JDK, pinned submission action, contents:write only for submission, and triggers limited to pushes to `main` and manual dispatches (no PR events; a Dependabot branch's push gets a read-only token and would only fail). The `report` jobs no longer submit a second graph and run with `contents: read`. Disable the GitHub-managed automatic variant in Settings → Advanced Security → Dependency graph → Automatic dependency submission after adopting this workflow; this setting is outside Git and inaccessible to the current integration (403). No compiler targets change. |
| Build JDK and artifact floors | 2026-10-24, coordinated `refactor/shared-release-checks` branches: `.java-version` is 25 in all four Maven repos. Production/test release settings remain unchanged: jllama core, Kotlin, srcmorph and streambuffer Java 8; LangChain4j 17; agent and BAF 21; FFM 22; existing test release 21 retained where configured. Redundant JDK 25 + 21 installation pairs removed, FFM's below-22 local fallback retained. Native smoke adds a real Java-8 runtime round on Linux x86-64. 2026-10-25: BAF's fat-jar smoke runs a second round on Java 21, the jar's release, since nothing else runs on that floor any more; jllama's `windows-aarch64` smoke row uses Microsoft's JDK 25, because Temurin publishes no JDK 25 for Windows on arm64 (Adoptium API: 21 is the newest there). JPF still runs on its required JDK 11 and OpenJML keeps its bundled JDK; ordinary streambuffer production compilation uses 25. Local JDK-25 builds passed for core/Kotlin/LangChain4j/FFM, BAF and streambuffer. The rebuilt core loaded natives on Java 8.0_504; all 148 core classes are major 52. Srcmorph still awaits the intentionally pinned llama 6.0.0 release. |
| Signed publication preflight | 2026-10-24: common finalization composite (since 2026-10-25 `java/finalize-publication` of bernardladenthin/actions); readiness only after successful handoff upload; independent Central, GitHub and attestation consumer jobs in all four repos. Preparation needs no OIDC/attestation write permission. Coordinated `refactor/shared-release-checks` branches: all four Maven repos prepare locally with Central `skipUpload=true`, verify signatures and exact Central/GitHub membership, freeze a checksummed Actions handoff, then run independent Central/GitHub consumers. BAF and srcmorph preserve signed Maven outputs before fat-jar rebuilds. jllama includes the standalone agent and local Android staging. Central Portal upload returns on acceptance without validation polling. Shared code and tests live in bernardladenthin/actions; `java/check-publication` checks the consumer jobs' wiring. 2026-10-25 additions: the version is checked against the tag after the build and test jobs and before anything is staged (`java/check-release-ref` in `check-snapshot`/`check-tag`), and again in the gate; unknown files in a Central staging directory fail instead of being dropped; Gradle's timestamped snapshot names are mapped back to `-SNAPSHOT` (jllama's AARs); Central signatures pair by name; names GitHub would rename are refused; Central snapshot transfers are serialized and skip a superseded commit. See [publication-preflight.md](policies/publication-preflight.md) and docs/publication.md of bernardladenthin/actions. |
| Artifact timeouts | 2026-11-09: every `upload-artifact` / `download-artifact` step of the four times out after the repository variable `ARTIFACT_TIMEOUT_MINUTES`, else 20 minutes, held by `common/check-artifact-timeouts` (actions v1.2.0) in `repository-checks` ([`policies/ci-artifact-timeouts.md`](policies/ci-artifact-timeouts.md)); jllama #609, BAF #416, srcmorph #280, sb #206. The variable is optional; it is set per repository (Settings, Secrets and variables, Actions, Variables). |
| Dependabot schedule | 2026-11-09: every `.github/dependabot.yml` of the seven repositories (the four Java ones, BroomCabinet, workspace, the profile repository) runs weekly on Saturday and groups its updates: the Java template of bernardladenthin/actions v1.2.1 and the profile and workspace files bundle minor and patch updates per ecosystem (a major update stays a pull request of its own), BroomCabinet groups each ecosystem with its majors. The rule lives once, in `common/check-dependabot` (actions v1.2.1): `repository-checks` of the four Java repositories and a `dependabot-check.yml` workflow in the other three (it runs when the file changes) fail an entry without the schedule or a group. 2026-12-23: jllama carries a file of its own (excluded from its templates), which also covers its standalone Maven projects, the Gradle builds and the composite actions. A shared file is not possible: Dependabot reads each repository's own. |
| Dependabot pull requests | 2026-11-09: `publish.yml` does not run for a pull request Dependabot opens or rebases: `startgate`, which every job needs, carries `if: github.event_name != 'pull_request' \|\| github.actor != 'dependabot[bot]'`. Such a run got none of the repository's secrets (jllama: no Depot cache, every native jar built cold), and Dependabot rebases each of its pull requests on every change of `main`. The merge to `main` runs the pipeline; a push of a person to the branch, or a dispatch on it, runs it too. Same pull requests as the row above. The other workflows still run on them (CodeQL, OSV-Scanner, REUSE, dependency submission, SonarQube, streambuffer's formal verification). |
| Error Prone `-Xep:<Name>:ERROR` promotions | Identical 13-pattern set in all 4 poms |
| NullAway `-XepOpt` options | Identical 6 standard options (`CheckOptionalEmptiness`, `AcknowledgeRestrictiveAnnotations`, `AcknowledgeAndroidRecent`, `AssertsEnabled`, `OnlyNullMarked`, strict JSpecify). Plugin additionally has `ExcludedFieldAnnotations=…@Parameter,@Component` — correct repo-local exception for Mojo POJOs. |
| Tool versions | Identical across all 4 (re-derived 2026-12-23 from every pom of the four sweep branches `claude/nifty-pasteur-jbw9pf`, i.e. `main` plus that day's bumps; not copied forward): Checker 4.5.0, fb-contrib 7.7.4, findsecbugs 1.14.0, spotbugs-maven-plugin 4.10.5.0, spotless 3.12.0, palantir 2.103.0, errorprone 2.54.0, nullaway 0.14.4, surefire 3.7.0, jacoco 0.8.16, archunit 1.5.1, junit-jupiter 6.1.3, hamcrest 3.0, pitest-maven 1.31.1 (pitest-junit5-plugin 1.2.3). **All latest stable** on that day (checked against Maven Central's metadata on 2026-12-23) — this row is the **canonical cross-repo tool-version matrix** (policy files point here rather than re-pinning). See "Dependency / plugin freshness" below for how this is kept current. **This row has now gone stale twice, the same way both times, and the note added after the first occurrence did not prevent the second — so treat the numbers here as evidence only when the audit date above is recent.** 2026-08-29: spotless 3.10.0, palantir 2.96.0, pitest-maven 1.25.9 and nullaway 0.13.8 were behind while the row claimed "all latest stable". 2026-09-05: Checker 4.2.2, spotbugs 4.10.4.0, spotless 3.10.1, nullaway 0.14.0 and surefire 3.5.6 were behind, again under the same claim. 2026-09-20: palantir 2.97.0 was behind (→ 2.98.0), a third time under the same claim. 2026-09-27: spotless 3.10.2, palantir 2.98.0, nullaway 0.14.1 and archunit 1.5.0 were behind — a fourth time; NullAway and palantir are exactly the two the versions plugin cannot see (annotation-processor path and a formatter version inside a plugin `<configuration>`), so only the direct `maven-metadata.xml` probe caught them. Every time the *identity* half held (all four repos really did carry the same values) and only the recorded numbers lagged. The mechanism is the same each time: a per-repo Dependabot bump lands in one repo, the other three are brought back in step by a follow-up commit, and nothing in that sequence touches this file. **What would actually fix it is a check that derives this row from the poms rather than a reminder to update it by hand** — the *identity* half exists now: every repository's `repository-checks` job runs `java/check-maven-versions`, which compares each `groupId:artifactId` the POMs use (incl. NullAway's processor path and the Spotless palantir version) with the siblings' default branches and warns per difference. Whether the shared value is the *latest* is still a manual question — re-derive before citing (the loop under "Dependency / plugin freshness" does it in one command). 2026-10-01: palantir 2.99.0 was behind (→ 2.100.0) — the formatter version again, the one Dependabot cannot see. 2026-10-06: palantir 2.100.0 was behind again (→ 2.102.0), and Checker 4.2.3 (→ 4.3.0) — the latter the usual one-repo-ahead shape: Dependabot had bumped streambuffer alone. Every value above was additionally cross-checked against Maven Central's own `maven-metadata.xml` on 2026-10-06 and is the latest **stable** release of its artifact. 2026-10-12: spotbugs-maven-plugin 4.10.4.1 was behind (→ 4.10.5.0 in all 4, the first SpotBugs that reads JSpecify -- it reported `NP_METHOD_PARAMETER_TIGHTENS_ANNOTATION` on every Lombok-generated `equals` under `@NullMarked`, 27 classes in java-llama.cpp and in BAF, answered in the shared `lombok.config` rather than with a suppression, see [`policies/lombok-config.md`](policies/lombok-config.md)); every value re-checked against Maven Central's `maven-metadata.xml` the same day. 2026-10-20: pitest-maven 1.30.0 was behind in BAF alone (→ 1.30.1, which Dependabot had already brought to the other three -- the one-repo-behind shape this time), while the row still said 1.30.0 for all four; every other value re-checked against `maven-metadata.xml` and still the latest stable. 2026-10-28: errorprone was 2.51.0 in all four while the row said 2.50.0 (Dependabot had moved all four, nothing moved the row), and streambuffer one repo ahead on nullaway and surefire again. 2026-11-09: the identity half broke this time, the day Dependabot's weekly pull requests were merged: Checker 4.4.0 in BAF and srcmorph but 4.3.1 in jllama and sb, pitest-maven 1.30.2 in jllama and srcmorph but 1.30.1 in BAF and sb, errorprone 2.52.0 and spotless 3.11.0 everywhere but sb (`check-maven-versions` warns about exactly this, one pull request at a time); the row still said 4.3.1 / 1.30.1 / 2.51.0 / 3.10.4 for all four. 2026-11-22: the row still said 2026-11-09's values -- the re-checks of 11-14 and 11-16 had moved none of them, and nothing moved the row when Dependabot brought errorprone 2.53.0 and nullaway 0.14.4 on 2026-11-21/22; errorprone came to three of the four (BAF's pull request carried nullaway alone), and spotless 3.12.0 was behind in all four. 2026-12-23: the row still said 2026-11-22's values, while Dependabot had moved Checker 4.5.0, errorprone 2.54.0, surefire 3.7.0 and pitest-maven 1.31.0 in the four reactors; pitest-maven 1.31.1 was behind in all four. The identity half failed inside one repository: java-llama.cpp's standalone `llama-atmosphere-agent` and `examples/server` poms, which Dependabot (`directory: "/"`) does not read, still had surefire 3.6.1 and exec-maven-plugin 3.7.0. |
| Release hygiene (CHANGELOG footer + version sites) | Audited 2026-08-29 while preparing java-llama.cpp 5.1.0 and BAF 1.8.0. **jllama ✅ / streambuffer ✅** — released headings, footer compare-links and `v*` tags are the same set in both. **BAF ➖ → fixed**: `v1.7.0` shipped with no `[1.7.0]` compare-link at all and `[Unreleased]` still pointing at `v1.6.1`; both repaired in the 1.8.0 prep. **srcmorph ➖ → fixed**: `v1.1.0` was tagged and released with **no CHANGELOG section and no link** — the chain jumped `1.0.2 → 1.1.1`, so a shipped version was undocumented. Repaired in the 1.2.0 prep (`ff68cfc`): the section was reconstructed, the compare-link added, and `[1.1.1]` re-pointed to compare from `v1.1.0`. Re-verified 2026-08-31 on srcmorph `main` — release headings and footer links are now the same set (`1.0.0`…`1.2.0`), with `[Unreleased]` kept as the anchor for the next cycle. The footer is the most-missed step because nothing builds or renders it — the mechanical headings/links/tags check and the per-repo table of version sites now live in [`workflows/release-process.md`](workflows/release-process.md) under "What actually gets missed". Related: BAF enforces its 24 launcher-script jar names with `ExampleRunScriptJarVersionTest` (a pom bump reds the build until they follow) and srcmorph is structurally immune via a glob — a repo that hardcodes jar names with neither guard is the gap to close. |
| `dependencyConvergence` pinning convention | All 4 Maven repos (+ srcmorph's 3 reactor modules) enable maven-enforcer's `<dependencyConvergence/>`. Convention, the `excludedScopes=[test,provided]` default gotcha, and merge-discipline guidance are in [`policies/dependency-convergence-pinning.md`](policies/dependency-convergence-pinning.md). |
| Maven Enforcer `bannedDependencies` | Identical 7-entry list |
| `<parameters>true</parameters>` javac arg | All 4 ✅ |
| PIT `<mutationThreshold>100</mutationThreshold>` | All 4 wired at a 100% gate: **sb** whole-package · **jllama** an explicit class list (`value.*`/`exception.*`/`args.*`/`json.*` parsers) — **not fully hermetic, see "Deliberate non-parity"** · **srcmorph** an explicit class list in **all three** reactor modules (core + `srcmorph-cli` + `srcmorph-maven-plugin`, gated reactor-wide since 2026-08-31) · **BAF** an explicit class list. Scope grows incrementally toward whole-package per repo (the sb model is the end state — see "Standing goals" below). Exact mutation counts drift with the code; treat any number as a snapshot, never a contract — the 100% gate is the contract. Canonical command + invocation rule live in [`policies/pit-mutation-testing.md`](policies/pit-mutation-testing.md). |
| Checker Framework as 2nd nullness pass | All 4 ✅ |
| JPMS `module-info.java` present | All 4 ✅. The module-mode-javadoc trap this creates (and how each repo avoids or resolved it) is documented once in [`policies/jpms-module-descriptor.md`](policies/jpms-module-descriptor.md) — read that before touching javadoc binding/phase order or raising a Java-8 repo's javadoc `<source>` to ≥ 9. |
| ArchUnit standard set (`noSystemExit` / `noNewRandom` / `Thread.sleep` / sun-com.sun-jdk.internal bans / public-fields-final / `noTestFrameworksInProduction` / `noPackageCycles`) | All 4 ✅ |
| `javac -Werror` + `-Xlint:all,-serial,-options,-classfile,-processing` | All 4 ✅ |
| Full `layeredArchitecture()` + per-module banned-imports | BAF/jllama/srcmorph ✅ (flat root package split into layered packages, strict rule enforced per repo — see each repo's own `TODO.md` "Done"); sb ➖ (single package) |
| GPG signing-key preflight (gpg + Gradle/BouncyCastle) | All 4 wired in `publish.yml` through the `common/verify-gpg-key` and `java/verify-signing-key-gradle` actions of bernardladenthin/actions: two jobs (no `needs:`, so they start with the run, `environment: maven-central`) reproduce what `maven-gpg-plugin` and Gradle's `signing` plugin do at deploy/publish time, so a bad/expired key or wrong passphrase reds in seconds instead of failing the publish stage. Prints only public key metadata. **Since 2026-10-28 (BAF #404, sb #200, srcmorph #250, jllama #588) they run only on a `publish_to_central` dispatch, and both publish jobs need them.** Before, they ran on every trigger: the `maven-central` environment admits only `main` and `v*` tags (deployment branch policy, plus a 15-minute wait timer), so both were red on every `pull_request` run (first seen on BAF run 33866409744, a same-repository Dependabot branch) and on a push to `main` sat out the wait timer for a run that publishes nothing; they were release-gate exemptions for that reason. The Gradle self-test project used by the second job ships with its action. |
| Class-file floor on the built jars (`java/verify-bytecode`) | All 4 wired in `publish.yml` with the `java/verify-bytecode` action of bernardladenthin/actions. `maven.compiler.release` governs only the code *we* compile; a dependency built for a newer Java lands in the jar untouched and surfaces as `UnsupportedClassVersionError` on a consumer's JVM. It has happened twice: **checker-qual 4.x** (Java 11, `@Retention(RUNTIME)`, so any reflection over an annotated element loads it) and **logback-classic 1.4.0+**, whose `LogbackServiceProvider` SLF4J's `ServiceLoader` loads at startup. `max-major` is passed from the workflow so the ceiling lives next to the release it belongs to: **52** in jllama/srcmorph/sb, **65** in BAF (Java 21). Placement is per-repo, on whatever job first has the jars: jllama `package` + the Linux rows of `smoke-natives` (the natives jars, then the smoke set a consumer's classpath resolves to), BAF `smoke-fatjar`, srcmorph `smoke-jar` (since 1.4.0: the user-built `srcmorph.jar` and the plugin jar), sb `smoke-jar` (its deliverable is the plain jar, not a fat jar). `module-info.class` and `META-INF/versions/**` are skipped unconditionally — a classpath JVM never loads either. Exit 2 on an empty scan, so a build that produced no jars cannot read as a pass. |
| Informational steps in the `report` job never gate the release | **All 4 ✅** (srcmorph first; jllama #424, BAF #364, sb #157 merged). Keep in sync; this one is easy to lose and expensive to lose. The rule: a third-party step in `report` that only *reports* (dependency graph, coverage upload) carries `continue-on-error: true`; a step that is a **gate** does not. **Why it is not cosmetic:** the pipelines are deliberately built so the GitHub assets land even when the Central publish fails — `github-snapshot`/`github-release*` run on `(needs.publish-*.result == 'success' \|\| == 'failure')`. That `if:` tolerates **`failure`** but not **`skipped`**, and `report` gates the chain: a failed `report` *skips* `check-snapshot` (its `if:` is a plain event/ref condition with no `always()`/`!cancelled()` escape), which skips `publish-snapshot`, which leaves `publish-snapshot.result == 'skipped'` — matching neither arm, so **`github-snapshot` does not run and the assets are lost**. An unguarded informational action therefore does not merely delay a Central publish; it silently defeats the one guarantee the release path exists to provide. **History — how it drifted:** srcmorph got the guard *in passing* from `ee2ae49` ("ci: report unsigned assets without ever withholding them"), whose actual feature was the unsigned-asset reporting. That feature **was** ported to the other three the same day (jllama `90dd21a`, BAF `2e14f5c`, sb `2ed13ff` — each a clean `68 insertions(+)` change), but the port reproduced the *feature*, not the *commit*, so the unrelated drive-by line never travelled and sat missing for nine days. Closed by jllama #424, BAF #364, sb #157. **What stays bare, on purpose:** `checkout`/`setup-java` (infrastructure, must work) and streambuffer's PIT steps (gates, meant to block). **Verifiable:** the 5-line block — rationale comment + `uses:` + flag — is byte-identical in all four; see the block-level check below, retired since. **Since the `refactor/shared-release-checks` branches** the dependency graph is no longer a step of `report` (it moved to `dependency-submission.yml`, see the row above), so `report` keeps only the coverage uploads, each still with `continue-on-error: true`; and the publication consumers run on the gate's `assets_complete` output rather than on `publish-*.result`. |

### Shared CI — bernardladenthin/actions (the `repository-checks` job)

**Since 2026-10-25 (coordinated `refactor/shared-release-checks` branches, all four Java repos +
workspace) the shared CI code lives once in
[bernardladenthin/actions](https://github.com/bernardladenthin/actions)** instead of as four
byte-identical copies held together by a `.github/shared-files.sha256` manifest per repository:

- **composite actions** for single steps (`common/<action>` language-neutral, `java/<action>` for Maven
  and the JVM): the publication gate and its three consumers, the ref check, the signing-key checks,
  the bytecode gate, the fat-jar smoke, host info and crash logs, and the repository checks below;
- **reusable workflows** for whole jobs (`reuse`, `osv-scanner`, `java-codeql`,
  `java-maven-dependency-submission`, `java-sonarqube`): the files in the repositories only name the
  triggers;
- **templates** for the files every repository has to carry itself (community files, licenses,
  `.editorconfig`, `.gitattributes`, `.java-version`, `.mvn/`, `lombok.config`, Dependabot,
  `scorecard.yml`, the Claude workflows, the callers of the reusable workflows, `CITATION.cff`);
- the **`actionlib`** Python library behind them, stdlib-only, with `common/` and `java/` like the
  actions, so a future ecosystem (Rust, ...) gets a subpackage of its own.

Each repository pins it by commit (`uses: bernardladenthin/actions/<path>@<commit> # v1.x.y`;
Dependabot moves the pin with every release, a tag `v<major>.<minor>.<patch>` there) and configures it
in **`.github/actions-config.json`** -- nothing about a repository is written into the shared code:

| Section | Check (in the `repository-checks` job of `publish.yml`, gating both publish jobs) |
|---|---|
| `templates` | the files the repository carries equal the template sets it names (`exclude`, `relocate` for its own variants); `{{owner}}`/`{{repo}}` and the refs of `uses:` lines may differ |
| `release-gate` | every job gates both publish jobs unless `.github/release-gate-exemptions.txt` names it with a reason |
| `run-scripts` | `bash -n` over every bash `run:` script of the workflows and local actions |
| `maven-versions` | warns where a dependency or plugin differs from a sibling of the `java-maven` family; each repository lists its own POMs, a sibling reads them from its configuration |
| `publication-wiring` | the publication jobs are wired as the actions expect; with it a dry run of `.github/release-assets.json` against the real POMs |

Per repository: jllama relocates `lombok.config` to `llama/` and excludes `sonarqube.yml`,
`.mvn/settings.xml` and `CITATION.cff`; BAF excludes `sonarqube.yml` and `.mvn/jvm.config`;
streambuffer excludes `lombok.config`; srcmorph carries every template. jllama and srcmorph keep their
own build checks in `.github/buildcheck/` (jllama's build on `actionlib`). BAF's `-P assembly` and
srcmorph-cli's `package` run the license collector of the actions repository: `ACTIONS_DIR` in CI
(`common/setup`, the reusable SonarQube workflow), locally a checkout next to the repository
(`../actions`); when neither is there, the collector call says so and where it looked.

**Why a repository now, after copies were chosen before.** The earlier reasons against it were that
every consumer pins a remote action by commit (Scorecard), that it needs a release process, and that
CI would check out a second repository. Every action is pinned by commit anyway and Dependabot keeps
the pins current, so one more costs nothing; the release process is a tag; and a composite action
gets its repository from the runner (`github.action_path`), a reusable workflow checks out its own
commit (`job.workflow_sha`) only where it needs a tool. Against that, every change of the copies was
four pull requests plus four manifest rewrites, and each new repository or language would have been
one more copy. What stays a per-repository decision: the jobs themselves (environment, permissions,
concurrency, `needs`) remain in each `publish.yml` and call the actions, so check names and the release
gate are unchanged; scorecard and the Claude workflows stay plain templates (scorecard-action verifies
the workflow file itself, the Claude action exchanges an app token for the calling workflow). Since
v1.2.7 the jobs of `claude-code-review.yml` and `claude.yml` are the composite actions
`common/claude-review` and `common/claude-assistant`, which run in the calling workflow: model, prompt and
claude-code-action version are set there only.

**Release asset contract.** Per-repository `.github/release-assets.json` declares only the
differences (native CSV, Android publications, BOMs, standalone projects, fat jars); streambuffer
and, since 1.4.0, srcmorph need only `{"schema": 1}`. BAF stages deploy-signed Maven outputs before the
fat-jar rebuild, then collects the staged files plus its fat jar; srcmorph did the same with 15 fat
jars up to 1.3.0, its classifiers read from the same JSON. Snapshot updates serialize upload/tag/notes/pruning, reject older
runs, refuse an incomplete collection before any change and create a first snapshot as a draft until
its upload is complete. An actual dispatch/publish is still required after merge. Interface:
[`policies/release-asset-scripts.md`](policies/release-asset-scripts.md).

**Release Git authentication — same coordinated branch.** All four Java repositories disable
persisted checkout credentials in their asset-upload jobs (API tokens are explicit), and the
publication-wiring check enforces it. The one custom Git push the cross-repo audit found, jllama's
source mirror, was removed on 2026-10-25. Rationale and upstream sources:
[`policies/git-checkout-credentials.md`](policies/git-checkout-credentials.md).

## Deliberate non-parity (NOT drift)

Differences below are intentional design decisions, not gaps to close.

- Plugin's NullAway `ExcludedFieldAnnotations` extension — repo-correct (Mojo POJOs).
- **SLF4J binding: `slf4j-simple` in jllama + srcmorph, logback in BAF, none in sb.** Not drift —
  the split follows the Java floor. Every logback release from 1.4.0 on is Java 11 bytecode, so
  `LogbackServiceProvider` cannot load on the Java 8 artifacts: SLF4J's `ServiceLoader` finds it at
  startup and the JVM throws `UnsupportedClassVersionError` before a line is logged. The Java 8
  logback line (1.3.x) is EOL with unbackported CVEs, so it is not an option either. BAF is Java 21
  and keeps logback; sb has no logger at all. **The shipped binding is a fat-jar concern, not a
  library one** — an application jar (srcmorph's fat jars until 1.3.0, the jar a user builds from
  `examples/build-your-own-jar` since 1.4.0, jllama's until 6.0.0) may choose a binding;
  their published library jars impose nothing, and srcmorph excludes the binding
  `net.ladenthin:llama` brings transitively so the Maven plugin does not end up with two providers
  alongside Maven's own `maven-slf4j-provider`.
- **`checker-qual` scope: `provided` in jllama + srcmorph, `compile` in BAF, `optional` in sb.**
  Same reason. Its annotations are class-file major 55 from 4.0.0 on and `@Retention(RUNTIME)`, so
  anything reflecting over an annotated element (Jackson) loads them. Pinning the *shipped* copy to
  the last Java 8 line (3.55.1) looks like the fix and is not: the Nullness Checker resolves its own
  qualifiers through javac's symbol table — the compile classpath — so a 3.x checker-qual under the
  4.x processor fails every build with `Could not load type:
  org.checkerframework.framework.qual.DoesNotUnrefineReceiver`. Processor and qualifiers must share
  a major version; `provided` keeps the checker's own version where the checker needs it while shipping none of it
  (`jar-with-dependencies` filters on scope, so `<optional>true</optional>` alone would not have).
  BAF is Java 21, so major 55 is simply legal there.
- BAF's lack of module-level `@NullMarked` — per-package `@NullMarked` covers the same scope
  without requiring `requires JSpecify`. sb keeps per-package `@NullMarked` too, by design.
- PIT `targetClasses` scope differs (sb whole-package; the other three an explicit list of
  classes verified at 100%) — each repo gates exactly what's proven to reach 100%, expanded
  incrementally; the only permitted exclusions are genuinely unkillable mutants (equivalent or
  native/model-dependent), each with its rationale recorded where the exclusion lives.
- **jllama's PIT gate is environment-conditional, not fully hermetic.** It reaches 100% only
  with the audio test fixture present; without it, 4 `NO_COVERAGE` mutants remain in
  `value.ContentPart.audioFile(Path)` (the only exerciser, `AudioInputIntegrationTest`,
  self-skips without a committed audio clip). Contrast the sibling `imageFile(Path)`, which is
  hermetic via temp-file unit tests. The other three gates are fully hermetic. See
  [`policies/pit-mutation-testing.md`](policies/pit-mutation-testing.md) §4.
- **BAF's Coveralls/Codecov coverage source is the `test-opencl` (pocl) job, not the ubuntu
  `test` matrix.** BAF-only, since it's the only repo with OpenCL code: the plain ubuntu job has
  no OpenCL ICD, so `@OpenCLTest` classes self-skip there and would show 0% coverage for the
  whole GPU pipeline; `test-opencl` installs pocl so those classes actually execute.
- **Depot/`sccache` shared compiler cache — java-llama.cpp only.** `sccache` caches *compiler*
  output (C/C++/CUDA) and jllama is the only sibling with a native (C++/JNI) build; the three
  pure-Maven siblings already cache Maven deps via `setup-java`'s `cache: maven` instead. The
  `DEPOT_TOKEN` org secret exists in all repos but is inert outside jllama.
- **Multi-artifact native-library merge (`pattern: "*-libraries"` + collision guard) —
  java-llama.cpp only.** jllama is the only sibling whose release JAR is assembled from ~20 native
  build artifacts produced on different runners, so it is the only one that globs artifacts into one
  resource tree. The three pure-Maven siblings each build their single jar in one job and download
  artifacts only by explicit name — nothing to port, and no sibling workflow uses `merge-multiple` or
  a `pattern:` glob at all (verified). The failure mode that made the guard necessary is worth
  knowing cross-repo even though the code isn't: **an artifact name says nothing about which path the
  job wrote**, so a glob merge can drop two artifacts onto one file and yield a byte-level hybrid of
  both. That shipped a macOS `libjllama.dylib` whose ad-hoc signature no longer matched its own
  `__TEXT` pages — macOS SIGKILLed every process that loaded it — through 5.0.6 and several 5.0.7
  snapshots with a fully green pipeline. jllama now downloads the glob unmerged and merges via
  `.github/merge-native-artifacts.sh`, which fails loud on any path claimed by two artifacts. Note
  the check *must* run before the merge: afterwards the collision leaves exactly one (corrupt) file,
  so a "one library per `{OS}/{ARCH}`" assertion on the merged tree cannot detect it. Details in
  jllama's `CLAUDE.md`, "macOS arm64: three build jobs, one shipped dylib".
- **`jar-with-dependencies` (fat/uber JAR) = GitHub-Release asset only, never Central, signed
  `.asc` — BAF only (not sb; jllama dropped its fat jars with the modular natives in 6.0.0: its
  release assets are the Maven artifacts, launched by the smoke sets; srcmorph with 1.4.0: users
  build the runnable jar from `examples/build-your-own-jar`, which `smoke-jar` builds and runs).** Convention + per-repo shapes live in
  [`policies/fat-jar-release-assets.md`](policies/fat-jar-release-assets.md). sb ships no fat
  jar (single-class `Closeable` library, no runnable entry point). Note what does **not** follow
  from that: the *release-asset* rules — the pre-release smoke and the unsigned-asset guard — are
  about the attached artifact, not about the fat-jar shape, and both are landed in sb as well (see
  "Open cross-repo items"). Only the fat jar itself is sb-exempt.
- **Actual Gradle-based *publishing* (the `llama-android` AAR) — java-llama.cpp only.** The
  signing-key preflight harness (`java/verify-signing-key-gradle`) runs in all 4 (kept as a "prepared for Gradle"
  canary), but only jllama has a real Gradle-published artifact today.
- **OPM (fb-contrib `OPM_OVERLY_PERMISSIVE_METHOD`) suppressed project-wide — BAF + jllama.**
  Both repos' package-layout refactors (single root package → layered packages) have landed, so
  the suppression's original justification (single-package code flags everything same-package-
  only as "should be package-private") no longer strictly applies and re-enabling is technically
  unblocked in both. Left suppressed **by choice, not by blocker**: visibility minimisation isn't
  a project goal, and the suppression was silencing refactor-era noise, not a real defect class.

---

## Open cross-repo items

- **`claude-review` is red on every pull request in all four repositories** (found 2026-10-26; last
  green run in java-llama.cpp 2026-10-25 17:30 UTC). The action ends after ~0.3 s with
  `total_cost_usd: 0`, `num_turns: 1` and `"is_error": true` (srcmorph run 40367231230), so Claude
  never answered -- authentication, quota or the action version, not yet found. The
  `tsconfig.json` "directory mismatch" in that log is only the comment of the workflow step, not the
  error. Read `claude-execution-output.json` of a failing run, fix it in
  bernardladenthin/actions, and roll it out.
  **Still red on 2026-10-27** (java-llama.cpp: 30 of 30 runs since 2026-10-25 failed; PR #583, run
  40554119329: `duration_ms` 207, the same `is_error: true`). The action prints nothing more
  ("full output hidden for security"), and `claude-execution-output.json` stays on the runner, so
  the next step is one branch run with `show_full_output: true`. **The one green run is no
  evidence:** streambuffer #199 (Dependabot, claude-code-action 1.0.259 -> 1.0.262) passed only
  because the action skipped itself -- a Dependabot run gets no `ANTHROPIC_API_KEY`, and the
  workflow file differed from `main`. So whether the bump fixes it is still open; checking the API
  key and its credit in the Anthropic console is the owner's half.
  **Still red on 2026-11-22** (java-llama.cpp PR #629, run 45062681792: `duration_ms` 289, the same
  `is_error: true`, `total_cost_usd: 0`, empty `modelUsage`). The workflow asks for `claude-haiku-4-5`,
  which Anthropic still lists as an active model, so a retired model is not the cause; the next step
  is unchanged. Since 2026-12-25 it asks for the successor, through `common/claude-review` of
  bernardladenthin/actions; fix it there, not in a template.
- **Owner: settings of bernardladenthin/actions** like the four repositories: a ruleset on `main`
  (pull request required, no force push, no deletion), Dependabot alerts and security updates, tags
  `v*` protected. Checked 2026-10-26: no ruleset, Dependabot alerts and security updates off; secret
  scanning and push protection are already on. Its releases are what every repository's Dependabot
  proposes.
- **Owner (optional): a tag ruleset for `v*` in the four repositories.** Today each has only the
  `main` ruleset; a release tag can be deleted or moved freely.
- **java-llama.cpp `main` has no green run since #619** (dispatch 43687582684, pin b12408, 2026-11-15).
  The dispatches at #620 (43882136440) and #622 (43973139588) failed; the first full run over #627
  (45047172519) failed and was fixed in the same pull request; the push run of its merge
  (45052971364) showed four C++ failures, fixed by #628, before it was cancelled; every run after that,
  the pull request runs of #628 and #629 included, was cancelled by the merge. A dispatch of `publish.yml` on `main` without
  `publish_to_central` is the evidence still missing.

- **srcmorph's corrupt-macOS-dylib exposure — bump landed, the proof run has not** (➖ mostly
  closed). srcmorph used to pin `<llama.version>5.0.6</llama.version>`, and 5.0.6 is one of the
  releases explicitly verified to carry the hybrid `Mac/aarch64/libjllama.dylib` (see the macOS
  entry under "Deliberate non-parity"), so every srcmorph fat-jar release asset built against it
  embedded a dylib that macOS SIGKILLs on load — srcmorph inherited the defect without having done
  anything wrong. Only srcmorph was affected: BAF and sb do not depend on `net.ladenthin:llama`.
  **Resolved by the bump:** jllama never released a `5.0.7` — 5.1.0 superseded it and carries the
  fix (its CHANGELOG documents the `merge-native-artifacts.sh` collision guard and the new
  `smoke-fatjar-macos` `codesign --verify --strict` + JVM-load gate, #390). srcmorph moved to
  `5.1.0` in `fcfc9cb`, and has since moved past it: srcmorph 1.3.0 (released 2026-10-26) is built
  on `net.ladenthin:llama` 6.0.0. **What is still open is only the proof:** nobody has yet run the
  srcmorph CLI against a real model on macOS arm64 (srcmorph's smoke job -- `smoke-jar` since 1.4.0
  -- runs on `ubuntu-latest` only). 1.3.0 is the last release with fat jars; from 1.4.0 the published thin jar
  plus the natives jars a consumer resolves are what such a run has to load.
  The bump is the fix, that run is the evidence — and until it happens
  the claim rests on jllama's own gate rather than on srcmorph's artifact. Blast radius if it were
  still broken is unchanged: the `LlamaCppJniAiGenerationProvider` path only (the `mock` provider
  never loads the native library), so `Plan`/mock runs and the whole test suite say nothing either
  way.
- **Test-JVM diagnostics + memory standard** ([`policies/ci-test-diagnostics.md`](policies/ci-test-diagnostics.md)):
  ✅ in the four Java repos, ❌ open for BroomCabinet (see the end of this entry) — the
  `-Xmx2g`/no-eager-`-Xms`/crash-dump-upload standard is landed in all 4; some repos still carry repo-specific extras by design (BAF's
  `reuseForks`/`forkCount` tuning, the pocl job's memory steps).
  **§ 3.1 (echo the crash log into the job log, not only upload it) added 2026-08-26** and
  mirrored into all 4 `publish.yml` — jllama 6 sites, BAF 2 new + its pre-existing `test-opencl`
  step aligned, sb 1, srcmorph 1. It generalises what BAF's `test-opencl` job already did for the
  pocl SIGSEGV. Trigger: an artifact-only crash log is unreachable wherever Azure Blob egress is
  denied, which blocked the jllama `TtsIntegrationTest` investigation outright. The step also
  states explicitly when *no* crash log was written — `if-no-files-found` makes an empty upload
  indistinguishable from a populated one otherwise.
  **Out of scope, deliberately:** BAF's `issue50-lmdb-crash-repro.yml` (built never to fail on a
  reproduced crash, so a `failure()`-gated step could not fire) and **BroomCabinet's
  `java-ci.yml`** — that repo is not on this standard at all (no `-Xmx2g`, no `-XX:ErrorFile` in
  any of its ~15 project poms, and its upload takes only `surefire-reports/`), so a print step
  there would only ever emit the "nothing was written" line. Bringing BroomCabinet in means doing
  the pom side first; tracked as open, not silently half-done.
- **PIT mutation coverage → 100% on ALL classes** (📌 all-time goal, ❌ open, never-finished
  quality ratchet). End state is the streambuffer model: `targetClasses` covering the *whole*
  production package, not a curated subset. Today only sb is whole-package; the other three gate
  a verified-100% subset that should keep growing — add tests for a class, then widen the scope
  to include it, never the other way around. Track per-repo progress in each repo's `TODO.md`.
- **"Did CI ever actually run this?" is not answerable from a run's presence in any of these repos**
  (📌 standing caveat, worth re-reading before citing any run as evidence). Two mechanisms suppress
  completed runs, and both were mistaken for green at least once: **(1)** a push to `main` is
  cancelled in the start-gate abort window in all four repos, so a `cancelled` run on `main` says
  nothing about health; **(2)** merging a PR promptly cancels that PR's own in-flight run. jllama is
  the live example — **every** run after the one that fixed its PIT gate is `cancelled` (898, 900,
  901, 902, 903, 904, 905), so the newest **completed** jllama run is 897, a `workflow_dispatch` from
  2026-09-04 at pin b10797 that failed. Nothing on jllama's current `main` (`ad2e3db`, pin b10819)
  has been validated by CI at all. The corollary for this file: green evidence comes only from
  `pull_request` runs that were allowed to finish and from `workflow_dispatch` releases — cite those,
  by run id, and never a bare "CI is green".
- **SonarQube local build check — per repo** (❌ open). Add an opt-in, locally-runnable
  `org.sonarsource.scanner.maven:sonar-maven-plugin` analysis (behind a `sonar` profile, off the
  default build) to all four repos, with a JaCoCo XML report so Sonar ingests coverage, and a
  documented local-run recipe (`sonar:sonar -Dsonar.host.url=... -Dsonar.token=...`) in each
  repo's `CLAUDE.md`. Deliberately kept out of CI for now — local/opt-in only.

## Closed cross-repo items (records)

Moved out of "Open cross-repo items" on 2026-10-28 once done; kept because the reasoning and the
run ids are the evidence other entries cite. Some details describe the state at the time (srcmorph
and jllama ship no fat jar any more since 1.4.0 / 6.0.0).

- **bernardladenthin/actions v1.2.3 is released and pinned everywhere** (✅ 2026-11-23). The owner
  tagged `main` at `e7554f8` (#23 to #27 past v1.2.2: setup-java v6.3.0 in the composite actions,
  osv-scanner v2.7.1 and codeql-action v4.39.4 in the reusable workflows, Gradle 9.9.2 as the
  `verify-signing-key-gradle` default, the caller templates). The same day the branches
  `claude/wonderful-tesla-1fkezz` moved every pin to it: the caller templates and the README example
  of bernardladenthin/actions, 61 pins in java-llama.cpp, 36 in BAF and in streambuffer, 32 in
  srcmorph, and the one `check-dependabot` pin of BroomCabinet, workspace and the profile repository;
  `common/check-templates` reports 0 problems in the four.
- **The snapshot path of actions v1.1.0 is proven in all four repositories** (✅ 2026-11-15). srcmorph
  (snapshot run 40367427445, release run 40393269200, 2026-10-26), BitcoinAddressFinder (40595873922)
  and streambuffer (40595878224, both 2026-10-27) first; java-llama.cpp, whose dispatches 40367798517
  and 40699518595 had failed on cancelled macOS arm64 jobs, with dispatch 43687582684 at `7bc43b42`
  (#619): every job green and the `snapshot` tag on that commit (checked 2026-11-22).
- **The release assets are what Central gets, and the `snapshot` pre-release holds exactly the current
  upload** (✅ landed in **all four** repos, 2026-10-12). The collect steps copy every module's pom +
  `.pom.asc` with the jars (jllama also the AARs' `.asc`, poms and sources/javadoc jars, the agent's
  thin jar and the pom-only `llama-platform`), the signature check counts `*.jar`, `*.aar` and `*.pom`,
  and `github-snapshot` deletes every asset the run did not upload, printed by name -- 208 had
  accumulated on jllama, and three repos carried SpotBugs plugin jars from 2026-05. The prune
  refuses an empty upload, treats an asset that is already gone as removed and fails only after
  trying every deletion (follow-up of the same day, after the May 2026 delete-and-recreate history
  was dug up). Versioned releases are never pruned. Policy:
  [`policies/fat-jar-release-assets.md`](policies/fat-jar-release-assets.md), "The `snapshot`
  pre-release holds exactly the current upload".
- **No release asset is attached that CI has not run** (✅ landed in **all four** repos).
  Every repo that attaches a release asset now launches it in a `smoke-*` job that gates both
  publish jobs: BAF (`config_AddressFilesToLMDB.json`, also exercises the lmdbjava natives),
  srcmorph (`config_Plan.json`, mock provider), jllama (the `smoke-natives` matrix, one server smoke per
  desktop platform on the published natives jars -- since 6.0.0 there is no fat jar: the GPU backends
  are additive module jars -- plus `smoke-natives-macos` closing the gap that let a corrupt dylib ship), and — since
  2026-09-01 — **sb (`smoke-jar`)**. BAF and srcmorph run the `java/smoke-fatjar-cli`
  action of bernardladenthin/actions; jllama keeps its own scripts because
  its Main-Class is a server that never exits and the macOS assertion is native loadability, not a
  CLI exit code. Rule, rationale and the per-repo assertion table live in
  [`policies/fat-jar-release-assets.md`](policies/fat-jar-release-assets.md). Each smoke is
  model-free, GPU-free and network-free by design (~1 min): an expensive smoke gets made
  non-gating and then the gap reopens. **Observed green in CI, per repo — nothing is pending any more** (re-checked
  2026-09-05 by opening each run, not from a doc): **jllama first, 2026-08-29** — the v5.1.0 release
  dispatch (run 33275073456, conclusion `success`) has `Package JARs` green *including* its
  `Merge native libraries into the default resource tree (collision-checked)` step, plus
  `Smoke test packaged natives (macOS)` and `Smoke test all-backends fat jar` on both Linux and
  Windows. **srcmorph, 2026-08-31** — `Smoke test fat jar` on `main` (`ec3cf5e`, run 33410263937).
  **BAF, 2026-09-04** — `Smoke test fat jar` green in run 33866409744; note the *run* is red, for
  unrelated test-job failures, so the evidence is the job, not the run. **sb, 2026-09-05** — `Smoke test packaged jar` green in run
  33962076725, bytecode-gate step included; that run's only red jobs are the two GPG preflights,
  which are red by design on any PR (see the parity table). An earlier revision of this entry
  crowned srcmorph first and called BAF and jllama "pending"; both halves were wrong.
  **sb was the last gap, and it was a gap in the rule's wording, not an exemption:** the rule was
  written around fat jars, sb ships none, so it read as N/A — while sb still attached and deployed
  a jar nothing in its pipeline had ever loaded (everything runs off `target/classes`). Its
  `smoke-jar` job puts the packaged jar on a classpath and does a real write/read/EOF round-trip
  through the API via the JDK single-file source launcher, and additionally asserts the jar carries
  `module-info.class` (compiled in a separate `release 9` execution, so it can be dropped without
  failing anything else). Repo-specific script (`.github/smoke-jar.sh`), not a shared one: there is
  no second no-Main-Class repo to share it with.
- **Unsigned-asset guard on the attach jobs** (✅ 2026-09-01 in all four repos; **superseded** since the
  `refactor/shared-release-checks` merge). It reported unsigned jars before the upload, uploaded
  anyway and failed the job afterwards, because the attach jobs then also ran when the publish job
  had failed. The publication gate replaces it: `publication.py prepare` verifies every signature
  before anything is attached, the GitHub consumers run only on its `assets_complete` output, and a
  Central outage no longer blocks them, since Central is a separate consumer of the same frozen
  package ([`policies/publication-preflight.md`](policies/publication-preflight.md)). The
  report/upload/assert steps and `report-asset-signatures.py` are gone.
- **srcmorph `main` resolves again: jllama 6.0.0 is on Central** (✅ closed 2026-10-26). From
  PR #198 (2026-09-01) srcmorph pinned the unreleased `net.ladenthin:llama` 6.0.0 on purpose, so
  every CI run failed at dependency resolution and 8 PRs (#198–#205) merged on local evidence only.
  With 6.0.0 published the pin resolved unchanged; snapshot run 40367427445 and release run
  40393269200 (`v1.3.0`) ran the build, test, plugin-IT and fat-jar smoke jobs green.
- **Fat-jar signing — proven in production in all three fat-jar repos** (✅ closed 2026-09-05).
  Each was closed by a real release, not by a local check: **jllama** (assets carry matching
  `.asc` *and* `.sha256`), **BAF `v1.8.0`** (2026-08-29 — `bitcoinaddressfinder-1.8.0-jar-with-dependencies.jar`
  plus its `.asc`, uploaded by `github-actions[bot]`), and **srcmorph `v1.2.0`** (2026-09-01 — 52
  assets: the default fat jar plus 16 classifier fat jars, **every one** with a matching `.asc`,
  same uploader). One shape difference worth knowing rather than closing over: only jllama attaches
  a `.sha256` alongside; srcmorph's 52 assets contain none, so "`.asc`/`.sha256`" describes jllama,
  not the convention. sb is ➖ (ships no fat jar).
- **Central-publish pipeline current mechanism** (informational, non-obvious; since the
  `refactor/shared-release-checks` merge): publishing requires an explicit
  `workflow_dispatch` with `publish_to_central=true` — nothing publishes from an automatic push or
  tag. `check-snapshot` / `check-tag` run `publication.py check-ref` (a release only from
  `v<version>` of a non-SNAPSHOT version, a snapshot never from a tag), the publish job stages and
  signs locally (`-DskipUpload=true deploy`) and freezes the checked package, and `central-*`,
  `github-*` and `attest-*` each run on its `assets_complete` output alone. The Central consumer
  uploads one Portal bundle with `publishingType=AUTOMATIC` and returns on acceptance
  (`waitUntil=uploaded` in the POMs for a manual deploy); there is no validation polling, so a
  Portal validation error shows in the Portal, not in the run. Identical across all 4 repos
  ([`policies/publication-preflight.md`](policies/publication-preflight.md)).

## Dependency / plugin freshness

The four repos are kept on the **newest stable** version of every dependency and build plugin
(the state is that of the latest re-check below, not a standing claim), checked with `versions:display-dependency-updates` + `display-plugin-updates` against Maven
Central plus direct `maven-metadata.xml` probes for paths the versions plugin doesn't scan
(Error Prone, NullAway, Checker, palantir-java-format). **Re-checked 2026-12-29** (all seven repositories: Maven, Gradle, actions, tool pins, PyPI, CUDA's redist manifests, the dockcross, quay.io and Red Hat images): `jakoch/install-vulkan-sdk-action` v1.8.4 (jllama) and tlapm `7f1d135` (streambuffer, registry below) had moved, nothing else; llama.cpp b13801 is upstream's newest commit. Before that, **2026-12-28** (not CUDA, quay.io and Red Hat's registry): lz4-java 1.17.1 (BroomCabinet), langchain4j 1.25.1, Atmosphere 4.0.83 and `jakoch/install-vulkan-sdk-action` v1.8.3 (jllama), japicmp 1.1.0 and the TLA+ tools (streambuffer, registry below) had moved; llama.cpp b13761 is upstream's newest commit. Before that, **2026-12-26** (the same scope, CUDA and the image registries included): llama.cpp b13721, the pypa manylinux 2026.12.26-1 images and UBI 8 `openjdk-21-runtime` 1.24-10 (jllama) had moved; CUDA 13.5.1 is the newest for Windows and RHEL 8. Before that, **2026-12-25** (all seven repositories, Maven, actions and every other pin): only softprops/action-gh-release v3.1.1 in bernardladenthin/actions (released the same day; every repository pins v1.2.7), the CUDA 13.5.1 redist manifest, the pypa manylinux 2026.12.19-1 images and Android's compile SDK 37.2 (jllama), resvg-py 0.6.0 (workspace), Apache ECharts 6.1.0 and Tabulator 6.7.1 (BroomCabinet's PyTaxDE) had moved. Before that, **2026-12-23** (the `main` branches of the four, bernardladenthin/actions and workspace; applied on `claude/nifty-pasteur-jbw9pf` of each repository). **Applied:** pitest-maven 1.31.1, maven-source-plugin 3.5.0, git-commit-id-maven-plugin 10.1.1 and codecov-action v7.2.0 (all four), logback-classic 1.6.10 (BAF, jllama, srcmorph), Java-WebSocket 1.6.1, protobuf-javalite 4.37.1 and lmdbjava 0.10.0 with a port to its builders (BAF), japicmp 1.0.0 and awaitility 4.4.1 (streambuffer), Reactor 3.9.1 and, in jllama's standalone poms, surefire 3.7.0, exec-maven-plugin 3.8.0, Atmosphere 4.0.81, Jetty 12.1.16, ACP 0.84.0 and JLine 4.7.1; in bernardladenthin/actions codeql-action v4.39.7 (GHSA-r4rr-x8p7-qv2x), osv-scanner v2.8.1, setup-gradle v6.5.0 and action-gh-release v3.1.0, released as v1.2.5 (`8588590`) the same evening, to which every pin of the four and of workspace moved. **Deliberately held:** Kotlin 2.4.21 (and the Compose compiler plugin with it) while CodeQL refuses 2.5.0, jqwik 1.9.3. **Applied in a second round the same day** (branch `claude/nifty-pasteur-jbw9pf` again): Gradle 9.9.4, AGP 9.5.3, Compose BOM 2026.12.00, activity-compose 1.13.1, clang-format 23.1.8, jsign 7.7, sccache 0.23.0, OpenCL-Headers / ICD-Loader v2026.12.21, the runner label `windows-2025` (GitHub deprecated `windows-2025-vs2026`) and llama.cpp b13673 (jllama), OpenJML 21.0.30 (streambuffer), fonttools 4.69.1 (workspace), the pins of the caller templates and the Gradle default of `verify-signing-key-gradle` (bernardladenthin/actions). **Held:** tla2tools v1.7.4 (until later the same day: built from a pinned commit since, registry below) and srcmorph's live-test llama-server image, until srcmorph's next release is out. Previous re-check: **2026-11-23** (the `main` branches of the four, bernardladenthin/actions, workspace, BroomCabinet and the profile repository: 109 Maven coordinates, 26 actions at 654 `uses:` sites with every pinned commit checked against the tag its comment names, Gradle, Google's Maven, PyPI, the git tags of the native and verification tools, and the toolchains java-llama.cpp keeps in step with upstream's `release.yml`). **Behind:** Atmosphere 4.0.77 -> 4.0.78 and animal-sniffer-annotations 1.29.1 -> 1.29.2 (jllama; both released the night before); the Windows x86-64 Vulkan SDK 1.4.350.0 -> 1.4.357.0 (jllama, upstream's version since b10211, which the Windows arm64 job already had; the Vulkan-Headers `LICENSE.md` record moved with it); ruff 0.17.5 -> 0.17.6 (BroomCabinet's Python CI, all 12 projects lint clean); JavaFX 21.0.13 -> 21.0.13.1 (BroomCabinet, Dependabot's pull request #103, merged the same day). Applied on `claude/wonderful-tesla-1fkezz` of jllama and BroomCabinet. **Deliberately not moved:** jqwik 1.9.3 (the pin of [`policies/jqwik-prompt-injection.md`](policies/jqwik-prompt-injection.md)), ojdbc8 on its 21.x line and slf4j-jdk14 1.7.36 in BroomCabinet (a bug reproducer for that driver line, and the Hive driver's slf4j 1.7), JavaFX on its 21 LTS line (BroomCabinet's CI builds with JDK 21), streambuffer's jpf-core (`e61e396`, one commit behind: a `Buffer.limit` fix) and tlapm (`ff40755`, 14 commits behind, among them a parser that rejects ambiguous precedence) -- both pinned by commit on purpose, a bump means re-running the formal-verification jobs (both raised on 2026-12-24, see the registry below). **Released the same day:** bernardladenthin/actions v1.2.3 (`e7554f8`, #23 to #27 past v1.2.2), and every pin moved to it (see the closed item). **Not checkable from the sandbox:** the pypa manylinux images (quay.io), the CUDA redist manifest (NVIDIA) and the Vulkan SDK list (LunarG) -- the proxy refuses those hosts; CUDA 13.5.0, OpenVINO 2026.4.1, ROCm 10.0.0, oneAPI 2026.2.0 / oneDNN 2026.1.0 and Level Zero 1.34.0 equal upstream's `release.yml` at b12652. **Current:** everything else, with no version difference between the four. **Re-checked 2026-11-22** (the same sweep over the `main` branches of the four, bernardladenthin/actions and workspace -- BroomCabinet and the profile repository were left out this time: 93 coordinates, 23 actions -- the sweep's `uses:` pattern now also reads a quoted reference, which it had skipped for osv-scanner --, Gradle, Google's Maven, PyPI and the git tags of the native tools; applied on the branch `claude/wonderful-tesla-1fkezz` of each repository). **Behind:** spotless-maven-plugin 3.11.0 -> 3.12.0 (all four; released 2026-11-21); logback-classic 1.6.7 -> 1.6.8 (BAF, jllama, srcmorph; BAF's shipped license notices are named after the version and moved with it, the license text is byte-identical); Error Prone 2.52.0 -> 2.53.0 in BAF alone (Dependabot moved the other three on 2026-11-21, BAF's pull request carried NullAway 0.14.4 only); Maven 3.10.1 -> 3.10.2 (`maven-artifact` in BAF, `maven-plugin-api` in srcmorph, provided); Project Reactor 3.8.8 -> 3.9.0 (jllama, test scope); Gradle 9.9.1 -> 9.9.2 (jllama's `GRADLE_VERSION`, the `verify-signing-key-gradle` default); AGP 9.5.1 -> 9.5.2 (jllama's `android-llmservice` and AAR consumer fixture), the Compose BOM 2026.09.00 -> 2026.11.01 (Compose UI 1.13.0, Material 3 1.5.0, which need compileSdk 37 and AGP 9.1, both met) and lifecycle 2.11.0 -> 2.11.1 (`android-llmservice`); `ossf/scorecard-action` v2.5.0 -> v2.6.0 and `github/codeql-action` v4.39.3 -> v4.39.4 (the four, the scorecard template and the reusable CodeQL workflow; the pin comments said `# v4`, they name the release now); `anthropics/claude-code-action` -> v1.0.286 (drifted to three pins again: v1.0.281 in BAF, jllama and sb, v1.0.282 in srcmorph, v1.0.278 in the caller templates); `google/osv-scanner-action` v2.7.0 -> v2.7.1 in the reusable workflow of bernardladenthin/actions (its Dependabot pull request #26, merged that day); Pillow 12.3.0 -> 13.0.0 in workspace's `logo-tests.yml` (the workflow comes with the fix of #74, which had sat on the branch since 2026-11-18 without a pull request; its 23 tests pass with both). **Unreleased:** bernardladenthin/actions `main` is four merged pull requests past v1.2.2 (#23 to #26: setup-java v6.3.0 in its composite actions, osv-scanner v2.7.1, the caller templates), and this sweep adds codeql-action v4.39.4 to the reusable CodeQL workflow and Gradle 9.9.2 to `verify-signing-key-gradle`; the four repositories run them only from the next release, which the owner cuts. **Found on the way:** the Error Prone 2.53.0 and NullAway 0.14.4 bumps Dependabot merged on 2026-11-22 ran no pipeline -- its pull requests skip `publish.yml`, and the push runs on `main` were cancelled (BAF 44998271241, jllama 44998535713) --, so the local builds of this sweep were the first to compile the four with them. **Current:** every other Maven coordinate, with no version difference between the four after these branches; every other action pin; Kotlin and the Compose compiler plugin 2.4.21, coroutines 1.11.0, activity 1.13.0, appcompat 1.8.0, androidx.test 1.7.0 / ext 1.3.0, GoogleTest v1.18.0, sccache 0.19.0, clang-format 23.1.5, jsign 7.6, OpenJML 21.0.29, Apalache v0.63.0, tla2tools v1.7.4 (v1.8.0 is the rolling pre-release); jllama's llama.cpp pin b12642, upstream's newest commit (jllama #629). **Deliberately unchanged** (registry below): jqwik 1.9.3, `slf4j-api` 2.0.20. **Not re-checked:** BroomCabinet (ruff 0.17.6 is out, its pin is 0.17.5) and the profile repository, the build images pinned by digest, srcmorph's live-test llama-server and the GPU toolchains of jllama's module jobs. Previous re-check 2026-11-16 (the same sweep over the `main` branches of the four, BroomCabinet, bernardladenthin/actions, workspace and the profile repository: 115 coordinates, 23 actions, Gradle, Google's Maven, PyPI and the git tags of the native tools; applied in one pull request per repository). **Behind:** Maven 3.10.0 -> 3.10.1 (released 2026-11-15): `maven-plugin-api` in srcmorph (provided; the plugin descriptor still states Maven 3.6.3) and `maven-artifact` in BAF; `anthropics/claude-code-action` v1.0.276 -> v1.0.278 (the four and the caller templates; the pin comments said `# v1` and name the release now); lz4-java 1.14.0 -> 1.14.1 in BroomCabinet (`jackpot`, `JScreenStreamer`). No Dependabot pull request was open in the four. **Current:** every other Maven coordinate, with no version difference between the four; every other action pin; Gradle 9.9.1, AGP 9.5.1, Compose BOM 2026.09.00 and the androidx libraries, the Compose compiler plugin 2.4.21, coroutines 1.11.0, GoogleTest v1.18.0, sccache 0.19.0, clang-format 23.1.5, jsign 7.6, OpenJML 21.0.29, ruff 0.17.5, cryptography 50.0.2; jllama's llama.cpp pin b12461, upstream's newest commit (jllama #622). **Deliberately unchanged** (registry below): jqwik 1.9.3, ojdbc8 21.24.0.0 (the newest 21.x), JavaFX 21.0.13 (the newest 21.0.x), `slf4j-jdk14` 1.7.36, JUnit 4.13.2. **Not re-checked:** the build images pinned by digest, srcmorph's live-test llama-server and the GPU toolchains of jllama's module jobs. Previous re-check 2026-11-14 (the same sweep and sources as two days before, 118 coordinates and 23 actions; applied in BAF #420, srcmorph #284, sb #235, jllama #617, bernardladenthin/actions #24, BroomCabinet #101 and workspace's own pull request). **Behind:** logback-classic 1.6.6 -> 1.6.7 (BAF, jllama, srcmorph); `bcprov-jdk15to18` 1.86 -> 1.87 (BAF; the license notices BAF ships for Bouncy Castle and logback are named after the version and moved with it, the license texts are byte-identical); JLine 4.6.0 -> 4.7.0 in jllama's `llama-atmosphere-agent` (the second release in three days; no source change needed); `actions/setup-java` v6.2.0 -> v6.3.0 (the four, BroomCabinet and bernardladenthin/actions) and `anthropics/claude-code-action` -> v1.0.276 (the four and the caller templates); ruff 0.17.4 -> 0.17.5 in BroomCabinet (all 12 projects pass with the unchanged rule set). Dependabot's Saturday run had opened no pull request in any of the repositories that day. **Current:** every other Maven coordinate, with no version difference between the four; every other action pin; `bernardladenthin/actions` v1.2.2 everywhere, the caller templates included; Gradle 9.9.1, AGP 9.5.1, Compose BOM 2026.09.00 and the androidx libraries (Google's Maven repository), Kotlin 2.4.21, coroutines 1.11.0, GoogleTest v1.18.0, sccache 0.19.0, clang-format 23.1.5, jsign 7.6, OpenJML 21.0.29, cryptography 50.0.2. **Deliberately unchanged** (registry below): jqwik 1.9.3, ojdbc8 21.24.0.0, JavaFX 21.0.13, `slf4j-jdk14` 1.7.36, JUnit 4.13.2. **Not re-checked:** the build images pinned by digest, srcmorph's live-test llama-server and the GPU toolchains of jllama's module jobs. Previous re-check 2026-11-12 (every POM of the four, BroomCabinet and bernardladenthin/actions against Central's `maven-metadata.xml`, 115 coordinates; every `uses:` against its action's tags, 23 actions; Gradle against services.gradle.org; the Android Gradle Plugin, the Compose BOM and the androidx libraries against Google's Maven repository, which the session's environment allows since that day; applied in bernardladenthin/actions #23, sb #222, jllama #616, BroomCabinet #100, bernardladenthin #8 and workspace's own pull request). **Behind:** in jllama's standalone `llama-atmosphere-agent` JLine 4.5.0 -> 4.6.0, Atmosphere 4.0.76 -> 4.0.77 and the ACP Java SDK 0.80.0 -> 0.81.0 (the module's verify build passes without a source change); japicmp-maven-plugin 0.26.5 -> 0.27.0 (sb); Gradle 9.9.0 -> 9.9.1 (jllama's `GRADLE_VERSION`, the `verify-signing-key-gradle` default); `bernardladenthin/actions` v1.2.1 -> v1.2.2 in the three repositories that only run `check-dependabot` (BroomCabinet, workspace, the profile repository) and in the caller templates, which nothing moves after a release. **Current:** every other Maven coordinate, with no version difference between the four; every other action pin (each is the commit of its newest tag; the four are on actions v1.2.2); AGP 9.5.1 (9.6 is an alpha), Compose BOM 2026.09.00, appcompat 1.8.0, activity 1.13.0, lifecycle 2.11.0, androidx.test 1.7.0 / ext 1.3.0, coroutines 1.11.0, Kotlin 2.4.21 (2.5.0 is an RC); GoogleTest v1.18.0, sccache 0.19.0, clang-format 23.1.5, jsign 7.6, OpenJML 21.0.29, ruff 0.17.4, cryptography 50.0.2. **Deliberately unchanged** (registry below): jqwik 1.9.3, ojdbc8 21.24.0.0, JavaFX 21.0.13, `slf4j-jdk14` 1.7.36, JUnit 4.13.2. **Not re-checked:** the build images pinned by digest and srcmorph's live-test llama-server (moved 2026-11-09), and the GPU toolchains of jllama's module jobs. jllama's llama.cpp pin moved to b12316 the same day (jllama #615). Previous re-check 2026-11-10 (the same script and the same sources; applied in bernardladenthin/actions #21, BAF #418, sb #208, srcmorph #282, jllama #611 and BroomCabinet #99). **Behind:** exec-maven-plugin 3.6.4 -> 3.7.0 (all four and BroomCabinet's JBinaryNecklaceFinder, JCubeBoxDuplex and JOracleRowSetGetRowBug; jllama's `examples/server` and `llama-atmosphere-agent` included), animal-sniffer-annotations 1.29 -> 1.29.1 and Jetty 12.1.14 -> 12.1.15 (jllama, Jetty in the agent), `anthropics/claude-code-action` v1.0.269 -> v1.0.271 (the four and the caller templates), all released on 2026-11-09 after that day's sweep. **exec-maven-plugin 3.7.0 needs Maven 3.9.0**, so the four repositories' maven-enforcer `requireMavenVersion` moves from `[3.6.3,)` to `[3.9.0,)`; srcmorph's plugin descriptor still states Maven 3.6.3 for its users, since exec only builds it. **Current:** every other Maven coordinate and Action, AGP 9.5.1, Gradle 9.9.0, Kotlin 2.4.21, Compose BOM 2026.09.00 and the androidx libraries, the seven pinned build images, ruff 0.17.4, clang-format 23.1.5, sccache 0.19.0, GoogleTest v1.18.0, jsign 7.6. **Deliberately unchanged:** as on 2026-11-09. Previous re-check 2026-11-09 (the same script: every POM, profiles and the standalone POMs included, against Central's `maven-metadata.xml`, every Action against its git tags, the Gradle and AGP pins against services.gradle.org and developer.android.com -- Google's Maven being blocked from the session; applied in bernardladenthin/actions#13, tagged v1.1.1, and then in BAF #414, sb #205, srcmorph #278, jllama #606 and BroomCabinet #94). **Behind:** Jackson 2.22.4 -> 2.23.0 (BAF, jllama, srcmorph; released 2026-11-08); Checker 4.3.1 -> 4.4.0 (jllama, sb); errorprone 2.51.0 -> 2.52.0, spotless 3.10.4 -> 3.11.0 (sb; spotless also jllama's `llama-atmosphere-agent`); pitest-maven 1.30.1 -> 1.30.2 (BAF, sb); animal-sniffer-annotations 1.28 -> 1.29 and JLine 4.4.8 -> 4.5.0 (jllama, the latter in the agent); maven-enforcer-plugin 3.6.3 -> 3.7.0 in srcmorph's `examples/build-your-own-jar`; Gradle 9.8.2 -> 9.9.0 (jllama's `GRADLE_VERSION`, the `verify-signing-key-gradle` default) and AGP 9.4.1 -> 9.5.1 (jllama); in BroomCabinet guava 33.7.2-jre -> 33.8.0-jre and lz4-java 1.12.1 / 1.13.0 -> 1.14.0; the Actions above. **Found on the way:** srcmorph's `main` did not compile -- Error Prone 2.52.0 (srcmorph #273) reports the `StringBuffer` that `Matcher.appendReplacement` needs on release 8 as `JdkObsolete`, `-Werror` failed the build, and every Publish run of the merge burst had been cancelled, so nothing showed it; fixed in srcmorph #278. **Current:** every other Maven coordinate, Kotlin 2.4.21 (the Compose compiler plugin included), Compose BOM 2026.09.00, activity 1.13.0, appcompat 1.8.0, lifecycle 2.11.0, androidx.test 1.7.0 / ext 1.3.0, coroutines 1.11.0. **Deliberately unchanged** (registry below): jqwik 1.9.3, h2 2.2.224, ojdbc8 21.23.0.0 (21.24.0.0 exists inside the line), JavaFX 21.0.13, `slf4j-jdk14` 1.7.36, ruff 0.17.3. **Afterwards, the same day:** a second pass on the merged `main` branches found only the pins of the registry left; the enforced clang-format moved 23.1.3 -> 23.1.5 with no formatting change (jllama #607); the caller templates of bernardladenthin/actions named `@v1`, a tag that repository never had (harmless for the four, which pin by commit and compare templates without the ref, but unresolvable for a repository written from them), and are pinned by commit at v1.1.1 now, held there by a test, and moved by hand after each release, since Dependabot never touches `templates/` (actions #14); and the Oracle reproducer took ojdbc8 21.24.0.0 and, raised to Java 11, H2 2.5.252, after re-verifying the divergence (BroomCabinet #95). **Later the same day:** the CI of bernardladenthin/actions had been red since 2026-11-08, when `ubuntu-latest` became Ubuntu 26.04, for which `setup-python` has no 3.9 -- the job testing the library's floor; v1.1.1 was tagged on that red `main` (the 3.12 job passed). The floor moves to 3.11 (3.9 and 3.10 are past their end of life, PEP 619), tested on 3.11, 3.14 (the runner's own) and 3.15, and BAF's measurement-tools matrix moves from 3.10 to 3.11 by its own rule. jllama's pinned build images moved to their newest releases -- dockcross `20261028-1173e18` (NDK r28b -> r30 for both Android builds, checked locally with `verify-native-deps.py`), pypa `manylinux_2_28` `2026.11.07-1`, UBI 8 `openjdk-21-runtime` `1.23-6.1793319828` -- and srcmorph's live-test llama-server to `server-b12211`. BroomCabinet's ruff moved 0.17.3 -> 0.17.4 (all 12 projects pass with both), and, after an upload hung for hours in jllama's Publish run 42675444364, every artifact upload/download step of the four repositories times out after the repository variable `ARTIFACT_TIMEOUT_MINUTES`, else 20 minutes (jllama 110 steps, BAF 11, srcmorph 7, sb 9; jllama #609, BAF #416, srcmorph #280, sb #206), held by the new shared check `common/check-artifact-timeouts` (actions #16) once it is released -- the first form, a literal 10 minutes held by jllama's own `buildcheck/artifacts.py`, did not ship ([`policies/ci-artifact-timeouts.md`](policies/ci-artifact-timeouts.md)). The profile repository pins `lowlighter/metrics` by commit now (v3.34, bernardladenthin #5) with a Dependabot entry for it, so the setting "Require actions to be pinned to a full-length commit SHA" can be enabled everywhere; the llama.cpp fork keeps upstream's tag references and is left out of it. Not taken: llama.cpp itself, which jllama pins at b11968 while upstream is at b12226 (a bump of its own, by the runbook). Previous re-check 2026-10-28 (a script over every POM, Gradle file, requirements file and workflow of the four, BroomCabinet and bernardladenthin/actions, against the `maven-metadata.xml` of Maven Central, Google's Maven and the Gradle plugin portal, PyPI and each Action's newest release; **applied the same day** in BAF #405, sb #201, srcmorph #251, jllama #589 and BroomCabinet #90, all merged -- everything listed as behind is current now, BroomCabinet's lifecycle plugins are pinned, its `chart.html` loads jQuery 4.0.0 and dygraph 2.2.2 with Subresource Integrity, it has a `dependabot.yml` (the deliberate pins ignored there) and pins its Actions by commit). **Behind before that day's pull requests:** logback-classic 1.6.5 → 1.6.6 (BAF, jllama, srcmorph); palantir-java-format 2.102.0 → 2.103.0 (all four, the formatter version Dependabot cannot see); NullAway 0.14.2 → 0.14.3 and maven-surefire-plugin 3.6.0 → 3.6.1 (BAF, jllama, srcmorph -- streambuffer has both from Dependabot #197/#198, the one-repo-ahead shape; surefire also in BroomCabinet's `eject`, `jackpot`, `JDbSwap`); jacoco-maven-plugin 0.8.15 → 0.8.16 (all four and BroomCabinet's `jackpot`); Atmosphere (`atmosphere-ai`, `atmosphere-spring-boot-starter`) 4.0.75 → 4.0.76 in jllama's standalone `llama-atmosphere-agent`; `anthropics/claude-code-action` v1.0.259 (BAF, jllama, srcmorph) and v1.0.262 (streambuffer) → v1.0.264, drifted apart again; AGP 9.4.0 → 9.4.1 (jllama's `android-llmservice` and `.github/android-consumer-test`); in BroomCabinet gson 2.14.0 → 2.15.0 (`eject`, `jackpot`, `JDbSwap`, `JWigleExtractor`), lz4-java 1.12.0 → 1.12.1 (`jackpot`, `JScreenStreamer`) and ruff 0.16.9 → 0.17.3 (`python-ci.yml`, pinned on purpose). **Current:** every other Maven coordinate; every other Action (each commit pin is the commit of the newest tag; `actions/maven-dependency-submission-action` has no tags and is pinned at the head of its main); Gradle 9.8.2; Kotlin 2.4.21, the Compose compiler plugin included; activity 1.13.0, appcompat 1.8.0, Compose BOM 2026.09.00, lifecycle 2.11.0, androidx.test 1.7.0 / ext 1.3.0, coroutines 1.11.0; sccache 0.19.0; OpenJML 21.0.29; BroomCabinet's cryptography 50.0.2. **Deliberately unchanged** (registry below): jqwik 1.9.3, BroomCabinet's h2 2.2.224 and ojdbc8 21.23.0.0 (the Oracle reproducer), JavaFX 21.0.13, `slf4j-jdk14` 1.7.36. **Why most of the list lands here and not in a Dependabot pull request:** palantir sits inside a plugin configuration, the standalone POMs and every Gradle file are outside Dependabot's `directory: "/"`, and BroomCabinet has no `dependabot.yml` at all (its workflows also pin Actions by tag, not by commit). No Dependabot pull request was open in any of the six repositories that day. **BroomCabinet in detail** (all 16 Maven projects, every Python project, the three workflows, embedded web libraries): besides gson, lz4-java, surefire, JaCoCo and ruff above, every one of the 16 POMs leaves Maven's lifecycle plugins undeclared -- clean, resources, install and deploy in all 16, surefire in 11 (of which 6 run JUnit Jupiter 6 tests), the jar plugin in 6 -- so their versions come from whichever Maven runs the build, the gap the four Java repositories closed on 2026-10-22; `Platforms/Linux/RaspberryPI/GPIOCounter/server-example/chart.html` loads jQuery 2.2.3 (2016; the XSS fixes of 3.x, CVE-2015-9251, CVE-2019-11358, CVE-2020-11022/11023, are not in it) and dygraph 1.1.1 (2.2.1 is current) from CDNs; `net.ladenthin:streambuffer` 1.2.0 (`JPersistentSocket`) is Central's newest; the Python projects import nothing third-party that their `requirements*.txt` do not name (`PyPrimeBitLab`'s `mpmath` is optional by design), and only PyB2Verify's test file pins a version (cryptography 50.0.2, current); the workflows' Actions are on their newest majors, by tag. JUnit 4.13.2 stays in `JMinifloat`, `JOracleRowSetGetRowBug` and `JPersistentSocket` (registry: a migration, not a bump).) Previous re-check 2026-10-22 (a sweep like the one below, over every pom, Gradle file and workflow of all four plus BroomCabinet, against `maven-metadata.xml`, the Actions' git tags and developer.android.com, one pull request per repository: `anthropics/claude-code-action` v1.0.258 and `github/codeql-action` v4.39.1 in all four, `actions/setup-python` v7.1.0 in BAF and jllama; BroomCabinet's JavaFX 21.0.13 (the October update of the 21 LTS line); and the Maven plugins no POM declared, now in the pluginManagement of all four -- maven-clean-plugin 3.5.0, maven-install-plugin 3.2.0, maven-deploy-plugin 3.2.0 and maven-dependency-plugin 3.11.0, plus maven-resources-plugin 3.5.0 in BAF, srcmorph and streambuffer (jllama had it) -- in jllama also in `llama-atmosphere-agent`, not in the example and fixture POMs, which stand for a consumer's build. Their versions had come from whichever Maven ran the build, and a plugin without a version in any POM is invisible to `check-versions.py` and to a pom-based sweep alike: the Ubuntu runners' Maven 3.10.0 binds clean 3.5.0, resources 3.5.0, install 3.2.0 and deploy 3.2.0 but manages no dependency plugin (a `dependency:` call takes the newest release), while a 3.9 Maven binds clean 3.2.0, resources 3.3.1, install and deploy 3.1.x and dependency 3.7.0. So the pins change nothing on ubuntu-latest today; they keep every other Maven, local builds included, and the next image update from changing the build. Measured before pinning: `dependency:build-classpath` and `copy-dependencies` give identical output under 3.7.0 and 3.11.0, resource output is byte-identical under resources 3.3.1 and 3.5.0, and the jsign download keeps its SHA-256. Still undeclared and resolved from Central's newest release at run time: maven-help-plugin (the `help:evaluate` version guards) and sonar-maven-plugin (`sonarqube.yml`). Every other Maven coordinate and Action already on its newest stable release, no version difference between the four (`check-versions.py`: 0). Deliberately unchanged, now also in the registry below: jqwik 1.9.3, h2 2.2.224, ojdbc8 on 21.x (21.23.0.0 is the newest 21), log4j 2.26.1, srcmorph's llama 6.0.0, JavaFX on 21 rather than 27, JUnit 4.13.2, and JDbSwap's `slf4j-jdk14` 1.7.36, which has to stay on 1.7 because the Hive 4.2.1 standalone driver carries slf4j-api 1.7.30. Outside this sweep, which covered Maven coordinates and Actions: BroomCabinet's ruff, pinned at 0.16.9 while 0.17.2 is out.) Previous re-check 2026-10-20 (sweep over every pom, Gradle file and workflow of all four plus BroomCabinet, against `maven-metadata.xml` and the Actions' git tags; one pull request per repository: Jackson 2.22.4 in BAF/jllama/srcmorph; LogCaptor 2.13.0 in BAF/jllama (still requests log4j 2.26.1, the floor guard below is unchanged); pitest-maven 1.30.1 and central-publishing-maven-plugin 0.12.0 in BAF (the other three had both); in jllama's `llama-atmosphere-agent` Atmosphere 4.0.75 and central-publishing 0.12.0, and jsign 7.6 (from 7.2) in `sign-windows-natives.sh`; Gradle 9.8.2 in all four (`verify-signing-key-gradle`, jllama's `GRADLE_VERSION`); `anthropics/claude-code-action` v1.0.255 in all four -- the shared `claude.yml`/`claude-code-review.yml` had drifted to three different pins (v1.0.250 BAF, v1.0.251 jllama + srcmorph, v1.0.252 streambuffer) because Dependabot bumps each repository separately; OpenJML 21.0.29 in streambuffer (drops the `AtomicLong.jml` workaround, the fix shipped; class invariants still break RAC, now as `NoSuchMethodError`); in BroomCabinet spotbugs-maven-plugin 4.10.5.0 (`eject`, `jackpot`) and the Oracle reproducer's default `ojdbc8` 21.23.0.0 -- still a 21.x, re-verified to reproduce, as does 19.32.0.0; its h2 2.2.224 stays (last Java 8 line). **Two things the sweep found besides versions:** (1) every repository's `shared-files.sha256` still carried the pre-bump hashes of `scorecard.yml` and `osv-scanner.yml` after Dependabot's scorecard-action 2.5.0 / osv-scanner-action 2.7.0 pull requests (Dependabot edits the workflow, never the manifest), so the `shared-files` job on each `main` compared against a stale entry; the four pull requests rewrite it. (2) Dependabot's `maven` entry is `directory: "/"` only, so it never reaches the standalone poms (`llama-atmosphere-agent`, `examples/server`, srcmorph's `.github/plugin-it`), any Gradle file, or BroomCabinet (no `dependabot.yml`) -- exactly where the Atmosphere, agent central-publishing, Gradle and BroomCabinet bumps of this sweep were. Every Action other than claude-code-action already on its newest release; AGP 9.4.0 (9.5 preview), Compose BOM 2026.09.00, activity 1.13.0, appcompat 1.8.0, lifecycle 2.11.0, androidx.test 1.7.0 / ext-junit 1.3.0, Compose compiler plugin 2.4.21, coroutines 1.11.0, sccache 0.18.0, clang-format 23.1.3 current (androidx read from developer.android.com, Google's Maven being blocked from the session). Deliberately unchanged: jqwik 1.9.3 (policy), log4j 2.26.1 (floor guard), srcmorph's `net.ladenthin:llama:6.0.0` (release not yet published, by design), ROCm 10.0.0, BroomCabinet's JavaFX 21.0.12 (the JDK 21 LTS line) and JUnit 4.13.2 (a migration, not a bump).) Previous re-check 2026-10-12 (spotbugs-maven-plugin 4.10.5.0 in all 4 -- SpotBugs 4.10.5 is the first release that reads JSpecify and reported `NP_METHOD_PARAMETER_TIGHTENS_ANNOTATION` on every Lombok-generated `equals(Object)` under `@NullMarked`, 27 classes in java-llama.cpp and in BAF, answered with `lombok.addNullAnnotations = jspecify` in the shared `lombok.config` (`policies/lombok-config.md`) rather than a suppression, plus one `AT_NONATOMIC_OPERATIONS_ON_SHARED_VARIABLE` in BAF on an inner class that only inherited the outer class's multi-threaded verdict through `this$0`, made static; JLine 4.4.8 in the agent; srcmorph's managed `checker-qual` 4.3.1, which had stayed at 4.3.0 next to the 4.3.1 processor; llama.cpp b11558 → b11574 in jllama; nothing else moved since the day before, the Actions included -- Dependabot's weekly runs being the oracle for those, github.com's API being blocked from the session.) Previous re-check 2026-10-11 (palantir 2.102.0 in all 4 + `llama-atmosphere-agent`; Checker 4.3.1 and spotless 3.10.4 in all 4; the ACP Java SDK 0.80.0 in the agent, a binary-incompatible release ported the same day; langchain4j 1.22.0; `commons-codec` 1.23.0 in BAF; Python 3.10 + 3.15 in BAF's measurement-tools matrix; in jllama langchain4j 1.21.0, atmosphere-ai 4.0.72, Jetty 12.1.14, JLine 4.4.7 — none of the eight carried JLine fixes' files changed between 4.4.6 and 4.4.7 — and clang-format 23.1.3, zero-churn; jqwik stays at 1.9.3 by policy; OpenJML 21.0.28 now has binaries but is being evaluated separately; every Action on its newest release, Gradle 9.8.1, Kotlin 2.4.21 in the POMs and the Compose compiler plugin alike -- `check-versions.py` now compares the two, since Dependabot bumps only the POMs -- ROCm TheRock 10.1.0 available but 10.0.0 kept while upstream llama.cpp builds with it, OpenVINO 2026.4.1, CUDA 13.4 (13.5 not out), sccache 0.18.0, GoogleTest v1.18.0 current; AGP/androidx not re-checkable, Google's Maven being blocked from the session.) Previous re-check 2026-10-01 (palantir 2.100.0 in all 4 + `llama-atmosphere-agent`; logback 1.6.5 in BAF/jllama/srcmorph; guava 33.7.2-jre in BAF + BroomCabinet; OpenJML stays at 21.0.27 — the 21.0.28 tag (2026-10-01) has no binary assets yet; llama.cpp b11320 in jllama; BroomCabinet's h2/ojdbc8 deliberately left alone — that project is a bug reproducer pinned to the versions it reproduces against. Every Action already on its newest major, Gradle 9.8.0, AGP 9.4.0 and Compose BOM 2026.09.00 current; the androidx libraries outside the BOM could not be checked, dl.google.com being blocked from the session.) Previous re-check 2026-09-27 (sweep closed, all in one change set so the repos stay in step: spotless 3.10.3, palantir 2.99.0, nullaway 0.14.2, archunit 1.5.1 in all 4; slf4j 2.0.20 + logback 1.6.4 in BAF/jllama/srcmorph; jackson 2.22.3 in jllama + srcmorph (BAF had it from Dependabot the same morning — the usual one-repo-ahead shape); mockito 5.24.0 in BAF + BroomCabinet; langchain4j 1.20.1, atmosphere-ai 4.0.71, jline 4.4.6 and exec-maven-plugin 3.5.0 → 3.6.4 in jllama (the last in `llama-atmosphere-agent`, a standalone pom the 2026-09-20 sweep had missed while this paragraph claimed 3.6.4 for jllama); lz4-java 1.12.0 in BroomCabinet; and jllama's non-Maven pins Gradle 9.7.1 → 9.8.0, Compose BOM 2026.06.01 → 2026.09.00, appcompat 1.7.1 → 1.8.0, Compose compiler plugin 2.4.10 → 2.4.20. Earlier sweep, 2026-09-20: palantir 2.98.0 in all 4, exec-maven-plugin 3.6.4 in jllama + srcmorph, protobuf-javalite 4.36.2 in BAF, animal-sniffer 1.28 in jllama, plus jllama's non-Maven pins — GoogleTest v1.18.0, sccache 0.18.0, clang-format 23.1.1 (zero-churn: the tree was already clean under it), AGP 9.4.0, Gradle 9.7.1 — and BroomCabinet's 15 poms). The langchain4j lag this paragraph
used to record is closed — jllama is on `1.20.0`, which is Central's release. The only version
updates still on offer are pre-releases (Maven 4 betas/RCs, `slf4j-api` 2.1.0-alpha1, `log4j`
3.0.0-beta2, `maven-plugin-tools`/`maven-plugin-plugin` 4.0.0-beta-2, `maven-surefire-plugin`
milestone) or `jqwik` past the banned 1.9.3 — none adopted; streambuffer and BAF report *"All
plugins with a version specified are using the latest versions."* Two things did move on
2026-09-09: `kotlin` 2.4.10 → **2.4.20** (this file had rejected it as "an RC only", which expired
when Central published the plain release — see the retired registry row below), and the
`advanced-security/maven-dependency-submission-action` v5 → v6 drift recorded under GitHub Actions
freshness. See
[`policies/dependency-convergence-pinning.md`](policies/dependency-convergence-pinning.md) for
the pinning convention and the `DependencyConvergence` `excludedScopes` gotcha this surfaced.

> **Resolved with net.ladenthin:llama 6.0.0 (srcmorph pins it since its 1.3.0); kept as the record of a
> failure no freshness sweep finds: one repo did not build at all.** srcmorph's `srcmorph/pom.xml` pins `<llama.version>5.2.0</llama.version>`
> (commit `5b4abeb`, 2026-09-01, *"pin net.ladenthin:llama to the 5.2.0 release, not the
> snapshot"*) — but **`net.ladenthin:llama` 5.2.0 was never published.** Central's newest is
> `5.1.0`, `llama-5.2.0.pom` returns HTTP 404, and srcmorph declares no repository besides
> Central. It resolves only on a machine where an earlier `mvn install` of jllama left 5.2.0 in
> `~/.m2`, which is exactly why a local `mvn verify` kept passing. **Every srcmorph PR run since
> 2026-09-01 is red** at the first Maven step (run `33962068246`, job `101297417993`:
> `Could not find artifact net.ladenthin:llama:jar:5.2.0 in central`, BUILD FAILURE after 3.35 s),
> and the matching `main` runs were all `cancelled` by the start gate — so no red `main` was ever
> visible and the failure went unattributed for eight days. A naive revert to `5.1.0` is not
> obviously right: `229903c` had raised the pin precisely because the newer binding "can express"
> flashAttn. jllama's `main` is at `6.0.0-SNAPSHOT`, so publishing that release is the likely fix.
> Tracked in srcmorph's `TODO.md`.

#### Pinned dependencies — do-not-bump registry (cross-repo audit reference)

The single place a dependency audit should consult before "upgrading" any of these. The
**detailed rationale stays in the one repo that owns each pin** (this table only registers it so
a cross-repo sweep does not mistake a deliberate pin for a stale dependency). "Newer available"
= what `versions:display-*` offers and why it is rejected.

| Pinned dep | Version | Repos | Newer available | Why pinned — authoritative source |
|---|---|---|---|---|
| `net.jqwik:jqwik` | 1.9.3 | **all 4** (BAF, jllama, srcmorph, sb — verified 2026-09-09; this row used to omit streambuffer while the standing-policy line below already said "all 4") | 1.10.2 | 📌 prompt-injection incident, 1.10.2 still prints it (checked 2026-12-25) — [`policies/jqwik-prompt-injection.md`](policies/jqwik-prompt-injection.md) |
| ~~`com.h2database:h2`~~ | ~~2.2.224~~ → **2.6.260** | BroomCabinet (`JDbSwap`, `JOracleRowSetGetRowBug`) | — (now current) | **Retired 2026-11-09 — do not re-add.** It was held at the last Java 8 line because the reproducer compiled for Java 8. What matters there is reproducing the driver defect, not the Java floor (owner's decision, 2026-11-09), so the project compiles for Java 11 and takes H2 2.5.252, which Dependabot no longer ignores. Re-verified: the tripwire test passes and the divergence (`getRow()=2` at `afterLast()`) shows on Java 11.0.33 and 21 with ojdbc8 21.24.0.0 and 19.33.0.0; a Java 8 JRE now refuses the jar, as intended (BroomCabinet #95). 2.6.260 on 2026-12-24 (still Java 11 class files): the tripwire test passes and the divergence shows on Java 21 with ojdbc8 21.24.0.0 and 19.33.0.0. |
| `com.oracle.database.jdbc:ojdbc8` | 21.24.0.0 | BroomCabinet (`JOracleRowSetGetRowBug`) | 23.26.4.0.0 (still without `oracle/jdbc/rowset/`, checked 2026-11-09) | The `oracle.jdbc.rowset.OracleCachedRowSet` class the bug reproducer needs exists **only in the 19.x/21.x ojdbc8 lines — Oracle removed the package in 23.x**. The pin is the *major line*, not the patch: the default follows the newest 21.x (21.21.0.0 → 21.23.0.0 on 2026-10-20, after re-verifying the divergence on 21.23.0.0 and 19.32.0.0; → 21.24.0.0 on 2026-11-09, re-verified on 21.24.0.0 and 19.33.0.0, BroomCabinet #95). Rationale in that module's `pom.xml` comment + `BUG.md`. |
| `org.bouncycastle:bcprov-jdk15to18` | 1.87 | BAF | — (latest stable, checked 2026-11-14) | Pins the bitcoinj-transitive bcprov to patch GHSA-c3fc-8qff-9hwx / GHSA-p93r-85wp-75v3. Rationale in BAF `CLAUDE.md` deps table. |
| `org.apache.logging.log4j:log4j-api` + `log4j-to-slf4j` | 2.26.1 | BAF, jllama | — (already latest stable 2.x) | **Was a security pin; is now a floor guard — the CVE it was written for is no longer reachable.** Both arrive only as **test-scope** transitives of `io.github.hakky54:logcaptor` (**2.13.1** in both repos; it declares `<version.log4j>2.26.1</version.log4j>` like 2.12.7). When the pin was added, logcaptor 2.12.6 requested log4j 2.25.3, affected by CVE-2026-49844 / GHSA-qv9r-c865-cp47 (moderate), and Dependabot reported "cannot update to the required version" — so a `dependencyManagement` pin was the fix. **Both repos are now on logcaptor 2.12.7, whose own pom declares `<version.log4j>2.26.1</version.log4j>`**, i.e. exactly what the pin forces; it therefore changes nothing today and only prevents a silent regression if logcaptor ever falls back. **Decision 2026-09-05: keep the pin, reword the comments** — both pom comments claimed "logcaptor … requests 2.25.3", which stopped being true at logcaptor 2.12.7, and both now describe a lower bound instead (BAF `3fbf138`, jllama on `claude/log4j-floor-guard-and-langchain4j`). Dropping the pin was the alternative and was rejected: it costs nothing to keep and stops a logcaptor release that fell back to an affected line from regressing the test classpath silently. Do not re-open this as "stale dependency" in a future sweep. Note also what it is **not**: unrelated to the Java 8 class-file floor (that is slf4j-simple-instead-of-logback plus `checker-qual` at `provided`), which is a separate change from the same week and easy to conflate. Pinned **as a pair** because `log4j-to-slf4j` requires a matching `log4j-api`. Neither reaches a published artifact. |
| `org.slf4j:slf4j-api` (and `slf4j-simple` where shipped) | 2.0.20 | BAF, jllama, srcmorph (sb has no logger) | 2.1.0-alpha1 | Latest **stable**; newer is alpha only. Central's `<release>` element points at the alpha, so read the `<version>` list, not `<release>`, when re-checking this one. |
| ~~`org.jetbrains.kotlin`~~ | ~~2.4.10~~ → **2.4.20** | jllama (`llama-kotlin`) | — (now current) | **Retired 2026-09-09 — do not re-add.** The rationale was "latest stable; newer is an RC only", true when written; Central now carries the plain `2.4.20` release after `-Beta1/2` and `-RC/-RC2/-RC3`, so the pin expired rather than being overruled and the bump was taken. Note what did **not** move with it at the time: `android-llmservice/settings.gradle.kts` kept the Compose compiler plugin at `2.4.10`. That is a different pin against a different Kotlin — AGP 9.x supplies its own built-in Kotlin (2.2.10+) for that Gradle build, which never reads `llama-kotlin`'s property — so the two are not required to move together. (It was brought to `2.4.20` on 2026-09-27 anyway, as an ordinary freshness bump.) |
| `org.jetbrains.kotlin:*` + the Compose compiler plugin `org.jetbrains.kotlin.plugin.compose` | 2.4.21 | jllama (`llama-kotlin`, `android-llmservice`) | 2.5.0 | **CodeQL refuses Kotlin 2.5** (checked 2026-12-23), so the bump would fail the CodeQL job of every push. Take it once a `github/codeql-action` release names 2.5 as supported, in both places together: `kotlin.version` in jllama's POMs and the plugin in `android-llmservice/settings.gradle.kts`. jllama's `.github/dependabot.yml` ignores Kotlin from 2.4.30 on (what CodeQL 2.27.7 names as its limit) until then; remove that with the bump. |
| `tla2tools.jar` (tlaplus commit) | `52a6ba2`, upstream's tag 2026.12.27.014309 | streambuffer (`formal-verification.yml`, `src/test/tla/build-tools.sh`) | — (newest commit, checked 2026-12-29) | **Built from a pinned commit since 2026-12-25 (was the v1.7.4 file of 2024).** Upstream made v1.8.0 its latest release on 2026-12-14, but still replaces its `tla2tools.jar` with every commit on `master`, so a SHA-256 of that file breaks at the next one. Each build has a dated tag, which names a commit and carries no file; the build takes about 15 s. v1.7.4 can miss a violated liveness property (tlaplus issue 1523, fixed 2026-11-27). A bump is a run of `check.sh`, `trace.sh` with its controls, the `Refine*` models and `check-graph.sh` S1A. |
| `tlapm` (commit) + OCaml | `7f1d135` (2026-12-29), OCaml 5.5.2 | streambuffer (`formal-verification.yml`) | — (newest commit, checked 2026-12-29) | A commit pin, because tlapm has no tagged 1.6 release and its 1.6.0-pre asset is rolling. **No reason against a newer commit, only the cost**: `proof.sh` holds each module's obligation count and a newer Z3 can lose large steps, which then have to be split, so a bump is a full local `proof.sh` run (71 min on 3 cores) and a `tlaps-proofs` run. Raised from `ff40755` / 5.2.1 on 2026-12-24 (streambuffer #259): to `342a744`, with whose prebuilt binary all 14 modules were proved locally, then to `b02ff33`, which differs from it in tlapm's own tests only, and on 2026-12-29 to `7f1d135`, which besides changes one case of its expression printer that ended tlapm before; the first `tlaps-proofs` run in CI, which builds it with OCaml 5.5.2, was still open that day. |
| `jpf-core` (commit) | `c517709` (2026-09-17) | streambuffer (`formal-verification.yml`) | — (newest commit, checked 2026-12-29) | No upstream releases. A bump is a `jpf-interleavings` run with the `AtomicLong` model patch re-validated. Raised from `e61e396` on 2026-12-24 (streambuffer #259): the seven harnesses run locally without errors and with the same number of states as before; the CI run was still open at the merge. |
| `org.openjfx:javafx-*` | 21.0.13.1 | BroomCabinet (`JCPUThrottle`, `JScreenStreamer`) | 27.0.1 | **The JDK 21 LTS line**, which both projects build on: take its quarterly updates (21.0.12 → 21.0.13 on 2026-10-22, 21.0.13.1 on 2026-11-23), not the feature releases. |
| `junit:junit` | 4.13.2 | BroomCabinet (`JMinifloat`, `JOracleRowSetGetRowBug`, `JPersistentSocket`) | — (last JUnit 4) | Moving to JUnit Jupiter is a migration, not a bump. |
| `org.slf4j:slf4j-jdk14` | 1.7.36 | BroomCabinet (`JDbSwap`) | 2.0.20 | The Hive 4.2.1 standalone driver carries slf4j-api 1.7.30, so the binding has to stay on 1.7 (1.7.36 is the last); a 2.x binding would not bind. Rationale in that module's `pom.xml` comment. |
| Maven-4 plugin line / surefire `3.6.0-M1` | — | all | `4.0.0-beta-*` / `-M1` | Maven-3 toolchain; Maven-4 betas + milestones deliberately not adopted. |
| `ruff` (PyPI, `python-ci.yml`) | 0.17.8 | BroomCabinet | — (latest, checked 2026-12-24; passes all 14 projects) | **Pinned deliberately, bump by hand.** It was an unpinned `pip install ruff`, and ruff 0.16 widened its *default* rule set (pyupgrade, refurb, flake8-executable, …): every Python module went red on `main` with no code change. The rule set now lives explicitly in `Python/ruff.toml` (`E4`/`E7`/`E9`/`F`, the pre-0.16 default), so a ruff bump changes the tool, not the contract. Widening the rules is a separate decision. |

**Standing policy:** DO NOT UPGRADE jqwik past 1.9.3 — 📌 active in all 4 repos (see [`policies/jqwik-prompt-injection.md`](policies/jqwik-prompt-injection.md)).

**Standing policy:** run `mvn spotless:apply` before every commit that touches `.java` — 📌 active in all 4 repos ([`policies/spotless-formatting.md`](policies/spotless-formatting.md); `spotless:check` gates an early CI job in all 4, not just publish).

#### GitHub Actions freshness

**Now (2026-11-09) every `uses:` in the four repos, BroomCabinet (pinned by commit and under Dependabot since
2026-10-28), bernardladenthin/actions and workspace is pinned by commit SHA with a version comment, which Dependabot
keeps up to date. The exact versions behind those pins were re-checked that day against each action's tags: all
newest once bernardladenthin/actions v1.1.1 (actions#13) and the sweep pull requests are merged, after
claude-code-action v1.0.269 (it had drifted to five pins, 1.0.259 to 1.0.268), codeql-action v4.39.3, setup-java
v6.2.0, setup-gradle v6.4.1 and action-gh-release v3.0.4. setup-java's floating `v6` tag still points at 6.1.0:
BAF and sb, whose comments said `# v6`, got no Dependabot pull request for 6.2.0 while jllama, srcmorph and actions
did (cause not proven); the pins now say `# v6.2.0`. The profile repository's `lowlighter/metrics@latest` is the one
unpinned reference (the action's own `latest` branch, v3.34). On 2026-11-10 `anthropics/claude-code-action` moved to v1.0.271 in the four
repositories and the caller templates. The rest of this section is the history up to that
point.**

**Pin style is now uniform across all four repos** — the "two pin styles coexist" split this
section used to describe is gone. sb and BAF unpinned `github/codeql-action/*` from `v4.37.8`, and sb
unpinned `gradle/actions/setup-gradle` from `v6.3.0`, both on 2026-08-29 (sb `32b6e3c`, BAF `c01a95e`);
those pins were accidental, not deliberate. Enumerated from every `uses:` in
`.github/workflows/` on `origin/main`, 2026-09-05:

| Pin style | Actions | Repos |
|---|---|---|
| **floating major** | `github/codeql-action/{init,analyze,upload-sarif}@v4`, `gradle/actions/setup-gradle@v6`, `actions/{checkout@v7,setup-java@v6,cache@v6,upload-artifact@v7,download-artifact@v8,setup-python@v7,setup-node@v7}`, `codecov/codecov-action@v7`, `coverallsapp/github-action@v2`, `fsfe/reuse-action@v6`, `softprops/action-gh-release@v3`, `advanced-security/maven-dependency-submission-action@v6`, `anthropics/claude-code-action@v1`, and jllama's `ilammy/msvc-dev-cmd@v1` + `reactivecircus/android-emulator-runner@v2` | all 4 (where used) |
| **exact** | `google/osv-scanner-action` reusable `@v2.6.0`, `ossf/scorecard-action@v2.4.4` | all 4 |
| **exact, jllama-only** | `ggml-org/free-disk-space@v1.3.1`, `jakoch/install-vulkan-sdk-action@v1.6.0` | jllama |

`actions/setup-java` is on **`v6`** in all four (bumped from `v5`). v6 is an ESM rewrite that drops
only the legacy **`adopt`** distributions and renames `jdkFile` → `jdk-file` (deprecated alias kept);
every job here uses `temurin` (or `zulu` in `sonarqube.yml`; `microsoft` in jllama's `windows-aarch64` smoke row since 2026-10-25), all still supported, so the major bump
is a no-op for these pipelines.

**jllama: `Jimver/cuda-toolkit` retired, `ggml-org/free-disk-space` added (2026-09-27, branch
`claude/busy-archimedes-lo9uyy`).** Jimver's newest release (`v0.2.36`) and its `master` both stop at
CUDA 13.3.1, so the move to CUDA 13.4 (upstream llama.cpp's version) assembles the Windows toolkit from
NVIDIA's redist archives the way upstream's own `windows-setup-cuda` action does. `free-disk-space`
(the ggml-org fork upstream uses, newest tag) now runs first in the CUDA/ROCm/SYCL Linux build jobs and
the two emulator jobs. The same branch moves both ROCm jobs to ROCm 10.0 from TheRock (pip wheels), so
the `repo.radeon.com` apt repo and the Windows HIP SDK installer are no longer pinned anywhere.

All floating majors and the four exact-pinned actions were re-verified on **2026-09-27** (git tags of each action repo — every one already current, nothing to bump). Previous check, **2026-09-20**: `ossf/scorecard-action@v2.4.4`,
`Jimver/cuda-toolkit@v0.2.36` and `jakoch/install-vulkan-sdk-action@v1.6.0` are each the newest
release; `google/osv-scanner-action` had moved to `v2.6.0` (Dependabot landed it in BAF first, the
other three were brought up by hand — the usual staggered-weekly shape). Method note for the next
sweep: `api.github.com` and `github.com/<owner>/<repo>/releases.atom` answer `403` through this
workspace's egress proxy for third-party repos, but the harness's `WebFetch` tool reads the
`https://github.com/<owner>/<repo>/releases` HTML page fine — use that.

**Not GitHub Actions but checked in the same sweep** (jllama's Gradle side): AGP is at **9.5.3** (minimum
Gradle 9.6.0) and CI's Gradle at **9.9.4** since 2026-12-23. History: AGP 9.4.0 was adopted on 2026-09-20,
and CI's `gradle-version` went 9.7.1 → 9.8.0 on 2026-09-27. The 9.7.1 step on 2026-09-20 retired the
earlier "Gradle 9.7.1 deliberately not adopted" note, which was tied to AGP 9.3.0. See jllama `CLAUDE.md` for the AGP/Gradle pin history.

**Version drift closed 2026-09-09 — `advanced-security/maven-dependency-submission-action`
v5 → v6.** Dependabot opened this bump in **streambuffer only** (#156, merged), which is the
normal shape of Actions drift here: the four repos are meant to run the same toolchain, their
`dependabot.yml` files are identical (`maven` + `github-actions`, both weekly), but the weekly runs
are staggered, so for a few days one repo is ahead and three are behind. The other three were
brought up by hand rather than waiting (jllama `claude/kotlin-2.4.20-and-submission-action-v6`,
BAF + srcmorph `claude/dep-submission-action-v6`). v6.0.0 moves the action runtime from Node 20 to
Node 24; it was **not** adopted on faith — streambuffer's `Report` job, the job that actually runs
the action and which carries no `continue-on-error` on that step, went green on it first.

**Dependabot note — corrected 2026-09-09.** This note used to state that the `github-actions`
ecosystem "rewrites the reference to the exact release tag it's bumping to, and there is no way to
configure it to preserve the floating alias". **That is not what happened here:** Dependabot's own
commit in streambuffer #156 (`18080d3`) is exactly
`-@v5` / `+@v6` — the floating major was preserved, no exact tag appeared, and no config knob was
involved. The `versioning-strategy` knob genuinely does not exist for this ecosystem, but the
conclusion drawn from that (expect exact-tag rewrites, decide between standardizing on exact pins
or re-floating by hand) does not follow for a `@vN` reference. Re-verify before acting on it again;
do not plan a pin-style migration on the strength of the old claim.

## 2026-08-27 — CI hygiene sweep across all four Java repos

Two changes applied identically to `java-llama.cpp`, `BitcoinAddressFinder`, `streambuffer` and
`srcmorph`, plus the canonical policy they derive from.

**1. The "fork died" crash diagnostic no longer asserts a conclusion it cannot support** (10 call
sites: 6 in jllama, 2 in BAF, 1 each in sb and srcmorph, and
[`policies/ci-test-diagnostics.md`](policies/ci-test-diagnostics.md) §3.1). The step is
`if: failure()`, so it fires on *every* red job — and an ordinary assertion failure never writes a
crash log. It nonetheless printed "The fork died without the JVM writing a crash log", under a
heading that also echoed perfectly healthy server logs. It now states the observation, says plainly
that no file is the expected case for a normal test failure, and names the one signature ("The
forked VM terminated without properly saying goodbye", or an exit with no test results) that would
actually justify the JVM-abort conclusion. The policy carries a note explaining why it is worded
defensively, so it does not get "simplified" back.

**2. `publish.yml` gained a `concurrency:` group.** Every push previously started a full parallel
pipeline while the superseded ones kept draining — four were live at once in one session, which
makes "what is CI saying right now" genuinely ambiguous and wastes runner time on results nobody
reads. `cancel-in-progress` is scoped to `pull_request` **only**: a push to `main` or a `v*` tag is
a release path, and cancelling one midway could leave a partially published artifact set.

**`cancel-in-progress: false` does not, on its own, protect a release run** — the first version of
this sweep assumed it did, and that assumption was wrong. GitHub cancels a *pending* run whenever a
newer run joins the same group behind an in-progress one, and that rule is **independent of**
`cancel-in-progress`. With a plain `${{ github.workflow }}-${{ github.ref }}` group, a queued
`publish_to_central` dispatch on `main` could therefore be dropped silently by a later push to
`main`, both sharing `Publish-refs/heads/main`. The group expression now appends the unique
`github.run_id` for every non-PR run:

```yaml
group: ${{ github.workflow }}-${{ github.ref }}-${{ github.event_name == 'pull_request' && 'pr' || github.run_id }}
```

so a release run is never queued behind a sibling and can never be cancelled, while PR runs still
share a group per ref and supersede each other as intended.

Changing the expression has a **one-time** effect worth expecting rather than debugging: GitHub reads
`concurrency` from the workflow file at each run's *own* ref, so a run started before the change sits
in the old group and one started after it sits in the new one. They are different groups, so the new
push does not supersede the in-flight old run — exactly once, on the commit that lands it. It
self-heals from the next push on.

Verified: all four workflow files parse (`yaml.safe_load`) with the expected `concurrency` mapping,
and the corrected expression was confirmed empirically in java-llama.cpp — the next push cancelled
all 62 jobs of the previous PR run.
