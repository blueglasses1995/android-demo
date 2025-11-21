# 7. プッシュ通知とオフライン動作

## 概要

このドキュメントでは、Androidにおけるプッシュ通知(Firebase Cloud Messaging)の仕組みと、オフライン時のデータ同期・動作の技術的原理を詳しく解説します。

## 目次

1. [Firebase Cloud Messaging (FCM)](#firebase-cloud-messaging-fcm)
2. [通知の表示](#通知の表示)
3. [バックグラウンド処理](#バックグラウンド処理)
4. [オフライン動作の設計](#オフライン動作の設計)
5. [データ同期とキャッシュ戦略](#データ同期とキャッシュ戦略)

---

## Firebase Cloud Messaging (FCM)

### 1. FCMのアーキテクチャ

```
[App Server] → [FCM Server] → [Client App]
                                   ↓
                          [FirebaseMessagingService]
                                   ↓
                            [Notification Display]
```

### 2. FCMのセットアップ

#### build.gradle:

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-messaging-ktx")
}
```

#### AndroidManifest.xml:

```xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

### 3. デバイストークンの取得

```kotlin
FirebaseMessaging.getInstance().token.addOnCompleteListener { task ->
    if (task.isSuccessful) {
        val token = task.result
        Log.d("FCM", "Token: $token")
        // トークンをサーバーに送信
        sendTokenToServer(token)
    }
}
```

### 4. FirebaseMessagingServiceの実装

```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    // トークンが更新されたとき
    override fun onNewToken(token: String) {
        super.onNewToken(token)
        Log.d("FCM", "New token: $token")
        sendTokenToServer(token)
    }

    // メッセージを受信したとき
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)

        Log.d("FCM", "From: ${remoteMessage.from}")

        // データペイロード
        if (remoteMessage.data.isNotEmpty()) {
            Log.d("FCM", "Message data: ${remoteMessage.data}")
            handleDataMessage(remoteMessage.data)
        }

        // 通知ペイロード
        remoteMessage.notification?.let {
            Log.d("FCM", "Notification: ${it.title}, ${it.body}")
            showNotification(it.title, it.body)
        }
    }

    private fun handleDataMessage(data: Map<String, String>) {
        val type = data["type"]
        when (type) {
            "new_message" -> {
                val senderId = data["sender_id"]
                val message = data["message"]
                // メッセージを処理
            }
            "friend_request" -> {
                // フレンドリクエストを処理
            }
        }
    }
}
```

### 5. サーバーからの送信

#### HTTP v1 API (推奨):

```kotlin
// サーバー側 (Kotlin/Spring Boot)
import com.google.firebase.messaging.FirebaseMessaging
import com.google.firebase.messaging.Message
import com.google.firebase.messaging.Notification

fun sendNotification(token: String, title: String, body: String) {
    val message = Message.builder()
        .setToken(token)
        .setNotification(
            Notification.builder()
                .setTitle(title)
                .setBody(body)
                .build()
        )
        .putData("type", "new_message")
        .putData("message_id", "123")
        .build()

    val response = FirebaseMessaging.getInstance().send(message)
    println("Successfully sent message: $response")
}
```

#### トピックへの送信:

```kotlin
// クライアント側: トピックの購読
FirebaseMessaging.getInstance().subscribeToTopic("news")
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            Log.d("FCM", "Subscribed to topic: news")
        }
    }

// サーバー側: トピックに送信
val message = Message.builder()
    .setTopic("news")
    .setNotification(
        Notification.builder()
            .setTitle("Breaking News")
            .setBody("Important update!")
            .build()
    )
    .build()

FirebaseMessaging.getInstance().send(message)
```

---

## 通知の表示

### 1. NotificationChannelの作成 (Android 8.0以降)

```kotlin
fun createNotificationChannel(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val channelId = "default_channel"
        val channelName = "Default Notifications"
        val importance = NotificationManager.IMPORTANCE_HIGH

        val channel = NotificationChannel(channelId, channelName, importance).apply {
            description = "通常の通知"
            enableLights(true)
            lightColor = Color.BLUE
            enableVibration(true)
            vibrationPattern = longArrayOf(0, 500, 200, 500)
        }

        val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        notificationManager.createNotificationChannel(channel)
    }
}
```

### 2. 通知の表示

```kotlin
fun showNotification(context: Context, title: String?, body: String?) {
    val channelId = "default_channel"

    val intent = Intent(context, MainActivity::class.java).apply {
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
        putExtra("from_notification", true)
    }

    val pendingIntent = PendingIntent.getActivity(
        context,
        0,
        intent,
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
    )

    val notification = NotificationCompat.Builder(context, channelId)
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle(title)
        .setContentText(body)
        .setPriority(NotificationCompat.PRIORITY_HIGH)
        .setAutoCancel(true)
        .setContentIntent(pendingIntent)
        .setStyle(NotificationCompat.BigTextStyle().bigText(body))
        .build()

    val notificationManager = NotificationManagerCompat.from(context)
    notificationManager.notify(generateNotificationId(), notification)
}

private fun generateNotificationId(): Int {
    return System.currentTimeMillis().toInt()
}
```

### 3. 拡張通知

#### BigPictureStyle:

```kotlin
val bigPictureStyle = NotificationCompat.BigPictureStyle()
    .bigPicture(bitmap)
    .setBigContentTitle(title)
    .setSummaryText(body)

val notification = NotificationCompat.Builder(context, channelId)
    .setStyle(bigPictureStyle)
    .build()
```

#### アクションボタン:

```kotlin
val replyIntent = Intent(context, ReplyReceiver::class.java)
val replyPendingIntent = PendingIntent.getBroadcast(context, 0, replyIntent, PendingIntent.FLAG_IMMUTABLE)

val notification = NotificationCompat.Builder(context, channelId)
    .addAction(R.drawable.ic_reply, "返信", replyPendingIntent)
    .addAction(R.drawable.ic_archive, "アーカイブ", archivePendingIntent)
    .build()
```

---

## バックグラウンド処理

### 1. WorkManager (推奨)

```kotlin
dependencies {
    implementation("androidx.work:work-runtime-ktx:2.9.0")
}
```

#### OneTimeWorkRequest:

```kotlin
class SyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            syncDataWithServer()
            Result.success()
        } catch (e: Exception) {
            Result.retry()
        }
    }

    private suspend fun syncDataWithServer() {
        // サーバーとデータを同期
    }
}

// 実行
val workRequest = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .setRequiresBatteryNotLow(true)
            .build()
    )
    .build()

WorkManager.getInstance(context).enqueue(workRequest)
```

#### PeriodicWorkRequest:

```kotlin
val periodicWorkRequest = PeriodicWorkRequestBuilder<SyncWorker>(
    15, TimeUnit.MINUTES  // 最小間隔: 15分
)
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build()
    )
    .build()

WorkManager.getInstance(context).enqueue(periodicWorkRequest)
```

### 2. Foreground Service

長時間実行される処理(音楽再生、位置情報追跡など):

```kotlin
class MusicPlayerService : Service() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = createNotification()
        startForeground(NOTIFICATION_ID, notification)

        // 音楽再生処理
        playMusic()

        return START_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    private fun createNotification(): Notification {
        val channelId = "music_channel"
        // Notification作成
    }
}
```

```xml
<!-- AndroidManifest.xml -->
<service
    android:name=".MusicPlayerService"
    android:foregroundServiceType="mediaPlayback" />
```

Android 14以降は、foregroundServiceTypeの指定が必須:
- `dataSync`, `mediaPlayback`, `location`, `camera`, `microphone`, など

---

## オフライン動作の設計

### 1. オフラインファースト設計

```
[UI Layer]
    ↓
[Repository]
    ↓
[Local Database] ←→ [Remote API]
    ↓                    ↓
[Offline Cache]      [Network]
```

### 2. Repositoryパターン

```kotlin
class UserRepository(
    private val userDao: UserDao,
    private val userApi: UserApi
) {
    // オフラインファースト: まずローカルDBから取得
    fun getUser(userId: Int): Flow<User?> = flow {
        // ローカルDBから取得
        val localUser = userDao.getUser(userId)
        emit(localUser)

        // ネットワークから最新データを取得
        try {
            val remoteUser = userApi.getUser(userId)
            // ローカルDBに保存
            userDao.insertUser(remoteUser)
            emit(remoteUser)
        } catch (e: IOException) {
            // オフライン時はローカルデータのみ
        }
    }

    // オフライン時は後で同期
    suspend fun updateUser(user: User) {
        userDao.insertUser(user)

        if (isNetworkAvailable()) {
            try {
                userApi.updateUser(user)
                userDao.markAsSynced(user.id)
            } catch (e: IOException) {
                // 同期失敗をマーク、後で再試行
                userDao.markAsPendingSync(user.id)
            }
        } else {
            userDao.markAsPendingSync(user.id)
        }
    }

    // 未同期データを同期
    suspend fun syncPendingChanges() {
        val pendingUsers = userDao.getPendingSync()
        pendingUsers.forEach { user ->
            try {
                userApi.updateUser(user)
                userDao.markAsSynced(user.id)
            } catch (e: IOException) {
                // 失敗したらマークを維持
            }
        }
    }
}
```

### 3. Conflict Resolution (競合解決)

```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String,
    val updatedAt: Long,  // タイムスタンプ
    val version: Int      // バージョン番号
)

suspend fun resolveConflict(local: User, remote: User): User {
    return when {
        // サーバーが新しい
        remote.updatedAt > local.updatedAt -> remote

        // ローカルが新しい
        local.updatedAt > remote.updatedAt -> {
            // サーバーに送信
            userApi.updateUser(local)
            local
        }

        // タイムスタンプが同じ → バージョン番号で判定
        remote.version > local.version -> remote
        else -> local
    }
}
```

---

## データ同期とキャッシュ戦略

### 1. キャッシュ戦略

#### Cache-First:

```kotlin
suspend fun getData(): Data {
    val cached = cache.get()
    if (cached != null && !cached.isExpired()) {
        return cached
    }

    val fresh = api.getData()
    cache.put(fresh)
    return fresh
}
```

#### Network-First:

```kotlin
suspend fun getData(): Data {
    return try {
        val fresh = api.getData()
        cache.put(fresh)
        fresh
    } catch (e: IOException) {
        cache.get() ?: throw e
    }
}
```

#### Stale-While-Revalidate:

```kotlin
fun getData(): Flow<Data> = flow {
    // キャッシュを即座に返す
    val cached = cache.get()
    if (cached != null) {
        emit(cached)
    }

    // バックグラウンドで更新
    try {
        val fresh = api.getData()
        cache.put(fresh)
        emit(fresh)
    } catch (e: IOException) {
        // ネットワークエラー時はキャッシュのみ
    }
}
```

### 2. Roomでのキャッシュ

```kotlin
@Entity(tableName = "articles")
data class Article(
    @PrimaryKey val id: Int,
    val title: String,
    val content: String,
    val cachedAt: Long = System.currentTimeMillis()
)

@Dao
interface ArticleDao {
    @Query("SELECT * FROM articles WHERE id = :id")
    fun getArticle(id: Int): Flow<Article?>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertArticle(article: Article)

    @Query("DELETE FROM articles WHERE cachedAt < :expireTime")
    suspend fun deleteExpired(expireTime: Long)
}

class ArticleRepository(
    private val articleDao: ArticleDao,
    private val articleApi: ArticleApi
) {
    fun getArticle(id: Int): Flow<Article?> = flow {
        val cached = articleDao.getArticle(id).first()
        if (cached != null && !isExpired(cached)) {
            emit(cached)
        }

        try {
            val fresh = articleApi.getArticle(id)
            articleDao.insertArticle(fresh)
            emit(fresh)
        } catch (e: IOException) {
            if (cached == null) {
                throw e
            }
        }
    }

    private fun isExpired(article: Article): Boolean {
        val cacheLifetime = 30 * 60 * 1000  // 30分
        return System.currentTimeMillis() - article.cachedAt > cacheLifetime
    }
}
```

### 3. データベース同期

#### 差分同期:

```kotlin
data class SyncResponse(
    val lastSyncTime: Long,
    val created: List<Article>,
    val updated: List<Article>,
    val deleted: List<Int>
)

suspend fun syncArticles() {
    val lastSyncTime = preferences.getLastSyncTime()

    val response = articleApi.sync(lastSyncTime)

    // 作成されたアイテム
    articleDao.insertAll(response.created)

    // 更新されたアイテム
    articleDao.updateAll(response.updated)

    // 削除されたアイテム
    articleDao.deleteByIds(response.deleted)

    // 最終同期時刻を保存
    preferences.setLastSyncTime(response.lastSyncTime)
}
```

### 4. オフラインキューの実装

```kotlin
@Entity(tableName = "pending_actions")
data class PendingAction(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val type: ActionType,
    val data: String,  // JSON
    val timestamp: Long = System.currentTimeMillis()
)

enum class ActionType {
    CREATE_ARTICLE,
    UPDATE_ARTICLE,
    DELETE_ARTICLE
}

class SyncManager(
    private val pendingActionDao: PendingActionDao,
    private val articleApi: ArticleApi
) {
    suspend fun queueAction(action: PendingAction) {
        pendingActionDao.insert(action)

        if (isNetworkAvailable()) {
            processPendingActions()
        }
    }

    suspend fun processPendingActions() {
        val actions = pendingActionDao.getAll()

        actions.forEach { action ->
            try {
                when (action.type) {
                    ActionType.CREATE_ARTICLE -> {
                        val article = Json.decodeFromString<Article>(action.data)
                        articleApi.createArticle(article)
                    }
                    ActionType.UPDATE_ARTICLE -> {
                        val article = Json.decodeFromString<Article>(action.data)
                        articleApi.updateArticle(article)
                    }
                    ActionType.DELETE_ARTICLE -> {
                        val articleId = Json.decodeFromString<Int>(action.data)
                        articleApi.deleteArticle(articleId)
                    }
                }

                // 成功したら削除
                pendingActionDao.delete(action)
            } catch (e: IOException) {
                // 失敗したらキューに残す
                Log.e("SyncManager", "Failed to sync action: ${action.id}")
            }
        }
    }
}
```

---

## まとめ

プッシュ通知とオフライン動作の主要ポイント:

1. **FCM**:
   - Firebase Cloud Messagingでプッシュ通知
   - データペイロードと通知ペイロード
   - トピック購読

2. **通知**:
   - NotificationChannelの作成
   - 拡張通知(BigPictureStyle, アクション)

3. **バックグラウンド**:
   - WorkManagerで定期処理
   - Foreground Serviceで長時間処理

4. **オフライン動作**:
   - オフラインファースト設計
   - Repositoryパターン
   - 競合解決

5. **データ同期**:
   - キャッシュ戦略
   - 差分同期
   - オフラインキュー

次のドキュメントでは、**アプリインストールとKotlinランタイム**について詳しく解説します。
