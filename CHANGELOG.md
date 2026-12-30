## Changelog

### 7.0.0

- release: promote 7.0.0-beta1 to the stable 7.0.0 release with no SDK implementation changes

The SDK 37 migration requirements and compatibility notes below also apply to 7.0.0.

### 7.0.0-beta1

- breaking: require compile SDK 37 for consuming applications; the supported, CI-validated SDK 37 consumer baseline is AGP 9.1.1, Gradle 9.3.1, and JDK 17
- chore(deps): update OkHttp and its exported BOM from 5.4.0 to 5.5.1, including the compromised eMudhra certificate mitigation, and Okio from 3.17.0 to 3.18.1
- fix: expose OkHttp as a published API dependency so custom HTTP client builders compile without an additional OkHttp dependency
- test: retain Kotlin 2.1.20 published-consumer coverage with SDK 37 tooling, including custom HTTP client, DNS, and cookie-jar compilation, and exercise device tests on API 23, 35, and 37

**Compatibility note:** Minimum Android API 23, sample-app target SDK 36, Java 17, and published Kotlin language/API 2.2 with `kotlin-stdlib` 2.2.21 remain unchanged. SDK 37 is a compilation requirement, not a device requirement. Apps moving to AGP 9 while retaining the external Kotlin Android plugin need AGP 9's transitional opt-out settings; see the [migration instructions](README.md#migrating-to-version-7). Older AGP versions are outside Android's supported SDK 37 tooling matrix and this project's CI coverage. OkHttp modules must remain aligned, including any forced or strictly pinned dependencies in consuming apps.

### 6.3.1

