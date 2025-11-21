# 5. Android の認証認可とアカウント管理

## 概要

このドキュメントでは、Androidアプリにおける認証(Authentication)と認可(Authorization)の仕組み、アカウント管理の技術的原理を詳しく解説します。

## 目次

1. [認証と認可の基本](#認証と認可の基本)
2. [OAuth 2.0とOpenID Connect](#oauth-20とopenid-connect)
3. [Google Sign-In](#google-sign-in)
4. [Firebase Authentication](#firebase-authentication)
5. [AccountManager](#accountmanager)
6. [セキュアな認証情報の保存](#セキュアな認証情報の保存)
7. [生体認証(BiometricPrompt)](#生体認証biometricprompt)

---

## 認証と認可の基本

### 1. 認証(Authentication)

**「あなたは誰ですか?」** を確認するプロセス

#### 認証方式:
- **パスワード認証**: ユーザー名 + パスワード
- **多要素認証(MFA)**: パスワード + SMS/TOTP
- **生体認証**: 指紋、顔認識
- **OAuth/OpenID Connect**: 第三者サービスで認証

### 2. 認可(Authorization)

**「あなたは何ができますか?」** を確認するプロセス

#### 認可モデル:
- **ロールベース(RBAC)**: Admin、User、Guestなどの役割
- **スコープベース**: read、write、deleteなどの権限
- **OAuth 2.0 スコープ**: `profile`, `email`, `openid`など

### 3. トークンベース認証

モバイルアプリでは、トークンベース認証が一般的です:

```
1. ユーザーがログイン(ID + パスワード)
         ↓
2. サーバーが認証し、トークンを発行
   - Access Token: API アクセス用(短い有効期限)
   - Refresh Token: Access Token 更新用(長い有効期限)
         ↓
3. クライアントがトークンを保存
         ↓
4. API リクエスト時にAccess Tokenを送信
   Authorization: Bearer <access_token>
         ↓
5. サーバーがトークンを検証
         ↓
6. Access Token期限切れ → Refresh Tokenで更新
```

---

## OAuth 2.0とOpenID Connect

### 1. OAuth 2.0

**認可フレームワーク**: 第三者アプリに、ユーザーのリソースへのアクセス権を付与

#### OAuth 2.0 フロー:

```
[Authorization Code Flow]

1. クライアント → 認可サーバー: 認可リクエスト
   https://accounts.google.com/o/oauth2/auth?
     client_id=xxx&
     redirect_uri=https://myapp.com/callback&
     response_type=code&
     scope=profile email

2. ユーザーがログイン・同意

3. 認可サーバー → クライアント: 認可コード
   https://myapp.com/callback?code=AUTH_CODE

4. クライアント → 認可サーバー: トークンリクエスト
   POST https://oauth2.googleapis.com/token
   code=AUTH_CODE&
   client_id=xxx&
   client_secret=yyy&
   redirect_uri=https://myapp.com/callback&
   grant_type=authorization_code

5. 認可サーバー → クライアント: Access Token
   {
     "access_token": "ya29.xxx",
     "expires_in": 3600,
     "refresh_token": "1//xxx",
     "token_type": "Bearer"
   }

6. クライアント → リソースサーバー: API リクエスト
   Authorization: Bearer ya29.xxx
```

#### OAuth 2.0 の用語:

- **Resource Owner**: ユーザー
- **Client**: アプリ(Androidアプリ)
- **Authorization Server**: 認可サーバー(Google, Facebook, etc.)
- **Resource Server**: APIサーバー
- **Scope**: アクセス権限の範囲

### 2. OpenID Connect (OIDC)

**OAuth 2.0の上に構築された認証プロトコル**

- OAuth 2.0は「認可」、OIDCは「認証」
- **ID Token**(JWT)を返す: ユーザー情報を含む

```json
{
  "iss": "https://accounts.google.com",
  "sub": "110169484474386276334",
  "aud": "your-client-id",
  "exp": 1620000000,
  "iat": 1619996400,
  "email": "user@example.com",
  "email_verified": true,
  "name": "John Doe"
}
```

### 3. PKCE (Proof Key for Code Exchange)

モバイルアプリ向けのセキュリティ強化:

- **Client Secret** をネイティブアプリに埋め込むのは危険
- **Code Verifier** と **Code Challenge** を使用

```kotlin
// 1. Code Verifierの生成
fun generateCodeVerifier(): String {
    val bytes = ByteArray(32)
    SecureRandom().nextBytes(bytes)
    return Base64.encodeToString(bytes, Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING)
}

// 2. Code Challengeの生成
fun generateCodeChallenge(verifier: String): String {
    val digest = MessageDigest.getInstance("SHA-256")
    val hash = digest.digest(verifier.toByteArray())
    return Base64.encodeToString(hash, Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING)
}

// 3. 認可リクエスト時にCode Challengeを送信
val authUrl = "https://accounts.google.com/o/oauth2/auth?" +
    "client_id=$clientId&" +
    "redirect_uri=$redirectUri&" +
    "response_type=code&" +
    "code_challenge=$codeChallenge&" +
    "code_challenge_method=S256&" +
    "scope=openid profile email"

// 4. トークンリクエスト時にCode Verifierを送信
val tokenRequest = "code=$authCode&" +
    "code_verifier=$codeVerifier&" +
    "client_id=$clientId&" +
    "redirect_uri=$redirectUri&" +
    "grant_type=authorization_code"
```

---

## Google Sign-In

### 1. Google Sign-In のセットアップ

#### build.gradle:

```kotlin
dependencies {
    implementation("com.google.android.gms:play-services-auth:20.7.0")
}
```

#### Google Cloud Consoleで設定:

1. プロジェクトを作成
2. OAuth 2.0クライアントIDを作成
   - Android アプリ
   - パッケージ名
   - SHA-1フィンガープリント

### 2. Google Sign-In の実装

```kotlin
class LoginActivity : AppCompatActivity() {
    private lateinit var googleSignInClient: GoogleSignInClient

    private val signInLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val task = GoogleSignIn.getSignedInAccountFromIntent(result.data)
            handleSignInResult(task)
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Google Sign-In オプション
        val gso = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
            .requestIdToken(getString(R.string.web_client_id))
            .requestEmail()
            .requestProfile()
            .build()

        googleSignInClient = GoogleSignIn.getClient(this, gso)

        // サインインボタン
        findViewById<SignInButton>(R.id.sign_in_button).setOnClickListener {
            signIn()
        }
    }

    private fun signIn() {
        val signInIntent = googleSignInClient.signInIntent
        signInLauncher.launch(signInIntent)
    }

    private fun handleSignInResult(completedTask: Task<GoogleSignInAccount>) {
        try {
            val account = completedTask.getResult(ApiException::class.java)
            // サインイン成功
            val idToken = account.idToken
            val email = account.email
            val displayName = account.displayName

            // バックエンドにID Tokenを送信して検証
            sendTokenToBackend(idToken!!)
        } catch (e: ApiException) {
            Log.e("GoogleSignIn", "signInResult:failed code=" + e.statusCode)
        }
    }

    private fun sendTokenToBackend(idToken: String) {
        // サーバーにID Tokenを送信
        // サーバー側でトークンを検証し、セッションを作成
    }

    // サインアウト
    private fun signOut() {
        googleSignInClient.signOut().addOnCompleteListener {
            // サインアウト完了
        }
    }
}
```

### 3. サーバー側でのID Token検証

```kotlin
// サーバー側(例: Spring Boot)
// Google Client Libraryを使用

import com.google.api.client.googleapis.auth.oauth2.GoogleIdTokenVerifier

val verifier = GoogleIdTokenVerifier.Builder(transport, jsonFactory)
    .setAudience(Collections.singletonList(CLIENT_ID))
    .build()

val idToken = verifier.verify(idTokenString)
if (idToken != null) {
    val payload = idToken.payload
    val userId = payload.subject
    val email = payload.email
    val name = payload["name"] as String

    // ユーザーをDBに保存、セッション作成
} else {
    // トークンが無効
}
```

---

## Firebase Authentication

### 1. Firebase Authentication のセットアップ

#### build.gradle:

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-auth-ktx")
    implementation("com.google.android.gms:play-services-auth:20.7.0")
}
```

### 2. メール/パスワード認証

```kotlin
val auth = Firebase.auth

// サインアップ
fun signUp(email: String, password: String) {
    auth.createUserWithEmailAndPassword(email, password)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                val user = auth.currentUser
                // サインアップ成功
            } else {
                // エラー
            }
        }
}

// サインイン
fun signIn(email: String, password: String) {
    auth.signInWithEmailAndPassword(email, password)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                val user = auth.currentUser
                // サインイン成功
            }
        }
}

// サインアウト
fun signOut() {
    auth.signOut()
}

// 現在のユーザー
val currentUser = auth.currentUser
if (currentUser != null) {
    val uid = currentUser.uid
    val email = currentUser.email
}
```

### 3. Google Sign-In with Firebase

```kotlin
private val signInLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val task = GoogleSignIn.getSignedInAccountFromIntent(result.data)
        val account = task.getResult(ApiException::class.java)
        firebaseAuthWithGoogle(account.idToken!!)
    }
}

