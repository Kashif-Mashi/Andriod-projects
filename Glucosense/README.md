<div align="center">

<img width="1200" alt="GlucoSense banner" src="assets/banner.svg" />

<br/>

[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2024%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20(M3)-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Room](https://img.shields.io/badge/Database-Room-FFCA28?style=for-the-badge&logo=sqlite&logoColor=black)](https://developer.android.com/training/data-storage/room)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

</div>

# GlucoSense

GlucoSense is a privacy-first Android wellness tracker. You can log blood glucose readings (typed in, or received from a Bluetooth glucose meter), check your pulse with the phone camera, review your history, and export a PDF summary to share with a clinician. All data stays on the device.

> **Important:** a phone cannot measure blood glucose. GlucoSense does not estimate glucose from the camera, from your age, or from any other sensor. Glucose values come only from a meter or from numbers you enter yourself. See [Medical disclaimer](#medical-disclaimer).

---

## What the app does

| Feature | Status | Details |
|:---|:---:|:---|
| **Pulse check (camera + flash)** | 🟢 Working | Finger over the rear camera with the torch on (photoplethysmography). Real-time finger detection, 30 s scan, pause when the finger lifts, result only when the signal is clear. |
| **Manual glucose log** | 🟢 Working | Enter a value in mg/dL or mmol/L with a context: fasting, before meal, after meal, bedtime. |
| **Bluetooth glucose meter** | 🟡 Implemented, needs hardware testing | Standard Bluetooth SIG Glucose Service (`0x1808`, measurement characteristic `0x2A18`, RACP `0x2A52`). Packet parsing is in `BleGlucosePacketParser`. |
| **Demo mode** | 🟢 Working | Settings switch for presentations when no meter is available. Shows a banner, a simulated meter and a sample week of glucose data. Details below. |
| **History** | 🟢 Working | Daily, weekly and monthly views, glucose trend chart, recent entries, delete entries. |
| **PDF report** | 🟢 Working | A4 summary of the glucose log with profile, summary metrics and a disclaimer. Shared through Android `FileProvider`. |
| **Multiple profiles** | 🟢 Working | Several people can use one phone. Each profile has its own readings and preferred unit. |
| **Name validation** | 🟢 Working | Letters only (plus spaces, `.`, `-`, `'`) with a visible hint and an error message. |
| **Cloud sync / backup** | ⚪ Not built | Everything is local. |

### Pulse check

1. Open the **Pulse** tab and tap start. The flash turns on and the rear camera starts.
2. Place a fingertip over the camera and flash. Press lightly, do not squeeze.
3. The 30 second countdown starts only after the finger has been steady for 1 second and the red level has stopped drifting.
4. If you lift your finger, the scan pauses, the phone vibrates and a warning appears. Put the finger back and the scan restarts from 30 s. After 30 s without a finger the scan is cancelled.
5. After 30 s the signal is tested. If it is not clear yet, the app keeps measuring for up to 15 s more, re-testing every 2.5 s. A pulse is shown only when the signal passes the test. Otherwise you get a "try again" message, never a made-up number.
6. The torch is turned off on every exit.

**How the result is accepted** (see `PpgSignalProcessor`): the red and green channels are resampled to 20 Hz, slow drift is removed, and a 0.7 to 3.0 Hz band-pass is applied. Ten-second windows are checked every 2.5 s. A channel passes when at least 4 consecutive windows have a clear dominant peak (at least 50% of band power around the peak) and the peaks agree within 5 BPM. The reported value is the median peak of that run, between 40 and 200 BPM.

**Checked against real recordings:** the test suite replays real finger recordings (`app/src/test/resources`) and expects about 94 BPM from them, and rejects seeded white-noise, random-walk, drifting and finger-lifted signals. A third real recording gave 112 BPM with both channels agreeing.

**Limits:** this is an optical estimate of resting pulse, not an ECG. It depends on the phone camera, finger pressure and lighting, and it has not been clinically validated. Compare it with a manual count before trusting it. The app reports pulse only: heart rate variability is not computed, and the calm / stressed tag on a saved pulse is chosen by the user.

### Demo mode

For presentations where no glucose meter is available. Turn it on in **Profile → Demo mode** (off by default).

- A banner on every screen reads "Demo mode: sample data, not real readings".
- **Glucose → Demo meter** runs a simulated meter that cycles through sample values.
- **Home → Load sample week** adds five sample glucose readings.
- Demo readings carry an `isDemo` flag, are hidden when demo mode is off, and are deleted when you switch demo mode off, so they cannot mix with real data. Reports list their source as "Demo Simulator".
- Pulse is never faked. It always comes from the camera.

---

## Tech stack

- **Language:** Kotlin 2.2.10
- **UI:** Jetpack Compose, Material 3 (Compose BOM 2024.09.00)
- **Architecture:** MVVM with a single `MainViewModel`, repository layer and use cases
- **Storage:** Room 2.7.0
- **Camera:** CameraX 1.5.0 (Camera2 interop for frame rate and exposure control)
- **Bluetooth:** Android BLE APIs (`android.bluetooth.le`)
- **Async:** Kotlin Coroutines and `StateFlow`
- **Reports:** Android `PdfDocument`
- **Build:** Android Gradle Plugin 9.1.1, KSP

Min SDK 24 (Android 7.0), target and compile SDK 36.

---

## Project structure

```text
app/src/main/java/com/kashif/
├── GlucoSenseApplication.kt          # App container and dependencies
├── MainActivity.kt                   # Compose host, bottom dock, demo banner
├── data/
│   ├── bluetooth/BleGlucosePacketParser.kt
│   ├── db/                           # Room database and DAOs
│   ├── model/                        # Entities and ClinicalReference (reference ranges)
│   └── repository/HealthRepository.kt
├── domain/
│   ├── model/HealthStats.kt
│   └── usecase/                      # Save, validate, evaluate, trends, report
├── sensor/
│   ├── PpgSignalProcessor.kt         # Pulse validity rule and BPM
│   ├── PulseMeasurementStateMachine.kt  # Wait, measure, pause, extend, analyze
│   ├── CameraSignalSource.kt         # CameraX, torch, exposure and 30 fps request
│   ├── PpgCameraAnalyzer.kt          # Per-frame red/green/blue statistics
│   ├── FingerDetector.kt
│   ├── SignalSource.kt, DebugFileSignalSource.kt
│   └── GlucoseSensorManager.kt       # BLE scan, GATT client, demo meter
├── service/PdfReportGenerator.kt
└── ui/
    ├── MainViewModel.kt
    ├── components/                   # Dock, dialogs, validated name field
    ├── screens/                      # Dashboard, Glucose, Pulse, History, Profile, Onboarding, Splash
    └── theme/

app/src/test/
├── java/com/kashif/                  # Unit tests
└── resources/                        # Real finger recordings (CSV) used by the tests
```

---

## Getting started

### Requirements

- Android Studio (current stable) with JDK 17 or newer
- A physical Android phone with a rear camera and flash for the pulse check. The rest of the app, including demo mode, runs on an emulator.
- A Bluetooth glucose meter that supports the standard Glucose Service, if you want to test the Bluetooth path.

No API keys are needed to build or run the app.

### Run

```bash
git clone https://github.com/Kashif-Mashi/Glucosense.git
cd Glucosense
```

Open the folder in Android Studio, wait for the Gradle sync, select a device and press **Run**.

### Test

```bash
./gradlew testDebugUnitTest
```

The pulse tests cover the state machine (finger wait, settling, lift and restart, 45 s extension), the two real recordings, seeded noise rejection, synthetic 45, 72 and 150 BPM signals, and name validation.

### Debug builds only

The pulse screen shows a small diagnostics overlay and an **Export last session (CSV)** button. The CSV holds the per-frame values and is useful for tuning the signal processor.

---

## Known limitations

- Glucose is never measured by the phone. Without a meter, use manual entry.
- Bluetooth meter support follows the standard profile but has not been tested against many meter models.
- The PDF report covers glucose readings only. Pulse readings are not included yet.
- `HeartRateStressScreen.kt` and `PpgPulseAnalyzer.kt` are older files from an earlier pulse prototype. The app no longer uses them and they can be deleted.
- Pulse accuracy has been checked on a small number of real recordings from one phone.

---

## Medical disclaimer

GlucoSense is an informational wellness and tracking tool. It is **not** a medical device and is **not intended for diagnosis, treatment, or management of diabetes or heart conditions**. Reference ranges shown in the app follow general ADA and AHA guidance and are for context only. Talk to a qualified healthcare professional about medical decisions, medication, and personal targets. Do not use the pulse result to decide on medical care.

---

## Contributing

1. Fork the repository and create a branch (`git checkout -b feature/your-change`).
2. Follow the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html).
3. Add unit tests for any change to signal processing, validation or reference ranges.
4. Cite a published guideline for any change to clinical reference values.
5. Open a pull request using Conventional Commit messages (`feat:`, `fix:`, `docs:`).

## License

MIT. See [LICENSE](LICENSE).