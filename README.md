# Scientific Calculator — Android Studio Project (`onlineassetment`)

Android (Kotlin, `minSdk 21` / `targetSdk 34` / `compileSdk 35`) port of the TCS iON Scientific Calculator, with a ready-to-install debug `.apk`.

## Download & Install Guide
- **Built Android APK (Ready to Install on Android Phone / Emulator)**:
  - File: `Scientific-Caculator\app\build\outputs\apk\debug\app-debug.apk` (~5.47 MB)
  - Install via USB/ADB:
    ```bash
    adb install Scientific-Caculator\app\build\outputs\apk\debug\app-debug.apk
    ```
  - Or copy `app-debug.apk` to an Android device and tap it to install (enable "Install unknown apps" if prompted).

### Official Tools (If Building from Source)
- **Android Studio & Android SDK**: https://developer.android.com/studio
- **Java JDK 17+**: https://adoptium.net/

### Build from Command Line (Gradle)
```powershell
cd Scientific-Caculator
.\gradlew.bat assembleDebug
```

## Folder Structure
```text
onlineassetment/
├── Scientific-Caculator/
│   ├── build.gradle / settings.gradle / gradlew.bat
│   ├── app/
│   │   ├── build.gradle                                      # Android SDK 35, minSdk 21, targetSdk 34
│   │   ├── build/outputs/apk/debug/app-debug.apk             # Ready-to-install Android APK
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       ├── java/com/scientific/calculator/
│   │       │   ├── MainActivity.kt                           # Android UI activity
│   │       │   └── CalculatorEngine.kt                       # Kotlin math engine
│   │       ├── res/                                          # XML layouts, drawables, values
│   │       └── assets/                                       # Original Calculator.html/CSS/JS copy
│   └── scientific-calculator-javafx/                         # Nested JavaFX reference copy
├── README.md                                                 # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt                                    # Plain-text download, structure & improvement guide
```

## Future Improvements
1. **Signed Release APK / AAB**: Configure `signingConfigs` in `app/build.gradle` and run `assembleRelease` / `bundleRelease` for Google Play or direct release distribution.
2. **Tablet & Landscape Layout**: Add `layout-land/activity_main.xml` so buttons scale cleanly on tablets and rotated phones.
3. **Remove Duplicate Nested Folder**: Clean up or consolidate the nested `Scientific-Caculator/scientific-calculator-javafx/` directory if no longer needed.
4. **Unit & UI Tests**: Expand `app/src/test` and Espresso tests for all scientific functions.
