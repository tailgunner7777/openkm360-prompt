# OpenKM360 — Self-Contained Clean-Room Reproduction Guide & Master LLM Prompt

This document gives any **Nikon KeyMission 360** owner everything needed—from zero setup to a working Android app—to have an AI coding assistant generate **OpenKM360** locally on their own machine without distributing any vendor binaries, decompiled code, or extracted cryptographic tables.

> **Compatibility Notice:** This specification is verified **only** on Nikon KeyMission 360 firmware **Ver.1.3**. Other firmware versions (such as 1.6) are untested.
>
> **Disclaimer:** OpenKM360 is an independent hardware-interoperability specification and is not affiliated with, endorsed by, or sponsored by Nikon Corporation. "Nikon", "KeyMission", and "SnapBridge" are trademarks of Nikon Corporation referenced solely to describe compatibility with user-owned hardware.

---

## Part 1 — Before You Run the Prompt (Complete Beginner Setup)

### 1. What You Need on Your Computer
Install these standard developer tools on Linux or macOS (or WSL2 on Windows):
- **JDK 21** (`java -version` → 21.x)
- **Android SDK & Platform-Tools (`adb`)** — install Android Studio (or Android `commandlinetools`), accept SDK licenses (`sdkmanager --licenses`), and install `platforms;android-36` and `build-tools;36.0.0`. Set `export ANDROID_HOME=/path/to/Android/Sdk` and add `$ANDROID_HOME/platform-tools` to `PATH`.
- **Gradle 9.x** (or let Android Studio / `gradle wrapper` bootstrap it)
- **Python 3.10+** and `binutils` (`objdump`, preinstalled on Linux; `brew install binutils` on macOS)

### 2. Preparing Your Nikon KeyMission 360 Hardware
The KeyMission 360 has **no screen**—all feedback comes from its two top buttons and status LEDs:
- **Top Movie Button (front/larger button with red dot):** Pressing once wakes the camera and starts movie recording; pressing again stops. If the camera is asleep, a short tap or holding briefly wakes standby wireless mode.
- **Top Photo Button (rear/smaller button):** Takes a 360° still photo. Holding it down (~7 seconds while off/standby on default settings) enters BLE pairing/advertising standby (LEDs blink alternating green/amber).
- **Battery & microSD Door:** Open the side latch (slide lock + release) to check that:
  1. The battery (`EN-EL12`) is charged (charge via micro-USB while the camera is off; green charge LED blinks while charging and turns off when full).
  2. A **microSDXC/SDHC** card is inserted (the camera cannot shoot or store media without one).
- **Airplane Mode Switch / Setting:** Make sure Airplane Mode is **OFF** when you want to connect wirelessly. When shooting in public/untrusted areas without needing Live View, turn Airplane Mode **ON** (or power off) and copy files via USB/microSD reader instead.
- **Important Placement Tip During Wi-Fi Transfers:** Keep your Android phone **20–50 cm (8–20 inches)** away from the camera—not pressed directly against it. At ultra-close range (`-30 dBm` or stronger), the camera's 2.4 GHz radio can suffer near-field RF saturation and drop its receive link rate to `1 Mbps` (`0.1 MB/s`). Moving the phone slightly back restores normal Wi-Fi throughput.

### 3. Enabling Android Developer Options & Wireless Debugging (APK Deployment)
To let the AI assistant install and test the built APK directly on your Android 12+ phone without a USB cable:
1. **Enable Developer Options:**
   - Open **Settings → About phone** on your Android phone.
   - Scroll to **Build number** and tap it **7 times** rapidly until it says *"You are now a developer!"* (enter your PIN if prompted).
2. **Enable Wireless Debugging:**
   - Connect your phone and your computer to the **same home Wi-Fi network**.
   - Open **Settings → System → Developer options** (on Samsung/Xiaomi, check **Settings → Developer options**).
   - Turn ON **USB debugging** (optional fallback) and turn ON **Wireless debugging** → tap *"Allow on this network"*.
