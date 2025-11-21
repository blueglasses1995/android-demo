# 4. AndroidのUIレンダリングとライフサイクル

## 概要

このドキュメントでは、AndroidのUIレンダリングシステム、コンポーネントのライフサイクル、画面描画の仕組みを詳しく解説します。

## 目次

1. [Androidのディスプレイシステム](#androidのディスプレイシステム)
2. [Viewシステムの基礎](#viewシステムの基礎)
3. [レンダリングパイプライン](#レンダリングパイプライン)
4. [Activityのライフサイクル](#activityのライフサイクル)
5. [Fragmentのライフサイクル](#fragmentのライフサイクル)
6. [Jetpack Compose](#jetpack-compose)
7. [パフォーマンス最適化](#パフォーマンス最適化)

---

## Androidのディスプレイシステム

### 1. SurfaceFlinger

**SurfaceFlinger**は、Androidのコンポジターです。

#### 役割:
- 各アプリのSurfaceを受け取る
- レイヤーを合成
- フレームバッファに出力
- ハードウェアコンポジション(HWC)を利用

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   App 1     │  │   App 2     │  │ Status Bar  │
│  Surface    │  │  Surface    │  │  Surface    │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────┬───────┴────────┬───────┘
                │                │
         ┌──────▼────────────────▼──────┐
         │    SurfaceFlinger             │
         │  (Layer Composition)          │
         └──────┬────────────────────────┘
                │
         ┌──────▼────────────────────────┐
         │   Hardware Composer (HWC)     │
         └──────┬────────────────────────┘
                │
         ┌──────▼────────────────────────┐
         │   Frame Buffer → Display      │
         └───────────────────────────────┘
```

### 2. VSync(Vertical Synchronization)

- **リフレッシュレート**: 60Hz(16.67ms)、90Hz(11.11ms)、120Hz(8.33ms)
- **VSync信号**: ディスプレイが新しいフレームを受け入れる準備ができたことを通知
- **Project Butter**: VSyncに同期してフレームを生成(Android 4.1以降)

#### Triple Buffering:

```
Frame 1: App → GPU → Render
Frame 2: App → GPU → Render (並行)
Frame 3: App → GPU → Render (並行)

VSync発生時に、完成したフレームを表示
```

### 3. Choreographer

アプリケーション側でVSyncを処理する仕組み:

```kotlin
Choreographer.getInstance().postFrameCallback { frameTimeNanos ->
    // VSyncごとに呼ばれる
    performAnimation(frameTimeNanos)

    // 次のフレームを予約
    Choreographer.getInstance().postFrameCallback(this)
}
```

---

## Viewシステムの基礎

### 1. Viewツリー

AndroidのUIは、Viewの階層構造(ツリー)で表現されます:

```
Window
  └─ DecorView
      ├─ TitleBar
      └─ ContentView (android.R.id.content)
          └─ Your Layout (setContentView()で指定)
              ├─ LinearLayout
              │   ├─ TextView
              │   └─ Button
              └─ RecyclerView
```

### 2. View と ViewGroup

#### View:
- UI要素の基本クラス
- TextView、Button、ImageView など

#### ViewGroup:
- 複数のViewを含むコンテナ
- LinearLayout、RelativeLayout、ConstraintLayout など

### 3. Viewの測定・配置・描画

Viewツリーは、以下の3つのフェーズで処理されます:

#### 1. Measure(測定):
- 各Viewのサイズを決定
- `onMeasure()`メソッドで実装
- `MeasureSpec`: 親からの制約

```kotlin
override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
    val desiredWidth = 100
    val desiredHeight = 100

    val widthMode = MeasureSpec.getMode(widthMeasureSpec)
    val widthSize = MeasureSpec.getSize(widthMeasureSpec)

    val width = when (widthMode) {
        MeasureSpec.EXACTLY -> widthSize  // match_parent, 固定値
        MeasureSpec.AT_MOST -> min(desiredWidth, widthSize)  // wrap_content
        else -> desiredWidth
    }

    setMeasuredDimension(width, height)
}
```

#### 2. Layout(配置):
- 各Viewの位置を決定
- `onLayout()`メソッドで実装

```kotlin
override fun onLayout(changed: Boolean, left: Int, top: Int, right: Int, bottom: Int) {
    // 子Viewの配置
    for (i in 0 until childCount) {
        val child = getChildAt(i)
        child.layout(childLeft, childTop, childRight, childBottom)
    }
}
```

#### 3. Draw(描画):
- 実際に画面に描画
- `onDraw()`メソッドで実装

```kotlin
override fun onDraw(canvas: Canvas) {
    super.onDraw(canvas)

    // 背景
    canvas.drawColor(Color.WHITE)

    // 図形
    val paint = Paint().apply {
        color = Color.BLUE
        style = Paint.Style.FILL
    }
    canvas.drawCircle(centerX, centerY, radius, paint)

    // テキスト
    val textPaint = Paint().apply {
        color = Color.BLACK
        textSize = 48f
    }
    canvas.drawText("Hello", x, y, textPaint)
}
```

### 4. 再描画のトリガー

```kotlin
// Viewの再描画をリクエスト(メインスレッドから)
view.invalidate()

// バックグラウンドスレッドから
view.postInvalidate()

// レイアウトの再計算をリクエスト
view.requestLayout()
```

---

## レンダリングパイプライン

### 1. ハードウェアアクセラレーション

Android 3.0以降、デフォルトで有効です。

#### ソフトウェアレンダリング:
- CPUで描画
- 遅い

#### ハードウェアレンダリング:
- GPUで描画
- OpenGL ES / Vulkan
- Display List を生成

### 2. RenderThread

Android 5.0以降、UIスレッドとは別のスレッドで描画処理を実行します。

```
UI Thread:
  - View階層の更新
  - Display Listの記録
  - アニメーションの状態更新

RenderThread:
  - Display Listの実行
  - OpenGL描画コマンドの発行
  - GPUへの送信
```

これにより、UIスレッドがブロックされても、アニメーションがスムーズに続きます。

### 3. レンダリングフロー

```
1. VSync信号を受信

2. Input イベント処理(タッチなど)

3. Animation 更新

4. Measure → Layout → Draw
   - Display List生成(UI Thread)

5. RenderThread:
   - Display List実行
   - OpenGL描画
   - GPU送信

6. SurfaceFlingerに通知

7. 画面表示
```

### 4. 16ms ルール

60fpsを維持するには、1フレームを16ms以内で処理する必要があります:

- 16msを超えると、フレームドロップ(カクつき)
- Systrace、GPU Profilerで解析

---

## Activityのライフサイクル

### 1. ライフサイクルメソッド

```kotlin
class MyActivity : AppCompatActivity() {

    // 1. 作成時
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // 初期化処理
        // ViewModelの取得、UIの設定
    }

    // 2. 表示直前
    override fun onStart() {
        super.onStart()
        // アニメーション開始
        // BroadcastReceiver登録
    }

    // 3. フォアグラウンド
    override fun onResume() {
        super.onResume()
        // センサーリスナー登録
        // カメラの開始
    }

    // 4. バックグラウンドへ
    override fun onPause() {
        super.onPause()
        // センサーリスナー解除
        // カメラの停止
        // データの一時保存
    }

    // 5. 非表示
    override fun onStop() {
        super.onStop()
        // アニメーション停止
        // BroadcastReceiver解除
    }

    // 6. 破棄
    override fun onDestroy() {
        super.onDestroy()
        // リソースの解放
        // リスナーの解除
    }

    // 状態の保存
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putString("key", "value")
    }

    // 状態の復元
    override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        val value = savedInstanceState.getString("key")
    }
}
```

### 2. ライフサイクルの遷移

```
[起動]
  onCreate() → onStart() → onResume()
           ↓
  [実行中 - Foreground]
           ↓
  [別のActivityが前面に]
  onPause() → onStop()
           ↓
  [戻る]
  onRestart() → onStart() → onResume()
           ↓
  [終了]
  onPause() → onStop() → onDestroy()
```

### 3. 設定変更時の挙動

画面回転、言語変更などで、Activityが再作成されます:

```
onPause() → onStop() → onDestroy()
  → onCreate() → onStart() → onResume()
```

#### 再作成を防ぐ:

```xml
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden" />
```

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    // 手動で対応
}
```

### 4. Lifecycle-Aware Components

```kotlin
class MyObserver : LifecycleObserver {

    @OnLifecycleEvent(Lifecycle.Event.ON_START)
    fun onStart() {
        // Activityのstart時に自動実行
    }

    @OnLifecycleEvent(Lifecycle.Event.ON_STOP)
    fun onStop() {
        // Activityのstop時に自動実行
    }
}

// Activityで登録
lifecycle.addObserver(MyObserver())
```

---

## Fragmentのライフサイクル

### 1. Fragmentのライフサイクルメソッド

```kotlin
class MyFragment : Fragment() {

    // 1. Fragmentの作成
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 引数の取得
        // ViewModelの初期化
    }

    // 2. Viewの作成
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        return inflater.inflate(R.layout.fragment_my, container, false)
    }

    // 3. Viewの初期化
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // View要素の取得
        // リスナーの設定
    }

    // 4. ActivityのonCreate完了
    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)
        // (非推奨: onViewCreated を使用)
    }

    // 5. 表示開始
    override fun onStart() {
        super.onStart()
    }

    // 6. フォアグラウンド
    override fun onResume() {
        super.onResume()
    }

    // 7. バックグラウンド
    override fun onPause() {
        super.onPause()
    }

    // 8. 非表示
    override fun onStop() {
        super.onStop()
    }

    // 9. Viewの破棄
    override fun onDestroyView() {
        super.onDestroyView()
        // View参照のクリア
    }

    // 10. Fragmentの破棄
    override fun onDestroy() {
        super.onDestroy()
        // リソースの解放
    }
}
```

### 2. Fragment と Activity のライフサイクル

```
Activity.onCreate()
  Fragment.onCreate()
  Fragment.onCreateView()
  Fragment.onViewCreated()
  Fragment.onActivityCreated()
Activity.onStart()
  Fragment.onStart()
Activity.onResume()
  Fragment.onResume()

[実行中]

Activity.onPause()
  Fragment.onPause()
Activity.onStop()
  Fragment.onStop()
Activity.onDestroy()
  Fragment.onDestroyView()
  Fragment.onDestroy()
```

### 3. FragmentのTransaction

```kotlin
supportFragmentManager.commit {
    setReorderingAllowed(true)
    add(R.id.fragment_container, MyFragment())
    addToBackStack("tag")
}

// 置き換え
supportFragmentManager.commit {
    replace(R.id.fragment_container, AnotherFragment())
    addToBackStack(null)
}

// 削除
supportFragmentManager.commit {
    remove(fragment)
}
```

---

## Jetpack Compose

### 1. Composeとは

Jetpack Composeは、宣言的UIツールキットです。

#### 従来のView:
- 命令的(Imperative)
- XMLでレイアウト定義
- findViewByIdでView取得

#### Compose:
- 宣言的(Declarative)
- Kotlinコードで全て記述
- 状態に基づいてUIを自動更新

### 2. Composable関数

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name!")
}

@Composable
fun MyScreen() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        Text("Title", style = MaterialTheme.typography.headlineMedium)
        Spacer(modifier = Modifier.height(8.dp))
        Button(onClick = { /* ... */ }) {
            Text("Click Me")
        }
    }
}
```

### 3. 状態管理

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }

    Column {
        Text("Count: $count")
        Button(onClick = { count++ }) {
            Text("Increment")
        }
    }
}
```

