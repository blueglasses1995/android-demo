# Step 3: UI実装とレイアウト - RecyclerViewでリスト表示

## 目標

RecyclerViewを使ったリスト表示と、より高度なUIパターンを習得する。

## 所要時間

3〜4時間

---

## 1. タスクリストアプリの構築

シンプルなTodoリストアプリを作成します。

### 1.1 新規プロジェクトの作成

1. **Empty Activity** テンプレートで新規プロジェクト作成
2. 名前: **TodoListApp**
3. Package: **com.example.todolistapp**

### 1.2 依存関係の追加

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    implementation("androidx.recyclerview:recyclerview:1.3.2")

    // ViewBinding
    // （buildFeatures で viewBinding = true を有効化）
}

android {
    buildFeatures {
        viewBinding = true
    }
}
```

---

## 2. データモデルの作成

### 2.1 Todoデータクラス

`data/Todo.kt` を作成:

```kotlin
package com.example.todolistapp.data

data class Todo(
    val id: Int,
    var title: String,
    var isCompleted: Boolean = false,
    val createdAt: Long = System.currentTimeMillis()
)
```

---

## 3. RecyclerViewの実装

### 3.1 リストアイテムのレイアウト

`res/layout/item_todo.xml` を作成:

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardElevation="2dp"
    app:cardCornerRadius="8dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:padding="16dp"
        android:gravity="center_vertical">

        <CheckBox
            android:id="@+id/checkBox"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />

        <LinearLayout
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:orientation="vertical"
            android:layout_marginStart="16dp">

            <TextView
                android:id="@+id/titleTextView"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="タスクのタイトル"
                android:textSize="16sp"
                android:textStyle="bold" />

            <TextView
                android:id="@+id/dateTextView"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="2024/01/01"
                android:textSize="12sp"
                android:textColor="@android:color/darker_gray"
                android:layout_marginTop="4dp" />
        </LinearLayout>

        <ImageButton
            android:id="@+id/deleteButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@android:drawable/ic_menu_delete"
            android:background="?attr/selectableItemBackgroundBorderless"
            android:contentDescription="@string/delete" />
    </LinearLayout>
</com.google.android.material.card.MaterialCardView>
```

### 3.2 TodoAdapter の作成

`adapter/TodoAdapter.kt`:

```kotlin
package com.example.todolistapp.adapter

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter
import androidx.recyclerview.widget.RecyclerView
import com.example.todolistapp.data.Todo
import com.example.todolistapp.databinding.ItemTodoBinding
import java.text.SimpleDateFormat
import java.util.*

class TodoAdapter(
    private val onItemClick: (Todo) -> Unit,
    private val onDeleteClick: (Todo) -> Unit,
    private val onCheckChanged: (Todo, Boolean) -> Unit
) : ListAdapter<Todo, TodoAdapter.TodoViewHolder>(TodoDiffCallback()) {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TodoViewHolder {
        val binding = ItemTodoBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        )
        return TodoViewHolder(binding)
    }

    override fun onBindViewHolder(holder: TodoViewHolder, position: Int) {
        holder.bind(getItem(position))
    }

    inner class TodoViewHolder(
        private val binding: ItemTodoBinding
    ) : RecyclerView.ViewHolder(binding.root) {

        fun bind(todo: Todo) {
            binding.apply {
                titleTextView.text = todo.title
                checkBox.isChecked = todo.isCompleted
                dateTextView.text = formatDate(todo.createdAt)

                // タイトルに打ち消し線
                if (todo.isCompleted) {
                    titleTextView.paintFlags = titleTextView.paintFlags or
                            android.graphics.Paint.STRIKE_THRU_TEXT_FLAG
                } else {
                    titleTextView.paintFlags = titleTextView.paintFlags and
                            android.graphics.Paint.STRIKE_THRU_TEXT_FLAG.inv()
                }

                // クリックリスナー
                root.setOnClickListener { onItemClick(todo) }
                deleteButton.setOnClickListener { onDeleteClick(todo) }
                checkBox.setOnCheckedChangeListener { _, isChecked ->
                    onCheckChanged(todo, isChecked)
                }
            }
        }

        private fun formatDate(timestamp: Long): String {
            val sdf = SimpleDateFormat("yyyy/MM/dd HH:mm", Locale.getDefault())
            return sdf.format(Date(timestamp))
        }
    }

    class TodoDiffCallback : DiffUtil.ItemCallback<Todo>() {
        override fun areItemsTheSame(oldItem: Todo, newItem: Todo): Boolean {
            return oldItem.id == newItem.id
        }

        override fun areContentsTheSame(oldItem: Todo, newItem: Todo): Boolean {
            return oldItem == newItem
        }
    }
}
```

---

## 4. メインUIの作成

### 4.1 activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            android:background="?attr/colorPrimary"
            app:title="@string/app_name"
            app:titleTextColor="@android:color/white" />
    </com.google.android.material.appbar.AppBarLayout>

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior"
        android:padding="8dp"
        android:clipToPadding="false" />

    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fab"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|end"
        android:layout_margin="16dp"
        android:src="@android:drawable/ic_input_add"
        android:contentDescription="@string/add_todo" />

    <!-- 空の状態表示 -->
    <TextView
        android:id="@+id/emptyTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="@string/empty_list"
        android:textSize="18sp"
        android:textColor="@android:color/darker_gray"
        android:visibility="gone" />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### 4.2 strings.xml

