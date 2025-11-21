# 8. アプリインストールとKotlinランタイム

## 概要

このドキュメントでは、Androidアプリのインストールプロセス、APKの内部構造、Kotlinランタイムの動作原理を詳しく解説します。

## 目次

1. [APKの内部構造](#apkの内部構造)
2. [アプリインストールのプロセス](#アプリインストールのプロセス)
3. [Kotlinランタイム](#kotlinランタイム)
4. [ビルドプロセス](#ビルドプロセス)
5. [Proguard/R8による最適化](#proguardr8による最適化)

---

## APKの内部構造

### 1. APKファイルの中身

APK(Android Package Kit)は、ZIP形式のアーカイブです:

```
my-app.apk
├── AndroidManifest.xml (バイナリXML)
├── META-INF/
│   ├── MANIFEST.MF         # APKの各ファイルのSHA-256ハッシュ
│   ├── CERT.SF             # MANIFEST.MFの署名
│   └── CERT.RSA            # 公開鍵証明書
├── classes.dex             # Dalvikバイトコード(メインコード)
├── classes2.dex            # 追加のDEXファイル(MultiDex)
├── classes3.dex
├── res/                    # リソース(バイナリ化)
│   ├── layout/
│   ├── drawable-xxxhdpi/
│   └── values/
├── resources.arsc          # リソーステーブル(コンパイル済み)
├── lib/                    # ネイティブライブラリ
│   ├── armeabi-v7a/
│   ├── arm64-v8a/
│   ├── x86/
│   └── x86_64/
└── assets/                 # 生のアセット
```

### 2. AndroidManifest.xml

アプリのメタ情報を含むファイル:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myapp"
    android:versionCode="42"
    android:versionName="2.1.0">

    <!-- パーミッション -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />

    <!-- 最小・ターゲットSDK -->
    <uses-sdk
        android:minSdkVersion="21"
        android:targetSdkVersion="34" />

    <application
        android:name=".MyApplication"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">

        <!-- メインActivity -->
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Service -->
        <service android:name=".MyService" />

        <!-- BroadcastReceiver -->
        <receiver android:name=".MyReceiver" />

        <!-- ContentProvider -->
        <provider
            android:name=".MyProvider"
            android:authorities="com.example.myapp.provider"
            android:exported="false" />
    </application>
</manifest>
```

### 3. DEXファイル

Dalvik Executable(DEX)形式のバイトコード:

- Javaバイトコード(.class)よりコンパクト
- レジスタベースの命令セット(JVMはスタックベース)
- 1つのDEXファイルには最大65,536メソッド(MultiDexで解決)

```
Java/Kotlin Source (.kt, .java)
        ↓ kotlinc/javac
    .class files (JVM bytecode)
        ↓ dx/d8
    .dex files (Dalvik bytecode)
        ↓ dexopt/dex2oat
    .odex/.oat files (Optimized/Compiled native code)
```

### 4. リソース

#### resources.arsc:
- リソースID → リソース値のマッピング
- 多言語対応、画面密度ごとの値

#### res/:
- XMLリソースはバイナリ化される(AAPT/AAPT2)
- 画像、レイアウト、文字列など

### 5. ネイティブライブラリ

C/C++で書かれた共有ライブラリ(.so):

- CPU アーキテクチャごとに異なる
- armeabi-v7a, arm64-v8a, x86, x86_64
- JNI(Java Native Interface)経由で呼び出し

---

## アプリインストールのプロセス

### 1. インストールフロー

```
1. APKのダウンロード
   (Google Play Store / adb / ブラウザ)
         ↓
2. Package Managerに渡される
         ↓
3. APKの検証
   - 署名の確認
   - パーミッションのチェック
   - マニフェストの解析
         ↓
4. インストール先の決定
   - /data/app/<package-name>/
         ↓
5. APKのコピー
         ↓
6. DEXファイルの最適化
   - dex2oat: DEX → OAT(native code)
   - /data/dalvik-cache/ または /data/app/<package-name>/oat/
         ↓
7. アプリデータディレクトリの作成
   - /data/data/<package-name>/
   - UID/GIDの割り当て
         ↓
8. パッケージマネージャーのデータベースに登録
   - /data/system/packages.xml
         ↓
9. ランチャーにアイコン表示
```

### 2. パッケージマネージャーの役割

PackageManagerServiceは、以下を管理します:

- インストールされているアプリの情報
- パーミッション
- コンポーネント(Activity, Service, etc.)
- インテントフィルター

```kotlin
// PackageManagerの使用例
val packageManager = context.packageManager

// インストールされているアプリの一覧
val installedApps = packageManager.getInstalledApplications(PackageManager.GET_META_DATA)

// アプリ情報の取得
val packageInfo = packageManager.getPackageInfo("com.example.app", 0)
val versionCode = packageInfo.versionCode
val versionName = packageInfo.versionName

// パーミッションの確認
val permission = packageManager.checkPermission(
    android.Manifest.permission.CAMERA,
    "com.example.app"
)

if (permission == PackageManager.PERMISSION_GRANTED) {
    // 許可されている
}
```

### 3. アプリのディレクトリ構造

インストール後のディレクトリ:

```
/data/app/com.example.myapp-<random>/
├── base.apk              # オリジナルのAPK
├── lib/                  # ネイティブライブラリ
│   └── arm64/
│       └── libexample.so
└── oat/                  # 最適化されたコード
    └── arm64/
        └── base.odex     # or base.vdex + base.art

/data/data/com.example.myapp/
├── cache/                # キャッシュディレクトリ
├── code_cache/
├── databases/            # SQLiteデータベース
├── files/                # アプリのファイル
├── shared_prefs/         # SharedPreferences
└── app_<name>/
```

### 4. dex2oat (DEX to OAT Compilation)

Android 5.0以降、ARTはAOT(Ahead-Of-Time)コンパイルを行います:

- **インストール時**: DEX → OAT(ネイティブコード)に変換
- **起動高速化**: 実行時のコンパイル不要
- **ディスク使用量**: OATファイルはDEXより大きい

```bash
# dex2oatコマンド(例)
dex2oat \
  --dex-file=/data/app/com.example.myapp/base.apk \
  --oat-file=/data/app/com.example.myapp/oat/arm64/base.odex \
  --instruction-set=arm64 \
  --compiler-filter=speed
```

Compiler Filters:
- **verify**: 検証のみ
- **quicken**: 軽量な最適化
- **speed**: フル最適化(デフォルト)
- **speed-profile**: プロファイルガイド最適化(Android 7以降)

### 5. アプリのアンインストール

```
1. PackageManager.deletePackage()
         ↓
2. アプリプロセスの終了
         ↓
3. /data/app/<package-name>/ の削除
         ↓
4. /data/data/<package-name>/ の削除
         ↓
5. packages.xmlから削除
         ↓
6. ランチャーから削除
```

---

## Kotlinランタイム

### 1. Kotlinのコンパイル

```
Kotlin Source (.kt)
        ↓ kotlinc
    JVM Bytecode (.class)
        ↓ dx/d8
    DEX Bytecode (.dex)
        ↓ ART
    Native Code
```

Kotlinは、JVMバイトコードにコンパイルされるため、Javaと同じランタイム(ART)で動作します。

### 2. Kotlin標準ライブラリ

```kotlin
dependencies {
    implementation("org.jetbrains.kotlin:kotlin-stdlib:1.9.22")
}
```

Kotlin標準ライブラリには、以下が含まれます:

- **kotlin-stdlib**: コア機能(コレクション、範囲、高階関数など)
- **kotlin-stdlib-common**: マルチプラットフォーム共通
- **kotlin-stdlib-jdk7/jdk8**: Java 7/8向けの拡張

### 3. Kotlinの主要機能のコンパイル

#### null安全性:

```kotlin
// Kotlinコード
val name: String? = null
val length = name?.length ?: 0

// コンパイル後(概念的なJavaコード)
String name = null;
int length = (name != null) ? name.length() : 0;
```

#### データクラス:

```kotlin
data class User(val id: Int, val name: String)

// コンパイル後
// equals(), hashCode(), toString(), copy() が自動生成される
```

#### コルーチン:

```kotlin
suspend fun fetchData(): String {
    delay(1000)
    return "data"
}

// コンパイル後
// Continuationオブジェクトに変換される
// ステートマシンとして実装
```

コルーチンは、**kotlinx.coroutines**ライブラリで提供されます:

```kotlin
dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

### 4. Inline関数

```kotlin
inline fun <T> measureTime(block: () -> T): T {
    val start = System.currentTimeMillis()
    val result = block()
    println("Time: ${System.currentTimeMillis() - start}ms")
    return result
}

// 使用
val result = measureTime {
    heavyComputation()
}

// コンパイル後(インライン展開)
val start = System.currentTimeMillis()
val result = heavyComputation()
println("Time: ${System.currentTimeMillis() - start}ms")
```

inline関数は、関数呼び出しのオーバーヘッドを削減します。

### 5. 拡張関数

```kotlin
fun String.isPalindrome(): Boolean {
    return this == this.reversed()
}

// 使用
"racecar".isPalindrome()  // true

// コンパイル後(静的メソッドに変換)
public static boolean isPalindrome(String $this) {
    return $this.equals(new StringBuilder($this).reverse().toString());
}

// 呼び出し
StringExtensionsKt.isPalindrome("racecar");
```

---

## ビルドプロセス

### 1. Android Gradleビルドフロー

```
1. リソースのコンパイル (AAPT2)
   - res/ → compiled resources
   - R.java の生成

2. Kotlin/Javaのコンパイル
   - .kt/.java → .class

3. DEXファイルの生成 (D8/R8)
   - .class → .dex
   - MultiDex の処理

4. APKのパッケージング
   - DEX + resources + assets + libs → APK

5. APKの署名
   - debug.keystore or release keystore

6. APKの最適化 (zipalign)
   - メモリマッピングの最適化
```

### 2. build.gradleの構成

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.myapp"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.myapp"
        minSdk = 21
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        vectorDrawables {
            useSupportLibrary = true
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
        debug {
            isDebuggable = true
            applicationIdSuffix = ".debug"
        }
    }

    buildFeatures {
        viewBinding = true
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.8"
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
}
```

### 3. ビルドバリアント

build type(debug, release) × product flavor の組み合わせ:

```kotlin
android {
    flavorDimensions += "version"

    productFlavors {
        create("free") {
            dimension = "version"
            applicationIdSuffix = ".free"
            versionNameSuffix = "-free"
        }

        create("paid") {
            dimension = "version"
            applicationIdSuffix = ".paid"
            versionNameSuffix = "-paid"
        }
    }
}

// ビルドバリアント:
// - freeDebug
// - freeRelease
// - paidDebug
// - paidRelease
```

---

## Proguard/R8による最適化

### 1. R8とは

R8は、Googleの新しいコード最適化ツールです(Proguardの後継):

- **コード縮小**: 未使用のコードを削除
- **難読化**: クラス名、メソッド名を短縮
- **最適化**: デッドコード除去、インライン化
- **リソース縮小**: 未使用のリソースを削除

### 2. Proguard/R8の有効化

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

### 3. Proguardルール

```proguard
# proguard-rules.pro

# 難読化しない(Keep)
-keep class com.example.myapp.models.** { *; }

# シリアライゼーション用のクラス
-keepclassmembers class * implements java.io.Serializable {
    static final long serialVersionUID;
    private static final java.io.ObjectStreamField[] serialPersistentFields;
    !static !transient <fields>;
    private void writeObject(java.io.ObjectOutputStream);
    private void readObject(java.io.ObjectInputStream);
}

# Retrofit
-keep,allowobfuscation,allowshrinking interface retrofit2.Call
-keep,allowobfuscation,allowshrinking class retrofit2.Response

# Gson
-keep class com.google.gson.** { *; }
-keepclassmembers class * {
    @com.google.gson.annotations.SerializedName <fields>;
}

# Kotlinリフレクション
-keep class kotlin.Metadata { *; }

# ネイティブメソッド
-keepclasseswithmembernames class * {
    native <methods>;
}

# Viewコンストラクタ
-keepclasseswithmembers class * {
    public <init>(android.content.Context, android.util.AttributeSet);
}

# enumの保持
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

# Parcelable
-keep class * implements android.os.Parcelable {
    public static final android.os.Parcelable$Creator *;
}
```

### 4. R8の出力

```
app/build/outputs/mapping/release/
├── mapping.txt       # 難読化マッピング(元の名前 → 難読化後の名前)
├── seeds.txt         # Keepされたクラス/メソッド
├── usage.txt         # 削除されたコード
└── resources.txt     # リソース縮小のレポート
```

### 5. mapping.txtの使用

クラッシュレポートの難読化を解除:

```bash
# retrace ツール
retrace.bat mapping.txt stacktrace.txt
```

Firebase Crashlyticsは、自動的にmapping.txtをアップロードし、難読化を解除してくれます。

---

## まとめ

アプリインストールとKotlinランタイムの主要ポイント:

1. **APK構造**:
   - AndroidManifest.xml
   - DEXファイル
   - リソース
   - ネイティブライブラリ

2. **インストール**:
   - パッケージマネージャー
   - dex2oatによるAOTコンパイル
   - アプリディレクトリの作成

3. **Kotlinランタイム**:
   - JVMバイトコードにコンパイル
   - ART上で実行
   - コルーチン、拡張関数などの仕組み

4. **ビルド**:
   - Gradleビルドシステム
   - ビルドバリアント

5. **最適化**:
   - R8によるコード縮小・難読化
   - Proguardルール

これで、Androidの技術原理解説は完了です。次は、ハンズオンカリキュラムを作成していきます。
