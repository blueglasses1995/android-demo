# Step 2: 最初のAndroidアプリを作成

## 目標

実際にAndroidアプリを作成し、Activityの仕組み、レイアウト、イベント処理を理解する。

## 所要時間

2〜3時間

---

## 1. プロジェクトの作成

### 1.1 新規プロジェクトの作成

1. Android Studio → **File** → **New** → **New Project**
2. テンプレート選択: **Empty Activity**
3. **Next** をクリック
4. プロジェクト設定:
   - **Name**: MyFirstApp
   - **Package name**: com.example.myfirstapp
   - **Save location**: 任意の場所
   - **Language**: Kotlin
   - **Minimum SDK**: API 26 (Android 8.0)
   - **Build configuration language**: Kotlin DSL
5. **Finish** をクリック

### 1.2 プロジェクト構造の理解

```
MyFirstApp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/myfirstapp/
│   │   │   │   └── MainActivity.kt          # メインActivity
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml    # メインレイアウト
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml          # 文字列リソース
│   │   │   │   │   ├── colors.xml           # 色リソース
│   │   │   │   │   └── themes.xml           # テーマ
│   │   │   │   └── drawable/                # 画像リソース
│   │   │   └── AndroidManifest.xml          # アプリマニフェスト
│   └── build.gradle.kts                      # アプリレベルのビルド設定
├── gradle/
├── build.gradle.kts                          # プロジェクトレベルのビルド設定
└── settings.gradle.kts
```

---

## 2. ActivityとLayoutの理解

### 2.1 MainActivity.kt の確認

`app/src/main/java/com/example/myfirstapp/MainActivity.kt` を開く:

```kotlin
package com.example.myfirstapp

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```

#### コードの説明:

- **AppCompatActivity**: Activityの基底クラス
- **onCreate()**: Activityが作成されたときに呼ばれる
- **setContentView()**: レイアウトXMLを画面に表示

### 2.2 activity_main.xml の確認

`app/src/main/res/layout/activity_main.xml` を開く:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## 3. シンプルなUIの作成

カウンターアプリを作成します。

### 3.1 レイアウトの編集

`activity_main.xml` を以下のように変更:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <!-- タイトル -->
    <TextView
        android:id="@+id/titleTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/app_title"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="32dp" />

    <!-- カウント表示 -->
    <TextView
        android:id="@+id/countTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="0"
        android:textSize="72sp"
        android:textColor="@color/purple_500"
        app:layout_constraintTop_toBottomOf="@id/titleTextView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintBottom_toTopOf="@id/incrementButton"
        android:layout_marginTop="48dp" />

    <!-- インクリメントボタン -->
    <Button
        android:id="@+id/incrementButton"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="@string/increment"
        app:layout_constraintTop_toBottomOf="@id/countTextView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toStartOf="@id/decrementButton"
        app:layout_constraintBottom_toTopOf="@id/resetButton"
        android:layout_marginTop="48dp"
        android:layout_marginEnd="8dp" />

    <!-- デクリメントボタン -->
    <Button
        android:id="@+id/decrementButton"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="@string/decrement"
        app:layout_constraintTop_toTopOf="@id/incrementButton"
        app:layout_constraintStart_toEndOf="@id/incrementButton"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginStart="8dp" />

    <!-- リセットボタン -->
    <Button
        android:id="@+id/resetButton"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="@string/reset"
        android:backgroundTint="@color/purple_700"
        app:layout_constraintTop_toBottomOf="@id/incrementButton"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="16dp" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### 3.2 文字列リソースの追加

`app/src/main/res/values/strings.xml` を編集:

```xml
<resources>
    <string name="app_name">MyFirstApp</string>
    <string name="app_title">カウンターアプリ</string>
    <string name="increment">+1</string>
    <string name="decrement">-1</string>
    <string name="reset">リセット</string>
</resources>
```

---

## 4. イベント処理の実装

### 4.1 MainActivity.kt の実装

```kotlin
package com.example.myfirstapp

import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    // カウンター変数
    private var count = 0

    // UI要素の参照
    private lateinit var countTextView: TextView
    private lateinit var incrementButton: Button
    private lateinit var decrementButton: Button
    private lateinit var resetButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // UI要素の取得
        countTextView = findViewById(R.id.countTextView)
        incrementButton = findViewById(R.id.incrementButton)
        decrementButton = findViewById(R.id.decrementButton)
        resetButton = findViewById(R.id.resetButton)

        // イベントリスナーの設定
        setupListeners()

        // 初期表示の更新
        updateCountDisplay()
    }

    private fun setupListeners() {
        // インクリメントボタン
        incrementButton.setOnClickListener {
            count++
            updateCountDisplay()
        }

        // デクリメントボタン
        decrementButton.setOnClickListener {
            count--
            updateCountDisplay()
        }

        // リセットボタン
        resetButton.setOnClickListener {
            count = 0
            updateCountDisplay()
        }
    }

    private fun updateCountDisplay() {
        countTextView.text = count.toString()
    }
}
```

### 4.2 ViewBindingを使った改善版（推奨）

#### build.gradle.kts の設定

`app/build.gradle.kts` に以下を追加:

```kotlin
android {
    // ...
    buildFeatures {
        viewBinding = true
    }
}
```

