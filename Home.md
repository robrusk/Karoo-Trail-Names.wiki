Welcome to the Karoo-## Install

### Karoo 3 (Companion App — No Computer Needed)

1. Make sure your Karoo 3 is **connected to WiFi**
2. On your **phone**, open the browser and go to the [Releases page](https://github.com/robrusk/Karoo-Trail-Names/releases)
3. **Long-press** the APK download link (don't tap — long-press)
4. Tap **Share link**
5. Select **Hammerhead Companion** from the share menu
6. Wait for "Transfer Complete" on the phone
7. On the Karoo 3, tap **Install** when prompted
8. After install, go to **Settings → Apps → Trail Names → Permissions → Enable Location**
9. Open the Trail Names app once to register the extension
10. Add "Trail Name" to your ride profile data page

### Karoo 2 (ADB Sideload)

1. Enable Developer Mode: **Settings → About → tap Build Number 7 times**
2. Turn on USB Debugging: **Settings → Developer Options → USB Debugging**
3. Connect Karoo 2 to your computer via USB
4. Install via terminal:
   ```
   adb install RRD_Trail_Names_v1.2_beta.apk
   ```
5. Open the Trail Names app once on the Karoo to register the extension
6. Edit a Ride Profile, add the "Trail Name" data field

---

## How to Use

1. Connect your Karoo to **WiFi**
2. Open the **Trail Names** app
3. Wait for a GPS fix (coordinates will appear)
4. Tap **"Download Trails Near Me"**
5. Trails for a 20-mile radius will be downloaded and saved
6. Disconnect WiFi — trails are stored locally
7. Start a ride — trail names appear on your data field

Download trails for as many areas as you want. Each area is saved separately. Use the **X** button to delete areas you no longer need.

---

## Compatibility

| Device | Install Method | Status |
|--------|---------------|--------|
| Karoo 3 ("The Karoo") | Companion app sideload | ✅ Tested |
| Karoo 2 | ADB sideload | ✅ Tested |
Trail-Names wiki!
