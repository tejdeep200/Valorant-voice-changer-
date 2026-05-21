# 🔴 Valorant Voice Changer — Android App

> Real-time voice changer for 24 Valorant agents. Select any agent and your
> microphone input is instantly transformed with pitch-shifting, echo, reverb,
> and robotic effects.

---

## How to Build the APK

### Requirements
| Tool | Version |
|------|---------|
| Android Studio | Hedgehog 2023.1.1 or newer |
| JDK | 17+ (bundled with Android Studio) |
| Android SDK | API 34 |
| Gradle | 8.2 (auto-downloaded) |

### Steps

1. **Open the project**
   - Launch Android Studio → *Open* → select the `ValorantVoiceChanger` folder.

2. **Sync Gradle**
   - Android Studio will sync automatically. If prompted, click **Sync Now**.

3. **Build debug APK** (for testing, no signing needed)
   ```
   Build → Build Bundle(s) / APK(s) → Build APK(s)
   ```
   Output: `app/build/outputs/apk/debug/app-debug.apk`

4. **Build release APK** (for sharing)
   ```
   Build → Generate Signed Bundle / APK → APK → create/use a keystore
   ```

5. **Install on your phone**
   - Enable *Install unknown apps* / *Unknown sources* on your Android device.
   - Transfer the APK via USB / Google Drive / AirDrop and tap to install.
   - Grant **Microphone** permission when prompted.

---

## How to Use

1. Open **Valorant Voice Changer**.
2. Tap a **role chip** (All / Duelist / Sentinel / Initiator / Controller) to filter.
3. Tap an **agent card** to load their voice profile.
4. Tap **▶ ACTIVATE** — the app starts capturing your microphone and
   playing the transformed voice through your earpiece/speaker.
5. Tap **⏹ DEACTIVATE** to stop.

---

## Using During Valorant (PC)

Because Valorant runs on PC you need to route the phone audio to your PC mic.

### Option A — Bluetooth + VB-Cable (Recommended)
1. Install [VB-Cable](https://vb-audio.com/Cable/) on your PC.
2. Pair your phone to your PC via Bluetooth.
3. Set Bluetooth audio as the input device in Discord/Valorant voice settings.
4. Your transformed voice comes out of the phone speaker → picked up via
   Bluetooth mic → arrives clean on PC.

### Option B — USB Audio
1. Use a USB-C Audio adapter on your phone.
2. Connect a 3.5 mm cable from the phone headphone port to your PC **line-in**.
3. Set line-in as your Discord/Valorant microphone.

### Option C — Speakerphone (Quick)
1. Put your phone on the desk with speakerphone on.
2. Your PC microphone picks up the transformed voice directly.
   (Quality depends on room acoustics.)

---

## Agent Voice Profiles

| Agent | Role | Effect |
|-------|------|--------|
| Jett | Duelist | High pitch + breathy |
| Reyna | Duelist | Rich reverb |
| Phoenix | Duelist | Energetic British |
| Yoru | Duelist | Deep echo |
| Neon | Duelist | Electric + fast |
| Iso | Duelist | Deep + calm |
| Sage | Sentinel | Serene reverb |
| Cypher | Sentinel | Masked + modulated |
| Killjoy | Sentinel | Bright + robotic |
| Chamber | Sentinel | Smooth French |
| Deadlock | Sentinel | Norwegian female |
| Vyse | Sentinel | Mysterious |
| Sova | Initiator | Deep Russian |
| Breach | Initiator | Gruff Swedish |
| Skye | Initiator | Warm Australian |
| KAY/O | Initiator | Heavy robot voice |
| Fade | Initiator | Creepy dark reverb |
| Gekko | Initiator | Chill California |
| Clove | Initiator | Eerie Scottish |
| Brimstone | Controller | Deep military |
| Viper | Controller | Cold toxic |
| Omen | Controller | Ultra-deep spectral |
| Astra | Controller | Cosmic reverb |
| Harbor | Controller | Indian ocean echo |

---

## Permissions
- `RECORD_AUDIO` — capture microphone for real-time processing.
- `MODIFY_AUDIO_SETTINGS` — adjust audio routing.

No internet access, no data collection. 100 % offline.
