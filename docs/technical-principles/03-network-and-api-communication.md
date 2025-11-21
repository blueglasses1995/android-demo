# 3. Androidのネットワークプロトコルと API 通信

## 概要

このドキュメントでは、Androidアプリにおけるネットワーク通信の技術的原理、HTTPおよびWebSocket API通信の仕組みを詳しく解説します。

## 目次

1. [Androidのネットワークスタック](#androidのネットワークスタック)
2. [ネットワークプロトコル](#ネットワークプロトコル)
3. [HTTP通信](#http通信)
4. [WebSocket通信](#websocket通信)
5. [ネットワークセキュリティ](#ネットワークセキュリティ)
6. [ネットワーク接続の管理](#ネットワーク接続の管理)

---

## Androidのネットワークスタック

### 1. ネットワークスタックの階層

Androidのネットワークスタックは、以下の階層で構成されています:

```
┌─────────────────────────────────────┐
│  アプリケーション層                  │
│  (HTTP Client, WebSocket, etc.)     │
├─────────────────────────────────────┤
│  Java/Kotlin Network API            │
│  (HttpURLConnection, OkHttp, etc.)  │
├─────────────────────────────────────┤
│  Android Framework                  │
│  (ConnectivityService, etc.)        │
├─────────────────────────────────────┤
│  Native Libraries                   │
│  (BoringSSL, libnetd, etc.)         │
├─────────────────────────────────────┤
│  Linux Network Stack                │
│  (TCP/IP, Socket, Netfilter)        │
├─────────────────────────────────────┤
│  Network Drivers                    │
│  (Wi-Fi, Cellular, Bluetooth)       │
└─────────────────────────────────────┘
```

### 2. 主要コンポーネント

#### ConnectivityService:
- ネットワーク接続の状態管理
- Wi-Fi、モバイルデータ、VPNなどの切り替え
- ネットワークの優先順位制御

#### NetworkStack:
- DHCP、IP設定
- ネットワーク検証(Captive Portal検出)

#### netd (Network Daemon):
- ルーティングテーブルの管理
- ファイアウォール(iptables)
- DNS設定

---

## ネットワークプロトコル

### 1. TCP/IP

#### TCPの特徴:
- **接続指向**: 3ウェイハンドシェイク
- **信頼性**: パケットの順序保証、再送制御
- **フロー制御**: ウィンドウサイズ調整
- **輻輳制御**: ネットワークの混雑を緩和

#### Socketプログラミング:

```kotlin
// TCP クライアント
suspend fun connectToServer(host: String, port: Int) = withContext(Dispatchers.IO) {
    val socket = Socket(host, port)
    val output = socket.getOutputStream()
    val input = socket.getInputStream()

    // データ送信
    output.write("Hello, Server!".toByteArray())
    output.flush()

    // データ受信
    val buffer = ByteArray(1024)
    val bytesRead = input.read(buffer)
    val response = String(buffer, 0, bytesRead)

    socket.close()
}
```

### 2. UDP

#### UDPの特徴:
- **コネクションレス**: 接続確立不要
- **低遅延**: オーバーヘッドが少ない
- **信頼性なし**: パケット損失、順序の逆転がありうる
- **用途**: リアルタイム通信(音声、動画ストリーミング)

```kotlin
suspend fun sendUdpPacket(host: String, port: Int, message: String) = withContext(Dispatchers.IO) {
    val socket = DatagramSocket()
    val data = message.toByteArray()
    val packet = DatagramPacket(data, data.size, InetAddress.getByName(host), port)
    socket.send(packet)
    socket.close()
}
```

### 3. DNS (Domain Name System)

- ドメイン名をIPアドレスに変換
- Androidは`/etc/resolv.conf`ではなく、`netd`が管理
- プライベートDNS(DNS over TLS)をサポート(Android 9以降)

```kotlin
val addresses = InetAddress.getAllByName("www.example.com")
addresses.forEach { address ->
    Log.d("DNS", "IP: ${address.hostAddress}")
}
```

### 4. TLS/SSL

- **Transport Layer Security**: 通信の暗号化
- **証明書検証**: サーバーの正当性を確認
- **バージョン**: TLS 1.2、TLS 1.3(Android 10以降でデフォルト)

```kotlin
// TLS接続
val url = URL("https://api.example.com/data")
val connection = url.openConnection() as HttpsURLConnection
connection.sslSocketFactory  // TLS設定
```

---

## HTTP通信

### 1. HTTPプロトコル

#### HTTP/1.1:
- テキストベースのプロトコル
- パーシスタント接続
- パイプライニング

#### HTTP/2:
- バイナリプロトコル
- 多重化: 1つのTCP接続で複数のリクエスト
- サーバープッシュ
- ヘッダー圧縮(HPACK)

#### HTTP/3:
- QUICプロトコル(UDP上)
- さらなる低遅延

### 2. HTTPメソッド

- **GET**: リソースの取得
- **POST**: リソースの作成
- **PUT**: リソースの更新(全体)
- **PATCH**: リソースの部分更新
- **DELETE**: リソースの削除
- **HEAD**: ヘッダーのみ取得
- **OPTIONS**: サポートされているメソッドの確認

### 3. ステータスコード

- **1xx**: 情報
- **2xx**: 成功
  - 200 OK
  - 201 Created
  - 204 No Content
- **3xx**: リダイレクト
  - 301 Moved Permanently
  - 302 Found
  - 304 Not Modified
- **4xx**: クライアントエラー
  - 400 Bad Request
  - 401 Unauthorized
  - 403 Forbidden
  - 404 Not Found
- **5xx**: サーバーエラー
  - 500 Internal Server Error
  - 502 Bad Gateway
  - 503 Service Unavailable

### 4. Android での HTTP クライアント

#### HttpURLConnection (標準):

```kotlin
suspend fun fetchData(urlString: String): String = withContext(Dispatchers.IO) {
    val url = URL(urlString)
    val connection = url.openConnection() as HttpURLConnection

    try {
        connection.requestMethod = "GET"
        connection.connectTimeout = 10000
        connection.readTimeout = 10000

        val responseCode = connection.responseCode
        if (responseCode == HttpURLConnection.HTTP_OK) {
            connection.inputStream.bufferedReader().use { it.readText() }
        } else {
            throw IOException("HTTP error code: $responseCode")
        }
    } finally {
        connection.disconnect()
    }
}
```

#### OkHttp (推奨):

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .addInterceptor { chain ->
        val request = chain.request().newBuilder()
            .addHeader("User-Agent", "MyApp/1.0")
            .build()
        chain.proceed(request)
    }
    .build()

suspend fun fetchData(url: String): String = withContext(Dispatchers.IO) {
    val request = Request.Builder()
        .url(url)
        .build()

    client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) {
            throw IOException("Unexpected code $response")
        }
        response.body!!.string()
    }
}
```

### 5. Retrofit (高レベルAPI):

```kotlin
interface ApiService {
    @GET("users/{id}")
    suspend fun getUser(@Path("id") userId: Int): User

    @POST("users")
    suspend fun createUser(@Body user: User): User

    @PUT("users/{id}")
    suspend fun updateUser(@Path("id") userId: Int, @Body user: User): User

    @DELETE("users/{id}")
    suspend fun deleteUser(@Path("id") userId: Int): Response<Unit>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()

val apiService = retrofit.create(ApiService::class.java)

// 使用例
viewModelScope.launch {
    try {
        val user = apiService.getUser(123)
        updateUI(user)
    } catch (e: Exception) {
        handleError(e)
    }
}
```

### 6. レスポンスのキャッシュ

OkHttpは、HTTPキャッシュをサポートしています:

```kotlin
val cacheSize = 10 * 1024 * 1024  // 10 MB
val cache = Cache(context.cacheDir, cacheSize.toLong())

val client = OkHttpClient.Builder()
    .cache(cache)
    .build()

// Cache-Control ヘッダーに基づいてキャッシュ
val request = Request.Builder()
    .url("https://api.example.com/data")
    .cacheControl(CacheControl.Builder().maxAge(1, TimeUnit.HOURS).build())
    .build()
```

---

## WebSocket通信

### 1. WebSocketとは

- **双方向通信**: サーバーからクライアントへのプッシュが可能
- **低遅延**: ハンドシェイク後は軽量なフレーム交換
- **用途**: チャット、リアルタイム通知、ゲーム

### 2. WebSocketのライフサイクル

```
1. HTTPでハンドシェイク
   Client → Server: Upgrade: websocket
   Server → Client: 101 Switching Protocols

2. WebSocket接続確立

3. メッセージ交換
   Client ←→ Server: テキスト/バイナリフレーム

4. クローズ
   Client/Server → Close Frame
```

### 3. OkHttp での WebSocket 実装

```kotlin
class WebSocketManager(private val url: String) {
    private val client = OkHttpClient()
    private var webSocket: WebSocket? = null

    fun connect() {
        val request = Request.Builder()
            .url(url)
            .build()

        webSocket = client.newWebSocket(request, object : WebSocketListener() {
            override fun onOpen(webSocket: WebSocket, response: Response) {
                Log.d("WebSocket", "Connected")
                // 接続成功
            }

            override fun onMessage(webSocket: WebSocket, text: String) {
                Log.d("WebSocket", "Received: $text")
                // メッセージ受信
                handleMessage(text)
            }

            override fun onMessage(webSocket: WebSocket, bytes: ByteString) {
                Log.d("WebSocket", "Received bytes: ${bytes.hex()}")
                // バイナリメッセージ受信
            }

            override fun onClosing(webSocket: WebSocket, code: Int, reason: String) {
                webSocket.close(1000, null)
                Log.d("WebSocket", "Closing: $code / $reason")
            }

            override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
                Log.e("WebSocket", "Error: ${t.message}")
                // エラーハンドリング
            }
        })
    }

    fun sendMessage(message: String) {
        webSocket?.send(message)
    }

    fun disconnect() {
        webSocket?.close(1000, "Goodbye")
    }

    private fun handleMessage(message: String) {
        // メッセージ処理
    }
}

// 使用例
val wsManager = WebSocketManager("wss://echo.websocket.org")
wsManager.connect()
wsManager.sendMessage("Hello, WebSocket!")
```

### 4. 再接続の実装

```kotlin
class ReconnectingWebSocket(private val url: String) {
    private var reconnectAttempts = 0
    private val maxReconnectAttempts = 5
    private val reconnectDelay = 5000L  // 5秒

    private val handler = Handler(Looper.getMainLooper())

    fun connect() {
        // WebSocket接続
    }

    private fun scheduleReconnect() {
        if (reconnectAttempts < maxReconnectAttempts) {
            handler.postDelayed({
                reconnectAttempts++
                connect()
            }, reconnectDelay * reconnectAttempts)
        }
    }

    private fun onConnected() {
        reconnectAttempts = 0
    }
}
```

---

## ネットワークセキュリティ

### 1. HTTPS の強制

Android 9以降、デフォルトでHTTPSのみが許可されます。

#### Network Security Configuration:

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <!-- すべてのHTTP通信を禁止 -->
    <base-config cleartextTrafficPermitted="false" />

    <!-- 開発環境のみHTTPを許可 -->
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">10.0.2.2</domain>  <!-- エミュレータのlocalhost -->
        <domain includeSubdomains="true">localhost</domain>
    </domain-config>
</network-security-config>
```

```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
```

### 2. 証明書のピンニング

特定の証明書のみを信頼することで、中間者攻撃を防ぎます。

```xml
<network-security-config>
    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2025-01-01">
            <pin digest="SHA-256">base64EncodedPublicKeyHash==</pin>
            <!-- バックアップピン -->
            <pin digest="SHA-256">backupKeyHash==</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

OkHttpでのピンニング:

```kotlin
val certificatePinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(certificatePinner)
    .build()
```

### 3. リクエストの署名

APIリクエストにHMAC署名を追加:

```kotlin
fun generateSignature(data: String, secretKey: String): String {
    val mac = Mac.getInstance("HmacSHA256")
    val secretKeySpec = SecretKeySpec(secretKey.toByteArray(), "HmacSHA256")
    mac.init(secretKeySpec)
    val hash = mac.doFinal(data.toByteArray())
    return Base64.encodeToString(hash, Base64.NO_WRAP)
}

val interceptor = Interceptor { chain ->
    val original = chain.request()
    val signature = generateSignature(original.url.toString(), SECRET_KEY)

    val request = original.newBuilder()
        .addHeader("X-Signature", signature)
        .build()

    chain.proceed(request)
}
```

---

## ネットワーク接続の管理

### 1. 接続状態の確認

```kotlin
class NetworkManager(private val context: Context) {
    private val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager

    fun isNetworkAvailable(): Boolean {
        val network = connectivityManager.activeNetwork ?: return false
        val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return false

        return capabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI) ||
               capabilities.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR) ||
               capabilities.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET)
    }

    fun getNetworkType(): String {
        val network = connectivityManager.activeNetwork ?: return "None"
        val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return "None"

        return when {
            capabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI) -> "Wi-Fi"
            capabilities.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR) -> "Cellular"
            capabilities.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET) -> "Ethernet"
            else -> "Unknown"
        }
    }
}
```

### 2. ネットワーク変更の監視

```kotlin
class NetworkCallback(private val onNetworkAvailable: () -> Unit, private val onNetworkLost: () -> Unit) : ConnectivityManager.NetworkCallback() {