private fun firebaseAuthWithGoogle(idToken: String) {
    val credential = GoogleAuthProvider.getCredential(idToken, null)
    auth.signInWithCredential(credential)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                val user = auth.currentUser
                // Firebase認証成功
            }
        }
}
```

### 4. 匿名認証

```kotlin
auth.signInAnonymously()
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            val user = auth.currentUser
            // 匿名ユーザーとしてサインイン
        }
    }

// 後でアカウントをリンク
val credential = EmailAuthProvider.getCredential(email, password)
user.linkWithCredential(credential)
```

### 5. 認証状態の監視

```kotlin
private val authStateListener = FirebaseAuth.AuthStateListener { auth ->
    val user = auth.currentUser
    if (user != null) {
        // サインイン済み
    } else {
        // サインアウト状態
    }
}

override fun onStart() {
    super.onStart()
    auth.addAuthStateListener(authStateListener)
}

override fun onStop() {
    super.onStop()
    auth.removeAuthStateListener(authStateListener)
}
```

---

## AccountManager

Androidのシステムレベルのアカウント管理サービスです。

### 1. AccountManagerとは

- システム全体でアカウントを共有
- 設定 → アカウント に表示される
- トークンの自動更新、シングルサインオン

### 2. アカウントの追加

```kotlin
val accountManager = AccountManager.get(context)