- fix: reduce oversized crash reports before delivery to the default Raygun endpoint, preserving diagnostic information where possible and marking omitted data contextually (#335)
- fix: retry HTTP 413 responses once with a smaller minimal report when available, retaining the cached original after transient delivery failures (#335)
- chore(ci): bump actions/setup-java from 6.0.1 to 6.1.0 (#344)
- chore(deps): bump Gradle from 9.7.1 to 9.8.2 and Android Gradle Plugin from 9.4.1 to 9.5.0 (#350)
- chore(deps): bump Mockito Core from 5.23.0 to 5.24.0 and Mockito Kotlin from 6.3.0 to 6.4.0, and refresh dependency locks and verification metadata (#350)

**Delivery note:** Reports within the SDK's 120 KiB UTF-8 threshold remain unchanged. Oversized reports may have diagnostic data shortened or omitted during background delivery; the cached original is not rewritten and `onBeforeSend` is not invoked again. Custom endpoints receive the original payload unless they return HTTP 413.

**Compatibility note:** Compile SDK 36, minimum Android API 23, Java 17, published Kotlin language/API 2.2 and `kotlin-stdlib` 2.2.21, and OkHttp 5.4.0 remain unchanged. This release does not include the certificate mitigation in OkHttp 5.5.1. Version 6.3.1 is the final planned 6.x maintenance release; the compile SDK 37 and OkHttp migration is planned separately for 7.0.0 (#351).

### 6.3.0

- fix: deliver cached crash reports using the API key and custom endpoint captured when each report was created (#333)
- fix: publish Kotlin 2.2 metadata and `kotlin-stdlib` 2.2.21 so applications using Kotlin 2.1 can consume the SDK (#332)
- fix: remove Raygun-owned crash-report staging files after seven days and when explicitly clearing cached reports (#334)
- chore(deps): bump actions/setup-java from 6.0.0 to 6.0.1 (#336)
- chore(deps): bump Spotless from 8.10.1 to 8.10.3 (#337)
- chore(deps): bump the sample app's ConstraintLayout dependency from 2.2.1 to 2.2.2 (#341)
- chore(deps): bump the Kotlin Gradle plugin from 2.4.10 to 2.4.20 while retaining Kotlin 2.2 publication compatibility (#342)
- chore(deps): bump Android Gradle Plugin from 9.3.2 to 9.4.1 (#339)

**Compatibility note:** Cached reports written by 6.2.3 remain readable and use the current process API key and endpoint. Reports written by 6.3.0 store their API key and endpoint with the payload, but are not readable after downgrading to 6.2.3.

### 6.2.3

- fix: persist uncaught crash reports before process termination and retry delivery across app restarts (#323)
- fix: retain pending reports until delivery reaches a terminal result and preserve them across transient send or storage failures (#323)
- fix: evict the oldest cached report at capacity and trim the oldest reports when lowering the storage limit (#323)
- fix: contain `onBeforeSend` and persistence failures so they do not crash the host application (#323)
- fix: accept values from 1 to 64 for `setMaxReportsStoredOnDevice`; values outside this range are ignored (#323)
- fix: align transitive OkHttp dependencies with the OkHttp 5.4.0 BOM (#325)

**Compatibility note:** In 6.2.2 and earlier, setting `maxReportsStoredOnDevice` to `0` effectively disabled offline crash-report caching. Starting with 6.2.3, `0` is ignored and the current storage limit is retained. Set the limit to a value from 1 to 64.

### 6.2.2

- chore(ci): bump actions/setup-java from 5.6.0 to 6.0.0 and migrate the CI JDK distribution from AdoptOpenJDK to Eclipse Temurin (#314)
- chore(deps): bump the Raygun sample app dependency from 6.2.0 to 6.2.1 (#318)
- chore(deps): bump Gradle wrapper from 9.6.1 to 9.7.1 (#320)
- chore(deps): bump Android Gradle Plugin from 9.3.1 to 9.3.2 (#320)
- chore(deps): bump Spotless from 8.9.0 to 8.10.1 (#320)
- chore(deps): bump the provider's AppCompat runtime dependency from 1.7.1 to 1.8.0 (#320)
- chore(deps): refresh dependency locks and verification metadata (#320)

### 6.2.1

- chore(deps): bump actions/setup-java from 5 to 5.6.0 (#307)
- chore(deps): bump the Raygun sample app dependency from 6.0.1 to 6.2.0 (#309)
- chore(deps): bump Kotlin from 2.4.0 to 2.4.10 (#310)
- chore(deps): bump Spotless from 8.6.0 to 8.9.0 (#311)
- chore(deps): bump Android Gradle Plugin from 9.2.1 to 9.3.1 (#308)
- chore(deps): bump the Maven Publish plugin from 0.36.0 to 0.37.0 (#312)

### 6.2.0

- feat: remove the provider's direct AndroidX Core dependency while retaining compile SDK 36 compatibility (#305)
- fix: return `Unknown` when telephony metadata is unavailable or access is denied (#305)
- chore(deps): bump Kotlin from 2.3.21 to 2.4.0 (#304)
- chore(deps): bump Gson from 2.13.2 to 2.14.0 (#304)
- chore(deps): bump OkHttp from 5.3.2 to 5.4.0 (#304)
- chore(deps): bump Gradle wrapper from 9.5.1 to 9.6.1 (#304)
- chore(deps): bump actions/checkout from 6 to 7 (#298)

### 6.1.0

- chore: harden Gradle dependency resolution (#295)
- chore: clean up provider compile warnings (#289)
- chore(deps): bump Gradle wrapper from 9.5.0 to 9.5.1 (#293)
- chore(deps): bump Android Gradle Plugin from 9.2.0 to 9.2.1 (#290)
- chore(deps): bump Spotless from 8.4.0 to 8.6.0 (#291)
- chore(deps): bump Raygun sample app dependency from 6.0.0 to 6.0.1 (#292)
- chore(deps): bump Material Components from 1.13.0 to 1.14.0 (#294)

### 6.0.1

- chore(deps): bump com.squareup.okhttp3:okhttp from 5.3.0 to 5.3.2 (#282)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin from 2.3.0 to 2.3.21 (#284)
- chore(deps): bump com.raygun:raygun4android in sample app from 5.2.0 to 6.0.0 (#286)
- chore(deps): bump gradle-wrapper from 9.3.1 to 9.5.0 (#285)
- chore(deps): bump agp from 9.0.1 to 9.2.0 (#283)

### 6.0.0

- chore: build overhaul — Kotlin DSL migration, configuration cache, and build fixes (#269)
- chore(deps): migrate from AGP 8.13.2 to AGP 9.0.1 (#261)
- fix: return appropriate WorkManager Result based on HTTP response code (#260) (#267)
- chore(deps): update dependencies to latest stable versions (#270, #271) (#273)
- chore(deps): bump org.mockito.kotlin:mockito-kotlin from 6.2.3 to 6.3.0 (#276)
- chore(deps): bump androidx.core:core from 1.17.0 to 1.18.0 (#277)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#279)
- chore(deps): bump marocchino/sticky-pull-request-comment from 2 to 3 (#274)
- docs: update README examples from Groovy to Kotlin DSL (#280)

### 5.2.1

- chore(deps): bump com.vanniktech.maven.publish from 0.35.0 to 0.36.0 (#250)
- chore(deps): bump com.raygun:raygun4android from 5.1.0 to 5.2.0 (#251)
- chore(deps): bump androidx.activity:activity from 1.12.3 to 1.12.4 (#252)
- chore(deps): bump org.mockito.kotlin:mockito-kotlin from 6.1.0 to 6.2.3 (#253)

### 5.2.0

- chore: Upgrade Gradle wrapper from 8.14.2 to 9.3.1 (#247)
- chore(deps): bump org.jetbrains.kotlin.android from 2.2.21 to 2.3.0 (#246)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#244)
- chore(deps): bump com.raygun:raygun4android from 5.0.1 to 5.1.0 (#245)
- chore(deps): bump androidx.activity:activity from 1.12.2 to 1.12.3 (#242)

### 5.1.0

- fix: Update minSDKVersion for both provider and app from 21 to 23 due to dependency requirements (2026-01-04)
- fix: Update compileSDK from 35 to 36 due to dependency requirements (2026-01-04)
- chore(deps): bump AGP from 8.13.1 to 8.13.2 (2026-01-04)
- chore(deps): bump androidx.test.ext:junit from 1.2.1 to 1.3.0 (#237) (2026-01-04)
- chore(deps): bump com.diffplug.spotless from 8.0.0 to 8.1.0 (#238) (2026-01-04)
- chore(deps): bump androidx.activity:activity from 1.10.1 to 1.12.2 (2026-01-04)
- chore(deps): bump androidx.work:work-runtime from 2.10.3 to 2.11.0 (2026-01-04)
- chore(deps): bump androidx.core:core from 1.16.0 to 1.17.0 (2026-01-04)

### 5.0.1

- fix: RaygunMessage property names (#230) (2025-11-10)
- fix: #227 concurrent modification error (#228) (2025-11-09)
- chore(deps): bump androidx.core:core from 1.16.0 to 1.17.0 (#223) (2025-11-01)
- chore(deps): bump com.android.tools.build:gradle from 8.11.0 to 8.13.0 (#225) (2025-11-01)
- chore(deps): bump org.jetbrains.kotlin.android from 2.2.10 to 2.2.21 (#226) (2025-11-01)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#224) (2025-11-01)
- chore(deps): bump com.squareup.okhttp3:okhttp from 5.1.0 to 5.3.0 (#222) (2025-11-01)
- chore(deps): bump com.diffplug.spotless from 7.2.1 to 8.0.0 (#220) (2025-10-01)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#221) (2025-10-01)
- chore(deps): bump com.google.android.material:material (#218) (2025-10-01)
- chore(deps): bump com.google.code.gson:gson from 2.13.1 to 2.13.2 (#219) (2025-10-01)
- chore(deps): bump org.mockito.kotlin:mockito-kotlin from 6.0.0 to 6.1.0 (#217) (2025-10-01)
- chore(deps): bump org.mockito.kotlin:mockito-kotlin from 5.4.0 to 6.0.0 (#213) (2025-09-02)
- chore(deps): bump com.squareup.okhttp3:okhttp from 4.12.0 to 5.1.0 (#216) (2025-09-02)
- chore(deps): bump org.jetbrains.kotlin.android from 2.2.0 to 2.2.10 (#212) (2025-09-02)
- chore(deps): bump com.diffplug.spotless from 7.0.4 to 7.2.1 (#214) (2025-09-02)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#215) (2025-09-02)
- chore(deps): bump actions/setup-java from 4 to 5 (#209) (2025-09-02)
- chore(deps): bump amannn/action-semantic-pull-request from 5 to 6 (#211) (2025-09-02)
- chore(deps): bump actions/checkout from 4 to 5 (#210) (2025-09-02)
- chore(deps): bump androidx.work:work-runtime from 2.10.2 to 2.10.3 (#207) (2025-08-01)
- chore(deps): bump androidx.test:runner from 1.6.2 to 1.7.0 (#206) (2025-08-01)
- chore(deps): bump androidx-test-espresso from 3.6.1 to 3.7.0 (#208) (2025-08-01)
- chore(deps): bump androidx.test:rules from 1.6.1 to 1.7.0 (#205) (2025-08-01)

### 5.0.0

- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#202) (2025-07-01)
- chore(deps): bump org.jetbrains.kotlin.android from 2.1.21 to 2.2.0 (#201) (2025-07-01)
- chore(deps): bump com.raygun:raygun4android from 4.2.1 to 4.2.2 (#200) (2025-07-01)
- chore(deps): bump androidx.appcompat:appcompat from 1.7.0 to 1.7.1 (#199) (2025-07-01)
- chore(deps): bump androidx.work:work-runtime from 2.10.1 to 2.10.2 (#198) (2025-07-01)
- chore(deps): bump com.android.tools.build:gradle from 8.10.1 to 8.11.0 (#197) (2025-07-01)

BREAKING CHANGE: Migration from Java to Kotlin

The library has been fully migrated from Java to Kotlin. Although most public methods have retained their previous signatures and behavior, there are some changes you should be aware of. For detailed information on what has changed and to ensure smooth integration, please consult the updated README.md.

### 5.0.0-alpha3

- backport changes in hotfix 4.2.2
- fix(provider): pass messages as files to workmanager to avoid max size limit

### 5.0.0-alpha2

- fix(provider): order of imports triggered spotless (2025-05-30)
- fix(provider): deprecated statFs props (#188) (2025-05-29)
- fix(provider): deprecate locale (#187) (2025-05-29)
- fix(provider): #180 deprecated display metrics (#185) (2025-05-29)
- fix(provider): #179 deprecated CPU_ABI (#186) (2025-05-29)
- fix(provider): #178 replace deprecated connectivity APIs (#184) (2025-05-29)
- fix(provider): #182 replace deprecated newInstance (#183) (2025-05-29)
- fix(app): StrictMode rules fixes in demo app (#177) (2025-05-12)
- chore(deps): bump com.android.tools.build:gradle from 8.9.2 to 8.10.1 (#191) (2025-06-02)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#193) (2025-06-02)
- chore(deps): bump org.jetbrains.kotlin.android from 2.1.20 to 2.1.21 (#194) (2025-06-02)
- chore(deps): bump com.diffplug.spotless from 7.0.3 to 7.0.4 (#192) (2025-06-02)

### 5.0.0-alpha1

- feat: convert "util" packages to Kotlin (#167) (2025-04-25)
- feat: RUM package to Kotlin (#166) (2025-04-25)
- feat!: Convert network package to Kotlin (#165) (2025-04-25)
- feat!: Raygun Logger and RUM data classes to Kotlin (#164) (2025-04-18)
- feat!: Crash reporting message as Kotlin dataclasses (#162) (2025-04-14)
- feat: Converted RaygunEnvironmentMessage to Kotlin (#161) (2025-04-09)
- docs: restructure README.md (#175) (2025-05-06)
- refactor: root package classes to Kotlin (#169) (2025-05-05)
- refactor: converted workers to Kotlin (#168) (2025-05-05)
- chore(deps): bump com.android.tools.build:gradle from 8.9.1 to 8.9.2 (#174) (2025-05-01)
- chore(deps): bump com.google.code.gson:gson from 2.12.1 to 2.13.1 (#173) (2025-05-01)
- chore(deps): bump com.diffplug.spotless from 7.0.2 to 7.0.3 (#172) (2025-05-01)
- chore(deps): bump androidx.work:work-runtime from 2.10.0 to 2.10.1 (#171) (2025-05-01)
- chore(deps): bump androidx.core:core from 1.15.0 to 1.16.0 (#170) (2025-05-01)
- chore(deps): bump com.android.tools.build:gradle from 8.8.2 to 8.9.1 (#158) (2025-04-01)
- chore(deps): bump com.raygun:raygun4android from 4.1.1 to 4.2.1 (#159) (2025-04-01)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#157) (2025-04-01)
- chore(deps): bump org.jetbrains.kotlin.android from 2.1.10 to 2.1.20 (#156) (2025-04-01)

BREAKING CHANGE: Migration from Java to Kotlin

The library has been fully migrated from Java to Kotlin. Although most public methods have retained their previous signatures and behavior, there are some changes you should be aware of. For detailed information on what has changed and to ensure smooth integration, please consult the updated README.md.

### 4.2.2

- fix(provider): pass messages as files to workmanager to avoid max size limit

### 4.2.1

- perf(provider): encode message as bytearray check max size (#154) (2025-03-18)
- fix(app): move buttons up to fix smaller screens (#153) (2025-03-18)

### 4.2.0

- feat(provider): #70 custom OkHttpClient (#150) (2025-03-11)
- fix(provider): Support message payloads larger than 10KB (#151) (2025-03-18)
- fix(provider): missing archives and bump version to 4.1.1 (#149) (2025-03-11)
- docs: Update README.md (2025-03-12)
- docs: Update CHANGELOG.md (2025-03-11)

### v4.1.1

- feat: RUM support for Fragments (#131) (2025-01-17)
- feat: Migrating from IntentService to WorkManager (#133) (2025-01-16)
- feat: new public method to allow sending simple strings (#122) (2024-10-14)
- Quick fix for #94. (2024-09-06)
- chore(deps): bump com.android.tools.build:gradle from 8.7.3 to 8.8.2 (#146) (2025-03-05)
- chore(deps): bump org.jetbrains.kotlin.android from 1.8.22 to 2.1.10 (#144) (2025-03-05)
- chore(deps): bump com.diffplug.spotless from 6.25.0 to 7.0.2 (#143) (2025-03-05)
- chore(deps): bump androidx.activity:activity from 1.10.0 to 1.10.1 (#145) (2025-03-02)
- chore(deps): bump androidx.constraintlayout:constraintlayout (#142) (2025-03-02)
- chore(deps): bump androidx.work:work-runtime from 2.9.1 to 2.10.0 (#138) (2025-02-02)
- chore(deps): bump androidx.activity:activity from 1.8.0 to 1.10.0 (#139) (2025-02-02)
- chore(deps): bump com.google.code.gson:gson from 2.11.0 to 2.12.1 (#141) (2025-02-02)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#137) (2025-02-02)
- chore(deps): bump mockito from 3.11.2 to 5.2.0 (#126) (2025-01-31)
- chore(deps): bump org.jetbrains.kotlin:kotlin-gradle-plugin (#128) (2025-01-31)
- chore: Code formatting in provider sourcecode (#130) (2024-12-12)
- chore: Project upgrades to run on Android Studio 2024.2.1 Patch 3 (#129) (2024-12-12)
- chore(deps): bump androidx.constraintlayout:constraintlayout (#124) (2024-12-12)
- chore(deps): bump androidx.core:core from 1.13.1 to 1.15.0 (#123) (2024-12-12)
- OKHttp to 4.12.0 (#121) (2024-10-14)
- chore: Collection of dependabot changes (#120) (2024-10-10)
- chore: Testing infrastructure (#119) (2024-10-10)
- chore(deps): bump androidx.test.espresso:espresso-core (#108) (2024-09-06)
- chore(deps): bump androidx.appcompat:appcompat from 1.6.1 to 1.7.0 (#111) (2024-09-06)
- chore(deps): bumps Spotless to 6.25.0 and associated fixes. (2024-09-06)
- chore(deps): bump com.squareup.leakcanary:leakcanary-android (#110) (2024-09-05)
- chore(deps): bump com.google.code.gson:gson from 2.8.9 to 2.11.0 (#112) (2024-09-05)
- Ran spotless checks from root for the first time and it found more to correct. (2024-09-05)
- Changed build management for resources after investigating the new Gradle settings. (2024-09-05)
- Merge pull request #107 from MindscapeHQ/feature/#102-dependencies (2024-09-05)
- Formatting result (2024-09-03)
- Tweaking formatting rules (2024-09-03)
- Dependabot integration using the Gradle version library setup. (2024-09-03)
- Merge pull request #106 from MindscapeHQ/feature/#100-templates (2024-09-03)
- Transition to using a Gradle library version management file and re-wiring, so that we can use dependabot and generate BOMs etc. (2024-09-02)
- Merge pull request #105 from MindscapeHQ/feature/#103-linting-formatting (2024-09-02)
- Added issue and PR templates. (2024-08-31)
- Spotless run to cleanup and normalize formatting. (2024-08-31)
- Added Spotless for code project-wide code-formatting. (2024-08-31)
- Merge pull request #99 from MindscapeHQ/feature/#98-feedbackonbuttons (2024-08-31)
- Added some screenshots of the sample app and mentioned in documentation. (2024-08-30)
- Changing the way 2nd activity is called so that a snackbar can be shown on return properly. (2024-08-30)
- Enabling multi-dexing for the sample app. (2024-08-30)
- Added some UI Snackbars as action indicators. (2024-02-21)
- Added material to sample app for Snackbar component (2024-02-21)
- Fixed wrong tool context (2024-02-21)
- ci: Add connected test to GH CI (#136) (2025-01-31)
- ci: #90 add CI workflow (#132) (2025-01-14)

### v4.1.0

The content of v4.1.0 is identical to v4.1.1.

Unfortunately we made a mistake when releasing v4.1.0 to Maven Central and it got published in an incomplete state.

Please use v4.1.1 instead.

### v4.1.0-alpha2

- Gradle 8, AGP 8.1.1
- Fix: Sample app displayed wrong provider version
- Internal: Introduced gitflow process

### v4.1.0-alpha1

- Upgrade repo and all dependencies to SDK 34, Android X (#83) and others.
- Documented Timber linting behaviour and solution (#69).
- Upgraded all builds to Gradle 7.x to work correctly with Android Studio Giraffe (2022.3.1)

### v4.0.2-beta1

- Added additional RaygunClient.init() entry point to make usage from within cross-platform libraries more accessible (#72)
- Debug build of the sample app now includes LeakCanary

### v4.0.1

- Fixes for an issue with breadcrumb processing (#64) and improved general parsing of the stack trace
- Fixes inability to use CrashReporingOnBeforeSend interface due to wrong visibility (#63)
- Safeguard against slightly obscure "out of files" scenario that can cause File.listFiles() to return null (#62)
- General improvements to the sample app:
  - Refactoring of sample app into its own namespace
  - Samples for breadcrumb handling
  - Samples for intercepting the crash reporting data

### v4.0.0

- Minor internal changes to memory handling
- Linting cleanup

### v4.0.0-beta3

- API changes for setting and working with custom data: the field userCustomData is now being referred to as customData. This is reflected in API method changes.
- Documentation for both Raygun4Android Gradle tasks
- Added Timber 4.7.1 dependency for debug/prod logging

### v4.0.0-beta2

This is a major release and has a variety of breaking changes, depending on your use cases. This is an overview of the most important and visible changes:

- The Maven groupID for loading RG4A has changed to com.raygun.
- The build process now uses Gradle, the Maven build process has been removed without replacement.
- Project setup optimised for Android Studio 3.1+:
  - app module build sample app
  - provider module is an Android Library project and creates .aar artifacts
- Various improvements to sample app
- The background services are now a JobIntentService to better deal with background limitations in Android 8+. This will behave as a Service on Android 7 and earlier devices.
- Sending POST data to the Raygun backend has been refactored to using Okhttp3. RG4A therefore has a new implementation dependency on this library.
- Build requirements have been updated to compileSDK 28 and minSDK 16+.
- There is a new convenience constructor on RaygunUserInfo to create a user object that only has an identifier.
- All deprecated functionality from 3.x has been removed.
- Custom endpoints are supported now.
- You can change the default of 64 reports being stored to a lower value now.
- General API cleanup and changes to Pulse -> all renamed RUM now
- Removed uuid field from RaygunUserInfo
- You have to enable individual products now before being able to use them.
- Changes to RUM and Pulse APIs
- The post() functions in RaygunClient have been removed.

### v3.0.6

- Fixed null reference exception when building crash report messages. We now send messages using a JobIntentService to improve compatibility with the latest Android versions. IMPORTANT: Support for API versions 9 to 15 has been discontinued from this release due to that.

### v3.0.5

- Fixing timing issue from ConnectivityManager in RaygunPostService (#41), adding null checks around intent extras being null that should never be null (XRAY-1898)

### v3.0.4

- Fixing NPE in RaygunPostService (#34, PR #37); RaygunErrorMessage can now accept any Throwable (PR #33); Pulse now checks for connectivity (PR #38)

### v3.0.3

- Bug fix: removing println from code (PR #36)

### v3.0.2

- Allowing all properties of the RaygunMessageDetails to be modifiable during the onBeforeSend callback.

### v3.0.1

- Update sample app in repository to remove usage of deprecated methods on RaygunClient

### v3.0.0

- Add support for Pulse for Mobile (automatic network call tracking etc)

### v2.1.1

- Added MY_PACKAGE_REPLACED intent receiver and guard against spurious null Context seen on some devices when checking net connection

### v2.1.0

- Add OnBeforeSend implementation; expose setGroupingKey

### v2.0.0

- Replace deprecated Apache HTTP library with HttpUrlConnection; change packaging format to AAR for Android Studio/Gradle compatibility

### v1.3.0

- Provide device network connectivity state under Request section; aAdded RaygunClient.SetTags() and SetUserCustomData() to provide objects that will be attached to all exceptions

### v1.2.1

- Fix: only distinct device IPs are transmitted

### v1.2.0

- Added device IP data (shown in the 'Request' tab in the Raygun dashboard)

### v1.1.0

- Add new user info properties, bump Gson to 2.2.4

### v1.0.5

- Guard against a spurious NullPointerException caused by the posting service

### v1.0.4

- JSON payload now encoded in UTF-8, fixes issues with post-ASCII chars (e.g Cyrillic) were displayed as '?' in Raygun dashboard

### v1.0.3

- Improved version tracking support

### v1.0.2

- Added SetUser method for unique user tracking/customers.

### v1.0.1

- Added caching of messages to disk when network unavailable & post them when it becomes available again; several bug fixes relating to the posting service. This version is recommended; do not use 1.0.0.

### v1.0.0

- Completed initial version with background service for performing posting, API key read from AndroidManifest and more.

### v0.0.1

- Initial release with basic functionality.
