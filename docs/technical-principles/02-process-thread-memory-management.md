# 2. Androidのプロセス・スレッド・メモリ管理

## 概要

このドキュメントでは、Androidにおけるプロセスとスレッドの管理、メモリ管理、ストレージ管理の技術的原理を詳しく解説します。

## 目次

1. [Androidのプロセスモデル](#androidのプロセスモデル)
2. [プロセスの優先度とライフサイクル](#プロセスの優先度とライフサイクル)
3. [プロセス間通信(IPC)](#プロセス間通信ipc)
4. [スレッド管理](#スレッド管理)
5. [メモリ管理](#メモリ管理)
6. [ストレージ管理](#ストレージ管理)

---

## Androidのプロセスモデル

### 1. プロセスの基本

Androidでは、各アプリケーションは独立したLinuxプロセスとして実行されます。

#### プロセスの特徴:

- **1アプリ = 1プロセス**(通常)
  - 各プロセスは独自のDalvik/ART仮想マシンインスタンスを持つ
  - プロセスIDで識別される

- **サンドボックス化**:
  - 各アプリは固有のLinux User ID(UID)を持つ
  - ファイルシステムレベルでアプリ間が分離
  - デフォルトでは他のアプリのデータにアクセスできない

- **複数プロセス構成**:
  - 1つのアプリが複数プロセスを持つことも可能
  - `AndroidManifest.xml`で`android:process`属性を指定

```xml
<!-- 別プロセスで実行されるService -->
<service
    android:name=".MyService"
    android:process=":remote" />
```

### 2. システムプロセス

Androidには、アプリプロセス以外にも重要なシステムプロセスが存在します:

#### 主要なシステムプロセス:

1. **init** (PID 1):
   - すべてのプロセスの親
   - システム起動時に最初に実行
   - `init.rc`スクリプトに基づいてサービスを起動

2. **zygote**:
   - アプリプロセスのテンプレート
   - 事前に共通ライブラリをロード
   - `fork()`で新しいアプリプロセスを生成
   - 起動時間の短縮

3. **system_server**:
   - Androidの中核となるシステムサービスを実行
   - Activity Manager、Window Manager、Package Managerなど
   - zygoteからforkされる

4. **surfaceflinger**:
   - 画面表示を管理
   - 各アプリのSurfaceを合成してディスプレイに出力

5. **mediaserver**:
   - メディア再生、録音を管理
   - カメラサービス

### 3. プロセスの起動フロー

```
1. ユーザーがアプリアイコンをタップ
         ↓
2. Launcher → Activity Manager Service(AMS)
         ↓
3. AMS: プロセスが存在するか確認
         ↓
4. (存在しない場合)AMS → zygote にプロセス生成を要求
         ↓
5. zygote: fork()で新しいプロセスを生成
         ↓
6. 新プロセス: ActivityThread.main()を実行
         ↓
7. ActivityThread: Application、Activityを初期化
         ↓
8. Activity.onCreate()が呼ばれる
```

---

## プロセスの優先度とライフサイクル

Androidは、メモリが不足すると優先度の低いプロセスを終了します。

### 1. プロセスの優先度レベル

優先度が高い順に:

#### 1. **Foreground Process**(最優先):
以下のいずれかを満たすプロセス:
- ユーザーが操作中のActivity(`onResume()`状態)
- 実行中のBroadcastReceiver(`onReceive()`実行中)
- 実行中のService(`onCreate()`、`onStart()`、`onDestroy()`実行中)

#### 2. **Visible Process**:
- 画面に表示されているが、フォアグラウンドではないActivity(`onPause()`状態)
- `startForeground()`で起動されたForeground Service
  - 通知を表示する必要がある

#### 3. **Service Process**:
- `startService()`で起動された、バックグラウンドで動作するService
- 音楽再生、ファイルダウンロードなど

#### 4. **Cached Process**:
- 現在必要とされていないプロセス
- LRU(Least Recently Used)リストで管理
- メモリ不足時に最初に終了される

#### 5. **Empty Process**:
- コンポーネントを一切実行していないプロセス
- 次回起動の高速化のためにキャッシュされている

### 2. Low Memory Killer (LMK)

メモリが不足すると、Linuxカーネルの**Low Memory Killer**が動作します:

#### 動作原理:

1. 各プロセスに**OOM Adjustment**値が割り当てられる
   - 優先度が低いほど値が大きい
   - -17(絶対に終了しない)〜 15(最初に終了)

2. メモリ使用量が閾値を超えると、OOM Adjustment値が大きいプロセスから終了

3. プロセスが終了しても、**アプリは終了していない**:
   - Activityの状態は保存される(`onSaveInstanceState()`)
   - ユーザーが戻ると、プロセスが再生成され、状態が復元される

### 3. プロセスのライフサイクル管理

アプリ開発者は、プロセスが突然終了する可能性を考慮する必要があります:

```kotlin
class MyActivity : AppCompatActivity() {
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        // 重要なデータを保存
        outState.putString("key", "value")
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState != null) {
            // 復元
            val value = savedInstanceState.getString("key")
        }
    }
}
```

---

## プロセス間通信(IPC)

Androidアプリは、セキュリティのために独立したプロセスで動作しますが、プロセス間でデータをやり取りする必要があります。

### 1. Binder

**Binder**は、Androidにおける高速なIPCメカニズムです。

#### Binderの特徴:

- **Linuxカーネルのドライバー**(`/dev/binder`)
- **参照カウント**: オブジェクトの生存期間管理
- **セキュリティ**: 呼び出し元のUID/PIDを検証
- **同期/非同期呼び出し**

#### Binderの仕組み:

```
┌─────────────┐          ┌──────────────┐
│  Client     │          │   Server     │
│  Process    │          │   Process    │
├─────────────┤          ├──────────────┤
│ Proxy       │          │ Stub         │
│  (IBinder)  │          │  (IBinder)   │
└──────┬──────┘          └──────▲───────┘
       │                        │
       └────────┬───────────────┘
                │
         ┌──────▼──────┐
         │   Binder    │
         │   Driver    │
         │  (Kernel)   │
         └─────────────┘
```

- **Client**: メソッドを呼び出す側(Proxyオブジェクト経由)
- **Server**: 実際の処理を行う側(Stubで受け取る)
- **Binder Driver**: カーネル空間でデータをやり取り

### 2. AIDL (Android Interface Definition Language)

Binderを簡単に使用するための仕組みです。

#### AIDL ファイルの例:

```java
// IMyService.aidl
package com.example.myapp;

interface IMyService {
    int add(int a, int b);
    String getMessage();
}
```

ビルド時に、自動的にStub、Proxyクラスが生成されます。

#### サーバー側の実装:

```kotlin
class MyService : Service() {
    private val binder = object : IMyService.Stub() {
        override fun add(a: Int, b: Int): Int {
            return a + b
        }

        override fun getMessage(): String {
            return "Hello from service"
        }
    }

    override fun onBind(intent: Intent?): IBinder {
        return binder
    }
}
```

#### クライアント側:

```kotlin
val connection = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
        val myService = IMyService.Stub.asInterface(service)
        val result = myService.add(5, 3)  // IPCでメソッド呼び出し
    }

    override fun onServiceDisconnected(name: ComponentName?) {}
}

bindService(Intent(this, MyService::class.java), connection, Context.BIND_AUTO_CREATE)
```

### 3. その他のIPC手段

#### Intent:
- 軽量なデータ受け渡し
- Activity、Service、BroadcastReceiverの起動に使用

#### Content Provider:
- データベースへのアクセスを提供
- 他のアプリと構造化データを共有

#### Messenger:
- Handlerベースの軽量IPC
- シンプルなメッセージ交換に適している

---

## スレッド管理

Androidアプリは、マルチスレッドで動作します。

### 1. メインスレッド(UIスレッド)

- **すべてのUI操作はメインスレッドで実行する必要がある**
- **時間のかかる処理をメインスレッドで実行してはいけない**
  - ANR(Application Not Responding)が発生
  - 5秒以上応答がないとダイアログが表示される

### 2. バックグラウンドスレッド

時間のかかる処理(ネットワーク通信、データベースアクセスなど)は、バックグラウンドスレッドで実行します。

#### Kotlinコルーチン(推奨):

```kotlin
class MyViewModel : ViewModel() {
    fun loadData() {
        viewModelScope.launch {
            // バックグラウンドで実行
            val data = withContext(Dispatchers.IO) {
                fetchFromNetwork()
            }
            // メインスレッドで実行
            updateUI(data)
        }
    }
}
```

#### ディスパッチャー:
- **Dispatchers.Main**: メインスレッド
- **Dispatchers.IO**: I/O処理(ネットワーク、ファイル)
- **Dispatchers.Default**: CPU集約的な処理
- **Dispatchers.Unconfined**: 呼び出し元のスレッド

#### 従来の方法:

```kotlin
// Thread
Thread {
    val data = fetchFromNetwork()
    runOnUiThread {
        updateUI(data)
    }
}.start()

// AsyncTask (非推奨)
class MyAsyncTask : AsyncTask<Void, Void, String>() {
    override fun doInBackground(vararg params: Void?): String {
        return fetchFromNetwork()
    }

    override fun onPostExecute(result: String) {
        updateUI(result)
    }
}
```

### 3. Handler と Looper

Androidのスレッド間通信の基盤です。

#### 仕組み:

```
┌──────────────────────────────┐
│  Thread                      │
│  ┌────────────────────────┐  │
│  │  Looper                │  │
│  │  ┌──────────────────┐  │  │
│  │  │  MessageQueue    │  │  │
│  │  │  [Msg][Msg][Msg] │  │  │
│  │  └──────────────────┘  │  │
│  └────────────────────────┘  │
│           ▲                  │
│           │ Handler.post()   │
│  ┌────────┴────────┐         │
│  │  Handler        │         │
│  └─────────────────┘         │
└──────────────────────────────┘
```

- **Looper**: メッセージループを管理
- **MessageQueue**: メッセージを保持
- **Handler**: メッセージを送信・処理

```kotlin
val handler = Handler(Looper.getMainLooper())
handler.post {
    // メインスレッドで実行
}

handler.postDelayed({
    // 1秒後に実行
}, 1000)
```

### 4. WorkManager

バックグラウンドタスクの推奨方法です。

```kotlin
val workRequest = OneTimeWorkRequestBuilder<MyWorker>()
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .build()
    )
    .build()

WorkManager.getInstance(context).enqueue(workRequest)
```

---

## メモリ管理

### 1. Androidのメモリ構造

各アプリプロセスには、以下のメモリ領域があります:

```
┌─────────────────────────────┐
│  Java/Kotlin Heap           │  ← Garbage Collection対象
│  (オブジェクト、配列)        │
├─────────────────────────────┤
│  Native Heap                │  ← C/C++のmalloc()
├─────────────────────────────┤
│  Stack                      │  ← 関数呼び出し、ローカル変数
├─────────────────────────────┤
│  Code (DEX/OAT)             │  ← アプリのコード
├─────────────────────────────┤
│  Graphics (EGL/GL)          │  ← GPU メモリ
├─────────────────────────────┤
│  Other (Ashmem, etc.)       │
└─────────────────────────────┘
```

### 2. ヒープメモリの上限

- 各アプリには**ヒープメモリの上限**がある
- デバイスによって異なる(通常 128MB〜512MB)
- 上限を超えると**OutOfMemoryError**が発生

```kotlin
val runtime = Runtime.getRuntime()
val maxMemory = runtime.maxMemory() / 1024 / 1024  // MB
val usedMemory = (runtime.totalMemory() - runtime.freeMemory()) / 1024 / 1024
Log.d("Memory", "Max: ${maxMemory}MB, Used: ${usedMemory}MB")
```

### 3. ガベージコレクション(GC)

ARTは、自動的に不要なオブジェクトを回収します。

#### GCのトリガー:
- ヒープメモリがいっぱいになった
- 明示的な呼び出し: `System.gc()`(非推奨)

#### GCの種類:
- **Concurrent GC**: アプリの実行を止めずに動作
- **Partial GC**: Young Generationのみ
- **Full GC**: すべてのヒープ

#### メモリリークの防止:

```kotlin
// NG: Activityへの参照を保持し続ける
class MyManager {
    companion object {
        var activity: Activity? = null  // メモリリーク!
    }
}

// OK: WeakReferenceを使用
class MyManager {
    companion object {
        var activityRef: WeakReference<Activity>? = null
    }
}

// OK: Application Contextを使用
class MyManager(private val context: Context) {
    // Activityではなく、ApplicationContext を渡す
}
```

### 4. メモリ使用量の最適化

#### Bitmap の最適化:

```kotlin
// サイズを指定してデコード
val options = BitmapFactory.Options().apply {
    inJustDecodeBounds = true  // サイズのみ取得
}
BitmapFactory.decodeResource(resources, R.drawable.large_image, options)

// サンプリング
options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight)
options.inJustDecodeBounds = false
val bitmap = BitmapFactory.decodeResource(resources, R.drawable.large_image, options)
```

#### メモリキャッシュ:

```kotlin
val maxMemory = (Runtime.getRuntime().maxMemory() / 1024).toInt()
val cacheSize = maxMemory / 8

val memoryCache = object : LruCache<String, Bitmap>(cacheSize) {
    override fun sizeOf(key: String, bitmap: Bitmap): Int {
        return bitmap.byteCount / 1024
    }
}
```

---

## ストレージ管理

### 1. ストレージの種類

#### 内部ストレージ:
- アプリ専用のプライベートストレージ
- パス: `/data/data/<package-name>/`
- アンインストール時に削除される

```kotlin
// ファイル書き込み
val file = File(filesDir, "myfile.txt")
file.writeText("Hello, World!")

// 読み込み
val content = file.readText()
```

#### 外部ストレージ:
- 共有ストレージ
- Android 10以降は**Scoped Storage**が導入
- パス: `/sdcard/` または `/storage/emulated/0/`

```kotlin
// Android 10以降: MediaStoreを使用
val contentValues = ContentValues().apply {
    put(MediaStore.Images.Media.DISPLAY_NAME, "myimage.jpg")
    put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
}

val uri = contentResolver.insert(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    contentValues
)

uri?.let {
    contentResolver.openOutputStream(it).use { outputStream →
        // 画像を書き込み
    }
}
```

### 2. Shared Preferences

キー・バリュー形式の軽量データ保存:

```kotlin
val sharedPref = getSharedPreferences("my_prefs", Context.MODE_PRIVATE)

// 保存
sharedPref.edit {
    putString("key", "value")
    putInt("count", 42)
}

// 読み込み
val value = sharedPref.getString("key", "default")
val count = sharedPref.getInt("count", 0)
```

### 3. データベース(Room)

構造化されたデータの保存:

```kotlin
@Entity
data class User(
    @PrimaryKey val id: Int,
    val name: String,
    val email: String
)

@Dao
interface UserDao {
    @Query("SELECT * FROM user")
    fun getAll(): List<User>

    @Insert
    fun insert(user: User)
}

@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}

// 使用
val db = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java, "database-name"
).build()

val users = db.userDao().getAll()
```

### 4. ストレージ容量の管理

```kotlin
val stat = StatFs(filesDir.path)
val availableBytes = stat.availableBytes
val totalBytes = stat.totalBytes

Log.d("Storage", "Available: ${availableBytes / 1024 / 1024}MB")
```

---

## まとめ

Androidのプロセス・スレッド・メモリ管理の主要ポイント:

1. **プロセス**:
   - 1アプリ = 1プロセス(通常)
   - 優先度に基づいてLMKが管理

2. **IPC**:
   - Binderが高速なプロセス間通信を提供

3. **スレッド**:
   - UIスレッドで時間のかかる処理は禁止
   - Kotlinコルーチンが推奨

4. **メモリ**:
   - GCが自動的に管理
   - メモリリークに注意

5. **ストレージ**:
   - 内部ストレージ、外部ストレージ、データベース

次のドキュメントでは、**ネットワークとAPI通信**について詳しく解説します。