状態が変わると、自動的に再コンポーズ(再描画)されます。

### 4. Composeのライフサイクル

Composeには、従来のライフサイクルメソッドはありません。代わりに:

```kotlin
@Composable
fun MyComposable() {
    // コンポーズ時に実行
    DisposableEffect(Unit) {
        // 初回のみ実行(onCreate相当)
        val listener = setupListener()

        onDispose {
            // クリーンアップ(onDestroy相当)
            listener.remove()
        }
    }

    // 状態変化時に実行
    LaunchedEffect(key) {
        // keyが変わるたびに実行
        fetchData(key)
    }
}
```

### 5. Composeのレンダリング

Composeは、3つのフェーズで動作します:

```
1. Composition:
   - Composable関数を実行
   - UIツリーを構築

2. Layout:
   - 各要素のサイズと位置を決定

3. Drawing:
   - Canvasに描画
```

再コンポーズは、変更があった部分のみ実行されます(最適化)。

---

## パフォーマンス最適化

### 1. レイアウトの最適化

#### 深いViewツリーを避ける:

```xml
<!-- NG: 深いネスト -->
<LinearLayout>
    <RelativeLayout>
        <FrameLayout>
            <LinearLayout>
                <TextView />
            </LinearLayout>
        </FrameLayout>
    </RelativeLayout>
</LinearLayout>

<!-- OK: ConstraintLayoutでフラット化 -->
<ConstraintLayout>
    <TextView />
</ConstraintLayout>
```