"Sync Now" をクリックしてGradleを同期。

#### MainActivity.kt の改善

```kotlin
package com.example.myfirstapp

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.example.myfirstapp.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    // ViewBinding
    private lateinit var binding: ActivityMainBinding

    // カウンター変数
    private var count = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // ViewBindingの初期化
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // イベントリスナーの設定
        setupListeners()

        // 初期表示の更新
        updateCountDisplay()
    }

    private fun setupListeners() {
        binding.apply {
            incrementButton.setOnClickListener {
                count++
                updateCountDisplay()
            }

            decrementButton.setOnClickListener {
                count--
                updateCountDisplay()
            }

            resetButton.setOnClickListener {
                count = 0
                updateCountDisplay()
            }
        }
    }

    private fun updateCountDisplay() {
        binding.countTextView.text = count.toString()
    }

    // 状態の保存
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putInt(KEY_COUNT, count)
    }

    // 状態の復元
    override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        count = savedInstanceState.getInt(KEY_COUNT, 0)
        updateCountDisplay()
    }

    companion object {
        private const val KEY_COUNT = "count"
    }
}
```

---

## 5. アプリの実行とデバッグ

### 5.1 アプリの実行

1. ツールバーのデバイス選択でエミュレータまたは実機を選択
2. **Run** ボタン (緑の▶) をクリック
3. アプリが起動し、カウンターが動作することを確認

### 5.2 Logcatでのデバッグ

MainActivity.kt にログを追加:

```kotlin
import android.util.Log

class MainActivity : AppCompatActivity() {

    companion object {
        private const val TAG = "MainActivity"
        private const val KEY_COUNT = "count"
    }

    private fun setupListeners() {
        binding.apply {
            incrementButton.setOnClickListener {
                count++
                Log.d(TAG, "Count incremented: $count")
                updateCountDisplay()
            }

            decrementButton.setOnClickListener {
                count--
                Log.d(TAG, "Count decremented: $count")
                updateCountDisplay()
            }

            resetButton.setOnClickListener {
                count = 0
                Log.d(TAG, "Count reset")
                updateCountDisplay()
            }
        }
    }
}
```

Android Studio下部の **Logcat** タブでログを確認:

```
D/MainActivity: Count incremented: 1
D/MainActivity: Count incremented: 2
D/MainActivity: Count decremented: 1
D/MainActivity: Count reset
```

---

## 6. 画面回転時の状態保持

画面を回転させると、デフォルトではActivityが再作成されます。

### 6.1 問題の確認

1. アプリを起動し、カウントを増やす
2. エミュレータの回転ボタンをクリック
3. カウントがリセットされる（問題）

### 6.2 解決方法: onSaveInstanceState

上記のコードで既に実装済み:

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putInt(KEY_COUNT, count)
}

override fun onRestoreInstanceState(savedInstanceState: Bundle) {
    super.onRestoreInstanceState(savedInstanceState)
    count = savedInstanceState.getInt(KEY_COUNT, 0)
    updateCountDisplay()
}
```

または、onCreate で復元:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)

    // 状態の復元
    count = savedInstanceState?.getInt(KEY_COUNT, 0) ?: 0

    setupListeners()
    updateCountDisplay()
}
```

---

## 7. トーストメッセージの表示

ユーザーにフィードバックを提供:

```kotlin
import android.widget.Toast

private fun setupListeners() {
    binding.apply {
        incrementButton.setOnClickListener {
            count++
            updateCountDisplay()

            // 特定の値でメッセージ表示
            if (count % 10 == 0) {
                Toast.makeText(
                    this@MainActivity,
                    "カウント ${count} に到達!",
                    Toast.LENGTH_SHORT
                ).show()
            }
        }

        resetButton.setOnClickListener {
            count = 0
            updateCountDisplay()
            Toast.makeText(
                this@MainActivity,
                "リセットしました",
                Toast.LENGTH_SHORT
            ).show()
        }
    }
}
```

---

## 8. 演習問題

### 演習 1: 色の変更

カウントが正の数の時は青、負の数の時は赤にテキストの色を変更してください。

<details>
<summary>ヒント</summary>

```kotlin
private fun updateCountDisplay() {
    binding.countTextView.apply {
        text = count.toString()
        setTextColor(
            when {
                count > 0 -> getColor(R.color.blue)
                count < 0 -> getColor(R.color.red)
                else -> getColor(R.color.black)
            }
        )
    }
}
```

`res/values/colors.xml` に色を追加:

```xml
<color name="blue">#2196F3</color>
<color name="red">#F44336</color>
<color name="black">#000000</color>
```
</details>

### 演習 2: ステップの変更

+5、-5ボタンを追加してください。

### 演習 3: カウント履歴

最後の10回のカウント値を履歴として表示してください。

---

## 9. まとめ

このステップで学んだこと:

✅ プロジェクトの作成とファイル構造
✅ Activity と Layout の関係
✅ ConstraintLayout の使い方
✅ ViewBinding の使用
✅ イベントリスナーの設定
✅ 状態の保存と復元
✅ Logcat でのデバッグ
✅ Toast メッセージ

---

## 次のステップ

次は、[Step 3: UI実装とレイアウト](./03-ui-implementation-layouts.md)に進んで、より複雑なUIを作成していきましょう。
