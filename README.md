# [Fun learning]Learn for maths

Android WebView wrapper generated with the APK Generator. No watermark, no splash ads, no branding — the code is yours.

- Package: `com.example.mywebapp`
- Version: 1.0.0 (code 1)
- Content: remote URL `https://unblockedytdomain.cygpot.online/`

## Build the APK

### Option A — Android Studio (easiest)
1. Unzip this folder.
2. Android Studio → **Open** → select the folder.
3. Let Gradle sync (it downloads everything it needs).
4. **Build → Build Bundle(s)/APK(s) → Build APK(s)**.
5. The APK lands in `app/build/outputs/apk/debug/app-debug.apk`.

### Option B — command line
Requires JDK 17 and the Android SDK (`ANDROID_HOME` set).

```bash
gradle wrapper --gradle-version 8.7   # creates gradlew (only needed once)
./gradlew assembleDebug               # debug APK
./gradlew assembleRelease             # unsigned release APK
```

### Signing a release build
```bash
keytool -genkey -v -keystore my.keystore -alias mykey -keyalg RSA -keysize 2048 -validity 10000
apksigner sign --ks my.keystore --out FunlearningLearnformaths.apk app/build/outputs/apk/release/app-release-unsigned.apk
```

## Customising
- App name → `app/src/main/res/values/strings.xml`
- Colors → `app/src/main/res/values/colors.xml`
- Icon → `app/src/main/res/mipmap-*/ic_launcher.png`
- Start URL → `START_URL` in `MainActivity.java`
