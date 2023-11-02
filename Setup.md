本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

### 建立翻譯設定檔

原始專案中已有多語系架構，因此可延用其架構在 Weblate 翻譯平台上建立翻譯元件與新增正體中文的翻譯語言。

* 檔案格式：`JSON 巢狀結構檔`
* 語言篩選：`^(en|zh_Hant)$`
* 檔案遮罩：`assets/locales/*.json`
* 單語言的基底語言檔：`assets/locales/en.json`

在官方原始專案中除了 en 語系外還包含 nl 語系，但因為我們只需要著重在正體中文的翻譯，因此在「語言篩選」部分只選擇 en, zh-hant。

## Irmamobile

此專案的應用程式部分是使用 Flutter 框架來建立，因此可以編譯成 ios 與 android 版本發佈。

使用 ubuntu 22.04 建立環境，並安裝相關的套件

```bash
apt-get update
apt-get install bash curl file git unzip xz-utils zip curl clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev
```

下載 Flutter SDK

```bash
cd /srv
curl -O https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.3.10-stable.tar.xz
```

解開壓縮檔

```bash
tar -xvf flutter_linux_3.3.10-stable.tar.xz
```

設定環境路徑

```bash
echo 'export PATH="$PATH:/srv/flutter/bin"' >> ~/.bashrc
source ~/.bashrc
git config --global --add safe.directory /srv/flutter
```

預先建立 Flutter 快取與工具

```bash
flutter precache
```

下載專案

```bash
git clone --recursive https://github.com/privacybydesign/irmamobile.git
```

下載 Java 11

```bash
apt-get install openjdk-11-jdk
```

Android SDK tools

```
連線到 https://developer.android.com/studio 選擇相對應的開發環境下載。
```

安裝完 Android SDK 後，再安裝所需的 SDK 版本。

開啟 Android Studio -> Settings -> Appearance & Behavior -> System Settings -> Android SDK
1. SDK Platform: Android Tiramisu (Tiramisu)、Android 12L (Sv2)。
2. SDK Tools: Android SDK Build-Tools、NDK (side by side)、Android SDK Command-line Tools (latest)、CMake、Android Emulator、Android SDK Platform-Tools、Intel x86 Emulator Accelerator (HAXM installer)

安裝 Golang

```
連線到 https://go.dev/doc/install 選擇相對應的開發環境下載。
```

安裝 gomobile

```bash
go install golang.org/x/mobile/cmd/gomobile@latest
gomobile init
```

建立 irmagobridge

```bash
./bind_go.sh
```

開啟 xcode 修改專案名稱，因為要建立測試用，無法與現有的專案名稱相同。

```
open ./ios/Runner.xcworkspace/
```

取得專案所需的 flutter 套件

```
flutter pub get
```

修正原專案部分原始碼，因為新版的套件已改用其他方式表示。

```
在 lib/src/screens/wallet/widgets/wallet.dart
將 overflow: Overflow.visible 取代為 clipBehavior: Clip.none。
```

新增正體中文語系設定檔

- Runner -> Project Runner -> Info / Localizations -> Add `Chinese, Traditional`.

開啟模擬 ios 環境

```
open -a Simulator
```

編譯與建立 IRMA Apps

```
flutter run
```