// アカウント追加ダイアログを表示
val accountType = "com.example.account"
accountManager.addAccount(
    accountType,
    "authTokenType",
    null,
    null,
    activity,
    { future ->
        try {
            val result = future.result
            val accountName = result.getString(AccountManager.KEY_ACCOUNT_NAME)
            val accountType = result.getString(AccountManager.KEY_ACCOUNT_TYPE)
        } catch (e: Exception) {
            e.printStackTrace()
        }
    },
    null
)
```

### 3. アカウントの取得

```kotlin
val accounts = accountManager.getAccountsByType("com.example.account")
accounts.forEach { account ->
    Log.d("Account", "Name: ${account.name}, Type: ${account.type}")
}
```

### 4. 認証トークンの取得

```kotlin
accountManager.getAuthToken(
    account,
    "authTokenType",
    null,
    activity,
    { future ->
        val bundle = future.result
        val authToken = bundle.getString(AccountManager.KEY_AUTHTOKEN)
        // トークンを使用してAPIリクエスト
    },
    null
)
```

### 5. Authenticator Service の実装

カスタムアカウントタイプを作成する場合:

```kotlin
class MyAuthenticator(context: Context) : AbstractAccountAuthenticator(context) {
    override fun addAccount(
        response: AccountAuthenticatorResponse?,
        accountType: String?,
        authTokenType: String?,
        requiredFeatures: Array<out String>?,
        options: Bundle?
    ): Bundle {
        val intent = Intent(context, LoginActivity::class.java)
        intent.putExtra(AccountManager.KEY_ACCOUNT_AUTHENTICATOR_RESPONSE, response)

        return Bundle().apply {
            putParcelable(AccountManager.KEY_INTENT, intent)
        }
    }

    override fun getAuthToken(
        response: AccountAuthenticatorResponse?,
        account: Account?,
        authTokenType: String?,
        options: Bundle?
    ): Bundle {
        // トークンの取得・更新ロジック
    }

