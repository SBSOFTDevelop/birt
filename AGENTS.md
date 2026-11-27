# AGENTS.md

SBSOFT fork of Eclipse BIRT 4.21 (`org.eclipse.birt:*:4.21.0-SNAPSHOT`). Upstream is `eclipse-birt/birt`; this fork's remote is `SBSOFTDevelop/birt`. The fork adds SBSOFT branding and Russian localization (e.g. `core/org.eclipse.birt.branding/plugin.xml`, `UI/org.eclipse.birt.report.designer.ui.rcp/.../nls/*_ru_RU.properties`); keep those changes.

Branches present: `develop` (currently checked out), `master`, `sbsoft-release`, `designer`. Confirm the target branch before committing/pushing.

## Build model (read before editing)

- OSGi/Tycho multi-module Maven build. Each bundle is a directory with `META-INF/MANIFEST.MF`, `build.properties`, `plugin.xml`, and a thin `pom.xml` (`eclipse-plugin`, `eclipse-test-plugin`, `eclipse-feature`, `eclipse-repository`).
- Dependencies are declared in `META-INF/MANIFEST.MF` (`Require-Bundle` / `Import-Package`) and `build.properties`, not in `<dependencies>`. Editing only the pom will not put a library on the bundle classpath.
- Third-party bundles are resolved from the pinned p2 target `build/org.eclipse.birt.target/org.eclipse.birt.target.target` (Eclipse/Orbit/Jetty/JustJ repositories). To use a new library, add it to that target definition, the consuming `MANIFEST.MF`, and any shipped feature/product.
- Build with JDK 21 + Maven 3.9.x (no Maven wrapper). The root compiler uses `release 11` while bundles declare `Bundle-RequiredExecutionEnvironment: JavaSE-21`; avoid Java 12+ language features in shared plugin code.

## Commands

- Fast compile/package, no tests: `mvn clean verify -DskipTests=true` (command from README).
- CI-equivalent: `mvn clean verify --no-transfer-progress -U -DskipTests=false` (`.github/workflows/ci.yml`).
- Targeted module build: `mvn verify -DskipTests=false -pl <relative/module/path> -am`.
  This needs the target-platform artifact in `~/.m2`; run a full build first or `mvn install -pl build/org.eclipse.birt.target -am`, otherwise p2 resolution fails.
- The first build downloads the entire target platform from `download.eclipse.org` and is slow/network-bound. A full `verify` also assembles all-in-one/runtime products for five OS/arch environments, so use `-pl` while iterating.
- `mvn test` does not run these tests; Tycho Surefire runs during `verify`.

## Tests

- Test modules are `eclipse-test-plugin` directories: component tests sit beside their code (`core/...core.tests`, `engine/...engine.tests`, etc.); legacy end-to-end suites are under `testsuites/`.
- Most test plugins pin `<testClass>` to an `AllTests` JUnit 3 suite (e.g. `org.eclipse.birt.report.tests.engine.AllTests`). New test classes must be registered in that suite or they will not run.
- The root pom configures `tycho-surefire` with `skipTests=true`; only plugins that override it with `<skipTests>${skipTests}</skipTests>` execute under Maven. `viewer/org.eclipse.birt.report.viewer.tests` and `UI/org.eclipse.birt.report.designer.ui.preview.test` do not override, so run them from the PDE `.launch` configs instead.
- `testsuites/org.eclipse.birt.report.tests.chart` is controlled by `-DtestOnCentos` (`false` locally, `true` in the Jenkinsfile) for some regression tests.
- UI/SWT tests need a display; Jenkins wraps the Maven build in Xvnc.

## Layout

- `core/` runtime core; `data/` data engine, ODA drivers, sample DB; `model/` report object model; `engine/` report engine and emitters (HTML/PDF/Excel/PPTX/ODF); `chart/` chart engine and UI; `xtab/` crosstab; `UI/` RCP report designer; `viewer/` web viewer (Jetty/JSP); `docs/` Eclipse help; `nl/` translation fragments.
- `features/` feature definitions; `build/birt-packages/` product packaging (all-in-one, runtime, OSGi runtime, NL packages). Branding/product changes usually span `core/org.eclipse.birt.branding`, `UI/...rcp`, and `build/birt-packages/birt-report-all-in-one`.
- `build/org.eclipse.birt.target/*.launch` are ready-made PDE run configurations for the individual test suites.
- `promotion/` is only built with `-Ppromote` (release promotion, CI only).

## Gotchas

- Many modules contain generated `target/` trees, including complete multi-platform product assemblies under `build/birt-packages/*/target`. Never edit them, and exclude `**/target/**` from searches.
- Root-level `org.apache.ant-*.jar`, `org.eclipse.pde.build-*.jar`, `org.eclipse.jdt.debug-*.jar`, etc. are downloaded build helpers ignored by `.gitignore`; do not commit or "fix" them.
- Versions are `4.21.0-SNAPSHOT` in poms and `4.21.0.qualifier` in manifests; existing bundles require `[4.21.0,5.0.0)`. Use the `tycho-versions-plugin` for a coordinated bump instead of hand-editing versions.
- `copy-settings` is an IDE/Eclipse workspace helper that rewrites `.settings` files; it is not part of the Maven build.
- The Windows launcher icon `build/birt-packages/birt-report-all-in-one/images/birt.ico` must be a multi-image ICO with 16/32/48/256 (32-bit) and 16/32/48 (8-bit) entries. Tycho's `IconExe` silently leaves the default Eclipse icon for any missing size, so a single-size ICO makes `sbdesigner.exe` show the Eclipse icon.
