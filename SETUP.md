# Solar Datalogger Gateway — Build Stages, Assumptions & Setup Guide

## Staged Build Plan

1. **Stage 1 — Core Data & Security Layer**: Gradle project, `AndroidManifest.xml`, Room database (`ReadingEntity`, `DeviceSeqEntity`, `ReadingDao`, `SolarDatabase`), `SecureCredentialStore` (Keystore AES-256-GCM), `SettingsRepository`, and `ReadingRepository` with safe retention pruning.
2. **Stage 2 — Read-Only Modbus TCP & Decoder**: Pure Kotlin `ModbusDecoder` (`INT16`, `UINT16`, `INT32`, `UINT32`, `FLOAT32`; word orders `ABCD`, `CDAB`, `BADC`, `DCBA`; scale multiplier; bounds/NaN guards), read-only `ModbusTcpClient` using `j2mod` (FC03/FC04 only), and JUnit4 tests in `ModbusDecoderTest.kt`.
3. **Stage 3 — MQTT TLS Publisher & ACK Protocol**: `MqttPublisher` using HiveMQ MQTT Client over TLS with QoS 1 publishing to `solar/{site_id}/{device_id}`, subscribing to `solar/{site_id}/ack`, and marking rows sent only after matching `{device_id, seq}` ACKs.
4. **Stage 4 — Foreground Service & Reliability**: `GatewayForegroundService` (`connectedDevice`), persistent notification, `BootReceiver`, sequential single-device polling with timeouts, `SystemClock.elapsedRealtime()` drift-free scheduling, `boot_id` generation, `time_ok` validation, and 30-day sent row pruning.
5. **Stage 5 — Jetpack Compose UI**: `StatusScreen` (connections, last readings, unsent/sent counts, errors, guarded deletion warning dialog) and `SettingsScreen` (Modbus, MQTT, encrypted password, dynamic register block editor).
6. **Stage 6 — Companion Test Tooling**: `tools/modbus_simulator.py` and `tools/mqtt_ack_server.py`.

## Key Assumptions

- **Register list placeholder**: Your prompt left `Register list: [paste here]` blank, so `defaultSolarRegisterBlocks()` includes a representative 6-block solar inverter map (`ac_power_w`, `dc_voltage_v`, `dc_current_a`, `grid_freq_hz`, `energy_total_kwh`, `inverter_temp_c`). Replace these in the Settings screen or directly inside `GatewayConfig.kt`. You can also test raw hex words and export Kotlin/JSON blocks from the web companion's **Register Decoder** tab.
- **Modbus addressing**: `j2mod` uses 0-based PDU offsets (`0` corresponds to register `40001` in 1-based vendor sheets). Subtract `40001` (FC03) or `30001` (FC04) when entering `start`.
- **Unit ID range**: Strictly filtered to `[1..32]`, formatted in Settings as comma-separated IDs or ranges (e.g., `1-4, 7, 10`). Device IDs are emitted as `inv-{unitId}`.
- **Read-only enforcement**: `RegisterBlock` throws `IllegalArgumentException` for any function code other than `3` (FC03 Holding) or `4` (FC04 Input). `ModbusTcpClient` contains zero write calls.
- **Missing readings & failures**: Every device poll writes a Room row. If a read times out or fails, `quality` is `"missing"` and `values` is `{}` — stale readings are never repeated.
- **TLS verification**: `MqttPublisher` calls `.sslWithDefaultConfig()`, trusting Android's system CA store (works out-of-the-box with Let's Encrypt / EMQX Cloud / HiveMQ Cloud). For self-signed lab brokers, install your CA certificate in Android User Credentials or attach a custom `TrustManagerFactory` via `.sslConfig()`.
- **Android 14/15 `connectedDevice` FGS**: `AndroidManifest.xml` declares `CHANGE_NETWORK_STATE` and `CHANGE_WIFI_STATE` alongside `FOREGROUND_SERVICE_CONNECTED_DEVICE` to satisfy API 34+ prerequisites without requiring Bluetooth permissions. `BootReceiver` gracefully catches `ForegroundServiceStartNotAllowedException` if an OEM restricts background launch.
- **Battery optimization**: For 24/7 unattended operation on an Android tablet/phone gateway, disable battery optimization for **Solar Gateway** in Android Settings → Apps → Solar Gateway → Battery → Unrestricted.
- **Password storage**: The MQTT password is stored in `EncryptedSharedPreferences` backed by an Android Keystore `AES256_GCM` master key. `android:allowBackup="false"` prevents cloud backup of encrypted prefs or SQLite DB.

