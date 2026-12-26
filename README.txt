Battery Alarm - Android Studio project

Features:
- Select a charge threshold from 20% to 100%.
- Start monitoring after plugging in the charger.
- Repeating alarm tone and vibration when the selected level is reached.
- Stop button in the app and Stop alarm action in the ongoing notification.

Build:
1. Open this folder in Android Studio.
2. Let Gradle sync.
3. Connect your Android phone and press Run, or use Build > Build APK(s).
4. Allow notifications when prompted.
5. Keep Battery Alarm running as a foreground service. On some Samsung phones,
   set Settings > Apps > Battery Alarm > Battery > Unrestricted to reduce
   manufacturer battery restrictions.

Important:
- Android requires a visible ongoing notification for reliable background monitoring.
- This project is source code, not a prebuilt APK.
- The alarm does not disconnect the charger; unplug the phone when alerted.
