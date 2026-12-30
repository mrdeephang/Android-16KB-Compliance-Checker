# Android 16 KB Page Size Compliance Checker & Complete Migration Guide

Google requires all apps and app updates targeting **Android 15 (API level 35) or higher** that include native code (`.so` libraries) to support **16 KB memory page sizes** on 64-bit devices.

This repository provides:
1. **[`checkScript.sh`](./checkScript.sh)** — An automated CLI script to audit your `.apk`, `.aab`, `.apex`, or native `lib/` directory for 16 KB ELF segment alignment and APK zip-alignment.
2. **A Complete End-to-End Guide** — Everything you need to upgrade your **NDK version, AGP/Gradle, Flutter SDK, React Native/Unity/Rust/other frameworks, native C/C++ code, third-party SDKs, packaging config, and 16 KB emulator/device testing** so you can fix every 16 KB compliance issue in one place.

---

## Table of Contents

- [1. What Is the Android 16 KB Page Size Requirement?](#1-what-is-the-android-16-kb-page-size-requirement)
  - [Who Is Affected?](#who-is-affected)
  - [Google Play Enforcement & Timeline](#google-play-enforcement--timeline)
- [2. Quick Start: Check Your App with `checkScript.sh`](#2-quick-start-check-your-app-with-checkscriptsh)
  - [Prerequisites](#prerequisites)
  - [Run the Script](#run-the-script)
  - [Understanding the Script Output](#understanding-the-script-output)
- [3. Minimum Required Versions (At a Glance)](#3-minimum-required-versions-at-a-glance)
- [4. Native Android (Kotlin / Java) — Update NDK, AGP & Gradle](#4-native-android-kotlin--java--update-ndk-agp--gradle)
  - [Step 1: Install NDK r28+ & Build-Tools 35.0.0+](#step-1-install-ndk-r28--build-tools-3500)
  - [Step 2: Update Gradle, Version Catalog (`libs.versions.toml`) & AGP (8.5.1+)](#step-2-update-gradle-version-catalog-libsversionstoml--agp-851)
  - [Step 3: Configure `ndkVersion` in Your App Module (Kotlin / Java)](#step-3-configure-ndkversion-in-your-app-module-kotlin--java)
  - [Step 4: Configure ELF 16 KB Alignment by NDK Version](#step-4-configure-elf-16-kb-alignment-by-ndk-version)
  - [Step 5: Configure Native Library Packaging (`useLegacyPackaging`)](#step-5-configure-native-library-packaging-uselegacypackaging)
- [5. Flutter Complete 16 KB Migration Guide](#5-flutter-complete-16-kb-migration-guide)
  - [Step 1: Update Your Flutter SDK Version](#step-1-update-your-flutter-sdk-version)
  - [Step 2: Update Gradle & AGP in `android/`](#step-2-update-gradle--agp-in-android)
  - [Step 3: Pin a 16 KB-Compatible `ndkVersion` (and Fix NDK Mismatch Warnings)](#step-3-pin-a-16-kb-compatible-ndkversion-and-fix-ndk-mismatch-warnings)
  - [Step 4: Update Packaging Settings in `android/app/build.gradle(.kts)`](#step-4-update-packaging-settings-in-androidappbuildgradlekts)
  - [Step 5: Update Custom C/C++ / FFI Plugins (If Any)](#step-5-update-custom-cc--ffi-plugins-if-any)
  - [Step 6: Audit & Upgrade Third-Party `pub.dev` Packages](#step-6-audit--upgrade-third-party-pubdev-packages)
  - [Step 7: Clean, Build & Verify](#step-7-clean-build--verify)
- [6. React Native & Expo Complete 16 KB Migration Guide](#6-react-native--expo-complete-16-kb-migration-guide)
  - [Step 1: Upgrade React Native (0.77.0+) or Expo (SDK 53+)](#step-1-upgrade-react-native-0770-or-expo-sdk-53)
  - [Step 2: Update Gradle, AGP & NDK in Bare React Native (`android/`)](#step-2-update-gradle-agp--ndk-in-bare-react-native-android)
  - [Step 3: Configure Expo via `expo-build-properties`](#step-3-configure-expo-via-expo-build-properties)
  - [Step 4: Configure Packaging & Custom C++ / TurboModules](#step-4-configure-packaging--custom-c--turbomodules)
  - [Step 5: Audit & Upgrade Third-Party Native npm Packages](#step-5-audit--upgrade-third-party-native-npm-packages)
  - [Step 6: Clean, Build & Verify](#step-6-clean-build--verify)
- [7. Kotlin Multiplatform (KMP) & Compose Multiplatform](#7-kotlin-multiplatform-kmp--compose-multiplatform)
  - [Pure KMP vs Compose Multiplatform (`libskiko.so`)](#pure-kmp-vs-compose-multiplatform-libskikoso)
  - [Configure KMP Gradle, Version Catalog & Packaging](#configure-kmp-gradle-version-catalog--packaging)
  - [Audit KMP Native & `cinterop` Dependencies](#audit-kmp-native--cinterop-dependencies)
- [8. Other Game Engines & Languages](#8-other-game-engines--languages)
  - [Unity](#unity)
  - [Unreal Engine](#unreal-engine)
  - [Godot](#godot)
  - [.NET MAUI / .NET for Android](#net-maui--net-for-android)
  - [Capacitor & Cordova](#capacitor--cordova)
  - [Rust (`cargo-ndk` / `cdylib`)](#rust-cargo-ndk--cdylib)
  - [Go (`gomobile` / `cgo`)](#go-gomobile--cgo)
- [9. Fix C, C++, Kotlin & Java Code (Page-Size Agnostic Code)](#9-fix-c-c-kotlin--java-code-page-size-agnostic-code)
  - [Query Page Size Dynamically in Kotlin & Java (`Os.sysconf`)](#query-page-size-dynamically-in-kotlin--java-ossysconf)
  - [Replace Hardcoded `PAGE_SIZE` and `4096` in C/C++](#replace-hardcoded-page_size-and-4096-in-cc)
  - [Fix `mmap()`, `mprotect()`, and Page-Aligned Buffers](#fix-mmap-mprotect-and-page-aligned-buffers)
  - [Fix `error: use of undeclared identifier 'PAGE_SIZE'` on NDK r28+](#fix-error-use-of-undeclared-identifier-page_size-on-ndk-r28)
  - [Remove Deprecated RenderScript (`libRSSupport.so` and `librsjni.so`)](#remove-deprecated-renderscript-librssupportso-and-librsjniso)
  - [Android 16 Compatibility Mode (`android:pageSizeCompat`)](#android-16-compatibility-mode-androidpagesizecompat)
- [10. Verify & Audit Without Guessing (All Official Checks)](#10-verify--audit-without-guessing-all-official-checks)
  - [Method 1: Android Studio APK Analyzer](#method-1-android-studio-apk-analyzer)
  - [Method 2: `llvm-objdump` & `llvm-readelf` (Command Line)](#method-2-llvm-objdump--llvm-readelf-command-line)
  - [Method 3: `zipalign` Verification (APK)](#method-3-zipalign-verification-apk)
  - [Method 4: `bundletool` Verification (AAB)](#method-4-bundletool-verification-aab)
  - [Method 5: Google Play Console App Bundle Explorer](#method-5-google-play-console-app-bundle-explorer)
  - [How to Find Which Dependency Owns an Unaligned `.so` File](#how-to-find-which-dependency-owns-an-unaligned-so-file)
  - [Prebuilt `.so` Files, Dynamic Feature Modules & Why `patchelf` Cannot Fix 16 KB](#prebuilt-so-files-dynamic-feature-modules--why-patchelf-cannot-fix-16-kb)
- [11. Test on 16 KB Emulators & Physical Devices](#11-test-on-16-kb-emulators--physical-devices)
  - [Option A: Android Emulator with 16 KB System Image](#option-a-android-emulator-with-16-kb-system-image)
  - [Option B: Physical Pixel Device (Developer Options)](#option-b-physical-pixel-device-developer-options)
  - [Verify the Runtime Page Size & Inspect Logs](#verify-the-runtime-page-size--inspect-logs)
- [12. Automate 16 KB Checks in CI/CD (GitHub Actions)](#12-automate-16-kb-checks-in-cicd-github-actions)
- [13. Troubleshooting & Common Errors](#13-troubleshooting--common-errors)
- [14. Official Documentation & References](#14-official-documentation--references)

---

## 1. What Is the Android 16 KB Page Size Requirement?

Historically, Android used a **4 KB (4,096 bytes)** memory page size. Modern 64-bit devices with larger RAM increasingly support **16 KB (16,384 bytes)** memory page sizes for faster app launches, lower power consumption, and improved system performance.

If an app bundles native shared libraries (`.so` files) whose ELF `LOAD` segments are only aligned to **4 KB (`2**12` / `0x1000`)**, or whose uncompressed `.so` entries inside the APK are not aligned on 16 KB boundaries, the app can fail to install, fail `dlopen()`, or crash (`UnsatisfiedLinkError`, `SIGSEGV`, `SIGBUS`) on 16 KB devices — and fail Google Play compliance checks.

To be 16 KB compliant, your app needs **all three layers** to be ready:
1. **ELF segment alignment (`2**14` / `0x4000` / 16384 bytes)** in every 64-bit native `.so` file (`arm64-v8a` and `x86_64`), including your own code, framework runtimes (`libflutter.so`, `libhermes.so`, `libunity.so`, etc.), NDK C++ STL (`libc++_shared.so`), and all third-party SDK `.so` files.
2. **APK/AAB packaging alignment** (16 KB zip-alignment for uncompressed `.so` files via AGP 8.5.1+ / `zipalign -P 16`).
3. **Page-size-agnostic native code** (no hardcoded `4096` or `PAGE_SIZE` assumptions in C/C++/Rust/assembly).

### Who Is Affected?

| App Type | Affected? | What You Need to Do |
| :--- | :--- | :--- |
| **Pure Java / Kotlin apps** (no `.so` files in APK/AAB) | **No** | Automatically compatible. Still recommended to test on a 16 KB emulator. |
| **Native Android apps with C/C++ (NDK, JNI, CMake, ndk-build)** | **Yes** | Update AGP/NDK, fix `PAGE_SIZE`/`mmap` code, rebuild `.so` with 16 KB ELF alignment. |
| **Cross-platform apps** (Flutter, React Native, Expo, Unity, Unreal, Godot, .NET MAUI, Capacitor/Cordova) | **Yes** | Update your framework/engine SDK + Android toolchain (AGP/NDK) + all plugins containing `.so` files. |
| **Java/Kotlin apps using third-party SDKs with `.so` files** (ML Kit, SQLCipher, Realm, PDF, camera, biometrics, ads, analytics, C++ libs) | **Yes** | Update those SDKs/AARs to 16 KB-aligned releases and upgrade AGP to 8.5.1+. |

### Google Play Enforcement & Timeline

- **Requirement:** All new apps and app updates targeting **Android 15 (API level 35) or higher** that contain 64-bit native code (`arm64-v8a` / `x86_64`) must support 16 KB page sizes.
- **Timeline:**
  - **November 1, 2025:** Initial Google Play compliance requirement began for apps targeting API 35+.
  - **May 31, 2026:** Extended deadline for apps that requested an extension in Google Play Console.
  - **February 1, 2027:** Firm universal enforcement — Google Play blocks releases/updates that do not support 16 KB memory page sizes.

---

## 2. Quick Start: Check Your App with `checkScript.sh`

### Prerequisites

`checkScript.sh` requires the following CLI tools:
- **Required:** `objdump` (or NDK `llvm-objdump` / Xcode Command Line Tools on macOS / `binutils` on Linux), `unzip`, `file`
- **Recommended:** `zipalign` from **Android SDK Build-Tools `35.0.0` or higher** (for checking 16 KB APK zip-alignment)
- **Optional:** `deapexer` (only if scanning `.apex` files)

If `zipalign` is not in your `PATH`, add your Android SDK build-tools directory:

```bash
# macOS (default Android SDK location)
export PATH="$HOME/Library/Android/sdk/build-tools/35.0.0:$PATH"

# Linux (default Android SDK location)
export PATH="$HOME/Android/Sdk/build-tools/35.0.0:$PATH"
```

### Run the Script

#### 1. Make `checkScript.sh` executable

**Linux / macOS / Windows (Git Bash or WSL):**

```bash
chmod +x checkScript.sh
```

**Windows (PowerShell):**

No `chmod` needed; run with `bash` (via Git for Windows or WSL).

#### 2. Check your APK

**Linux / macOS / Windows (Git Bash or WSL):**

```bash
./checkScript.sh build/app/outputs/flutter-apk/app-release.apk
# Or for native Android Gradle builds:
./checkScript.sh app/build/outputs/apk/release/app-release.apk
```

**Windows (PowerShell):**

```powershell
bash checkScript.sh build/app/outputs/flutter-apk/app-release.apk
```

#### 3. Check your AAB (Android App Bundle)

```bash
# Flutter
flutter build appbundle --release
./checkScript.sh build/app/outputs/bundle/release/app-release.aab

# Native Android (Gradle)
./gradlew bundleRelease
./checkScript.sh app/build/outputs/bundle/release/app-release.aab
```

#### 4. Check an APEX file or extracted native libraries folder

```bash
./checkScript.sh path/to/module.apex
./checkScript.sh path/to/extracted/lib/
```

### Understanding the Script Output

| Result | Meaning | Action Needed |
| :--- | :--- | :--- |
| **`PASS` (`2**14`, `2**15`, `2**16`, ...)** | ELF `LOAD` segment alignment is 16 KB or higher | Compliant — no alignment issue for this library. |
| **`FAIL` (`2**12`, `2**13`, ...) on `arm64-v8a` / `x86_64`** | Critical 64-bit library is aligned to 4 KB (or < 16 KB) | **Must fix** before publishing to Google Play. |
| **`WARN` (`2**12`, ...) on `armeabi-v7a` / `x86`** | 32-bit library is aligned to 4 KB | Non-critical for 64-bit 16 KB mandate, though updating NDK/plugins usually fixes it too. |
| **APK zip-alignment verification failed** | Uncompressed `.so` files in APK are not on 16 KB zip boundaries | Upgrade to AGP `8.5.1+` or run `zipalign -P 16` (see [Step 5](#step-5-configure-native-library-packaging-uselegacypackaging)). |

---

## 3. Minimum Required Versions (At a Glance)

| Component / Tool | Minimum for 16 KB | Recommended | Notes |
| :--- | :--- | :--- | :--- |
| **Android Gradle Plugin (AGP)** | `8.5.1` | `8.7.3+` / latest stable | AGP `8.5.1+` aligns uncompressed `.so` files to 16 KB boundaries automatically in APKs & AABs. |
| **Gradle Wrapper** | `8.5` (matching AGP) | `8.7+` / `8.9+` / `8.11+` | Must match your AGP version's compatibility matrix. |
| **Android SDK Build-Tools** | `35.0.0` | `35.0.0+` / `36.0.0` | Adds `-P 16` flag to `zipalign` for 16 KB alignment & verification. |
| **`compileSdk` / `targetSdk`** | `35` (Android 15) | `35` or `36` | Play policy enforces 16 KB compliance when targeting API 35+. |
| **Android NDK** | **r27** (`27.0.12077973`) with flags | **r28+** (`28.0.13004108`, `28.1.13356709`, `28.2.13676358`) or **r29+** (`29.0.14206865`) | **NDK r28+** enables 16 KB alignment **by default** and undefines `PAGE_SIZE` to catch hardcoded 4 KB assumptions. |
| **Flutter SDK** | `3.24+` / `3.27+` | `3.29+` / `3.32+` / latest stable | Ensures `libflutter.so` and Flutter Gradle tooling support 16 KB alignment. Still update plugins! |
| **React Native** | `0.77.0+` | Latest stable (`0.77+`) | Updates Hermes, JSI, and React Native core `.so` binaries to 16 KB alignment. |
| **Expo SDK** | `53` (`expo@53.0.14+`) | `53+` / `54+` | Includes React Native 16 KB support (`expo-build-properties`). |
| **Compose Multiplatform (KMP)** | `1.7.x` | `1.8.0+` / latest stable | Updates Skiko (`libskiko.so`) to 16 KB alignment; pure Kotlin/JVM code is already compatible. |
| **Unity** | `2021.3.48f1+`, `2022.3.56f1+`, `6000.0.38f1+` | Latest LTS / `6000.1+` | Rebuilds `libunity.so` and runtime libraries with 16 KB alignment. |
| **.NET MAUI (.NET for Android)** | `.NET 9` | `.NET 9+` | `.NET 9+` compiles `libmonodroid.so` and runtime `.so` files with 16 KB alignment. |

---

## 4. Native Android (Kotlin / Java) — Update NDK, AGP & Gradle

- **Pure Kotlin / Java Android apps** (with zero `.so` libraries in the APK/AAB) are already 16 KB compatible.
- **Kotlin / Java apps using third-party AAR/Maven SDKs** that bundle `.so` files (ML Kit, SQLCipher, Realm, PDF, camera, biometrics, ads, analytics) **must** upgrade AGP (`8.5.1+`) and update those SDK dependencies to 16 KB-aligned releases.
- **Kotlin / Java apps with JNI / C++ (`CMake` / `ndk-build`)** must also update `ndkVersion`, rebuild native code with 16 KB ELF alignment, and ensure C/C++ code is page-size agnostic.

### Step 1: Install NDK r28+ & Build-Tools 35.0.0+

#### Via Android Studio
1. Open **Android Studio** -> **Settings / Preferences** -> **Languages & Frameworks** -> **Android SDK**.
2. Open the **SDK Tools** tab.
3. Check **Show Package Details** at the bottom right.
4. Under **Android SDK Build-Tools**, install **`35.0.0`** (or newer).
5. Under **NDK (Side by side)**, install an **r28+** or **r29+** version, for example:
   - `28.0.13004108` (NDK r28)
   - `28.1.13356709` (NDK r28b)
   - `28.2.13676358` (NDK r28c)
   - `29.0.14206865` (NDK r29)
6. Click **Apply** / **OK**.

#### Via Command Line (`sdkmanager`)

```bash
sdkmanager "build-tools;35.0.0" "ndk;28.2.13676358"
# Or install NDK r29:
sdkmanager "build-tools;35.0.0" "ndk;29.0.14206865"
```

---

### Step 2: Update Gradle, Version Catalog (`libs.versions.toml`) & AGP (8.5.1+)

#### 1. Update Gradle Wrapper (`gradle/wrapper/gradle-wrapper.properties`)

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.9-all.zip
```
*(Use Gradle `8.7` or newer compatible with your chosen AGP version — e.g., Gradle `8.7` for AGP `8.5.x`–`8.7.x`, Gradle `8.9+` for AGP `8.7+`, Gradle `8.11.1+` for AGP `8.9+`.)*

#### 2. Update AGP Version (`8.5.1+`)

**Option A — Gradle Version Catalog (`gradle/libs.versions.toml`) (Modern Kotlin Android Projects):**

```toml
# gradle/libs.versions.toml
[versions]
agp = "8.7.3" # Must be 8.5.1 or higher
kotlin = "2.0.21"

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

**Option B — Project `build.gradle.kts` / `settings.gradle.kts` (without Version Catalog):**

```kotlin
// build.gradle.kts (Project level) or settings.gradle.kts
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("com.android.library") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}
```

**Option C — Legacy `buildscript` (`build.gradle`):**

```groovy
// build.gradle (Project level)
buildscript {
    dependencies {
        // Must be 8.5.1 or higher
        classpath 'com.android.tools.build:gradle:8.7.3'
    }
}
```

---

### Step 3: Configure `ndkVersion` in Your App Module (Kotlin / Java)

Pin your NDK version in `app/build.gradle.kts` (Kotlin DSL) or `app/build.gradle` (Groovy) so local machines and CI/CD pipelines never fall back to an older NDK (like r25/r26).

**Kotlin DSL (`app/build.gradle.kts`):**

```kotlin
android {
    compileSdk = 35 // or 36
    ndkVersion = "28.2.13676358" // NDK r28c (or "29.0.14206865" for r29)

    defaultConfig {
        minSdk = 23 // or your app's minSdk
        targetSdk = 35 // or 36
    }

    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

**Groovy (`app/build.gradle`):**

```groovy
android {
    compileSdk 35 // or 36
    ndkVersion "28.2.13676358" // NDK r28c (or "29.0.14206865" for r29)

    defaultConfig {
        minSdk 23
        targetSdk 35 // or 36
    }

    packagingOptions {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

---

### Step 4: Configure ELF 16 KB Alignment by NDK Version

#### Case A: NDK r28 and Higher (`28.0.13004108`+, `29.x`) — **Recommended**

- **Automatic 16 KB alignment is enabled by default** (`-Wl,-z,max-page-size=16384`).
- No extra CMake or `ndk-build` flags are required.
- Note: NDK r28+ undefines `PAGE_SIZE` by default for 64-bit ABIs (`arm64-v8a`, `x86_64`) to help catch hardcoded 4 KB assumptions at compile time. See [Section 9](#9-fix-c-c-kotlin--java-code-page-size-agnostic-code) if you get compile errors.

*(If you ever need to temporarily disable flexible page sizes only while diagnosing a build regression, pass `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=OFF` in CMake or `APP_SUPPORT_FLEXIBLE_PAGE_SIZES := false` in `Application.mk` — do **not** ship releases with it disabled.)*

---

#### Case B: NDK r27 (`27.0.12077973`, `27.1.12297006`, `27.2.12479018`)

In NDK r27, 16 KB flexible page-size support is **opt-in**:

**CMake via Gradle (`app/build.gradle.kts`):**

```kotlin
android {
    ndkVersion = "27.2.12479018"

    defaultConfig {
        externalNativeBuild {
            cmake {
                arguments("-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON")
            }
        }
    }
}
```

**CMake via Gradle (`app/build.gradle` Groovy):**

```groovy
android {
    ndkVersion "27.2.12479018"

    defaultConfig {
        externalNativeBuild {
            cmake {
                arguments "-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON"
            }
        }
    }
}
```

**Standalone `CMakeLists.txt` (or command line `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON`):**

```cmake
# Pass on CMake configure command line: -DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON
# Or set before project() / toolchain setup if invoking CMake directly
set(ANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES ON)
```

**`ndk-build` (`jni/Application.mk`):**

```makefile
APP_SUPPORT_FLEXIBLE_PAGE_SIZES := true
```

---

#### Case C: NDK r26 and Older (`26.x`, `25.x`, etc.) — **Not Recommended**

> **Warning:** Upgrading to NDK r27/r28+ is strongly recommended. In NDK r26 and older, if your app links dynamically against `libc++_shared.so` (`ANDROID_STL=c++_shared`), the prebuilt `libc++_shared.so` shipped inside NDK r26 and older is still **4 KB aligned (`2**12`)** and will fail Google Play compliance unless you upgrade your NDK or use `c++_static` (only safe if you ship a single `.so` library).

If you cannot upgrade NDK yet and build your own C/C++ library with static STL:

**`CMakeLists.txt`:**

```cmake
target_link_options(${CMAKE_PROJECT_NAME} PRIVATE
    "-Wl,-z,max-page-size=16384"
    "-Wl,-z,common-page-size=16384"
)
```

**Or in `app/build.gradle.kts` / `app/build.gradle`:**

```kotlin
// build.gradle.kts
android {
    defaultConfig {
        externalNativeBuild {
            cmake {
                arguments(
                    "-DCMAKE_SHARED_LINKER_FLAGS=-Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384",
                    "-DCMAKE_MODULE_LINKER_FLAGS=-Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384"
                )
            }
        }
    }
}
```

**`ndk-build` (`jni/Android.mk`):**

```makefile
LOCAL_LDFLAGS += -Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384
```

---

### Step 5: Configure Native Library Packaging (`useLegacyPackaging`)

Devices with 16 KB page sizes require **uncompressed** `.so` files in an APK to be aligned on **16 KB zip boundaries**.

#### Recommended (AGP 8.5.1+)

With **AGP 8.5.1 or higher**, `useLegacyPackaging = false` (uncompressed native libraries) is recommended and AGP automatically configures 16 KB zip-alignment in both APKs and AABs (`PAGE_ALIGNMENT_16K`).

**Kotlin DSL (`app/build.gradle.kts`):**

```kotlin
android {
    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

**Groovy (`app/build.gradle`):**

```groovy
android {
    packagingOptions { // or `packaging` on AGP 8.0+
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

Also make sure `AndroidManifest.xml` does **not** force `android:extractNativeLibs="true"` unless intentional; AGP controls this via `useLegacyPackaging`.

#### Temporary Fallback (Only if Stuck on AGP < 8.5.1)

If you are temporarily blocked from upgrading AGP to `8.5.1+`, setting `useLegacyPackaging = true` instructs Gradle to **compress** `.so` files inside the APK so the Android installer extracts them to disk during installation instead of `mmap()`-ing them directly from the APK.

```kotlin
android {
    packaging {
        jniLibs {
            // Temporary workaround only for AGP < 8.5.1
            // Increases install disk usage & app install failure rate on low-storage devices
            useLegacyPackaging = true
        }
    }
}
```

> **Important:**
> 1. `useLegacyPackaging = true` **does NOT fix 4 KB ELF alignment** inside `.so` files — you still need 16 KB ELF alignment (`2**14` / `0x4000`) for Google Play compliance and 16 KB runtime loading.
> 2. Compressed `.so` files increase user disk footprint and install times. Upgrading to **AGP 8.5.1+ with `useLegacyPackaging = false`** is always the proper solution.

---

## 5. Flutter Complete 16 KB Migration Guide

Even if your Flutter app contains **zero custom C/C++ code**, every Flutter Android app bundles native `.so` binaries (`libflutter.so`, `libapp.so` in release mode, and any `.so` files from `pub.dev` plugins). Follow all 7 steps below to make a Flutter app 100% 16 KB compliant.

### Step 1: Update Your Flutter SDK Version

Older Flutter releases shipped `libflutter.so` compiled with 4 KB ELF alignment (`2**12`) and defaulted `flutter.ndkVersion` to NDK r25/r26.

1. Check your current Flutter version:
   ```bash
   flutter --version
   ```
2. Upgrade Flutter to a modern stable release (**Flutter 3.27+ / 3.29+ / 3.32+ or latest stable**):
   ```bash
   flutter channel stable
   flutter upgrade
   flutter doctor -v
   ```
   > **Note:** Flutter began adding 16 KB engine support around `3.24+` (tracking issue `flutter/flutter#150168`), while **Flutter 3.27+ / 3.29+ / 3.32+ and latest stable** provide mature 16 KB `libflutter.so` alignment and updated Android Gradle/NDK template support. Always prefer the latest stable Flutter release.

---

### Step 2: Update Gradle & AGP in `android/`

Flutter projects use either the modern **declarative plugins syntax (`settings.gradle` / `settings.gradle.kts`)** or the older **`buildscript` syntax (`build.gradle`)**. Update whichever format your project uses.

#### A. Update `android/gradle/wrapper/gradle-wrapper.properties`

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.9-all.zip
```
*(Use Gradle `8.7` or higher matching your AGP version.)*

#### B. Update AGP Version (`8.5.1+`, recommended `8.7.3+`)

**If your project uses `android/settings.gradle.kts` (modern Flutter projects):**

```kotlin
// android/settings.gradle.kts
plugins {
    id("dev.flutter.flutter-plugin-loader") version "1.0.0"
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}
```

**If your project uses `android/settings.gradle` (Groovy declarative plugins):**

```groovy
// android/settings.gradle
plugins {
    id "dev.flutter.flutter-plugin-loader" version "1.0.0"
    id "com.android.application" version "8.7.3" apply false
    id "org.jetbrains.kotlin.android" version "2.0.21" apply false
}
```

**If your project uses legacy `android/build.gradle` (`buildscript`):**

```groovy
// android/build.gradle
buildscript {
    ext.kotlin_version = '2.0.21'
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.7.3'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
    }
}
```

---

### Step 3: Pin a 16 KB-Compatible `ndkVersion` (and Fix NDK Mismatch Warnings)

Many Flutter projects default to `ndkVersion = flutter.ndkVersion`, which on older Flutter versions resolves to NDK r25/r26 (`25.1.8937393` or `26.3.11579264`) or triggers errors like:

> `Your project is configured with Android NDK 26.3.11579264, but the following plugin(s) depend on a different Android NDK version: ... requires Android NDK 27.0.12077973`

Fix this by installing **NDK r28+** (e.g. `28.2.13676358`) via Android Studio SDK Manager (or `sdkmanager "ndk;28.2.13676358"`) and pinning the **highest** NDK version explicitly in `android/app/build.gradle.kts` or `android/app/build.gradle`. NDK r28+ is backward-compatible with plugins that ask for NDK r27 and builds all compiled `.so` files with 16 KB alignment by default.

**Kotlin DSL (`android/app/build.gradle.kts`):**

```kotlin
android {
    namespace = "com.example.your_app"
    compileSdk = 35 // or 36 (or flutter.compileSdkVersion if updated)
    ndkVersion = "28.2.13676358" // NDK r28c (or "28.0.13004108" / "29.0.14206865")

    defaultConfig {
        applicationId = "com.example.your_app"
        minSdk = flutter.minSdkVersion // ensure >= 21 (23+ recommended)
        targetSdk = 35 // or 36
        versionCode = flutter.versionCode
        versionName = flutter.versionName
    }

    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

**Groovy (`android/app/build.gradle`):**

```groovy
android {
    namespace "com.example.your_app"
    compileSdk 35 // or 36 (or flutter.compileSdkVersion if updated)
    ndkVersion "28.2.13676358" // NDK r28c (or "28.0.13004108" / "29.0.14206865")

    defaultConfig {
        applicationId "com.example.your_app"
        minSdkVersion flutter.minSdkVersion
        targetSdkVersion 35 // or 36
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName
    }

    packagingOptions {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

> **Note:** Check `android/gradle.properties` as well and remove any obsolete properties if migrating from very old Flutter templates (e.g., ensure `android.useAndroidX=true` and `android.enableJetifier=true` if needed by legacy deps, and verify you do not have `android.bundle.enableUncompressedNativeLibs=false`).

---

### Step 4: Update Packaging Settings in `android/app/build.gradle(.kts)`

Keep `useLegacyPackaging = false` (shown above) so native libraries are stored uncompressed and aligned to 16 KB boundaries by AGP 8.5.1+. Also check `android/app/src/main/AndroidManifest.xml` to ensure you do not accidentally have `android:extractNativeLibs="true"` overriding uncompressed alignment.

---

### Step 5: Update Custom C/C++ / FFI Plugins (If Any)

If your Flutter app or local Flutter plugin builds its own C/C++ native code (e.g., `android/CMakeLists.txt` or `src/CMakeLists.txt` for `dart:ffi` / Native Assets):
1. Building with **NDK r28+** in `android/app/build.gradle(.kts)` automatically applies 16 KB ELF alignment.
2. If you build a local plugin separately with **NDK r27**, add `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON`.
3. If your custom native code uses `PAGE_SIZE` or `mmap()`, update it as described in [Section 9](#9-fix-c-c-kotlin--java-code-page-size-agnostic-code).

---

### Step 6: Audit & Upgrade Third-Party `pub.dev` Packages

In Flutter apps, **the #1 cause of 16 KB failures after upgrading Flutter + NDK is an outdated third-party plugin** that bundles prebuilt 4 KB `.so` files (common culprits: SQLite/SQLCipher, `isar`, `objectbox`, `realm`, `ffmpeg_kit`, WebRTC, OpenCV, PDF viewers, ML/camera SDKs, payment/KYC SDKs, root-detection/security SDKs).

1. Check outdated packages:
   ```bash
   flutter pub outdated
   ```
2. Upgrade your packages:
   ```bash
   flutter pub upgrade
   # Or upgrade major versions (review breaking changes):
   flutter pub upgrade --major-versions
   ```
3. If `checkScript.sh` or Play Console flags a specific `.so` file (e.g., `libsqlcipher.so` or `libfoo.so`), trace which package/dependency brought it in:
   ```bash
   cd android
   ./gradlew app:dependencies --configuration releaseRuntimeClasspath
   ```
   Or search your local caches for the `.so` filename:
   ```bash
   find ~/.pub-cache ~/.gradle/caches -name "*libfoo*.so" 2>/dev/null
   ```
4. If a `pub.dev` plugin is abandoned and still ships a 4 KB prebuilt `.so`:
   - Check the package's GitHub issues/PRs for a fork or newer release.
   - Replace it with an actively maintained alternative, or rebuild its native source with NDK r28+.

---

### Step 7: Clean, Build & Verify

Always clean old Gradle and Flutter build caches after updating Flutter, AGP, or NDK:

```bash
flutter clean
flutter pub get

# Build release APK & AAB
flutter build apk --release
flutter build appbundle --release

# Verify both with checkScript.sh
./checkScript.sh build/app/outputs/flutter-apk/app-release.apk
./checkScript.sh build/app/outputs/bundle/release/app-release.aab
```

> **Tip:** If you build split-per-ABI APKs (`flutter build apk --release --split-per-abi`), test `app-arm64-v8a-release.apk` (and `app-x86_64-release.apk` if built). Always verify your **`.aab`** too because Google Play uses the `.aab` for distribution.

---

## 6. React Native & Expo Complete 16 KB Migration Guide

React Native apps always bundle native `.so` binaries (`libreactnative.so`, `libhermes.so`, `libjsi.so`, `libfabricjni.so`, etc.), plus any C++/TurboModule `.so` files from third-party npm packages.

### Step 1: Upgrade React Native (0.77.0+) or Expo (SDK 53+)

- **Bare React Native CLI:** Upgrade to **React Native `0.77.0` or higher** (using the React Native Upgrade Helper) so core React Native and Hermes binaries ship with 16 KB ELF alignment.
- **Expo:** Upgrade to **Expo SDK `53` (`expo@53.0.14+`) or `54+`**:
  ```bash
  npx expo install --fix
  ```

---

### Step 2: Update Gradle, AGP & NDK in Bare React Native (`android/`)

#### A. Update `android/gradle/wrapper/gradle-wrapper.properties`

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.9-all.zip
```

#### B. Update `android/build.gradle`

```groovy
buildscript {
    ext {
        buildToolsVersion = "35.0.0"
        minSdkVersion = 24
        compileSdkVersion = 35 // or 36
        targetSdkVersion = 35  // or 36
        ndkVersion = "28.2.13676358" // NDK r28c (or "27.1.12297006"+)
        kotlinVersion = "2.0.21"
    }
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        // AGP 8.5.1 or higher required for 16 KB zip alignment
        classpath("com.android.tools.build:gradle:8.7.3")
        classpath("com.facebook.react:react-native-gradle-plugin")
        classpath("org.jetbrains.kotlin:kotlin-gradle-plugin")
    }
}
```

---

### Step 3: Configure Expo via `expo-build-properties`

In Expo managed/prebuild workflows, configure Android SDK/AGP/NDK versions through `expo-build-properties` instead of hand-editing generated `android/` files:

```bash
npx expo install expo-build-properties
```

Add to `app.json` (or `app.config.js`):

```json
{
  "expo": {
    "plugins": [
      [
        "expo-build-properties",
        {
          "android": {
            "compileSdkVersion": 35,
            "targetSdkVersion": 35,
            "minSdkVersion": 24,
            "buildToolsVersion": "35.0.0",
            "ndkVersion": "28.2.13676358",
            "androidGradlePluginVersion": "8.7.3"
          }
        }
      ]
    ]
  }
}
```

Then regenerate native projects before building:

```bash
npx expo prebuild --platform android --clean
```

---

### Step 4: Configure Packaging & Custom C++ / TurboModules

In `android/app/build.gradle`, keep uncompressed `jniLibs` enabled (`useLegacyPackaging = false`):

```groovy
android {
    packagingOptions {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

- If you pin **NDK r28+**, custom C++ / TurboModules / JSI code compiles with 16 KB alignment automatically.
- If you pin **NDK r27**, pass `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON` in `defaultConfig.externalNativeBuild.cmake.arguments`.
- If you use custom C/C++ TurboModules, ensure there are no hardcoded `PAGE_SIZE` / `4096` assumptions (see [Section 9](#9-fix-c-c-kotlin--java-code-page-size-agnostic-code)).

---

### Step 5: Audit & Upgrade Third-Party Native npm Packages

Common React Native packages that ship prebuilt or compiled `.so` binaries:
- `react-native-reanimated`, `react-native-screens`, `react-native-gesture-handler`
- `react-native-mmkv`, `realm`, `react-native-sqlite-storage`, `op-sqlite`
- `react-native-vision-camera`, `@shopify/react-native-skia`, `react-native-pdf`
- `@sentry/react-native`, `react-native-svg`, payment/biometric/crypto SDKs

Find `.so` binaries shipped inside `node_modules/` and upgrade outdated packages:

```bash
find node_modules -name "*.so" 2>/dev/null
npm outdated
```

---

### Step 6: Clean, Build & Verify

```bash
cd android
./gradlew clean
./gradlew assembleRelease bundleRelease
cd ..

# Check both APK and AAB with checkScript.sh
./checkScript.sh android/app/build/outputs/apk/release/app-release.apk
./checkScript.sh android/app/build/outputs/bundle/release/app-release.aab
```

---

## 7. Kotlin Multiplatform (KMP) & Compose Multiplatform

### Pure KMP vs Compose Multiplatform (`libskiko.so`)

- **Pure Kotlin Multiplatform (shared business logic, Ktor, Kotlinx Serialization):** Compiles to JVM/DEX bytecode on Android and is **automatically 16 KB compatible**.
- **Compose Multiplatform:** Uses **Skiko** (`libskiko.so`, native Skia C++ binaries). Older Compose Multiplatform versions bundled 4 KB-aligned `libskiko.so`. Upgrade to **Compose Multiplatform `1.7.x` / `1.8.0+` (or latest stable)** so `libskiko.so` is 16 KB aligned.

### Configure KMP Gradle, Version Catalog & Packaging

Update `gradle/libs.versions.toml` in your KMP root:

```toml
[versions]
agp = "8.7.3"          # Minimum 8.5.1+
kotlin = "2.0.21"
compose-multiplatform = "1.8.0" # 1.7.x / 1.8.0+ for 16 KB Skiko alignment

[plugins]
androidApplication = { id = "com.android.application", version.ref = "agp" }
androidLibrary = { id = "com.android.library", version.ref = "agp" }
kotlinMultiplatform = { id = "org.jetbrains.kotlin.multiplatform", version.ref = "kotlin" }
composeMultiplatform = { id = "org.jetbrains.compose", version.ref = "compose-multiplatform" }
```

In your Android app module (`composeApp/build.gradle.kts` or `androidApp/build.gradle.kts`):

```kotlin
android {
    compileSdk = 35
    ndkVersion = "28.2.13676358" // Required if building C++/NDK code or native plugins

    defaultConfig {
        targetSdk = 35
    }

    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

### Audit KMP Native & `cinterop` Dependencies

- If your KMP project uses SQLite/Room KMP/SQLDelight native drivers, Realm Kotlin, or custom `cinterop` C/C++ libraries on Android, update those dependencies to 16 KB-compatible versions and verify your built `.aab`/`.apk` with `./checkScript.sh`.

---

## 8. Other Game Engines & Languages

### Unity

- Upgrade the Unity Editor to a version with 16 KB page size support (`libunity.so` / `libil2cpp.so` / `libmain.so`):
  - **Unity 6:** `6000.0.38f1+` or `6000.1+`
  - **Unity 2022.3 LTS:** `2022.3.56f1+`
  - **Unity 2021.3 Extended LTS:** `2021.3.48f1+`
- Update any native Android `.so` / `.aar` plugins in `Assets/Plugins/Android/` and rebuild targeting API 35+.

### Unreal Engine

- Update to **Unreal Engine `5.4+` / `5.5+`** with Android 16 KB alignment toolchain updates, verify AGP (`8.5.1+`) and NDK (`r27`/`r28+`) in Project Settings -> Android SDK, and rebuild all third-party native plugins.

### Godot

- Update Godot and its **Android Export Templates** to a patched version supporting 16 KB alignment for `libgodot_android.so` (newer Godot 4.x releases), and update any GDExtension Android `.so` binaries using NDK r28+.

### .NET MAUI / .NET for Android

- Upgrade from .NET 8 (out of support / lacks full 16 KB runtime alignment) to **.NET 9 or higher**, which compiles `libmonodroid.so` and runtime `.so` libraries with 16 KB alignment out of the box.
- Audit all third-party NuGet packages containing native `.so` binaries and update/replace any unaligned dependencies.

### Capacitor & Cordova

- Core Capacitor/Cordova frameworks do not require custom native binaries, but plugins frequently bundle `.so` files (e.g., SQLite, SQLCipher, biometric/scanner/crash-reporting SDKs).
- Update all plugins (e.g., `@capacitor-community/sqlite` `7.0.1+`, Sentry, etc.).
- Inside `android/`, upgrade AGP to `8.5.1+`, Gradle to `8.7+`, and set `ndkVersion "28.2.13676358"` in `android/app/build.gradle`.

### Rust (`cargo-ndk` / `cdylib`)

1. Build using **Android NDK r27+ / r28+**:
   ```bash
   cargo ndk -t arm64-v8a -t x86_64 -o ./app/src/main/jniLibs build --release
   ```
2. If you are using **NDK r27 or older**, explicitly pass the 16 KB linker flag in `.cargo/config.toml` (for **NDK r28+**, it is enabled by default):
   ```toml
   [target.aarch64-linux-android]
   rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384"]

   [target.x86_64-linux-android]
   rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384"]
   ```
3. Audit any C/C++ dependencies compiled by `cc` / `cmake` crates (`*-sys` crates) for hardcoded `PAGE_SIZE` / `4096` assumptions.

### Go (`gomobile` / `cgo`)

- Point `CC` and `CXX` to **Android NDK r28+** Clang binaries when cross-compiling for `android/arm64` and `android/amd64`.
- If building with NDK r27 or older, pass the linker flag through `CGO_LDFLAGS`:
  ```bash
  export CGO_LDFLAGS="-Wl,-z,max-page-size=16384"
  ```

---

## 9. Fix C, C++, Kotlin & Java Code (Page-Size Agnostic Code)

ELF alignment is only half the story. If your C, C++, Rust, Kotlin, Java, or assembly code assumes pages are 4,096 bytes, your app can still crash or corrupt memory on a 16 KB device even if `checkScript.sh` reports `PASS`.

### Query Page Size Dynamically in Kotlin & Java (`Os.sysconf`)

If your Kotlin or Java code allocates page-aligned buffers, parses `/proc/self/maps` or memory stats, or passes page-size offsets to JNI:

**Kotlin:**

```kotlin
import android.system.Os
import android.system.OsConstants

fun getRuntimePageSize(): Long {
    // Returns 4096 on 4 KB devices and 16384 on 16 KB devices
    return Os.sysconf(OsConstants._SC_PAGESIZE)
}
```

**Java:**

```java
import android.system.Os;
import android.system.OsConstants;

public final class PageSizeHelper {
    public static long getRuntimePageSize() {
        // Returns 4096 on 4 KB devices and 16384 on 16 KB devices
        return Os.sysconf(OsConstants._SC_PAGESIZE);
    }
}
```

---

### Replace Hardcoded `PAGE_SIZE` and `4096` in C/C++

Search your codebase for `PAGE_SIZE`, `PAGE_SHIFT`, `4096`, `0x1000`, `12` (bit-shifting addresses by 12), and `getpagesize`:

```bash
grep -rnE "PAGE_SIZE|PAGE_SHIFT|4096|0x1000|mmap\(" app/src/main/cpp/
```

**Bad (assumes 4 KB page size):**

```c
#include <sys/user.h> // PAGE_SIZE (removed in NDK r28+ for 64-bit ABIs)

#define MY_PAGE_SIZE 4096
char buffer[PAGE_SIZE];
size_t num_pages = total_bytes >> 12;
```

**Good (queries page size dynamically at runtime):**

```c
#include <unistd.h>
#include <stdlib.h>

static inline size_t get_runtime_page_size(void) {
    // Cached after first call; sysconf(_SC_PAGESIZE) is POSIX-standard
    static size_t cached_page_size = 0;
    if (cached_page_size == 0) {
        long ps = sysconf(_SC_PAGESIZE); // or getpagesize()
        cached_page_size = (ps > 0) ? (size_t)ps : 4096;
    }
    return cached_page_size;
}

void example(size_t total_bytes) {
    size_t page_size = get_runtime_page_size();
    char *buffer = (char *)malloc(page_size);
    size_t num_pages = (total_bytes + page_size - 1) / page_size;
    // ...
    free(buffer);
}
```

> **Note:** On C++11+, you can also allocate page-aligned memory portably using `posix_memalign(&ptr, page_size, size)` or `aligned_alloc(page_size, aligned_size)`. Do **not** use fixed stack arrays `char buf[PAGE_SIZE]` because `page_size` is no longer a compile-time constant.

---

### Fix `mmap()`, `mprotect()`, and Page-Aligned Buffers

`mmap()`, `munmap()`, and `mprotect()` require addresses and file offsets to be multiples of the **runtime** OS page size (`16384` on 16 KB devices, `4096` on 4 KB devices).

**Bad (crashes with `EINVAL` or `SIGBUS` on 16 KB devices if `offset` is only 4 KB aligned):**

```c
// Fails if file_offset is 4096 (not a multiple of 16384)
void *addr = mmap(NULL, 4096, PROT_READ, MAP_PRIVATE, fd, 4096);
```

**Good (align offset down and length up to runtime page size):**

```c
#include <sys/mman.h>
#include <unistd.h>
#include <stdint.h>

void *safe_mmap_region(int fd, off_t desired_offset, size_t desired_len, void **out_map_base, size_t *out_map_len) {
    size_t page_size = (size_t)sysconf(_SC_PAGESIZE);
    off_t aligned_offset = desired_offset & ~((off_t)page_size - 1);
    size_t delta = (size_t)(desired_offset - aligned_offset);
    size_t map_len = ((desired_len + delta + page_size - 1) / page_size) * page_size;

    void *base = mmap(NULL, map_len, PROT_READ, MAP_PRIVATE, fd, aligned_offset);
    if (base == MAP_FAILED) {
        return MAP_FAILED;
    }

    *out_map_base = base;
    *out_map_len = map_len;
    return (uint8_t *)base + delta;
}
```

Also ensure:
- You never write or persist page-count offsets to disk assuming 4 KB pages.
- Any `mprotect(addr, len, ...)` call rounds `addr` down to `~(page_size - 1)` and `len` up to a multiple of `page_size`.
- Do not assume virtual memory mapping layouts (for example, `anon` pages vs file-backed pages, or pointer/address bitmasks assuming 4 KB boundaries).

---

### Fix `error: use of undeclared identifier 'PAGE_SIZE'` on NDK r28+

When upgrading to **NDK r28 or higher**, `PAGE_SIZE` is intentionally undefined by default for `arm64-v8a` and `x86_64` because 16 KB support makes page size a runtime value rather than a compile-time constant.

If your code (or a C/C++ library you compile from source) fails with:
```text
error: use of undeclared identifier 'PAGE_SIZE'
```
1. **Proper Fix:** Replace `PAGE_SIZE` with `sysconf(_SC_PAGESIZE)` or `getpagesize()`.
2. **If a third-party source file fails to compile temporarily:** Check for an updated version of that library first; avoid disabling flexible page sizes in release builds (`-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=OFF`), because doing so breaks 16 KB compatibility.

---

### Remove Deprecated RenderScript (`libRSSupport.so` and `librsjni.so`)

RenderScript is deprecated and removed in Android 15+. If your APK/AAB contains `libRSSupport.so` or `librsjni.so`, they are typically 4 KB-aligned and will fail 16 KB checks.

**How to fix:**
1. Search your `build.gradle` files for `renderscriptTargetApi` or `renderscriptSupportModeEnabled` and remove them.
2. Search your dependencies (e.g., older image-blurring libraries like `glide-transformations` or `wasabeef/blurring`) and update or remove them.
3. Migrate RenderScript effects to:
   - Android `RenderEffect` (API 31+) / Canvas / Shader (`RuntimeShader` AGSL)
   - Google's **RenderScript Intrinsics Replacement Toolkit** (or Vulkan / OpenGL ES)

---

### Android 16 Compatibility Mode (`android:pageSizeCompat`)

Android 16 introduces an app-level manifest attribute, `android:pageSizeCompat`, on the `<application>` tag (`enabled` / `disabled`) to control Android's backward-compatibility emulation mode when running 4 KB-aligned native libraries on a 16 KB device:

```xml
<application
    android:pageSizeCompat="enabled"
    ... >
</application>
```

> **Important:**
> - `android:pageSizeCompat` is **NOT** a way to bypass Google Play's 16 KB compliance requirement. Google Play still requires 16 KB-aligned ELF binaries for apps targeting API 35+.
> - It is useful only for controlling the OS compatibility mode / user warning dialog on Android 16 devices when running legacy 4 KB binaries during local migration/testing.

---

## 10. Verify & Audit Without Guessing (All Official Checks)

### Method 1: Android Studio APK Analyzer

1. Build a release APK or AAB (`./gradlew assembleRelease` / `./gradlew bundleRelease` / `flutter build appbundle --release`).
2. In Android Studio, select **Build > Analyze APK...** (works for both `.apk` and `.aab`).
3. Expand `lib/` (or `base/lib/`) -> `arm64-v8a/` and `x86_64/`.
4. Check the **Alignment** column — Android Studio explicitly flags any `.so` file whose ELF segments or zip alignment are incompatible with 16 KB page sizes.

---

### Method 2: `llvm-objdump` & `llvm-readelf` (Command Line)

If you want to inspect any individual `.so` file manually using the Android NDK toolchain:

**Using `llvm-objdump` (macOS / Linux):**

```bash
# Extract APK or AAB first
unzip -q app-release.aab -d /tmp/aab_out

# Inspect LOAD segment alignment
$ANDROID_HOME/ndk/28.2.13676358/toolchains/llvm/prebuilt/*/bin/llvm-objdump -p \
  /tmp/aab_out/base/lib/arm64-v8a/libyourlib.so | grep LOAD
```

**Using `llvm-objdump.exe` (Windows PowerShell):**

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\ndk\28.2.13676358\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-objdump.exe" -p `
  .\extracted\base\lib\arm64-v8a\libyourlib.so | Select-String -Pattern "LOAD"
```

**Using `llvm-readelf`:**

```bash
$ANDROID_HOME/ndk/28.2.13676358/toolchains/llvm/prebuilt/*/bin/llvm-readelf -l \
  /tmp/aab_out/base/lib/arm64-v8a/libyourlib.so | grep LOAD
```

**How to read the output:**

| Tool | Passing Output (16 KB+) | Failing Output (4 KB) |
| :--- | :--- | :--- |
| `llvm-objdump -p` / `objdump -p` | `align 2**14` (or `2**15`, `2**16`) | `align 2**12` (or `2**13`) |
| `llvm-readelf -l` | `Align 0x4000` (or `0x8000`, `0x10000`) | `Align 0x1000` (or `0x2000`) |

> **Important:** Make sure **every** `LOAD` line in every `arm64-v8a` and `x86_64` `.so` file shows `2**14` (`0x4000`) or higher!

---

### Method 3: `zipalign` Verification (APK)

Make sure you use `zipalign` from **Android SDK Build-Tools `35.0.0+`**:

```bash
# Verify 16 KB alignment of uncompressed native libraries in an APK
zipalign -c -P 16 -v 4 app-release.apk
```

If you post-process an APK manually and need to align it to 16 KB boundaries (must be done **before** `apksigner`):

```bash
zipalign -P 16 -f -v 4 app-unsigned-unaligned.apk app-unsigned-aligned.apk
apksigner sign --ks release.jks --out app-release.apk app-unsigned-aligned.apk
```

---

### Method 4: `bundletool` Verification (AAB)

Verify that your `.aab` instructs `bundletool` and Google Play to align uncompressed native libraries on 16 KB boundaries:

```bash
bundletool dump config --bundle=app-release.aab | grep alignment
```

- ✅ **`PAGE_ALIGNMENT_16K`** — Your AAB is properly configured for 16 KB zip alignment (produced by AGP `8.5.1+`).
- ❌ **`PAGE_ALIGNMENT_4K`** — Your AAB uses legacy 4 KB alignment. Upgrade AGP to `8.5.1+` and rebuild.

You can also generate universal APKs from your `.aab` and inspect them with `checkScript.sh`:

```bash
bundletool build-apks --bundle=app-release.aab --output=app.apks --mode=universal
unzip -p app.apks universal.apk > universal.apk
./checkScript.sh universal.apk
```

---

### Method 5: Google Play Console App Bundle Explorer

1. Upload your `.aab` to an internal/closed test track (or App Bundle Explorer) in **Google Play Console**.
2. Open **App bundle explorer** -> select your release -> **Details** tab.
3. Check the **Memory page size** field:
   - **Supports 16 KB** -> Fully compliant.
   - **Does not support 16 KB** -> Expand the warning to see the exact list of non-compliant `.so` paths (e.g., `base/lib/arm64-v8a/libexample.so`).

---

### How to Find Which Dependency Owns an Unaligned `.so` File

When `checkScript.sh` or Play Console reports an unfamiliar `.so` file (for example `libsqlcipher.so`, `libc++_shared.so`, `libcrypto.so`, `libopencv_java4.so`):

1. **Print the Gradle dependency tree:**
   ```bash
   ./gradlew :app:dependencies --configuration releaseRuntimeClasspath
   ```
2. **Search local caches for the `.so` file** to see which Maven artifact or Flutter plugin shipped it:
   ```bash
   # macOS / Linux
   find ~/.gradle/caches ~/.pub-cache -name "libexample.so" 2>/dev/null
   ```
3. **Inspect `.aar` dependencies directly:**
   ```bash
   # Extract an .aar and check its jni/ folder
   unzip -l path/to/library.aar | grep "\.so$"
   ```
4. **If `libc++_shared.so` is unaligned:**
   - Check which NDK version your app uses (`ndkVersion` should be **r27+** / **r28+**).
   - Check if a third-party `.aar` bundled its own older `libc++_shared.so` inside its `jni/` folder! If multiple modules ship `libc++_shared.so`, AGP `pickFirst` might pick the older 4 KB one from a dependency instead of your NDK r28 one!
   - Fix by updating that dependency, removing its duplicate `libc++_shared.so` (if ABI-compatible), or ensuring your app module's NDK r28+ `libc++_shared.so` wins.

### Prebuilt `.so` Files, Dynamic Feature Modules & Why `patchelf` Cannot Fix 16 KB

- **Prebuilt `.so` files in `src/main/jniLibs/`:** You cannot fix a 4 KB-aligned prebuilt `.so` by changing `build.gradle` (`ndkVersion` / `useLegacyPackaging`) or running `zipalign`. Those `.so` binaries must be recompiled/relinked from source (or obtained from the vendor) with NDK r28+ (or NDK r27 + flexible page sizes).
- **Why `patchelf` / `objcopy` does not safely fix 16 KB:** Editing the ELF `p_align` header field alone does not move internal sections or match file offsets and virtual addresses modulo `16384`. Android's runtime linker (`linker64`) validates segment offsets and will reject or crash on improperly patched binaries.
- **Dynamic Feature Modules & runtime `System.load()`:** Google Play checks `.so` files across **all** modules (`base` and dynamic features) and any libraries loaded dynamically at runtime via `System.load()` (which must also be stored read-only). Note that `./checkScript.sh your-app.aab` extracts `base/lib/*` by default — if your `.aab` uses Dynamic Feature Modules, unzip the full `.aab` and pass the extracted directory to `./checkScript.sh`:
  ```bash
  mkdir -p /tmp/aab_full && unzip -q app-release.aab -d /tmp/aab_full
  ./checkScript.sh /tmp/aab_full
  ```

---

## 11. Test on 16 KB Emulators & Physical Devices

Passing `checkScript.sh` proves static ELF and zip alignment. You should **always** run your app on a real 16 KB environment to verify there are no runtime crashes (`dlopen`, `mmap`, `SIGBUS`, database corruption, FFI bugs).

### Option A: Android Emulator with 16 KB System Image

1. In **Android Studio**, open **Tools > SDK Manager**.
2. Go to the **SDK Platforms** tab and check **Show Package Details**.
3. Expand **Android 15 (VanillaIceCream)** (API 35) or **Android 16** (API 36+).
4. Install one of the 16 KB system images matching your host CPU:
   - **Apple Silicon (M1/M2/M3/M4) / ARM64 host:** `Google APIs Experimental 16 KB Page Size ARM 64 v8a System Image`
   - **Intel / AMD x86_64 host:** `Google APIs Experimental 16 KB Page Size Intel x86_64 Atom System Image`
5. Open **Device Manager** -> **Create Virtual Device**, select that 16 KB system image, boot the AVD, and install/test your app.

### Option B: Physical Pixel Device (Developer Options)

Supported Pixel devices can reboot between 4 KB and 16 KB kernels:
- **Pixel 8 / Pixel 8 Pro / Pixel 8a** (Android 15 QPR1+)
- **Pixel 9 / Pixel 9 Pro / Pixel 9 Pro XL** (Android 15 QPR2+)

**Steps:**
1. Update the device to the latest Android 15+ system update (**Settings > System > Software updates**).
2. Enable **Developer options** (tap **Build number** 7 times in **Settings > About phone**).
3. Go to **Settings > System > Developer options**:
   - Enable **OEM unlocking** (bootloader unlock required on first switch).
   - Toggle **Boot with 16KB page size**.
4. **Warning:** Enabling 16 KB mode for the first time **wipes all data on the device** (reformatting userdata for 16 KB alignment). Back up your device first.

### Verify the Runtime Page Size & Inspect Logs

Confirm the running device/emulator is actually using 16 KB pages:

```bash
adb shell getconf PAGE_SIZE
```

Expected output:
```text
16384
```

Install your release build and watch `logcat` while exercising every feature that touches native code (startup, SQLite/local DB, camera, video/audio, crypto, maps, WebView, ML/OCR, payments):

```bash
adb install -r app-release.apk
adb logcat -c
adb logcat | grep -iE "page|16k|dlopen|UnsatisfiedLinkError|SIGSEGV|SIGBUS|linker"
```

---

## 12. Automate 16 KB Checks in CI/CD (GitHub Actions)

Add a verification step to your CI pipeline so an unaligned dependency never sneaks into a release build:

```yaml
- name: Verify 16 KB Page Size Compliance
  run: |
    export PATH="$ANDROID_HOME/build-tools/35.0.0:$PATH"
    chmod +x checkScript.sh
    ./checkScript.sh app/build/outputs/bundle/release/app-release.aab
```

---

## 13. Troubleshooting & Common Errors

### 1. `dlopen failed: ".../libfoo.so" is not 16 KB aligned` / `UnsatisfiedLinkError`
- **Cause:** `libfoo.so` has `2**12` (4 KB) ELF `LOAD` alignment or was packaged uncompressed without 16 KB zip alignment.
- **Fix:** Recompile `libfoo.so` with NDK r28+ (or NDK r27 + flexible page size flags), update the third-party plugin/SDK that bundles `libfoo.so`, and build with AGP `8.5.1+`.

### 2. Google Play Console: *"Recompile your app with 16 KB native library alignment"*
- **Cause:** One or more `.so` files in `arm64-v8a` or `x86_64` inside your `.aab` are still aligned to 4 KB.
- **Fix:** Check Play Console's **App bundle explorer -> Details** (or run `./checkScript.sh app-release.aab`) to get the exact `.so` filenames, trace their dependency via `./gradlew :app:dependencies`, and upgrade NDK/Flutter/plugins accordingly.

### 3. `Your project is configured with Android NDK X, but the following plugin(s) depend on a different Android NDK version`
- **Cause:** A Flutter/Android plugin requests a newer NDK (e.g., `27.0.12077973`) than your project's default (`flutter.ndkVersion` / `26.3.11579264`).
- **Fix:** Install **NDK r28+** (`28.2.13676358`) and explicitly set `ndkVersion = "28.2.13676358"` in `android/app/build.gradle(.kts)`.

### 4. `error: use of undeclared identifier 'PAGE_SIZE'` after upgrading to NDK r28+
- **Cause:** NDK r28+ undefines `PAGE_SIZE` on 64-bit ABIs because page size is a runtime property.
- **Fix:** Replace `PAGE_SIZE` with `sysconf(_SC_PAGESIZE)` or `getpagesize()` (see [Section 9](#9-fix-c-c-kotlin--java-code-page-size-agnostic-code)).

### 5. `zipalign version doesn't support 16KB alignment checks` in `checkScript.sh`
- **Cause:** Your `PATH` points to Android SDK Build-Tools older than `35.0.0`.
- **Fix:** Install `build-tools;35.0.0` (or newer) and prepend it to `PATH`.

### 6. `libflutter.so` fails with `2**12`
- **Cause:** App was built with an older Flutter SDK version.
- **Fix:** Run `flutter channel stable && flutter upgrade`, update AGP (`8.5.1+`) and `ndkVersion` (`28.2.13676358`), then run `flutter clean && flutter build appbundle --release`.

### 7. `libc++_shared.so` fails with `2**12`
- **Cause:** Built with NDK r26 or older, or an older third-party `.aar` bundled its own 4 KB `libc++_shared.so` that overrides your NDK's copy.
- **Fix:** Upgrade `ndkVersion` to `28.2.13676358` (or `27.0.12077973`+ with flexible page sizes) and audit dependencies bundling duplicate `libc++_shared.so`.

### 8. `libRSSupport.so` or `librsjni.so` fails with `2**12`
- **Cause:** Legacy RenderScript support library in your project or a dependency.
- **Fix:** Remove RenderScript usage and migrate to `RenderEffect`, RenderScript Replacement Toolkit, or updated image libraries.

### 9. `bundletool dump config` shows `PAGE_ALIGNMENT_4K`
- **Cause:** Built with AGP older than `8.5.1`.
- **Fix:** Upgrade Android Gradle Plugin to `8.5.1+` (recommended `8.7.3+`) and matching Gradle wrapper (`8.7+`).

### 10. `checkScript.sh` shows `PASS` for `arm64-v8a` / `x86_64`, but `WARN` for `armeabi-v7a` / `x86`
- **Cause:** Some prebuilt 32-bit `.so` files still align to `2**12`.
- **Fix:** Google Play's 16 KB requirement targets 64-bit architectures (`arm64-v8a` / `x86_64`), so `arm64-v8a` and `x86_64` passing is what satisfies Google Play compliance. Rebuilding 32-bit ABIs with NDK r28+ when possible is still good hygiene.

---

## 14. Official Documentation & References

- **Android Developers — Support 16 KB page sizes:** https://developer.android.com/guide/practices/page-sizes
- **Android NDK Revision History:** https://developer.android.com/ndk/downloads/revision_history
- **Android `zipalign` Tool Guide:** https://developer.android.com/tools/zipalign
- **Flutter 16 KB Page Size Tracking Issue (`flutter/flutter#150168`):** https://github.com/flutter/flutter/issues/150168
- **Android Developers — Build-Tools & AGP Release Notes:** https://developer.android.com/build/releases/gradle-plugin
