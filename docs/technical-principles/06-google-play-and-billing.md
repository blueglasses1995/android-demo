# 6. Google Play Store と課金システム

## 概要

このドキュメントでは、Google Play Storeの仕組み、アプリの配信プロセス、アプリ内課金(In-App Billing)の技術的原理を詳しく解説します。

## 目次

1. [Google Play Storeの仕組み](#google-play-storeの仕組み)
2. [APK/AABのビルドと署名](#apkaabのビルドと署名)
3. [アプリの配信とアップデート](#アプリの配信とアップデート)
4. [Google Play Billing](#google-play-billing)
5. [サブスクリプション](#サブスクリプション)
6. [レシート検証とセキュリティ](#レシート検証とセキュリティ)

---

## Google Play Storeの仕組み

### 1. Google Play Storeのアーキテクチャ

```
[開発者]
    ↓ アップロード
[Google Play Console]
    ↓ 審査・配信
[Google Play Store (CDN)]
    ↓ ダウンロード
[ユーザーのデバイス]
    ↓ インストール
[Package Manager]
```

### 2. Google Play Consoleの機能

#### アプリ管理:
- APK/AABのアップロード
- バージョン管理
- リリーストラック(内部テスト、クローズドベータ、オープンベータ、本番)

#### 配信設定:
- 対象国・地域
- デバイス互換性
- 段階的リリース

#### 収益化:
- アプリ内課金の設定
- 広告設定

#### 分析:
- インストール数、アクティブユーザー
- クラッシュレポート
- レビュー・評価

### 3. アプリの審査プロセス

1. **自動審査**: ポリシー違反、マルウェアのスキャン
2. **手動審査**: Googleの審査チームが確認
3. **承認**: 数時間〜数日
4. **リジェクト**: ポリシー違反の場合は修正して再申請

### 4. Google Play Services

デバイスにインストールされているシステムアプリ:

- **自動アップデート**: Google Play Services自体が自動更新
- **APIの提供**: 位置情報、認証、課金、地図など
- **バージョン管理**: `com.google.android.gms:play-services-*`

```kotlin
// Google Play Services のバージョン確認
val apiAvailability = GoogleApiAvailability.getInstance()
val resultCode = apiAvailability.isGooglePlayServicesAvailable(context)

if (resultCode != ConnectionResult.SUCCESS) {
    if (apiAvailability.isUserResolvableError(resultCode)) {
        apiAvailability.getErrorDialog(activity, resultCode, REQUEST_CODE).show()
    }
}
```

---

## APK/AABのビルドと署名

### 1. APK (Android Package Kit)

従来のAndroidアプリのパッケージ形式:

- すべてのリソース(すべてのDPI、CPU architectureに対応)を含む
- ファイルサイズが大きい

### 2. AAB (Android App Bundle)

Google Play推奨の新しい形式(2021年8月以降必須):

```
App Bundle (.aab)
  ├─ base/
  │   ├─ manifest/
  │   ├─ dex/
  │   ├─ res/
  │   └─ lib/
  ├─ feature_module_1/
  └─ feature_module_2/

↓ Google Play が最適化

Split APKs (デバイス固有)
  ├─ base-master.apk
  ├─ base-en.apk
  ├─ base-xxhdpi.apk
  └─ base-arm64_v8a.apk
```

#### AABの利点:
- **サイズ削減**: 平均35%のサイズ削減
- **Dynamic Delivery**: 必要な言語、画面密度、アーキテクチャのみダウンロード
- **Dynamic Feature Modules**: 必要時にモジュールをダウンロード

### 3. アプリ署名

#### デバッグ署名:
- 開発時に自動生成
- `~/.android/debug.keystore`

#### リリース署名:

```bash
# Keystoreの生成
keytool -genkey -v -keystore my-release-key.jks \
  -alias my-key-alias \
  -keyalg RSA -keysize 2048 -validity 10000
```

#### build.gradle での設定:

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("my-release-key.jks")
            storePassword = "password"
            keyAlias = "my-key-alias"
            keyPassword = "password"
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
}
```

### 4. Play App Signing

Google Playにアップロード後、Googleが最終署名を行う:

1. **アップロードキー**で署名してアップロード
2. Google Playが**アプリ署名キー**で再署名
3. ユーザーにはGoogleが署名したAPKが配信される

#### 利点:
- アップロードキーを紛失しても、リセット可能
- アプリ署名キーはGoogleが安全に管理

---

## アプリの配信とアップデート

### 1. リリーストラック

#### 内部テスト:
- 最大100人のテスター
- 即座に配信
- 審査なし

#### クローズドベータ:
- メールアドレスまたはGoogleグループで招待
- フィードバック収集

#### オープンベータ:
- 誰でも参加可能
- Google Playで「ベータ版に参加」ボタン

#### 本番:
- 一般公開
- 段階的リリース可能(1%, 5%, 10%, 20%, 50%, 100%)

### 2. バージョンコード

```kotlin
android {
    defaultConfig {
        versionCode = 42
        versionName = "2.1.0"
    }
}
```

- **versionCode**: 整数、内部管理用(アップデート判定)
- **versionName**: 文字列、ユーザー向け表示

アップデート時は、`versionCode`を必ず増やす必要があります。

### 3. In-App Updates API

アプリ内でアップデートを促す:

```kotlin
val appUpdateManager = AppUpdateManagerFactory.create(context)

val appUpdateInfoTask = appUpdateManager.appUpdateInfo

appUpdateInfoTask.addOnSuccessListener { appUpdateInfo ->
    if (appUpdateInfo.updateAvailability() == UpdateAvailability.UPDATE_AVAILABLE
        && appUpdateInfo.isUpdateTypeAllowed(AppUpdateType.IMMEDIATE)
    ) {
        // 即座にアップデート
        appUpdateManager.startUpdateFlowForResult(
            appUpdateInfo,
            AppUpdateType.IMMEDIATE,
            activity,
            REQUEST_CODE_UPDATE
        )
    } else if (appUpdateInfo.updateAvailability() == UpdateAvailability.UPDATE_AVAILABLE
        && appUpdateInfo.isUpdateTypeAllowed(AppUpdateType.FLEXIBLE)
    ) {
        // 柔軟なアップデート(バックグラウンドでダウンロード)
        appUpdateManager.startUpdateFlowForResult(
            appUpdateInfo,
            AppUpdateType.FLEXIBLE,
            activity,
            REQUEST_CODE_UPDATE
        )
    }
}
```

---

## Google Play Billing

### 1. Google Play Billing Library

アプリ内課金を実装するためのライブラリ:

```kotlin
dependencies {
    implementation("com.android.billingclient:billing-ktx:6.1.0")
}
```

### 2. 課金アイテムの種類

#### 消費型アイテム:
- 購入後、消費される
- 例: ゲーム内通貨、アイテム

#### 非消費型アイテム:
- 一度購入すれば永続的
- 例: 広告削除、プレミアム機能

#### サブスクリプション:
- 定期的な支払い
- 例: 月額プラン、年間プラン

### 3. Billing Clientの初期化

```kotlin
class BillingManager(private val context: Context) : PurchasesUpdatedListener {

    private lateinit var billingClient: BillingClient

    init {
        billingClient = BillingClient.newBuilder(context)
            .setListener(this)
            .enablePendingPurchases()
            .build()

        startConnection()
    }

    private fun startConnection() {
        billingClient.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(billingResult: BillingResult) {
                if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                    // 接続成功
                    queryProducts()
                    queryPurchases()
                }
            }

            override fun onBillingServiceDisconnected() {
                // 再接続
                startConnection()
            }
        })
    }

    override fun onPurchasesUpdated(billingResult: BillingResult, purchases: List<Purchase>?) {
        if (billingResult.responseCode == BillingClient.BillingResponseCode.OK && purchases != null) {
            for (purchase in purchases) {
                handlePurchase(purchase)
            }
        }
    }
}
```

### 4. 商品情報の取得

```kotlin
suspend fun queryProducts() = withContext(Dispatchers.IO) {
    val productList = listOf(
        QueryProductDetailsParams.Product.newBuilder()
            .setProductId("premium_upgrade")
            .setProductType(BillingClient.ProductType.INAPP)
            .build()
    )

    val params = QueryProductDetailsParams.newBuilder()
        .setProductList(productList)
        .build()

    val productDetailsResult = billingClient.queryProductDetails(params)

    if (productDetailsResult.billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        val productDetailsList = productDetailsResult.productDetailsList
        productDetailsList?.forEach { productDetails ->
            Log.d("Billing", "Product: ${productDetails.name}, Price: ${productDetails.oneTimePurchaseOfferDetails?.formattedPrice}")
        }
    }
}
```

### 5. 購入フロー

```kotlin
fun launchBillingFlow(activity: Activity, productDetails: ProductDetails) {
    val productDetailsParamsList = listOf(
        BillingFlowParams.ProductDetailsParams.newBuilder()
            .setProductDetails(productDetails)
            .build()
    )

    val billingFlowParams = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(productDetailsParamsList)
        .build()

    billingClient.launchBillingFlow(activity, billingFlowParams)
}
```

### 6. 購入の処理

```kotlin
private fun handlePurchase(purchase: Purchase) {
    if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
        if (!purchase.isAcknowledged) {
            // 購入の確認
            val acknowledgePurchaseParams = AcknowledgePurchaseParams.newBuilder()
                .setPurchaseToken(purchase.purchaseToken)
                .build()

            billingClient.acknowledgePurchase(acknowledgePurchaseParams) { billingResult ->
                if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                    // 購入確認完了
                    grantPremiumFeature()
                }
            }
        }

        // 消費型アイテムの場合
        if (purchase.products.contains("coins_100")) {
            consumePurchase(purchase)
        }
    }
}

