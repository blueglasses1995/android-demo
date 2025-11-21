# Step 11: リリース準備とGoogle Play Storeへのデプロイ

## 目標

アプリをリリースビルドし、Google Play Storeに公開する完全な手順を習得する。

## 所要時間

3〜4時間（初回登録含む）

---

## 1. リリース前のチェックリスト

### 1.1 アプリの動作確認

- ✅ すべての機能が正常に動作する
- ✅ クラッシュやバグがない
- ✅ 複数のデバイス/画面サイズでテスト済み
- ✅ ネットワークエラーハンドリングが適切
- ✅ ユーザーデータが正しく保存・復元される

### 1.2 コンテンツの確認

- ✅ アプリ名が適切
- ✅ アイコンが設定済み
- ✅ 不適切なコンテンツがない
- ✅ プライバシーポリシーを作成（必須）
- ✅ 利用規約を作成（推奨）

### 1.3 法的要件

- ✅ Google Playデベロッパープログラムポリシーに準拠
- ✅ 著作権違反がない
- ✅ 必要なライセンス表記を含む

---

## 2. アプリアイコンの準備

### 2.1 アイコンの要件

- **形式**: PNG
- **サイズ**: 複数の解像度が必要
  - mipmap-mdpi: 48x48 px
  - mipmap-hdpi: 72x72 px
  - mipmap-xhdpi: 96x96 px
  - mipmap-xxhdpi: 144x144 px
  - mipmap-xxxhdpi: 192x192 px
- **適応型アイコン** (Android 8.0以降): foreground + background

### 2.2 Image Asset Studioを使用

1. Android Studio → **res** フォルダを右クリック
2. **New** → **Image Asset**
3. Icon Type: **Launcher Icons (Adaptive and Legacy)**
4. Foreground Layer:
   - Asset Type: Image (自分の画像) または Clip Art
   - Path: 画像ファイルを選択
5. Background Layer:
   - Asset Type: Color
   - Color: 背景色を選択
6. **Next** → **Finish**

---

## 3. アプリのバージョン管理

### 3.1 build.gradle.kts の設定

`app/build.gradle.kts` を編集:

```kotlin
android {
    namespace = "com.example.myapp"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.myapp"
        minSdk = 26
        targetSdk = 34
        versionCode = 1        // 整数、アップデート判定に使用
        versionName = "1.0.0"  // 文字列、ユーザー向け表示

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    // ...
}
```

#### バージョニングルール:

- **versionCode**: リリースごとに必ず増やす（1, 2, 3, ...）
- **versionName**: セマンティックバージョニング推奨
  - メジャー.マイナー.パッチ（例: 1.0.0, 1.1.0, 1.1.1）

---

## 4. 署名鍵の作成

### 4.1 Keystoreの生成

Android Studio で:

1. **Build** → **Generate Signed Bundle / APK**
2. **Android App Bundle** を選択 → **Next**
3. **Create new...** をクリック

#### Keystoreの設定:

- **Key store path**: `/path/to/my-release-key.jks`
- **Password**: 強力なパスワード（記録必須！）
- **Key alias**: my-key-alias
- **Key password**: 強力なパスワード（記録必須！）
- **Validity (years)**: 25年以上
- **Certificate**:
  - First and Last Name: あなたの名前
  - Organizational Unit: （オプション）
  - Organization: （オプション）
  - City or Locality: 都市名
  - State or Province: 都道府県
  - Country Code: JP

4. **OK** をクリック

⚠️ **重要**: Keystoreファイルとパスワードは絶対に失わないこと！
- バックアップを複数作成
- パスワード管理ツールに保存
- 紛失すると、アプリの更新ができなくなる

### 4.2 コマンドラインでの生成（代替方法）