    // その他のメソッドを実装...
}
```

---

## セキュアな認証情報の保存

### 1. EncryptedSharedPreferences

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "secure_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)

// 保存
encryptedPrefs.edit {
    putString("access_token", token)
}

// 読み込み
val token = encryptedPrefs.getString("access_token", null)
```

### 2. Android Keystore

暗号鍵をハードウェアセキュリティモジュール(TEE)に保存:

```kotlin
fun generateKey() {
    val keyGenerator = KeyGenerator.getInstance(
        KeyProperties.KEY_ALGORITHM_AES,
        "AndroidKeyStore"
    )

    val keyGenParameterSpec = KeyGenParameterSpec.Builder(
        "myKey",
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setUserAuthenticationRequired(true)  // 生体認証必須
        .setUserAuthenticationValidityDurationSeconds(30)
        .build()

    keyGenerator.init(keyGenParameterSpec)
    keyGenerator.generateKey()
}

fun encrypt(data: ByteArray): ByteArray {
    val keyStore = KeyStore.getInstance("AndroidKeyStore")
    keyStore.load(null)

    val key = keyStore.getKey("myKey", null) as SecretKey

    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.ENCRYPT_MODE, key)

    return cipher.doFinal(data)
}
```

---

## 生体認証(BiometricPrompt)

### 1. BiometricPromptの実装

```kotlin
class BiometricAuthManager(private val activity: FragmentActivity) {

    private val biometricPrompt: BiometricPrompt
    private val promptInfo: BiometricPrompt.PromptInfo

    init {
        val executor = ContextCompat.getMainExecutor(activity)

        biometricPrompt = BiometricPrompt(activity, executor, object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                super.onAuthenticationSucceeded(result)
                // 認証成功
                val cryptoObject = result.cryptoObject
            }

            override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
                super.onAuthenticationError(errorCode, errString)
                // エラー
            }

            override fun onAuthenticationFailed() {
                super.onAuthenticationFailed()
                // 認証失敗(再試行可能)
            }
        })

        promptInfo = BiometricPrompt.PromptInfo.Builder()
            .setTitle("生体認証")
            .setSubtitle("指紋または顔認証でログイン")
            .setNegativeButtonText("キャンセル")
            .setAllowedAuthenticators(
                BiometricManager.Authenticators.BIOMETRIC_STRONG or
                BiometricManager.Authenticators.DEVICE_CREDENTIAL
            )
            .build()
    }

    fun authenticate() {
        biometricPrompt.authenticate(promptInfo)
    }

    // 暗号化オブジェクト付き
    fun authenticateWithCrypto(cryptoObject: BiometricPrompt.CryptoObject) {
        biometricPrompt.authenticate(promptInfo, cryptoObject)
    }
}

// 使用
val authManager = BiometricAuthManager(this)
authManager.authenticate()
```

### 2. 生体認証の可用性チェック

```kotlin
val biometricManager = BiometricManager.from(context)
when (biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG)) {
    BiometricManager.BIOMETRIC_SUCCESS ->
        Log.d("Biometric", "利用可能")
    BiometricManager.BIOMETRIC_ERROR_NO_HARDWARE ->
        Log.e("Biometric", "ハードウェアなし")
    BiometricManager.BIOMETRIC_ERROR_HW_UNAVAILABLE ->
        Log.e("Biometric", "現在利用不可")
    BiometricManager.BIOMETRIC_ERROR_NONE_ENROLLED ->
        Log.e("Biometric", "生体情報が登録されていない")
}
```

---

## まとめ

Androidの認証認可とアカウント管理の主要ポイント:

1. **OAuth 2.0/OIDC**:
   - 標準的な認可・認証プロトコル
   - PKCEでモバイルアプリのセキュリティ強化

2. **Google Sign-In**:
   - 簡単な実装
   - ID Tokenをバックエンドで検証

3. **Firebase Authentication**:
   - 多様な認証方式をサポート
   - バックエンド不要

4. **AccountManager**:
   - システムレベルのアカウント管理
   - シングルサインオン

5. **セキュリティ**:
   - EncryptedSharedPreferences
   - Android Keystore
   - 生体認証

次のドキュメントでは、**Google Play Storeと課金**について詳しく解説します。