3. **Pair & Connect via `adb`:**
   - Tap the words **Wireless debugging** to open its submenu.
   - Tap **Pair device with pairing code** — a popup shows an IP:Port (e.g. `192.168.1.50:37123`) and a 6-digit pairing code.
   - On your computer terminal, run:
     ```bash
     adb pair <PHONE_IP>:<PAIRING_PORT>
     # Enter the 6-digit code when prompted
     ```
   - Now look at the main **Wireless debugging** screen under *"IP address & Port"* (note: the connection port is **different** from the pairing port, e.g. `192.168.1.50:39989`) and run:
     ```bash
     adb connect <PHONE_IP>:<CONNECT_PORT>
     adb devices
     ```
   - Confirm your phone appears as `<PHONE_IP>:<CONNECT_PORT>   device`. Keep the phone unlocked during installation and testing.
   - *(USB Cable Fallback: If you prefer a USB-C cable, plug the phone into your computer, tap "Allow USB debugging" on the phone screen, and verify with `adb devices`.)*

### 4. Preparing Your Local Workspace & Reference APK
Because this prompt distributes **zero** vendor binaries or cryptographic tables, you derive the two hardware interoperability constants locally from your own copy of the discontinued companion app:
1. Create two folders on your machine:
   ```bash
   mkdir -p ~/openkm360-work/scratch ~/openkm360-work/openkm360
   ```