private fun consumePurchase(purchase: Purchase) {
    val consumeParams = ConsumeParams.newBuilder()
        .setPurchaseToken(purchase.purchaseToken)
        .build()

    billingClient.consumeAsync(consumeParams) { billingResult, purchaseToken ->
        if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
            // 消費完了 → ユーザーに通貨を付与
            addCoinsToUser(100)
        }
    }
}
```

### 7. 購入履歴の確認

```kotlin
suspend fun queryPurchases() = withContext(Dispatchers.IO) {
    val params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.INAPP)
        .build()

    val purchasesResult = billingClient.queryPurchasesAsync(params)

    if (purchasesResult.billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        val purchases = purchasesResult.purchasesList
        purchases.forEach { purchase ->
            if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
                // 購入済みアイテムの処理
            }
        }
    }
}
```

---

## サブスクリプション

### 1. サブスクリプション商品の取得

```kotlin
val subscriptionList = listOf(
    QueryProductDetailsParams.Product.newBuilder()
        .setProductId("premium_monthly")
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
)

val params = QueryProductDetailsParams.newBuilder()
    .setProductList(subscriptionList)
    .build()

val productDetailsResult = billingClient.queryProductDetails(params)
```

### 2. サブスクリプション購入

```kotlin
fun launchSubscriptionFlow(activity: Activity, productDetails: ProductDetails) {
    val offerToken = productDetails.subscriptionOfferDetails?.get(0)?.offerToken

    val productDetailsParamsList = listOf(
        BillingFlowParams.ProductDetailsParams.newBuilder()
            .setProductDetails(productDetails)
            .setOfferToken(offerToken!!)
            .build()
    )

    val billingFlowParams = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(productDetailsParamsList)
        .build()

    billingClient.launchBillingFlow(activity, billingFlowParams)
}
```

### 3. サブスクリプションの状態確認

```kotlin
suspend fun checkSubscriptionStatus(): Boolean = withContext(Dispatchers.IO) {
    val params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build()

    val purchasesResult = billingClient.queryPurchasesAsync(params)

    if (purchasesResult.billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        val purchases = purchasesResult.purchasesList
        return@withContext purchases.any { purchase ->
            purchase.products.contains("premium_monthly") &&
            purchase.purchaseState == Purchase.PurchaseState.PURCHASED
        }
    }

    return@withContext false
}
```

### 4. サブスクリプションのアップグレード/ダウングレード

```kotlin
fun changeSubscription(activity: Activity, newProductDetails: ProductDetails, oldPurchaseToken: String) {
    val offerToken = newProductDetails.subscriptionOfferDetails?.get(0)?.offerToken

    val productDetailsParamsList = listOf(
        BillingFlowParams.ProductDetailsParams.newBuilder()
            .setProductDetails(newProductDetails)
            .setOfferToken(offerToken!!)
            .build()
    )

    val billingFlowParams = BillingFlowParams.newBuilder()
        .setProductDetailsParamsList(productDetailsParamsList)
        .setSubscriptionUpdateParams(
            BillingFlowParams.SubscriptionUpdateParams.newBuilder()
                .setOldPurchaseToken(oldPurchaseToken)
                .setReplaceProrationMode(BillingFlowParams.ProrationMode.IMMEDIATE_WITH_TIME_PRORATION)
                .build()
        )
        .build()

    billingClient.launchBillingFlow(activity, billingFlowParams)
}
```

---

## レシート検証とセキュリティ

### 1. クライアント側での検証

購入トークンの署名を検証:

```kotlin
fun verifyPurchase(purchase: Purchase, publicKey: String): Boolean {
    val signature = purchase.signature
    val purchaseData = purchase.originalJson

    return Security.verifyPurchase(publicKey, purchaseData, signature)
}