```bash
keytool -genkey -v -keystore my-release-key.jks \
  -alias my-key-alias \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

---

## 5. リリースビルドの設定

### 5.1 build.gradle.kts の設定

```kotlin
android {
    // ...

    signingConfigs {
        create("release") {
            storeFile = file("/path/to/my-release-key.jks")
            storePassword = "your-keystore-password"
            keyAlias = "my-key-alias"
            keyPassword = "your-key-password"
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
            signingConfig = signingConfigs.getByName("release")
        }

        debug {
            applicationIdSuffix = ".debug"
            versionNameSuffix = "-DEBUG"
        }
    }
}
```

⚠️ **セキュリティ**: パスワードをハードコードしない!

### 5.2 セキュアな設定方法

#### local.properties を使用:

`local.properties`（.gitignoreに含まれる）:

```properties
storeFile=/path/to/my-release-key.jks
storePassword=your-keystore-password
keyAlias=my-key-alias
keyPassword=your-key-password
```

`build.gradle.kts`:

```kotlin
import java.util.Properties
import java.io.FileInputStream

val keystorePropertiesFile = rootProject.file("local.properties")
val keystoreProperties = Properties()
keystoreProperties.load(FileInputStream(keystorePropertiesFile))

android {
    // ...

    signingConfigs {
        create("release") {
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
        }
    }
}
```

---

## 6. ProGuardルールの設定

### 6.1 proguard-rules.pro の編集

`app/proguard-rules.pro`:

```proguard
# 基本設定
-keepattributes *Annotation*
-keepattributes Signature
-keepattributes Exceptions

# Kotlinリフレクション
-keep class kotlin.Metadata { *; }

# データクラス（Gsonなど使用時）
-keep class com.example.myapp.model.** { *; }

# Retrofit
-keepattributes Signature
-keepattributes Exceptions
-keep class retrofit2.** { *; }

# OkHttp
-dontwarn okhttp3.**
-keep class okhttp3.** { *; }

# Room
-keep class * extends androidx.room.RoomDatabase
-keep @androidx.room.Entity class *

# Firebase
-keep class com.google.firebase.** { *; }

# カスタムクラス（必要に応じて追加）
-keep class com.example.myapp.MyImportantClass { *; }
```

---

## 7. Android App Bundle (AAB) の生成

### 7.1 AAB の生成

1. **Build** → **Generate Signed Bundle / APK**
2. **Android App Bundle** を選択 → **Next**
3. 作成した Keystore を選択:
   - Key store path: `/path/to/my-release-key.jks`
   - Key store password: パスワード入力
   - Key alias: my-key-alias
   - Key password: パスワード入力
   - **Remember passwords** にチェック（推奨）
4. **Next** をクリック
5. Build Variants: **release** を選択
6. **Create** をクリック

AAB ファイルが `app/release/app-release.aab` に生成されます。

### 7.2 AAB vs APK

**AAB (Android App Bundle)** - 推奨:
- Google Play が自動的に最適化
- デバイスごとに最小サイズのAPKを配信
- 2021年8月以降必須

**APK (Android Package)**:
- すべてのリソースを含む
- ファイルサイズが大きい
- 直接インストール可能

---

## 8. Google Play Console の準備

### 8.1 デベロッパーアカウントの作成

1. [Google Play Console](https://play.google.com/console) にアクセス
2. **登録費用**: $25 (一度のみ、生涯有効)
3. Google アカウントでサインイン
4. デベロッパー情報を入力:
   - 名前
   - メールアドレス
   - 国
5. 利用規約に同意
6. 登録料を支払う

### 8.2 新しいアプリの作成

1. Google Play Console → **すべてのアプリ**
2. **アプリを作成** をクリック
3. アプリの詳細を入力:
   - **アプリ名**: 表示名（最大30文字）
   - **デフォルトの言語**: 日本語
   - **アプリまたはゲーム**: アプリ
   - **無料または有料**: 無料/有料を選択
4. **アプリを作成** をクリック

---

## 9. ストアリスティングの作成

### 9.1 アプリの詳細

**製品の詳細** セクション:

1. **アプリ名**: ストアに表示される名前
2. **簡単な説明**: 80文字以内
   ```
   タスク管理を効率化するシンプルで使いやすいアプリ
   ```

3. **詳しい説明**: 4000文字以内
   ```
   【主な機能】
   ✓ タスクの追加・編集・削除
   ✓ カテゴリ別の整理
   ✓ リマインダー通知
   ✓ オフライン対応

   【特徴】
   シンプルで直感的なUIで、誰でも簡単に使えます...
   ```

### 9.2 グラフィックアセット

#### 必須:

1. **アプリアイコン**: 512x512 px, PNG, 32ビット
2. **スクリーンショット**: 最低2枚、最大8枚
   - 携帯電話: 320〜3840px
   - 7インチタブレット: （オプション）
   - 10インチタブレット: （オプション）

#### 推奨:

3. **フィーチャーグラフィック**: 1024x500 px（ストア上部に表示）
4. **プロモーション動画**: YouTube URL（オプション）

### 9.3 スクリーンショットの撮り方

#### エミュレータで:

1. エミュレータでアプリを起動
2. 画面右側の **...** → **Screenshot** をクリック
3. 画像を保存

#### 実機で:

```bash
adb shell screencap /sdcard/screenshot.png
adb pull /sdcard/screenshot.png
```

### 9.4 分類

- **アプリのカテゴリ**: 生産性、ツール、など
- **タグ**: 関連キーワード
- **メールアドレス**: サポート用
- **ウェブサイト**: （オプション）
- **電話番号**: （オプション）

---

## 10. コンテンツレーティングの設定

1. **コンテンツレーティング** セクション
2. **アンケートを開始** をクリック
3. 質問に回答:
   - アプリのカテゴリ
   - 暴力表現の有無
   - 性的コンテンツの有無
   - など
4. **評価を計算** をクリック

レーティングが自動的に生成されます（3+, 7+, 12+, など）。

---

## 11. プライバシーポリシーの作成

### 11.1 なぜ必要？

- Google Playの要件（特に個人情報を扱う場合）
- ユーザーの信頼獲得
- 法的保護

### 11.2 プライバシーポリシーのテンプレート

簡単なテンプレート（カスタマイズ必須）:

```markdown
# プライバシーポリシー