2. Obtain the official discontinued **SnapBridge 360/170 v1.1.6** Android package (`SnapBridge360170_v116.apk`) from Nikon's official download archive / your own backup, and place it at:
   ```text
   ~/openkm360-work/scratch/SnapBridge360170_v116.apk
   ```
   *(The AI agent will read only the two binary interoperability tables needed by the camera's hardware handshake from `lib/x86_64/libLsSec-jni.so`, verify them mathematically, and never copy any vendor `.so` binary or Java source into `~/openkm360-work/openkm360`.)*

### 5. How to Run the Prompt Safely in an AI Coding Assistant
- Open an interactive AI coding agent workspace (such as **Claude Code**, **Google Antigravity**, **Cursor**, or **Windsurf**) rooted at `~/openkm360-work`.
- **Paste the Master Prompt from Part 2 directly** into the interactive chat session.
- *(Account-safety best practice: Always paste prompts manually into official interactive sessions, or use official pay-as-you-go API keys in third-party open-source harnesses—never use automated terminal/UI keystroke injection or unofficial OAuth proxies against consumer AI subscriptions.)*

---

## Part 2 — Copy-Paste Master Prompt

Copy everything inside the code block below and paste it into your AI coding assistant:

````markdown
You are building **OpenKM360** (`com.km360.open`), a clean-room, pure-Kotlin Android 12+ companion application (Jetpack Compose, Material 3 dark theme) inside `./openkm360` that interoperates with my personally owned **Nikon KeyMission 360** action camera (firmware Ver.1.3) using standard BLE GATT, Android `WifiNetworkSpecifier`, and CIPA DC-X005 PTP/IP (ISO 15740) over TCP port `15740`.

Follow every architectural, cryptographic, protocol, UI layout, testing, and clean-room requirement below in a single autonomous pass. Do not skip features or simplify the UI.

---

### 1. Clean-Room & Licensing Rules (Strict)
1. Target project directory: `./openkm360` (fresh standalone project; MIT `LICENSE`, `.gitignore`, `README.md`).
2. **Zero proprietary binaries or vendor code** may ever enter `./openkm360`:
   - Do **not** copy any `.so`, `.jar`, `.dex`, or decompiled `.java` files into `./openkm360`.
   - Do **not** use `com.nikon.*` package names, JNI wrappers, or glibc `rand()` clones.
   - Do **not** hardcode any real camera serial number or factory default Wi-Fi password (`NikonKeyMission`) in app defaults or unit tests (use `""` defaults with UI placeholders, and synthetic strings like `KM360_00000001` / `ExamplePassword` in tests).
3. Local interoperability constant derivation (from `./scratch/SnapBridge360170_v116.apk`):
   - Unzip only `lib/x86_64/libLsSec-jni.so` into `./scratch/`.
   - Using Python + `objdump -s -j .rodata` (or `elftools`), inspect two read-only interoperability tables required by the camera firmware's BLE handshake:
     - VMA `0x2A00..0x4A90` (`0x2090` = 8,336 bytes): 1,042 little-endian `uint64` entries (`18` P-keys + `4 × 256` S-box entries). Verify that the upper 32 bits of all 1,042 entries are `0`, pack their lower `uint32` words as 4,168 little-endian bytes, and Base64-encode as `AUTH_KEYBLOCK_U32_B64`.
     - VMA `0x4AC0..0x4B00` (`0x40` = 64 bytes): 8 × 8-byte pairing keys. Base64-encode as `PAIRING_KEYS_B64`.
   - Do **not** extract `0x4B00..0x6B90` — those are standard Blowfish π fractional hex digits and **must** be computed mathematically from π in Kotlin.
   - Run a quick Python `ctypes` differential test in `./scratch/` against `libLsSec-jni.so` (`LsSecInit`, `LsSec1stStage`, `LsSec2ndStage`, `LsSec3rdStage`, `LsSec4thStage`, `LsSecGenerateKey`, `LsSecEncipher`, `LsSecDecipher`) to confirm your clean-room 32-bit Blowfish handshake + session cipher produces **byte-identical** outputs across all 8 pairing keys.

---

### 2. Project & Gradle Configuration (`./openkm360`)
- Package: `com.km360.open`, `minSdk = 31`, `targetSdk = 36`, `compileSdk = 36`, Java/Kotlin JVM target `21`.
- Modern Jetpack Compose + Material 3 + `ActivityResultContracts` + `AndroidViewModel` + Kotlin Coroutines + JUnit4 unit tests.
- `AndroidManifest.xml` permissions:
  - `BLUETOOTH_SCAN` (`android:usesPermissionFlags="neverForLocation"`), `BLUETOOTH_CONNECT`
  - `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `CHANGE_NETWORK_STATE`, `INTERNET`
- `.gitignore` must exclude `.gradle/`, `.kotlin/`, `build/`, `app/build/`, `local.properties`, `.idea/`, `*.iml`, `*.jks`, `*.keystore`.

Create this exact 12-file source layout under `app/src/main/java/com/km360/open/` (plus 2 test files under `app/src/test/`):
1. `ble/Blowfish32.kt`
2. `ble/LsSecAuth.kt`
3. `ble/LsSecCrypto.kt`
4. `ble/Km360BleClient.kt`
5. `protocol/BleProtocol.kt`
6. `protocol/PtpCodec.kt`
7. `ptpip/PtpIpClient.kt`
8. `wifi/Km360WifiConnector.kt`
9. `media/MediaHelpers.kt`
10. `settings/SettingsCatalog.kt`
11. `Km360ViewModel.kt`
12. `MainActivity.kt`

---

### 3. Clean-Room BLE Cryptography (`Blowfish32.kt`, `LsSecAuth.kt`, `LsSecCrypto.kt`)

#### `Blowfish32.kt`
- Compute the first `18 + 4 * 256 = 1042` 32-bit fractional hexadecimal words of **π** lazily at runtime using **Chudnovsky binary splitting** (`BigInteger`, `bits = wordCount * 32 + 256`) — zero hardcoded π arrays.
- Standard 16-round 32-bit Blowfish Feistel function:
  - `f = ((s0[(l ushr 24) and 0xFF] + s1[(l ushr 16) and 0xFF]) xor s2[(l ushr 8) and 0xFF]) + s3[l and 0xFF]` (all 32-bit modular `Int` addition).
  - `encryptBlock(left, right)` runs 16 rounds (`p[0..15]`), XORs `lOut = lr.hi xor p[16]` and `rOut = lr.lo xor p[17]`, and returns `(rOut, lOut)` (standard Blowfish post-swap).
  - `decryptBlock(left, right)` runs 16 reverse rounds (`p[17 downTo 2]`), XORs `p[1]` and `p[0]`, returns `(rOut, lOut)`.
- `cbcMac(data, ivLeft = 0x01020304, ivRight = 0x05060708)`:
  - Big-endian 32-bit block words (`readBe32` / `writeBe32`).
  - Processes 8-byte blocks (at least 1 block even if empty); if final block `< 8` bytes, pads trailing bytes with `0xFF`. Returns final 8-byte ciphertext block.
- `cbcEncrypt` / `cbcDecrypt`: big-endian 32-bit block words, default 8-byte all-zero IV, `data.size % 8 == 0`.
- `expandWithFrozenP(seed: ByteArray)` (derives the per-session cipher from an 8-byte seed):
  - Start from `PI_INIT` (`pBase`, `sBase`). Build `p[0..17]` by cycling `seed` bytes big-endian into 18 32-bit words and XORing with `pBase[i]`; copy `sBase` into `s[0..3]`.
  - **Pass 1:** Starting at `(l = 0, r = 0)`, run 9 iterations (`j = 0..8`) of `encryptBlock(l, r)` updating `p[2*j] = l; p[2*j+1] = r` live.
  - **Pass 2 (critical KeyMission schedule detail):** Freeze `frozenP = p.copyOf()`, set `w0 = frozenP[16]`, `w1 = frozenP[17]`, `l = w0`, `r = w1`. For each `table` in `s[0..3]` and `k` in `0 until 128`:
    - Run `lr = cipher.feistel(l, r, frozenP, offset = 0, reverse = false)`
    - `aOut = (lr ushr 32).toInt() xor w0`; `bOut = lr.toInt() xor w1`
    - `l = bOut`; `r = aOut`
    - `table[2 * k] = l`; `table[2 * k + 1] = r` (mutating `s` in place while `frozenP` stays fixed!).

#### `LsSecAuth.kt` & `LsSecCrypto.kt`
- Client-only handshake with injectable `nonceProvider: () -> ByteArray` defaulting to 8-byte `SecureRandom`.
- `createClientNonce()`: generates & stores 8-byte `clientNonce`.
- `computeProof(serverNonce, clientNonce, serverData)`:
  - Finds `matchedIndex` in `0..7` where `authMac(PAIRING_KEYS[idx] + serverNonce + clientNonce)` equals `serverData` (throws `SecurityException` if none).
  - Saves `header = byteArrayOf(matchedIndex.toByte(), serverNonce[1], serverNonce[2], serverNonce[3], clientNonce[0], clientNonce[1], clientNonce[2], clientNonce[3])`.
  - Returns `authMac(PAIRING_KEYS[matchedIndex] + clientNonce + serverNonce)` (note swapped nonce order!).
- `deriveSessionKey(serverId, clientId)`: `seed = authMac(serverId + clientId + header)` → `sessionCipher = Blowfish32.expandWithFrozenP(seed)`.
- `LsSecCrypto`: persists a random 8-byte `clientId` in `SharedPreferences` (`openkm360_ble`, key `client_id_hex`, ensuring it's non-zero) and wraps `LsSecAuth`.

---

### 4. BLE GATT Protocol (`BleProtocol.kt`, `Km360BleClient.kt`)
- Service UUIDs:
  - `SERVICE_LSS = 0000DE01-3DD4-4255-8D62-6DC7B9BD5561`
  - `SERVICE_ADV = 6155BDB9-C76D-628D-5542-D43D01DE0000`
- Characteristic UUIDs (all sharing `-3DD4-4255-8D62-6DC7B9BD5561` suffix):
  - `00002000` `AUTHENTICATION`
  - `00002001` `POWER_CONTROL`
  - `00002004` `CONNECTION_CONFIG` (102 bytes: `flags: u8`, `encSsid: 32B`, `encPass: 64B`, `security: u8`, `btChannel: u32 LE`)
  - `00002005` `CONNECTION_ESTABLISH` (`byteArrayOf(0x01)` wakes Wi-Fi AP)
  - `00002009` `LSS_FEATURE` (`u32 LE` flags)
  - `00002A19` `BATTERY_LEVEL` (`u8` percentage)
- CCCD descriptor: `00002902-0000-1000-8000-00805F9B34FB` (enable Indication or Notification based on characteristic properties).
- `ScannedCamera(name, address, rssi, device, rssiHistory: List<Int> = listOf(rssi))`:
  - Match scan results where device name contains `"KeyMission"` or `"KM360"` (case-insensitive) OR `SERVICE_LSS` / `SERVICE_ADV` is in advertised service UUIDs.
  - In `Km360ViewModel.startBleScan()`, maintain a **rolling 30-sample `rssiHistory`** per MAC address as BLE advertisements arrive!
- Handshake & Wi-Fi Wake flow (`authenticateAndWakeWifi`):
  1. Connect GATT (`TRANSPORT_LE`), request MTU 185 (ignore if declined), discover services.
  2. Enable notifications/indications on `00002000`.
  3. Write 17-byte Stage 1 `AuthPacket(stage = 1, clientNonce, clientId)`.
  4. Receive Stage 2 (`serverNonce`, `serverData`) via notification (with read fallback on timeout) → compute proof → write Stage 3 `AuthPacket(stage = 3, clientNonce, proof)` → receive Stage 4 (`serverId = field2`) → `deriveSessionKey(serverId, clientId)`.
  5. Read `00002009` (`LSS_FEATURE`) & `00002A19` (`BATTERY_LEVEL`).
  6. Read `00002001` (`POWER_CONTROL`); if `1`, write `byteArrayOf(3)` to wake main processor.
  7. Poll/read `00002004` (`CONNECTION_CONFIG`, up to 8 retries × 100 ms until `>= 102` bytes), decrypt `encryptedSsid` (32B) and `encryptedPassword` (64B, unless `security == 0`) with `sessionCipher.cbcDecrypt`, trim at first `0x00` byte as UTF-8.
  8. Write `0x01` to `00002005` (`CONNECTION_ESTABLISH`) to start the camera's Wi-Fi AP, then disconnect BLE cleanly.

---

### 5. Local Wi-Fi & Streaming PTP/IP (`Km360WifiConnector.kt`, `PtpCodec.kt`, `PtpIpClient.kt`)
- **`Km360WifiConnector`**: Use `WifiNetworkSpecifier.Builder().setSsid(ssid).setWpa2Passphrase(passphrase)` inside `NetworkRequest.Builder().addTransportType(TRANSPORT_WIFI).removeCapability(NET_CAPABILITY_INTERNET)`. Extract gateway IPv4 from `ConnectivityManager.getLinkProperties(network)` (fallback `"192.168.0.10"`). Return `BoundWifiSession(network, cameraIp)`.
- **`PtpIpClient` (`192.168.0.10:15740`, CIPA DC-X005 little-endian framing)**:
  - Bind sockets via `network.socketFactory` (or `SocketFactory.getDefault()` for manual Direct TCP mode).
  - Open **Command socket**: send `InitCommandRequest` (type `1`, 16-byte big-endian GUID + UTF-16LE null-terminated `"OpenKM360"` + `u32 LE 0x00010000`) → receive `InitCommandAck` (type `2`, read `connNumber: u32 LE`).
  - Open **Event socket**: send `InitEventRequest` (type `3`, `connNumber`) → receive `InitEventAck` (type `4`).
  - Send `OpenSession` (`0x1002`, param `1`; accept `RC_OK = 0x2001` or `RC_SESSION_ALREADY_OPEN = 0x201E`).
  - Serialize all commands through a Kotlin `Mutex`.
  - **CRITICAL — 32 KiB Streaming Data Receiver**:
    - Never buffer an entire `PKT_DATA` (`10`) or `PKT_END_DATA` (`12`) packet into a single giant `ByteArray`! Multi-GB 360° MP4 videos (e.g. 1.26 GB) arrive as huge `PKT_END_DATA` frames that would OOM or freeze progress at 0%.
    - Instead, read the 4-byte `txId` header, then loop in **32 KiB (`32 * 1024`) slices**, checking `currentCoroutineContext().ensureActive()` on every slice, writing directly to `streamOut` (or `ByteArrayOutputStream` for small metadata commands), and firing `onProgress(gotBytes, expectedBytes)` throttled to every `120 ms` (plus completion).
- **KeyMission 360 Opcodes (note swapped movie opcodes!)**:
  - Standard: `GetDeviceInfo 0x1001`, `GetObjectHandles 0x1007` (`params = [-1, 0, 0]`), `GetObjectInfo 0x1008`, `GetObject 0x1009`, `GetThumb 0x100A`, `GetDevicePropDesc 0x1014`, `SetDevicePropValue 0x1016`.
  - Vendor: `GetLargeThumb 0x90C4` (fallback to `0x100A`), `StartLiveView 0x9201`, `EndLiveView 0x9202`, `GetLiveViewImage 0x9203` (scan after byte offset `64..512` for JPEG SOI `0xFF 0xD8` to skip the 384-byte Nikon header), `CaptureRecInMedia 0x9207` (`params = [-1, 0]`).
  - **KeyMission 360 Movie Recording (SWAPPED vs DSLRs)**: `OP_KM360_START_MOVIE_REC = 0x920B`, `OP_KM360_STOP_MOVIE_REC = 0x920A`!
  - Pause Live View automatically before starting any file download so 100% of PTP/IP bandwidth goes to media transfer; delete incomplete `IS_PENDING=1` `MediaStore` rows on cancellation or error.
- **Camera Properties & `SettingsCatalog.kt`**:
  - Include KeyMission 360's PTP properties (`0x5001`, `0x5005`, `0x500E`, `0x500F`, `0x5010`, `0x5011`, `0x501F`, `0xD05D`, `0xD0A0`, `0xD0AA`, `0xD100`, `0xD1A2`, `0xD1A4`, `0xD1F1`, `0xD303`, `0xD304`, `0xD320`..`0xD329`, `0xD331`..`0xD335`, `0xD338`..`0xD345`, `0xD347`, `0xD349`, `0xD407`, `0xDF52`..`0xDF54`, `0xDF63`, `0xDF64`) with friendly labels (e.g. `0xD0A0`: `90 -> "4K • 2160/24p"`, `100 -> "4K • 2160/30p"`, `60 -> "Full HD • 1080/60p"`, etc.).
  - Group into 6 sections: `Video & Recording`, `Photo & Image`, `Power & Hardware`, `Wi-Fi & Bluetooth`, `Metadata & Copyright`, and collapsible `Diagnostics & Advanced` (collapsed by default).
  - `isBooleanToggle`: writable 2-value `(0, 1)` enums use a direct Material 3 `Switch` **except** `0xD339` (Wi-Fi Security), `0xD325` (NTSC/PAL), and `0xD344` (Connection Mode), which open radio choice dialogs. Mask `0xD340` (`wifi_password`) as `"••••••••"`.

---

### 6. Exact 4-Tab Material 3 Dark UI Layout (`MainActivity.kt`)
Use a dark color scheme (`primary = Color(0xFFFFC107)` Nikon-gold accent, `background = Color(0xFF0F1113)`, `surface = Color(0xFF1A1D21)`, `surfaceVariant = Color(0xFF23272D)`). Keep `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` active whenever `liveViewRunning` or `batchDownload != null`.

#### TopAppBar (Never Overlap or Wrap)
- Title `Column(Modifier.padding(end = 8.dp))`: `"OpenKM360"` bold (`maxLines = 1`) + `state.statusText` (`labelSmall`, green `0xFF69F0AE` when `ptpConnected`, `maxLines = 1, overflow = TextOverflow.Ellipsis`).
- Actions: battery percentage (`"${pct}%"` in primary gold) + `"Disconnect"` `TextButton` when `ptpConnected`.

#### Bottom NavigationBar (4 Tabs)
`Connect`, `Remote`, `Media`, `Settings`.

#### Tab 1 — `Connect`
1. **Bluetooth Permission Banner** (shown only if `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` not granted).
2. **Card 1: `1. BLE Discovery & Wake Wi-Fi`**
   - Instruction subtitle + `"Scan KeyMission BLE"` / `"Stop BLE Scan"` button.
   - For each `ScannedCamera`:
     - Top `Row` (`fillMaxWidth()`, `CenterVertically`):
       - Left `Column(Modifier.weight(1f).padding(end = 12.dp))` with `cam.name` (`maxLines = 1, Ellipsis`) and `cam.address` (`maxLines = 1, Ellipsis`).
       - Right `Button` (`contentPadding = PaddingValues(horizontal = 16.dp, vertical = 10.dp)`) with `Text("Connect", maxLines = 1, softWrap = false)` — **must NEVER wrap vertically one letter per line!**
     - Directly beneath the row: **`RssiSignalGraph(samples = cam.rssiHistory, currentRssi = cam.rssi)`**:
       - Dark card (`0xFF14181C`, border `0xFF262C33`) with header row: left `"$currentRssi dBm • $qualityLabel"` (`Strong` `>= -55` green `0xFF69F0AE`, `Good` `>= -75` yellow `0xFFFFD54F`, `Weak` `< -75` red `0xFFFF8A80`, `Modifier.weight(1f)`) and right `"$minSeen..$maxSeen dBm"` (or `"sampling…"`).
       - Left Y-axis labels (`-25`, `-60`, `-100`) + 52dp Compose `Canvas` sparkline over `-100f..-25f dBm` with `-40/-60/-80` horizontal reference lines, vertical gradient fill under the curve, rounded stroke (`3f`), and a dot on the latest sample.
3. **Card 2: `2. Direct Wi-Fi PTP/IP (Port 15740)`**
   - `OutlinedTextField`s for SSID (default `""`, placeholder `"KM360_XXXXXXXX"`), Password (default `""`, placeholder `"Auto-filled via BLE, or enter manually"`), and Camera IP (default `"192.168.0.10"`).
   - Buttons: `"Join AP & Connect"` and `"Direct TCP Only"`.
4. **Card 3: `Protocol Log`** — last 25 timestamped events in `FontFamily.Monospace`, `11.sp`.

#### Tab 2 — `Remote`
- 16:9 Live View preview `Card` (renders live `Bitmap` or centered status text) + `"Start Live View"` / `"Stop Live View"` button.
- Action buttons: `"Take 360° Photo"` (`0x9207`) and `"Start 360° Movie"` / `"Stop 360° Movie"` (`0x920B` / `0x920A`, red tint while recording).

#### Tab 3 — `Media` (Distinct Saved Videos & Photos Design)
- **Header Row**: left `Column(Modifier.weight(1f))` with `"SD Card (${allMedia.size} items)"` + single-line `"$savedPhotoCount/${photos.size} photos • $savedVideoCount/${videos.size} videos saved"`; right compact `"Select"`/`"Done"` and `"Refresh"` `OutlinedButton`s (`maxLines = 1, softWrap = false`).
- **Live Batch Download Progress Card** (when downloading): `currentIndex/totalCount • currentFilename`, `"Cancel"` button, per-file `LinearProgressIndicator`, `"done / total (%)"` + `"X.X MB/s"` readout, and overall batch progress bar when `totalCount > 1`.
- **Last Download Summary Banner** (green surface when idle after a transfer).
- **Bulk Action Bar**:
  - In `selectMode`: `"All (N)"`, `"Clear"`, `"Download (K)"`.
  - Normal mode: primary button adapts to filter — when `VIDEOS` filter is active, show `"Save Videos (N • size)"` / `"All Videos Saved ✓"`; otherwise `"Save All Photos (N • size)"` / `"All Photos Saved ✓"` — paired with `"All Media (N)"` / `"All Saved ✓"`. Query `MediaStore.Images` (`%OpenKM360%`) and `MediaStore.Video` (`%OpenKM360%`) to detect already-saved filenames and skip duplicates automatically.
- **Filter Chips**: `All (N)`, `Photos (P)`, `Videos (V)`.
- **Sectioned `LazyColumn`**:
  - **`360° Videos` Section** (`Movies/OpenKM360`, coral accent bar `0xFFFF8A65`, `"X/Y saved"` pill):
    - Render each video as a **full-width 2-row `VideoMediaCard`** (green-tinted background `0xFF132219` + green border `0xFF2E7D32` when saved!):
      - Top row: `124.dp` 16:9 thumbnail with centered circular `"▶"` play badge and top-left `"MP4"` pill + right metadata column (`Modifier.weight(1f)`) showing full untruncated filename (`15.sp` bold), `"size • width×height"`, and capture date (plus `Checkbox` in `selectMode`).
      - Bottom row: explicit status pill (`"Saved in Movies/OpenKM360 ✓"` in green `0xFF1B5E20` vs `"On SD card"` muted) on the left + `"Save"` `Button` or `"Re-save"` `OutlinedButton` on the right (`maxLines = 1, softWrap = false`).
  - **`360° Photos` Section** (`Pictures/OpenKM360`, blue accent bar `0xFF64B5F6`, `"X/Y saved"` pill):
    - 2-column chunked rows of `PhotoMediaCard`s (16:9 thumbnail, `"JPG"` badge, `"Saved ✓"` badge + green border when saved, filename, size/resolution, date, `"Save"`/`"Re-save"` button).
- **Preview Dialog**: tapping any card (outside `selectMode`) shows large 2:1 equirectangular thumbnail, type, resolution, size, capture date, exact target folder (`Movies/OpenKM360` or `Pictures/OpenKM360`), and `"Save to Gallery"` / `"Save Again"`.

#### Tab 4 — `Settings`
- Search `OutlinedTextField` (filters by title, key, or hex code).
- Camera Clock strip (`0x5011`) with one-tap `"Sync with Phone"` button.
- Grouped cards for the 5 main `SettingGroup`s + expandable `"Diagnostics & Advanced"` toggle, inline `Switch` for booleans, radio picker dialog for enums, text dialog for strings, and per-property `CircularProgressIndicator` while saving.

---

### 7. Mandatory Unit Tests, Clean Audit & Device Deployment
1. **Unit Tests (`app/src/test/`)**:
   - `LsSecAuthTest`: known-answer vectors verified against the local differential check, all 8 pairing keys round-trip, Wi-Fi credential encrypt/decrypt round-trip (using synthetic `"KM360_00000001"` / `"ExamplePassword"`), wrong key rejection, wrong state rejection, fresh random nonces.
   - `ProtocolCodecTest`: `AuthPacket` encode/decode, 102-byte `CONNECTION_CONFIG` parser, PTP/IP packet framing, `ObjectInfo` & `PropDesc` parsers, `MediaHelpers` filter/sort/batch duplicate-skip planning, and `SettingsCatalog` grouping/boolean-switch/password-masking rules.
2. **Build & Cleanliness Gate**:
   - Run `gradle testDebugUnitTest assembleDebug --no-daemon` inside `./openkm360` until `BUILD SUCCESSFUL` with 0 test failures.
   - Audit `./openkm360` to verify: zero `.so`/`.apk` files in source, only AndroidX native libs (if any) in packaged APK, and zero occurrences of `com.nikon`, `libLsSec`, `jniLsSec`, `NikonKeyMission`, or real serial numbers.
3. **Live Wireless ADB Deployment & Visual Verification (if a phone is connected via `adb devices`)**:
   - Install via `adb install -r app/build/outputs/apk/debug/app-debug.apk`.
   - Launch `adb shell am start -n com.km360.open/.MainActivity`.
   - Capture screenshots via `adb exec-out screencap -p` into `./scratch/` and visually inspect them to confirm zero vertical button wrapping, zero clipped headers, and clean rendering across tabs.
4. Initialize `git init -b main` inside `./openkm360` and create a clean initial commit. Delete `./scratch/` when finished if requested.
````

---

## Part 3 — How to Connect & Use OpenKM360 After Installation

1. **Grant Nearby Devices Permission:** Open **OpenKM360** on your Android phone and tap **Grant Bluetooth Permissions** (Android 12+ Nearby Devices; no GPS/Location permission is required).
2. **Wake the Camera:** Press the **Movie** button briefly (or hold the **Photo** button if wireless was asleep) so the KeyMission 360 is awake and advertising BLE.
3. **Scan & Check Signal Graph:** On the **Connect** tab, tap **Scan KeyMission BLE**. You will see `KeyMission 360_XXXXXXXX`, a horizontal **Connect** button, and a live **`dBm` signal graph**.
4. **One-Tap BLE → Wi-Fi Handover:** Tap **Connect**:
   - OpenKM360 runs the `LsSec` BLE handshake, reads battery %, decrypts your camera's current Wi-Fi SSID & password (`00002004`), and wakes the camera's Wi-Fi AP (`00002005`).
   - Android shows a system prompt: **"Connect to device? OpenKM360 wants to connect to KM360_..."** → tap **Connect**.
   - Within ~2 seconds, the top bar turns green: `Connected: KeyMission 360 (KeyMission 360 Ver.1.3)  80%`.
5. **Remote Shooting:** Switch to **Remote** for 360° Live View, still shutter, or 360° movie start/stop.
6. **Downloading Photos & Videos:** Switch to **Media**:
   - **360° Videos** appear at the top in full-width cards; videos already on your phone highlight in **green** (`Saved in Movies/OpenKM360 ✓`).
   - **360° Photos** appear below in a 2-column grid (`Pictures/OpenKM360`).
   - Keep the phone **20–50 cm away** from the camera during large Wi-Fi transfers (avoid resting the phone directly on the camera body), or use USB / a microSD reader for multi-gigabyte 4K videos.
7. **Changing Camera Settings:** Switch to **Settings** to search settings, sync the camera clock with your phone in one tap, toggle switches (e.g. Underwater Mode, Wind Noise Reduction), or pick 4K/Full HD video modes.