#### ViewStub:

```xml
<!-- 必要になるまでInflateしない -->
<ViewStub
    android:id="@+id/stub"
    android:layout="@layout/expensive_layout" />
```

```kotlin
val stub = findViewById<ViewStub>(R.id.stub)
stub.inflate()  // 必要時のみ
```

### 2. RecyclerViewの最適化

```kotlin
recyclerView.apply {
    // ViewHolderのリサイクル
    setHasFixedSize(true)
    setItemViewCacheSize(20)

    // プリフェッチ
    (layoutManager as LinearLayoutManager).apply {
        initialPrefetchItemCount = 4
    }
}

// DiffUtilで差分更新
class MyDiffCallback(
    private val oldList: List<Item>,
    private val newList: List<Item>
) : DiffUtil.Callback() {
    override fun areItemsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition].id == newList[newItemPosition].id
    }

    override fun areContentsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition] == newList[newItemPosition]
    }
}

val diffResult = DiffUtil.calculateDiff(MyDiffCallback(oldList, newList))
diffResult.dispatchUpdatesTo(adapter)
```

### 3. 画像の最適化

```kotlin
// Glide
Glide.with(context)
    .load(imageUrl)
    .placeholder(R.drawable.placeholder)
    .error(R.drawable.error)
    .diskCacheStrategy(DiskCacheStrategy.ALL)
    .into(imageView)

// Coil (Compose)
AsyncImage(
    model = imageUrl,
    contentDescription = null,
    modifier = Modifier.size(200.dp)
)
```

