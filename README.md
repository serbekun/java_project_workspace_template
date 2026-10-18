# Java App Template

A Gradle-based Java project template: Java 25, Gradle Wrapper 9.8.1, JUnit 6 + AssertJ + Mockito,
`application` and `shadow` (fat JAR) plugins.

The template works out of the box — there are no empty fields or stub values in it.
`./gradlew build test run` succeed right after cloning. Everything below is about renaming
things for your own project, not about filling in blanks.

## Requirements

- JDK 25 (Gradle can discover a compatible local toolchain)

## Commands

```sh
./gradlew build
./gradlew test
./gradlew run
./gradlew shadowJar
```

The fat JAR is created under `build/libs/`.

## What to change for your own project

Template defaults: project name `java-app-template`, group `com.serbekun`,
package `com.serbekun.app`.

| # | File | Line / place | Current value | Change to |
|---|------|--------------|---------------|-----------|
| 1 | `settings.gradle` | `rootProject.name` | `java-app-template` | your project name (also the JAR file name) |
| 2 | `build.gradle` | `group` | `com.serbekun` | your groupId, e.g. `com.example` |
| 3 | `build.gradle` | `version` | `0.1.0-SNAPSHOT` | your initial version |
| 4 | `build.gradle` | `application { mainClass }` | `com.serbekun.app.Main` | fully qualified name of your main class |
| 5 | `build.gradle` | `JavaLanguageVersion.of(25)` | `25` | another JDK version, if needed |
| 6 | `src/main/java/com/serbekun/app/` | package directory | `com/serbekun/app` | directories matching your package |
| 7 | `src/main/java/com/serbekun/app/Main.java` | `package` + `main` body | prints `Hello, world!` | your entry-point code |
| 8 | `src/test/java/com/serbekun/app/` | package directory | `com/serbekun/app` | same package as in `main` |
| 9 | `src/test/java/com/serbekun/app/MainTest.java` | `package` + the test itself | startup smoke test | your tests |
| 10 | `AGENTS.md` | title and `Main class` | `Java App Template`, `com.serbekun.app.Main` | your project name and main class |
| 11 | `LICENSE` | line `Copyright (c) 2026 Mishchenko  Sergey` | MIT, 2026 | your year and name (or a different license) |
| 12 | `README.md` | the whole file | this text | your project description; delete this "What to change" section |

### Renaming the package in one go

Replace `com/example/myapp` and `com.example.myapp` with your own values:

```sh
OLD_DIR=com/serbekun/app
NEW_DIR=com/example/myapp
OLD_PKG=com.serbekun.app
NEW_PKG=com.example.myapp

for root in src/main/java src/test/java; do
  mkdir -p "$root/$NEW_DIR"
  mv "$root/$OLD_DIR"/* "$root/$NEW_DIR"/
done
find src -name '*.java' -exec sed -i "s/$OLD_PKG/$NEW_PKG/g" {} +
sed -i "s/$OLD_PKG/$NEW_PKG/g" build.gradle AGENTS.md
find src -type d -empty -delete
```

Then update `group` and `rootProject.name` by hand (rows 1–2 of the table).

### Verifying no template leftovers remain

```sh
grep -rn "serbekun\|java-app-template\|Hello, world" \
  --exclude-dir=.git --exclude-dir=.gradle --exclude-dir=build --exclude-dir=bin .
```

Empty output (except `LICENSE`, if you kept the author name) means no template values
are left in the repository.

### What you do not need to clean up

- `.gradle/`, `build/`, `bin/` — generated directories, already in `.gitignore`.
  If they are left over locally, remove them: `rm -rf .gradle build bin`.
- `gradlew`, `gradlew.bat`, `gradle/wrapper/` — the Gradle Wrapper, carried over as is.
  Upgrade it with `./gradlew wrapper --gradle-version <version>`.
- `.gitattributes` — line-ending rules for `gradlew`/`*.bat`, no changes needed.
