# Step 1: 開発環境のセットアップ

## 目標

Android アプリ開発に必要な環境を構築し、最初のプロジェクトを作成できる状態にする。

## 所要時間

1〜2時間

---

## 1. Android Studioのインストール

### 1.1 ダウンロード

1. [Android Studio公式サイト](https://developer.android.com/studio)にアクセス
2. 使用しているOSに合わせてダウンロード
   - Windows: `.exe`インストーラー
   - macOS: `.dmg`イメージ
   - Linux: `.tar.gz`アーカイブ

### 1.2 インストール手順

#### Windows:

1. ダウンロードした`.exe`ファイルを実行
2. インストールウィザードに従う
3. インストール先: デフォルト(`C:\Program Files\Android\Android Studio`)推奨
4. Android Virtual Device(AVD)を含めてインストール

#### macOS:

1. ダウンロードした`.dmg`ファイルをマウント
2. `Android Studio.app`を`Applications`フォルダにドラッグ
3. アプリケーションフォルダから起動

#### Linux(Ubuntu):

```bash
# ダウンロードしたファイルを展開
sudo tar -xvzf android-studio-*.tar.gz -C /opt/

# シンボリックリンクを作成
sudo ln -s /opt/android-studio/bin/studio.sh /usr/local/bin/android-studio

# 起動
android-studio
```

### 1.3 初回セットアップ

1. Android Studioを起動
2. セットアップウィザードが開始
3. "Standard"インストールを選択
4. UI テーマを選択(Darcula または Light)
5. SDK コンポーネントのダウンロード開始(5〜10分)

---

## 2. Android SDKの設定

### 2.1 SDK Managerを開く

1. Android Studio → Tools → SDK Manager
2. または、Welcome画面 → Configure → SDK Manager

### 2.2 SDKプラットフォームのインストール

**SDK Platforms**タブ:

- ✅ Android 14.0 (API 34) - 最新版
- ✅ Android 13.0 (API 33)
- ✅ Android 12.0 (API 31)
- ✅ Android 11.0 (API 30)
- ✅ Android 8.0 (API 26) - 最小サポートバージョン推奨

### 2.3 SDK Toolsのインストール

**SDK Tools**タブ:

- ✅ Android SDK Build-Tools (最新版)
- ✅ Android SDK Command-line Tools
- ✅ Android SDK Platform-Tools
- ✅ Android Emulator
- ✅ Intel x86 Emulator Accelerator (HAXM installer) - Windows/macOS
- ✅ Google Play services

"Apply"をクリックしてインストール開始。

### 2.4 環境変数の設定(オプション)

コマンドラインでAndroid SDKツールを使用する場合:

#### Windows:

```powershell
# システム環境変数に追加
ANDROID_HOME=C:\Users\<username>\AppData\Local\Android\Sdk
```

Pathに追加:
```
%ANDROID_HOME%\platform-tools
%ANDROID_HOME%\tools
```

#### macOS/Linux:

`~/.bashrc` または `~/.zshrc` に追加:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk  # macOS
# export ANDROID_HOME=$HOME/Android/Sdk        # Linux

export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools
```

```bash
source ~/.bashrc  # または ~/.zshrc
```

確認:

```bash
adb version
```

---

## 3. エミュレータのセットアップ

### 3.1 AVD Managerを開く

1. Android Studio → Tools → Device Manager
2. または、Welcome画面 → More Actions → Virtual Device Manager

### 3.2 仮想デバイスの作成

1. "Create Device"をクリック
2. デバイスを選択:
   - 推奨: **Pixel 6 Pro** (6.7インチ、1440x3120)
   - または **Medium Phone** (標準的なサイズ)
3. "Next"をクリック
4. システムイメージを選択:
   - **Release Name**: UpsideDownCake (API 34)
   - **Target**: Android 14.0(Google Play)
   - ダウンロードが必要な場合は、"Download"をクリック
5. "Next"をクリック
6. AVD名を設定(例: "Pixel_6_Pro_API_34")
7. 詳細設定(Advanced Settings):
   - **Graphics**: Hardware - GLES 2.0(推奨)
   - **Device Frame**: 有効化(外観確認用)
8. "Finish"をクリック

### 3.3 エミュレータの起動

1. Device Managerから作成したAVDの▶ボタンをクリック
2. エミュレータが起動(初回は数分かかる)
3. ホーム画面が表示されれば成功

### 3.4 ハードウェアアクセラレーションの確認

#### Windows/macOS:

Intel HAXM が正常にインストールされているか確認:

```bash
# macOS
kextstat | grep intel

# Windows
sc query intelhaxm
```

問題がある場合は、SDK Manager → SDK Tools → Intel x86 Emulator Accelerator から再インストール。

#### Linux:

KVMを有効化:

```bash
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils

# ユーザーをkvmグループに追加
sudo adduser $USER kvm

# 再ログイン後、確認
kvm-ok
```

---

## 4. 実機デバッグの準備

### 4.1 Androidデバイスでの設定

1. 設定 → デバイス情報 → ビルド番号を7回タップ
2. "開発者向けオプション"が表示される
3. 開発者向けオプション → USBデバッグを有効化

### 4.2 デバイスの接続

#### USBで接続:

1. デバイスをUSBケーブルでPCに接続
2. "USBデバッグを許可しますか?"ダイアログで"許可"
3. Android Studioで接続を確認:

```bash
adb devices
```

出力例:

```
List of devices attached
ABC12345678     device
```

#### ワイヤレスデバッグ(Android 11以降):

1. 開発者向けオプション → ワイヤレスデバッグを有効化
2. "ペア設定コードによるデバイスのペア設定"を選択
3. ペア設定コードを確認
4. Android Studioで:

```bash
adb pair <IP_ADDRESS>:<PORT>
# ペア設定コードを入力

adb connect <IP_ADDRESS>:<PORT>
```

---

## 5. 最初のプロジェクトを作成

### 5.1 新規プロジェクトの作成

1. Android Studio → File → New → New Project
2. テンプレートを選択: **Empty Activity**
3. "Next"をクリック
4. プロジェクトの設定:
   - **Name**: HelloAndroid
   - **Package name**: com.example.helloandroid
   - **Save location**: 任意の場所
   - **Language**: Kotlin
   - **Minimum SDK**: API 26 (Android 8.0)
   - **Build configuration language**: Kotlin DSL (build.gradle.kts)
5. "Finish"をクリック
6. Gradleビルドが開始(初回は5〜10分)

### 5.2 プロジェクト構造の確認

```
HelloAndroid/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/helloandroid/
│   │   │   │   └── MainActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   └── themes.xml
│   │   │   │   └── mipmap/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   └── build.gradle.kts
├── gradle/
├── build.gradle.kts
└── settings.gradle.kts
```

### 5.3 アプリの実行

1. ツールバーのデバイス選択ドロップダウンでエミュレータまたは実機を選択
2. "Run"ボタン(緑の▶)をクリック
3. ビルドが完了し、アプリが起動
4. "Hello Android!"が表示されれば成功

---

## 6. トラブルシューティング

### 6.1 Gradleビルドが失敗する

#### エラー: "Gradle sync failed"

**解決策**:
- File → Invalidate Caches / Restart → Invalidate and Restart
- インターネット接続を確認(Gradleは初回に依存関係をダウンロード)

#### エラー: "SDK location not found"

**解決策**:
- `local.properties`ファイルにSDKパスを設定:

```properties
sdk.dir=/Users/<username>/Library/Android/sdk  # macOS
# sdk.dir=C\:\\Users\\<username>\\AppData\\Local\\Android\\Sdk  # Windows
```

### 6.2 エミュレータが起動しない

#### エラー: "HAXM is not installed"

**解決策**:
- SDK Manager → SDK Tools → Intel x86 Emulator Accelerator をインストール

#### エラー: "/dev/kvm permission denied" (Linux)

**解決策**:

```bash
sudo adduser $USER kvm
sudo chown $USER /dev/kvm
```

### 6.3 実機が認識されない

#### Windows:

- デバイスドライバーのインストール:
  - デバイスマネージャーで"?"マークのデバイスを右クリック
  - "ドライバーの更新" → "コンピューターを参照してドライバーを検索"
  - `%ANDROID_HOME%\extras\google\usb_driver` を指定

#### macOS:

- 別のUSBケーブルを試す(データ転送対応のもの)

---

## 7. 便利なツールとプラグイン

### 7.1 推奨プラグイン

Android Studio → Settings/Preferences → Plugins:

- **Kotlin** (デフォルトでインストール済み)
- **.ignore**: .gitignoreファイルのサポート
- **Rainbow Brackets**: 括弧の色分け
- **Key Promoter X**: ショートカットキーの学習支援

### 7.2 adb コマンドの基礎

```bash
# デバイス一覧
adb devices

# アプリのインストール
adb install app-debug.apk

# ログの表示
adb logcat

# シェルに接続
adb shell

# ファイルの転送
adb push local.txt /sdcard/
adb pull /sdcard/remote.txt ./

# スクリーンショット
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png
```

---

## 次のステップ

環境構築が完了しました!次は、[Step 2: 最初のAndroidアプリを作成](./02-create-first-app.md)に進んで、実際にアプリを開発していきましょう。
