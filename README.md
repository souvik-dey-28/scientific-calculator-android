<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/scientific-calculator-android/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/scientific-calculator-android/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/scientific-calculator-android/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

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



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Unified Web & Download Center | Hosted via GitHub Pages | [Open Unified Site](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/scientific-calculator-android/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).