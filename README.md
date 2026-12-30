# ZMR Zecnero Mobile Miner Android APK

Android APK compatibility guide for the Zecnero mobile mining application.

## About ZMR

Zecnero (ZMR) is a fair-launch, CPU-mined privacy proof-of-work coin. Its mainnet launched on **December 12, 2026 at 16:00 UTC**; the testnet had been live since September 24, 2026.

- **Technology:** Zecnero is a fork of Zcash's Rust node Zebra and uses Zcash shielded addresses and zero-knowledge proofs. Payments are Orchard-only; mining rewards are the main transparent exception and must be shielded before they can be spent.
- **Mining algorithm:** RandomX v2 with Zecnero's own salt, `rx/zecnero2`. It is designed for ordinary CPUs, so a supported phone CPU can mine without an ASIC or GPU.
- **Supply:** The target cap is about 21 million ZMR. The protocol's final issuance is `20,999,993.5652 ZMR` after 30 halvings.
- **Early issuance:** Shortly after launch, only about 17,000 ZMR had been issued. At block `2,840`, total block subsidy was approximately `17,750 ZMR`, including the 3% founder stream; the miner share before pool fees was approximately `17,218 ZMR`.
- **Mining estimate:** An early-network estimate is about **0.2 ZMR per day per 1 kH/s**, before pool fees and difficulty changes. Actual earnings vary with network hashrate, difficulty, pool fees, uptime, and hardware efficiency.

## Download

The APK is available for direct download:

- **Download APK:** [ZecneroMiner.apk](https://github.com/mndgdd/ZecneroMiner/releases/latest/download/ZecneroMiner.apk)
- **Release page:** [Latest Release](https://github.com/mndgdd/ZecneroMiner/releases/latest)

## Supported Languages

The miner interface includes:

English, Español, Français, Deutsch, Português, Русский, 简体中文, 繁體中文, 日本語, 한국어, العربية, हिन्दी, Türkçe, Tiếng Việt, Bahasa Indonesia, Italiano, Nederlands, Polski, ไทย.

## Wallet Setup

### 1. Create a wallet address

Before starting mining, create a Zecnero wallet and copy its receiving address.

Web wallet: [https://wallet.zecnero.org/](https://wallet.zecnero.org/)

The mining payout address is the long `nu1...` string shown on the **Receive** page.

1. Open the **Zecnero Wallet** app.
2. Confirm that the selected network is **Mainnet**.
3. Tap **Create wallet** to generate a new wallet address.
4. If you already have a wallet, tap **Import wallet** and restore it with your recovery phrase.
5. Back up the 24-word recovery phrase offline. The safest way is to handwrite all 24 English words on paper or in a notebook and keep it somewhere safe. If you keep it as a text file, do not store it in plain text: create a `.txt` file, write all 24 English words into it, compress it into an encrypted ZIP with a strong password, and only then upload the encrypted archive to cloud drives. To avoid forgetting the password, use a long, unique password that you can remember. After creating the encrypted ZIP, test it by entering the password several times and reopening the archive to confirm the password works and the file is not corrupted. To avoid forgetting the recovery phrase, keep the encrypted ZIP backup on different cloud drives or other storage locations. Never share the phrase or upload an unencrypted file.
6. Wait for the wallet to finish initial setup.

![Zecnero Wallet create wallet screen](docs/images/create-wallet.png)

### 2. Open the Receive page

After the wallet is created, open the receive page to obtain the deposit address.

1. On the wallet home screen, tap **Receive**.
2. Use **Receive** to obtain the deposit address. Do not use **Send** for the mining reward address.

![Zecnero Wallet Receive button](docs/images/receive-address.png)

### 3. Copy your wallet address

On the Receive page, copy the full ZMR address below the QR code. If the app shows a copy button, tap it; otherwise, long-press the address text and select **Copy**.

1. Confirm that the copied address matches the address shown on the screen.
2. Paste it into the miner's wallet address or reward address setting.
3. Verify the address again before starting mining.

![Copy the ZMR wallet address](docs/images/copy-wallet-address.png)

### 4. Paste the address and confirm mining is running

1. Open the **Zecnero Miner** app.
2. Paste the copied `nu1...` wallet address into the **Wallet address** field.
3. Tap **Save & apply**.
4. If the hashrate, CPU usage, thread count, uptime, and mining log begin updating, the miner is running.
5. Use **Pause** to stop mining temporarily or **Restart** to restart the mining process.

If an `H/s` hashrate value is displayed and updating, the miner is running.

Screen-off mining is supported: the app keeps running in the background with a foreground service and wake lock. If your phone manufacturer aggressively kills background apps, keep the screen on or add Zecnero Miner to the battery-optimization and auto-start whitelist. To keep the screen on, open **Settings > Lock screen > Auto lock** (or **Settings > Display > Screen timeout**) and select **Never**.

After opening the APK, the miner can continue running when the app is minimized, so other apps can be used while mining.

Opening other apps will slow the miner down and reduce the displayed H/s, because every running app shares the same CPU. This is normal behavior. If the hashrate drops after opening another app, close that app and return to the miner to restore the hashrate. The hashrate is most stable when the miner is the only app actively running.

**Screen off and background running.** The miner keeps mining with the screen off while the app stays in the background. A foreground service and a wake lock keep the process and the temperature monitor alive, so you do not need to keep the screen on.

**Automatic thermal protection.** Mining pauses automatically when the CPU reaches 70°C or the battery reaches 46°C. It resumes automatically once the CPU cools to 60°C or below and the battery to 38°C or below. The pause and resume cycle runs on its own, without opening the app.
![Zecnero Miner running with wallet address](docs/images/mining-running.jpg)

### Payout

Mining rewards are paid automatically once the accumulated balance reaches the selected pool threshold: **0.01 ZMR** on Suprnova (the default pool) or **0.5 ZMR** on the official pool. No manual withdrawal is required; the reward is sent directly to the mining address you filled in (your wallet address).

## Compatibility Criteria

A device can install and run the APK only when all of the following technical requirements are met:

- **64-bit ARM processor (`arm64-v8a`)**
- **Android 8.0 or later (`minSdkVersion 26`)**
- **Recommended RAM:** 6 GB or more

The manufacturer or brand does not determine compatibility. If the device meets the CPU architecture, Android version, and memory recommendation, the application should run regardless of the phone brand.

## Supported Devices

The APK is intended for:

- 64-bit ARM Android phones released after approximately 2018
- Android 8.0 through Android 15
- Devices with at least 6 GB of RAM recommended
- Examples include the Redmi Note 11 5G and phones using Dimensity or Snapdragon processors

## Unsupported Devices

### 32-bit ARM phones

Devices using the older `armeabi-v7a` architecture cannot install the APK. Installation may fail with:

```text
INSTALL_FAILED_NO_MATCHING_ABIS
```

### x86 / x86_64 emulators and some tablets

The compiled application contains ARM binaries. It cannot run on x86 or x86_64 Android emulators, and some x86-based tablets are also unsupported.

### Android 7 or earlier

Android 7 and below are not supported because the APK requires API level 26 or higher. Installation will be blocked by the system.

## Phone Brands

The following phone brands are expected to be compatible when the technical criteria above are satisfied.

- Xiaomi / Redmi / POCO, including Dimensity 810 and Snapdragon 6-series devices
- OPPO / OnePlus / realme, including ColorOS devices
- vivo / iQOO, including OriginOS devices
- Huawei / Honor: limited to HarmonyOS 4.x or earlier devices that still support APK installation
- Meizu (Flyme)
- ZTE / nubia / RedMagic
- Lenovo
- ASUS ROG
- Transsion Tecno / Infinix / itel, which commonly use arm64 processors in Africa, Southeast Asia, and other markets
- Samsung Galaxy A / M / S series
- Google Pixel
- Motorola
- Sony Xperia
- Nokia / HMD
- Nothing
- Fairphone
- TCL / Alcatel

## Important Notes

- The brand list is informational only. CPU architecture, Android version, available RAM, and vendor-specific installation restrictions remain the decisive factors.
- Some manufacturers may restrict sideloaded APK installation or require additional permission settings.
- Rewards are paid automatically once the accumulated balance reaches the selected pool threshold (**0.01 ZMR** on Suprnova, the default, or **0.5 ZMR** on the official pool); no manual withdrawal is needed.
- Back up the 24-word recovery phrase offline, preferably by hand on paper or in a notebook. If stored as a file, write the 24 words into a `.txt`, encrypt it in a password-protected ZIP before uploading to cloud drives, use a long memorable password to avoid forgetting it, test opening the ZIP with the password multiple times, and keep the encrypted ZIP on different cloud drives or other storage locations to avoid forgetting the recovery phrase. Never share the phrase or upload an unencrypted file.
- A lower H/s after opening other apps is normal because they share the CPU; close the other app and return to the miner to restore the hashrate.
