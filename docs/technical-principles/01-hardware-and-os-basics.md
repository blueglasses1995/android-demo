# 1. Androidのハードウェアとオペレーティングシステムの基礎

## 概要

このドキュメントでは、Androidアプリが動作する基盤となるハードウェアとオペレーティングシステムの技術的原理を詳しく解説します。

## 目次

1. [Androidデバイスのハードウェアアーキテクチャ](#androidデバイスのハードウェアアーキテクチャ)
2. [Androidオペレーティングシステムの階層構造](#androidオペレーティングシステムの階層構造)
3. [Linuxカーネル層](#linuxカーネル層)
4. [ハードウェア抽象化層(HAL)](#ハードウェア抽象化層hal)
5. [Android Runtime(ART)](#android-runtimeart)
6. [ネイティブライブラリ層](#ネイティブライブラリ層)
7. [アプリケーションフレームワーク層](#アプリケーションフレームワーク層)

---

## Androidデバイスのハードウェアアーキテクチャ

### 1. プロセッサ(SoC - System on Chip)

Androidデバイスは、通常SoC(System on Chip)を使用しています。これは複数の機能を1つのチップに統合したものです。

#### 主要コンポーネント:

- **CPU (Central Processing Unit)**: アプリケーションの実行を担当
  - ARMアーキテクチャが主流(ARM Cortex-A シリーズ)
  - マルチコア構成が一般的(4コア、8コア、10コア以上)
  - big.LITTLE構成: 高性能コアと省電力コアの組み合わせ

- **GPU (Graphics Processing Unit)**: グラフィックス処理専用
  - Adreno(Qualcomm)、Mali(ARM)、PowerVR(Imagination)など
  - OpenGL ES、Vulkan APIをサポート
  - UIレンダリング、ゲーム、3D描画を高速化

- **DSP (Digital Signal Processor)**:
  - 音声処理、画像処理、センサーデータ処理を効率的に実行
  - CPUの負荷を軽減

- **ISP (Image Signal Processor)**:
  - カメラからの画像データを処理
  - ノイズリダクション、顔認識、HDR処理など

- **NPU/AI Accelerator**:
  - 機械学習推論を高速化
  - TensorFlow Lite、ML Kitなどのフレームワークで活用

#### 代表的なSoCメーカー:
- Qualcomm Snapdragon
- Samsung Exynos
- MediaTek Dimensity
- Google Tensor

### 2. メモリ

#### RAM (Random Access Memory):
- **LPDDR4/LPDDR5**: 低消費電力型のメモリ
- 容量: 2GB〜16GB以上
- 役割:
  - 実行中のアプリケーションデータを保持
  - Dalvik/ARTヒープメモリとして使用
  - カーネルバッファキャッシュ

#### ストレージ:
- **eMMC/UFS**: 内蔵フラッシュストレージ
- 容量: 32GB〜1TB以上
- パーティション構成:
  - `/system`: システムファイル(読み取り専用)
  - `/data`: アプリデータ、ユーザーデータ
  - `/cache`: 一時ファイル
  - `/boot`: ブートローダー、カーネル
  - `/vendor`: ベンダー固有のバイナリ
  - `/sdcard`: ユーザーがアクセス可能なストレージ

### 3. ディスプレイ

- **パネル技術**: AMOLED、LCD(IPS)、OLED
- **解像度**: HD(720p)からQHD+(1440p)、4K
- **リフレッシュレート**: 60Hz、90Hz、120Hz、144Hz
- **タッチセンサー**:
  - 容量性タッチスクリーン
  - マルチタッチ対応(最大10点以上)
  - タッチイベントは `/dev/input/` デバイスを介してカーネルに送信

### 4. センサー

Android端末には多数のセンサーが搭載されています:

- **加速度センサー**: デバイスの傾きや動きを検出
- **ジャイロスコープ**: 回転速度を測定
- **磁気センサー**: コンパスとして機能
- **近接センサー**: 物体との距離を検出
- **光センサー**: 周囲の明るさを測定(自動輝度調整)
- **GPS**: 位置情報取得
- **指紋センサー**: 生体認証
- **気圧計**: 高度測定

これらのセンサーは、**Sensor HAL**を介してアプリケーションからアクセスされます。

### 5. 通信モジュール

- **モバイルネットワーク**: 4G LTE、5G
  - Baseband Processor(モデム)が通信を制御
  - RIL(Radio Interface Layer)を介してAndroid Frameworkと通信

- **Wi-Fi**: 802.11a/b/g/n/ac/ax
  - WPA_Supplicantデーモンが接続を管理

- **Bluetooth**: 4.0、5.0以降
  - Bluetooth Stack(BlueDroid/Fluoride)で制御

- **NFC**: Near Field Communication
  - 決済、データ転送、タグ読み取り

### 6. バッテリーとパワーマネジメント

- **リチウムイオン/リチウムポリマーバッテリー**
- **PMIC (Power Management IC)**: 電力供給を制御
- **Android Power Management**:
  - Doze Mode: アイドル時の消費電力削減
  - App Standby: 使用していないアプリの制限
  - Battery Optimization: バックグラウンド動作の最適化

---

## Androidオペレーティングシステムの階層構造

Androidは階層化されたアーキテクチャを持っており、以下の5つの主要層で構成されています:

```
┌─────────────────────────────────────┐
│     アプリケーション層               │
│  (System Apps / User Apps)          │
├─────────────────────────────────────┤
│  アプリケーションフレームワーク層     │
│  (Java API Framework)               │
├─────────────────────────────────────┤
│  Android Runtime (ART) / Libraries  │
├─────────────────────────────────────┤
│  ハードウェア抽象化層 (HAL)          │
├─────────────────────────────────────┤
│     Linuxカーネル                    │
└─────────────────────────────────────┘
```

---

## Linuxカーネル層

AndroidはLinuxカーネルをベースとしており、以下の機能を提供します:

### 1. プロセス管理

- **プロセススケジューラ**: CFS(Completely Fair Scheduler)
  - タイムスライスベースのスケジューリング
  - プロセスの優先度に基づいてCPU時間を割り当て
  - リアルタイムスケジューリングもサポート

### 2. メモリ管理

- **仮想メモリ**: 各プロセスに独立したアドレス空間を提供
- **Low Memory Killer (LMK)**:
  - メモリ不足時にバックグラウンドプロセスを終了
  - OOM(Out Of Memory)スコアに基づいて判断
- **Zram**: RAMを圧縮してスワップ領域として使用

### 3. ドライバー

Linuxカーネルには、以下のハードウェア用ドライバーが含まれます:

- **Binder Driver**: プロセス間通信(IPC)のための高速な機構
- **Ashmem (Anonymous Shared Memory)**: 共有メモリの管理
- **Logger**: システムログ管理(`logcat`)
- **Display Driver**: フレームバッファ、DRM/KMS
- **Input Driver**: タッチスクリーン、ボタン
- **Audio Driver**: ALSA(Advanced Linux Sound Architecture)
- **Camera Driver**: V4L2(Video for Linux 2)
- **Power Management**: Wakelocks、サスペンド/レジューム

### 4. ネットワークスタック

- **TCP/IP Stack**: IPv4、IPv6サポート
- **Netfilter/iptables**: ファイアウォール、NAT
- **Wireless Extensions/cfg80211**: Wi-Fi管理

### 5. セキュリティ

- **SELinux (Security-Enhanced Linux)**:
  - 強制アクセス制御(MAC)
  - 各プロセスに対してポリシーベースで権限を制御
  - Android 5.0以降で強制モード

- **Seccomp (Secure Computing Mode)**:
  - システムコールをフィルタリング

---

## ハードウェア抽象化層(HAL)

HALは、Androidフレームワークとデバイス固有のハードウェアドライバーの間に位置する抽象化層です。

### HALの役割:

1. **ハードウェアの違いを吸収**:
   - 異なるハードウェアベンダーのデバイスで同じAPIを提供
   - アプリ開発者はハードウェアの詳細を意識する必要がない

2. **モジュール化**:
   - 各ハードウェア機能ごとにHALモジュールが存在
   - 動的にロード可能

### 主要なHALモジュール:

- **Camera HAL**: カメラの制御
- **Audio HAL**: 音声入出力
- **Sensors HAL**: 各種センサーへのアクセス
- **Graphics HAL**: ディスプレイ、GPU制御
- **Bluetooth HAL**: Bluetooth通信
- **Wi-Fi HAL**: Wi-Fi接続管理
- **NFC HAL**: NFC通信

### HALインターフェース:

Android 8.0以降、**HIDL (HAL Interface Definition Language)** が導入されました:

- HALの標準化されたインターフェース定義
- バージョニングのサポート
- プロセス分離によるセキュリティ向上

---

## Android Runtime(ART)

### ARTとは:

ART(Android Runtime)は、Androidアプリの実行環境です。Android 5.0以降、Dalvikに代わってデフォルトのランタイムとなりました。

### ARTの主要機能:

#### 1. AOT (Ahead-Of-Time) コンパイル:

- **アプリインストール時にコンパイル**:
  - DEXバイトコードをネイティブコードに変換
  - 実行時のパフォーマンス向上
  - 起動時間の短縮

#### 2. JIT (Just-In-Time) コンパイル (Android 7.0以降):

- **AOTとJITのハイブリッド**:
  - 頻繁に実行されるコードをJITコンパイル
  - プロファイル情報を収集
  - アイドル時にプロファイルガイドAOTコンパイル

#### 3. ガベージコレクション(GC):

- **世代別GC**:
  - Young Generation、Old Generationに分けて管理
  - 効率的なメモリ回収

- **Concurrent GC**:
  - アプリの実行を止めずにGCを実行
  - 一時停止時間の短縮

#### 4. メモリ管理:

- **Heap Memory**:
  - オブジェクトが割り当てられる領域
  - アプリごとにヒープサイズの上限が設定される

- **Stack Memory**:
  - 関数呼び出し、ローカル変数

### ARTのアーキテクチャ:

```
┌────────────────────────────┐
│   Kotlin/Java Code         │
└────────────┬───────────────┘
             │ kotlinc/javac
             ▼
┌────────────────────────────┐
│   .class files             │
└────────────┬───────────────┘
             │ dx/d8
             ▼
┌────────────────────────────┐
│   .dex files (DEX bytecode)│
└────────────┬───────────────┘
             │ ART
             ▼
┌────────────────────────────┐
│   Native Machine Code      │
│   (ARM/x86/x64)            │
└────────────────────────────┘
```

---

## ネイティブライブラリ層

Androidには、C/C++で書かれた多数のネイティブライブラリが含まれています。

### 主要なネイティブライブラリ:

#### 1. **libc (Bionic)**:
- Android専用のCライブラリ
- glibcよりも軽量で高速
- BSD由来のコード

#### 2. **OpenGL ES**:
- 2D/3D グラフィックスのためのAPI
- バージョン: 1.0、2.0、3.0、3.1、3.2
- GPU上で実行

#### 3. **Vulkan**:
- 低レベルグラフィックスAPI
- OpenGLより細かい制御が可能
- オーバーヘッドが少ない

#### 4. **Media Framework**:
- **StageFright**: メディアプレイバック
- **MediaCodec**: ハードウェアアクセラレーテッドコーデック
- サポートフォーマット: H.264、H.265、VP8、VP9、AAC、MP3など

#### 5. **SQLite**:
- 組み込みデータベース
- ローカルデータストレージに使用

#### 6. **SSL (BoringSSL)**:
- 暗号化通信
- TLS/SSL実装

#### 7. **WebKit/Blink**:
- WebViewのレンダリングエンジン

---

## アプリケーションフレームワーク層

この層は、アプリ開発者が使用するJava/Kotlin APIを提供します。

### 主要なシステムサービス:

#### 1. **Activity Manager**:
- アクティビティのライフサイクル管理
- タスク管理、バックスタック

#### 2. **Package Manager**:
- インストールされているアプリの情報管理
- APKのインストール、アンインストール

#### 3. **Window Manager**:
- ウィンドウの配置、描画順序の管理
- 画面の回転

#### 4. **Content Providers**:
- アプリ間でのデータ共有

#### 5. **View System**:
- UI構築のための基盤
- View、ViewGroup

#### 6. **Resource Manager**:
- アプリのリソース(画像、文字列、レイアウト)管理
- 多言語、画面サイズ対応

#### 7. **Location Manager**:
- GPS、ネットワーク位置情報

#### 8. **Notification Manager**:
- 通知の表示、管理

### システムサービスへのアクセス:

```kotlin
// 例: LocationManagerの取得
val locationManager = getSystemService(Context.LOCATION_SERVICE) as LocationManager
```

これらのサービスは、**System Server**プロセス内で動作し、**Binder IPC**を介してアプリと通信します。

---

## まとめ

Androidは、Linuxカーネルをベースに、HAL、ART、ネイティブライブラリ、アプリケーションフレームワークという階層化されたアーキテクチャを持っています。

この設計により:
- ハードウェアの多様性に対応
- セキュリティとパフォーマンスのバランス
- 開発者にとって使いやすいAPIの提供

が実現されています。

次のドキュメントでは、**プロセス・スレッド管理とメモリ管理**について詳しく解説します。