最終更新日: 2024年XX月XX日

## 収集する情報

当アプリは以下の情報を収集します:
- ユーザーが入力したタスク情報（ローカル保存のみ）
- 使用統計（クラッシュレポートなど）

## 情報の使用目的

収集した情報は、アプリの機能提供と改善のみに使用します。

## 第三者への提供

ユーザーの個人情報を第三者に販売または共有することはありません。

## データの保管

すべてのデータはデバイス内にローカル保存されます。

## お問い合わせ

プライバシーに関するご質問は、以下までお問い合わせください:
メール: support@example.com
```

### 11.3 プライバシーポリシーの公開

1. GitHub Pages、ウェブサイト、またはGoogle Docsで公開
2. URLをGoogle Play Consoleに登録

---

## 12. アプリのアップロード

### 12.1 リリーストラックの選択

**製品版** セクション → **国と地域**:

1. **内部テスト**: 最大100人のテスター（審査なし）
2. **クローズドテスト**: 限定公開（招待制）
3. **オープンテスト**: 一般公開（誰でも参加可能）
4. **製品版**: 正式リリース

最初は**内部テスト**または**クローズドテスト**がおすすめ。

### 12.2 AABのアップロード

1. **製品版** → **リリースを作成** をクリック
2. **App Bundle をアップロード** をクリック
3. `app-release.aab` を選択
4. **リリース名**: 例「v1.0.0 - 初回リリース」
5. **リリースノート**:
   ```
   初回リリース

   【主な機能】
   - タスクの追加・編集・削除
   - カテゴリ別整理
   - リマインダー通知
   ```

6. **保存** → **審査に送信**

### 12.3 審査プロセス

- **所要時間**: 通常数時間〜数日
- **ステータス確認**: Google Play Console のダッシュボード
- **リジェクト**: ポリシー違反があれば修正して再申請

---

## 13. アプリの更新

### 13.1 バージョンアップの手順

1. `build.gradle.kts` でバージョンを更新:
   ```kotlin
   versionCode = 2
   versionName = "1.1.0"
   ```

2. 新しい AAB を生成

3. Google Play Console → **製品版** → **新しいリリースを作成**

4. 新しい AAB をアップロード

5. **リリースノート** を記入:
   ```
   v1.1.0

   【新機能】
   - ダークモード対応

   【改善】
   - パフォーマンスの向上

   【バグ修正】
   - 通知が表示されない問題を修正
   ```

6. **審査に送信**

### 13.2 段階的リリース

リスク軽減のため、段階的にリリース:

1. **製品版** → **リリースを作成**
2. **段階的な公開**: 1%, 5%, 10%, 20%, 50%, 100%
3. 問題がなければ徐々に増やす

---

## 14. アプリの公開後

### 14.1 パフォーマンスの監視

Google Play Console で確認:

- **インストール数**: 日次、累計
- **評価とレビュー**: ユーザーフィードバック
- **クラッシュと ANR**: 技術的問題
- **Android Vitals**: パフォーマンス指標

### 14.2 Firebase Analytics の統合（推奨）

```kotlin
// build.gradle.kts
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-analytics-ktx")
}
```

```kotlin
// MainActivity.kt
import com.google.firebase.analytics.FirebaseAnalytics
import com.google.firebase.analytics.ktx.analytics
import com.google.firebase.ktx.Firebase