object Security {
    fun verifyPurchase(base64PublicKey: String, signedData: String, signature: String): Boolean {
        val key = generatePublicKey(base64PublicKey)
        val signatureAlgorithm = Signature.getInstance("SHA1withRSA")
        signatureAlgorithm.initVerify(key)
        signatureAlgorithm.update(signedData.toByteArray())

        return signatureAlgorithm.verify(Base64.decode(signature, Base64.DEFAULT))
    }

    private fun generatePublicKey(encodedPublicKey: String): PublicKey {
        val decodedKey = Base64.decode(encodedPublicKey, Base64.DEFAULT)
        val keyFactory = KeyFactory.getInstance("RSA")
        return keyFactory.generatePublic(X509EncodedKeySpec(decodedKey))
    }
}
```

### 2. サーバー側での検証(推奨)

Google Play Developer APIを使用:

```python
# Python例
from googleapiclient.discovery import build
from oauth2client.service_account import ServiceAccountCredentials

credentials = ServiceAccountCredentials.from_json_keyfile_name(
    'service-account-key.json',
    scopes=['https://www.googleapis.com/auth/androidpublisher']
)

service = build('androidpublisher', 'v3', credentials=credentials)

result = service.purchases().products().get(
    packageName='com.example.app',
    productId='premium_upgrade',
    token=purchase_token
).execute()