    override fun onAvailable(network: Network) {
        onNetworkAvailable()
    }

    override fun onLost(network: Network) {
        onNetworkLost()
    }
}

// 登録
val networkRequest = NetworkRequest.Builder()
    .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
    .build()

val callback = NetworkCallback(
    onNetworkAvailable = { Log.d("Network", "Available") },
    onNetworkLost = { Log.d("Network", "Lost") }
)

connectivityManager.registerNetworkCallback(networkRequest, callback)

// 解除
connectivityManager.unregisterNetworkCallback(callback)
```

### 3. データセーバーモードの確認

```kotlin
fun isDataSaverEnabled(): Boolean {
    val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    return connectivityManager.restrictBackgroundStatus == ConnectivityManager.RESTRICT_BACKGROUND_STATUS_ENABLED
}
```

### 4. Wi-Fi と モバイルデータの使い分け

```kotlin
fun isWifiConnected(): Boolean {
    val network = connectivityManager.activeNetwork ?: return false
    val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return false
    return capabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI)
}

// Wi-Fi接続時のみ大容量データをダウンロード
if (isWifiConnected()) {
    downloadLargeFile()
} else {
    showWifiRequiredDialog()
}
```

### 5. ネットワークトラフィックの監視

```kotlin
val uid = android.os.Process.myUid()
val txBytes = TrafficStats.getUidTxBytes(uid)  // 送信バイト数
val rxBytes = TrafficStats.getUidRxBytes(uid)  // 受信バイト数

Log.d("Traffic", "Sent: ${txBytes / 1024}KB, Received: ${rxBytes / 1024}KB")
```

---

## まとめ

Androidのネットワーク通信の主要ポイント:

1. **プロトコル**:
   - TCP: 信頼性の高い接続
   - UDP: 低遅延のコネクションレス通信
   - TLS: 暗号化通信

2. **HTTP通信**:
   - OkHttp、Retrofitが推奨
   - HTTP/2、HTTP/3のサポート

3. **WebSocket**:
   - 双方向リアルタイム通信
   - 再接続の実装が重要

4. **セキュリティ**:
   - HTTPSの強制
   - 証明書ピンニング
   - Network Security Configuration

5. **接続管理**:
   - ネットワーク状態の監視
   - データセーバーモードへの対応

次のドキュメントでは、**UIレンダリングとライフサイクル**について詳しく解説します。