class MainActivity : AppCompatActivity() {
    private lateinit var analytics: FirebaseAnalytics

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        analytics = Firebase.analytics

        // イベントのログ
        analytics.logEvent("screen_view") {
            param("screen_name", "MainActivity")
        }
    }
}
```

### 14.3 クラッシュレポートの監視

Firebase Crashlytics:

```kotlin
// build.gradle.kts
plugins {
    id("com.google.gms.google-services")
    id("com.google.firebase.crashlytics")
}

dependencies {
    implementation("com.google.firebase:firebase-crashlytics-ktx")
}
```

```kotlin
import com.google.firebase.crashlytics.ktx.crashlytics
import com.google.firebase.ktx.Firebase

// 手動でログを送信
Firebase.crashlytics.log("User clicked increment button")

// 例外を記録
try {
    // ...
} catch (e: Exception) {
    Firebase.crashlytics.recordException(e)
}
```

---

## 15. よくある問題と解決方法

### 15.1 「APKが見つかりません」エラー

**原因**: 署名設定が正しくない

**解決**:
- Keystore のパスを確認
- パスワードを確認
- build.gradle.kts の signingConfig を確認

### 15.2 ProGuard でクラッシュ

**原因**: 必要なクラスが難読化された

**解決**:
- `proguard-rules.pro` に -keep ルールを追加
- mapping.txt を使ってスタックトレースを解析

### 15.3 「アプリがポリシーに違反しています」

**原因**: Google Play ポリシー違反

**解決**:
- メールの詳細を確認
- 該当箇所を修正
- 必要な権限を削除
- プライバシーポリシーを更新

---

## 16. チェックリスト: リリース前の最終確認

### コード:

- [ ] すべてのテストが通る
- [ ] デバッグログを削除
- [ ] hardcoded な値を削除（API キーなど）
- [ ] バージョン番号を更新

### ビルド:

- [ ] ProGuard/R8 が有効
- [ ] リソース縮小が有効
- [ ] 署名設定が正しい
- [ ] AAB が正常に生成される

### ストアリスティング:

- [ ] アプリ名が適切
- [ ] 説明文に誤字脱字がない
- [ ] スクリーンショットが最新
- [ ] プライバシーポリシーのURLが有効
- [ ] コンテンツレーティングが設定済み

### 法的:

- [ ] Google Play ポリシーに準拠
- [ ] 著作権侵害がない
- [ ] オープンソースライセンスを表記

---

## まとめ

このステップで学んだこと:

✅ リリースビルドの作成
✅ Keystoreの生成と管理
✅ ProGuardの設定
✅ AABの生成
✅ Google Play Consoleの使い方
✅ ストアリスティングの作成
✅ アプリの公開プロセス
✅ 更新とモニタリング

🎉 **おめでとうございます！**

あなたのアプリがGoogle Play Storeで公開されました！

---

## 参考リンク

- [Google Play Console](https://play.google.com/console)
- [Android デベロッパーガイド - アプリの公開](https://developer.android.com/studio/publish)
- [Google Play ポリシー](https://play.google.com/about/developer-content-policy/)
- [Android App Bundle](https://developer.android.com/guide/app-bundle)