# レシート情報
purchase_state = result['purchaseState']  # 0: 購入済み, 1: キャンセル
consumption_state = result['consumptionState']  # 0: 未消費, 1: 消費済み
```

### 3. セキュリティのベストプラクティス

#### 難読化:
- ProGuard/R8で課金ロジックを難読化

```kotlin
// proguard-rules.pro
-keep class com.android.billingclient.** { *; }
```

#### サーバー側の検証:
- 購入トークンをサーバーに送信
- サーバーでGoogle Play APIを使って検証
- クライアント側の検証だけでは改ざん可能

#### オフライン対策:
- サーバーで購入状態を管理
- 定期的にサーバーと同期

---

## まとめ

Google Play Storeと課金システムの主要ポイント:

1. **配信**:
   - AAB形式が推奨
   - Play App Signingで署名管理
   - リリーストラックで段階的配信

2. **課金**:
   - Google Play Billing Library
   - 消費型、非消費型、サブスクリプション
   - 購入フローの実装

3. **セキュリティ**:
   - サーバー側でのレシート検証
   - 難読化
   - 不正購入の防止

4. **サブスクリプション**:
   - 定期的な収益
   - アップグレード/ダウングレード
   - 購入状態の管理

次のドキュメントでは、**プッシュ通知とオフライン動作**について詳しく解説します。