## Android Studio Setup

1. Open `/android-solar-gateway/` in **Android Studio Ladybug (2024.2+)** or newer with **JDK 17**.
2. Let Gradle sync download dependencies from `gradle/libs.versions.toml` (AGP 8.7.3, Kotlin 2.0.21, Room 2.6.1, j2mod 3.2.1, HiveMQ 1.3.3).
3. Run the decoder unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```
4. Build and install onto a physical device or emulator (`minSdk 26`, `targetSdk 35`):
   ```bash
   ./gradlew installDebug
   ```

## Option B: Build APK in the Cloud (Zero Local Android Studio Sync)

If local Gradle Sync times out or you don't want to install Android Studio, this project includes `.github/workflows/build-apk.yml` inside the downloaded ZIP (source file: `android-solar-gateway/build-apk-workflow.yml`).

1. Upload the contents of `android-solar-gateway/` to a GitHub repository.
2. Open the **Actions** tab → **Build Android APK** → **Run workflow**.
3. Wait ~3 minutes, then download the **`solar-gateway-debug-apk`** artifact containing `app-debug.apk`.

## Running the Local Test Stack & Web Dashboard

Install Python dependencies (Python 3.10+):
```bash
pip install -r tools/requirements.txt
```

**One-command start** (launches Modbus simulator on `5020`, live web dashboard on `http://localhost:8000`, and MQTT ACK server when `MQTT_HOST` is set):
- macOS / Linux: `MQTT_HOST=... MQTT_USER=... MQTT_PASSWORD=... bash tools/start_all.sh`
- Windows: run `tools\start_all.bat` after setting `MQTT_HOST`, `MQTT_USER`, `MQTT_PASSWORD`

Or start each script individually:

1. **Start the Modbus TCP simulator** (use port 5020 if running without root; pass `--fail-unit 2` to verify fault isolation):
   ```bash
   python tools/modbus_simulator.py --port 5020 --units 1 2 3 --fail-unit 2
   ```
2. **Start a local MQTT broker** (e.g. Mosquitto on port 8883 with TLS, or port 1883 with `--no-tls` only for isolated LAN testing).
3. **Start the ingest & ACK server**:
   ```bash
   export MQTT_PASSWORD="your-broker-password"
   python tools/mqtt_ack_server.py --host broker.example.com --port 8883 --username server-user --db solar_ingest.db
   ```
   Optional: add `--drop-ack-rate 0.3` to confirm the Android app keeps rows unsent until a real ACK arrives and retries safely without duplicating rows in SQLite.
4. **Configure the Android app** on the **Settings** tab:
   - Gateway IP: your host LAN IP (or `10.0.2.2` from the Android Emulator), Port: `5020`
   - Unit IDs: `1-3`
   - Broker Host / Port / Username / Password / Site ID
   - Tap **Save Settings**, return to **Status**, and tap **Start**.

## MQTT Wire Format

Telemetry topic (`QoS 1`, TLS): `solar/{site_id}/{device_id}`
```json
{
  "site_id": "site-001",
  "device_id": "inv-1",
  "seq": 42,
  "boot_id": "boot-12-a1b2c3d4",
  "utc_time": "2026-12-28T19:12:16.402Z",
  "elapsed_ms": 8412904,
  "time_ok": true,
  "quality": "good",
  "values": {
    "ac_power_w": 4215.0,
    "dc_voltage_v": 642.8,
    "dc_current_a": 6.55,
    "grid_freq_hz": 50.01,
    "energy_total_kwh": 1425.73,
    "inverter_temp_c": 41.2
  },
  "schema": 1
}
```

Acknowledgement topic (`QoS 1`, TLS): `solar/{site_id}/ack`
```json
{
  "device_id": "inv-1",
  "seq": 42,
  "status": "ok"
}
```