### 4. オーバードロー(Overdraw)の削減

- 背景を重複して描画しない
- 不要な背景を削除

```xml
<!-- windowBackgroundがある場合、Viewの背景は不要 -->
<LinearLayout
    android:background="@null">  <!-- 削除 -->
```

Developer Optionsで「Debug GPU Overdraw」を有効にして確認。

### 5. メモリリークの防止

```kotlin
// NG: Activityへの参照を保持
class MyAsyncTask(private val activity: Activity) : AsyncTask<...>() {
    // activityがメモリリークする
}

// OK: WeakReferenceを使用
class MyAsyncTask(activity: Activity) : AsyncTask<...>() {
    private val activityRef = WeakReference(activity)

    override fun doInBackground(...) {
        val activity = activityRef.get() ?: return
        // ...
    }
}
```

### 6. ProfilerとDebugging

Android Studioのツール:
- **Layout Inspector**: Viewツリーの確認
- **CPU Profiler**: CPU使用率の解析
- **Memory Profiler**: メモリ使用量、リークの検出
- **Network Profiler**: ネットワーク通信の監視

---

## まとめ

AndroidのUIレンダリングとライフサイクルの主要ポイント:

1. **ディスプレイシステム**:
   - SurfaceFlinger がレイヤーを合成
   - VSync に同期してフレーム生成

2. **Viewシステム**:
   - Measure → Layout → Draw の3フェーズ
   - ハードウェアアクセラレーション

3. **ライフサイクル**:
   - Activity: onCreate → onStart → onResume
   - Fragment: より細かいライフサイクル

4. **Jetpack Compose**:
   - 宣言的UI
   - 状態ベースの再コンポーズ

5. **パフォーマンス**:
   - レイアウトの最適化
   - RecyclerViewの効率的な使用
   - オーバードローの削減

次のドキュメントでは、**認証認可とアカウント管理**について詳しく解説します。