```xml
<resources>
    <string name="app_name">TodoListApp</string>
    <string name="add_todo">タスクを追加</string>
    <string name="delete">削除</string>
    <string name="empty_list">タスクがありません</string>
    <string name="enter_title">タスクのタイトルを入力</string>
    <string name="cancel">キャンセル</string>
    <string name="save">保存</string>
</resources>
```

---

## 5. MainActivity の実装

```kotlin
package com.example.todolistapp

import android.os.Bundle
import android.view.View
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.todolistapp.adapter.TodoAdapter
import com.example.todolistapp.data.Todo
import com.example.todolistapp.databinding.ActivityMainBinding
import com.google.android.material.textfield.TextInputEditText

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var adapter: TodoAdapter
    private val todoList = mutableListOf<Todo>()
    private var nextId = 1

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        setupRecyclerView()
        setupFab()
        updateEmptyState()
    }

    private fun setupRecyclerView() {
        adapter = TodoAdapter(
            onItemClick = { todo ->
                // アイテムクリック時の処理（編集など）
                showEditDialog(todo)
            },
            onDeleteClick = { todo ->
                deleteTodo(todo)
            },
            onCheckChanged = { todo, isChecked ->
                todo.isCompleted = isChecked
                adapter.notifyDataSetChanged()
            }
        )

        binding.recyclerView.apply {
            layoutManager = LinearLayoutManager(this@MainActivity)
            adapter = this@MainActivity.adapter
        }

        // 初期データ
        addSampleData()
        adapter.submitList(todoList.toList())
    }

    private fun setupFab() {
        binding.fab.setOnClickListener {
            showAddDialog()
        }
    }

    private fun showAddDialog() {
        val input = TextInputEditText(this).apply {
            hint = getString(R.string.enter_title)
        }

        AlertDialog.Builder(this)
            .setTitle(getString(R.string.add_todo))
            .setView(input)
            .setPositiveButton(getString(R.string.save)) { _, _ ->
                val title = input.text.toString().trim()
                if (title.isNotEmpty()) {
                    addTodo(title)
                }
            }
            .setNegativeButton(getString(R.string.cancel), null)
            .show()
    }

    private fun showEditDialog(todo: Todo) {
        val input = TextInputEditText(this).apply {
            setText(todo.title)
            hint = getString(R.string.enter_title)
        }

        AlertDialog.Builder(this)
            .setTitle("タスクの編集")
            .setView(input)
            .setPositiveButton(getString(R.string.save)) { _, _ ->
                val title = input.text.toString().trim()
                if (title.isNotEmpty()) {
                    todo.title = title
                    adapter.notifyDataSetChanged()
                }
            }
            .setNegativeButton(getString(R.string.cancel), null)
            .show()
    }

    private fun addTodo(title: String) {
        val todo = Todo(
            id = nextId++,
            title = title
        )
        todoList.add(0, todo) // 先頭に追加
        adapter.submitList(todoList.toList())
        updateEmptyState()
    }

    private fun deleteTodo(todo: Todo) {
        todoList.remove(todo)
        adapter.submitList(todoList.toList())
        updateEmptyState()
    }

    private fun updateEmptyState() {
        binding.emptyTextView.visibility = if (todoList.isEmpty()) {
            View.VISIBLE
        } else {
            View.GONE
        }
    }

    private fun addSampleData() {
        todoList.addAll(
            listOf(
                Todo(nextId++, "Kotlinを学ぶ"),
                Todo(nextId++, "Androidアプリを作る"),
                Todo(nextId++, "Google Playに公開する", isCompleted = true)
            )
        )
    }
}
```

---

## 6. アプリの実行

1. アプリを実行
2. FABボタンでタスクを追加
3. チェックボックスで完了状態を切り替え
4. アイテムをタップして編集
5. 削除ボタンでタスクを削除

---

## 7. さらなる改善

### 7.1 ItemTouchHelper でスワイプ削除

```kotlin
import androidx.recyclerview.widget.ItemTouchHelper
import androidx.recyclerview.widget.RecyclerView

private fun setupSwipeToDelete() {
    val itemTouchHelper = ItemTouchHelper(object : ItemTouchHelper.SimpleCallback(
        0,
        ItemTouchHelper.LEFT or ItemTouchHelper.RIGHT
    ) {
        override fun onMove(
            recyclerView: RecyclerView,
            viewHolder: RecyclerView.ViewHolder,
            target: RecyclerView.ViewHolder
        ): Boolean = false

        override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
            val position = viewHolder.adapterPosition
            val todo = todoList[position]
            deleteTodo(todo)
        }
    })

    itemTouchHelper.attachToRecyclerView(binding.recyclerView)
}
```

### 7.2 DividerItemDecoration の追加

```kotlin
import androidx.recyclerview.widget.DividerItemDecoration

binding.recyclerView.apply {
    layoutManager = LinearLayoutManager(this@MainActivity)
    adapter = this@MainActivity.adapter
    addItemDecoration(
        DividerItemDecoration(this@MainActivity, DividerItemDecoration.VERTICAL)
    )
}
```

---

## まとめ

このステップで学んだこと:

✅ RecyclerViewの基本
✅ ListAdapterとDiffUtil
✅ ViewBindingの活用
✅ MaterialCardViewの使用
✅ FloatingActionButton
✅ AlertDialogの表示
✅ アイテムクリック、削除、編集の実装

---

## 次のステップ

次は、[Step 4: ネットワーク通信の実装](./04-network-communication.md)に進んで、APIからデータを取得する方法を学びましょう。
